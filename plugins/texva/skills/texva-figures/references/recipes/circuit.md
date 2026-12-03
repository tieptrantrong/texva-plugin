# Recipe: electric circuits (mạch điện)

Way: `spec.shapes` with the circuit symbols: `battery`, `cell`, `switchsym` (khoá K), `bulb` (đèn), `resistor`,
`rheostat`, `ammeter`, `voltmeter`, `capacitor`, `diode`, `led`, `fuse`, `ground`.

1. Put the symbols on a rectangle's sides like a textbook: the source on one side, the others spread along the rest, each
   symbol's box about 1–2 units long and centred ON the side's line (horizontal side: a box 2 wide × 1 high centred on it;
   vertical side: 1 wide × 2 high, or `rotate` 90).
2. Wires: one `line` (2 or more points, corners included) per stretch between two neighbours, ending EXACTLY at each
   symbol's box edge. Never one rectangle frame behind the symbols: it runs straight through them.
3. `ammeter` / `voltmeter`: `label` "A" / "V". Names and values as `text` beside the symbol, outside the wire:
   `"$R_1 = 4\,\Omega$"`, `"$U = 12\,V$"`, "K", "Đ".
4. A voltmeter is in parallel: its own two wires from the two ends of the part it measures.
5. Look: every wire meets its symbols, nothing crosses a symbol, labels clear of wires.

Example: mach-dien-noi-tiep.json
