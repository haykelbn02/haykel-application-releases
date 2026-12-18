# BenNasr RTU Simulator: Installation and User Guide

BenNasr RTU Simulator turns a Windows PC into a simulated RTU (Remote Terminal Unit).
SCADA systems, PLCs and test tools connect to it over the network and read and write simulated values. It supports these protocols:

| Protocol | Default TCP port |
|---|---|
| Modbus TCP | 502 |
| ROC Plus over TCP/IP | 4000 |
| DNP3 over TCP/IP (outstation) | 20000 |

You set up devices, registers and points in a web page. You can also watch live values and change them there.

---

## 1. Requirements

| Item | Requirement |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Disk space | About 30 MB |
| Web browser | Microsoft Edge, Google Chrome or Firefox (current version) |
| Administrator rights | Recommended, so the installer can open the Windows Firewall. Without them, install for your user only and see section 3. |
| Other software | None. Python and other runtimes are **not** needed. |
| Network ports | 502, 4000, 20000 (protocols) and 8080 (web page) must be free on this PC. Each one can be changed. |
| License key | Required. Supplied by Haykel Ben Nasr for this computer (see section 4). |

---

## 2. Install

You'll receive one of these files:

- **`BenNasrRTUSimulator-X.Y.Z-setup.exe`**: the installer (recommended).
- **`BenNasrRTUSimulator-X.Y.Z-portable.zip`**: no installation needed.

### Installer
1. Double-click `BenNasrRTUSimulator-X.Y.Z-setup.exe`.
2. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. This message appears because the installer isn't registered with Microsoft. The program is safe.
3. Choose **Install for all users** if you have administrator rights (recommended). This lets the installer open the Windows Firewall for you (step 4).
   **Install for me only** works without administrator rights, but then the firewall must be opened separately (see section 3).
4. Keep the proposed folder. Keep **Allow SCADA / PLC masters on other computers to connect** ticked. Tick **Create a desktop shortcut** if you want one.
5. Click **Install**, then **Finish**. The simulator starts.

The Start menu now has a **BenNasr RTU Simulator** folder. It holds:
- **BenNasr RTU Simulator**: starts the program.
- **Configuration folder**: opens the folder that holds your configuration files.
- **Uninstall BenNasr RTU Simulator**: removes the program.

### Portable version (zip)
1. Right-click the zip, then **Extract All...** into a folder of your choice, for example `C:\Tools`.
2. Open the extracted `BenNasrRTUSimulator` folder and double-click `BenNasrRTUSimulator.exe`.
   - Keep the `_internal` folder next to the exe; the program needs it.

---

## 3. First start

When the program starts:

1. **A console window** opens and shows the program's log. **Keep it open.** Closing this window stops the simulator.
2. **Your web browser** opens the simulator page at **http://localhost:8080**. If it doesn't, open that address yourself.
3. **Network access.** If you installed for all users with the firewall option ticked, this step is done.
   Otherwise **Windows Defender Firewall** may ask whether to allow the program. Click **Allow** with **Private networks** ticked; this needs administrator rights. Without it, SCADA systems and PLCs on other computers can't connect. Connections from the same PC always work.

   No administrator rights? Ask your IT department to run this once in an administrator PowerShell. Adjust the path if needed:
   ```
   New-NetFirewallRule -DisplayName "BenNasr RTU Simulator" -Direction Inbound -Action Allow -Profile Private,Domain `
     -Program "$env:LOCALAPPDATA\Programs\BenNasr RTU Simulator\BenNasrRTUSimulator.exe"
   ```
   This path is for an "Install for me only" install. For the portable version, use the folder where you extracted it.

   The firewall rule covers **Private** and **Domain** networks. If Windows treats your network as **Public**, change it in **Settings > Network & internet > (your connection) > Network profile type: Private**.

A red bar at the top of the page says **"License: no license. Protocols are stopped"**. This is normal until you activate your license.

---

## 4. Activate your license

The license is tied to this computer and is valid for a set period, usually 90 days.

1. In the red bar, click **Enter license key**, or click **⚙ Settings** at the bottom left.
2. Under **License**, find the **Machine ID**, for example `3F2A-91C0-7B44-E812`. Click **Copy**.
3. Send the Machine ID to Haykel Ben Nasr (see section 10).
4. You'll receive a license key: one long line of text that starts with `BNRS1.`
5. Paste the whole key into the box under **License** and click **Activate**.

The status turns **Valid**, showing who the license is for and the last valid day. The red bar disappears, and the protocols start straight away; no restart is needed.

**Renewal:**
- 14 days before the license ends, a yellow bar shows how many days are left. Ask for a renewal key and activate it the same way.
- If the license ends, the protocols stop. The web page keeps working, so you can paste a new key at any time.

The license works only on the computer whose Machine ID you sent. A new PC, or a reinstalled Windows, gets a new Machine ID and needs a new key.

---

## 5. Connect your master (SCADA, PLC, test tool)

Point your master at this computer's **IP address**. To find it, open a Command Prompt and type `ipconfig`; use the **IPv4 Address**. Then use these settings:

| Protocol | Port | Device addressing |
|---|---|---|
| Modbus TCP | 502 | Unit ID of each device, shown next to its name in the left panel (for example `ID 1`) |
| ROC Plus | 4000 | ROC unit / group of each device (for example `1/2`) |
| DNP3 | 20000 | Outstation address of each device (for example `@10`) |

In the left panel, a protocol's port shows in **green** when that protocol is running. It shows **off** when the protocol is disabled or there is no valid license.

To test on the simulator PC itself, use the address `127.0.0.1`.

---

## 6. Use the web page

- **Left panel**: one section per protocol, listing its devices. Click a device to see its points.
- **Point table**: each row is a register or point, with its address, name, type, live value and simulation.
  - **Edit a value**: click it, type the new value and press Enter. Masters see the new value immediately.
  - **Simulation** (sine, ramp, random, square, counter): makes a value change by itself. Simulated values are shown in purple.
- **+ Add device / + Add point / Delete**: change the configuration.
- **Apply** (top right): makes your configuration changes active. Until then, a yellow **Unapplied changes** note shows, and **Discard** cancels them.
- **Save all**: writes the configuration and the current values to the configuration files. Each protocol also has its own **Save**, **↓** (download) and **↑** (load) buttons for its file.
- **Script** tab (per device): logic that runs in the simulator, written in Structured Text (IEC 61131-3): calculations, conditions, loops, timers and counters. **+ Example** in the left panel adds a ready-made device with a commented script. See the [Scripting Guide](SCRIPTING.md).
- **CSV Export / Import** (per protocol): edit the points of a protocol in a spreadsheet.
- **⚙ Settings**: license, protocol ports, Modbus address mode and byte order, ROC login, DNP3 event buffer, simulation speed.
- **About**: version, author and license details.

The web page can also be opened from another computer at `http://<simulator IP>:8080`.
- Note: the web page has no password, so anyone on your network who can reach this address can change the simulator.

---

## 7. Your files

Configuration is stored in:

```
%APPDATA%\BenNasr RTU Simulator
```

To open it, use Start menu > BenNasr RTU Simulator > **Configuration folder**, or paste the path above into the File Explorer address bar.

| File | Content |
|---|---|
| `settings.json` | Ports, enabled protocols, general settings |
| `modbus.json`, `roc.json`, `dnp3.json` | Devices and points of each protocol |
| `license.key`, `license.state` | Your license. Don't edit them. |

The first start creates these files with sample devices.
- **To back up your configuration**, copy this folder.
- **To reset to the samples**, close the program, delete the `.json` files and start it again. Keep the `license.*` files.

---

## 8. Upgrade and uninstall

- **Upgrade:**
  1. Close the console window.
  2. Run the new `setup.exe`.

  Your configuration and license are kept.
- **Uninstall:** use Start menu > BenNasr RTU Simulator > **Uninstall**, or Windows **Settings > Apps**. Your configuration folder is kept. Delete `%APPDATA%\BenNasr RTU Simulator` yourself if you want it gone.

---

## 9. Troubleshooting

| Problem | Solution |
|---|---|
| "Windows protected your PC" when installing | Click **More info**, then **Run anyway**. |
| The console window opens and closes immediately | A port (8080, 502, 4000 or 20000) is already used by another program, or a second copy of the simulator is running. To see the error, open a Command Prompt, drag `BenNasrRTUSimulator.exe` into it and press Enter. Then edit `settings.json` in the configuration folder: change the `"port"` of the web page (under `"web"`) or of the protocol, or set `"enabled": false` for a protocol you don't need. Save and start again. If you changed the web port, for example to 8090, open `http://localhost:8090`. |
| The browser shows "can't reach this page" | The simulator isn't running: start it from the Start menu. Keep the console window open. |
| A protocol shows **off** in the left panel | Check the license (red bar). Check that the protocol is enabled in **⚙ Settings**, then **Apply**. If Apply reports that the address is already in use, another program uses that port: choose another port. |
| The master gets no answer from another PC | The firewall blocks it (see section 3): allow the program, and check that the network profile is **Private**. Check the IP address and port, and the Unit ID / ROC unit / DNP3 address. Test from the simulator PC with `127.0.0.1`: if that works, it is the firewall or the network. |
| Modbus exception 02 (illegal address) | That address isn't mapped to a point. Add the point, or check the **Address mode** in Settings: *modicon* means 40001 = first holding register. |
| License: "license is for another computer" | The key belongs to a different Machine ID. Send your current Machine ID for a new key. |
| License: "the system date was set back" | Correct the Windows date and time. |
| License expired | Ask for a renewal key and activate it in Settings > License. |

---

## 10. Contact

**Haykel Ben Nasr**, author of BenNasr RTU Simulator
E-mail: `<your e-mail>` · Phone: `<your phone>`

When you ask for a license or support, include:
- your company name
- your **Machine ID**
- the version, shown in **About**
