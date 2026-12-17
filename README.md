# NFC Hacker Business Card

## Project Description

This is my first PCB project, where I designed an NFC-powered hacker business card. The card uses NFC, allowing someone to tap their NFC-enabled phone against it and access information stored on the card, such as a website, portfolio, or contact details.

## Layout Of The Pcb

The design includes a small NFC chip connected to a copper antenna, which receives energy from a nearby phone and allows the chip to communicate with it. I also added some decorations.

During the design process, I focused on making the PCB compact and keeping the component placement organised.

## How Does It Work?

NFC allows two nearby devices to communicate wirelessly over a short distance.

When an NFC-enabled phone is placed near the business card, its electromagnetic field powers the NFC chip through the PCB's copper antenna. The chip then sends the programmed information back to the phone using the same antenna.

The information can include links, contact details, social media profiles, or other useful information.
## Bill of Materials (BOM)

The following components are used in my NFC business card PCB:

| Reference | Component | Value / Part Number | Quantity |
|---|---|---|---|
| U1 | NFC Chip | NT3H2111W0FHKH | 1 |
| AE1 | NFC Antenna | 25 × 48 mm | 1 |
| D1 | LED | LED | 1 |
| R1 | Resistor | 47 Ω | 1 |
| C1 | Capacitor | 220 nF | 1 |

## Manufacturing Cost

The estimated manufacturing cost from JLCPCB is **$42.53**.

| Description | Cost |
|---|---:|
| Setup Fee | $25.75 |
| Stencil | $8.27 |
| Panel | $0.00 |
| Large Size Fee | $0.00 |
| Components (4 items) | $1.58 |
| Feeders Loading Fee | $6.20 |
| SMT Assembly | $0.23 |
| Packaging Fee | $0.50 |
| **Total** | **$42.53** |

## Design Screenshots

<img width="525" height="456" alt="schematic" src="https://github.com/user-attachments/assets/9b07bad7-3168-41af-b928-b8e2fccf1900" />

<img width="735" height="502" alt="pcblayout" src="https://github.com/user-attachments/assets/32e4d48d-aaed-454e-bfc9-f36b141f87f1" />

<img width="629" height="417" alt="3Dpcb" src="https://github.com/user-attachments/assets/178379f8-1a30-4d0b-95a1-aff6b7c22159" />

<img width="682" height="495" alt="Screenshot 2026-12-17 183222" src="https://github.com/user-attachments/assets/da6b4148-89e5-4f25-8b96-a62523582053" />


## What I Learned

Since this was my first PCB project, I got to explore how electronic circuits are designed and how components are connected on a physical board. I also learned about NFC technology, PCB routing, schematic design, and preparing files for manufacturing.

Overall, this project was a fun introduction to electronics and PCB designing, and I'm excited to see my design become a real, working business card :P


## NFC Card Initialization

Once the PCB arrives, the NFC chip needs to be initialized before it can be written to using a phone.

1. Install an NFC app that supports custom NFC commands:
   - NFC Tools for iOS
   - NFC Tools for Android

2. Use the app's Advanced NFC feature to send the following commands:

   ```text
   A2:03:E1:10:6D:00
   A2:04:03:04:D8:00
   A2:05:00:00:FE:00
   ```

3. This formats the NFC chip and prepares it to be written to.

For more information, refer to the [NTAG I2C Eval Board guide](https://github.com/Hugoyhu/NTAG-I2C-Eval-Board).

## Thankyouu
I love you advent
