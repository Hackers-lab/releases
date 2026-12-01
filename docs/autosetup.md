# Auto Setup WBTOOLS

All-in-one Windows deployment assistant (Windows 7 – Windows 11, 32-bit & 64-bit) for automating fresh workstation setup.

## Features

- **Ethernet IPv4 Configuration:** Enter your `10.x.x.x` IP address; Gateway (`.1`), Subnet Mask (`255.255.255.0`), and DNS servers (`10.251.33.80`, `10.251.33.90`) are auto-filled. If already configured to standard settings, it displays the current IP as `[Configured]` and greys out the field.
- **Java 7 & 8 (CRM):** Automatically installs the matching 32-bit/64-bit Java 7 & Java 8 runtimes and adds the CRM security exception (`exception.sites`).
- **SAP GUI 7.40 & 8.0 + Profiles:** Choose SAP GUI 7.40 or 8.0 (64-bit), silently install, and configure `saplogon.ini` (ERP & ISU), `SapLogonTree.xml`, and the `Enjoy` theme.
- **Microsoft Office:** Choose suite version (2024, 2021, 2019, or Microsoft 365) and select individual apps (Word, Excel, PowerPoint, Outlook, Access, OneNote, Publisher).
- **Vidyut Manchitra (XVMD) & RealVNC Viewer / Server (5.3.1):** One-click installation with desktop shortcuts and server-only VNC deployment.
- **Optional Tools:** Expandable section for SpotImageViewer, NetSplitter, and Estimator (Windows 10/11).
- **Installed Version Detection & Inline Uninstall:** Detects already-installed apps with version badges (e.g., `Installed v8.0`, `Installed v20.74`) and provides an **Uninstall** button beside them for quick updates or reinstalls.
- **Online & Offline Modes:** Download directly from server, save standalone installers (`⬇` or **Download All**), or toggle to **Offline** to browse local/USB packages.

## Quick Start

1. Run `Auto_Setup_WBTOOLS_v1.0.6.exe` (automatically requests Administrator privileges).
2. Enter your `10.x.x.x` IP address (if not already configured).
3. Select the components you want to install (or toggle any item to **Offline** to use local/USB installers).
4. Click **Install Selected** and monitor progress in the status bar or **Log**.
