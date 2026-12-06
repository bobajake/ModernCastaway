# ModernCastaway
Johnny Castaway for Arch Linux and 64-bit Windows
================================================

This package combines Open Scrantic 0.6.1 with the original Johnny Castaway
1.01 files extracted from your installer. Extract the entire ZIP into a
writable folder. The original files hold the art, audio and animations.
The Open Scrantic builds use them to run Johnny Castaway on current systems.

Arch Linux (x86-64)
-------------------
Open a terminal in this folder and run:

    chmod +x open-scrantic-linux-x64
    ./open-scrantic-linux-x64 --fullscreen

Press Esc to exit. Omit --fullscreen for a window. The Linux build launches
on demand and requires glibc 2.43 or newer. If libasound.so.2 is missing,
install Arch's alsa-lib package. The --sounds=0 option mutes playback.

Windows 10 or 11 (x64)
----------------------
Double-click open-scrantic-windows-x64.exe to launch in a window.

To set it as the idle screen saver, open PowerShell as administrator
and change to this extracted folder. Run these commands:

    $assetDir = Join-Path $env:APPDATA 'OpenScrantic'
    New-Item -ItemType Directory -Path $assetDir -Force | Out-Null
    Copy-Item -LiteralPath '.\SCRANTIC.SCR', '.\RESOURCE.MAP', '.\RESOURCE.001' -Destination $assetDir
    Copy-Item -LiteralPath '.\open-scrantic-windows-x64.scr' -Destination "$env:SystemRoot\System32\OpenScrantic.scr"

Run control desk.cpl,,@screensaver from Win+R. Select OpenScrantic, set
the idle wait time and click Preview. If you used a different Windows
account to elevate, copy the three original files into the everyday
account's %APPDATA%\OpenScrantic folder as well.

The upstream Windows builds are unsigned. The engine can write your
settings and story progress to SCRANTIC.INI in the asset folder.

Project and release
-------------------
https://github.com/glauberlima/open-scrantic/releases/tag/v0.6.1
See LICENSE-Open-Scrantic.txt for the engine license.
