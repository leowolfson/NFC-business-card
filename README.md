# NFC Business Card

A custom business card designed as a printed circuit board (PCB). It combines NFC technology, electronics, and my personal branding in a pocket-sized design.

![Angled 3D render of the NFC business card]()

## About the project

I wanted to create a business card that was more interesting than a traditional paper card and reflected my interests in electronics, programming, and hardware design.

The card uses a PCB antenna and an NFC tag IC. The goal is to share my portfolio by tapping the card with an NFC-enabled phone. The design also includes an LED circuit intended to indicate when energy is available from the reader, without a battery.

The black solder mask, white silkscreen, and custom technology-themed icons give the board its own personality.

## Features

- NFC antenna integrated into the PCB
- Contactless portfolio sharing (once the tag is programmed)
- LED indicator circuit using harvested NFC energy
- Custom silkscreen artwork inspired by electronics and coding
- Rounded card-shaped PCB
- Designed in KiCad

## Hardware

| Reference | Component | Value / Part |
| :--- | :--- | :--- |
| U1 | NFC tag IC | NT3H2111W0FHKH |
| AE1 | PCB NFC antenna | 25 × 48 mm |
| D1 | LED | LED indicator |
| R1 | Resistor | 47 Ω |
| C1 | Capacitor | 220 nF |

### Schematic

The schematic connects the NFC tag IC to the antenna and includes the LED, current-limiting resistor, and capacitor.

![NFC business card schematic in KiCad]()

### PCB Layout

The PCB layout places the electronics beside a rectangular antenna, leaving room for my name, website, GitHub username, and artwork.

![Routed PCB layout in KiCad]()

## PCB Renders

| Front | Back |
| :---: | :---: |
| ![Front of the PCB]() | ![Back of the PCB]() |

![Close-up 3D view of the business card]()

## Next Steps

- Manufacture and assemble the PCB.
- Program the NFC tag with my portfolio URL.
- Test NFC scanning on compatible phones.
- Verify LED operation and evaluate the antenna's read range.

## Links

- **GitHub:** [@leowolfson](https://github.com/leowolfson)

Designed by Leo Wolfson.
