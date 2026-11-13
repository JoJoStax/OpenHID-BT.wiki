# Supported Devices

OpenHID/BT supports **Bluetooth audio headsets/earbuds** (Linux BlueZ) alongside **Logitech HID++ peripherals** (cross-platform).

> **Note on Bluetooth Audio Support:**
> QCY and Razer Bluetooth audio entries are currently **unconfirmed / experimental** — their protocol descriptors are implemented in the codebase, but have **not yet been verified on physical hardware**. If you own any of these devices, please test them and [open an issue](https://github.com/JoJoStax/OpenHID-BT/issues/new) with your results (or run `openhid bt inspect`) so we can mark them as confirmed!

---

## QCY Bluetooth Audio (`openhid-qcy`)

> **Status: Unconfirmed / Experimental** — Nothing in the QCY catalog is hardware-confirmed yet. Feature columns below reflect the declared protocol capabilities in `openhid-qcy`, not verified hardware tests.

Discovered and controlled over Linux **BlueZ** (RFCOMM / BLE GATT). Unrecognized QCY Bluetooth devices fall back to `qcy-generic` based on advertised name.

### Over-Ear Headphones

| Model | Status | Model ID | Product IDs | ANC | Game Mode | Multipoint | LDAC | Spatial Audio | Custom EQ |
|---|---|---|---|---|---|---|---|---|---|
| **QCY H3S** | Unconfirmed | `qcy-h3s` | `0x000A` (`10`) | Full (7 scenes) | Yes | Yes | Yes | Yes | Yes |
| **QCY H3** | Unconfirmed | `qcy-h3` | `0x0008`, `0x0009` | Full (7 scenes) | Yes | Yes | No | Yes | Yes |
| **QCY H4** | Unconfirmed | `qcy-h4` | `0x000B` | Full (7 scenes) | Yes | Yes | Yes | Yes | Yes |
| **QCY H2 / H2 Pro** | Unconfirmed | `qcy-h2` | `0x0006`, `0x0007` | No | Yes | Yes | No | No | Yes |

### In-Ear TWS Earbuds

| Model | Status | Model ID | Product IDs | ANC | Game Mode | Sleep Mode | Multipoint | LDAC | Spatial Audio | Wearing Detection |
|---|---|---|---|---|---|---|---|---|---|---|
| **QCY MeloBuds Pro (HT08)** | Unconfirmed | `qcy-melobuds-pro` | `19786` | Full (7 scenes) | Yes | Yes | Yes | Yes | Yes | Yes |
| **QCY MeloBuds N70 (HT18)** | Unconfirmed | `qcy-melobuds-n70` | `23872`, `23877` | Full (7 scenes) | Yes | Yes | Yes | Yes | No | Yes |
| **QCY MeloBuds ANC (HT05)** | Unconfirmed | `qcy-melobuds-ht05` | `21020` | 6 scenes | Yes | Yes | No | No | No | Yes |
| **QCY ArcBuds (HT07)** | Unconfirmed | `qcy-arcbuds` | `21550` | 6 scenes | Yes | Yes | No | No | No | No |
| **QCY T13 ANC / T13x** | Unconfirmed | `qcy-t13-anc` | `22300` | Basic (3 scenes) | Yes | Yes | No | No | No | No |
| **QCY T13** | Unconfirmed | `qcy-t13` | `20100` | No | Yes | Yes | No | No | No | No |
| **QCY T18 / MeloBuds Neo / T17 / T20** | Unconfirmed | `qcy-t18` | `23155` | No | Yes | Yes | Yes | No | No | Yes |

### Open-Ear

| Model | Status | Model ID | Product IDs | ANC | Game Mode | Multipoint | Spatial Audio | Custom EQ |
|---|---|---|---|---|---|---|---|---|
| **QCY Crossky / GTR / Link** | Unconfirmed | `qcy-crossky` | `24100` | No | Yes | Yes | Yes | Yes |

---

## Razer Bluetooth Headsets (`openhid-razer`)

> **Status: Experimental / Unconfirmed** — Early BLE GATT support on Linux BlueZ. Unrecognized Razer Bluetooth headsets fall back to `razer-bt-generic` so you can test Chroma lighting and auto-standby.

| Model | Status | Model ID | Form Factor | Product IDs | Chroma BLE | Auto-Standby | ANC | Game Mode | EQ |
|---|---|---|---|---|---|---|---|---|---|
| **Razer Kraken BT Kitty Edition** | Unconfirmed | `razer-kraken-bt-kitty` | Over-Ear | `0x0528`, `0x0529` | Yes | Yes | No | Yes | Yes |
| **Razer Kraken BT** | Unconfirmed | `razer-kraken-bt` | Over-Ear | — | Yes | Yes | No | Yes | Yes |
| **Razer Barracuda V2 Pro** | Unconfirmed | `razer-barracuda-v2-pro` | Over-Ear | — | No | Yes | Yes | Yes | Yes |
| **Razer Barracuda Pro** | Unconfirmed | `razer-barracuda-pro` | Over-Ear | `0x0546` | No | Yes | Yes | Yes | Yes |
| **Razer Barracuda X Chroma** | Unconfirmed | `razer-barracuda-x-chroma` | Over-Ear | — | Yes | Yes | No | Yes | Yes |
| **Razer Barracuda X** | Unconfirmed | `razer-barracuda-x` | Over-Ear | `0x0544` | No | Yes | No | Yes | Yes |
| **Razer Barracuda** | Unconfirmed | `razer-barracuda` | Over-Ear | `0x0545` | No | Yes | No | Yes | Yes |
| **Razer Opus X** | Unconfirmed | `razer-opus-x` | Over-Ear | `0x053a` | No | Yes | Yes | Yes | Yes |
| **Razer Opus** | Unconfirmed | `razer-opus` | Over-Ear | `0x052d` | No | Yes | Yes | Yes | Yes |
| **Razer Hammerhead Pro HyperSpeed** | Unconfirmed | `razer-hammerhead-pro-hyperspeed` | In-Ear | — | Yes | Yes | Yes | Yes | Yes |
| **Razer Hammerhead True Wireless Pro** | Unconfirmed | `razer-hammerhead-tws-pro` | In-Ear | — | No | Yes | Yes | Yes | Yes |
| **Razer Hammerhead True Wireless** | Unconfirmed | `razer-hammerhead-tws` | In-Ear | — | Yes | Yes | No | Yes | Yes |
| **Razer BlackShark V2 Pro** | Unconfirmed | `razer-blackshark-v2-pro` | Over-Ear | `0x052c`, `0x0555` | No | Yes | No | Yes | Yes |
| **Razer Kaira Pro** | Unconfirmed | `razer-kaira-pro` | Over-Ear | `0x0534` | Yes | Yes | No | Yes | Yes |

### Razer CLI Examples

```sh
openhid razer list
openhid razer led --color ff00aa --mode static
openhid razer standby 15
```

---

## Logitech HID++ & Peripherals

All standard **HID++ 2.0+** Logitech mice, keyboards, trackballs, and keypads work over USB, Bluetooth LE, or supported receivers (including button remapping, DPI, SmartShift, battery, and per-app profiles).

### Supported USB Receivers (`0x046d`)

| USB PID | Receiver Family | Protocol | Notes |
|---|---|---|---|
| `0xc548` | Logi Bolt | Bolt | Modern Bolt mice & keyboards |
| `0xc52b`, `0xc532` | Unifying | Unifying | Standard Unifying receivers |
| `0xc51a`, `0xc534`, `0xc537`, `0xc53e` | Nano | Unifying | MX Revolution, MK270/MK295, G602, Spotlight |
| `0xc539`, `0xc53a`, `0xc53d`, `0xc53f`, `0xc541`, `0xc547`, `0xc54d` | Lightspeed | Unifying | G305, G502, G613, G915, G Pro Wireless, POWERPLAY, Pro X Superlight 2 DEX |

### Standalone Logitech Hardware

- **Logitech Litra Glow** (`046d:c900`) & **Litra Beam** (`046d:c901`) — brightness & color temperature control
- **Logitech UVC Webcams** — standard UVC controls & capture (including unnamed C510 `046d:081d`)
- **Logitech G735 Gaming Headset** (`046d:0ad8`) — identity detection only (no control protocol yet)
- **Logitech G600 Gaming Mouse** (`046d:c24a`) — identity detection only
