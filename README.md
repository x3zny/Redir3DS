![Redir3DS banner](assets/banner.png)

# <img src="assets/icon.png" width="32" alt=""> Redir3DS

A Windows InputRedirection client for the Nintendo 3DS, written in C# and WPF.
Use an Xbox controller on your PC to play on your console over Wi-Fi.

> Redir3DS is still in early development. Expect missing features and the occasional bug.

## Features

- Xbox (XInput) controller support: buttons, both sticks, ZL and ZR
- Mouse-controlled touchpad with an optional PNG, JPG or GIF background
- Button mapping, Y axis inversion, A/B and X/Y swap
- Home, Power and long-press Power
- Dark, translucent interface with optional smooth window effects
- Packet log for debugging connection and input problems
- Settings saved automatically to `settings.json`

## Comparison

| | Redir3DS | Other Apps |
|---|---|---|
| Windows | ✅ | ✅ |
| Linux / macOS | ❌ | ✅ |
| Controllers | Xbox (XInput) | XInput on Windows, evdev on Linux |
| Multiple controllers at once | ❌ (first one only) | ✅ (inputs combined) |
| Dark sidebar UI | ✅ | ❌ |
| Custom touchpad image/GIF | ✅ | ❌ |
| Packet log | ✅ | ❌ |
| Android | Planned | ❌ ([community port](https://github.com/JambonBeurreMan/InputRedirectionClient-Qt-Android) exists) |

## Requirements

**Console**
- A Nintendo 3DS or 2DS family system running [Luma3DS](https://github.com/LumaTeam/Luma3DS) 8.0 or newer
- Wi-Fi connection

**PC**
- Windows 10 or 11
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (not needed for self-contained builds)
- An Xbox or other XInput controller (optional if you only use the touchpad and on-screen buttons)
- A network connection that can reach the console (the PC may be wired)

## How to use

### 1. Prepare the console
1. Connect the 3DS to your network.
2. Open the Rosalina menu (default: `L + D-Pad Down + Select`).
3. Choose **Miscellaneous options**, then **Start InputRedirection**.
4. Note the console's IP address. You can find it in your router's list of connected devices.
5. Close the menu.

### 2. Connect from the PC
1. Plug in or pair your controller.
2. Start Redir3DS.
3. On the **Controller** page, enter the console IP address.
4. The status under the app name changes to `Sending · Xbox`. This means packets are leaving your PC; the console does not send a confirmation.

### 3. Adjust it
- **Button mapping:** pick a controller button for each 3DS action and press **Save**. Home, Power and Touch 1/2 are unassigned by default.
- **Touch 1 / Touch 2:** bind a controller button to a fixed point on the touchscreen (X 0–320, Y 0–240).
- **Settings:** touchpad background, opacity, always on top, axis inversion, button swaps and window effects.
- **Logs:** see what was sent and when.

Everything is saved automatically next to the app:

```
Redir3DS.exe
settings.json    IP, mappings and preferences
images/          copies of your touchpad backgrounds
```

### Troubleshooting

| Problem | What to try |
|---|---|
| Console does not react | Check the IP and make sure InputRedirection is started |
| Status says `Sending · no pad` | Reconnect the controller; it must work as an XInput device |
| Input lag | Move closer to the router and use a wired connection for the PC |
| Works at home, not at school or a hotel | The network probably blocks device-to-device traffic |

> InputRedirection has no password or encryption. Do not expose UDP port 4950 to the internet.

## Build from source

You need [Git](https://git-scm.com/downloads) and either:
- the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), or
- Visual Studio 2022 with the **.NET desktop development** workload

### Command line
```bash
git clone https://github.com/YOUR_USERNAME/Redir3DS.git
cd Redir3DS
dotnet restore
dotnet run -c Release
```

### Visual Studio
1. Clone the repository and open the `.csproj` or solution file.
2. Wait for NuGet to restore `XamlAnimatedGif`.
3. Select **Release** and press `F5`.

### Standalone .exe
```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```
The result is in `bin/Release/net8.0-windows/win-x64/publish/`. It runs without installing .NET.

## Project structure

```
Core/             packet format, UDP sending, log formatting
Input/            shared controller state and interface
Input/Mapping/    button mapping
Input/Xbox/       XInput support
assets/           banner and icons
MainWindow.xaml   user interface
```

## Roadmap

### Next
- [x] Save IP address, mappings and settings
- [ ] Adjustable stick dead zone
- [ ] Controller picker for multiple pads
- [ ] First downloadable release

### Controllers
- [ ] PlayStation (DualShock 4, DualSense)
- [ ] Nintendo Switch Pro Controller
- [ ] Keyboard input

### Customization
- [ ] Themes and accent colors
- [ ] Mapping profiles per game
- [ ] Resizable touchpad
- [ ] Custom app background

### Quality of life
- [ ] Recent IP addresses
- [ ] Minimize to tray
- [ ] Input viewer showing pressed buttons and sticks

### Later
- [ ] Android client

## Credits

- [InputRedirectionClient-Qt](https://github.com/TuxSH/InputRedirectionClient-Qt) by TuxSH (MIT License), which Redir3DS is based on
- [XamlAnimatedGif](https://github.com/XamlAnimatedGif/XamlAnimatedGif) for GIF playback
