# Getting Started

## Using desktop and Android SDLPal
**Please prepare the original PAL game resources (including files such as fbp.mkf). This project is a multi-platform solution for using PAL game resources, and can NOT provide PAL game resources!**
1. **Windows Desktop Edition**
Download sdlpal-win32-mingw.zip or sdlpal-win32-msvc.zip (The latter depends on the MSVC runtime. If you don't know much about this, please use the former), first unzip sdlpal.exe to the PAL game directory and run sdlpal.exe. In the "SDL PAL Launcher" window, click the "Launch Game" button below to enter the game.
2. **Android version**
Download sdlpal-release.apk to install it on your Android device. Copy the PAL game directory to the Android device's built-in storage. Run SDLPal, press "BROWSE" in the first item of "Pal Settings" page, then navigate to the PAL game directory and press "OK". In the "Pal setting" page slide the page to the bottom, click the last button "FINISH", click the "OK" button to enter the game.
3. **macOS version**
Download sdlpal-macos.dmg and mount it, copy the Pal.app to the PAL game directory and run it.
4. **Linux version**
Download sdlpal-linux, copy it to the PAL game directory, and run it with executable permissions.

## Using iOS and UWP versions of SDLPal (more complicated steps)
1. **iOS version**
Install sdlpal-impactor.ipa by installing a non-AppStore application (please find the detailed steps yourself). Connect your iOS device to iTunes and **copy all files from PAL game directly to the shared directory of SDLPAL APP via iTunes file sharing** (please refer to [https://support.apple.com/zh-cn/HT201301] (https://support.apple.com/en-us/HT201301)).
2. **UWP version**
Open Settings > Update & Security > For Developers, switch to Developer Mode and confirm. Download sdlpal-uwp.zip and extract it to UWP device storage. Right click on Add-AppDevPackage.ps1 and select "Run with PowerShell" > click "Open". In the pop-up PowerShell window, confirm the installation according to the prompts (if the step of installing the certificate triggers the UAC prompt, please confirm it). Once you are done, you can find SDLPal in the Windows Apps and launch it. Please refer to the Android version settings for the settings afterwards. After completing the settings, you need to find SDLPal again in the Windows APPs and start it again.

## Using other platform versions of SDLPal
Please refer to the “Getting Started” section and README.md to use the homebrew software of the corresponding platform.