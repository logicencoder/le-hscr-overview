# LE HSCR

![LE HSCR Bluetooth tab with 24 devices on the radar, advertisement traffic, signal heatmap, event log and device list (lab copy, invented data)](assets/le-hscr-bluetooth-desktop.png)

This one started from curiosity. I wanted to know what is around me.

There is a lot in the air that you don't see: Bluetooth devices, Wi-Fi networks, satellites. LE HSCR is a radio monitoring workspace in the browser for one person who wants to look at it with their own hardware: a Bluetooth LE adapter, a Wi-Fi adapter, a DVB-S satellite tuner, and the USB ports they hang on. It is one page (titled SIGINT Monitor) with the tabs BT, WiFi, DVB, USB and Logs. It scans in the background and remembers what it heard, and the radar, spectrum, heatmaps and logs move live.

It runs on Linux and has no public page. The Wi-Fi capture and deauthentication tools are for networks you are allowed to test.

> **About the screenshots:** they come from a lab copy with invented data, because what my radios really hear is private. The app itself is real and runs on my own machines with real adapters.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI |
| Live updates | WebSocket |
| Interface | JavaScript, canvas and SVG charts |
| Data | DuckDB |
| Bluetooth | Bleak on BlueZ, optional Bettercap and Bluelog |
| Wi-Fi | NetworkManager (nmcli), iw, airodump-ng, tcpdump or hcxdumptool, aireplay-ng or mdk4 |
| Satellite | Local DVB-S/S2 tuner with dvbv5 tools or a SAT>IP server, FFmpeg, hls.js and mpegts.js in the browser |
| Packaging | Docker, Kali Linux or Ubuntu |

## Bluetooth LE devices nearby

How many Bluetooth devices are around you right now? Usually more than you think. The **BT Radar** puts each of them on rings called close, near and far by the strength of its signal, in a Classic or a Pulse style. The colours have four bands: -50 dBm and stronger is close, -65 to -50 near, -80 to -65 medium and weaker than -80 weak. Above it are six counters: Pinned, Recent, Updates/min, Avg RSSI, Strongest and Session events.

**BT Control** is where you run it. **Scan ON** turns the scan on, and you choose active or passive; passive sends no scan requests, it only listens. **Scan now** starts a discovery at once, and **Ping area** is a 12 second active burst that asks the devices nearby to answer. **BT ON** / **BT OFF** is for the adapter itself, and when it gets stuck, **RF reset** turns its power off and on.

Below the radar, **Adv traffic** counts the advertisement packets per second for the last 60 seconds, the packets and devices on the advertising channels 37, 38 and 39, and the packets per manufacturer. There is also a heatmap of the signal per device over the last 60 seconds, 12 rows by default, and an event log that you filter by All, New, RSSI and Sys.

## Trackers and beacons

In the **Devices** list you search by MAC or name, and a click opens the detail of a device. If you care only about some of them, mark them and show just **Tracked**. You can clear the list of the session, and export the live devices with their advertisement payload as JSON. **CSV** in the top bar exports the whole stored history.

iBeacon and Eddystone (UID, URL, TLM) advertisements are decoded into fields you can read. Press **Watch beacon** and the beacon goes on a watchlist. An alert is a toast with a beep, and it comes when a new device appears, when a watched beacon UUID is heard, or when a device passes the RSSI threshold you set.

## Bluetooth history

What was here while you were not looking? **Replay** plays the stored sightings of the last 60 minutes back into the page, eight times faster than they happened. You can go back up to 24 hours and choose the speed.

The optional **BT Tools** are two more programs. **Bettercap** sends its passive Bluetooth LE events into the live stream, and **Bluelog** writes a CSV log that you load back with **Import CSV**. For a normal scan both stay off.

## Wi-Fi networks and channels

![Wi-Fi scan with channel occupancy, spectrum and waterfall for 2.4 and 5 GHz, a signal heatmap, the event log and the list of 30 networks (lab copy, invented data)](assets/le-hscr-wifi-scan-desktop.png)

Is your Wi-Fi slow because the neighbours are on the same channel? The **WiFi** tab opens on **Scan**, and there you see who is where. The spectrum has three layers you turn on and off: **Spec** (the trace), **Wf** (the waterfall, so also the history) and **Ch** (how full each channel is). 2.4 GHz has its own row, from 2400 to 2500 MHz in 2 MHz bins, and 5 GHz another one, from 5150 to 5925 MHz in 4 MHz bins. **Reset MHz** puts the zoom and pan back.

**Managed** scans through NetworkManager, **Monitor** switches the adapter to monitor mode. **Scan now** scans again, and **RF reset** cycles the radio and brings the interface up. With **Scan** / **Survey** you choose if the spectrum is built from the scan results or from the channel survey of the adapter.

The counters are Networks, Active, Open, Avg signal, Strongest and Adapter. A signal of 80 % and above is excellent, 60 to 79 good, 40 to 59 weak and below 40 poor. The rest of the view is a 60 second heatmap, an event log (All, New, Sys, Err) and the **Networks** list, which you filter by SSID or BSSID. The vendor is looked up from the BSSID, and **CSV** exports it all.

## Probe requests

![Wi-Fi probes: the most requested network names as bars and the list of active probing devices (lab copy, invented data)](assets/le-hscr-wifi-probes-desktop.png)

A phone looking for Wi-Fi can call out the names of networks it knows. **Probes** listens to that in monitor mode. **Top SSIDs (probed)** ranks the names that are asked for most, with **Show all** for the full list, and **Active Probers** are the devices that ask, with a filter for MAC or SSID.

The counters are Active (30 s), Seen (5 min), Probes/min, SSIDs total, the state of the sniffer and the interface. **CSV** exports the list.

## Clients and access points

![Wi-Fi clients: airodump feed running and the list of client to access point pairs with signal and frame type (lab copy, invented data)](assets/le-hscr-wifi-clients-desktop.png)

Which device talks to which access point? **Clients** runs airodump-ng for this; **airodump ON** starts it and **airodump OFF** stops it. The pairs are in the **Client ↔ AP** list, and you filter them by MAC, AP or SSID.

It counts Active (30 s), Seen (5 min), Frames/min and APs, and tells you the state of the sniffer and the interface. **CSV** exports the pairs.

## WPA handshakes

![Handshake capture running on an own test network, with the capture history and downloadable files (lab copy, invented data)](assets/le-hscr-wifi-capture-desktop.png)

This one is for your own network. **Capture** records EAPOL frames in monitor mode, with tcpdump or hcxdumptool, and while it runs you see Recorder, EAPOL, Bytes and Elapsed. Four EAPOL frames count as a complete handshake.

The files stay in **Capture History**, where you download them as .pcap and, when available, in the hc22000 format. **Handshake lab** is the short way: a 30 second capture of one access point BSSID, with a client MAC if you want.

## Deauthentication test and analytics

![Lab sub-tab with the deauthentication form and the analytics: totals, Wi-Fi and Bluetooth channel use and most seen devices (lab copy, invented data)](assets/le-hscr-wifi-lab-desktop.png)

Does your network hold when somebody sends it deauthentication frames? In **Lab** you send a burst of 1 to 50 frames to an access point BSSID, and to one client if you fill it in. **Check inj.** first tests if the adapter can inject packets, and **From Scan** fills in the network you are connected to, or else the strongest one.

**Analytics (DuckDB)** is what the database has collected: how many Bluetooth devices and Wi-Fi networks in total, the signal samples of the last 24 hours for both, how the channels are used, and the Bluetooth devices seen most. It also finds Bluetooth devices whose manufacturer matches the vendor of a Wi-Fi access point.

## Wi-Fi adapters, connection and hotspot

![Five Wi-Fi adapters with driver, bands and mode, next to monitor mode, connection and hotspot cards (lab copy, invented data)](assets/le-hscr-wifi-adapter-desktop.png)

With more adapters each can have its own job. In **Settings** you choose one for scanning and connecting and another for monitoring (probes, capture and lab), USB or PCIe, or leave it on auto-detection.

The **Adp** sub-tab lists them, and the **Monitor Mode** card has the interface, its mode and whether it can do monitor mode at all, with **Monitor**, **Managed** and **Refresh**. **Connection** is the network you are on now, with **Disconnect**. **Hotspot** starts or stops an access point of your own, with a name and a password of at least 8 characters.

## Satellite scan

![Satellite scan: transponder table with signal, SNR and quality next to the list of found TV channels (lab copy, invented data)](assets/le-hscr-dvb-scan-desktop.png)

The **DVB** tab is off until you power the card on with **DVB OFF** in the top bar. Then the status bar has the signal, SNR and quality, the tuned satellite, transponder, polarisation, symbol rate, system and lock. The steps Tune, Lock, PAT, PMT, SDT and Svc light up one after another, so you know where it stopped when a channel doesn't come.

For a scan you choose a **Satellite** or the full catalogue, an **LNB** (Universal or Standard), a **DiSEqC 1.0** port from 1 to 4, a **Dwell** of 1 to 30 seconds per transponder and a **Scan mode**: Slow, Quick or Turbo. A quick or turbo scan never wipes the stored channels, only **Clear before scan** does that.

When only one transponder interests you, there are **Scan selected TP**, **NIT** and **Scan TP services**, or **Manual tune** in **Settings**, where you enter the frequency, polarisation, symbol rate and DVB-S or DVB-S2. **Update catalog** loads the satellites file of the OpenPLi project. The table then has TP, MHz, polarisation, symbol rate, system, FEC, signal, SNR, quality and lock for every transponder, and you sort it by any column.

## Channel lists

What the scan found is next to the transponders, split into **TV**, **Radio** and **NIT TP**, each with its count. Search by channel, provider or transponder, and sort by satellite, name, transponder, service ID, provider or access. The star makes a favourite, and favourites have their own list in **Watch**. **List filter** keeps only 23.5°E, 13°E or 19.2°E.

## Watching and recording

You found a channel, so you can also look at it. In **Watch** you pick it from TV, Radio or favourites and use **Play** and **Stop**. The player has a seek bar over the timeshift buffer, volume, mute, fullscreen and a choice of audio track and subtitles. The record button saves the stream as a .ts file on the server.

The feed bar is for those who want to know how it comes in: FEC, the bitrate of the service and of the multiplex, the received rate, lock and BER. **Deinterlace** offers Off, BWDIF (the default, for SD), YADIF, YADIF 2x and W3FDIF.

In **Settings** the stream is MPEG-TS or HLS, and the video is Transcode, Direct copy or an experimental Turbo mode. The timeshift buffer is 15 to 180 seconds (60 by default). If you have no tuner in the machine, a SAT>IP server can take its place, with its RTSP and HTTP ports, a default DiSEqC port and a satellite for each DiSEqC port.

## Transport stream

![Transport stream analyzer: SI tree of the services on a transponder and the PID table with bitrate and share (lab copy, invented data)](assets/le-hscr-dvb-tsa-desktop.png)

What is really inside one transponder? In the **TS Analyzer** you choose a satellite, transponder and DiSEqC port, and nothing is tuned until you press **Tune & analyze**. The **SI Tree** has the services, and the table has every PID of the whole multiplex with its type, packets, Mbps, share and load.

## USB adapters

![USB tab: topology tree, table of all devices with driver and role, and the attach and detach log (lab copy, invented data)](assets/le-hscr-usb-desktop.png)

Many of these radios hang on USB, and sometimes one of them disappears. In the **USB** tab the **Topology** tree and the **All USB devices** table (port, name, VID:PID, type, USB version, driver, roles) tell you which adapter is on which hub, and the counters have the devices, hubs, root buses and the time of the last scan. The **Attach / detach log** remembers every device that came or went, with its time, ID, speed and port.

**Rescan** reads the list again. When that is not enough, **Emergency recover** resets the USB host controllers over PCI without a reboot, in about 30 seconds. **Reset ALL** does the same and also clears the Bluetooth, Wi-Fi and satellite state of the app; the stored channels stay.

## Log

![Logs tab: live summary cards of every radio, hardware cards and the merged event log (lab copy, invented data)](assets/le-hscr-logs-desktop.png)

When you don't want to jump between tabs, **Logs** has everything together. At the top are live summary cards (session, Bluetooth, Wi-Fi, monitor, capture, DVB and watch) and hardware cards for the Bluetooth adapter, Wi-Fi adapter, DVB tuner and USB. Under them is **All Events**, the events of all radios in one list, with the filters All, New, RSSI, Sys and Err.

## Settings

The gear in the top bar opens **Settings**. A beep for every new device would drive you mad, so it is off by default; toast popups and Bluetooth toasts are on, Wi-Fi toasts are off. You set how long the heatmap is (30 to 300 seconds, 60 by default) and how many rows it has (12 each for Bluetooth and Wi-Fi), when a device counts as stale (3 to 180 seconds, 120 by default), font sizes per tab and per log, the spectrum layers and how often Wi-Fi is scanned (1 to 30 seconds, 2 by default).

**Save** keeps your choices and **Reset** brings the defaults back. The sizes of the panes, tracked devices and the beacon watchlist are remembered, so every browser that opens the workspace has the same layout.

---

Private code: [le_hscr](https://github.com/logicencoder/le_hscr)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
