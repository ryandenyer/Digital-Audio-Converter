# Digital Audio Converter (S/PDIF resampler)

A 50.2 × 20.2 mm, 4-layer board that takes a 3-wire digital audio stream (bit clock, word clock, data), resamples it to a fixed rate, and outputs it as S/PDIF. It has no analogue output.

**Status:** built, and tested on a Nintendo 64 and a Super Nintendo (SNES).

![Assembled board, with a bodge wire on the 5 V rail](pictures/spdif_board.jpeg)

> **Read [Known issues](#known-issues) before ordering this board.** Order from `Gerbers/spdif_resampler.zip` only; the other fabrication files are out of date. The clock ratio wiring does not match the datasheets.

## How it works

```
J1 ──► U1 74HC86 ──► IC1 SRC4190 ──► IC2 DIT4096 ──► J2
       (buffer,      (sample rate    (S/PDIF         (TX+ / TX-)
        L/R swap)     converter)      transmitter)
                          ▲               ▲
                          └── Y1 clock ───┘
```

- **U1 (74HC86)** buffers the inputs. The LRCK gate can also invert the word clock.
- **IC1 (SRC4190)** follows the incoming sample rate and resamples to a rate derived from Y1. It is the clock master for the link to IC2. Its `RDY` output drives `MUTE`, so the output is muted until the rate estimator has settled.
- **IC2 (DIT4096)** encodes the result as S/PDIF. It runs in hardware mode, so no microcontroller is needed.
- **IC3 (LP5907)** makes 3.3 V from the 5 V input.

IC1 to IC2 is 24-bit I2S. Channel status is set to consumer mode, PCM audio, no pre-emphasis (`COPY` = 1, `L` = 0).

The full schematic is in [docs/schematic.pdf](docs/schematic.pdf).

## Connectors

Both are JST SH, 1.0 mm pitch.

**J1, input (6-pin, SM06B-SRSS-TB)**

| Pin | Signal | Notes |
|---|---|---|
| 1 | +5V | Board supply |
| 2 | GND | |
| 3 | BCK | Bit clock, 3.3 V logic |
| 4 | LRCK | Word clock, 3.3 V logic |
| 5 | DATA | Serial audio data, 3.3 V logic |
| 6 | RESET | Active low, 3.3 V logic. **Must be driven or pulled high;** there is no pull-up on the board |

U1 runs from 3.3 V and its inputs are not rated for 5 V logic. The SNES was tested connected directly, without level shifting; see [Known issues](#known-issues).

**J2, output (4-pin, SM04B-SRSS-TB)**

| Pin | Signal | Notes |
|---|---|---|
| 1 | +3V3 | Supply for an external output stage |
| 2 | GND | |
| 3 | TX+ | DIT4096 line driver |
| 4 | TX- | DIT4096 line driver, complement of TX+ |

TX+ and TX- come straight from the DIT4096. The board has no transformer, termination or optical transmitter, so J2 needs an external output stage. The DIT4096 datasheet shows coaxial, balanced and optical circuits.

## DIP switch (SW1)

ON connects the signal to 3.3 V. OFF leaves it pulled low through 47 kΩ.

On the board in the photo the switch is fitted rotated by 180°, so **the numbers printed on it run in the opposite order to the schematic**. This README uses the schematic numbers (SW1-1 to SW1-5). SW1-1 is the position nearest the row of resistors.

| Schematic | Printed on the switch in the photo | Signal | Function | Tested setting |
|---|---|---|---|---|
| SW1-1 | 5 | FS_SEL | Clock ratio. See [Known issues](#known-issues) | OFF |
| SW1-2 | 4 | SWAP_LR | ON inverts LRCK, which swaps left and right for justified formats | OFF |
| SW1-3 | 3 | IFMT0 | Input format | OFF |
| SW1-4 | 2 | IFMT1 | Input format | OFF |
| SW1-5 | 1 | IFMT2 | Input format | ON |

The tested setting is the one in the photo, used for both the N64 and the SNES. It selects 16-bit right-justified input.

**Input format**

| SW1-5 | SW1-4 | SW1-3 | Format |
|---|---|---|---|
| OFF | OFF | OFF | 24-bit left-justified |
| OFF | OFF | ON | 24-bit I2S |
| ON | OFF | OFF | 16-bit right-justified |
| ON | OFF | ON | 18-bit right-justified |
| ON | ON | OFF | 20-bit right-justified |
| ON | ON | ON | 24-bit right-justified |

The two remaining combinations (SW1-5 OFF with SW1-4 ON) are unused.

## Output sample rate

The output rate is the Y1 frequency divided by the clock ratio. IC1 and IC2 must use the same ratio.

With the 24.576 MHz oscillator fitted, that is 48 kHz at 512 fs or 96 kHz at 256 fs.

The schematic labels Y1 `C3391-22.5792`. That symbol was used only for its footprint; the part to fit is the C3391-24.576.

## Bill of materials

| Ref | Qty | Part | Package |
|---|---|---|---|
| IC1 | 1 | TI SRC4190IDBR | SSOP-28 |
| IC2 | 1 | TI DIT4096IPW | TSSOP-28 |
| IC3 | 1 | TI LP5907MFX-3.3/NOPB | SOT-23-5 |
| U1 | 1 | 74HC86 | TSSOP-14 |
| Y1 | 1 | Crystek C3391-24.576, 24.576 MHz | 7.0 × 5.0 mm |
| SW1 | 1 | 5-way DIP switch, KingTek DSHP05TS | SMD, 1.27 mm |
| J1 | 1 | JST SM06B-SRSS-TB | SMD |
| J2 | 1 | JST SM04B-SRSS-TB | SMD |
| C1, C2 | 2 | 10 µF | 0805 |
| C3, C4, C6, C8, C10, C12 | 6 | 0.1 µF | 0603 |
| R1, R2 | 2 | 47 Ω | 0603 |
| R3–R7 | 5 | 47 kΩ | 0603 |

An interactive placement guide is in `spdif_resampler/bom/ibom.html`. Download it and open it in a browser.

## Known issues

The board works on the consoles listed above. These points come from checking the design files against the TI datasheets, not from measurements.

### 1. The clock ratio settings do not match the datasheets

FS_SEL (SW1-1) drives both `MODE0` on IC1 and `CLK1` on IC2, but according to the datasheets the two chips read it the opposite way round:

| SW1-1 | IC1 expects | IC2 expects |
|---|---|---|
| OFF | 512 fs | 256 fs |
| ON | 256 fs | 512 fs |

The board was tested with SW1-1 OFF and produces audio, but its S/PDIF output rate has not been recorded here, so check the rate your receiver reports.

**Schematic fix:** disconnect IC2 pin 4 (`CLK1`) from FS_SEL and tie it to +3V3. Tie IC1 pin 26 (`MODE0`) to GND. Both chips then use 512 fs.

**Possible rework, only if you have trouble (untested):** lift IC2 pin 4 off its pad, bridge it to pin 5 (already at +3V3), and leave SW1-1 OFF. Do not bridge pins 4 and 5 without lifting pin 4, because that also pulls FS_SEL high.

### 2. Some fabrication files are out of date

The DIT4096 needs 5 V on `VDD` (pin 19). Older exports had it on +3V3, along with C10 and C1. The red wire in the photo appears to be a fix for this.

| Files | Exported | State |
|---|---|---|
| `Gerbers/spdif_resampler.zip` | 2026-12-24 | **Current.** Matches the KiCad PCB, `VDD` on +5V |
| `spdif_resampler/spdif_resampler.kicad_pcb.zip` (PCBWay) | 2025-10-16 | Out of date: `VDD` on +3V3 |
| `spdif_resampler/*.gbr`, `*.drl` | 2025-10-03 | Out of date: different layout that needs blind vias |

The current zip has 4 copper layers and through vias only. Its pad connections have been checked against the schematic, but no board has been made from it yet. It still has the clock ratio wiring from issue 1.

### 3. RESET floats if it is not connected

J1 pin 6 goes directly to a CMOS input. If your source has no reset signal, pull the pin up to 3.3 V. 3.3 V is available at J2 pin 1.

### 4. No level shifting for 5 V sources

The inputs go straight to U1, a 74HC86 running from 3.3 V, whose inputs should not go above its supply. The SNES worked connected directly, but a source with 5 V logic would drive U1 outside its ratings, which may shorten its life. For 5 V sources, shift the signals to 3.3 V, or fit an SN74LVC86A in the same TSSOP-14 package, which has 5 V tolerant inputs (not tested on this board).

## Repository layout

| Path | Contents |
|---|---|
| `spdif_resampler/` | KiCad project, plus old fabrication exports |
| `spdif_resampler/bom/` | Interactive BOM |
| `Gerbers/` | Current gerbers and drill files for ordering |
| `docs/` | Schematic PDF |
| `pictures/` | Board photo |

The PCB was last saved in KiCad 9, so use KiCad 9 or later. In KiCad 10, DRC reports no unconnected items or schematic mismatches; its 27 warnings are all about footprint libraries. ERC reports three "power pin not driven" errors, which are only missing power flags.

## Datasheets

- [SRC4190](https://www.ti.com/lit/gpn/src4190)
- [DIT4096](https://www.ti.com/lit/gpn/dit4096)
- [LP5907](https://www.ti.com/lit/gpn/lp5907)
- [SN74HC86](https://www.ti.com/lit/gpn/sn74hc86)
