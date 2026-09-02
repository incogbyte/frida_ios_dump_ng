# frida-ios-dump-ng

Pull a decrypted IPA from a jailbroken device and extract `.ipa` files from jailbroken iOS devices using Frida 17+. Supports metadata analysis, and IPA comparison (Work in progress).

> **Note:** This project was inspired by [frida-ios-dump](https://github.com/AloneMonkey/frida-ios-dump). I created `frida-ios-dump-ng` to address stability issues, improve performance with  async techniques, and add new features like metadata analysis and diffing.
> Thanks to [AloneMonkey](https://github.com/AloneMonkey) for the inspiration and the original tool and [Frida](https://frida.re/) for the amazing framework.

## Features
- **Installed App Discovery**: Merges Frida application enumeration with an `LSApplicationWorkspace` fallback so more installed apps show up in the selection menu.
- **Safer Spawn Workflow**: When the target is not running, the tool can spawn it, dump the decrypted binary first, and only then resume the app.
- **RASP-Friendly Pause Window**: Delay `resume` for up to 20 seconds with `--pause` to buy time for hooks or manual preparation.
- **Metadata Analysis**: Extracts Info.plist, entitlements, and provisioning profiles (`--metadata`).
- **Full Data Extraction**: Dumps not just the binary but the entire app data container (`--app-data`).
- **IPA Diff**: Compare two IPA versions to see file changes, permission updates, and entitlement differences (`--diff`).
- **Structured Logging**: Detailed logs with configurable verbosity levels (`-v`, `-vv`).

## Requirements

- Python 3.9+
- Jailbroken iOS device
- `frida-server` (tested with **Frida 17+**) running on the device
- OpenSSH (optional, but recommended for faster transfers)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/incogbyte/frida-ios-dump-ng.git
   cd frida-ios-dump-ng
   ```

2. Create a virtual environment and install dependencies:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

## Usage

```bash
python3 extract.py -h                                                                                                                                           
usage: extract.py [-h] [-f SPAWN] [--pid PID] [-o OUTPUT] [--app-data] [--metadata] [--diff IPA1 IPA2] [--no-resume] [--pause PAUSE] [-U] [-H HOST] [-P PORT] [-u USERNAME] [-p PASSWORD] [--workers WORKERS] [-v] [-q]
                  [--log-file LOG_FILE]
                  [target]

Extract a decrypted IPA from a jailbroken iOS device using Frida.

positional arguments:
  target               App name/bundle id to extract (attach if running, otherwise spawn)

options:
  -h, --help           show this help message and exit
  -f SPAWN             Spawn an app by name or bundle id
  --pid PID            Attach to an existing PID
  -o OUTPUT            Output IPA path
  --app-data           Dump the app data container to <AppName>-data
  --metadata           Show app metadata (Info.plist, entitlements) after extraction
  --diff IPA1 IPA2     Compare two IPA files and show differences
  --no-resume          Do not resume a spawned process (useful for crashy apps)
  --pause PAUSE        Keep a spawned app suspended for up to 20 seconds before resume
  -U                   Use USB device
  -H HOST              SSH host for the device
  -P PORT              SSH port (default 22)
  -u USERNAME          SSH username
  -p PASSWORD          SSH password
  --workers WORKERS    Number of parallel download workers (default 4)
  -v, --verbose        Increase verbosity (-v for verbose, -vv for debug)
  -q, --quiet          Suppress output except errors
  --log-file LOG_FILE  Write logs to file

```

### List and dump menu

```bash

python3 extract.py -U
Connection: USB
Transfer: Frida RPC
1) Calendar (com.apple.mobilecal) pid=1303 [running]
2) Files (com.apple.DocumentsApp) pid=799 [running]
3) Safari (com.apple.mobilesafari) pid=798 [running]
4) TrollStore (com.opa334.TrollStore) pid=800 [running]
5) App Store (com.apple.AppStore) pid=- [installed]
6) Ingresso Simples (com.fsnetwork.ingressosimples) pid=- [installed]
Select an app to extract: 6

```

The interactive selector expects the entry number, not the bundle id string.


### Basic Extraction

```bash
python3 extract.py <app.bundle.name>
```

If the app is not running, the tool now spawns it automatically after selection or name resolution.

Example:

```bash
python3 extract.py -U com.sympla.tickets
```

### Other Commands

#### 1. Metadata Analysis (`--metadata`)
Displays detailed app information including permissions, URL schemes, and all entitlements.

```bash
python3 extract.py -U -f com.apple.mobilenotes --metadata
```
*Output includes: Info.plist details, minimum iOS version, and a full list of entitlements.*

#### 1.1 Spawn Pause (`--pause`)
For spawned apps, the tool now keeps the process suspended long enough to dump the decrypted binary safely first. After that, `--pause` adds an extra delay before the app is resumed. This is useful when the app exits quickly because of RASP or jailbreak detection.

```bash
python3 extract.py -U --pause 10 com.fsnetwork.ingressosimples
```

Notes:

- `--pause` only applies when the tool needs to `spawn` the target.
- Valid range: `0` to `20` seconds.
- `--pause` cannot be combined with `--no-resume`.
- On Frida RPC transfers, the tool tries to switch file transfer to a stable system process before resuming the protected app.

#### 2. Full Data Extraction (`--app-data`)
Extracts the IPA **and** the app's data container (Documents, Library, etc.). Useful for forensic analysis or backups.

```bash
python3 extract.py -U -f com.whatsapp.WhatsApp --app-data
# Creates: WhatsApp.ipa AND WhatsApp-data/ folder
```

#### 3. Comparing IPAs (`--diff`)
Compare two IPA files to see what changed between versions. No device connection required.

```bash
python3 extract.py --diff v1.0.ipa v1.1.ipa
```
*Reports: File size changes, added/removed files, version bumps, and permission/entitlement changes.*


#### 5. SSH Transfer (Faster)
Use SSH/SFTP for file transfer while keeping Frida over USB. This is also the most reliable mode for apps that exit quickly after launch.

```bash
# Connect via USB for Frida, but use SSH (192.168.1.13) for data transfer
python3 extract.py -U -f com.example.app -H 192.168.1.13 -u mobile -p alpine
```

For RASP-heavy apps:

```bash
python3 extract.py -U -H 192.168.1.13 -u mobile -p alpine --pause 20 com.sympla.tickets
```

### Logging Options

- `-v`: Verbose output (informational logs)
- `-vv`: Debug output (timestamps, file/line info)
- `-q`: Quiet mode (errors only)
- `--log-file <file>`: Save logs to a file

```bash
python3 extract.py -U -f com.example.app -vv --log-file dump.log
```

## CLI Arguments

| Argument | Description |
|----------|-------------|
| `-f <target>` | Spawn an app (Bundle ID or Name) |
| `--pid <pid>` | Attach to a running process ID |
| `-o <path>` | Output IPA path |
| `-U` | Connect via USB |
| `-H <host>` | SSH host address |
| `--app-data` | Dump app data container (Documents, Library, etc.) |
| `--metadata` | Show Info.plist and Entitlements after dump |
| `--diff <f1> <f2>` | Compare two IPA files |
| `--workers <n>` | Number of download threads (default: 4) |
| `--no-resume` | Keep app suspended (avoids anti-jailbreak checks) |
| `--pause <seconds>` | Delay resume of a spawned app by 0 to 20 seconds |

## Troubleshooting

- **Frida attach timed out**: Use `-f` to spawn the app instead of attaching to a running one.
- **App not found in the installed app list**: Double-check the bundle id. For example, `com.sympla.tickets` is different from `com.sympla.ticket`.
- **Interactive selection says `Invalid selection`**: Enter the menu number, not the bundle id string.
- **App exits right after launch**: Try `--pause 20`. If the bundle transfer is still unstable, use SSH transfer with `-H/-u/-p`.
- **Connection refused**: Ensure `frida-server` is running on the device.
- **SSH errors**: Check if you can SSH into the device manually (`ssh mobile@IP`). If using a different port (e.g., 2222), specify it with `-P 2222`.
