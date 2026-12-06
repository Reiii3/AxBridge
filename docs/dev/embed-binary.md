# Embed the binary in your plugin

One static binary is both the AxBridge HTTP server **and** a tiny service manager. Ship it inside your own
plugin's folder, start it from your `service.sh`, and your users never need the AxBridge plugin installed just to
open your WebUI. `make binary` (see [Build from source](./build)) creates both:

| File | For |
| --- | --- |
| `axbridge-arm64` | 64-bit ARM (`arm64-v8a`) |
| `axbridge-arm` | 32-bit ARM (ARMv7) |

## Embed it

1. **Pick the binary for the device ABI** in `customize.sh`, like the AxBridge plugin does: keep the one matching
   `$ARCH`, delete the other, rename it to `axbridge`, `chmod 755`.
2. **Start it from your `service.sh`** with a port and data folder unique to your plugin:

   ```sh
   MODDIR=$(cd "${0%/*}" && pwd)
   DATA="$AXERONDIR/myplugin"
   mkdir -p "$DATA"
   "$MODDIR/axbridge" start -port 8891 -data-dir "$DATA" \
       -origins https://app.example.com
   ```

   `start` daemonizes and waits until the server answers on `/health`. Stop it on uninstall with
   `axbridge stop -data-dir "$DATA"`.
3. **Use it from your website.** Ship `client/axbridge.js`, point it at your instance with `setBaseUrl(...)`, and
   get the token by calling `axbridge token -data-dir …` from your WebUI (the same pattern AxBridge's own
   `ctl.sh` uses), then `setToken(...)`.

## Rules

- **Unique port per plugin.** `8787` belongs to the AxBridge plugin itself; pick another port so both can run.
- **Unique data dir per plugin.** It holds `token`, `axbridge.pid`, `axbridge.log`, `addr` and an optional
  `origins` file. Without `-data-dir` it defaults to `<binary-dir>/axbridge-data`.
- **Allowed origins stay yours.** Pass `-origins`, or one origin per line in `<data-dir>/origins`.
- **Keep the loopback bind** (the default). Token, Origin allowlist, Host check and JSON content-type requirements
  apply exactly like the plugin binary.
- If the plugin folder is `noexec`, copy the binary to `/data/local/tmp` and run it from there (see the AxBridge
  plugin's `service.sh` for the pattern), and pass `-data-dir` explicitly.

## Commands

| Command | |
| --- | --- |
| `axbridge serve` | Run the server in the foreground |
| `axbridge start` | Start in the background, wait for `/health` |
| `axbridge stop` / `restart` | Stop (SIGTERM, then SIGKILL) / stop then start |
| `axbridge status` | `running (pid …)` or `stopped` (exit 3 when stopped) |
| `axbridge token` | Print the bearer token |
| `axbridge url` | Print the server URL (`-with-token` appends `#token=…`) |
| `axbridge version` / `help` | Print the version / show help |

Flag-only invocation (`axbridge -addr … -token-file …`) still serves in the foreground, unchanged. The full flag
list, environment variables and data-dir layout are in `binary/README.md` in the [repository](https://github.com/Reiii3/AxBridge/blob/main/binary/README.md).
