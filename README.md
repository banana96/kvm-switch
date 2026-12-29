[Uploading README.md…]()
# KVM Switch

**One keyboard. One mouse. Multiple PCs. Zero extra hardware.**

![Windows](https://img.shields.io/badge/Windows-10%2F11-blue?logo=windows)
![Platform](https://img.shields.io/badge/Platform-x64-blue)
![Portable](https://img.shields.io/badge/Portable-No%20installation-green)

KVM Switch is a lightweight Windows application that allows you to share a single keyboard and mouse across multiple computers connected to the same local network (LAN). Each computer uses its own monitor.

## Features

- One-click switching between computers
- Multiple device support
- Keyboard and mouse sharing over LAN
- Gaming mouse side-button support
- Automatic reconnection
- Emergency release hotkey
- Portable executable — no separate .NET installation required for the self-contained version

## Download

[**Download KVM Switch from GitHub Releases**](https://github.com/banana96/kvm-switch/releases/latest)

Download `KVMSwitch.exe` from the Assets section of the release.

## System Requirements

- Windows 10 or Windows 11 (64-bit)
- Computers connected to the same local network via Wi-Fi or Ethernet
- TCP port 5000 accessible between devices

## How to Use

### 1. Set up each computer

1. Copy `KVMSwitch.exe` to each computer you want to control.
2. Run the application on each computer.
3. Enter a unique device name, such as `Desktop` or `Laptop`.
4. Allow the application through Windows Firewall on private networks when prompted.

### 2. Find your IP address

1. Press `Windows + R`.
2. Type `cmd` and press Enter.
3. Type `ipconfig` and press Enter.
4. Find the IPv4 Address under your active Wi-Fi or Ethernet adapter.

### 3. Add your devices

<img width="471" height="491" alt="screen shot" src="https://github.com/user-attachments/assets/e6108f86-439e-48ea-b7ab-4dfcd4db408d" />


1. Open KVM Switch on your first computer.
2. Click **+ Add Device**.
3. Enter the other computer's IP address and port `5000`.
4. Save the device.
5. Repeat on the other computer using the first computer's IP address.

### 4. Switch between computers

| Action | Instructions |
| --- | --- |
| Control another computer | Click **Use on this device** next to its name. |
| Return to your original computer | Select the original computer in the application on the currently controlled computer. |
| Emergency release | Press **Ctrl + Alt + Home** on the physical keyboard connected to the controlling computer. |

## Supported Input

| Input | Supported |
| --- | --- |
| Mouse movement | Yes |
| Left, right and middle click | Yes |
| Mouse scroll wheel | Yes |
| Back and forward mouse buttons | Yes |
| Standard keyboard input | Yes |
| Media and special keys | Supported; behavior may vary |

## Troubleshooting

**Devices cannot connect:** Ensure both computers are on the same trusted local network, verify their IP addresses and allow TCP port 5000 through Windows Firewall on private networks.

**Keyboard or mouse is stuck:** Press `Ctrl + Alt + Home` on the controlling computer's physical keyboard.

**Application closes on startup:** Close the application, delete `config.json` next to the EXE if present, and restart. This resets saved settings.

**Input does not work in elevated applications:** Windows may restrict input injection into applications running with higher privileges.

## Security Notice

Network communication is unencrypted. Use KVM Switch only on trusted private local networks. Do not expose TCP port 5000 to the internet or use the application on untrusted public Wi-Fi.

## Feedback and Support

Report bugs, request features or share feedback through [GitHub Issues](https://github.com/banana96/kvm-switch/issues).

---

**KVM Switch — Simplify your multi-PC workspace.**
