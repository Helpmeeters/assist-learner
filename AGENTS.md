# Agent notes

HACS custom integration (Python), not a Lovelace plugin. The dashboard card ships inside the integration and is loaded on every page from `/assist_learner/assist-learner-card.js`. Product behavior is in `README.md`. This file is the operational path so you do not rediscover it.

There is no Wonderwood Local path. The choice is in "Local or release", immediately before "Ship a change".

Repo: `https://github.com/Helpmeeters/assist-learner`. Home Assistant loads `custom_components/assist_learner`. The card is plain JavaScript with no build step.

## Browse

The gstack browse binary is already built:

```bash
B="$HOME/.cursor/skills/gstack/browse/dist/browse"
```

Use that path. The skill's setup check looks in the repo and `~/.claude/skills/gstack/browse/dist/browse`, prints `NEEDS_SETUP`, and is wrong on this machine. Do not search the filesystem, read the gstack skill, run its preamble, run `./setup`, or install bun.

Wonderwood: `http://treetop:8123/dynamic-home/home`. Lovelace UI is inside open shadow roots. Query through them. The page is ready when `document.querySelector("home-assistant").hass` is set. The card is not a Lovelace resource. Loaded card URLs are the `performance.getEntriesByType("resource")` entries whose name contains `assist-learner-card.js`.

A screenshot of the login page means the browse session is logged out. Do **not** run `cookie-import-browser` — it triggers a macOS Keychain password prompt for "Chrome Safe Storage" and Home Assistant does not use cookies for frontend auth anyway. Instead, seed `localStorage.hassTokens` on the `http://treetop:8123` origin using `HASS_TOKEN` from `/Users/andrewreutter/.hermes/.env`, then reload:

```bash
B="$HOME/.cursor/skills/gstack/browse/dist/browse"
"$B" goto "http://treetop:8123/dynamic-home/home"
node --input-type=module << 'EOF'
import { execFileSync } from "node:child_process";
import { readFileSync, unlinkSync, writeFileSync } from "node:fs";

const env = Object.fromEntries(
  readFileSync("/Users/andrewreutter/.hermes/.env", "utf8")
    .split("\n")
    .flatMap((line) => {
      const trimmed = line.trim();
      if (!trimmed || trimmed.startsWith("#")) return [];
      const i = trimmed.indexOf("=");
      if (i < 1) return [];
      let value = trimmed.slice(i + 1);
      if (
        (value.startsWith('"') && value.endsWith('"')) ||
        (value.startsWith("'") && value.endsWith("'"))
      ) {
        value = value.slice(1, -1);
      }
      return [[trimmed.slice(0, i), value]];
    }),
);

const base = env.HASS_URL.replace(/\/$/, "");
const payload = {
  hassUrl: base,
  clientId: `${base}/`,
  expires: Date.now() + 1000 * 60 * 60 * 24 * 30,
  expires_in: 60 * 60 * 24 * 30,
  refresh_token: "",
  access_token: env.HASS_TOKEN,
};
const tmp = "/tmp/ha-auth-expr.js";
const expr = `(() => { localStorage.setItem("hassTokens", ${JSON.stringify(JSON.stringify(payload))}); return "ok"; })()`;
writeFileSync(tmp, expr, { mode: 0o600 });
try {
  execFileSync(`${process.env.HOME}/.cursor/skills/gstack/browse/dist/browse`, ["eval", tmp], {
    stdio: "inherit",
  });
} finally {
  unlinkSync(tmp);
}
EOF
"$B" goto "http://treetop:8123/dynamic-home/home"
```

Open a treetop URL first so `localStorage` writes to the `http://treetop:8123` origin. Never print or log the token.

## Home Assistant

`HASS_URL` and `HASS_TOKEN` are in `/Users/andrewreutter/.hermes/.env`. Read them in the process. Never print the token, log it, or write it into the repo.

Talk to treetop over the websocket (`HASS_URL` with `http` swapped to `ws`, path `/api/websocket`). Node on this machine has a global `WebSocket`. Do not pip-install a client. SSH to treetop does not work. Do not invent a copy, Samba, or rsync path. Registries and Marketplace are websocket commands.

Handshake: the first message is `auth_required`. Send `{ "type": "auth", "access_token": "<token>" }` and wait for `auth_ok`. Every command needs a numeric `id`. Match the reply with that `id`. A reply is `{ "id", "type": "result", "success", "result" }`.

Registries and `get_states` are large. Write the raw `result` to `/tmp` and print a summary.

```bash
node --input-type=module << 'EOF'
import { readFileSync, writeFileSync } from "node:fs";

const env = Object.fromEntries(
  readFileSync("/Users/andrewreutter/.hermes/.env", "utf8")
    .split("\n")
    .flatMap((line) => {
      const trimmed = line.trim();
      if (!trimmed || trimmed.startsWith("#")) return [];
      const i = trimmed.indexOf("=");
      if (i < 1) return [];
      let value = trimmed.slice(i + 1);
      if (
        (value.startsWith('"') && value.endsWith('"')) ||
        (value.startsWith("'") && value.endsWith("'"))
      ) {
        value = value.slice(1, -1);
      }
      return [[trimmed.slice(0, i), value]];
    }),
);

const base = env.HASS_URL.replace(/\/$/, "");
const ws = new WebSocket(base.replace(/^http/, "ws") + "/api/websocket");
const pending = new Map();
let nextId = 1;

function call(type, fields = {}) {
  const id = nextId++;
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error(`timeout ${type}`)), 90_000);
    pending.set(id, (msg) => {
      clearTimeout(timer);
      resolve(msg);
    });
    ws.send(JSON.stringify({ id, type, ...fields }));
  });
}

await new Promise((resolve, reject) => {
  const timer = setTimeout(() => reject(new Error("timeout auth")), 15_000);
  ws.addEventListener("message", (event) => {
    const msg = JSON.parse(event.data);
    if (msg.type === "auth_required") {
      ws.send(JSON.stringify({ type: "auth", access_token: env.HASS_TOKEN }));
      return;
    }
    if (msg.type === "auth_ok") {
      clearTimeout(timer);
      resolve();
      return;
    }
    if (msg.type === "auth_invalid") {
      clearTimeout(timer);
      reject(new Error("auth_invalid"));
      return;
    }
    pending.get(msg.id)?.(msg);
  });
});

const msg = await call("get_states");
const entity = msg.result.find((s) => s.entity_id === "update.assist_learner_update");
writeFileSync("/tmp/ha-result.json", JSON.stringify(entity));
console.log(msg.success, entity?.attributes?.installed_version, entity?.attributes?.latest_version);
ws.close();
EOF
```

Change `call(...)` for the command you need. Commands that already work:

- Registries: `config/area_registry/list`, `config/floor_registry/list`, `config/entity_registry/list`, `config/device_registry/list`, `get_states`
- Install a release: treetop uses Home Assistant Marketplace. The repository id is `1390126277` and the update entity is `update.assist_learner_update`. `homeassistant.update_entity` alone can leave `latest_version` on the old commit. Call `marketplace/repository/info` with `{ "repository_id": "1390126277" }` first, then `homeassistant.update_entity`, then poll `get_states` until `latest_version` is `vX.Y.Z`. Install with `update.install` targeting `update.assist_learner_update` and `service_data: { "version": "vX.Y.Z" }`. `marketplace/repository/info` then reports `installed_version` `vX.Y.Z` and `status` `pending-restart`. Before the first GitHub release, the entity's versions were the commit `31f1ce1`. Once a tag exists, install the tag, not a commit SHA.
- Proof is an HTTP GET of `$HASS_URL/assist_learner/assist-learner-card.js` with `Authorization: Bearer <token>` whose body contains the change. The page cache key is `?v=` plus the first 12 hex characters of the SHA-256 of that file. It is registered when Home Assistant starts. Reloading the config entry does not register it again.
- Do not add a Lovelace resource for this card, and do not change another integration's resource.

## Local or release

Choose the path here, before any release step.

"Wonderwood Local", "local", or "serve my changes" is not a release. This integration has no local dashboard, dev server, or file-copy path. Do not commit, push, create a GitHub release, download through Marketplace, or restart Home Assistant. Say that local serving is not set up.

"Wonderwood" without "Local", or an explicit ship/release request, is the only time the release path runs. That path updates the Marketplace copy Wonderwood is already running.

Wonderwood is `http://treetop:8123`. Assist Learner is installed for the whole instance, not for one dashboard. Changing it means the full release path: README check, version bump, commit, push, `gh release create` with no uploaded assets, Marketplace update on treetop, then a Home Assistant restart. Those steps are "Ship a change" and "Serve to Wonderwood with a release".

## Ship a change

Run this section only for Wonderwood without "Local", or an explicit ship/release request. A request to serve locally does not enter these steps.

There is no build. HACS downloads the git archive of the tag. The tag must contain `custom_components/assist_learner`. Do not upload a zip asset.

1. `git fetch origin` and rebase onto `origin/main` before editing. Another agent may be releasing.
2. Change the integration and `tests/`. Run `.venv/bin/python -m pytest -q`. `tests/test_eligibility.py::test_denylist_checks_resolved_entities` already fails on `main` and is not a reason to skip a release you were asked to ship.
3. Update `README.md` when the behavior users see changed.
4. Bump `custom_components/assist_learner/manifest.json` and `pyproject.toml` together on the **`0.1.x`** line (e.g., `0.1.0` → `0.1.1`). Do NOT bump to `1.0.x`. Check `git tag -l 'v0.1.*' --sort=-v:refname | head -n 1` and the manifest. Commit the change first, then a second commit that only bumps the two versions: `Release vX.Y.Z`. Leave `uv.lock`, `.gstack/`, and `.env` unstaged.
5. Push, then:

```bash
gh release create vX.Y.Z --title "vX.Y.Z" --notes "..."
```

6. Serve that release to Wonderwood, below (always do this on every release). Do not start that path for a local-only request.

Do not change git config. Do not skip hooks. Commit only when the task asks you to ship.

## Serve to Wonderwood with a release

Wonderwood runs the Marketplace copy. Follow "Ship a change" through the GitHub release, then update Home Assistant on every release:

1. Call `marketplace/repository/info` with `{ "repository_id": "1390126277" }`, then `call_service` `homeassistant.update_entity` on `update.assist_learner_update`. Wait until that entity's `latest_version` is `vX.Y.Z`, then `update.install` with `service_data: { "version": "vX.Y.Z" }`. Info should then show `installed_version` `vX.Y.Z` and `status` `pending-restart`.
2. GET `$HASS_URL/assist_learner/assist-learner-card.js` with the bearer token. The body must contain the change. This can succeed before the running process has loaded the new Python.
3. Call `homeassistant.restart`. The card URL and the websocket API are registered at startup. The restart call itself times out because Home Assistant drops the socket. Wait until a new websocket auth works, and `marketplace/repository/info` shows `status` `installed`.
4. GET the card again and confirm the frontend page references `assist-learner-card.js?v=` plus the first 12 hex characters of the SHA-256 of that body. An `assist_learner/subscribe` event must include `captured`.

## One writer

This repo has one `main` and agents ship straight to it. If `git status` shows another agent's edits, or `origin/main` is moving, wait. Do not stash, reset, or revert their files.

## Easy to undo

- Approved sentences stay in `config/custom_sentences/<language>/assist_learner.yaml` on the Home Assistant machine. A release must not delete that file. Uninstalling the integration leaves it in place on purpose.
- The dashboard card is `frontend/assist-learner-card.js`. Do not add a bundler or a Lovelace resource.
- SSH to treetop does not work. Marketplace install plus a restart is the only deploy path.
