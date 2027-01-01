# ESP32 Feather-class board price tracker (Wi-Fi + BLE, BLE HID capable)

Requirements (updated 2026-12-16): BLE HID device (keyboard/mouse/gamepad); USB-C for charging + programming;
onboard LiPo/Li-ion charger (just plug in a battery). Wi-Fi optional (not needed).
Excluded: ESP32-S2 (no Bluetooth); Arduino Nano ESP32 (no charger); Adafruit Feather nRF52840 Express/Sense (micro-USB, as far as found).
Classic-BT HID (needed by some older hosts) works only on the original ESP32 (e.g. Feather V2); S3/C6 are BLE-only.

## Snapshot 2026-12-16 (USD unless noted; verify live before buying)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-S3 Feather 8MB w.FL (#5885) | ESP32-S3 | Adafruit | $17.50 | listed in stock (page may be stale) |
| Adafruit ESP32-S3 Feather 8MB w.FL (#5885) | ESP32-S3 | Jameco | $22.55 | |
| Adafruit ESP32-S3 Feather 4MB/2MB PSRAM (#5477) | ESP32-S3 | gethacking | $21 | |
| Adafruit ESP32-S3 Reverse TFT Feather (#5691) | ESP32-S3 | Adafruit | $24.95 | out of stock |
| Adafruit ESP32 Feather V2 (#5400/#5438) | ESP32 (BT Classic+BLE) | DigiKey US | $19.95 | |
| Adafruit ESP32 Feather V2 w.FL (#5438) | ESP32 | Jameco | $25.75 | |
| Adafruit ESP32 Feather V2 w/ headers (#5900) | ESP32 | DigiKey US | $20.95 | 18-wk lead time |
| UM FeatherS3[D] (#6399) | ESP32-S3 | Adafruit | $24.95 | in stock |
| UM FeatherS3 | ESP32-S3 | Crowd Supply | ~$22 + $8 ship | |
| SparkFun Thing Plus ESP32-S3 | ESP32-S3 | SparkFun | $24.95 | Feather-compatible footprint |
| SparkFun Thing Plus ESP32-C6 | ESP32-C6 | SparkFun | $19.95 | |
| Seeed XIAO ESP32S3 | ESP32-S3 | various | ~$7.49–$13.99 | not Feather form factor, no LiPo-friendly headers |
| Adafruit ESP32-C6 Feather | ESP32-C6 | — | not found yet | |
| Arduino Nano ESP32 | ESP32-S3 | — | not found yet | |

## Added 2026-12-16 after requirements change (Wi-Fi not needed)

| Board | Chip | Seller | Price | USB-C / charger |
|---|---|---|---|---|
| Seeed XIAO nRF52840 / Plus | nRF52840 | Seeed / Micro Center / RobotShop | ~$10.40–$11 | yes / yes |
| nice!nano v2 | nRF52840 | nice!keyboards, Typeractive | ~$25 (not yet verified) | yes / yes |
| Adafruit Feather nRF52840 Express (#4062) | nRF52840 | Adafruit | $24.95 | micro-USB (excluded unless a USB-C revision appears) |

## Snapshot 2026-12-17 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-C6 Feather (#5933) | ESP32-C6 | Adafruit | $14.95 | 36 in stock — NEW: cheapest qualifying Feather |
| Adafruit ESP32-C6 Feather (#5933) | ESP32-C6 | Jameco | $19.55 | |
| nice!nano v2 | nRF52840 | Typeractive | $25.00 | in stock (page undated); Little Keyboards $24.99 |
| Seeed XIAO nRF52840 Sense Plus | nRF52840 | Seeed | $16.40 | US/DE warehouses |
| Seeed XIAO nRF54L15 | nRF54L15 | Seeed | $9.90 | NEW candidate; charger + BLE HID software support unverified |
| Seeed XIAO nRF54L15 Sense | nRF54L15 | Seeed | $15.90–$16.90 | stock listings conflict |
| Adafruit Feather nRF52840 USB-C | — | — | — | still no USB-C revision found |

## Snapshot 2026-12-18 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Seeed XIAO nRF52840 | nRF52840 | Seeed | $9.90 ($10.90 pre-soldered) | best value; Pi Hut £9.30 |
| Seeed XIAO nRF52840 Sense | nRF52840 | Seeed | $15.90 | |
| Seeed XIAO nRF54L15 | nRF54L15 | Seeed | $9.90 | NOW CONFIRMED: USB-C Li-ion charger (~200 mA). No Arduino IDE support (Zephyr/nRF Connect only); BLE HID possible via Zephyr but no ready board example found |
| Adafruit Feather nRF52840 Express | nRF52840 | Adafruit | $24.95 | still micro-USB, no USB-C revision found |
| Adafruit Feather nRF52840 Sense | nRF52840 | Adafruit | $44.95 | out of stock (micro-USB anyway) |
| Others (ESP32-C6 Feather $14.95, nice!nano $25, etc.) | | | | no new data today |

## Snapshot 2026-12-19 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| RoyalBlue54L Feather (Lord's Boards) | nRF54L15 | Crowd Supply | not announced | NEW WATCH: Feather form factor, USB-C, LiPo charger (nPM1300), onboard debugger. "Coming soon"/pre-launch. BLE HID via Zephyr, not yet demonstrated |
| UM FeatherS3[D] | ESP32-S3 | Adafruit | $24.95 | in stock |
| UM FeatherS3 (original) | ESP32-S3 | Adafruit | $22.50 | no longer stocked; exp-tech.de €28.98 |
| SparkFun Thing Plus ESP32-S3 | ESP32-S3 | SparkFun | $24.95 | in stock; RobotShop $30.56 |
| Adafruit ESP32-S3 Feather 4MB/2MB | ESP32-S3 | Adafruit | $17.50 | (Pimoroni $19 out of stock) |
| Others | | | | unchanged |

## Snapshot 2026-12-20 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Seeed XIAO ESP32S3 | ESP32-S3 | Seeed | $7.49 ($8.49 pre-soldered) | available; cheapest qualifying board found so far |
| Adafruit ESP32 Feather V2 (#5400) | ESP32 | Adafruit | $19.95 | in stock |
| Adafruit ESP32 Feather V2 w/ headers (#5900) | ESP32 | Adafruit | $20.95 | 23 in stock |
| SparkFun Thing Plus ESP32-C6 | ESP32-C6 | SparkFun | $19.95 | in stock |
| RoyalBlue54L Feather | nRF54L15 | Crowd Supply | — | still "launching soon", no price |
| Adafruit Feather nRF52840 USB-C | — | — | — | still none found |

## Snapshot 2026-12-21 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-C6 Feather (#5933) | ESP32-C6 | DigiKey / Pi Hut / others | — | in stock at most retailers (DigiKey 84 in one region) |
| nice!nano v2 clones | nRF52840 | eBay | ~$9.42–$10.54 + ship | unbranded clones; quality/charger varies — not recommended over genuine |
| SparkFun Pro nRF52840 Mini | nRF52840 | SparkFun | $41.50 | has LiPo charger; overpriced vs alternatives (USB-C not re-verified) |
| RoyalBlue54L Feather | nRF54L15 | Crowd Supply | — | still "launching soon"; listed as coming soon since Mar 2025, so don't count on it |
| Others | | | | unchanged |

## Snapshot 2026-12-22 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-S3 Feather 4MB/2MB (#5477) | ESP32-S3 | DigiKey US | (~$17.50 list) | 2,089 in stock |
| Adafruit ESP32-S3 Feather 8MB (#5323) | ESP32-S3 | DigiKey | — | 18-week lead time |
| UM FeatherS3 Neo | ESP32-S3 | Core Electronics (AU) | AU$42 | new variant noted; no US price found |
| Others | | | | unchanged; no USB-C nRF52840 Feather, RoyalBlue54L still pending |

## Snapshot 2026-12-23 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Seeed XIAO nRF54LM20A | nRF54LM20A | Seeed | $9.90 (Hackster quoted $8.90) | NEW QUALIFYING: USB-C, onboard charger (nPM1300), launched mid-2026. Arduino support contradictory (some Seeed pages say yes via nrf54-arduino-core, others no); Zephyr/PlatformIO/MicroPython supported |
| Seeed XIAO nRF54LM20A Sense | nRF54LM20A | Pi Hut | — | listed |
| Seeed XIAO nRF52840 | nRF52840 | Seeed | $9.90 | unchanged; no holiday sale found (RobotShop $12.38, Pi Hut £9.30) |
| Others | | | | unchanged |

## Snapshot 2026-12-24 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-C6 Feather (#5933) | ESP32-C6 | Adafruit | $14.95 | one cached page shows OUT OF STOCK (conflicts with 36 in stock on 12-17; verify). Jameco $19.55, Pi Hut £14.10 |
| Seeed XIAO nRF54LM20A | nRF54LM20A | Seeed | $9.90 | Arduino: works via UNOFFICIAL nrf54-arduino-core (v0.9.x), which lists BLE HID support; no ready HID keyboard sketch found; some forum reports of BLE advertising problems |
| Others | | | | unchanged |

## Snapshot 2026-12-25 (daily check)

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-C6 Feather (#5933) | ESP32-C6 | DigiKey US | $14.95 | ~63 in stock (resolves 12-24 stock question; Adafruit page cache unreliable) |
| SparkFun Thing Plus ESP32-S3 | ESP32-S3 | DigiKey | — | 12-week lead time at DigiKey (SparkFun direct unverified) |
| Others | | | | unchanged |

## Snapshot 2026-12-26 (daily check)

No changes. No after-Christmas sales found at Adafruit/Seeed/SparkFun; no USB-C nRF52840 Feather or Adafruit nRF54 Feather; RoyalBlue54L still pending.

## Correction 2026-12-27 (from user, checking DigiKey live)

Adafruit ESP32-C6 Feather (#5933) at DigiKey is effectively OUT OF STOCK: orderable as a backorder only, expected ~March 2027.
The "63 in stock" reported 12-25 came from stale search-index data, not the live page. Treat all stock figures above from search snippets as UNVERIFIED.

## Snapshot 2026-12-27 (daily check)

Live store pages could not be read: this session's network blocks adafruit.com, digikey.com, seeedstudio.com, typeractive.xyz and crowdsupply.com. All stock below is UNVERIFIED (search results only).

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-C6 Feather (#5933) | ESP32-C6 | Adafruit | $14.95 | out of stock (unverified); DigiKey backorder to ~March per user; Micro Center sold out; Amazon unavailable; Pi Hut £14.10 "3 left" (unverified) |
| Others | | | | no new data |

## Snapshot 2026-12-28 (daily check)

Store sites still blocked by this session's network; all stock UNVERIFIED (search results, some cached years ago).

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Adafruit ESP32-S3 Feather 4MB/2MB (#5477) | ESP32-S3 | Adafruit | $17.50 | "94 in stock" (unverified, cached) |
| Adafruit ESP32-S3 Feather 8MB (#5323) | ESP32-S3 | Adafruit | $17.50 | in stock (unverified); USPS orders delayed |
| Adafruit ESP32-S3 Feather 8MB w.FL (#5885) | ESP32-S3 | Adafruit | $17.50 | in stock (unverified) |
| Framework keyboard Control Board | nRF54LM20A | Framework Marketplace | — | NEW WATCH: module for DIY wireless keyboards (preview); USB-C/charger/price not yet known |
| Others | | | | no new data |

## Snapshot 2026-12-29 (daily check)

Store sites still blocked; stock UNVERIFIED.

| Board | Chip | Seller | Price | Stock / note |
|---|---|---|---|---|
| Framework keyboard Control Board | nRF54LM20A | Framework Marketplace | TBD | Keyboard ($99) preorders opened Nov 2026, Q1 2027 launch; runs ZMK (BLE HID keyboard firmware); 28 GPIO on 0.1" header; standalone board price/date not announced; whether charger is on the board itself unconfirmed |
| Seeed XIAO nRF52840 | nRF52840 | Pimoroni (UK) | — | Pimoroni wholesale says discontinued there (one retailer; Seeed still lists it) |
| Adafruit ESP32-C6 Feather | ESP32-C6 | Pimoroni (UK) | £12.45 | stock unknown |

## Snapshot 2026-12-30 (daily check)

No changes. Seeed XIAO nRF52840 Plus still $10.40 at Seeed (RobotShop $11.02, Pi Hut £9.80). Store sites still blocked; stock unverified.

## Snapshot 2026-12-31 (daily check)

No meaningful change. nice!nano v2 still ~$25 (Little Keyboards $24.99); several sellers show sold out/backordered (Boardsource, Prisma, Mechboards) — all unverified. Store sites still blocked.

## Snapshot 2027-01-01 (daily check)

No meaningful change. Adafruit ESP32 Feather V2 still $19.95 at Adafruit; stock mixed and unverified (RS: backorder; Digipart aggregator: 296). Store sites still blocked.
