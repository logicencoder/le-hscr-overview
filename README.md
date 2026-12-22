# LE HSCR

![LE HSCR Bluetooth tab with 24 devices on the radar, advertisement traffic, signal heatmap, event log and device list (lab copy, invented data)](assets/le-hscr-bluetooth-desktop.png)

> **About the screenshots:** they come from a lab run filled with invented devices, networks and adapters, because what my radios really hear is private; the satellite and channel names are public broadcast data. The app itself is fully working and deployed: it runs on my own server and network with real adapters.

LE HSCR is a radio monitoring workspace in the browser for one person who investigates the radios on their own bench: what a Bluetooth LE adapter, a Wi-Fi adapter and a DVB-S satellite tuner can receive, and which USB adapters are attached. One page (titled SIGINT Monitor) has the tabs BT, WiFi, DVB, USB and Logs. Scan loops on the server write every sighting to a local database and push it to the page over a WebSocket, so radar, spectrum, heatmaps and event logs update live. It runs in a Kali Linux Docker container with the adapters passed through, or directly on an Ubuntu host, and has no public page. The web app has no login of its own, so it belongs on a machine or network its owner controls, and the Wi-Fi capture and deauthentication tools are for networks the owner is allowed to test.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI on uvicorn, background scan loops in the same process |
| Live updates | WebSocket with Pydantic-validated messages, plus REST |
| Interface | One HTML page with plain JavaScript, canvas and SVG charts, draggable split panes, no build step |
| Data | DuckDB for devices, networks, signal history and analytics; JSON files for alert rules and shared UI preferences |
| Bluetooth | Bleak on BlueZ, optional Bettercap and Bluelog |
| Wi-Fi | NetworkManager (nmcli), iw, airodump-ng, tcpdump or hcxdumptool, aireplay-ng or mdk4 |
| Satellite | Local DVB-S/S2 tuner with dvbv5 tools or a SAT>IP server, FFmpeg, hls.js and mpegts.js in the browser |
| Packaging | Docker image based on Kali Linux rolling, or a start script for an Ubuntu host |

## Find nearby Bluetooth LE devices

The **BT** tab opens with six counters: Pinned, Recent, Updates/min, Avg RSSI, Strongest and Session events. **BT Control** has **Scan ON**, a switch between active and passive scanning (passive sends no scan requests), **Scan now** for an immediate discovery cycle, **Ping area** for a 12 second active burst that asks nearby devices to answer, and **BT ON** / **BT OFF** for the adapter. The **BT Radar** places each device by signal strength on rings labelled close, near and far, in a Classic or a Pulse style, and **RF reset** power-cycles the adapter. Colours follow four bands: -50 dBm and stronger is close, -65 to -50 near, -80 to -65 medium and weaker than -80 weak.

Below the radar, **Adv traffic** charts advertisement packets per second over the last 60 seconds, packets and devices on the advertising channels 37, 38 and 39, and packets per manufacturer for the session. A heatmap draws the signal per device over the last 60 seconds in 12 rows by default, and the event log filters by All, New, RSSI and Sys.

## Track devices and beacons

The **Devices** list filters by MAC or name, shows only **Tracked** devices on request, clears the session list and exports the live devices with their advertisement payload as JSON; **CSV** in the top bar exports the stored device history. iBeacon and Eddystone (UID, URL, TLM) advertisements are decoded into readable fields. **Watch beacon** on a device adds its beacon to a watchlist that is saved on the server as an alert rule, and the server raises an alert, shown as a toast with a beep, when a new device appears, when a watched beacon UUID is heard, or when a device passes a set RSSI threshold. Clicking a device opens a detail drawer.

## Record and replay Bluetooth sightings

The optional **BT Tools** group starts **Bettercap**, whose passive Bluetooth LE events are fed into the live stream, and **Bluelog**, whose CSV log can be loaded back with **Import CSV**; both are meant to stay off for a normal scan. **Replay** plays the stored sightings of the last 60 minutes back into the page at eight times real speed. The server accepts replays of up to 24 hours at speeds from 0.1 to 20 times.

## Scan the Wi-Fi spectrum

![Wi-Fi scan with channel occupancy, spectrum and waterfall for 2.4 and 5 GHz, a signal heatmap, the event log and the list of 30 networks (lab copy, invented data)](assets/le-hscr-wifi-scan-desktop.png)

The **WiFi** tab starts on **Scan** with the counters Networks, Active, Open, Avg signal, Strongest and Adapter. **Managed** scans through NetworkManager, **Monitor** switches the adapter to monitor mode, **Scan now** rescans, **RF reset** cycles the radio and brings the interface up again, and **Scan** / **Survey** choose whether the spectrum is built from scan results or from the adapter's channel survey. Signal bands read 80 % and above excellent, 60 to 79 good, 40 to 59 weak and below 40 poor.

The spectrum has three layers that can be switched on and off: **Spec** (trace), **Wf** (waterfall history) and **Ch** (channel occupancy). The 2.4 GHz band is drawn from 2400 to 2500 MHz in 2 MHz bins and the 5 GHz band from 5150 to 5925 MHz in 4 MHz bins, each in its own row. **Reset MHz** restores zoom and pan of the trace. A 60 second heatmap, an event log (All, New, Sys, Err) and the **Networks** list filtered by SSID or BSSID, with the vendor looked up from the BSSID, complete the view; **CSV** exports the networks.

## See which devices probe for networks

![Wi-Fi probes: the most requested network names as bars and the list of active probing devices (lab copy, invented data)](assets/le-hscr-wifi-probes-desktop.png)

The **Probes** sub-tab works in monitor mode and lists devices that ask for network names. Its counters are Active (30 s), Seen (5 min), Probes/min, SSIDs total, the sniffer state and the interface. **Top SSIDs (probed)** ranks the requested names, with **Show all** for the full list, and **Active Probers** lists each device with a filter for MAC or SSID. **CSV** exports the probe list.

## Pair clients with access points

![Wi-Fi clients: airodump feed running and the list of client to access point pairs with signal and frame type (lab copy, invented data)](assets/le-hscr-wifi-clients-desktop.png)

The **Clients** sub-tab runs airodump-ng: **airodump ON** starts the feed and **airodump OFF** stops it. The counters show Active (30 s), Seen (5 min), Frames/min, APs, the sniffer state and the interface, and the **Client ↔ AP** list, filtered by MAC, AP or SSID, shows which station talks to which access point. **CSV** exports the pairs.

## Capture WPA handshakes

![Handshake capture running on an own test network, with the capture history and downloadable files (lab copy, invented data)](assets/le-hscr-wifi-capture-desktop.png)

The **Capture** sub-tab records EAPOL frames in monitor mode with tcpdump or hcxdumptool, shows Recorder, EAPOL, Bytes and Elapsed while it runs, and keeps a **Capture History** whose files download as .pcap and, when available, in the hc22000 format. A capture counts as a complete handshake at four EAPOL frames. **Handshake lab** runs a 30 second capture against one access point BSSID and an optional client MAC.

## Test deauthentication and read the analytics

![Lab sub-tab with the deauthentication form and the analytics: totals, Wi-Fi and Bluetooth channel use and most seen devices (lab copy, invented data)](assets/le-hscr-wifi-lab-desktop.png)

The **Lab** sub-tab sends a deauthentication burst of 1 to 50 frames to an access point BSSID and an optional client, after **Check inj.** has tested packet injection; **From Scan** fills in the connected network, or else the strongest one. **Analytics (DuckDB)** shows the totals of Bluetooth devices and Wi-Fi networks, the signal samples of the last 24 hours for both, channel use for Wi-Fi and Bluetooth, the most seen Bluetooth devices, and Bluetooth devices whose manufacturer matches the vendor of a Wi-Fi access point.

## Manage Wi-Fi adapters, connection and hotspot

![Five Wi-Fi adapters with driver, bands and mode, next to monitor mode, connection and hotspot cards (lab copy, invented data)](assets/le-hscr-wifi-adapter-desktop.png)

The **Adp** sub-tab lists the Wi-Fi adapters and shows the **Monitor Mode** card with interface, mode and monitor capability, with **Monitor**, **Managed** and **Refresh**. **Connection** shows the current Wi-Fi connection with **Disconnect**, and **Hotspot** starts or stops an access point with a name and a password of at least 8 characters. In **Settings**, one adapter is chosen for scanning and connecting and another for monitoring (probes, capture and lab), USB or PCIe, with auto-detection as the default.

## Scan satellite transponders

![Satellite scan: transponder table with signal, SNR and quality next to the list of found TV channels (lab copy, invented data)](assets/le-hscr-dvb-scan-desktop.png)

The **DVB** tab is off until **DVB OFF** in the top bar powers the card on. A status bar shows signal, SNR and quality, the tuned satellite, transponder, polarisation, symbol rate, system and lock, and a pipeline of Tune, Lock, PAT, PMT, SDT and Svc steps. In the **Scan** sub-tab the user picks a **Satellite** or the full catalogue, an **LNB** (Universal or Standard), a **DiSEqC 1.0** port from 1 to 4, a **Dwell** of 1 to 30 seconds per transponder and a **Scan mode** of Slow, Quick or Turbo; a quick or turbo scan never wipes the stored channels, only **Clear before scan** does. **Scan selected TP**, **NIT** and **Scan TP services** work on one transponder, **Update catalog** loads the satellites file of the OpenPLi project, and **Manual tune** in **Settings** tunes one frequency, polarisation, symbol rate and DVB-S or DVB-S2.

The transponder table lists TP, MHz, polarisation, symbol rate, system, FEC, signal, SNR, quality and lock for every transponder of the scan, sortable by column.

## Browse the channel lists

Next to the transponders, the channel list splits into **TV**, **Radio** and **NIT TP**, each with its count. A search field matches channel, provider or transponder, and the list sorts by satellite, name, transponder, service ID, provider or access. The star column marks favourites, which appear as their own list in **Watch**. The **List filter** above limits the lists to 23.5°E, 13°E or 19.2°E.

## Watch and record satellite channels

The **Watch** sub-tab plays a channel from the TV, Radio or favourites list with **Play** and **Stop**. The player has a seek bar over the timeshift buffer, volume, mute, fullscreen, audio-track and subtitle selectors, and a record button that saves the stream as a .ts file on the server. The feed bar adds FEC, service and multiplex bitrate, received rate, lock and BER, and **Deinterlace** offers Off, BWDIF (the default, for SD), YADIF, YADIF 2x and W3FDIF. In **Settings** the stream is MPEG-TS or HLS, video is Transcode, Direct copy or an experimental Turbo mode, and the timeshift buffer is 15 to 180 seconds (60 by default). A SAT>IP server can replace the local tuner, with its RTSP and HTTP ports, a default DiSEqC port and a satellite per DiSEqC port.

## Inspect a transport stream

![Transport stream analyzer: SI tree of the services on a transponder and the PID table with bitrate and share (lab copy, invented data)](assets/le-hscr-dvb-tsa-desktop.png)

The **TS Analyzer** sub-tab tunes a chosen satellite, transponder and DiSEqC port only when **Tune & analyze** is pressed. The **SI Tree** lists the services on the transponder, and the PID table for the whole multiplex shows PID, type, packets, Mbps, share and load.

## Check which USB adapters are attached

![USB tab: topology tree, table of all devices with driver and role, and the attach and detach log (lab copy, invented data)](assets/le-hscr-usb-desktop.png)

The **USB** tab counts devices, hubs and root buses and shows the time of the last scan. **Rescan** reads the list again, **Emergency recover** resets the USB host controllers over PCI without a reboot in about 30 seconds, and **Reset ALL** does the same and also clears the Bluetooth, Wi-Fi and satellite state of the app while keeping the stored channels. The **Topology** tree and the **All USB devices** table (port, name, VID:PID, type, USB version, driver, roles) show how each adapter hangs off its hub, and the **Attach / detach log** records every device that appears or disappears with its time, ID, speed and port.

## Follow every radio in one log

![Logs tab: live summary cards of every radio, hardware cards and the merged event log (lab copy, invented data)](assets/le-hscr-logs-desktop.png)

The **Logs** tab starts with live summary cards (session, Bluetooth, Wi-Fi, monitor, capture, DVB and watch) and hardware cards for the Bluetooth adapter, Wi-Fi adapter, DVB tuner and USB. Under them, **All Events** merges the events of all radios with the filters All, New, RSSI, Sys and Err.

## Settings

**Settings** (the gear in the top bar) holds notifications (beep on a new device off, toast popups on, Bluetooth toasts on, Wi-Fi toasts off by default), heatmap length (30 to 300 seconds, 60 by default) and rows (12 each for Bluetooth and Wi-Fi), the stale time (3 to 180 seconds, 120 by default), font sizes per tab and per log, the spectrum layers and a Wi-Fi scan interval of 1 to 30 seconds (2 by default). **Save** stores the choices and **Reset** restores the defaults. Pane sizes, tracked devices and the beacon watchlist are kept in the browser and synchronised through the server, so every browser that opens the workspace sees the same layout.

---

Private code: [le_hscr](https://github.com/logicencoder/le_hscr)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
