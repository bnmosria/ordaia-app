# Ordaia

Ordaia is an order and till system for restaurants: waiters take orders on their phones, the kitchen and the bar get the tickets, and the owner closes the day. It runs on one Windows PC in the restaurant, and everybody opens it in a web browser on the restaurant's network.

This page has the downloads.

## Install on a new PC

1. Download **[OrdaiaSetup.exe](https://github.com/bnmosria/ordaia-app/releases/latest/download/OrdaiaSetup.exe)**.
2. Double-click it and answer **Yes** to the administrator question. Windows may warn that the program is from an unknown publisher: choose **More info**, then **Run anyway**.
3. Setup downloads the newest release, checks its signature and checksum, and installs everything: its own database, the Ordaia service, the update service and the firewall rule for the web address. The window shows each step and stays open at the end.
4. At the end Notepad shows the **first administrator's login** (user name, password and a recovery token). Keep it, for example in a password manager: it cannot be shown again. Then press **Enter** in the setup window.
5. Open `http://localhost:8080` in a browser and sign in. The window also lists the addresses for the other devices in the network.

You need Windows 10 or 11 (64-bit), administrator rights and an internet connection for the installation. Nothing else has to be installed first. Options such as another port go behind the file name, for example `OrdaiaSetup.exe -Port 8081`.

## Update

An administrator clicks **Update** on the admin page when a newer release is available. The update makes a database backup first, installs the new version and goes back to the old one if something fails. Ordaia is unavailable for a short moment.

## Remove

Run `C:\Ordaia\install\OrdaiaUninstall.exe`. It removes the services and the firewall rule, then asks whether the data (database, settings, backups) goes too: press **Enter** to keep it, or type `DELETE` to delete everything. Kept data is found again by a later install.

## Without the setup program

Every release also has `ordaia-<version>-win-x64.zip` with a signed `manifest.json` and `manifest.json.sig`. Unpack the zip anywhere and double-click `install.cmd` (and `update.cmd` for a new version later). This is useful for a PC that cannot reach the internet during setup.

## Checking a download

`manifest.json` holds the SHA-256 checksum of the zip and is signed with the key whose public part is in the package (`release-signing.pub.pem`). `OrdaiaSetup.exe` and the update service check both before anything is installed.

## Where things are

Everything lives in `C:\Ordaia`: the program versions, the database, the settings, the logs and the backups. Releases are listed under **Releases** on this page.
