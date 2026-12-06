# AxBridge CLI binary — embed it in your plugin

One static binary that is both the AxBridge HTTP server **and** a tiny
service manager. Copy it into your own plugin's folder, start it from your
`service.sh`, and your users never need the AxBridge plugin installed just to
open your WebUI.

`make binary` builds both:

| File | For |
| --- | --- |
| `axbridge-arm64` | 64-bit ARM (`arm64-v8a`) |
| `axbridge-arm` | 32-bit ARM (ARMv7) |

Binaries are git-ignored (built, not committed) and version-stamped from
`plugin/module.prop` — `axbridge version` prints it.

## Embed it

1. **Pick the binary for the device ABI** in `customize.sh`, the same way the
   AxBridge plugin does:

   ```sh
   case "$ARCH" in
     arm64) KEEP=axbridge-arm64; DROP=axbridge-arm ;;
     arm)   KEEP=axbridge-arm;   DROP=axbridge-arm64 ;;
     *) abort "! Unsupported architecture: $ARCH" ;;
   esac
   mv "$MODPATH/axbridge-$KEEP" "$MODPATH/axbridge" || abort "! Binary missing"
   rm -f "$MODPATH/axbridge-$DROP"
   set_perm "$MODPATH/axbridge" 0 0 0755
   ```

2. **Start it from your `service.sh`** with a port and data folder that are
   **unique to your plugin** (see rules below):

   ```sh
   #!/system/bin/sh
   MODDIR=$(cd "${0%/*}" && pwd)
   DATA="$AXERONDIR/myplugin"          # must be unique per plugin
   mkdir -p "$DATA"
   "$MODDIR/axbridge" start -port 8891 -data-dir "$DATA" \
       -origins https://app.example.com
   ```

   `start` daemonizes, waits until the server answers on `/health`, and
   prints the pid, URL and data folder. If startup fails it prints the last
   lines of the log.

3. **Stop it on uninstall** (and optionally on disable):

   ```sh
   "$MODDIR/axbridge" stop -data-dir "$DATA"
   ```

4. **Use it from your WebUI/website.** Ship `client/axbridge.js` from this
   repo and point it at your instance:

   ```js
   import { setBaseUrl, setToken, exec, pm } from "./axbridge.js";

   setBaseUrl("http://127.0.0.1:8891");
   setToken(tokenFromYourWebUI); // via ksu.exec: axbridge token -data-dir …
   await exec("id");
   await pm.listPackages("user");
   ```

   Get the token the same way AxBridge's own WebUI does: call
   `axbridge token -data-dir <data>` from `ksu.exec`, or read
   `<data>/token` directly. `axbridge url -with-token` prints
   `http://127.0.0.1:8891/#token=…`, handy for opening the built-in test page.

## Rules for embedding plugins

- **Unique port per plugin.** `8787` belongs to the AxBridge plugin itself.
  Pick another port (e.g. `8891`) so both can run side by side.
- **Unique `-data-dir` per plugin.** It holds the token, pid, address and log
  (below). Default, when omitted, is `<binary-dir>/axbridge-data` — fine if
  every plugin ships its own binary in its own folder, but be explicit if you
  ever share a folder. The folder must be writable; the binary itself only
  needs to be executable.
- **Allowed origins stay yours to manage.** Pass `-origins https://…,…`, or
  put one origin per line in `<data-dir>/origins`. Only these origins (plus
  the built-in test page on the same port) may call the API from a browser.
- **Keep the loopback bind** (the default). The server is still protected by
  the bearer token, the Origin allowlist, the Host check and the JSON
  content-type requirement — the same model as the plugin binary.
- If the plugin folder is mounted `noexec` (or SELinux refuses exec), copy
  the binary to `/data/local/tmp` and run it from there — AxBridge's own
  `plugin/service.sh` shows the pattern. Note the default data dir follows
  the binary location, so pass `-data-dir` explicitly in that case.

## Commands

| Command | What it does |
| --- | --- |
| `axbridge serve [flags]` | Run the server in the foreground |
| `axbridge start [flags]` | Start in the background, wait for `/health` |
| `axbridge stop [flags]` | Stop the background server (SIGTERM, then SIGKILL) |
| `axbridge restart [flags]` | Stop, then start |
| `axbridge status [flags]` | Print `running (pid …)` or `stopped` (exit 3 when stopped) |
| `axbridge token [flags]` | Print the bearer token |
| `axbridge url [flags]` | Print the server URL (`-with-token` appends `#token=…`) |
| `axbridge version` | Print the version |
| `axbridge help [command]` | Show help |

Running with flags only (`axbridge -addr … -token-file …`) still serves in
the foreground, exactly like before — existing `service.sh` scripts keep
working unchanged.

Flags (all commands): `-addr 127.0.0.1:8787`, `-port N` (shorthand),
`-origins LIST`, `-data-dir DIR`, `-token-file FILE`, `-pid-file FILE`.
`stop` also accepts `-force` (kill the pid even if it does not look like this
binary); `url` accepts `-with-token`.
Environment: `AXBRIDGE_DATA`, `AXBRIDGE_ORIGINS`, `AXBRIDGE_TOKEN`.

Once started, the saved address is remembered in `<data-dir>/addr`, so
`status` / `token` / `url` / `stop` work without repeating `-port`.

## Files in the data dir

| File | |
| --- | --- |
| `token` | Bearer token (mode 600, created on first start) |
| `axbridge.pid` | Server pid |
| `axbridge.log` | Server log (stdout/stderr of `serve`) |
| `addr` | Last used listen address |
| `origins` | Optional: one allowed origin per line |

## Build

```sh
make binary   # -> binary/axbridge-arm64 and binary/axbridge-arm
make host     # native binary in dist/ for local experiments
```

## Note on testing outside AxManager

The binary is meant to run from AxManager (root context), like the AxBridge
plugin binary. If you start it inside Termux's app sandbox instead, Android's
seccomp policy there can kill the process with SIGSYS the first time Go
resolves a bare command name (`exec.LookPath` → `faccessat2`) for `/exec` or
`/spawn`. Test through AxManager or an `adb shell` session rather than from
Termux itself. (The `/packages/*` endpoints call `/system/bin/pm` by absolute
path and are not affected.)
