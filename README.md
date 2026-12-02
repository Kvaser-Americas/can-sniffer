# CAN Sniffer for Kvaser CanKing

**Kvaser Americas · Example extension · Version 1.1.0**

Monitor raw CAN traffic with a fixed-position message display, changing-byte highlighting, and live CAN ID filters. Each source, direction, CAN ID, and frame type stays in its own row, making changes easier to follow. No DBC file is required.

[![Download CAN Sniffer 1.1.0](assets/download-can-sniffer.svg)](https://github.com/Kvaser-Americas/can-sniffer/releases/download/v1.1.0/canking-can-sniffer-1.1.0.tgz)

**Click the green button to download the extension.** Save `canking-can-sniffer-1.1.0.tgz` and install it directly in CanKing using the steps below. You do not need to extract it, use Git, or install development tools.

> **Example software — provided as-is**
>
> This extension is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluating, installing, configuring, testing, and maintaining it, and for determining whether it is suitable for your use. Review its licensing and limitations before use.

## Screenshot

![CAN Sniffer in Kvaser CanKing, displaying fixed-position CAN message rows, highlighted changing bytes, ASCII data, message counts, periods, and last-received times.](assets/can-sniffer.png)

*Screenshot shows the byte-value-change highlighting mode. Available controls depend on the selected mode.*

## Requirements

- Kvaser CanKing 7 with extension installation support.
- A CAN source configured in CanKing and an active measurement to display traffic.
- Appropriate Kvaser hardware and drivers when connecting to a physical CAN bus.

The supplied screenshot shows CanKing 7.6.1. The package documentation identifies CanKing API 7.5.1 as its development baseline; this is not a verified minimum CanKing version. Compatibility with other versions has not been verified here.

## Install

1. Click **Download CAN Sniffer** above and save the `.tgz` file.
2. Open **Kvaser CanKing**.
3. Open the **More (…)** menu and choose **Extensions → Install**.
4. Select `canking-can-sniffer-1.1.0.tgz`.
5. Add or open the **CAN Sniffer** workspace view.
6. Connect a CAN source and start the measurement.

Keep the downloaded file in its original `.tgz` format. If the download button is unavailable, the publisher may not yet have published this version's release attachment.

## Features

- **Fixed-position rows:** One continuously updated row per source, direction, CAN ID, and frame type.
- **Byte-value highlighting:** Highlights payload bytes when their values change.
- **Activity-change highlighting:** An alternative mode highlights changes in byte activity, with adjustable sensitivity.
- **Adjustable color decay:** Red highlights fade over a configurable interval.
- **Live ID filtering:** Include or exclude standard and extended CAN IDs, including masked filters, while a measurement is running.
- **Display controls:** Source filtering, sorting, optional ASCII data, adjustable font size, and settings visibility.
- **Traffic timing:** Frame counts, latest period, time since the last payload change, and time since the last received frame.
- **Quiet and missing messages:** Optional suppression of quiet IDs and gray-out of missing messages after a configurable timeout.
- **Frame indicators:** Classic CAN, CAN FD, RTR, RX, and TX indicators.

## Quick start

1. Select the desired **Source** and sort order.
2. Enable **Activity coloring** and select a **Highlight trigger**.
3. Adjust **Color decay** to control how long changes remain highlighted.
4. Enable **Show ASCII** if a text representation of the payload is useful.
5. Use **Gray missing IDs** and **Missing after** to identify traffic that has stopped arriving.
6. Enter ID rules in **Live filter command**, then apply them. **Hide all**, **Show all**, and **Reset filters** help manage the display.

## Filter examples

Use `+` to include an ID and `-` to exclude it. Values are hexadecimal. Rules are applied from left to right; a later matching rule overrides an earlier one.

| Command | Effect |
| --- | --- |
| `+1F5` | Include standard CAN ID `0x1F5`. |
| `-42E` | Exclude standard CAN ID `0x42E`. |
| `+18FEDF55` | Include extended CAN ID `0x18FEDF55`. |
| `+1F5/7FF` | Include standard ID `0x1F5` using an explicit exact-match mask. |
| `-500700` | Exclude standard IDs `0x500` through `0x5FF`. |

To show only one standard ID, choose **Hide all**, then enter and apply `+1F5`.

## Version 1.1.0

The included package documentation lists activity-change highlighting, continuous color decay, activity sensitivity, missing-message detection, a separate **Last RX** column, and the persistent **Show ASCII** option among the changes in this version.

## Limitations and support

This is example software for self-service use. Highlighting helps you inspect raw payload activity; it does not identify a signal's meaning or replace validation of your system. Display filters affect what is shown in the extension.

Where enabled, use this repository's **Issues** tab to report problems or suggest improvements. Include your CanKing version, extension version, and steps to reproduce the problem. A response or fix is not guaranteed. Do not include confidential traffic or customer data in public reports.

For general Kvaser product information, downloads, and support resources, visit [kvaser.com](https://kvaser.com). This does not imply support for this example extension.

## Distribution and licensing

This repository distributes a built CanKing extension package. The supplied package is marked `UNLICENSED` and does not include an open-source license or the original development source project. Public download availability does not itself grant an open-source license. No additional license permissions are granted by this README.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
