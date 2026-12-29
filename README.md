# KVM Switch — Software KVM over LAN

Share one keyboard and mouse across multiple Windows PCs on the same network. No hardware KVM box needed.

![Windows](https://img.shields.io/badge/Windows-10%2F11-blue?logo=windows)
![.NET](https://img.shields.io/badge/.NET-8.0-purple?logo=dotnet)
![C#](https://img.shields.io/badge/C%23-WPF-green?logo=csharp)

---

## What it does

- One click sends your physical keyboard and mouse to another PC on your network
- One click brings it back
- Supports as many machines as you like — just add their IPs
- Works with gaming mice including side buttons (back / forward)
- Emergency hotkey **Ctrl + Alt + Home** releases control instantly if anything goes wrong

---

## Screenshot

```
┌─────────────────────────────────────────┐
│  KVM Switch                        ─  ✕ │
├─────────────────────────────────────────┤
│  ● My PC                     ⚙ Rename  │
│  192.168.1.100:5000                     │
├─────────────────────────────────────────┤
│  OTHER DEVICES          + Add Device   │
│                                         │
│  ● Laptop                               │
│    192.168.1.101:5000                   │
│    [ Use on this device ]  [ ✕ ]        │
│                                         │
├─────────────────────────────────────────┤
│  ● Controlling — Ctrl+Alt+Home to release│
└─────────────────────────────────────────┘
```

---

## How to use

### Setup (do once on every machine)

1. Download `KVMSwitch.exe` from [Releases](../../releases)
2. Run it — you will be asked to name this machine (e.g. `PC` or `Laptop`)
3. Click **+ Add Device** and enter the IP address and port of the other machine
4. Allow the app through Windows Firewall when prompted (or see [Firewall](#firewall) below)
5. Repeat on the other machine, adding this machine's IP

### Switching

| You want to… | Do this |
|---|---|
| Use your keyboard and mouse on the **Laptop** | On the **PC**, click **Use on this device** next to Laptop |
| Bring keyboard and mouse back to the **PC** | On the **Laptop**, click **Use on this device** next to PC |
| Emergency release (stuck with no control) | Press **Ctrl + Alt + Home** on the controlling machine |

The green dot next to your device name means you are currently the controller.

---

## How it works

```
 PC (Controller)                    Laptop (Client)
 ┌─────────────────┐                ┌─────────────────┐
 │  Physical        │   TCP/5000     │                 │
 │  keyboard+mouse ─┼───────────────►  Injects events │
 │                  │  mouse_move    │  via SendInput  │
 │  Hook captures   │  key           │                 │
 │  all input,      │  mouse_click   │  Cursor moves,  │
 │  suppresses it   │                │  keys type      │
 │  locally         │◄───────────────┤                 │
 └─────────────────┘  you_are_client └─────────────────┘
```

- Each machine runs a TCP server on port 5000 and also connects outbound to every configured peer
- The **controller** installs a low-level Windows hook (`SetWindowsHookEx`) on a dedicated STA thread with a message pump. All input is captured, suppressed locally, and forwarded as JSON over TCP
- The **client** receives those events and replays them via `SendInput`
- Switching sends a `you_are_client` message to all peers — every machine stops capturing simultaneously
- The controller's cursor is frozen at screen center so it never hits an edge and stops producing movement deltas

---

## Building from source

### Requirements

- Windows 10 or 11
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Visual Studio 2022 (optional)

### Build

```bash
git clone https://github.com/yourname/kvm-switch.git
cd kvm-switch/KVMSwitch
dotnet build -c Release
```

### Run

```bash
dotnet run
```

### Publish a portable single .exe (no .NET install needed on target)

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o dist
```

The output `dist\KVMSwitch.exe` can be copied to any Windows x64 machine and run directly.

---

## Firewall

Open **TCP port 5000** inbound on every machine. Run as Administrator:

```
netsh advfirewall firewall add rule name="KVMSwitch" dir=in action=allow protocol=TCP localport=5000
```

Or allow it through **Windows Defender Firewall → Advanced Settings → Inbound Rules → New Rule → Port → TCP 5000**.

---

## Configuration

`config.json` lives next to the exe and is updated automatically by the UI:

```json
{
    "this_device_name": "My PC",
    "listen_port": 5000,
    "peers": [
        { "name": "Laptop", "ip": "192.168.1.101", "port": 5000 }
    ]
}
```

To reset the device name, delete `config.json` and restart — the app will prompt you again.

---

## Project structure

```
KVMSwitch/
├── App.xaml / .cs              WPF app entry point and global styles
├── MainWindow.xaml / .cs       Main window
├── DeviceCard.xaml / .cs       Device list card component
├── AddPeerDialog.xaml / .cs    Add device popup
├── InputDialog.xaml / .cs      Text input popup
├── SwitchController.cs         Core switching logic
├── Log.cs                      File logger (kvmswitch.log)
├── Models/
│   ├── DeviceEntry.cs          Peer device data model
│   └── AppConfig.cs            config.json read/write
├── Network/
│   ├── NetworkProtocol.cs      JSON message types
│   ├── PeerConnection.cs       TCP socket wrapper
│   ├── InputServer.cs          Inbound TCP server
│   └── OutboundClient.cs       Outbound TCP client with auto-reconnect
└── Input/
    ├── InputCapturer.cs        Low-level Windows hook (dedicated STA thread)
    └── InputInjector.cs        SendInput injection
```

---

## Supported input

| Input | Supported |
|---|---|
| Mouse movement | ✅ Relative delta forwarding |
| Left / Right / Middle click | ✅ |
| Side buttons (Back / Forward) | ✅ |
| Scroll wheel | ✅ |
| All keyboard keys | ✅ |
| Media keys / special keys | ✅ |

---

## Troubleshooting

**App closes immediately on startup**
Delete `config.json` next to the exe and restart.

**Green dot but no movement on the other machine**
Make sure port 5000 is open on both machines (see [Firewall](#firewall)).

**Input hook not working (nothing captured)**
Run the app as Administrator — some system-level apps require elevated hooks.

**Stuck with no control on any machine**
Press **Ctrl + Alt + Home** on the machine that is currently the controller. If you can't reach that machine, the watchdog will automatically release after 5 seconds of no peer connection.

**Side buttons trigger wrong actions**
Update to the latest version — X button (back/forward) support was added with correct `MOUSEEVENTF_XDOWN`/`MOUSEEVENTF_XUP` injection.

---

## Notes

- Mouse movement uses relative deltas so screen resolutions do not need to match
- The controlling machine's cursor is hidden at screen center — this is intentional so movement never stops at a screen edge
- The app auto-reconnects if a peer reboots or the network drops
- All communication is unencrypted — use only on a trusted local network

---

## License

MIT
