# MOBO-ZERO Snowdive board v1

This board is designed to function standalone. It also is designed and tested to function connected to an expansion board, for instance, the EXP-PALMTOP.

## Requirements

This board works from a 5V/1.5A or 5V/3A input. If you want to get USB host mode out of the, you can use many of the generic "USB-C with data output and charger input" docks; connect the charger first, then plug the USB-C into the board.

You can still use the Pi Zero HDMI port for setup if required for OS setup.

You might benefit from a USB-UART adapter for debugging the system, though it's not required. A USB-UART adapter can be connected into the Picoprobe JST-SH 3pin socket or the addon header. Remember to check config.txt and cmdline.txt to make sure that UART console is enabled.

## Ordering

You can order a batch of these boards installed at JLCPCB.

- [ ] Make sure you download a version that's explicitly tagged as "ordered" in the commit message. Do not order boards that are marked WIP on the silkscreen. If clarity is needed, do reach out.
- [ ] Install [the JLCPCB export plugin](https://github.com/Bouni/kicad-jlcpcb-tools/issues)
- [ ] Run the board DRC, make sure it is clear (Errors 0 Warnings 0).
- [ ] Export the files using the JLC plugin button in the PCB editor. As long as you have checked the DRC to be clear, ignore the spurious DRC warnings raised by the plugin.
- [ ] Find the JLCPCB files exported into `jlcpcb/production_files`.
- [ ] Upload the Gerber file `.zip` into the JLCPCB ordering form. Make sure PCB thickness is 1.6mm, and that you pick `lead-free HASL` option.
- [ ] Check "PCBA". Make sure "Bottom" assembly is picked. Make sure "Economic" is picked unless you want them to solder modems on, too - it will cost a fair bit extra (requires X-Raying the board).
- [ ] Make sure "Check production file" options are selected for both PCB and PCBA.
- [ ] Continue, upload BOM and CPL files.
- [ ] Make sure that no parts are missing in the BOM list, apart from A7682E modems. If any parts are missing, order them individually using the JLCPCB Parts cabinet, and resume ordering after parts have been marked as delivered (usually 1-2 days).
Sometimes there is an option to buy parts off someone else - in that case, parts should be available for use in your PCBA order immediately.
- [ ] Do your best to make sure you get these PCBs fully assembled. Putting extra components onto the boards after receiving them can be an utter chore.
- [ ] On the dialog where JLC asks you to edit component rotations, you can rotate components to match their actual positions, but it's not a hard requirement. At this order value, JLCPCB will re-check rotations for you.
- [ ] On the summary page, pick any code that you feel to fit this board. I usually check "Gateway" for this board.
- [ ] Proceed with placing the order.
- [ ] Monitor your JLCPCB-associated email for any notifications, up until PCB is in production stage. If any PCB problems arise that you feel must be clarified, do reach out.

Notes:

- It's entirely possible that ordering 10pcs will cost around as much as 5pcs.

## Assembly

### After-PCBA steps

- If assembled without a modem, solder on a modem as desired (not required)
- If assembled single-sided, solder on a SIM slot and an addon header as desired (not required)
- If using a flat underside Zero-compatible board, solder it flush onto the board.
- If using a populated underside Zero-compatible board, solder it onto the board using pin headers inbetween.
- Solder the Pi Zero USB testpoints or pads to the corresponding solder points under the board using thin wires (i.e. magnet wire or stranded wire). Check for shorts to GND (in particular the microUSB shield pads) after soldering. Mind the USB data polarity.

## Bringup

### Testing under Linux

Make sure to run raspi-config to enable I2C (or load corresponding I2C overlays for your board), and that `i2c-dev` is added into `/etc/modules`.

### USB subsystem

**Before attempting to work with data on the USB-C port, slide the switch right next to it away from the USB-C port. This will disengage the hardware switch on the USB data pins.**

By default, USB from the Pi Zero is routed directly to the USB-C socket. This allows you to use the USB gadget mode (for networking/serial/storage over USB), as well as the BCM bootloader mode (entered upon boot without an SD card inserted).

If you want to enable the onboard USB hub (including the modem USB downlink and two of the downlinks exposed to a bottom board), you have to run these console commands:

```bash
i2cset -y 1 0x24 7 0xaf; i2cset -y 1 0x24 3 0xef
```

The `i2c-tools` package is a prerequisite for this - you can get it by using `sudo apt install i2c-tools`.

The USB-C socket will then get connected through a USB hub, instead of being connected directly.

Note: This command can also be executed when using a network connection over USB (i.e. USB-Ethernet), but do expect that you might need to open a new SSH session, as the old session might freeze.

### Modem

To power up the modem `+3V5` power rail, issue this command:

```bash
i2cset -y 1 0x25 7 0xef
```

The `i2c-tools` package is a prerequisite for this - you can get it by using `sudo apt install i2c-tools`.

## Notes

- I recommend ordering PCBA (PCB with assembly) for this board.
- The board is prepared for PCBA ordering, use the [kicad-jlcpcb-tools](https://github.com/Bouni/kicad-jlcpcb-tools/) plugin to generate output files.
- I recommend a stencil for assembling this board.

## Info

- Software: Kicad 9
- Version: 1
- PCB size: 111x80
- Layer count: 2/4
- Recommended thickness: 1.6mm
