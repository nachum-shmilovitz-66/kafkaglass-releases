# KafkaGlass

Installers for **KafkaGlass**, a desktop app for looking into Apache Kafka and managing it. By Shmilovitz.

- Browse topics, and read, search and filter messages: JSON, Avro, Protobuf and text.
- Send messages, create topics, follow consumer groups and reset their offsets.
- Always see which cluster you are in: each connection has its own color and name on every tab.
- A connection can be read-only: KafkaGlass then changes nothing in that cluster.
- Bring your connections from Kadeck. Imported connections start read-only.
- The `kafkaglass` command does the same from a terminal.

This repository holds only the released installers. Download them from
[Releases](https://github.com/nachum-shmilovitz-66/kafkaglass-releases/releases/latest).

## Install

| System | File | How |
|---|---|---|
| macOS 12 or later, Apple silicon | `KafkaGlass-<version>.pkg` | Open it and follow the installer (signed and notarized by Apple). |
| Windows 10 or 11, x64 | `KafkaGlass-<version>-Setup-x64.exe` | Run it. If SmartScreen says it protected your PC, choose **More info** ▸ **Run anyway**: the setup isn't code-signed yet. |

There is no version for Intel Macs or Linux yet. The setup installs under Program Files. A PC with an ARM processor needs Windows 11, and nobody has tried it there yet.

`KafkaGlass-<version>-mac-arm64.zip`, `update.json` and `update.json.sig` are for the app's own update. You don't need them.

## Check a download

`SHA256SUMS` lists the checksum of every file in the release: `shasum -a 256 -c SHA256SUMS --ignore-missing`.

## Privacy

KafkaGlass talks to the Kafka servers and schema registries you enter, and to nothing else on its own except GitHub, to look
for a newer version; you can turn that off in Settings. Connections are encrypted on your computer, and their passwords are in
the macOS Keychain, or on Windows in a file that only your Windows account can open. Reading messages leaves no trace in Kafka: KafkaGlass joins no consumer group and commits no offsets.
Send Feedback runs only when you press Send. It sends what you write and choose to attach, with the KafkaGlass version, your
system, the computer's name and the number of connections.
Reports are kept in the developer's private store on Cloudflare and deleted after 12 months.

## Names

Apache Kafka is a trademark of the Apache Software Foundation. Kadeck is a product of its maker. KafkaGlass is not affiliated
with either.
