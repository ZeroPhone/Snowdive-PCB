## Ordering

You can order a batch of these boards assembled at JLCPCB.

- [ ] Make sure you download a version that's explicitly tagged as "ordered" in the commit message. Do not order boards that are marked WIP on the silkscreen. If clarity is needed, do reach out.
- [ ] Install [the JLCPCB export plugin](https://github.com/Bouni/kicad-jlcpcb-tools/issues)
- [ ] Run the board DRC, make sure it is clear (Errors 0 Warnings 0).
- [ ] Export the files using the JLC plugin button in the PCB editor. As long as you have checked the DRC to be clear, ignore the spurious DRC warnings raised by the plugin.
- [ ] Find the JLCPCB files exported into `jlcpcb/production_files`.
- [ ] Upload the Gerber file `.zip` into the JLCPCB ordering form. Make sure PCB thickness is 1.6mm, and that you pick `ENIG` option. This is required for the board to function.
- [ ] Check "PCBA". Make sure "Bottom" assembly is picked. Make sure "Economic" is picked.
- [ ] Make sure "Check production file" options are selected for both PCB and PCBA.
- [ ] Continue, upload BOM and CPL files.
- [ ] Make sure that no parts are missing in the BOM list. If any parts are missing, order them individually using the JLCPCB Parts cabinet, and resume ordering after parts have been marked as delivered (usually 1-2 days).
Sometimes there is an option to buy parts off someone else - in that case, parts should be available for use in your PCBA order immediately.
- [ ] Do your best to make sure you get these PCBs fully assembled. Putting extra components onto the boards after receiving them can be an utter chore.
- [ ] On the dialog where JLC asks you to edit component rotations, you can rotate components to match their actual positions, but it's not a hard requirement. At this order value, JLCPCB will re-check rotations for you.
- [ ] On the summary page, pick any code that you feel to fit this board. I usually pick "Keyboard" for this board.
- [ ] Proceed with placing the order. 
- [ ] Monitor your JLCPCB-associated email for any notifications, up until PCB is in production stage. If any PCB problems arise that you feel must be clarified, do reach out.

Notes:

- It's entirely possible that ordering 10pcs of this board will cost around as much as 5pcs.
