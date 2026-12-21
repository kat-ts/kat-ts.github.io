---
title: Home Cluster
date: 2026-12-19
---
Got tired of clouds. Needed a centralised place to store my 5 TB worth of files and run local models.

Built a local server on an old desktop PC.

Devices in the network:

| Device     | Model                               | OS                       | Processor                                | Memory      | Storage                |
| ---------- | ----------------------------------- | ------------------------ | ---------------------------------------- | ----------- | ---------------------- |
| **PC**     | Custom Haswell<br>desktop · c. 2015 | Manjaro<br>Linux 27.0    | Intel Core i5-4690 <br>4 cores · 3.5 GHz | 16 GB DDR3  | 250 GB SSD<br>1 TB HDD |
| **Laptop** | MacBook Air · 2017                  | Manjaro<br>Linux 27.0    | Intel Core i5-5350U<br>2 cores · 1.8 GHz | 8 GB LPDDR3 | 128 GB SSD             |
| **Phone**  | Samsung Galaxy A17                  | Android 16<br>One UI 8.5 | Helio G99                                | 4 GB        | 128 GB                 |

Additional USB HDD storage:

| Storage purpose | Size |
| --------------- | ---- |
| **Backup**      | 1 TB |
| **Cold copy**   | 1 TB |
| **Media**       | 4 TB |

# PC

Restored. Cleaned. Added 8 GB memory.

Replaced Windows 10 with the latest Manjaro Linux. Got +2 to internal peace.

*Side note: I find the push to get you to the Internet by all means necessary incredibly annoying. It feels like constantly getting dragged out of your own home into a bustling city square as soon as you open your eyes in the morning – when you just want to have breakfast and drink some coffee in silence before work.*

Migrated a 1 TB Obsidian vault to PC HDD. Disabled sleep at three layers (`gsettings`, `logind.conf`, `xset`) to cover all bases. Set static IP. `ufw` locked to the local subnet.

Estimated power consumption: ~40-65 W idle, ~110-120 W under load (~1 kWh/day across a 16-hour schedule) – if Gemini is to be believed.
## Services

* **Ollama**
* **PiGallery 2**
* **Syncthing**
## Models
* **gpt-oss:20b** · agentic work · ~6 tok/s
* **llama3.2:3b** · lightweight tasks · ~29 tok/s
## Backups

Automated. Triggered by and done before power down.

Cold copy is LUKS-encrypted, updated monthly.
# Laptop

Used as the main terminal (ssh, PC HDD mount via NFS, RustDesk for remote desktop).

A `pcoff` bash script to remotely switch off the server for the night and refresh backup. No point in having it on while I'm sleeping.

Fulfilled a long-time dream, installed Linux on a MacBook. Got 90 GB storage immediately freed up. And finally feel like memory is more than just a figment of my imagination.

The vault with all personal files was already on an external drive, so migration was a breeze.

One expected problem with the Broadcom Wi-Fi driver. Quickly solved – maybe not as expected, but as, at least, hoped.
# Phone

The laptop with smaller screen and no keyboard. Rings sometimes.

Mostly offline when I'm not at home. Why rely on the Internet when I have all my up-to-date data on the device already?

Obsidian + Syncthing is a dream combination.
# Synchronisation
Syncthing full mesh: PC ↔ Laptop ↔ Phone. The 1 TB vault is on the PC. The laptop and the phone get a ~50 GB subset of the most important files.

Obsidian configuration synced – including plugins, excluding device-specific data and appearance settings.

# Outcome
Robust and convenient infrastructure, and a very happy Kat.