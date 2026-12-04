# ESPtoPC Wireless Remote Switch

Remote power-on / reset / force-shutdown for a desktop PC over WiFi, using an ESP-12E board plugged into the motherboard's front-panel header, plus an OpenWrt app (LuCI page + CLI) to manage one or more of these boards. A variant of the board for the ESP-01 module is kept in the **esp-01-variant** branch of this repository.

Built for the case where a PC needs to be turned on remotely even after a power outage — before the OS is up, before Wake-on-LAN is usable — by literally pressing the physical power button in software.

## Repo layout

```
├── esptopc_poweron_remote_pcb/
│   ├── esptopc_poweron_remote_pcb.kicad_pro   KiCad project
│   ├── esptopc_poweron_remote_pcb.kicad_pcb   Board layout
│   ├── esptopc_poweron_remote_pcb.kicad_sch   Schematic
│   ├── esptopc_poweron_remote_pcb.kicad_prl   KiCad local project settings
│   ├── pinout_lib.kicad_sym                   Symbol library (front-panel connector J1)
│   └── pinout_lib.pretty/                     Footprint library (front-panel connector J1)
├── esptopc_poweron_remote/
│   └── esptopc_poweron_remote.ino             ESP8266 (ESP-12E) firmware
└── openwrt_program/
    └── deploy.sh                              One-shot installer for the OpenWrt side:
                                               LuCI app + CLI tool + handshake listener
```

## How it fits together

```
[ESP-12E board] --HTTP-->  [OpenWrt router]  <--LuCI/SSH--  [you]
   |    ^                     |
   |    |                     |-- LuCI page: device list, status, buttons
   |    `-- commands sent      -- CLI (`esptopcrsw`): menu + one-liners
   |        by OpenWrt         -- receives handshake/heartbeat from ESP
   `-- plugged into the PC's
       front-panel header,
       presses PWR_SW / RESET_SW
       and reads the power LED
```

- The ESP-12E runs its own tiny HTTP server (power on / force off / reset / status) and also announces itself to the router (MAC + a fixed identifying string) so it shows up in LuCI ready to be named and saved.
- The OpenWrt side is the "brain": it tracks device state, decides which buttons make sense to show (e.g. no point offering "Reset" on a PC that's already off), and is what you actually interact with — LuCI in a browser, or `esptopcrsw` over SSH.

## Hardware (KiCad project)

![side](pictures/esptopc_poweron_remote_pcb_1.png)
![top](pictures/esptopc_poweron_remote_pcb_3.png)
![bottom](pictures/esptopc_poweron_remote_pcb_2.png)

Open `esptopc_poweron_remote_pcb.kicad_pro` in KiCad. The board:

- Regulates the PC's 5V standby rail down to 3.3V (AMS1117-3.3) to power the ESP-12E;
- Uses two N-channel MOSFETs (Q1, Q2). When the ESP raises GPIO4 (Power) or GPIO5 (Reset) to HIGH, the transistor shorts the motherboard's **PWR_SW** or **RESET_SW** pin to ground, exactly like pressing the physical button. Pull-down resistors keep both transistors off while the ESP is starting;
- Reads the motherboard's power-LED line through an optocoupler (EL817) into GPIO13, to sense whether the PC is currently on (active-low: LOW = on). The optocoupler isolates the PC from the ESP: the PC can never hold a pin low during boot, so the board starts reliably after a reset, a brown-out or a power outage;
- Keeps the boot-mode pins at their standard levels with pull-up/pull-down resistors (GPIO0 and GPIO2 high, GPIO15 low). GPIO0 can be pulled to ground with jumper JP1 for flashing;
- Has a 4-pin header J2 (TX, RX, GND, 3.3V) for flashing and debugging.

### List of required components for board assembly

| Reference | Qty | Value | Footprint | Datasheet |
| :--- | :--- | :--- | :--- | :--- |
| **C1, C5** | 2 | 1uF | Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder | |
| **C2** | 1 | 22uF | Capacitor_Tantalum_SMD:CP_EIA-3528-21_Kemet-B_HandSolder | |
| **C3** | 1 | 150uF | Capacitor_Tantalum_SMD:CP_EIA-6032-28_Kemet-C_HandSolder | |
| **C4** | 1 | 100nF | Capacitor_SMD:C_1206_3216Metric_Pad1.33x1.80mm_HandSolder | |
| **H1, H2** | 2 | MountingHole M3 | MountingHole:MountingHole_3.2mm_M3 | |
| **J1** | 1 | 2x5 pin header (9 pins used) | pinout_lib:PinHeader_2x05_9pin_P2.54mm_Vertical | |
| **J2** | 1 | 1x4 pin header | Connector_PinHeader_2.54mm:PinHeader_1x04_P2.54mm_Vertical | |
| **JP1** | 1 | 1x2 pin header + jumper | Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical | |
| **Q1, Q2** | 2 | IRLML2502 | Package_TO_SOT_SMD:SOT-23_Handsoldering | |
| **R1, R2, R3, R4, R5, R6, R7** | 7 | 10k | Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder | |
| **R8** | 1 | 330 | Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder | |
| **R9** | 1 | 10k | Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder | |
| **U1** | 1 | ESP-12E | RF_Module:ESP-12E | |
| **U2** | 1 | AMS1117-3.3 (fixed 3.3V version) | Package_TO_SOT_SMD:SOT-223-3_TabPin2 | [Datasheet](http://www.advanced-monolithic.com/pdf/ds1117.pdf) |
| **U3** | 1 | EL817 (optocoupler) | Package_DIP:DIP-4_W7.62mm | |

## Connection to PC

For through-connection of buttons to the motherboard, so that it would be possible not only to use the device to turn on the computer, but also, as before, to use the buttons, I recommend to use, for example, this type of DuPont splitter, you can find it on aliexpress or somewhere else.

![example of splitter-cable that required for connection](pictures/splitter_annotated.png)

You'll need, at least, 4 (four) of those cables for connection of all buttons and LED's for standard variant of connection. In computer cases where fewer buttons and LEDs are used, it is possible to use fewer of them so that you can connect only what you need.
As shown on picture, you need connect all wires exactly as it needs, even more, **you absolutely cannot make a mistake when connecting the button contacts PW+/- and RES+/- from the motherboard to the device, because the device is active component, and incorrect polarity will couse in a short circuit.** Same with LEDs. When connecting real buttons with pass-through connection, you don't have to observe polarity, as the buttons are passive components and have no polarity. But LEDs still needs to be properly connected. So I recommend double check all wires before turning on computer. If you have any doubts, I recommend that before connecting, you **apply the appropriate marks to all ends of the splitter**, similar to those present on the corresponding cables of the computer case (I made [special helper marking to print](print/connector_labels.pdf), so you can glue it to your connectors). Then you make sure that everything is applied correctly by checking everything with a multimeter or simply look at which wires go where and connect everything in accordance with your markings.

![example of how to glue helper markings on splitter](pictures/photo_2026-11-19_12-12-08.jpg)
![example of how to glue helper markings on splitter](pictures/photo_2026-11-19_12-12-13.jpg)

You can see on pictures, that variant of marking that used on female end of splitter is opposite (mirrored) polarity relative to the other ends. You can verify this with a multimeter, and you must verify this to ensure everything will be connected correctly. And you can use it as simple fast rule: 
1. decide what marking you need for female side with it's polarity;
2. use mirrored polarity marking for male ends of splitter;
3. verify with multimeter that polarity is right on ends and matches the markings you applied.

Also, as `J1` and `J2` I recommend not to search some special forms of sockets, but only to get this single row 1x40 of DuPont socket and just cut exactly count of pins you need from and and solder it. Yes, it will be a little scratched where it's cut, but it will work just fine. You can carefully file down the rough edges, but I wouldn't go to that much trouble for something as trivial as that.

In case of `J1` I recommend to cut 4pin-row, then 5pin-row, insert both of these rows simultaneously into the solder holes, align them (though they'll likely fit and align themselves without any problem, it's best to ensure there are no uneven areas or excess space), and only then solder them. As a result of all these not-so-tricky manipulations, we generally save significantly on the connections, which individually can cost significantly more than desired.

![example of socket I recommend to use](pictures/photo_2026-11-25_09-53-32.jpg)

And the last single "+5Vsb" cable is the most specific cable. Here you will have to work a little carefully with a soldering iron. For now I use this variant, that I'll explain further. If you have any ideas or options on how to make this easier and more reliable, you can describe your suggestions in "Issues".

First, you take a regular DuPont cable, male-male or male-female (it doesn't matter, we'll only need the male end anyway), you should definitely have these for breadboards. Cut off one end so that the male connector remains on the other side. Strip the cut end. Find another cable, a little thicker, approximately the right length. I usually use cables from old ATX power supplies (that's somewhere 20-18 AWG or 0,82 mm²-0,52 mm², something like this). Сlean it a little on one side in order to solder it with the previous DuPont wire. Don't forget to use heat shrink to insulate what you soldered. Strip the other end much more, about 3 cm or so, and twist it into a pancake-like shape. Then solder it all generously, using a generous amount of solder. Don't forget to clean off any flux from anything you soldered. The final piece should be large enough to fit into the space above where the purple +5VSB cable (pin 9 in the connector) enters and connect to the metal part of the connector inside, allowing us to draw some of the power we need from there. The currents are negligible, so a high-quality connection isn't necessary—it just needs to be stable. For the rest of the steps, an extra pair of hands is a good idea. After inserting the cable into the hole, it's a good idea to somehow verify that the connection is stable. I recommend checking the voltage at the cable output with a multimeter. Once you've verified that there's voltage at the output, you need to secure the cable. For this, I use standard electrical tape and wrap it around the cables so as not to damage the connection but still secure it (if you have any ideas for what could be used instead, please share your suggestions Issues. I was thinking about designing some kind of small clothespin and printing it on a 3D printer, but so far I haven’t come up with anything for this that would be universal and reliable. I'll probably think about this in the future and add to it.) **To add pinctures later**

Connector `J1` (2x5, 9 pins used) repeats the pin order of the standard 9-pin front-panel header of a motherboard:

| J1 pin | Signal | Used for |
| :--- | :--- | :--- |
| 1 | HD+ | HDD LED plus: not used by the board, passed through to the case HDD LED |
| 2 | PLED+ | power-LED plus: read through the optocoupler |
| 3 | HD- | HDD LED minus: not used by the board, passed through to the case HDD LED |
| 4 | PLED- | power-LED minus: read through the optocoupler |
| 5 | RES- | ground of the RESET_SW header, also the ground of the whole board |
| 6 | PW+ | PWR_SW signal: closed to ground by Q1 |
| 7 | RES+ | RESET_SW signal: closed to ground by Q2 |
| 8 | PW- | ground of the PWR_SW header, also the ground of the whole board |
| 9 | +5Vsb | +5V standby, powers the board: must stay powered while the PC is off |

Front-panel header pinouts differ between motherboards, so check the manual of yours before connecting. Many motherboards have nothing on the header pin that corresponds to `+5Vsb`: in that case connect J1 pin 9 with a wire to a +5V standby source (for example the 5VSB line of the ATX power connector). The ground comes from `PW-`, the other pins need no extra connection.

Flashing connector `J2`: 

| J2 pin | Signal |
| :--- | :--- |
| 1 | TX (board output: connect to the RX of the USB-UART adapter) |
| 2 | RX (board input: connect to the TX of the USB-UART adapter) |
| 3 | GND |
| 4 | +3.3V |

Jumper `JP1` ("Prog") pulls GPIO0 to ground. Close it **before** power-up to start the ESP in flash mode, and remove it after flashing.

## Сasing 

![1](pictures/Screenshot_2026-12-04_110136.png)

![2](pictures/Screenshot_2026-12-04_110205.png)

![3](pictures/Screenshot_2026_12-04_110622.png)

Very simple case for mounting inside the PC.

The bottom has space for gluing round neodymium magnets. There are also holes for screwing the board to the case with two M3 bolts. Considering I suspect the board will likely never be removed from the case again, there's no need to solder any spacers. The cover is currently secured with special inserts to prevent it from moving, but I recommend using a simple rubber band to keep it in place for now. Alternatively, if you're confident nothing will accidentally come into contact with the board (which is likely), you can omit the cover altogether.

## Firmware (`esptopc_poweron_remote.ino`)

Flash with the Arduino IDE (ESP8266 core, board "Generic ESP8266 Module") via a 3.3V USB-serial adapter connected to `J2` (see **Connection to PC**). Close jumper `JP1` before powering the board, remove it after flashing. Power the board either from the PC (`J1` pin 9) or from the adapter's 3.3V pin, not from both at once.

Pins used by the firmware:

| GPIO | Role | Level |
| :--- | :--- | :--- |
| GPIO4 | Power button (Q1) | HIGH = pressed, LOW = released |
| GPIO5 | Reset button (Q2) | HIGH = pressed, LOW = released |
| GPIO13 | PC state (optocoupler) | LOW = PC on, HIGH = PC off |

Before flashing, edit near the top of the file:

- `WIFI_SSID` / `WIFI_PASS` — your network;
- `DEVICE_PASSWORD` — a shared password string. The board sends it to the router in the handshake (so the router knows it's one of yours), and it is also the seed of the per-device command key (see **Security** below). It must match `esptopcrsw.settings.password` on the router; the default `poweron-esp01` is already the same on both sides, so you don't have to change it;
- `POWER_SHORT_MS = 300` - A short press of the Power button. The configured press duration setting should work in most cases;
- `POWER_SOFTOFF_MS  = 4500` - Hold the Power button for the BIOS "soft-off delay" (e.g. Gigabyte: *Soft-Off by PWR-BTN = Delay 4 Sec*: a short press only suspends the PC, holding the button for 4+ seconds turns it off). It is only a fallback: the router normally sends its own time, see **Button press times** below;
- `POWER_FORCEOFF_MS = 5000` - Long-press the Power button to force the system unit to shut down. The required duration of the press can vary significantly between different computers; if it does not work, you will need to experiment to find the right timing;
- `RESET_SHORT_MS = 300` - A short press of the Reset button. The configured press duration setting should work in most cases;
- `WIFI_RETRY_MS = 30000` - While the board is not connected to WiFi (for example, the router is still booting after a power outage), it retries the connection every 30 seconds, forever;
- `HANDSHAKE_INTERVAL_MS = 10000` - Once the board is on WiFi, until the OpenWrt app acknowledges it, it announces itself every 10 seconds;
- `HEARTBEAT_INTERVAL_MS = 90000` - After the acknowledgment the board repeats the announcement every 90 seconds to show it is still alive.

How the heartbeat is used: the router stores the time of the last announcement in RAM, continuously, whether or not anyone has the LuCI page open. A device is shown as Offline if nothing was heard from it for 5 minutes. The PC's on/off state does not come from the heartbeat — it is read from the board only when you ask for it: when you open the LuCI page, press **Refresh status**, press any action button, or go through the CLI menus. Nothing is polled in the background. The only case with a wait is right after the router itself reboots: its RAM is empty, so a device shows as Offline until its next announcement (up to the heartbeat interval). A shorter `HEARTBEAT_INTERVAL_MS` shortens that wait.

The board finds the router automatically (`WiFi.gatewayIP()`, no IP to hardcode) and keeps retrying forever, so boot order after a power outage doesn't matter.

HTTP endpoints the board exposes (all require `?key=...`, see below):

| Endpoint         | Effect                        |
|-------------------|-------------------------------|
| `GET /power/on[?ms=N]`   | Short press of the power button (default `POWER_SHORT_MS`; limited to 100–2000) |
| `GET /power/hold[?ms=N]` | Hold the power button (default `POWER_SOFTOFF_MS`; limited to 500–10000) |
| `GET /power/off[?ms=N]`  | Long press, force shutdown (default `POWER_FORCEOFF_MS`; limited to 1000–15000) |
| `GET /reset[?ms=N]`      | Press of the reset button (default `RESET_SHORT_MS`; limited to 100–2000) |
| `GET /status`     | `{"pc_status":"on"\|"off"}`   |

All permission logic (e.g. "don't offer Reset while the PC is off") lives on the OpenWrt side, not in the firmware — the board just does what it's told and reports state.

## OpenWrt app (`deploy.sh`)

Self-contained installer — no package manager involved, just copies files to their real system paths and (re)starts the relevant services. Built against OpenWrt 25.x (APK-based, modern JSON-based LuCI menu/ACL — the classic Lua-controller style LuCI apps won't work the same way on this version).

### Install

On Windows, in CMD, I use this to copy `deploy.sh` to the router:
```CMD
scp X:\way\to\your\deploy.sh root@<router-ip>:/root/
```
After this, connect to the router over SSH and install the app:
```sh
ssh root@<router-ip>
sh deploy.sh
```

Re-running `deploy.sh` after an update is safe — it won't wipe devices you've already added (`/etc/config/esptopcrsw` is only created if missing).

What it sets up:
- LuCI page under **Services → ESPtoPC Wireless Remote Switch**: device table with status (On / Off / Offline) read on demand (when the page opens, on the **Refresh status** button and after each action; no background polling), buttons that adapt to state, a **Settings** button for per-device press times, add-device picker (from the router's DHCP client list or typed by hand), and a banner for boards that announced themselves but aren't saved yet (it has a Dismiss button; a dismissed board shows up again when it announces itself next time). **Initial setup and adding devices is carried out only in LuCI's ESPtoPC Wireless Remote Switch program page**;
- `esptopcrsw` CLI (see below; use it only after the setup in LuCI is done and checked);
- A second `uhttpd` instance on port 8090 that receives the handshake/heartbeat from ESP boards;
- `rpcd`/`ubus` backend (`/usr/libexec/rpcd/esptopcrsw`) that both the LuCI page and the CLI talk to.

### CLI

> **Important:**
> Use the CLI only after the program is set up in LuCI and you have checked that everything works as you expect: devices are added, the status is shown correctly, and the press times (the **Settings** button of each device) fit your PC. The CLI does not add devices or change settings, it only sends commands using what is configured in LuCI.

```sh
esptopcrsw                     # interactive menu, a convenient alternative to manual command entry
esptopcrsw list                # table of devices + status
esptopcrsw poweron <name>      # power on (or sleep, if already on)
esptopcrsw softoff <name>      # soft-off: hold Power for the BIOS delay (see below; `hold` is an alias)
esptopcrsw off <name>          # force power off (long hold)
esptopcrsw reset <name>
esptopcrsw check <name>        # check/restore connection
esptopcrsw help                # show help (list of commands and hints)
esptopcrsw lang [en|ru|uk]     # interface language (remembered)
```

Any of `poweron` / `softoff` / `off` / `reset` asks for a one-letter confirmation first (`y/N`) naming the device and the action, so a stray keypress can't send a command to the wrong PC. If a device looks offline when you run a command, the CLI tries to reconnect first and reports what happened, instead of failing silently.

### Button press times and Soft-Off

**Soft-Off is optional and aimed at Gigabyte boards.** Some Gigabyte BIOSes have *Soft-Off by PWR-BTN* (*Instant-Off* / *Delay 4 Sec*). With *Delay 4 Sec* a short press only suspends the PC, and a press held for 4 seconds shuts it down normally. If your board has no such option, you only need **Off / Sleep** and **Force Off**. The same action also covers any other case where the PC expects a Power press of a specific length: set that length as the hold time.

Power button actions, from shortest to longest: **Off / Sleep** (short press, what the PC does depends on its power settings), **Soft-Off (X s)** (hold for the BIOS soft-off delay), **Force Off** (long hold, `POWER_FORCEOFF_MS`), and **Reset**.

All press times are set per device in LuCI, in seconds, no reflashing needed: the **Settings** button in the device's *Manage* column (an empty field means the built-in value). The same options can be set with `uci` in the device section:

```sh
uci set esptopcrsw.@device[0].soft_off_ms='6000'    # the first device, ms
uci commit esptopcrsw
```

| Option | Action | Default | Allowed, ms |
|---|---|---|---|
| `power_short_ms` | Off / Sleep (short Power press) | 300 | 100–2000 |
| `soft_off_ms` | Soft-Off (Power hold for the BIOS delay) | 4500 | 500–10000 |
| `force_off_ms` | Force Off (long Power hold) | 5000 | 1000–15000 |
| `reset_ms` | Reset | 300 | 100–2000 |

The Soft-Off button label in LuCI and in the CLI shows the current value for that device. Unlike the short press, this button is not blocked in the first minute after power-on.

### Security

There's no login/password on the ESP's HTTP server itself — instead:

- **Handshake** (ESP → router): the board POSTs its MAC and `DEVICE_PASSWORD` to the router on boot/periodically, so the router knows it's genuinely this project's firmware announcing itself. It only filters out random devices, and it is sent in plain text.
- **Commands** (router → ESP): every `/power/on`, `/power/hold`, `/power/off`, `/reset`, `/status` call requires `?key=<12-hex-chars>`, computed as `md5(MAC:DEVICE_PASSWORD)` truncated to 12 characters — the same formula on both sides, so no separate secret needs to be distributed or synced per board. Each board gets a different key because its MAC is different. This stops a stray browser tab pointed at the board's IP from doing anything. It is **not** protection against someone who deliberately reads this repo (the formula and the default password are public), and it's **not encryption**: the key is part of the URL, so anyone sniffing the WiFi traffic can read it in plain text. Good enough for "don't let someone on the LAN poke it by accident", not meant to survive a hostile network. If you want more than the default, set your own string in `DEVICE_PASSWORD` in the firmware and in `uci set esptopcrsw.settings.password='...'` on the router.

## Known rough edges

- The rpcd/JS/LuCI layer was written against documented conventions for modern OpenWrt (menu.d/acl.d JSON, JS views over ubus) but hasn't been exhaustively tested beyond this one setup — if something in LuCI breaks after an OpenWrt upgrade, that's the first place to look.
- `busybox tr` on some builds doesn't support POSIX character classes (`[:lower:]`/`[:upper:]`) — the scripts here use explicit ranges (`a-z`/`A-Z`) everywhere for that reason; keep that in mind if you extend them.
- MAC addresses are stored/compared uppercase throughout, to avoid the same device getting registered twice under different casing.

## To-Do-List
- PCB variant based on ESP12E, that will be simpler in some areas in terms of harnessing components, plus it's protected by default from all the side effects that previously had to be addressed by monitoring the input from the PC's operating status pin. 
- Create a simplified default pass-through connection for all connectors, plus the ability to connect to the power supply with just one 5Vsb wire.
