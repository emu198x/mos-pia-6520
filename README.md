# mos-pia-6520

The MOS 6520 peripheral interface adapter, and the Motorola 6821 it matches,
as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-pia-6520`](https://github.com/emu198x/mos-pia-6520/tree/main/crates/emu198x-mos-pia-6520) | [crates.io](https://crates.io/crates/emu198x-mos-pia-6520) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari 800XL and the Commodore PET use it.

## What it models

- **Two 8-bit ports:** each with a data direction register and an output
  register, behind four addresses. Control register bit 2 chooses whether
  the data address reaches the direction register or the port.
- **Control lines:** CA1, CA2, CB1 and CB2 with edge-triggered interrupt
  flags, and the IRQ output they raise.
- **Set/reset output on CB2:** the level the CPU has chosen to drive.

Unlike the 6522 VIA, the PIA has no timers and no shift register.

The chip exposes its state through accessors and is stepped by the machine
that owns it. It owns no bus and makes no callbacks: the machine reads and
drives its pins between operations.

It models one PIA and makes no distinction between the 6520 and the 6821,
or between silicon revisions. The source calls it the 6520/6821 and does
not say how they differ. I have not checked whether any revision behaves
differently.

## Using it

```rust
use emu198x_mos_pia_6520::Pia6520;

let mut pia = Pia6520::new();
// Make port A's low nibble an output, then switch address 0 to the port.
pia.write(1, 0x00);
pia.write(0, 0x0F);
pia.write(1, 0x04);
pia.write(0, 0x0B);
let value = pia.read(0);
```

The [API documentation](https://docs.rs/emu198x-mos-pia-6520) is on docs.rs.

## How it is checked

The tests are in
[`src/lib.rs`](https://github.com/emu198x/mos-pia-6520/blob/main/crates/emu198x-mos-pia-6520/src/lib.rs).
The test module carries no header, and no test names a source. They check the
register layout and behaviour the crate documentation describes.

| Area | Checked against |
|---|---|
| Reset state, direction-register switching, port masking | No source named in the tests |
| Interrupt flags, edge select, enable bits, flag clearing on read | No source named in the tests |
| Control register write masks, CB2 and port B output | No source named in the tests |

No test here compares the crate with a real 6520 or 6821, or with the Atari
800XL or PET firmware.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-pia-6520),
where this chip's issues carry the `chip:mos-pia-6520` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip. One open issue records missing
behaviour; it is listed under "Not modelled".

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **Complete pulse and handshake output phases.** The chip lacks them. The
  one control-line output it reports is CB2's set/reset level, and `None`
  while CB2 is an input. The issue says firmware that uses set/reset outputs
  does not qualify the other modes.
  ([emu198x#349](https://github.com/emu198x/emu198x/issues/349))

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the chip's revision, include
the program or register sequence, and say what real hardware does and how
you know: a datasheet page, a recording, or a test ROM.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-pia-6520/blob/main/crates/emu198x-mos-pia-6520/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
