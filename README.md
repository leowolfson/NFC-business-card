# NFC Business Card

A custom business card designed as a printed circuit board (PCB). It combines NFC technology, electronics, and my personal branding in a pocket-sized design.

<img width="675" height="547" alt="PCB photo 6" src="https://github.com/user-attachments/assets/731fea34-50e2-482a-b0d2-8723be7e4357" />


## About the project

Following instructions from Hack Club's Advent day 3 I made a business card with an NFC chip.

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

<img width="763" height="597" alt="PCB photo 4" src="https://github.com/user-attachments/assets/591a7e48-4ec9-431f-8518-80ccbd5b4c6a" />

### PCB Layout

The PCB layout places the electronics beside a rectangular antenna, leaving room for my name, website, GitHub username, and artwork.

<img width="635" height="453" alt="PCB photo 5" src="https://github.com/user-attachments/assets/a35ad273-5ca6-4740-804f-a9eae403c1e9" />

## PCB Renders

| Front | Back |
| :---: | :---: |
| <img width="980" height="586" alt="PCB photo 1" src="https://github.com/user-attachments/assets/40d00556-60d1-4cf4-b4e0-5eb116df4fea" /> | <img width="1001" height="593" alt="PCB photo 2" src="https://github.com/user-attachments/assets/778e5f42-27f2-415d-afc2-1e54af2d813c" /> |

<img width="412" height="565" alt="PCB photo 3" src="https://github.com/user-attachments/assets/d51ebe4d-fb97-4ebf-b0cc-d8b4db7afb1d" />

## Next Steps

- Buy pCb the price is $31.76 but I think there is a new user discount on it
- Program the NFC tag with my portfolio URL.
- Test NFC scanning on compatible phones.
- Verify LED operation and evaluate the antenna's read range.

## Links

- **GitHub:** [@leowolfson](https://github.com/leowolfson)

Designed by Leo Wolfson.
