# Car Tailscale entry (tailscale-kit)

After the car gets root, install Tailscale into a car-writable persistent directory, run `tailscaled` in **userspace mode**, and use **Tailscale SSH** to give you a remote entry `ssh root@tesla-mcu`:

- No dependency on `/dev/net/tun`, no changes to the car's routes / DNS (won't affect the car's existing networking and cloud connection);
- No separate `sshd` needed on the car (Tailscale SSH is built into `tailscaled`);
- The binary is Tailscale's official static build (amd64 / arm64), verified against the official SHA-256 after download, or use the offline bundle.

```
install.sh  ──►  writable persistent dir (default /var/lib/tailscale-kit)
                  ├─ bin/{tailscale, tailscaled, ts, start/stop/status, enable-autostart}
                  ├─ state/  run/  log/    config.env (no auth key)
                  └─ autostart: systemd → /etc/rc.local → cron @reboot → /etc/local.d
       │
       └─►  tailscaled --tun=userspace-networking (optional local SOCKS5/HTTP proxy 127.0.0.1:1055)
              └─►  tailscale up --ssh --hostname=tesla-mcu --auth-key=… --accept-dns=false
                     └─►  computer/phone: ssh root@tesla-mcu
```

## GUI (recommended, zero command line)

The project root keeps only a pair of double-click launchers: **`启动 Tesla USB Root.command`** (macOS) and **`启动 Tesla USB Root.bat`** (Windows) — double-click to start the local service and open the browser; it defaults to the "USB Root write" tab, click the top tab **"Car Tailscale entry"**.

From the command line, pick the tab with `python3 app.py --view car` (opens `http://127.0.0.1:8686/?view=car` directly).

![Car Tailscale entry GUI (demo mode)](../docs/screenshots/car-tailscale.png)

| GUI area | What it does |
| --- | --- |
| ① Generate USB one-click command | fill install.sh address, auth key, hostname → live validation + byte progress bar (≤474) + command preview; "copy command" or "**fill into write command and go write**" (auto-switches back to the USB tab and sets it as the custom command) |
| ② Package offline bundle | "Package scripts" needs no network; "Download and package full offline bundle" picks arch / Tailscale version, live progress and logs, on completion shows save path, size, SHA-256, contained files, copy path / open folder; below lists existing `car/dist/` artifacts (click to show in folder) |
| ③ Install on the car | the three methods' commands auto-carry the form's key and hostname, one-click copy |
| Right column | Tailscale backend prep (auth-key generation link, `tag:car` ACL example, copyable), post-install `ssh` / diagnostic commands, run logs |

The GUI features are implemented by `car_kit.py` at the repo root (pure Python, cross-platform), matching the shell versions of `prepare-command.sh` / `offline-bundle.sh`; with no GUI or when scripting, use the shell commands below.

## File notes

| File | Runs on | Purpose |
| --- | --- | --- |
| `install.sh` | car (root) | self-contained installer: pick dir, install binaries, start tailscaled, configure autostart, `tailscale up`; supports `--from-dir` offline install, `--uninstall` |
| `prepare-command.sh` | computer (Mac/Linux) | generates the ≤474-byte stage-1 command to paste into this repo's tool "custom command", enabling "plug/unplug USB to install Tailscale" |
| `offline-bundle.sh` | computer (Mac/Linux) | builds the offline bundle: by default downloads the official static binary and verifies SHA-256, packages with `install.sh`, `prepare-command.sh`, `README.md` into `dist/tailscale-kit-offline-<version>-<arch>.tar.gz`; `--scripts-only` builds scripts-only (~20 KB, no network) |
| `../car_kit.py` | computer (GUI backend) | pure-Python implementation the GUI calls: stage-1 command generation, offline bundle build (matches the shell version, works on Windows too) |
| `../启动 Tesla USB Root.command` / `.bat` | computer (macOS / Windows) | double-click to start the local GUI (default USB tab, click top "Car Tailscale entry" to switch); to open this tab directly run `python3 app.py --view car` |

---

## 1. Prerequisites (Tailscale admin console)

1. Open Tailscale Admin Console → **Settings → Keys → Generate auth key**:
   - Recommended **Reusable off (one-time)**, short Expiration (e.g. 1 day), Tags as needed (e.g. `tag:car`) or Ephemeral.
   - Reason: method B's auth key is briefly written into the USB `N-2` sector; a one-time key expires after use, minimizing exposure.
2. **ACL / SSH rules**:
   - Using an **untagged** one-time key (device owned by you): the default policy already includes the `autogroup:member → autogroup:self` SSH check rule and `users` includes `root`, so with `--ssh` at install you can `ssh root@tesla-mcu` directly (first time it asks for browser confirmation). Usually no ACL change needed.
   - If you tag the key `tag:car`, the default `autogroup:self` no longer matches; add in Access Controls (example):

     ```json
     {
       "tagOwners": { "tag:car": ["autogroup:admin"] },
       "grants": [
         { "src": ["autogroup:member"], "dst": ["tag:car"], "ip": ["*"] }
       ],
       "ssh": [
         { "action": "check", "src": ["autogroup:member"], "dst": ["tag:car"], "users": ["root"], "checkPeriod": "12h" }
       ]
     }
     ```
3. The car must reach `controlplane.tailscale.com` (TCP 443) and DERP / WireGuard (`41641/UDP` direct optional; DERP relay also works).

## 2. Three install methods

### Method A: car already has a shell (most stable, try first)

```sh
# On the computer: copy this dir to the car
scp -r car root@<car-address>:/tmp/tailscale-kit

# On the car (root):
sh /tmp/tailscale-kit/install.sh --auth-key tskey-auth-xxxx --hostname tesla-mcu
```

If the car's root filesystem is read-only, first find a writable persistent partition and set `TS_DIR`:

```sh
TS_DIR=/your/writable/persistent/dir sh install.sh --auth-key tskey-auth-xxxx
# To install on overlay or other atypical filesystems: TS_ALLOW_ANY_FS=1 TS_DIR=... sh install.sh ...
```

The installer checks mount options for `noexec` and refuses to install directly into such directories, and no longer treats them as automatic candidates. If the target partition is writable but not executable (some MCU2 `/home`, `/var`, `/opt`), bind the install dir to an executable path in the current root shell before installing:

```sh
mkdir -p /tmp/tailscale-kit
mount --bind /home/tailscale-kit /tmp/tailscale-kit
mount -o remount,bind,exec,nosuid,nodev /tmp/tailscale-kit
sh install.sh --dir /tmp/tailscale-kit --auth-key tskey-auth-xxxx --hostname tesla-mcu
```

This bind mount does not survive a reboot; after reboot you must re-establish it before running `start-tailscaled.sh`, or use an existing persistent exec mount point on the car.

### Method B: one command (with the USB tool's "custom command")

1. First put `car/install.sh` at an **HTTPS** address the car can reach. Easiest: commit `car/` to your GitHub repo; the raw link is the URL:
   `https://raw.githubusercontent.com/Kaiser-DMr/Tesla-USB-Root/main/car/install.sh`
2. On the computer generate the stage-1 command (auto-validated ≤474 bytes):

   ```sh
   chmod +x car/*.sh
   ./car/prepare-command.sh 'https://raw.githubusercontent.com/Kaiser-DMr/Tesla-USB-Root/main/car/install.sh' 'tskey-auth-xxxx' tesla-mcu | pbcopy
   # stderr prints: length: 361 / 474 bytes (113 bytes left)
   ```
3. Paste into the tool's "② Configure write command → custom command" → write to USB → plug/unplug on the car to trigger (remove event).
4. stage-1 downloads the installer to `/tmp/.tskit.sh` and runs it **in the background** (log `/tmp/.tskit.log`), returning within seconds so it doesn't occupy the udev event handling.
   Wait 1–3 minutes (depends on car network speed); on the computer `tailscale status` showing `tesla-mcu` means success; then `ssh root@tesla-mcu`.
5. To troubleshoot: on the car (if you still get a shell) look at `/tmp/.tskit.log` and `/var/lib/tailscale-kit/log/tailscaled.log`.

> The generated command looks like:
> `/bin/sh -c "(curl -fsSL 'URL' || wget -qO- 'URL') > /tmp/.tskit.sh && TS_AUTHKEY='tskey-auth-…' TS_HOSTNAME='tesla-mcu' nohup sh /tmp/.tskit.sh > /tmp/.tskit.log 2>&1 &"`
> The auth key is passed only as an environment variable at execution time and never written to disk (`config.env` has no key).

### Method C: offline bundle (when the car downloads slowly or has no `curl`/`wget`)

```sh
./car/offline-bundle.sh                     # full offline bundle: default amd64, version 1.106.6; add --arch arm64 --version x.y.z
# artifact: car/dist/tailscale-kit-offline-1.106.6-amd64.tar.gz (~39 MB)
#       contains: install.sh, prepare-command.sh, README.md, INSTALL.txt, binaries/{tailscale,tailscaled}

./car/offline-bundle.sh --scripts-only      # scripts-only (~20 KB, no network, no binaries)
# artifact: car/dist/tailscale-kit-scripts-1.106.6.tar.gz
#       contains: install.sh, prepare-command.sh, README.md, INSTALL.txt
```

After copying the tar.gz to the USB / car:

```sh
tar -xzf tailscale-kit-offline-1.106.6-amd64.tar.gz && cd tailscale-kit
sh install.sh --from-dir ./binaries --auth-key tskey-auth-xxxx --hostname tesla-mcu
```

The bundled `prepare-command.sh` can generate the stage-1 command offline (needs neither the car nor a Tailscale account online, only the `install.sh` HTTPS address):

```sh
sh prepare-command.sh 'https://raw.githubusercontent.com/Kaiser-DMr/Tesla-USB-Root/main/car/install.sh' 'tskey-auth-xxxx' tesla-mcu | pbcopy
```

> The offline bundle only skips "download the Tailscale binary"; `tailscale up` still requires the car to reach `controlplane.tailscale.com`.
> If you don't want an auth key you can omit `--auth-key`: the installer prints a `https://login.tailscale.com/a/…` login link; open it in a browser to authorize.

## 3. After install

On the car (install dir defaults to `/var/lib/tailscale-kit`, override with `TS_DIR`):

```sh
sh /var/lib/tailscale-kit/bin/status.sh        # one-click diagnostics: process / socket / status / IP / serve / recent logs
TS=/var/lib/tailscale-kit/bin/ts
$TS status
$TS ip -4
$TS serve status
```

- **Remote login**: `ssh root@tesla-mcu` (Tailscale SSH; first time complete the check in the browser as prompted; also `tailscale ssh root@tesla-mcu`).
- **Local proxy**: in userspace mode tailscaled also provides a SOCKS5/HTTP proxy (default `127.0.0.1:1055`); other programs on the car can use
  `ALL_PROXY=socks5://127.0.0.1:1055 curl http://100.x.x.x:port/` to reach tailnet services, and can reverse-proxy to car-local services;
  when you don't need the proxy, set `TS_PROXY_PORT=0` before `--skip-up` or at install with `TS_PROXY_PORT=0`.
- **Expose only one local port** (car already has sshd etc.): `$TS serve --bg --tcp=2222 tcp://127.0.0.1:22` then `ssh -p 2222 root@tesla-mcu`; clear with `$TS serve reset`.
- **Upgrade**: re-run `install.sh --version <new> --auth-key …` (`--force` reinstalls the current version).
- **Manual join / re-login**: `$TS up --hostname=tesla-mcu --ssh --accept-dns=false --auth-key=…`
- **Uninstall**: `sh install.sh --uninstall` (stops process, clears autostart, deletes install dir); then delete the device in the Tailscale console.
- **Common install flags** (`sh install.sh --help`):

  | Flag / env | Default | Notes |
  | --- | --- | --- |
  | `--auth-key` / `TS_AUTHKEY` | none | auth key; if omitted prints an interactive login link |
  | `--hostname` / `TS_HOSTNAME` | `tesla-mcu` | tailnet hostname |
  | `--from-dir` / `TS_FROM_DIR` | none | offline binary dir (contains `tailscale`, `tailscaled`) |
  | `--version` / `TS_VERSION` | `1.106.6` | Tailscale version to download |
  | `--mode` / `TS_MODE` | `userspace` | `kernel` needs `/dev/net/tun` |
  | `--ssh` / `--no-ssh` | on | Tailscale SSH |
  | `--accept-dns` | off | whether Tailscale takes over DNS (keep off) |
  | `--dir` / `TS_DIR` | auto-picked | install dir |
  | `--tags` / `TS_TAGS` | none | label for a tagged key, e.g. `tag:car` |
  | `--skip-up` | off | install and start tailscaled only, no `up` |
  | `--uninstall` | — | uninstall |
  | `TS_PROXY_PORT` | `1055` | local SOCKS5/HTTP proxy port, `0` disables |
  | `TS_ALLOW_ANY_FS=1` | off | allow install on overlay etc. (container testing) |

## 4. Autostart, sleep and OTA

- The installer tries **systemd → `/etc/rc.local` → cron `@reboot` → `/etc/local.d` → writable runit `/service/tailscale-kit`** in order to write an autostart entry; the result is recorded in `install-dir/autostart.method`.
- If none work (or `/etc` is read-only), **the current boot still works** and the install still counts as successful; for boot autostart use your existing persistence mechanism to run
  `sh /install-dir/bin/start-tailscaled.sh` after boot (later re-run `sh /install-dir/bin/enable-autostart.sh` to retry). If the run dir is writable the installer tries to create a runit service; runit on a read-only rootfs needs the existing persistent USB trigger chain or boot hook to restore the exec bind before running that script.
- If a `noexec` directory relies on a `/tmp` bind mount, **a full reboot clears the mount**; then installing only the runit service is not enough — you must restore the bind before start, or `start-tailscaled.sh` fails with `Permission denied`.
- The car's **process stops after sleep**, Tailscale unreachable; on wake / power it relies on autostart to recover. To stay online long-term you must keep the car awake (parked battery drain, not recommended long-term).
- OTA may clear the install dir or fix the root hole; after an upgrade run `status.sh` to check, reinstall if needed.

## 5. Security notes

- `tailscaled` runs as root and Tailscale SSH can log in as root: enable 2FA on the Tailscale account, narrow the ACL to yourself only, and `$TS down` or uninstall when not in use.
- Don't write the auth key into scripts, repos or long-lived files; this tool passes it only as an environment variable at execution and never writes it to disk. Revoke it in the console immediately after use.
- Don't expose Tailscale Funnel to the public internet; `tailscale serve` is tailnet-only.
- Install and debug only while parked and safe; don't operate the car or restart car services while driving.

## 6. Troubleshooting FAQ

| Symptom | Fix |
| --- | --- |
| `tailscale up` reports `invalid key` / `API key does not exist` | key mistyped, expired or already used → make a new one-time key and retry: `$TS up --hostname=… --ssh --auth-key=…` |
| `up` hangs / times out | car can't reach `controlplane.tailscale.com`; switch network (Wi-Fi / hotspot) and retry; without a key, open the `https://login.tailscale.com/a/…` link from the logs in a browser to authorize |
| Can't find a writable persistent dir | `cat /proc/mounts` to see which partition is writable and not tmpfs; `TS_DIR=/your/dir sh install.sh …` |
| `--mode kernel` fails to start | no `/dev/net/tun` or kernel unsupported → use default `userspace` |
| Start failure reason | the installer prints the log tail; full log at `install-dir/log/tailscaled.log` |
| Port 1055 occupied | `TS_PROXY_PORT=0` disables the local proxy, or `TS_PROXY_PORT=1056` changes the port |
| `ssh root@tesla-mcu` refused | confirm `--ssh` at install; the ACL `ssh` rule allows `root` to reach the device (tagged devices must be written explicitly, see above); confirm the device name in `ts` |
| Lost contact after car reboot | check `autostart.method` is not `none` (section 4); run `start-tailscaled.sh` manually or via your persistence mechanism |
| Want to change version | `sh install.sh --version 1.106.6 --force --auth-key …` |