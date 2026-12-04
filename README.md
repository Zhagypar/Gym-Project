# Gym Project (GymMobile)

A mobile app for **iPhone (iOS)** and **Android**, built with .NET MAUI (C# and XAML).
One codebase, two apps.

This guide is written for someone who is **not a programmer**. Follow the steps in order and copy-paste the commands exactly. It assumes a **Mac** (Apple Silicon or Intel) with **VS Code**.

> Time needed: about 1-2 hours the first time, mostly downloads. You need roughly **40 GB of free disk space** (Xcode alone is large).

---

## 0. What you are about to install

| Tool | What it is for |
|---|---|
| Homebrew | Installs other tools from the Terminal |
| .NET 10 SDK + MAUI workload | Builds the app |
| Xcode | Apple's builder and the **iPhone simulator** (required for iOS) |
| Java JDK 21 + Android SDK | Builds the Android version |
| Android emulator | A virtual Android phone on your Mac |
| VS Code + extensions | The editor you use to run and change the app |

---

## 1. Open the Terminal

Press `Cmd + Space`, type **Terminal**, press Enter. All commands below go in there.

## 2. Install Homebrew

Official page: https://brew.sh

Paste the install command from that page, run it, and **follow the final "Next steps" it prints** (it asks you to run two extra commands). Then check:

```bash
brew --version
```

## 3. Install the .NET 10 SDK

Download the installer for your Mac from https://dotnet.microsoft.com/en-us/download/dotnet/10.0
(choose **SDK**, and **Arm64** for Apple Silicon M1/M2/M3/M4, or **x64** for Intel Macs). Open it and click through.

Check (open a **new** Terminal window first):

```bash
dotnet --version
```

It should print `10.0.x`.

Then install the MAUI workload:

```bash
sudo dotnet workload install maui
```

Enter your Mac password when asked (nothing shows while you type, this is normal).

## 4. Install Xcode (needed for iOS)

1. Open the **App Store**, search **Xcode**, install it (about 10+ GB).
   https://apps.apple.com/app/xcode/id497799835
2. Open Xcode **once** and accept the license and any extra components it offers.
3. Then run these in Terminal:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
sudo xcodebuild -license accept
```

4. In Xcode go to **Settings > Components** (or **Platforms**) and install an **iOS Simulator** runtime if none is installed.

A free Apple ID is **not** needed for the simulator. It is only needed for a real iPhone, and publishing to the App Store requires a paid Apple Developer account ($99/year).

## 5. Install Java (JDK 21) for Android

```bash
brew install --cask microsoft-openjdk@21
```

Check:

```bash
java -version
```

It should say version 21.

## 6. Install VS Code and the extensions

Install VS Code: https://code.visualstudio.com/download

Then install these extensions (click each link, then **Install**; or search the name in the VS Code Extensions panel, `Cmd + Shift + X`):

| Extension | Needed? | Link |
|---|---|---|
| **.NET MAUI** | Required | https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.dotnet-maui |
| **C# Dev Kit** | Required | https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit |
| **C#** | Required | https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp |
| **EditorConfig for VS Code** | Recommended (keeps code formatting consistent) | https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig |
| **Claude Code** | For "vibe coding" with Claude | https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code |

The first three need to be **up to date**. If the MAUI extension says it is "running with limited functionality", update C# and C# Dev Kit.

Sign in to Claude from the Claude Code panel when it asks.

## 7. Get the project

```bash
cd ~/Desktop
git clone https://github.com/almas-kai/Gym-Project.git
```

If it says the repository is private or not found, ask the project owner to invite you on GitHub.

Open it in VS Code: **File > Open Folder** and pick the **Gym-Project** folder (the one that contains `GymMobile` and `README.md`).

Click **Yes, I trust the authors** if asked.

## 8. Set up Android inside VS Code

The MAUI extension can install most of the Android parts for you.

1. Press `Cmd + Shift + P` and run **.NET MAUI: Configure Android**.
2. Choose **Analyze and Configure Android Environment** and follow the instructions. It checks the Java and Android SDK and offers to install what is missing.
3. Make sure these end up installed: Android platform **36**, build-tools **36.0.0**, platform-tools, command-line tools **19.0**, and the emulator.
4. Press `Cmd + Shift + P`, run **.NET MAUI: Create Android Emulator**, and create a phone (for example a Pixel).

> **Important on Apple Silicon Macs (M1/M2/M3/M4):** the emulator must use the **arm64** system image (`arm64-v8a`). An `x86_64` image will not work well. On an Intel Mac use `x86_64`.

If the extension can't set it up, here is the manual way. Install the Android command-line tools:

```bash
brew install --cask android-commandlinetools
```

Then (Apple Silicon version; on Intel replace `arm64-v8a` with `x86_64`):

```bash
sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0" "emulator" "system-images;android-36;google_apis;arm64-v8a"
sdkmanager --licenses
```

## 9. Set up iOS inside VS Code

1. Press `Cmd + Shift + P` and run **.NET MAUI: Configure Apple** (or similar wording) and follow it. It checks Xcode and the simulator.
2. Make sure at least one iPhone simulator exists (Xcode > Window > Devices and Simulators > Simulators).

## 10. Run the app

1. Press `Cmd + Shift + P`, run **.NET MAUI: Pick Debug Target** (or use the target picker in the VS Code status bar at the bottom).
2. Choose **iOS** and an iPhone simulator, **or** **Android** and your emulator.
3. Press **F5**.

The first run takes several minutes (it builds everything). After that it is much faster. The phone window opens and the app appears.

### iOS and Android at the same time

VS Code runs **one target per F5**. To see both at once:

1. Run F5 with the iPhone simulator selected and leave it open.
2. Switch the target to Android (step 1 above) and press F5 again.

Both virtual phones stay open side by side. You can also run each from a Terminal in the project folder, one terminal per phone:

```bash
dotnet run --project GymMobile -f net10.0-ios
dotnet run --project GymMobile -f net10.0-android
```

(Each command asks you which device to use if more than one is available.)

---

## Working on the app with Claude

Open the Claude panel in VS Code and describe what you want in plain words, for example:

> "Add a screen listing workouts, with a button to add a new one."

After Claude makes a change, press **F5** to see it on the phone. If something breaks, copy the error message back to Claude and say what you did.

Good habits:
- Make small requests, one at a time.
- Run the app after every change.
- Commit working versions in Git so you can go back (ask Claude: "commit my changes").

---

## Project layout

```
Gym Project/
├── GymMobile/                 the app
│   ├── GymMobile.csproj       project settings (targets: Android + iOS only)
│   ├── MauiProgram.cs         app start-up
│   ├── App.xaml / AppShell.xaml / MainPage.xaml   screens (XAML = layout)
│   ├── *.xaml.cs              the code behind each screen (C#)
│   ├── Platforms/Android/     Android-specific files
│   ├── Platforms/iOS/         iOS-specific files
│   └── Resources/             icons, fonts, images, colors
├── .editorconfig              code formatting rules
└── README.md                  this file
```

This project targets **iOS (15+) and Android (5.0 / API 21+) only**. Windows and macOS desktop targets were removed on purpose.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| `dotnet: command not found` | Close and reopen Terminal. If still failing, reinstall the .NET SDK (step 3). |
| MAUI extension says "limited functionality" | Update the **C#** and **C# Dev Kit** extensions, then `Cmd + Shift + P` > **Developer: Reload Window**. |
| F5 says it can't find a debug adapter for `dotnet` | `Cmd + Shift + P` > **Preferences: Open User Settings (JSON)**. If it contains `"dotnet.preferCSharpExtension": true`, change it to `false` (or delete that line), then reload the window. |
| `XA5300: The Android SDK directory could not be found` | Android SDK not installed or not found. Redo step 8. Then set `ANDROID_HOME`, e.g. add `export ANDROID_HOME="$HOME/Library/Android/sdk"` to `~/.zshrc`, and open a new Terminal. |
| Android build says Java is missing/wrong | Redo step 5. Check `java -version` shows 21. |
| iOS build fails mentioning Xcode | Open Xcode once, accept the license, run the three commands in step 4. Check the Xcode version is supported by the MAUI extension (it reports this in **.NET MAUI: Configure Apple**). |
| No devices available | Start the emulator or simulator first, or pick one with **Pick Debug Target**. |
| Android emulator is extremely slow | Wrong image type. On Apple Silicon use the `arm64-v8a` image (step 8). |
| Emulator not found / won't start | Re-run **.NET MAUI: Create Android Emulator**. |
| Anything else | Copy the full error text and paste it to Claude. |

---

## Useful links

- .NET MAUI documentation: https://learn.microsoft.com/dotnet/maui/
- .NET MAUI + VS Code setup: https://learn.microsoft.com/dotnet/maui/get-started/installation?tabs=visual-studio-code
- .NET downloads: https://dotnet.microsoft.com/en-us/download
- Xcode: https://developer.apple.com/xcode/
- Android Studio / SDK downloads: https://developer.android.com/studio
- Claude Code in VS Code: https://docs.claude.com/en/docs/claude-code/ide-integrations
