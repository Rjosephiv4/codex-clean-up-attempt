# Deploy CourseLight

## What this repository deploys

This is a **local, single-user stdio MCP server**. It has no public URL. The Python process and its login browser run on the same trusted machine as the saved credentials. The Mac mini flow uses Lehigh SSO/Duo in a visible Playwright window, a CourseSite token in ignored `.env`, a Lehigh session in `~/.lehigh-mcp/storage_state.json`, and a separate Gradescope session in `~/.lehigh-mcp/gradescope_state.json`.

Do not copy a filled `.env` or session snapshot to GitHub or share one installation between users. A remote ChatGPT connector requires a separately deployed, authenticated MCP endpoint; this repository alone does not provide one.

## Fresh install on the Mac mini

Run these commands in a terminal **on the Mac mini**. The cleanup changes are on a review branch until the pull request is merged:

```sh
git clone --branch codex-clean-up-attempt --single-branch https://github.com/Rjosephiv4/codex-clean-up-attempt.git
cd codex-clean-up-attempt
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m playwright install chromium
cp .env.example .env
```

Set `MOODLE_URL=https://coursesite.lehigh.edu` in `.env`. Leave `MOODLE_TOKEN` blank; the login command fills it after you complete Lehigh SSO and Duo in the browser:

```sh
.venv/bin/python login.py
.venv/bin/python login.py --gradescope
```

The Gradescope step is optional. Choose **School Credentials** when prompted. If Degree Works is unavailable off campus, connect the Lehigh VPN and retry the relevant tool. The first login may still save CourseSite access when Degree Works cannot load.

If the MCP client already exports `MOODLE_TOKEN`, remove that setting before using `login.py`; exported credentials win over `.env`. To use a non-Lehigh Moodle institution, set its HTTPS base URL and a permitted read-only web-service token directly in `.env`; `login.py` is specifically for Lehigh SSO.

## Connect a local MCP client

Use absolute paths for the installation on that machine:

```json
{
  "mcpServers": {
    "courselight": {
      "command": "/absolute/path/to/codex-clean-up-attempt/.venv/bin/python",
      "args": ["/absolute/path/to/codex-clean-up-attempt/server.py"]
    }
  }
}
```

Restart or reconnect the MCP client after changing `.env` or upgrading code. In the client, list the server's tools, call `get_profile`, then `list_courses`. Try `list_terms` for public Banner access, `get_my_registration` for Lehigh session access, and `list_gradescope_courses` only if Gradescope was configured. Verify any booking with the 25Live readback before relying on it.

## Updating and recovery

Update the checkout with your normal Git workflow, install updated Python requirements, and restart the MCP connection. Keep the `.env` and browser-state directory on the same trusted machine. If a session expires, run `login.py` again; for Gradescope run `login.py --gradescope`. If the browser cannot launch, reinstall Playwright Chromium using the command above. If a Moodle function is unavailable, ask the institution's administrator whether that fixed read function is enabled for your token; do not grant a generic Moodle API capability.

## Hosted deployment boundary

There is no safe one-command hosted deployment in this branch. Publishing `server.py` as a shared web service would mix users through its process-wide token and browser state. A hosted pilot must first add per-user OAuth authorization at the MCP endpoint, isolated session storage, encrypted secrets, refresh/revocation, and explicit tenant selection on every request. Treat such a service as a separate implementation stage in `CLEANUP_PLAN.md`. A tunnel to this local stdio process is not a multi-user product.
