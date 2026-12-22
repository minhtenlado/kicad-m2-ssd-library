# KiCad M.2 SSD Library

KiCad symbols, footprints and 3D STEP models for M.2 (NGFF) connectors and NVMe or SATA SSDs. Sockets with key M, B, E and A, ten heights from 2.3 to 8.5 mm, vertical and mid-mount types, SSD sizes 2230, 2242, 2260, 2280 and 22110, and the stand-offs that go with them.

Place one symbol, for example `M2_Slot_KeyM_H4.2_2280`, and update the PCB: the footprint arrives with the socket, the SSD outline, the stand-off hole and one 3D model of the complete set: socket, SSD, stand-off and screw.

*[Tiếng Việt](README.vi.md)*

![One symbol brings the footprint, the socket and the SSD](images/symbol_to_3d.png)

## Contents

| Library | Parts | What it is |
|---|---|---|
| [`M2_Slot_KeyM`](#slot-m) | 60 | Key M socket together with the SSD and its stand-off hole: 2230, 2242, 2260, 2280, 22110 and a combined 2230-2280 version |
| [`M2_Slot_KeyB`](#slot-b) | 45 | The same for key B sockets, which take B+M SSDs |
| [`M2_Socket`](#socket) | 41 | Socket only: keys A, B, E, M at all heights, vertical (key M), mid mount |
| [`M2_SSD_Outline`](#outline) | 50 | SSD outline without pads, for a socket footprint you already have |
| [`M2_Standoff`](#standoff) | 18 | SMT stand-offs for every height, flat M3 and shouldered M2 |
| [`SSD_M2`](#symbols) (symbols) | 169 | One symbol for every slot, socket and stand-off above, plus five without a fixed footprint |

The 174 STEP files are drawn from scratch: 95 complete sets (socket, SSD, stand-off and screw in one file) and 79 single parts (41 sockets, 20 SSDs, 18 stand-offs). No manufacturer CAD files are included.

More on this page: [install](#install), [choose a height](#height), [use](#use), [pin tables](#pins), [dimensions and sources](#dimensions), [what was tested](#tested).

```
symbols/      SSD_M2.kicad_sym
footprints/   five .pretty libraries, 214 footprints
3dmodels/     one folder, SSD_M2.3dshapes: 95 complete sets, 79 single parts
images/       one picture per part, same name as the part
```

<a id="install"></a>
## Install

1. Clone or unzip the repository to a permanent place.
2. *Preferences > Manage Symbol Libraries...*: add `symbols/SSD_M2.kicad_sym`.
3. *Preferences > Manage Footprint Libraries...*: add the five `.pretty` folders inside `footprints/`. Keep the nicknames KiCad proposes (`M2_Slot_KeyM` and so on), the symbols refer to them.

No path variable is needed. The footprints look for their 3D models in `../../3dmodels`, seen from their own library folder. So leave `footprints/` and `3dmodels/` side by side. The repository as a whole can be moved.

<details>
<summary>Keep the library inside one project instead</summary>

Copy the repository to `lib/SSD_M2` in the project folder and use these two files, `sym-lib-table` and `fp-lib-table`:

```
(sym_lib_table
  (version 7)
  (lib (name "SSD_M2")(type "KiCad")(uri "${KIPRJMOD}/lib/SSD_M2/symbols/SSD_M2.kicad_sym")(options "")(descr "M.2 slots, sockets and stand-offs"))
)
```

```
(fp_lib_table
  (version 7)
  (lib (name "M2_Slot_KeyM")(type "KiCad")(uri "${KIPRJMOD}/lib/SSD_M2/footprints/M2_Slot_KeyM.pretty")(options "")(descr "M.2 key M slots with SSD"))
  (lib (name "M2_Slot_KeyB")(type "KiCad")(uri "${KIPRJMOD}/lib/SSD_M2/footprints/M2_Slot_KeyB.pretty")(options "")(descr "M.2 key B slots with SSD"))
  (lib (name "M2_Socket")(type "KiCad")(uri "${KIPRJMOD}/lib/SSD_M2/footprints/M2_Socket.pretty")(options "")(descr "M.2 sockets"))
  (lib (name "M2_SSD_Outline")(type "KiCad")(uri "${KIPRJMOD}/lib/SSD_M2/footprints/M2_SSD_Outline.pretty")(options "")(descr "M.2 SSD outlines"))
  (lib (name "M2_Standoff")(type "KiCad")(uri "${KIPRJMOD}/lib/SSD_M2/footprints/M2_Standoff.pretty")(options "")(descr "M.2 stand-offs"))
)
```

</details>

<a id="height"></a>
## Choose a height

| Class | Socket height | Card above PCB | Stand-off | SSD | Tallest part under the SSD | Source |
|---|---|---|---|---|---|---|
| **H2.3** | 2.25 mm max | 0.40 mm | 0.35 mm | single-sided only | none | [1] table 14 |
| **H2.5** | 2.45 mm max | 0.60 mm | 0.55 mm | single-sided only | none | [1] table 14 |
| **H2.8** | 2.75 mm max | 0.85 mm | 0.80 mm | single-sided | none | [1] table 14 |
| **H3.2** | 3.20 mm max | 1.50 mm | 1.45 mm | double-sided | none | [1] table 14, fig. 70 |
| **H4.2** | 4.20 mm max | 2.50 mm | 2.45 mm | double-sided | 0.8 mm | [1] table 14, fig. 71 |
| **H4.8** | 4.80 mm | 3.20 mm | 3.15 mm | double-sided | 1.5 mm | 3.60 - 0.40, [4] |
| **H5.8** | 5.80 mm max | 4.05 mm | 4.00 mm | double-sided | 2.4 mm | [note](#h58) |
| **H6.4** | 6.40 mm | 4.92 mm | 4.87 mm | double-sided | 3.2 mm | 5.32 - 0.40, [5] |
| **H6.7** | 6.70 mm | 5.00 mm | 4.95 mm | double-sided | 3.3 mm | [6] |
| **H8.5** | 8.50 mm | 6.66 mm | 6.60 mm | double-sided | 5.0 mm | 7.06 - 0.40, [8] |

H2.3 to H6.7 share one land pattern, so the board can stay the same when the socket height changes. H8.5 needs its own. The numbers in brackets are the [sources](#sources).

![Socket heights](images/socket_heights.png)

<a id="use"></a>
## Use

**Slot.** Press A in the schematic editor and type what you need, for example `KeyM 2280`. The names read `M2_Slot_Key<key>_H<socket height>_<SSD size>`. After *Update PCB from Schematic* the socket, the SSD and the stand-off hole are on the board, in 3D as well. The outline is printed on the silkscreen and the courtyard covers module and stand-off, so DRC reports every part that ends up under the SSD.

**3D model.** Each slot has one STEP file, named like the footprint, with socket, SSD, stand-off and screw in place. The footprints load it by themselves. To add it by hand to another footprint, open *Footprint Properties > 3D Models*, choose `3dmodels/SSD_M2.3dshapes/M2_Slot_Key<key>_H<height>_<size>.step` and leave offset and rotation at 0 and scale at 1: the origin is the centre of the land pattern. A single `.kicad_mod` copied into another library loses its model, because the path is relative. Add the library folder instead, or choose the file again.

**Pin types.** Each pin has the direction the host board sees: PETp0 is an input, because the host drives it. If the pins of the host symbol are typed as well, ERC passes when host TX goes to PET and host RX to PER, and reports a swapped pair. Connect `MP` to GND. It is the pad name of the metal tabs and of the stand-off.

**With KiCad's own symbols.** Pad numbers match `Connector:Bus_M.2_Socket_A`, `_B`, `_E` and `_M`. These have no `MP` pin, so tabs and stand-off stay unconnected, and a footprint search that filters by pin count hides the footprints of this library. The same search offers `Connector_PCBEdge:M.2_*`. That is the edge of an M.2 card, not a socket: its pins are mirrored and half of them are on the back.

**Stand-off.** The slot footprints have the hole already: 4.20 mm plated, 6.50 mm pad, centred on the half hole of the SSD, for an SMT stand-off of the height given in the table above. The 3D model shows the shouldered M2 type with an M2 screw, for H2.3 to H2.8 the flat M3 type with an M3 screw. Both fit the same pad. The stand-off then has no line of its own in the BOM. If you want one, place a symbol such as `M2_Standoff_H4.2_L2.45_M2` and tick *Exclude from board* in its properties.

If you work with `M2_Socket` or `M2_SSD_Outline` instead, add a footprint from `M2_Standoff`: select it, right-click, *Position Relative To...*, pick the socket and enter X 0 and:

| SSD | H2.3 to H6.7 | H8.5 |
|---|---|---|
| 2230 | Y 29.75 | Y 29.10 |
| 2242 | Y 41.75 | Y 41.10 |
| 2260 | Y 59.75 | Y 59.10 |
| 2280 | Y 79.75 | Y 79.10 |
| 22110 | Y 109.75 | Y 109.10 |

These offsets are for a socket at rotation 0. Turn socket and stand-off together afterwards.

**Combined 2230-2280 slot.** It has all four stand-off holes. Fit only the stand-off that is in use: one that stays under a longer double-sided SSD touches its components. The 3D model shows a 2280 SSD. For another size choose the set of that size, for example `M2_Slot_KeyM_H4.2_2242.step`.

**Outline only.** Put the two circles of `M2_SSD_*` on the peg holes of your own socket. Pick the height class of that socket, it sets the height of the 3D model.

**Mid mount.** The PCB opening is shown on `Dwgs.User`. Draw it on `Edge.Cuts` yourself.

<a id="components"></a>
# Components

How to read the pictures: the left half is the 3D view from KiCad 10, the right half shows the footprint from above and a side view to the same scale. Dimensions are in mm. Orange is copper, black is silkscreen, grey is the outline on `F.Fab`, the dashed magenta line is the courtyard. Positions are (X, Y) from the blue cross, the origin of the footprint. Click a picture to enlarge it.

In the text beside it, *Stand-off* gives length, type (M2 has a shoulder, M3 is flat) and position. *Drawing* names the parts whose drawings the land pattern was compared with, `x` is a digit or letter that does not change the footprint.

<a id="slot-m"></a>
## M2_Slot_KeyM

Socket, SSD and stand-off hole in one part. The symbol has the same name. All of them have 67 contacts, two metal tabs and two peg holes like the [key M socket](#socket), a plated stand-off hole Ø4.20 and a pad of Ø6.50 mm.

Jump to a part:

| | 2230 | 2242 | 2260 | 2280 | 2230-2280 | 22110 |
|---|---|---|---|---|---|---|
| **H2.3** | [2230](#m2_slot_keym_h2.3_2230) | [2242](#m2_slot_keym_h2.3_2242) | [2260](#m2_slot_keym_h2.3_2260) | [2280](#m2_slot_keym_h2.3_2280) | [2230-2280](#m2_slot_keym_h2.3_2230-2280) | [22110](#m2_slot_keym_h2.3_22110) |
| **H2.5** | [2230](#m2_slot_keym_h2.5_2230) | [2242](#m2_slot_keym_h2.5_2242) | [2260](#m2_slot_keym_h2.5_2260) | [2280](#m2_slot_keym_h2.5_2280) | [2230-2280](#m2_slot_keym_h2.5_2230-2280) | [22110](#m2_slot_keym_h2.5_22110) |
| **H2.8** | [2230](#m2_slot_keym_h2.8_2230) | [2242](#m2_slot_keym_h2.8_2242) | [2260](#m2_slot_keym_h2.8_2260) | [2280](#m2_slot_keym_h2.8_2280) | [2230-2280](#m2_slot_keym_h2.8_2230-2280) | [22110](#m2_slot_keym_h2.8_22110) |
| **H3.2** | [2230](#m2_slot_keym_h3.2_2230) | [2242](#m2_slot_keym_h3.2_2242) | [2260](#m2_slot_keym_h3.2_2260) | [2280](#m2_slot_keym_h3.2_2280) | [2230-2280](#m2_slot_keym_h3.2_2230-2280) | [22110](#m2_slot_keym_h3.2_22110) |
| **H4.2** | [2230](#m2_slot_keym_h4.2_2230) | [2242](#m2_slot_keym_h4.2_2242) | [2260](#m2_slot_keym_h4.2_2260) | [2280](#m2_slot_keym_h4.2_2280) | [2230-2280](#m2_slot_keym_h4.2_2230-2280) | [22110](#m2_slot_keym_h4.2_22110) |
| **H4.8** | [2230](#m2_slot_keym_h4.8_2230) | [2242](#m2_slot_keym_h4.8_2242) | [2260](#m2_slot_keym_h4.8_2260) | [2280](#m2_slot_keym_h4.8_2280) | [2230-2280](#m2_slot_keym_h4.8_2230-2280) | [22110](#m2_slot_keym_h4.8_22110) |
| **H5.8** | [2230](#m2_slot_keym_h5.8_2230) | [2242](#m2_slot_keym_h5.8_2242) | [2260](#m2_slot_keym_h5.8_2260) | [2280](#m2_slot_keym_h5.8_2280) | [2230-2280](#m2_slot_keym_h5.8_2230-2280) | [22110](#m2_slot_keym_h5.8_22110) |
| **H6.4** | [2230](#m2_slot_keym_h6.4_2230) | [2242](#m2_slot_keym_h6.4_2242) | [2260](#m2_slot_keym_h6.4_2260) | [2280](#m2_slot_keym_h6.4_2280) | [2230-2280](#m2_slot_keym_h6.4_2230-2280) | [22110](#m2_slot_keym_h6.4_22110) |
| **H6.7** | [2230](#m2_slot_keym_h6.7_2230) | [2242](#m2_slot_keym_h6.7_2242) | [2260](#m2_slot_keym_h6.7_2260) | [2280](#m2_slot_keym_h6.7_2280) | [2230-2280](#m2_slot_keym_h6.7_2230-2280) | [22110](#m2_slot_keym_h6.7_22110) |
| **H8.5** | [2230](#m2_slot_keym_h8.5_2230) | [2242](#m2_slot_keym_h8.5_2242) | [2260](#m2_slot_keym_h8.5_2260) | [2280](#m2_slot_keym_h8.5_2280) | [2230-2280](#m2_slot_keym_h8.5_2230-2280) | [22110](#m2_slot_keym_h8.5_22110) |

#### Slot KeyM H2.3

3D model: <code>M2_Slot_KeyM_H2.3_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2230.png" width="400" alt="M2_Slot_KeyM_H2.3_2230"></td><td><a id="m2_slot_keym_h2.3_2230"></a><b><code>M2_Slot_KeyM_H2.3_2230</code></b><br>SSD: 2230 (22 × 30), single-sided, key M<br>Socket: key M, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2242.png" width="400" alt="M2_Slot_KeyM_H2.3_2242"></td><td><a id="m2_slot_keym_h2.3_2242"></a><b><code>M2_Slot_KeyM_H2.3_2242</code></b><br>SSD: 2242 (22 × 42), single-sided, key M<br>Socket: key M, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2260.png" width="400" alt="M2_Slot_KeyM_H2.3_2260"></td><td><a id="m2_slot_keym_h2.3_2260"></a><b><code>M2_Slot_KeyM_H2.3_2260</code></b><br>SSD: 2260 (22 × 60), single-sided, key M<br>Socket: key M, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2280.png" width="400" alt="M2_Slot_KeyM_H2.3_2280"></td><td><a id="m2_slot_keym_h2.3_2280"></a><b><code>M2_Slot_KeyM_H2.3_2280</code></b><br>SSD: 2280 (22 × 80), single-sided, key M<br>Socket: key M, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2230-2280.png" width="400" alt="M2_Slot_KeyM_H2.3_2230-2280"></td><td><a id="m2_slot_keym_h2.3_2230-2280"></a><b><code>M2_Slot_KeyM_H2.3_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, single-sided<br>Socket: key M, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_22110.png" width="400" alt="M2_Slot_KeyM_H2.3_22110"></td><td><a id="m2_slot_keym_h2.3_22110"></a><b><code>M2_Slot_KeyM_H2.3_22110</code></b><br>SSD: 22110 (22 × 110), single-sided, key M<br>Socket: key M, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: M.2 specification only</td></tr>
</table>

#### Slot KeyM H2.5

3D model: <code>M2_Slot_KeyM_H2.5_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2230.png" width="400" alt="M2_Slot_KeyM_H2.5_2230"></td><td><a id="m2_slot_keym_h2.5_2230"></a><b><code>M2_Slot_KeyM_H2.5_2230</code></b><br>SSD: 2230 (22 × 30), single-sided, key M<br>Socket: key M, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2242.png" width="400" alt="M2_Slot_KeyM_H2.5_2242"></td><td><a id="m2_slot_keym_h2.5_2242"></a><b><code>M2_Slot_KeyM_H2.5_2242</code></b><br>SSD: 2242 (22 × 42), single-sided, key M<br>Socket: key M, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2260.png" width="400" alt="M2_Slot_KeyM_H2.5_2260"></td><td><a id="m2_slot_keym_h2.5_2260"></a><b><code>M2_Slot_KeyM_H2.5_2260</code></b><br>SSD: 2260 (22 × 60), single-sided, key M<br>Socket: key M, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2280.png" width="400" alt="M2_Slot_KeyM_H2.5_2280"></td><td><a id="m2_slot_keym_h2.5_2280"></a><b><code>M2_Slot_KeyM_H2.5_2280</code></b><br>SSD: 2280 (22 × 80), single-sided, key M<br>Socket: key M, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2230-2280.png" width="400" alt="M2_Slot_KeyM_H2.5_2230-2280"></td><td><a id="m2_slot_keym_h2.5_2230-2280"></a><b><code>M2_Slot_KeyM_H2.5_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, single-sided<br>Socket: key M, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_22110.png" width="400" alt="M2_Slot_KeyM_H2.5_22110"></td><td><a id="m2_slot_keym_h2.5_22110"></a><b><code>M2_Slot_KeyM_H2.5_22110</code></b><br>SSD: 22110 (22 × 110), single-sided, key M<br>Socket: key M, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT245M0x001</td></tr>
</table>

#### Slot KeyM H2.8

3D model: <code>M2_Slot_KeyM_H2.8_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2230.png" width="400" alt="M2_Slot_KeyM_H2.8_2230"></td><td><a id="m2_slot_keym_h2.8_2230"></a><b><code>M2_Slot_KeyM_H2.8_2230</code></b><br>SSD: 2230 (22 × 30), single-sided, key M<br>Socket: key M, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2242.png" width="400" alt="M2_Slot_KeyM_H2.8_2242"></td><td><a id="m2_slot_keym_h2.8_2242"></a><b><code>M2_Slot_KeyM_H2.8_2242</code></b><br>SSD: 2242 (22 × 42), single-sided, key M<br>Socket: key M, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2260.png" width="400" alt="M2_Slot_KeyM_H2.8_2260"></td><td><a id="m2_slot_keym_h2.8_2260"></a><b><code>M2_Slot_KeyM_H2.8_2260</code></b><br>SSD: 2260 (22 × 60), single-sided, key M<br>Socket: key M, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2280.png" width="400" alt="M2_Slot_KeyM_H2.8_2280"></td><td><a id="m2_slot_keym_h2.8_2280"></a><b><code>M2_Slot_KeyM_H2.8_2280</code></b><br>SSD: 2280 (22 × 80), single-sided, key M<br>Socket: key M, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2230-2280.png" width="400" alt="M2_Slot_KeyM_H2.8_2230-2280"></td><td><a id="m2_slot_keym_h2.8_2230-2280"></a><b><code>M2_Slot_KeyM_H2.8_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, single-sided<br>Socket: key M, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_22110.png" width="400" alt="M2_Slot_KeyM_H2.8_22110"></td><td><a id="m2_slot_keym_h2.8_22110"></a><b><code>M2_Slot_KeyM_H2.8_22110</code></b><br>SSD: 22110 (22 × 110), single-sided, key M<br>Socket: key M, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT275M0x001</td></tr>
</table>

#### Slot KeyM H3.2

3D model: <code>M2_Slot_KeyM_H3.2_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2230.png" width="400" alt="M2_Slot_KeyM_H3.2_2230"></td><td><a id="m2_slot_keym_h3.2_2230"></a><b><code>M2_Slot_KeyM_H3.2_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>Socket: key M, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2242.png" width="400" alt="M2_Slot_KeyM_H3.2_2242"></td><td><a id="m2_slot_keym_h3.2_2242"></a><b><code>M2_Slot_KeyM_H3.2_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>Socket: key M, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2260.png" width="400" alt="M2_Slot_KeyM_H3.2_2260"></td><td><a id="m2_slot_keym_h3.2_2260"></a><b><code>M2_Slot_KeyM_H3.2_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>Socket: key M, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2280.png" width="400" alt="M2_Slot_KeyM_H3.2_2280"></td><td><a id="m2_slot_keym_h3.2_2280"></a><b><code>M2_Slot_KeyM_H3.2_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>Socket: key M, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2230-2280.png" width="400" alt="M2_Slot_KeyM_H3.2_2230-2280"></td><td><a id="m2_slot_keym_h3.2_2230-2280"></a><b><code>M2_Slot_KeyM_H3.2_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, double-sided<br>Socket: key M, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_22110.png" width="400" alt="M2_Slot_KeyM_H3.2_22110"></td><td><a id="m2_slot_keym_h3.2_22110"></a><b><code>M2_Slot_KeyM_H3.2_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>Socket: key M, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
</table>

#### Slot KeyM H4.2

3D model: <code>M2_Slot_KeyM_H4.2_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2230.png" width="400" alt="M2_Slot_KeyM_H4.2_2230"></td><td><a id="m2_slot_keym_h4.2_2230"></a><b><code>M2_Slot_KeyM_H4.2_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>Socket: key M, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2242.png" width="400" alt="M2_Slot_KeyM_H4.2_2242"></td><td><a id="m2_slot_keym_h4.2_2242"></a><b><code>M2_Slot_KeyM_H4.2_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>Socket: key M, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2260.png" width="400" alt="M2_Slot_KeyM_H4.2_2260"></td><td><a id="m2_slot_keym_h4.2_2260"></a><b><code>M2_Slot_KeyM_H4.2_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>Socket: key M, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2280.png" width="400" alt="M2_Slot_KeyM_H4.2_2280"></td><td><a id="m2_slot_keym_h4.2_2280"></a><b><code>M2_Slot_KeyM_H4.2_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>Socket: key M, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2230-2280.png" width="400" alt="M2_Slot_KeyM_H4.2_2230-2280"></td><td><a id="m2_slot_keym_h4.2_2230-2280"></a><b><code>M2_Slot_KeyM_H4.2_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, double-sided<br>Socket: key M, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_22110.png" width="400" alt="M2_Slot_KeyM_H4.2_22110"></td><td><a id="m2_slot_keym_h4.2_22110"></a><b><code>M2_Slot_KeyM_H4.2_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>Socket: key M, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT420M0x001</td></tr>
</table>

#### Slot KeyM H4.8

3D model: <code>M2_Slot_KeyM_H4.8_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2230.png" width="400" alt="M2_Slot_KeyM_H4.8_2230"></td><td><a id="m2_slot_keym_h4.8_2230"></a><b><code>M2_Slot_KeyM_H4.8_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>Socket: key M, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2242.png" width="400" alt="M2_Slot_KeyM_H4.8_2242"></td><td><a id="m2_slot_keym_h4.8_2242"></a><b><code>M2_Slot_KeyM_H4.8_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>Socket: key M, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2260.png" width="400" alt="M2_Slot_KeyM_H4.8_2260"></td><td><a id="m2_slot_keym_h4.8_2260"></a><b><code>M2_Slot_KeyM_H4.8_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>Socket: key M, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2280.png" width="400" alt="M2_Slot_KeyM_H4.8_2280"></td><td><a id="m2_slot_keym_h4.8_2280"></a><b><code>M2_Slot_KeyM_H4.8_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>Socket: key M, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2230-2280.png" width="400" alt="M2_Slot_KeyM_H4.8_2230-2280"></td><td><a id="m2_slot_keym_h4.8_2230-2280"></a><b><code>M2_Slot_KeyM_H4.8_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, double-sided<br>Socket: key M, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_22110.png" width="400" alt="M2_Slot_KeyM_H4.8_22110"></td><td><a id="m2_slot_keym_h4.8_22110"></a><b><code>M2_Slot_KeyM_H4.8_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>Socket: key M, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
</table>

#### Slot KeyM H5.8

3D model: <code>M2_Slot_KeyM_H5.8_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2230.png" width="400" alt="M2_Slot_KeyM_H5.8_2230"></td><td><a id="m2_slot_keym_h5.8_2230"></a><b><code>M2_Slot_KeyM_H5.8_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>Socket: key M, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2242.png" width="400" alt="M2_Slot_KeyM_H5.8_2242"></td><td><a id="m2_slot_keym_h5.8_2242"></a><b><code>M2_Slot_KeyM_H5.8_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>Socket: key M, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2260.png" width="400" alt="M2_Slot_KeyM_H5.8_2260"></td><td><a id="m2_slot_keym_h5.8_2260"></a><b><code>M2_Slot_KeyM_H5.8_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>Socket: key M, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2280.png" width="400" alt="M2_Slot_KeyM_H5.8_2280"></td><td><a id="m2_slot_keym_h5.8_2280"></a><b><code>M2_Slot_KeyM_H5.8_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>Socket: key M, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2230-2280.png" width="400" alt="M2_Slot_KeyM_H5.8_2230-2280"></td><td><a id="m2_slot_keym_h5.8_2230-2280"></a><b><code>M2_Slot_KeyM_H5.8_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, double-sided<br>Socket: key M, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_22110.png" width="400" alt="M2_Slot_KeyM_H5.8_22110"></td><td><a id="m2_slot_keym_h5.8_22110"></a><b><code>M2_Slot_KeyM_H5.8_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>Socket: key M, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT580M0x001</td></tr>
</table>

#### Slot KeyM H6.4

3D model: <code>M2_Slot_KeyM_H6.4_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2230.png" width="400" alt="M2_Slot_KeyM_H6.4_2230"></td><td><a id="m2_slot_keym_h6.4_2230"></a><b><code>M2_Slot_KeyM_H6.4_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>Socket: key M, 6.40 mm<br>Card: 4.92 mm above the PCB<br>Stand-off: 4.87 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 3.2 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2242.png" width="400" alt="M2_Slot_KeyM_H6.4_2242"></td><td><a id="m2_slot_keym_h6.4_2242"></a><b><code>M2_Slot_KeyM_H6.4_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>Socket: key M, 6.40 mm<br>Card: 4.92 mm above the PCB<br>Stand-off: 4.87 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 3.2 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2260.png" width="400" alt="M2_Slot_KeyM_H6.4_2260"></td><td><a id="m2_slot_keym_h6.4_2260"></a><b><code>M2_Slot_KeyM_H6.4_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>Socket: key M, 6.40 mm<br>Card: 4.92 mm above the PCB<br>Stand-off: 4.87 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 3.2 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2280.png" width="400" alt="M2_Slot_KeyM_H6.4_2280"></td><td><a id="m2_slot_keym_h6.4_2280"></a><b><code>M2_Slot_KeyM_H6.4_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>Socket: key M, 6.40 mm<br>Card: 4.92 mm above the PCB<br>Stand-off: 4.87 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 3.2 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2230-2280.png" width="400" alt="M2_Slot_KeyM_H6.4_2230-2280"></td><td><a id="m2_slot_keym_h6.4_2230-2280"></a><b><code>M2_Slot_KeyM_H6.4_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, double-sided<br>Socket: key M, 6.40 mm<br>Card: 4.92 mm above the PCB<br>Stand-off: 4.87 mm, M2, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: parts up to 3.2 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_22110.png" width="400" alt="M2_Slot_KeyM_H6.4_22110"></td><td><a id="m2_slot_keym_h6.4_22110"></a><b><code>M2_Slot_KeyM_H6.4_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>Socket: key M, 6.40 mm<br>Card: 4.92 mm above the PCB<br>Stand-off: 4.87 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 3.2 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Foxconn 2E0BC2x-S64BM-xH</td></tr>
</table>

#### Slot KeyM H6.7

3D model: <code>M2_Slot_KeyM_H6.7_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2230.png" width="400" alt="M2_Slot_KeyM_H6.7_2230"></td><td><a id="m2_slot_keym_h6.7_2230"></a><b><code>M2_Slot_KeyM_H6.7_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>Socket: key M, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2242.png" width="400" alt="M2_Slot_KeyM_H6.7_2242"></td><td><a id="m2_slot_keym_h6.7_2242"></a><b><code>M2_Slot_KeyM_H6.7_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>Socket: key M, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2260.png" width="400" alt="M2_Slot_KeyM_H6.7_2260"></td><td><a id="m2_slot_keym_h6.7_2260"></a><b><code>M2_Slot_KeyM_H6.7_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>Socket: key M, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2280.png" width="400" alt="M2_Slot_KeyM_H6.7_2280"></td><td><a id="m2_slot_keym_h6.7_2280"></a><b><code>M2_Slot_KeyM_H6.7_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>Socket: key M, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2230-2280.png" width="400" alt="M2_Slot_KeyM_H6.7_2230-2280"></td><td><a id="m2_slot_keym_h6.7_2230-2280"></a><b><code>M2_Slot_KeyM_H6.7_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, double-sided<br>Socket: key M, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, four holes at X 0 and Y 29.75, 41.75, 59.75, 79.75. Fit only the one in use<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_22110.png" width="400" alt="M2_Slot_KeyM_H6.7_22110"></td><td><a id="m2_slot_keym_h6.7_22110"></a><b><code>M2_Slot_KeyM_H6.7_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>Socket: key M, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT670M0x412</td></tr>
</table>

#### Slot KeyM H8.5

3D model: <code>M2_Slot_KeyM_H8.5_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2230.png" width="400" alt="M2_Slot_KeyM_H8.5_2230"></td><td><a id="m2_slot_keym_h8.5_2230"></a><b><code>M2_Slot_KeyM_H8.5_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>Socket: key M, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 29.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 37.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2242.png" width="400" alt="M2_Slot_KeyM_H8.5_2242"></td><td><a id="m2_slot_keym_h8.5_2242"></a><b><code>M2_Slot_KeyM_H8.5_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>Socket: key M, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 41.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 49.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2260.png" width="400" alt="M2_Slot_KeyM_H8.5_2260"></td><td><a id="m2_slot_keym_h8.5_2260"></a><b><code>M2_Slot_KeyM_H8.5_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>Socket: key M, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 59.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 67.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2280.png" width="400" alt="M2_Slot_KeyM_H8.5_2280"></td><td><a id="m2_slot_keym_h8.5_2280"></a><b><code>M2_Slot_KeyM_H8.5_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>Socket: key M, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 79.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 87.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2230-2280.png" width="400" alt="M2_Slot_KeyM_H8.5_2230-2280"></td><td><a id="m2_slot_keym_h8.5_2230-2280"></a><b><code>M2_Slot_KeyM_H8.5_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, double-sided<br>Socket: key M, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, four holes at X 0 and Y 29.10, 41.10, 59.10, 79.10. Fit only the one in use<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 87.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_22110.png" width="400" alt="M2_Slot_KeyM_H8.5_22110"></td><td><a id="m2_slot_keym_h8.5_22110"></a><b><code>M2_Slot_KeyM_H8.5_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>Socket: key M, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 109.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 117.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
</table>

<a id="slot-b"></a>
## M2_Slot_KeyB

The same for key B sockets. The SSD in the 3D model has a B+M edge connector.

Jump to a part:

| | 2230 | 2242 | 2260 | 2280 | 22110 |
|---|---|---|---|---|---|
| **H2.3** | [2230](#m2_slot_keyb_h2.3_2230) | [2242](#m2_slot_keyb_h2.3_2242) | [2260](#m2_slot_keyb_h2.3_2260) | [2280](#m2_slot_keyb_h2.3_2280) | [22110](#m2_slot_keyb_h2.3_22110) |
| **H2.5** | [2230](#m2_slot_keyb_h2.5_2230) | [2242](#m2_slot_keyb_h2.5_2242) | [2260](#m2_slot_keyb_h2.5_2260) | [2280](#m2_slot_keyb_h2.5_2280) | [22110](#m2_slot_keyb_h2.5_22110) |
| **H2.8** | [2230](#m2_slot_keyb_h2.8_2230) | [2242](#m2_slot_keyb_h2.8_2242) | [2260](#m2_slot_keyb_h2.8_2260) | [2280](#m2_slot_keyb_h2.8_2280) | [22110](#m2_slot_keyb_h2.8_22110) |
| **H3.2** | [2230](#m2_slot_keyb_h3.2_2230) | [2242](#m2_slot_keyb_h3.2_2242) | [2260](#m2_slot_keyb_h3.2_2260) | [2280](#m2_slot_keyb_h3.2_2280) | [22110](#m2_slot_keyb_h3.2_22110) |
| **H4.2** | [2230](#m2_slot_keyb_h4.2_2230) | [2242](#m2_slot_keyb_h4.2_2242) | [2260](#m2_slot_keyb_h4.2_2260) | [2280](#m2_slot_keyb_h4.2_2280) | [22110](#m2_slot_keyb_h4.2_22110) |
| **H4.8** | [2230](#m2_slot_keyb_h4.8_2230) | [2242](#m2_slot_keyb_h4.8_2242) | [2260](#m2_slot_keyb_h4.8_2260) | [2280](#m2_slot_keyb_h4.8_2280) | [22110](#m2_slot_keyb_h4.8_22110) |
| **H5.8** | [2230](#m2_slot_keyb_h5.8_2230) | [2242](#m2_slot_keyb_h5.8_2242) | [2260](#m2_slot_keyb_h5.8_2260) | [2280](#m2_slot_keyb_h5.8_2280) | [22110](#m2_slot_keyb_h5.8_22110) |
| **H6.7** | [2230](#m2_slot_keyb_h6.7_2230) | [2242](#m2_slot_keyb_h6.7_2242) | [2260](#m2_slot_keyb_h6.7_2260) | [2280](#m2_slot_keyb_h6.7_2280) | [22110](#m2_slot_keyb_h6.7_22110) |
| **H8.5** | [2230](#m2_slot_keyb_h8.5_2230) | [2242](#m2_slot_keyb_h8.5_2242) | [2260](#m2_slot_keyb_h8.5_2260) | [2280](#m2_slot_keyb_h8.5_2280) | [22110](#m2_slot_keyb_h8.5_22110) |

#### Slot KeyB H2.3

3D model: <code>M2_Slot_KeyB_H2.3_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2230.png" width="400" alt="M2_Slot_KeyB_H2.3_2230"></td><td><a id="m2_slot_keyb_h2.3_2230"></a><b><code>M2_Slot_KeyB_H2.3_2230</code></b><br>SSD: 2230 (22 × 30), single-sided, key B+M<br>Socket: key B, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2242.png" width="400" alt="M2_Slot_KeyB_H2.3_2242"></td><td><a id="m2_slot_keyb_h2.3_2242"></a><b><code>M2_Slot_KeyB_H2.3_2242</code></b><br>SSD: 2242 (22 × 42), single-sided, key B+M<br>Socket: key B, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2260.png" width="400" alt="M2_Slot_KeyB_H2.3_2260"></td><td><a id="m2_slot_keyb_h2.3_2260"></a><b><code>M2_Slot_KeyB_H2.3_2260</code></b><br>SSD: 2260 (22 × 60), single-sided, key B+M<br>Socket: key B, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2280.png" width="400" alt="M2_Slot_KeyB_H2.3_2280"></td><td><a id="m2_slot_keyb_h2.3_2280"></a><b><code>M2_Slot_KeyB_H2.3_2280</code></b><br>SSD: 2280 (22 × 80), single-sided, key B+M<br>Socket: key B, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_22110.png" width="400" alt="M2_Slot_KeyB_H2.3_22110"></td><td><a id="m2_slot_keyb_h2.3_22110"></a><b><code>M2_Slot_KeyB_H2.3_22110</code></b><br>SSD: 22110 (22 × 110), single-sided, key B+M<br>Socket: key B, 2.25 mm max<br>Card: 0.40 mm above the PCB<br>Stand-off: 0.35 mm, M3, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: M.2 specification only</td></tr>
</table>

#### Slot KeyB H2.5

3D model: <code>M2_Slot_KeyB_H2.5_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2230.png" width="400" alt="M2_Slot_KeyB_H2.5_2230"></td><td><a id="m2_slot_keyb_h2.5_2230"></a><b><code>M2_Slot_KeyB_H2.5_2230</code></b><br>SSD: 2230 (22 × 30), single-sided, key B+M<br>Socket: key B, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2242.png" width="400" alt="M2_Slot_KeyB_H2.5_2242"></td><td><a id="m2_slot_keyb_h2.5_2242"></a><b><code>M2_Slot_KeyB_H2.5_2242</code></b><br>SSD: 2242 (22 × 42), single-sided, key B+M<br>Socket: key B, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2260.png" width="400" alt="M2_Slot_KeyB_H2.5_2260"></td><td><a id="m2_slot_keyb_h2.5_2260"></a><b><code>M2_Slot_KeyB_H2.5_2260</code></b><br>SSD: 2260 (22 × 60), single-sided, key B+M<br>Socket: key B, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2280.png" width="400" alt="M2_Slot_KeyB_H2.5_2280"></td><td><a id="m2_slot_keyb_h2.5_2280"></a><b><code>M2_Slot_KeyB_H2.5_2280</code></b><br>SSD: 2280 (22 × 80), single-sided, key B+M<br>Socket: key B, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_22110.png" width="400" alt="M2_Slot_KeyB_H2.5_22110"></td><td><a id="m2_slot_keyb_h2.5_22110"></a><b><code>M2_Slot_KeyB_H2.5_22110</code></b><br>SSD: 22110 (22 × 110), single-sided, key B+M<br>Socket: key B, 2.45 mm max<br>Card: 0.60 mm above the PCB<br>Stand-off: 0.55 mm, M3, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT245B0x001</td></tr>
</table>

#### Slot KeyB H2.8

3D model: <code>M2_Slot_KeyB_H2.8_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2230.png" width="400" alt="M2_Slot_KeyB_H2.8_2230"></td><td><a id="m2_slot_keyb_h2.8_2230"></a><b><code>M2_Slot_KeyB_H2.8_2230</code></b><br>SSD: 2230 (22 × 30), single-sided, key B+M<br>Socket: key B, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2242.png" width="400" alt="M2_Slot_KeyB_H2.8_2242"></td><td><a id="m2_slot_keyb_h2.8_2242"></a><b><code>M2_Slot_KeyB_H2.8_2242</code></b><br>SSD: 2242 (22 × 42), single-sided, key B+M<br>Socket: key B, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2260.png" width="400" alt="M2_Slot_KeyB_H2.8_2260"></td><td><a id="m2_slot_keyb_h2.8_2260"></a><b><code>M2_Slot_KeyB_H2.8_2260</code></b><br>SSD: 2260 (22 × 60), single-sided, key B+M<br>Socket: key B, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2280.png" width="400" alt="M2_Slot_KeyB_H2.8_2280"></td><td><a id="m2_slot_keyb_h2.8_2280"></a><b><code>M2_Slot_KeyB_H2.8_2280</code></b><br>SSD: 2280 (22 × 80), single-sided, key B+M<br>Socket: key B, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_22110.png" width="400" alt="M2_Slot_KeyB_H2.8_22110"></td><td><a id="m2_slot_keyb_h2.8_22110"></a><b><code>M2_Slot_KeyB_H2.8_22110</code></b><br>SSD: 22110 (22 × 110), single-sided, key B+M<br>Socket: key B, 2.75 mm max<br>Card: 0.85 mm above the PCB<br>Stand-off: 0.80 mm, M3, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT275B0x001</td></tr>
</table>

#### Slot KeyB H3.2

3D model: <code>M2_Slot_KeyB_H3.2_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2230.png" width="400" alt="M2_Slot_KeyB_H3.2_2230"></td><td><a id="m2_slot_keyb_h3.2_2230"></a><b><code>M2_Slot_KeyB_H3.2_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key B+M<br>Socket: key B, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 29.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2242.png" width="400" alt="M2_Slot_KeyB_H3.2_2242"></td><td><a id="m2_slot_keyb_h3.2_2242"></a><b><code>M2_Slot_KeyB_H3.2_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key B+M<br>Socket: key B, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 41.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2260.png" width="400" alt="M2_Slot_KeyB_H3.2_2260"></td><td><a id="m2_slot_keyb_h3.2_2260"></a><b><code>M2_Slot_KeyB_H3.2_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key B+M<br>Socket: key B, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 59.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2280.png" width="400" alt="M2_Slot_KeyB_H3.2_2280"></td><td><a id="m2_slot_keyb_h3.2_2280"></a><b><code>M2_Slot_KeyB_H3.2_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key B+M<br>Socket: key B, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 79.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_22110.png" width="400" alt="M2_Slot_KeyB_H3.2_22110"></td><td><a id="m2_slot_keyb_h3.2_22110"></a><b><code>M2_Slot_KeyB_H3.2_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key B+M<br>Socket: key B, 3.20 mm max<br>Card: 1.50 mm above the PCB<br>Stand-off: 1.45 mm, M2, at (0, 109.75)<br>Under the SSD: no parts<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
</table>

#### Slot KeyB H4.2

3D model: <code>M2_Slot_KeyB_H4.2_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2230.png" width="400" alt="M2_Slot_KeyB_H4.2_2230"></td><td><a id="m2_slot_keyb_h4.2_2230"></a><b><code>M2_Slot_KeyB_H4.2_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key B+M<br>Socket: key B, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2242.png" width="400" alt="M2_Slot_KeyB_H4.2_2242"></td><td><a id="m2_slot_keyb_h4.2_2242"></a><b><code>M2_Slot_KeyB_H4.2_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key B+M<br>Socket: key B, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2260.png" width="400" alt="M2_Slot_KeyB_H4.2_2260"></td><td><a id="m2_slot_keyb_h4.2_2260"></a><b><code>M2_Slot_KeyB_H4.2_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key B+M<br>Socket: key B, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2280.png" width="400" alt="M2_Slot_KeyB_H4.2_2280"></td><td><a id="m2_slot_keyb_h4.2_2280"></a><b><code>M2_Slot_KeyB_H4.2_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key B+M<br>Socket: key B, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_22110.png" width="400" alt="M2_Slot_KeyB_H4.2_22110"></td><td><a id="m2_slot_keyb_h4.2_22110"></a><b><code>M2_Slot_KeyB_H4.2_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key B+M<br>Socket: key B, 4.20 mm max<br>Card: 2.50 mm above the PCB<br>Stand-off: 2.45 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 0.8 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT420B0x001</td></tr>
</table>

#### Slot KeyB H4.8

3D model: <code>M2_Slot_KeyB_H4.8_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2230.png" width="400" alt="M2_Slot_KeyB_H4.8_2230"></td><td><a id="m2_slot_keyb_h4.8_2230"></a><b><code>M2_Slot_KeyB_H4.8_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key B+M<br>Socket: key B, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2242.png" width="400" alt="M2_Slot_KeyB_H4.8_2242"></td><td><a id="m2_slot_keyb_h4.8_2242"></a><b><code>M2_Slot_KeyB_H4.8_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key B+M<br>Socket: key B, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2260.png" width="400" alt="M2_Slot_KeyB_H4.8_2260"></td><td><a id="m2_slot_keyb_h4.8_2260"></a><b><code>M2_Slot_KeyB_H4.8_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key B+M<br>Socket: key B, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2280.png" width="400" alt="M2_Slot_KeyB_H4.8_2280"></td><td><a id="m2_slot_keyb_h4.8_2280"></a><b><code>M2_Slot_KeyB_H4.8_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key B+M<br>Socket: key B, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_22110.png" width="400" alt="M2_Slot_KeyB_H4.8_22110"></td><td><a id="m2_slot_keyb_h4.8_22110"></a><b><code>M2_Slot_KeyB_H4.8_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key B+M<br>Socket: key B, 4.80 mm<br>Card: 3.20 mm above the PCB<br>Stand-off: 3.15 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 1.5 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
</table>

#### Slot KeyB H5.8

3D model: <code>M2_Slot_KeyB_H5.8_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2230.png" width="400" alt="M2_Slot_KeyB_H5.8_2230"></td><td><a id="m2_slot_keyb_h5.8_2230"></a><b><code>M2_Slot_KeyB_H5.8_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key B+M<br>Socket: key B, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2242.png" width="400" alt="M2_Slot_KeyB_H5.8_2242"></td><td><a id="m2_slot_keyb_h5.8_2242"></a><b><code>M2_Slot_KeyB_H5.8_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key B+M<br>Socket: key B, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2260.png" width="400" alt="M2_Slot_KeyB_H5.8_2260"></td><td><a id="m2_slot_keyb_h5.8_2260"></a><b><code>M2_Slot_KeyB_H5.8_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key B+M<br>Socket: key B, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2280.png" width="400" alt="M2_Slot_KeyB_H5.8_2280"></td><td><a id="m2_slot_keyb_h5.8_2280"></a><b><code>M2_Slot_KeyB_H5.8_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key B+M<br>Socket: key B, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_22110.png" width="400" alt="M2_Slot_KeyB_H5.8_22110"></td><td><a id="m2_slot_keyb_h5.8_22110"></a><b><code>M2_Slot_KeyB_H5.8_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key B+M<br>Socket: key B, 5.80 mm max<br>Card: 4.05 mm above the PCB<br>Stand-off: 4.00 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 2.4 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT580B0x001</td></tr>
</table>

#### Slot KeyB H6.7

3D model: <code>M2_Slot_KeyB_H6.7_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2230.png" width="400" alt="M2_Slot_KeyB_H6.7_2230"></td><td><a id="m2_slot_keyb_h6.7_2230"></a><b><code>M2_Slot_KeyB_H6.7_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key B+M<br>Socket: key B, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 29.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 38.15 mm<br>Drawing: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2242.png" width="400" alt="M2_Slot_KeyB_H6.7_2242"></td><td><a id="m2_slot_keyb_h6.7_2242"></a><b><code>M2_Slot_KeyB_H6.7_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key B+M<br>Socket: key B, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 41.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 50.15 mm<br>Drawing: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2260.png" width="400" alt="M2_Slot_KeyB_H6.7_2260"></td><td><a id="m2_slot_keyb_h6.7_2260"></a><b><code>M2_Slot_KeyB_H6.7_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key B+M<br>Socket: key B, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 59.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 68.15 mm<br>Drawing: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2280.png" width="400" alt="M2_Slot_KeyB_H6.7_2280"></td><td><a id="m2_slot_keyb_h6.7_2280"></a><b><code>M2_Slot_KeyB_H6.7_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key B+M<br>Socket: key B, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 79.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 88.15 mm<br>Drawing: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_22110.png" width="400" alt="M2_Slot_KeyB_H6.7_22110"></td><td><a id="m2_slot_keyb_h6.7_22110"></a><b><code>M2_Slot_KeyB_H6.7_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key B+M<br>Socket: key B, 6.70 mm<br>Card: 5.00 mm above the PCB<br>Stand-off: 4.95 mm, M2, at (0, 109.75)<br>Under the SSD: parts up to 3.3 mm<br>PCB area: 23.00 × 118.15 mm<br>Drawing: Amphenol MDT670B0x412</td></tr>
</table>

#### Slot KeyB H8.5

3D model: <code>M2_Slot_KeyB_H8.5_&lt;size&gt;.step</code>, one file with socket, SSD, stand-off and screw

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2230.png" width="400" alt="M2_Slot_KeyB_H8.5_2230"></td><td><a id="m2_slot_keyb_h8.5_2230"></a><b><code>M2_Slot_KeyB_H8.5_2230</code></b><br>SSD: 2230 (22 × 30), double-sided, key B+M<br>Socket: key B, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 29.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 37.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2242.png" width="400" alt="M2_Slot_KeyB_H8.5_2242"></td><td><a id="m2_slot_keyb_h8.5_2242"></a><b><code>M2_Slot_KeyB_H8.5_2242</code></b><br>SSD: 2242 (22 × 42), double-sided, key B+M<br>Socket: key B, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 41.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 49.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2260.png" width="400" alt="M2_Slot_KeyB_H8.5_2260"></td><td><a id="m2_slot_keyb_h8.5_2260"></a><b><code>M2_Slot_KeyB_H8.5_2260</code></b><br>SSD: 2260 (22 × 60), double-sided, key B+M<br>Socket: key B, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 59.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 67.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2280.png" width="400" alt="M2_Slot_KeyB_H8.5_2280"></td><td><a id="m2_slot_keyb_h8.5_2280"></a><b><code>M2_Slot_KeyB_H8.5_2280</code></b><br>SSD: 2280 (22 × 80), double-sided, key B+M<br>Socket: key B, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 79.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 87.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_22110.png" width="400" alt="M2_Slot_KeyB_H8.5_22110"></td><td><a id="m2_slot_keyb_h8.5_22110"></a><b><code>M2_Slot_KeyB_H8.5_22110</code></b><br>SSD: 22110 (22 × 110), double-sided, key B+M<br>Socket: key B, 8.50 mm<br>Card: 6.66 mm above the PCB<br>Stand-off: 6.60 mm, M2, at (0, 109.10)<br>Under the SSD: parts up to 5.0 mm<br>PCB area: 23.00 × 117.325 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
</table>

<a id="socket"></a>
## M2_Socket

Socket only. The symbol has the same name. The peg holes are not plated. L is the length of the SSD, for example 80 for a 2280.

Jump to a part:

| | Key A | Key B | Key E | Key M |
|---|---|---|---|---|
| **H2.3** | [A](#m2_socket_keya_h2.3) | [B](#m2_socket_keyb_h2.3) | [E](#m2_socket_keye_h2.3) | [M](#m2_socket_keym_h2.3) |
| **H2.5** | [A](#m2_socket_keya_h2.5) | [B](#m2_socket_keyb_h2.5) | [E](#m2_socket_keye_h2.5) | [M](#m2_socket_keym_h2.5) |
| **H2.8** | [A](#m2_socket_keya_h2.8) | [B](#m2_socket_keyb_h2.8) | [E](#m2_socket_keye_h2.8) | [M](#m2_socket_keym_h2.8) |
| **H3.2** | [A](#m2_socket_keya_h3.2) | [B](#m2_socket_keyb_h3.2) | [E](#m2_socket_keye_h3.2) | [M](#m2_socket_keym_h3.2) |
| **H4.2** | [A](#m2_socket_keya_h4.2) | [B](#m2_socket_keyb_h4.2) | [E](#m2_socket_keye_h4.2) | [M](#m2_socket_keym_h4.2) |
| **H4.8** | [A](#m2_socket_keya_h4.8) | [B](#m2_socket_keyb_h4.8) | [E](#m2_socket_keye_h4.8) | [M](#m2_socket_keym_h4.8) |
| **H5.8** | [A](#m2_socket_keya_h5.8) | [B](#m2_socket_keyb_h5.8) | [E](#m2_socket_keye_h5.8) | [M](#m2_socket_keym_h5.8) |
| **H6.4** |   |   |   | [M](#m2_socket_keym_h6.4) |
| **H6.7** | [A](#m2_socket_keya_h6.7) | [B](#m2_socket_keyb_h6.7) |   | [M](#m2_socket_keym_h6.7) |
| **H8.5** | [A](#m2_socket_keya_h8.5) | [B](#m2_socket_keyb_h8.5) | [E](#m2_socket_keye_h8.5) | [M](#m2_socket_keym_h8.5) |
| **Mid mount** | [A](#m2_socket_keya_midmount_h1.8) | [B](#m2_socket_keyb_midmount_h1.8) | [E](#m2_socket_keye_midmount_h1.8) | [M](#m2_socket_keym_midmount_h1.8) |
| **Vertical** |   |   |   | [M](#m2_socket_keym_vertical_h5.5) |

#### Socket Key A

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H2.3.png" width="400" alt="M2_Socket_KeyA_H2.3"></td><td><a id="m2_socket_keya_h2.3"></a><b><code>M2_Socket_KeyA_H2.3</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 2.25 mm max, card 0.40 mm above PCB<br>Stand-off: 0.35 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H2.5.png" width="400" alt="M2_Socket_KeyA_H2.5"></td><td><a id="m2_socket_keya_h2.5"></a><b><code>M2_Socket_KeyA_H2.5</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 2.45 mm max, card 0.60 mm above PCB<br>Stand-off: 0.55 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT245A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H2.8.png" width="400" alt="M2_Socket_KeyA_H2.8"></td><td><a id="m2_socket_keya_h2.8"></a><b><code>M2_Socket_KeyA_H2.8</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 2.75 mm max, card 0.85 mm above PCB<br>Stand-off: 0.80 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT275A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H3.2.png" width="400" alt="M2_Socket_KeyA_H3.2"></td><td><a id="m2_socket_keya_h3.2"></a><b><code>M2_Socket_KeyA_H3.2</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 3.20 mm max, card 1.50 mm above PCB<br>Stand-off: 1.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT320A0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H4.2.png" width="400" alt="M2_Socket_KeyA_H4.2"></td><td><a id="m2_socket_keya_h4.2"></a><b><code>M2_Socket_KeyA_H4.2</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 4.20 mm max, card 2.50 mm above PCB<br>Stand-off: 2.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT420A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H4.8.png" width="400" alt="M2_Socket_KeyA_H4.8"></td><td><a id="m2_socket_keya_h4.8"></a><b><code>M2_Socket_KeyA_H4.8</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 4.80 mm, card 3.20 mm above PCB<br>Stand-off: 3.15 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H5.8.png" width="400" alt="M2_Socket_KeyA_H5.8"></td><td><a id="m2_socket_keya_h5.8"></a><b><code>M2_Socket_KeyA_H5.8</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 5.80 mm max, card 4.05 mm above PCB<br>Stand-off: 4.00 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT580A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H6.7.png" width="400" alt="M2_Socket_KeyA_H6.7"></td><td><a id="m2_socket_keya_h6.7"></a><b><code>M2_Socket_KeyA_H6.7</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 6.70 mm, card 5.00 mm above PCB<br>Stand-off: 4.95 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT670A0x412</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H8.5.png" width="400" alt="M2_Socket_KeyA_H8.5"></td><td><a id="m2_socket_keya_h8.5"></a><b><code>M2_Socket_KeyA_H8.5</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 8.50 mm, card 6.66 mm above PCB<br>Stand-off: 6.60 mm, at (0, L - 0.90)<br>Pads: 0.30 × 1.55 mm, rows 6.45 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 8.875 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyA_MidMount_H1.8"></td><td><a id="m2_socket_keya_midmount_h1.8"></a><b><code>M2_Socket_KeyA_MidMount_H1.8</code></b><br>Key A, 67 contacts, 0.50 pitch, no pins 8-15<br>Height: 1.80 mm above and 0.80 mm below the PCB top, card bottom level with the PCB top<br>PCB opening: 21.00 mm wide<br>Pads: 0.30 × 1.50 mm, rows 2.64 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 22.00 mm apart<br>PCB area: 24.60 × 10.00 mm<br>Drawing: M.2 specification only</td></tr>
</table>

#### Socket Key B

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H2.3.png" width="400" alt="M2_Socket_KeyB_H2.3"></td><td><a id="m2_socket_keyb_h2.3"></a><b><code>M2_Socket_KeyB_H2.3</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 2.25 mm max, card 0.40 mm above PCB<br>Stand-off: 0.35 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H2.5.png" width="400" alt="M2_Socket_KeyB_H2.5"></td><td><a id="m2_socket_keyb_h2.5"></a><b><code>M2_Socket_KeyB_H2.5</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 2.45 mm max, card 0.60 mm above PCB<br>Stand-off: 0.55 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H2.8.png" width="400" alt="M2_Socket_KeyB_H2.8"></td><td><a id="m2_socket_keyb_h2.8"></a><b><code>M2_Socket_KeyB_H2.8</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 2.75 mm max, card 0.85 mm above PCB<br>Stand-off: 0.80 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H3.2.png" width="400" alt="M2_Socket_KeyB_H3.2"></td><td><a id="m2_socket_keyb_h3.2"></a><b><code>M2_Socket_KeyB_H3.2</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 3.20 mm max, card 1.50 mm above PCB<br>Stand-off: 1.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H4.2.png" width="400" alt="M2_Socket_KeyB_H4.2"></td><td><a id="m2_socket_keyb_h4.2"></a><b><code>M2_Socket_KeyB_H4.2</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 4.20 mm max, card 2.50 mm above PCB<br>Stand-off: 2.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H4.8.png" width="400" alt="M2_Socket_KeyB_H4.8"></td><td><a id="m2_socket_keyb_h4.8"></a><b><code>M2_Socket_KeyB_H4.8</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 4.80 mm, card 3.20 mm above PCB<br>Stand-off: 3.15 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H5.8.png" width="400" alt="M2_Socket_KeyB_H5.8"></td><td><a id="m2_socket_keyb_h5.8"></a><b><code>M2_Socket_KeyB_H5.8</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 5.80 mm max, card 4.05 mm above PCB<br>Stand-off: 4.00 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H6.7.png" width="400" alt="M2_Socket_KeyB_H6.7"></td><td><a id="m2_socket_keyb_h6.7"></a><b><code>M2_Socket_KeyB_H6.7</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 6.70 mm, card 5.00 mm above PCB<br>Stand-off: 4.95 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H8.5.png" width="400" alt="M2_Socket_KeyB_H8.5"></td><td><a id="m2_socket_keyb_h8.5"></a><b><code>M2_Socket_KeyB_H8.5</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 8.50 mm, card 6.66 mm above PCB<br>Stand-off: 6.60 mm, at (0, L - 0.90)<br>Pads: 0.30 × 1.55 mm, rows 6.45 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 8.875 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyB_MidMount_H1.8"></td><td><a id="m2_socket_keyb_midmount_h1.8"></a><b><code>M2_Socket_KeyB_MidMount_H1.8</code></b><br>Key B, 67 contacts, 0.50 pitch, no pins 12-19<br>Height: 1.80 mm above and 0.80 mm below the PCB top, card bottom level with the PCB top<br>PCB opening: 21.00 mm wide<br>Pads: 0.30 × 1.50 mm, rows 2.64 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 22.00 mm apart<br>PCB area: 24.60 × 10.00 mm<br>Drawing: M.2 specification only</td></tr>
</table>

#### Socket Key E

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H2.3.png" width="400" alt="M2_Socket_KeyE_H2.3"></td><td><a id="m2_socket_keye_h2.3"></a><b><code>M2_Socket_KeyE_H2.3</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 2.25 mm max, card 0.40 mm above PCB<br>Stand-off: 0.35 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H2.5.png" width="400" alt="M2_Socket_KeyE_H2.5"></td><td><a id="m2_socket_keye_h2.5"></a><b><code>M2_Socket_KeyE_H2.5</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 2.45 mm max, card 0.60 mm above PCB<br>Stand-off: 0.55 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT245E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H2.8.png" width="400" alt="M2_Socket_KeyE_H2.8"></td><td><a id="m2_socket_keye_h2.8"></a><b><code>M2_Socket_KeyE_H2.8</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 2.75 mm max, card 0.85 mm above PCB<br>Stand-off: 0.80 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT275E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H3.2.png" width="400" alt="M2_Socket_KeyE_H3.2"></td><td><a id="m2_socket_keye_h3.2"></a><b><code>M2_Socket_KeyE_H3.2</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 3.20 mm max, card 1.50 mm above PCB<br>Stand-off: 1.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT320E0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H4.2.png" width="400" alt="M2_Socket_KeyE_H4.2"></td><td><a id="m2_socket_keye_h4.2"></a><b><code>M2_Socket_KeyE_H4.2</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 4.20 mm max, card 2.50 mm above PCB<br>Stand-off: 2.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT420E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H4.8.png" width="400" alt="M2_Socket_KeyE_H4.8"></td><td><a id="m2_socket_keye_h4.8"></a><b><code>M2_Socket_KeyE_H4.8</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 4.80 mm, card 3.20 mm above PCB<br>Stand-off: 3.15 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H5.8.png" width="400" alt="M2_Socket_KeyE_H5.8"></td><td><a id="m2_socket_keye_h5.8"></a><b><code>M2_Socket_KeyE_H5.8</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 5.80 mm max, card 4.05 mm above PCB<br>Stand-off: 4.00 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT580E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H8.5.png" width="400" alt="M2_Socket_KeyE_H8.5"></td><td><a id="m2_socket_keye_h8.5"></a><b><code>M2_Socket_KeyE_H8.5</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 8.50 mm, card 6.66 mm above PCB<br>Stand-off: 6.60 mm, at (0, L - 0.90)<br>Pads: 0.30 × 1.55 mm, rows 6.45 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 8.875 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyE_MidMount_H1.8"></td><td><a id="m2_socket_keye_midmount_h1.8"></a><b><code>M2_Socket_KeyE_MidMount_H1.8</code></b><br>Key E, 67 contacts, 0.50 pitch, no pins 24-31<br>Height: 1.80 mm above and 0.80 mm below the PCB top, card bottom level with the PCB top<br>PCB opening: 21.00 mm wide<br>Pads: 0.30 × 1.50 mm, rows 2.64 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 22.00 mm apart<br>PCB area: 24.60 × 10.00 mm<br>Drawing: M.2 specification only</td></tr>
</table>

#### Socket Key M

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H2.3.png" width="400" alt="M2_Socket_KeyM_H2.3"></td><td><a id="m2_socket_keym_h2.3"></a><b><code>M2_Socket_KeyM_H2.3</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 2.25 mm max, card 0.40 mm above PCB<br>Stand-off: 0.35 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H2.5.png" width="400" alt="M2_Socket_KeyM_H2.5"></td><td><a id="m2_socket_keym_h2.5"></a><b><code>M2_Socket_KeyM_H2.5</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 2.45 mm max, card 0.60 mm above PCB<br>Stand-off: 0.55 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H2.8.png" width="400" alt="M2_Socket_KeyM_H2.8"></td><td><a id="m2_socket_keym_h2.8"></a><b><code>M2_Socket_KeyM_H2.8</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 2.75 mm max, card 0.85 mm above PCB<br>Stand-off: 0.80 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H3.2.png" width="400" alt="M2_Socket_KeyM_H3.2"></td><td><a id="m2_socket_keym_h3.2"></a><b><code>M2_Socket_KeyM_H3.2</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 3.20 mm max, card 1.50 mm above PCB<br>Stand-off: 1.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H4.2.png" width="400" alt="M2_Socket_KeyM_H4.2"></td><td><a id="m2_socket_keym_h4.2"></a><b><code>M2_Socket_KeyM_H4.2</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 4.20 mm max, card 2.50 mm above PCB<br>Stand-off: 2.45 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H4.8.png" width="400" alt="M2_Socket_KeyM_H4.8"></td><td><a id="m2_socket_keym_h4.8"></a><b><code>M2_Socket_KeyM_H4.8</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 4.80 mm, card 3.20 mm above PCB<br>Stand-off: 3.15 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H5.8.png" width="400" alt="M2_Socket_KeyM_H5.8"></td><td><a id="m2_socket_keym_h5.8"></a><b><code>M2_Socket_KeyM_H5.8</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 5.80 mm max, card 4.05 mm above PCB<br>Stand-off: 4.00 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H6.4.png" width="400" alt="M2_Socket_KeyM_H6.4"></td><td><a id="m2_socket_keym_h6.4"></a><b><code>M2_Socket_KeyM_H6.4</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 6.40 mm, card 4.92 mm above PCB<br>Stand-off: 4.87 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H6.7.png" width="400" alt="M2_Socket_KeyM_H6.7"></td><td><a id="m2_socket_keym_h6.7"></a><b><code>M2_Socket_KeyM_H6.7</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 6.70 mm, card 5.00 mm above PCB<br>Stand-off: 4.95 mm, at (0, L - 0.25)<br>Pads: 0.30 × 1.55 mm, rows 7.55 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 9.60 mm<br>Drawing: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H8.5.png" width="400" alt="M2_Socket_KeyM_H8.5"></td><td><a id="m2_socket_keym_h8.5"></a><b><code>M2_Socket_KeyM_H8.5</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 8.50 mm, card 6.66 mm above PCB<br>Stand-off: 6.60 mm, at (0, L - 0.90)<br>Pads: 0.30 × 1.55 mm, rows 6.45 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 22.50 × 8.875 mm<br>Drawing: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyM_MidMount_H1.8"></td><td><a id="m2_socket_keym_midmount_h1.8"></a><b><code>M2_Socket_KeyM_MidMount_H1.8</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 1.80 mm above and 0.80 mm below the PCB top, card bottom level with the PCB top<br>PCB opening: 21.00 mm wide<br>Pads: 0.30 × 1.50 mm, rows 2.64 mm apart<br>Tabs MP: 1.20 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 22.00 mm apart<br>PCB area: 24.60 × 10.00 mm<br>Drawing: M.2 specification only</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_Vertical_H5.5.png" width="400" alt="M2_Socket_KeyM_Vertical_H5.5"></td><td><a id="m2_socket_keym_vertical_h5.5"></a><b><code>M2_Socket_KeyM_Vertical_H5.5</code></b><br>Key M, 67 contacts, 0.50 pitch, no pins 59-66<br>Height: 5.50 mm, module upright, its edge 2.84 mm above the PCB<br>Pads: 0.30 × 1.375 mm, rows 2.625 mm apart<br>Tabs MP: 1.20 × 2.75 and 1.00 × 2.75 mm<br>Peg holes: Ø1.10, Ø1.60, 20.00 mm apart<br>PCB area: 24.70 × 4.70 mm<br>Drawing: Amphenol MDT400M0x001VT</td></tr>
</table>

<a id="outline"></a>
## M2_SSD_Outline

Outline and 3D model of the SSD, to add to a socket footprint you already have. These parts are footprints only.

Jump to a part:

| | 2230 | 2242 | 2260 | 2280 | 22110 |
|---|---|---|---|---|---|
| **H2.3** | [2230](#m2_ssd_2230_h2.3) | [2242](#m2_ssd_2242_h2.3) | [2260](#m2_ssd_2260_h2.3) | [2280](#m2_ssd_2280_h2.3) | [22110](#m2_ssd_22110_h2.3) |
| **H2.5** | [2230](#m2_ssd_2230_h2.5) | [2242](#m2_ssd_2242_h2.5) | [2260](#m2_ssd_2260_h2.5) | [2280](#m2_ssd_2280_h2.5) | [22110](#m2_ssd_22110_h2.5) |
| **H2.8** | [2230](#m2_ssd_2230_h2.8) | [2242](#m2_ssd_2242_h2.8) | [2260](#m2_ssd_2260_h2.8) | [2280](#m2_ssd_2280_h2.8) | [22110](#m2_ssd_22110_h2.8) |
| **H3.2** | [2230](#m2_ssd_2230_h3.2) | [2242](#m2_ssd_2242_h3.2) | [2260](#m2_ssd_2260_h3.2) | [2280](#m2_ssd_2280_h3.2) | [22110](#m2_ssd_22110_h3.2) |
| **H4.2** | [2230](#m2_ssd_2230_h4.2) | [2242](#m2_ssd_2242_h4.2) | [2260](#m2_ssd_2260_h4.2) | [2280](#m2_ssd_2280_h4.2) | [22110](#m2_ssd_22110_h4.2) |
| **H4.8** | [2230](#m2_ssd_2230_h4.8) | [2242](#m2_ssd_2242_h4.8) | [2260](#m2_ssd_2260_h4.8) | [2280](#m2_ssd_2280_h4.8) | [22110](#m2_ssd_22110_h4.8) |
| **H5.8** | [2230](#m2_ssd_2230_h5.8) | [2242](#m2_ssd_2242_h5.8) | [2260](#m2_ssd_2260_h5.8) | [2280](#m2_ssd_2280_h5.8) | [22110](#m2_ssd_22110_h5.8) |
| **H6.4** | [2230](#m2_ssd_2230_h6.4) | [2242](#m2_ssd_2242_h6.4) | [2260](#m2_ssd_2260_h6.4) | [2280](#m2_ssd_2280_h6.4) | [22110](#m2_ssd_22110_h6.4) |
| **H6.7** | [2230](#m2_ssd_2230_h6.7) | [2242](#m2_ssd_2242_h6.7) | [2260](#m2_ssd_2260_h6.7) | [2280](#m2_ssd_2280_h6.7) | [22110](#m2_ssd_22110_h6.7) |
| **H8.5** | [2230](#m2_ssd_2230_h8.5) | [2242](#m2_ssd_2242_h8.5) | [2260](#m2_ssd_2260_h8.5) | [2280](#m2_ssd_2280_h8.5) | [22110](#m2_ssd_22110_h8.5) |

#### SSD 2230

3D models: <code>SSD_M2_2230_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2230_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H2.3.png" width="400" alt="M2_SSD_2230_H2.3"></td><td><a id="m2_ssd_2230_h2.3"></a><b><code>M2_SSD_2230_H2.3</code></b><br>SSD: 2230 (22 × 30), single-sided, key M<br>For H2.3 sockets: card 0.40 mm above PCB<br>Stand-off (separate): 0.35 mm, (0, 29.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H2.5.png" width="400" alt="M2_SSD_2230_H2.5"></td><td><a id="m2_ssd_2230_h2.5"></a><b><code>M2_SSD_2230_H2.5</code></b><br>SSD: 2230 (22 × 30), single-sided, key M<br>For H2.5 sockets: card 0.60 mm above PCB<br>Stand-off (separate): 0.55 mm, (0, 29.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H2.8.png" width="400" alt="M2_SSD_2230_H2.8"></td><td><a id="m2_ssd_2230_h2.8"></a><b><code>M2_SSD_2230_H2.8</code></b><br>SSD: 2230 (22 × 30), single-sided, key M<br>For H2.8 sockets: card 0.85 mm above PCB<br>Stand-off (separate): 0.80 mm, (0, 29.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H3.2.png" width="400" alt="M2_SSD_2230_H3.2"></td><td><a id="m2_ssd_2230_h3.2"></a><b><code>M2_SSD_2230_H3.2</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>For H3.2 sockets: card 1.50 mm above PCB<br>Stand-off (separate): 1.45 mm, (0, 29.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H4.2.png" width="400" alt="M2_SSD_2230_H4.2"></td><td><a id="m2_ssd_2230_h4.2"></a><b><code>M2_SSD_2230_H4.2</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>For H4.2 sockets: card 2.50 mm above PCB<br>Stand-off (separate): 2.45 mm, (0, 29.75)<br>Under the SSD: parts up to 0.8 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H4.8.png" width="400" alt="M2_SSD_2230_H4.8"></td><td><a id="m2_ssd_2230_h4.8"></a><b><code>M2_SSD_2230_H4.8</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>For H4.8 sockets: card 3.20 mm above PCB<br>Stand-off (separate): 3.15 mm, (0, 29.75)<br>Under the SSD: parts up to 1.5 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H5.8.png" width="400" alt="M2_SSD_2230_H5.8"></td><td><a id="m2_ssd_2230_h5.8"></a><b><code>M2_SSD_2230_H5.8</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>For H5.8 sockets: card 4.05 mm above PCB<br>Stand-off (separate): 4.00 mm, (0, 29.75)<br>Under the SSD: parts up to 2.4 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H6.4.png" width="400" alt="M2_SSD_2230_H6.4"></td><td><a id="m2_ssd_2230_h6.4"></a><b><code>M2_SSD_2230_H6.4</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>For H6.4 sockets: card 4.92 mm above PCB<br>Stand-off (separate): 4.87 mm, (0, 29.75)<br>Under the SSD: parts up to 3.2 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H6.7.png" width="400" alt="M2_SSD_2230_H6.7"></td><td><a id="m2_ssd_2230_h6.7"></a><b><code>M2_SSD_2230_H6.7</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>For H6.7 sockets: card 5.00 mm above PCB<br>Stand-off (separate): 4.95 mm, (0, 29.75)<br>Under the SSD: parts up to 3.3 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H8.5.png" width="400" alt="M2_SSD_2230_H8.5"></td><td><a id="m2_ssd_2230_h8.5"></a><b><code>M2_SSD_2230_H8.5</code></b><br>SSD: 2230 (22 × 30), double-sided, key M<br>For H8.5 sockets: card 6.66 mm above PCB<br>Stand-off (separate): 6.60 mm, (0, 29.10)<br>Under the SSD: parts up to 5.0 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 24.55 mm</td></tr>
</table>

#### SSD 2242

3D models: <code>SSD_M2_2242_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2242_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H2.3.png" width="400" alt="M2_SSD_2242_H2.3"></td><td><a id="m2_ssd_2242_h2.3"></a><b><code>M2_SSD_2242_H2.3</code></b><br>SSD: 2242 (22 × 42), single-sided, key M<br>For H2.3 sockets: card 0.40 mm above PCB<br>Stand-off (separate): 0.35 mm, (0, 41.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H2.5.png" width="400" alt="M2_SSD_2242_H2.5"></td><td><a id="m2_ssd_2242_h2.5"></a><b><code>M2_SSD_2242_H2.5</code></b><br>SSD: 2242 (22 × 42), single-sided, key M<br>For H2.5 sockets: card 0.60 mm above PCB<br>Stand-off (separate): 0.55 mm, (0, 41.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H2.8.png" width="400" alt="M2_SSD_2242_H2.8"></td><td><a id="m2_ssd_2242_h2.8"></a><b><code>M2_SSD_2242_H2.8</code></b><br>SSD: 2242 (22 × 42), single-sided, key M<br>For H2.8 sockets: card 0.85 mm above PCB<br>Stand-off (separate): 0.80 mm, (0, 41.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H3.2.png" width="400" alt="M2_SSD_2242_H3.2"></td><td><a id="m2_ssd_2242_h3.2"></a><b><code>M2_SSD_2242_H3.2</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>For H3.2 sockets: card 1.50 mm above PCB<br>Stand-off (separate): 1.45 mm, (0, 41.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H4.2.png" width="400" alt="M2_SSD_2242_H4.2"></td><td><a id="m2_ssd_2242_h4.2"></a><b><code>M2_SSD_2242_H4.2</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>For H4.2 sockets: card 2.50 mm above PCB<br>Stand-off (separate): 2.45 mm, (0, 41.75)<br>Under the SSD: parts up to 0.8 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H4.8.png" width="400" alt="M2_SSD_2242_H4.8"></td><td><a id="m2_ssd_2242_h4.8"></a><b><code>M2_SSD_2242_H4.8</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>For H4.8 sockets: card 3.20 mm above PCB<br>Stand-off (separate): 3.15 mm, (0, 41.75)<br>Under the SSD: parts up to 1.5 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H5.8.png" width="400" alt="M2_SSD_2242_H5.8"></td><td><a id="m2_ssd_2242_h5.8"></a><b><code>M2_SSD_2242_H5.8</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>For H5.8 sockets: card 4.05 mm above PCB<br>Stand-off (separate): 4.00 mm, (0, 41.75)<br>Under the SSD: parts up to 2.4 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H6.4.png" width="400" alt="M2_SSD_2242_H6.4"></td><td><a id="m2_ssd_2242_h6.4"></a><b><code>M2_SSD_2242_H6.4</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>For H6.4 sockets: card 4.92 mm above PCB<br>Stand-off (separate): 4.87 mm, (0, 41.75)<br>Under the SSD: parts up to 3.2 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H6.7.png" width="400" alt="M2_SSD_2242_H6.7"></td><td><a id="m2_ssd_2242_h6.7"></a><b><code>M2_SSD_2242_H6.7</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>For H6.7 sockets: card 5.00 mm above PCB<br>Stand-off (separate): 4.95 mm, (0, 41.75)<br>Under the SSD: parts up to 3.3 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H8.5.png" width="400" alt="M2_SSD_2242_H8.5"></td><td><a id="m2_ssd_2242_h8.5"></a><b><code>M2_SSD_2242_H8.5</code></b><br>SSD: 2242 (22 × 42), double-sided, key M<br>For H8.5 sockets: card 6.66 mm above PCB<br>Stand-off (separate): 6.60 mm, (0, 41.10)<br>Under the SSD: parts up to 5.0 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 36.55 mm</td></tr>
</table>

#### SSD 2260

3D models: <code>SSD_M2_2260_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2260_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H2.3.png" width="400" alt="M2_SSD_2260_H2.3"></td><td><a id="m2_ssd_2260_h2.3"></a><b><code>M2_SSD_2260_H2.3</code></b><br>SSD: 2260 (22 × 60), single-sided, key M<br>For H2.3 sockets: card 0.40 mm above PCB<br>Stand-off (separate): 0.35 mm, (0, 59.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H2.5.png" width="400" alt="M2_SSD_2260_H2.5"></td><td><a id="m2_ssd_2260_h2.5"></a><b><code>M2_SSD_2260_H2.5</code></b><br>SSD: 2260 (22 × 60), single-sided, key M<br>For H2.5 sockets: card 0.60 mm above PCB<br>Stand-off (separate): 0.55 mm, (0, 59.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H2.8.png" width="400" alt="M2_SSD_2260_H2.8"></td><td><a id="m2_ssd_2260_h2.8"></a><b><code>M2_SSD_2260_H2.8</code></b><br>SSD: 2260 (22 × 60), single-sided, key M<br>For H2.8 sockets: card 0.85 mm above PCB<br>Stand-off (separate): 0.80 mm, (0, 59.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H3.2.png" width="400" alt="M2_SSD_2260_H3.2"></td><td><a id="m2_ssd_2260_h3.2"></a><b><code>M2_SSD_2260_H3.2</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>For H3.2 sockets: card 1.50 mm above PCB<br>Stand-off (separate): 1.45 mm, (0, 59.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H4.2.png" width="400" alt="M2_SSD_2260_H4.2"></td><td><a id="m2_ssd_2260_h4.2"></a><b><code>M2_SSD_2260_H4.2</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>For H4.2 sockets: card 2.50 mm above PCB<br>Stand-off (separate): 2.45 mm, (0, 59.75)<br>Under the SSD: parts up to 0.8 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H4.8.png" width="400" alt="M2_SSD_2260_H4.8"></td><td><a id="m2_ssd_2260_h4.8"></a><b><code>M2_SSD_2260_H4.8</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>For H4.8 sockets: card 3.20 mm above PCB<br>Stand-off (separate): 3.15 mm, (0, 59.75)<br>Under the SSD: parts up to 1.5 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H5.8.png" width="400" alt="M2_SSD_2260_H5.8"></td><td><a id="m2_ssd_2260_h5.8"></a><b><code>M2_SSD_2260_H5.8</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>For H5.8 sockets: card 4.05 mm above PCB<br>Stand-off (separate): 4.00 mm, (0, 59.75)<br>Under the SSD: parts up to 2.4 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H6.4.png" width="400" alt="M2_SSD_2260_H6.4"></td><td><a id="m2_ssd_2260_h6.4"></a><b><code>M2_SSD_2260_H6.4</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>For H6.4 sockets: card 4.92 mm above PCB<br>Stand-off (separate): 4.87 mm, (0, 59.75)<br>Under the SSD: parts up to 3.2 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H6.7.png" width="400" alt="M2_SSD_2260_H6.7"></td><td><a id="m2_ssd_2260_h6.7"></a><b><code>M2_SSD_2260_H6.7</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>For H6.7 sockets: card 5.00 mm above PCB<br>Stand-off (separate): 4.95 mm, (0, 59.75)<br>Under the SSD: parts up to 3.3 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H8.5.png" width="400" alt="M2_SSD_2260_H8.5"></td><td><a id="m2_ssd_2260_h8.5"></a><b><code>M2_SSD_2260_H8.5</code></b><br>SSD: 2260 (22 × 60), double-sided, key M<br>For H8.5 sockets: card 6.66 mm above PCB<br>Stand-off (separate): 6.60 mm, (0, 59.10)<br>Under the SSD: parts up to 5.0 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 54.55 mm</td></tr>
</table>

#### SSD 2280

3D models: <code>SSD_M2_2280_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2280_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H2.3.png" width="400" alt="M2_SSD_2280_H2.3"></td><td><a id="m2_ssd_2280_h2.3"></a><b><code>M2_SSD_2280_H2.3</code></b><br>SSD: 2280 (22 × 80), single-sided, key M<br>For H2.3 sockets: card 0.40 mm above PCB<br>Stand-off (separate): 0.35 mm, (0, 79.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H2.5.png" width="400" alt="M2_SSD_2280_H2.5"></td><td><a id="m2_ssd_2280_h2.5"></a><b><code>M2_SSD_2280_H2.5</code></b><br>SSD: 2280 (22 × 80), single-sided, key M<br>For H2.5 sockets: card 0.60 mm above PCB<br>Stand-off (separate): 0.55 mm, (0, 79.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H2.8.png" width="400" alt="M2_SSD_2280_H2.8"></td><td><a id="m2_ssd_2280_h2.8"></a><b><code>M2_SSD_2280_H2.8</code></b><br>SSD: 2280 (22 × 80), single-sided, key M<br>For H2.8 sockets: card 0.85 mm above PCB<br>Stand-off (separate): 0.80 mm, (0, 79.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H3.2.png" width="400" alt="M2_SSD_2280_H3.2"></td><td><a id="m2_ssd_2280_h3.2"></a><b><code>M2_SSD_2280_H3.2</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>For H3.2 sockets: card 1.50 mm above PCB<br>Stand-off (separate): 1.45 mm, (0, 79.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H4.2.png" width="400" alt="M2_SSD_2280_H4.2"></td><td><a id="m2_ssd_2280_h4.2"></a><b><code>M2_SSD_2280_H4.2</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>For H4.2 sockets: card 2.50 mm above PCB<br>Stand-off (separate): 2.45 mm, (0, 79.75)<br>Under the SSD: parts up to 0.8 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H4.8.png" width="400" alt="M2_SSD_2280_H4.8"></td><td><a id="m2_ssd_2280_h4.8"></a><b><code>M2_SSD_2280_H4.8</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>For H4.8 sockets: card 3.20 mm above PCB<br>Stand-off (separate): 3.15 mm, (0, 79.75)<br>Under the SSD: parts up to 1.5 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H5.8.png" width="400" alt="M2_SSD_2280_H5.8"></td><td><a id="m2_ssd_2280_h5.8"></a><b><code>M2_SSD_2280_H5.8</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>For H5.8 sockets: card 4.05 mm above PCB<br>Stand-off (separate): 4.00 mm, (0, 79.75)<br>Under the SSD: parts up to 2.4 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H6.4.png" width="400" alt="M2_SSD_2280_H6.4"></td><td><a id="m2_ssd_2280_h6.4"></a><b><code>M2_SSD_2280_H6.4</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>For H6.4 sockets: card 4.92 mm above PCB<br>Stand-off (separate): 4.87 mm, (0, 79.75)<br>Under the SSD: parts up to 3.2 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H6.7.png" width="400" alt="M2_SSD_2280_H6.7"></td><td><a id="m2_ssd_2280_h6.7"></a><b><code>M2_SSD_2280_H6.7</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>For H6.7 sockets: card 5.00 mm above PCB<br>Stand-off (separate): 4.95 mm, (0, 79.75)<br>Under the SSD: parts up to 3.3 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H8.5.png" width="400" alt="M2_SSD_2280_H8.5"></td><td><a id="m2_ssd_2280_h8.5"></a><b><code>M2_SSD_2280_H8.5</code></b><br>SSD: 2280 (22 × 80), double-sided, key M<br>For H8.5 sockets: card 6.66 mm above PCB<br>Stand-off (separate): 6.60 mm, (0, 79.10)<br>Under the SSD: parts up to 5.0 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 74.55 mm</td></tr>
</table>

#### SSD 22110

3D models: <code>SSD_M2_22110_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_22110_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H2.3.png" width="400" alt="M2_SSD_22110_H2.3"></td><td><a id="m2_ssd_22110_h2.3"></a><b><code>M2_SSD_22110_H2.3</code></b><br>SSD: 22110 (22 × 110), single-sided, key M<br>For H2.3 sockets: card 0.40 mm above PCB<br>Stand-off (separate): 0.35 mm, (0, 109.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H2.5.png" width="400" alt="M2_SSD_22110_H2.5"></td><td><a id="m2_ssd_22110_h2.5"></a><b><code>M2_SSD_22110_H2.5</code></b><br>SSD: 22110 (22 × 110), single-sided, key M<br>For H2.5 sockets: card 0.60 mm above PCB<br>Stand-off (separate): 0.55 mm, (0, 109.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H2.8.png" width="400" alt="M2_SSD_22110_H2.8"></td><td><a id="m2_ssd_22110_h2.8"></a><b><code>M2_SSD_22110_H2.8</code></b><br>SSD: 22110 (22 × 110), single-sided, key M<br>For H2.8 sockets: card 0.85 mm above PCB<br>Stand-off (separate): 0.80 mm, (0, 109.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H3.2.png" width="400" alt="M2_SSD_22110_H3.2"></td><td><a id="m2_ssd_22110_h3.2"></a><b><code>M2_SSD_22110_H3.2</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>For H3.2 sockets: card 1.50 mm above PCB<br>Stand-off (separate): 1.45 mm, (0, 109.75)<br>Under the SSD: no parts<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H4.2.png" width="400" alt="M2_SSD_22110_H4.2"></td><td><a id="m2_ssd_22110_h4.2"></a><b><code>M2_SSD_22110_H4.2</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>For H4.2 sockets: card 2.50 mm above PCB<br>Stand-off (separate): 2.45 mm, (0, 109.75)<br>Under the SSD: parts up to 0.8 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H4.8.png" width="400" alt="M2_SSD_22110_H4.8"></td><td><a id="m2_ssd_22110_h4.8"></a><b><code>M2_SSD_22110_H4.8</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>For H4.8 sockets: card 3.20 mm above PCB<br>Stand-off (separate): 3.15 mm, (0, 109.75)<br>Under the SSD: parts up to 1.5 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H5.8.png" width="400" alt="M2_SSD_22110_H5.8"></td><td><a id="m2_ssd_22110_h5.8"></a><b><code>M2_SSD_22110_H5.8</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>For H5.8 sockets: card 4.05 mm above PCB<br>Stand-off (separate): 4.00 mm, (0, 109.75)<br>Under the SSD: parts up to 2.4 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H6.4.png" width="400" alt="M2_SSD_22110_H6.4"></td><td><a id="m2_ssd_22110_h6.4"></a><b><code>M2_SSD_22110_H6.4</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>For H6.4 sockets: card 4.92 mm above PCB<br>Stand-off (separate): 4.87 mm, (0, 109.75)<br>Under the SSD: parts up to 3.2 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H6.7.png" width="400" alt="M2_SSD_22110_H6.7"></td><td><a id="m2_ssd_22110_h6.7"></a><b><code>M2_SSD_22110_H6.7</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>For H6.7 sockets: card 5.00 mm above PCB<br>Stand-off (separate): 4.95 mm, (0, 109.75)<br>Under the SSD: parts up to 3.3 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H8.5.png" width="400" alt="M2_SSD_22110_H8.5"></td><td><a id="m2_ssd_22110_h8.5"></a><b><code>M2_SSD_22110_H8.5</code></b><br>SSD: 22110 (22 × 110), double-sided, key M<br>For H8.5 sockets: card 6.66 mm above PCB<br>Stand-off (separate): 6.60 mm, (0, 109.10)<br>Under the SSD: parts up to 5.0 mm<br>No pads, no symbol, not in the BOM<br>PCB area: 23.00 × 104.55 mm</td></tr>
</table>

<a id="standoff"></a>
## M2_Standoff

SMT stand-offs. Solder paste is on the ring only, not over the hole. The symbol has the same name.

<table>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.3_L0.35_M3.png" width="400" alt="M2_Standoff_H2.3_L0.35_M3"></td><td><a id="m2_standoff_h2.3_l0.35_m3"></a><b><code>M2_Standoff_H2.3_L0.35_M3</code></b><br>For H2.3 sockets, length 0.35 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.5_L0.55_M3.png" width="400" alt="M2_Standoff_H2.5_L0.55_M3"></td><td><a id="m2_standoff_h2.5_l0.55_m3"></a><b><code>M2_Standoff_H2.5_L0.55_M3</code></b><br>For H2.5 sockets, length 0.55 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.8_L0.80_M2.png" width="400" alt="M2_Standoff_H2.8_L0.80_M2"></td><td><a id="m2_standoff_h2.8_l0.80_m2"></a><b><code>M2_Standoff_H2.8_L0.80_M2</code></b><br>For H2.8 sockets, length 0.80 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.8_L0.80_M3.png" width="400" alt="M2_Standoff_H2.8_L0.80_M3"></td><td><a id="m2_standoff_h2.8_l0.80_m3"></a><b><code>M2_Standoff_H2.8_L0.80_M3</code></b><br>For H2.8 sockets, length 0.80 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H3.2_L1.45_M2.png" width="400" alt="M2_Standoff_H3.2_L1.45_M2"></td><td><a id="m2_standoff_h3.2_l1.45_m2"></a><b><code>M2_Standoff_H3.2_L1.45_M2</code></b><br>For H3.2 sockets, length 1.45 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H3.2_L1.45_M3.png" width="400" alt="M2_Standoff_H3.2_L1.45_M3"></td><td><a id="m2_standoff_h3.2_l1.45_m3"></a><b><code>M2_Standoff_H3.2_L1.45_M3</code></b><br>For H3.2 sockets, length 1.45 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.2_L2.45_M2.png" width="400" alt="M2_Standoff_H4.2_L2.45_M2"></td><td><a id="m2_standoff_h4.2_l2.45_m2"></a><b><code>M2_Standoff_H4.2_L2.45_M2</code></b><br>For H4.2 sockets, length 2.45 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.2_L2.45_M3.png" width="400" alt="M2_Standoff_H4.2_L2.45_M3"></td><td><a id="m2_standoff_h4.2_l2.45_m3"></a><b><code>M2_Standoff_H4.2_L2.45_M3</code></b><br>For H4.2 sockets, length 2.45 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.8_L3.15_M2.png" width="400" alt="M2_Standoff_H4.8_L3.15_M2"></td><td><a id="m2_standoff_h4.8_l3.15_m2"></a><b><code>M2_Standoff_H4.8_L3.15_M2</code></b><br>For H4.8 sockets, length 3.15 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.8_L3.15_M3.png" width="400" alt="M2_Standoff_H4.8_L3.15_M3"></td><td><a id="m2_standoff_h4.8_l3.15_m3"></a><b><code>M2_Standoff_H4.8_L3.15_M3</code></b><br>For H4.8 sockets, length 3.15 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H5.8_L4.00_M2.png" width="400" alt="M2_Standoff_H5.8_L4.00_M2"></td><td><a id="m2_standoff_h5.8_l4.00_m2"></a><b><code>M2_Standoff_H5.8_L4.00_M2</code></b><br>For H5.8 sockets, length 4.00 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H5.8_L4.00_M3.png" width="400" alt="M2_Standoff_H5.8_L4.00_M3"></td><td><a id="m2_standoff_h5.8_l4.00_m3"></a><b><code>M2_Standoff_H5.8_L4.00_M3</code></b><br>For H5.8 sockets, length 4.00 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.4_L4.87_M2.png" width="400" alt="M2_Standoff_H6.4_L4.87_M2"></td><td><a id="m2_standoff_h6.4_l4.87_m2"></a><b><code>M2_Standoff_H6.4_L4.87_M2</code></b><br>For H6.4 sockets, length 4.87 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.4_L4.87_M3.png" width="400" alt="M2_Standoff_H6.4_L4.87_M3"></td><td><a id="m2_standoff_h6.4_l4.87_m3"></a><b><code>M2_Standoff_H6.4_L4.87_M3</code></b><br>For H6.4 sockets, length 4.87 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.7_L4.95_M2.png" width="400" alt="M2_Standoff_H6.7_L4.95_M2"></td><td><a id="m2_standoff_h6.7_l4.95_m2"></a><b><code>M2_Standoff_H6.7_L4.95_M2</code></b><br>For H6.7 sockets, length 4.95 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.7_L4.95_M3.png" width="400" alt="M2_Standoff_H6.7_L4.95_M3"></td><td><a id="m2_standoff_h6.7_l4.95_m3"></a><b><code>M2_Standoff_H6.7_L4.95_M3</code></b><br>For H6.7 sockets, length 4.95 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H8.5_L6.60_M2.png" width="400" alt="M2_Standoff_H8.5_L6.60_M2"></td><td><a id="m2_standoff_h8.5_l6.60_m2"></a><b><code>M2_Standoff_H8.5_L6.60_M2</code></b><br>For H8.5 sockets, length 6.60 mm<br>M2 thread, shoulder Ø3.00 × 0.65 mm<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H8.5_L6.60_M3.png" width="400" alt="M2_Standoff_H8.5_L6.60_M3"></td><td><a id="m2_standoff_h8.5_l6.60_m3"></a><b><code>M2_Standoff_H8.5_L6.60_M3</code></b><br>For H8.5 sockets, length 6.60 mm<br>M3 thread, flat top<br>Body Ø5.50, spigot Ø4.00 × 0.65 mm<br>Plated hole Ø4.20, pad Ø6.50 mm, pad 1<br>Courtyard Ø7.00 mm</td></tr>
</table>

<a id="symbols"></a>
## Symbols

All slots and sockets of one key share the same drawing and pins. These five leave the choice of the footprint to you:

| Symbol | Picture |
|---|---|
| **`M2_Socket_KeyM`**<br>67 contacts and `MP`<br>SSD with PCIe x4 or SATA | <img src="images/symbols/M2_Socket_KeyM.png" width="400" alt="M2_Socket_KeyM"> |
| **`M2_Socket_KeyB`**<br>67 contacts and `MP`<br>SSD with SATA or PCIe x2, WWAN | <img src="images/symbols/M2_Socket_KeyB.png" width="400" alt="M2_Socket_KeyB"> |
| **`M2_Socket_KeyE`**<br>67 contacts and `MP`<br>Wi-Fi and Bluetooth | <img src="images/symbols/M2_Socket_KeyE.png" width="400" alt="M2_Socket_KeyE"> |
| **`M2_Socket_KeyA`**<br>67 contacts and `MP`<br>Wi-Fi, WiGig, DisplayPort | <img src="images/symbols/M2_Socket_KeyA.png" width="400" alt="M2_Socket_KeyA"> |
| **`M2_Standoff`**<br>1 pin, to GND | <img src="images/symbols/M2_Standoff.png" width="200" alt="M2_Standoff"> |

<a id="pins"></a>
# Pin tables

<details>
<summary><b>Key M</b>: Socket 3, SSD with PCIe x4 or SATA. Pins 59 to 66 are the key.</summary>

| Pin | Signal | Direction | Pin | Signal | Direction |
|---:|---|---|---:|---|---|
| 1 | GND | supply | 2 | 3.3V | supply |
| 3 | GND | supply | 4 | 3.3V | supply |
| 5 | PERn3 | out | 6 | NC | leave open |
| 7 | PERp3 | out | 8 | NC | leave open |
| 9 | GND | supply | 10 | DAS/DSS#/LED1# | in/out |
| 11 | PETn3 | in | 12 | 3.3V | supply |
| 13 | PETp3 | in | 14 | 3.3V | supply |
| 15 | GND | supply | 16 | 3.3V | supply |
| 17 | PERn2 | out | 18 | 3.3V | supply |
| 19 | PERp2 | out | 20 | NC | leave open |
| 21 | GND | supply | 22 | NC | leave open |
| 23 | PETn2 | in | 24 | NC | leave open |
| 25 | PETp2 | in | 26 | NC | leave open |
| 27 | GND | supply | 28 | NC | leave open |
| 29 | PERn1 | out | 30 | NC | leave open |
| 31 | PERp1 | out | 32 | NC | leave open |
| 33 | GND | supply | 34 | NC | leave open |
| 35 | PETn1 | in | 36 | NC | leave open |
| 37 | PETp1 | in | 38 | DEVSLP | in |
| 39 | GND | supply | 40 | SMB_CLK | in/out |
| 41 | PERn0/SATA-B+ | out | 42 | SMB_DATA | in/out |
| 43 | PERp0/SATA-B- | out | 44 | ALERT# | out, open drain |
| 45 | GND | supply | 46 | NC | leave open |
| 47 | PETn0/SATA-A- | in | 48 | NC | leave open |
| 49 | PETp0/SATA-A+ | in | 50 | PERST# | in |
| 51 | GND | supply | 52 | CLKREQ# | in/out |
| 53 | REFCLKn | in | 54 | PEWAKE# | in/out |
| 55 | REFCLKp | in | 56 | NC | leave open |
| 57 | GND | supply | 58 | NC | leave open |
| 59 | *key* |  | 60 | *key* |  |
| 61 | *key* |  | 62 | *key* |  |
| 63 | *key* |  | 64 | *key* |  |
| 65 | *key* |  | 66 | *key* |  |
| 67 | NC | leave open | 68 | SUSCLK | in |
| 69 | PEDET | passive | 70 | 3.3V | supply |
| 71 | GND | supply | 72 | 3.3V | supply |
| 73 | GND | supply | 74 | 3.3V | supply |
| 75 | GND | supply |  | |  |

</details>

<details>
<summary><b>Key B</b>: Socket 2, SSD with SATA or PCIe x2, WWAN cards. Pins 12 to 19 are the key.</summary>

| Pin | Signal | Direction | Pin | Signal | Direction |
|---:|---|---|---:|---|---|
| 1 | CONFIG_3 | passive | 2 | 3.3V | supply |
| 3 | GND | supply | 4 | 3.3V | supply |
| 5 | GND | supply | 6 | FULL_CARD_POWER_OFF# | in |
| 7 | USB_D+ | in/out | 8 | W_DISABLE1# | in |
| 9 | USB_D- | in/out | 10 | GPIO_9/DAS/DSS#/LED1# | in/out |
| 11 | GND | supply | 12 | *key* |  |
| 13 | *key* |  | 14 | *key* |  |
| 15 | *key* |  | 16 | *key* |  |
| 17 | *key* |  | 18 | *key* |  |
| 19 | *key* |  | 20 | GPIO_5 | in/out |
| 21 | CONFIG_0 | passive | 22 | GPIO_6 | in/out |
| 23 | GPIO_11 | in/out | 24 | GPIO_7 | in/out |
| 25 | DPR | in | 26 | GPIO_10 | in/out |
| 27 | GND | supply | 28 | GPIO_8 | in/out |
| 29 | PERn1/USB3.0-Rx-/SSIC-RxN | out | 30 | UIM-RESET | out |
| 31 | PERp1/USB3.0-Rx+/SSIC-RxP | out | 32 | UIM-CLK | out |
| 33 | GND | supply | 34 | UIM-DATA | in/out |
| 35 | PETn1/USB3.0-Tx-/SSIC-TxN | in | 36 | UIM-PWR | supply out |
| 37 | PETp1/USB3.0-Tx+/SSIC-TxP | in | 38 | DEVSLP | in |
| 39 | GND | supply | 40 | GPIO_0/SMB_CLK | in/out |
| 41 | PERn0/SATA-B+ | out | 42 | GPIO_1/SMB_DATA | in/out |
| 43 | PERp0/SATA-B- | out | 44 | GPIO_2/ALERT# | in/out |
| 45 | GND | supply | 46 | GPIO_3 | in/out |
| 47 | PETn0/SATA-A- | in | 48 | GPIO_4 | in/out |
| 49 | PETp0/SATA-A+ | in | 50 | PERST# | in |
| 51 | GND | supply | 52 | CLKREQ# | in/out |
| 53 | REFCLKn | in | 54 | PEWAKE# | in/out |
| 55 | REFCLKp | in | 56 | NC | leave open |
| 57 | GND | supply | 58 | NC | leave open |
| 59 | ANTCTL0 | out | 60 | COEX3 | in/out |
| 61 | ANTCTL1 | out | 62 | COEX2/COEX_TXD | in/out |
| 63 | ANTCTL2 | out | 64 | COEX1/COEX_RXD | in/out |
| 65 | ANTCTL3 | out | 66 | SIM_DETECT | in |
| 67 | RESET# | in | 68 | SUSCLK | in |
| 69 | CONFIG_1 | passive | 70 | 3.3V | supply |
| 71 | GND | supply | 72 | 3.3V | supply |
| 73 | GND | supply | 74 | 3.3V | supply |
| 75 | CONFIG_2 | passive |  | |  |

</details>

<details>
<summary><b>Key E</b>: Socket 1, Wi-Fi and Bluetooth cards. Pins 24 to 31 are the key.</summary>

| Pin | Signal | Direction | Pin | Signal | Direction |
|---:|---|---|---:|---|---|
| 1 | GND | supply | 2 | 3.3V | supply |
| 3 | USB_D+ | in/out | 4 | 3.3V | supply |
| 5 | USB_D- | in/out | 6 | LED1# | out, open drain |
| 7 | GND | supply | 8 | PCM_CLK/I2S_SCK | in/out |
| 9 | SDIO_CLK | in | 10 | PCM_SYNC/I2S_WS | in/out |
| 11 | SDIO_CMD | in/out | 12 | PCM_IN/I2S_SD_IN | out |
| 13 | SDIO_DATA0 | in/out | 14 | PCM_OUT/I2S_SD_OUT | in |
| 15 | SDIO_DATA1 | in/out | 16 | LED2# | out, open drain |
| 17 | SDIO_DATA2 | in/out | 18 | GND | supply |
| 19 | SDIO_DATA3 | in/out | 20 | UART_WAKE# | out |
| 21 | SDIO_WAKE# | out | 22 | UART_RXD | out |
| 23 | SDIO_RESET# | in | 24 | *key* |  |
| 25 | *key* |  | 26 | *key* |  |
| 27 | *key* |  | 28 | *key* |  |
| 29 | *key* |  | 30 | *key* |  |
| 31 | *key* |  | 32 | UART_TXD | in |
| 33 | GND | supply | 34 | UART_CTS | out |
| 35 | PETp0 | in | 36 | UART_RTS | in |
| 37 | PETn0 | in | 38 | VENDOR_DEFINED | passive |
| 39 | GND | supply | 40 | VENDOR_DEFINED | passive |
| 41 | PERp0 | out | 42 | VENDOR_DEFINED | passive |
| 43 | PERn0 | out | 44 | COEX3 | in/out |
| 45 | GND | supply | 46 | COEX2/COEX_RXD | in/out |
| 47 | REFCLKp0 | in | 48 | COEX1/COEX_TXD | in/out |
| 49 | REFCLKn0 | in | 50 | SUSCLK | in |
| 51 | GND | supply | 52 | PERST0# | in |
| 53 | CLKREQ0# | in/out | 54 | W_DISABLE2# | in |
| 55 | PEWAKE0# | in/out | 56 | W_DISABLE1# | in |
| 57 | GND | supply | 58 | I2C_DATA | in/out |
| 59 | RESERVED/PETp1 | in | 60 | I2C_CLK | in |
| 61 | RESERVED/PETn1 | in | 62 | ALERT# | out, open drain |
| 63 | GND | supply | 64 | RESERVED | passive |
| 65 | RESERVED/PERp1 | out | 66 | UIM_SWP/PERST1# | in/out |
| 67 | RESERVED/PERn1 | out | 68 | UIM_POWER_SNK/CLKREQ1# | in/out |
| 69 | GND | supply | 70 | UIM_POWER_SRC/GPIO1/PEWAKE1# | in/out |
| 71 | RESERVED/REFCLKp1 | in | 72 | 3.3V | supply |
| 73 | RESERVED/REFCLKn1 | in | 74 | 3.3V | supply |
| 75 | GND | supply |  | |  |

</details>

<details>
<summary><b>Key A</b>: Socket 1, Wi-Fi, WiGig and DisplayPort cards. Pins 8 to 15 are the key.</summary>

| Pin | Signal | Direction | Pin | Signal | Direction |
|---:|---|---|---:|---|---|
| 1 | GND | supply | 2 | 3.3V | supply |
| 3 | USB_D+ | in/out | 4 | 3.3V | supply |
| 5 | USB_D- | in/out | 6 | LED1# | out, open drain |
| 7 | GND | supply | 8 | *key* |  |
| 9 | *key* |  | 10 | *key* |  |
| 11 | *key* |  | 12 | *key* |  |
| 13 | *key* |  | 14 | *key* |  |
| 15 | *key* |  | 16 | LED2# | out, open drain |
| 17 | MLDIR_SENSE | passive | 18 | GND | supply |
| 19 | DP_ML3n | in/out | 20 | DP_AUXn | in/out |
| 21 | DP_ML3p | in/out | 22 | DP_AUXp | in/out |
| 23 | GND | supply | 24 | GND | supply |
| 25 | DP_ML2n | in/out | 26 | DP_ML1n | in/out |
| 27 | DP_ML2p | in/out | 28 | DP_ML1p | in/out |
| 29 | GND | supply | 30 | GND | supply |
| 31 | DP_HPD | in/out | 32 | DP_ML0n | in/out |
| 33 | GND | supply | 34 | DP_ML0p | in/out |
| 35 | PETp0 | in | 36 | GND | supply |
| 37 | PETn0 | in | 38 | VENDOR_DEFINED | passive |
| 39 | GND | supply | 40 | VENDOR_DEFINED | passive |
| 41 | PERp0 | out | 42 | VENDOR_DEFINED | passive |
| 43 | PERn0 | out | 44 | COEX3 | in/out |
| 45 | GND | supply | 46 | COEX2 | in/out |
| 47 | REFCLKp0 | in | 48 | COEX1 | in/out |
| 49 | REFCLKn0 | in | 50 | SUSCLK | in |
| 51 | GND | supply | 52 | PERST0# | in |
| 53 | CLKREQ0# | in/out | 54 | W_DISABLE2# | in |
| 55 | PEWAKE0# | in/out | 56 | W_DISABLE1# | in |
| 57 | GND | supply | 58 | I2C_DATA | in/out |
| 59 | PETp1 | in | 60 | I2C_CLK | in |
| 61 | PETn1 | in | 62 | ALERT# | out, open drain |
| 63 | GND | supply | 64 | RESERVED | passive |
| 65 | PERp1 | out | 66 | PERST1# | in |
| 67 | PERn1 | out | 68 | CLKREQ1# | in/out |
| 69 | GND | supply | 70 | PEWAKE1# | in/out |
| 71 | REFCLKp1 | in | 72 | 3.3V | supply |
| 73 | REFCLKn1 | in | 74 | 3.3V | supply |
| 75 | GND | supply |  | |  |

</details>

**Where the names come from.** Pin names follow the platform pin-outs of the PCI Express M.2 Specification Rev 1.0 (Tables 44, 45, 47 and 48). Functions that later revisions put on the same pin come after a slash. The SMBus pins 40, 42 and 44 of key M were N/C in Rev 1.0. Source for these additions: [congatec AN43](https://www.congatec.com/fileadmin/user_upload/Documents/Application_Notes/AN43_M.2_Pinout_Descriptions_and_Reference_Designs.pdf), based on Rev 3.0 V1.2. For keys A and E, Rev 1.0 gives 3.3 V for I2C and ALERT#. AN43 gives 1.8 V for key E.

**PET and PER.** Names are written from the host's side. PET goes from the host transmitter to the module, PER comes back. So host TX goes to PET and host RX to PER, without crossing. Some SSD datasheets name the same pins from the SSD's side and print PETp0 at pin 43. Go by the pin number.

**Direction.** The column is the direction at the socket pin as the host board sees it, and it is also the electrical type of the symbol pin.

**Pull-ups on the host board.** PEDET and CONFIG_0 to CONFIG_3 are tied to GND or left open by the module. CLKREQ#, PEWAKE#, LED1# and ALERT# are open drain. All of them need a pull-up if the host reads them.

**N/C pins.** Leave them open. Newer revisions of the specification use some of them on key M for optional functions, for example PWRDIS on pin 6, PLN# on pin 8 and PLA_S3# on pin 30.

`MP` is not a contact: it stands for the two metal tabs of the socket and, in the slot footprints, for the stand-off as well. Connect it to GND.

<a id="dimensions"></a>
# Dimensions and sources

All values in mm. Origin of every top-mount footprint is the centre of the land pattern, X to the right, Y down (KiCad). Pin 1 is on the left, the module is inserted from +Y.

![Land patterns](images/land_patterns.svg)

| | Top mount H2.3 to H6.7 | Top mount H8.5 | Vertical H5.5 | Mid mount |
|---|---|---|---|---|
| Odd row, centre Y | -3.775 | -3.225 | -1.3125 | -4.00 |
| Even row, centre Y | +3.775 | +3.225 | +1.3125 | -1.36 |
| Signal pad | 0.30 x 1.55 | 0.30 x 1.55 | 0.30 x 1.375 | 0.30 x 1.50 |
| Peg holes Ø1.10 / Ø1.60 | X ±10.00, Y +1.50 | X ±10.00, Y +1.50 | X ±10.00, Y 0 | X ±11.00, Y -2.45 |
| Metal tabs 1.20 x 2.75 | X ±10.35, Y -3.00 | X ±10.35, Y -3.00 | X ±11.45, Y -0.55 | X ±11.385, Y +2.52 |
| Card edge (seating plane) | Y -0.25 | Y -0.90 | 2.84 above the PCB | Y +1.55 |
| Stand-off centre, module length L | Y = L - 0.25 | Y = L - 0.90 | | |
| Drawing | [1] fig. 51, [2] to [6] | [7], [8] | [9] | [1] fig. 62 |

Pitch is 0.50. Odd pin n sits at X = -9.25 + 0.25 (n - 1), even pin n at X = -9.00 + 0.25 (n - 2).

| Key | Pins left out | Key centre X |
|---|---|---|
| A | 8 to 15 | -6.625 |
| B | 12 to 19 | -5.625 |
| E | 24 to 31 | -2.625 |
| M | 59 to 66 | +6.125 |

**Vertical type, two deliberate deviations.** The drawing leaves 0.05 mm between the Ø1.60 hole and the right-hand tab and 0.07 mm to pad 75, less than most board houses accept. The tab pad is 0.20 narrower and pad 75 is 0.24 shorter, which leaves 0.25 mm.

**Mid mount.** The PCB opening is 21.00 wide and starts at Y = -0.11. Widen it for the module. The tab pads end 0.285 mm from that edge, which is inside KiCad's default copper-to-edge limit of 0.50 mm.

**Card heights.** The specification puts 0.05 of solder paste under the stand-off: card bottom = stand-off + 0.05. Where a drawing gives the centre of the card, 0.40 is taken off for its bottom.

<a id="h58"></a>
**H5.8.** Drawing [2] does not state the card height. Its slot floor limit of 4.14 points to 4.10, the manufacturer's 3D model has the slot centred on a card at 3.96. This library uses 4.05, which matches a standard 4.0 mm stand-off.

**Parts under the SSD.** Card bottom minus 1.35 (tallest part allowed on the bottom of a D2 or D3 module) minus 0.30 margin, rounded down. Take off another 0.15 for D5 modules. H2.8 also takes D4 modules, whose bottom parts stay below 0.70.

**Stand-off.** From [1] fig. 72 and 73 and the hole in [3]: body Ø5.50, spigot Ø4.00 x 0.65, hole Ø4.20, pad Ø6.50, shoulder Ø3.00 x 0.65. The specification does not recommend the shoulder for single-sided sockets.

**Part numbers.** In the Amphenol numbers the letter after the height is the key and the next two digits are the plating, for example MDT580M01001. H2.3 and the mid-mount type follow the specification only, no part drawing was compared. For any part that is not listed, compare its drawing with the table above first: sockets of the same height from other makers can differ.

**SSD models.** Card outline from [1] fig. 15 to 19: width 22.00, thickness 0.80, tab 19.85, shoulder at 4.00, notches 1.20 x 3.50, half hole Ø3.50 at the end. Components stay behind 4.00 on the top and 5.20 on the bottom and below 1.35 in height, which makes the models S2 (single-sided) and D2 (double-sided). The component layout is a plausible generic one, not a copy of a product.

**Screw.** Wafer head screws from [1] section 2.5.5: option 1 (M3, fig. 75) with the flat stand-off, option 3 (M2, fig. 77) with the shouldered one. The head is drawn at its maximum size, Ø5.00 x 1.20, the shaft 2.00 (M3) or 2.50 (M2) long like the numbers printed in the two figures. The text of [1] calls 2 mm enough for every stand-off and leaves the length to the design, so choose the screw for the stand-off you buy. The thread is not drawn and the cross recess is decoration.

![SSD models](images/ssd_models.png)

**Not covered:** keys C, D, F to L (reserved), 30 mm wide WWAN cards, 25 mm wide SSDs (2580, 25110), heatsinks, and sockets with a pattern of their own.

<a id="sources"></a>
**Sources**

1. PCI-SIG, PCI Express M.2 Specification, rev 1.0: figures 15 to 19, 51, 58 to 62, 70 to 73 and table 14
2. Amphenol MDTXXXXXX001, rev 4: <https://cdn.amphenol-cs.com/media/wysiwyg/files/drawing/mdtxxxxxx001.pdf>
3. Foxconn 317-0000-2149, rev F (AS0BC2x-S30Bx): <https://static.chipdip.ru/lib/623/DOC041623345.pdf>
4. Foxconn 317-0000-2385, rev B (AS0BC2x-S48Bx): <https://static.chipdip.ru/lib/623/DOC041623111.pdf>
5. Foxconn 317-0000-2909, rev A (2E0BC2x-S64BM): <https://atta.szlcsc.com/upload/public/pdf/source/20220525/A366049BD97B2CDE9A6B9F4795C65F1E.pdf>
6. Amphenol MDT670X0X412, rev 2: <https://cdn.amphenol-cs.com/media/wysiwyg/files/drawing/mdt670x0x412.pdf>
7. Foxconn 317-AS00-2192, rev A (AS0BC2x-S85Bx): <https://atta.szlcsc.com/upload/public/pdf/source/20260811/2379DB3DFF4ACD42783D7ED3147E29D4.pdf>
8. Foxconn 317-0000-2665, rev B (2E0BC2x-S85BB): <https://atta.szlcsc.com/upload/public/pdf/source/20260401/20A78F5B2A59E5E945F3546CDAADF1B9.pdf>
9. Amphenol MDT400X0X001VT, rev 7: <https://cdn.amphenol-cs.com/media/wysiwyg/files/drawing/mdt400m0x001vt.pdf>

<a id="tested"></a>
# Tested

- Symbols: the 268 contacts of keys A, B, E and M were compared with the pin-out tables of the M.2 specification and with KiCad's own symbols. Pins and pads match one to one for all 164 symbols that carry a footprint.
- KiCad 10.0.6, from schematic to board: a Compute Module 4 wired to a key M 2280 slot passes ERC on all PCIe nets, a swapped TX/RX pair is reported, and every pad gets its net.
- KiCad 10.0.6 and 7.0.11: all 214 footprints load and pass DRC with default rules, stand-offs included. Both versions find the 3D models without a path variable.
- KiCad 10.0.6: a part placed under each of the 155 module outlines is reported every time. 3D view and STEP export show every model in place.
- STEP models: socket, card, stand-off and screw do not intersect in any height and key combination, and every contact touches its gold finger. All 95 sets were compared with the single parts: same solids, colours and positions. In six slots exported by KiCad, the hole in the PCB, the stand-off and the half hole of the SSD have the same axis.
- H4.2 and H5.8: the card height was also checked against Amphenol's own 3D models of these sockets (not included here). The card fits their slot to within 0.03 mm and meets all 67 contacts.

**Not tested: a real board.** Before you order boards, compare the footprint with the datasheet of the exact socket you buy, or print it 1:1.

# License

[MIT](LICENSE). The models are generic and unbranded. This project is not affiliated with PCI-SIG, KiCad, Amphenol, Foxconn or any SSD maker. Part numbers are listed for compatibility only.
