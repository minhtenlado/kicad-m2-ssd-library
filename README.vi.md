# Thư viện KiCad cho SSD M.2

Symbol, footprint KiCad và model 3D STEP cho socket M.2 (NGFF) và SSD NVMe hoặc SATA. Có socket Key M, B, E, A, mười chiều cao từ 2.3 đến 8.5 mm, loại đứng và mid-mount, SSD cỡ 2230, 2242, 2260, 2280 và 22110, cùng standoff đi kèm.

Chỉ cần đặt một symbol, ví dụ `M2_Slot_KeyM_H4.2_2280`, rồi cập nhật PCB: footprint vào mạch có sẵn socket, viền SSD, lỗ standoff và một model 3D trọn bộ: socket, SSD, standoff và ốc.

*[English](README.md)*

![Một symbol kéo theo footprint, socket và SSD](images/symbol_to_3d.png)

## Nội dung

| Thư viện | Số linh kiện | Là gì |
|---|---|---|
| [`M2_Slot_KeyM`](#slot-m) | 60 | Socket Key M gộp chung với SSD và lỗ standoff: 2230, 2242, 2260, 2280, 22110 và một bản gộp 2230-2280 |
| [`M2_Slot_KeyB`](#slot-b) | 45 | Tương tự cho socket Key B, dùng với SSD khóa B+M |
| [`M2_Socket`](#socket) | 41 | Chỉ socket: Key A, B, E, M ở mọi chiều cao, loại đứng (Key M), loại mid-mount |
| [`M2_SSD_Outline`](#outline) | 50 | Chỉ viền SSD, không có pad, dùng khi bạn đã có footprint socket riêng |
| [`M2_Standoff`](#standoff) | 18 | Standoff dán SMT cho từng chiều cao, loại phẳng M3 và loại có gờ M2 |
| [`SSD_M2`](#symbols) (symbol) | 169 | Mỗi slot, socket và standoff ở trên có một symbol trùng tên, thêm năm symbol để bạn tự chọn footprint |

174 file STEP đều được dựng mới: 95 bộ hoàn chỉnh (socket, SSD, standoff và ốc trong một file) và 79 linh kiện rời (41 socket, 20 SSD, 18 standoff). Không kèm file CAD của hãng nào.

Các phần khác trong trang: [cài đặt](#install), [chọn chiều cao](#height), [cách dùng](#use), [bảng chân](#pins), [kích thước và nguồn](#dimensions), [đã kiểm tra những gì](#tested).

```
symbols/      SSD_M2.kicad_sym
footprints/   năm thư viện .pretty, 214 footprint
3dmodels/     một thư mục SSD_M2.3dshapes: 95 bộ hoàn chỉnh, 79 linh kiện rời
images/       mỗi linh kiện một ảnh, tên ảnh trùng tên linh kiện
```

<a id="install"></a>
## Cài đặt

1. Clone hoặc giải nén repo vào một chỗ cố định.
2. *Preferences > Manage Symbol Libraries...*: thêm file `symbols/SSD_M2.kicad_sym`.
3. *Preferences > Manage Footprint Libraries...*: thêm năm thư mục `.pretty` trong `footprints/`. Giữ nguyên nickname KiCad tự điền (`M2_Slot_KeyM`...), vì symbol gọi footprint theo tên đó.

Không cần khai báo biến đường dẫn. Footprint tự tìm model 3D ở `../../3dmodels`, tính từ chính thư mục thư viện của nó, nên hãy để `footprints/` và `3dmodels/` cạnh nhau. Muốn chuyển chỗ thì chuyển cả repo.

<details>
<summary>Chỉ dùng thư viện trong một project</summary>

Chép repo vào `lib/SSD_M2` trong thư mục project rồi dùng hai file sau, `sym-lib-table` và `fp-lib-table`:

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
## Chọn chiều cao

| Loại | Chiều cao socket | Card cách PCB | Standoff | SSD | Linh kiện cao nhất dưới SSD | Nguồn |
|---|---|---|---|---|---|---|
| **H2.3** | 2.25 mm (tối đa) | 0.40 mm | 0.35 mm | chỉ một mặt | không đặt | [1] bảng 14 |
| **H2.5** | 2.45 mm (tối đa) | 0.60 mm | 0.55 mm | chỉ một mặt | không đặt | [1] bảng 14 |
| **H2.8** | 2.75 mm (tối đa) | 0.85 mm | 0.80 mm | một mặt | không đặt | [1] bảng 14 |
| **H3.2** | 3.20 mm (tối đa) | 1.50 mm | 1.45 mm | hai mặt | không đặt | [1] bảng 14, hình 70 |
| **H4.2** | 4.20 mm (tối đa) | 2.50 mm | 2.45 mm | hai mặt | 0.8 mm | [1] bảng 14, hình 71 |
| **H4.8** | 4.80 mm | 3.20 mm | 3.15 mm | hai mặt | 1.5 mm | 3.60 - 0.40, [4] |
| **H5.8** | 5.80 mm (tối đa) | 4.05 mm | 4.00 mm | hai mặt | 2.4 mm | [xem ghi chú](#h58) |
| **H6.4** | 6.40 mm | 4.92 mm | 4.87 mm | hai mặt | 3.2 mm | 5.32 - 0.40, [5] |
| **H6.7** | 6.70 mm | 5.00 mm | 4.95 mm | hai mặt | 3.3 mm | [6] |
| **H8.5** | 8.50 mm | 6.66 mm | 6.60 mm | hai mặt | 5.0 mm | 7.06 - 0.40, [8] |

H2.3 đến H6.7 dùng chung một land pattern, nên đổi chiều cao socket không phải sửa pad. H8.5 có land pattern riêng. Số trong ngoặc vuông là [tài liệu nguồn](#sources).

![Chiều cao socket](images/socket_heights.png)

<a id="use"></a>
## Cách dùng

**Slot.** Trong Schematic Editor, bấm A rồi gõ thứ bạn cần, ví dụ `KeyM 2280`. Tên có dạng `M2_Slot_Key<khóa>_H<chiều cao socket>_<cỡ SSD>`. Sau khi *Update PCB from Schematic*, socket, SSD và lỗ standoff đã nằm trên mạch, trong 3D cũng vậy. Viền SSD được in trên silkscreen, courtyard phủ cả thanh SSD lẫn standoff, nên DRC sẽ báo mọi linh kiện nằm dưới SSD.

**Model 3D.** Mỗi slot có một file STEP trùng tên footprint, trong đó socket, SSD, standoff và ốc đã nằm đúng vị trí. Footprint tự nạp file này. Muốn thêm bằng tay vào footprint khác thì mở *Footprint Properties > 3D Models*, chọn `3dmodels/SSD_M2.3dshapes/M2_Slot_Key<khóa>_H<chiều cao>_<cỡ>.step`, để offset và rotation bằng 0, scale bằng 1: gốc của model là tâm land pattern. Chép riêng một file `.kicad_mod` sang thư viện khác thì footprint mất model, vì đường dẫn là tương đối. Khi đó hãy add cả thư mục thư viện, hoặc chọn lại file.

**Kiểu chân.** Mỗi chân mang chiều tín hiệu nhìn từ mạch chủ: PETp0 là input vì mạch chủ phát vào đó. Nếu symbol của mạch chủ cũng khai đúng kiểu chân thì ERC cho qua khi TX nối PET và RX nối PER, còn nối chéo sẽ bị báo lỗi. Chân `MP` nối GND. Đó là tên pad của hai tai kim loại và của standoff.

**Dùng với symbol có sẵn của KiCad.** Số pad khớp với `Connector:Bus_M.2_Socket_A`, `_B`, `_E`, `_M`. Các symbol này không có chân `MP` nên hai tai và standoff để trống, và nếu bật lọc theo số chân thì KiCad sẽ ẩn footprint của bộ này. Danh sách lọc đó lại có `Connector_PCBEdge:M.2_*`. Đó là cạnh cắm của card M.2 chứ không phải socket: thứ tự chân bị lật ngược và một nửa số chân nằm ở mặt dưới.

**Standoff.** Footprint loại Slot đã có sẵn lỗ: lỗ mạ 4.20 mm, pad 6.50 mm, đồng tâm với khuyết tròn ở đuôi SSD, dùng cho standoff dán SMT có chiều cao ghi trong bảng trên. Model 3D hiện loại có gờ M2 với ốc M2, riêng H2.3 đến H2.8 là loại phẳng M3 với ốc M3. Cả hai loại dùng chung một pad. Khi đó standoff không có dòng riêng trong BOM. Nếu cần, đặt thêm một symbol như `M2_Standoff_H4.2_L2.45_M2` rồi tick *Exclude from board* trong phần thuộc tính.

Nếu dùng `M2_Socket` hoặc `M2_SSD_Outline` thì tự thêm footprint từ `M2_Standoff`: chọn nó, chuột phải, *Position Relative To...*, chọn socket làm mốc, nhập X = 0 và:

| SSD | H2.3 đến H6.7 | H8.5 |
|---|---|---|
| 2230 | Y 29.75 | Y 29.10 |
| 2242 | Y 41.75 | Y 41.10 |
| 2260 | Y 59.75 | Y 59.10 |
| 2280 | Y 79.75 | Y 79.10 |
| 22110 | Y 109.75 | Y 109.10 |

Các số này tính khi socket ở góc xoay 0. Cần xoay thì xoay socket và standoff cùng lúc sau đó.

**Slot gộp 2230-2280.** Có đủ bốn lỗ standoff. Chỉ gắn standoff đang dùng: standoff nằm dưới một thanh SSD hai mặt dài hơn sẽ chạm linh kiện của nó. Model 3D hiện SSD cỡ 2280. Muốn cỡ khác thì chọn bộ của cỡ đó, ví dụ `M2_Slot_KeyM_H4.2_2242.step`.

**Chỉ dùng viền SSD.** Đặt hai vòng tròn của `M2_SSD_*` trùng hai lỗ chốt của socket bạn đang có. Chọn đúng chiều cao của socket, vì nó quyết định cao độ của model 3D.

**Mid-mount.** Phần khoét PCB được vẽ trên `Dwgs.User`. Bạn tự vẽ lại lên `Edge.Cuts`.

<a id="components"></a>
# Linh kiện

Cách đọc hình: nửa trái là ảnh 3D render bằng KiCad 10, nửa phải là footprint nhìn từ trên xuống và hình chiếu cạnh cùng tỉ lệ. Kích thước tính bằng mm. Màu cam là đồng, đen là silkscreen, xám là viền trên `F.Fab`, nét đứt màu tím hồng là courtyard. Vị trí ghi dạng (X, Y), tính từ dấu cộng xanh, tức gốc của footprint. Bấm vào hình để xem cỡ lớn.

Trong phần chữ bên cạnh, *Standoff* gồm chiều dài, loại (M2 có gờ, M3 phẳng) và vị trí. *Bản vẽ* là những mã linh kiện mà bản vẽ đã được đem so với land pattern, `x` là chữ hoặc số không làm thay đổi footprint.

<a id="slot-m"></a>
## M2_Slot_KeyM

Socket, SSD và lỗ standoff trong cùng một linh kiện. Symbol có tên giống footprint. Tất cả đều có 67 chân, hai tai kim loại và hai lỗ chốt như [socket Key M](#socket), thêm lỗ standoff mạ Ø4.20 với pad Ø6.50 mm.

Đi tới linh kiện:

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

Model 3D: <code>M2_Slot_KeyM_H2.3_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2230.png" width="400" alt="M2_Slot_KeyM_H2.3_2230"></td><td><a id="m2_slot_keym_h2.3_2230"></a><b><code>M2_Slot_KeyM_H2.3_2230</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2242.png" width="400" alt="M2_Slot_KeyM_H2.3_2242"></td><td><a id="m2_slot_keym_h2.3_2242"></a><b><code>M2_Slot_KeyM_H2.3_2242</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2260.png" width="400" alt="M2_Slot_KeyM_H2.3_2260"></td><td><a id="m2_slot_keym_h2.3_2260"></a><b><code>M2_Slot_KeyM_H2.3_2260</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2280.png" width="400" alt="M2_Slot_KeyM_H2.3_2280"></td><td><a id="m2_slot_keym_h2.3_2280"></a><b><code>M2_Slot_KeyM_H2.3_2280</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_2230-2280.png" width="400" alt="M2_Slot_KeyM_H2.3_2230-2280"></td><td><a id="m2_slot_keym_h2.3_2230-2280"></a><b><code>M2_Slot_KeyM_H2.3_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, một mặt<br>Socket: Key M, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.3_22110.png" width="400" alt="M2_Slot_KeyM_H2.3_22110"></td><td><a id="m2_slot_keym_h2.3_22110"></a><b><code>M2_Slot_KeyM_H2.3_22110</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
</table>

#### Slot KeyM H2.5

Model 3D: <code>M2_Slot_KeyM_H2.5_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2230.png" width="400" alt="M2_Slot_KeyM_H2.5_2230"></td><td><a id="m2_slot_keym_h2.5_2230"></a><b><code>M2_Slot_KeyM_H2.5_2230</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2242.png" width="400" alt="M2_Slot_KeyM_H2.5_2242"></td><td><a id="m2_slot_keym_h2.5_2242"></a><b><code>M2_Slot_KeyM_H2.5_2242</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2260.png" width="400" alt="M2_Slot_KeyM_H2.5_2260"></td><td><a id="m2_slot_keym_h2.5_2260"></a><b><code>M2_Slot_KeyM_H2.5_2260</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2280.png" width="400" alt="M2_Slot_KeyM_H2.5_2280"></td><td><a id="m2_slot_keym_h2.5_2280"></a><b><code>M2_Slot_KeyM_H2.5_2280</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_2230-2280.png" width="400" alt="M2_Slot_KeyM_H2.5_2230-2280"></td><td><a id="m2_slot_keym_h2.5_2230-2280"></a><b><code>M2_Slot_KeyM_H2.5_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, một mặt<br>Socket: Key M, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.5_22110.png" width="400" alt="M2_Slot_KeyM_H2.5_22110"></td><td><a id="m2_slot_keym_h2.5_22110"></a><b><code>M2_Slot_KeyM_H2.5_22110</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT245M0x001</td></tr>
</table>

#### Slot KeyM H2.8

Model 3D: <code>M2_Slot_KeyM_H2.8_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2230.png" width="400" alt="M2_Slot_KeyM_H2.8_2230"></td><td><a id="m2_slot_keym_h2.8_2230"></a><b><code>M2_Slot_KeyM_H2.8_2230</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2242.png" width="400" alt="M2_Slot_KeyM_H2.8_2242"></td><td><a id="m2_slot_keym_h2.8_2242"></a><b><code>M2_Slot_KeyM_H2.8_2242</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2260.png" width="400" alt="M2_Slot_KeyM_H2.8_2260"></td><td><a id="m2_slot_keym_h2.8_2260"></a><b><code>M2_Slot_KeyM_H2.8_2260</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2280.png" width="400" alt="M2_Slot_KeyM_H2.8_2280"></td><td><a id="m2_slot_keym_h2.8_2280"></a><b><code>M2_Slot_KeyM_H2.8_2280</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_2230-2280.png" width="400" alt="M2_Slot_KeyM_H2.8_2230-2280"></td><td><a id="m2_slot_keym_h2.8_2230-2280"></a><b><code>M2_Slot_KeyM_H2.8_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, một mặt<br>Socket: Key M, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H2.8_22110.png" width="400" alt="M2_Slot_KeyM_H2.8_22110"></td><td><a id="m2_slot_keym_h2.8_22110"></a><b><code>M2_Slot_KeyM_H2.8_22110</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa M<br>Socket: Key M, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT275M0x001</td></tr>
</table>

#### Slot KeyM H3.2

Model 3D: <code>M2_Slot_KeyM_H3.2_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2230.png" width="400" alt="M2_Slot_KeyM_H3.2_2230"></td><td><a id="m2_slot_keym_h3.2_2230"></a><b><code>M2_Slot_KeyM_H3.2_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Socket: Key M, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2242.png" width="400" alt="M2_Slot_KeyM_H3.2_2242"></td><td><a id="m2_slot_keym_h3.2_2242"></a><b><code>M2_Slot_KeyM_H3.2_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Socket: Key M, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2260.png" width="400" alt="M2_Slot_KeyM_H3.2_2260"></td><td><a id="m2_slot_keym_h3.2_2260"></a><b><code>M2_Slot_KeyM_H3.2_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Socket: Key M, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2280.png" width="400" alt="M2_Slot_KeyM_H3.2_2280"></td><td><a id="m2_slot_keym_h3.2_2280"></a><b><code>M2_Slot_KeyM_H3.2_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Socket: Key M, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_2230-2280.png" width="400" alt="M2_Slot_KeyM_H3.2_2230-2280"></td><td><a id="m2_slot_keym_h3.2_2230-2280"></a><b><code>M2_Slot_KeyM_H3.2_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, hai mặt<br>Socket: Key M, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H3.2_22110.png" width="400" alt="M2_Slot_KeyM_H3.2_22110"></td><td><a id="m2_slot_keym_h3.2_22110"></a><b><code>M2_Slot_KeyM_H3.2_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Socket: Key M, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
</table>

#### Slot KeyM H4.2

Model 3D: <code>M2_Slot_KeyM_H4.2_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2230.png" width="400" alt="M2_Slot_KeyM_H4.2_2230"></td><td><a id="m2_slot_keym_h4.2_2230"></a><b><code>M2_Slot_KeyM_H4.2_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Socket: Key M, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2242.png" width="400" alt="M2_Slot_KeyM_H4.2_2242"></td><td><a id="m2_slot_keym_h4.2_2242"></a><b><code>M2_Slot_KeyM_H4.2_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Socket: Key M, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2260.png" width="400" alt="M2_Slot_KeyM_H4.2_2260"></td><td><a id="m2_slot_keym_h4.2_2260"></a><b><code>M2_Slot_KeyM_H4.2_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Socket: Key M, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2280.png" width="400" alt="M2_Slot_KeyM_H4.2_2280"></td><td><a id="m2_slot_keym_h4.2_2280"></a><b><code>M2_Slot_KeyM_H4.2_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Socket: Key M, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_2230-2280.png" width="400" alt="M2_Slot_KeyM_H4.2_2230-2280"></td><td><a id="m2_slot_keym_h4.2_2230-2280"></a><b><code>M2_Slot_KeyM_H4.2_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, hai mặt<br>Socket: Key M, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.2_22110.png" width="400" alt="M2_Slot_KeyM_H4.2_22110"></td><td><a id="m2_slot_keym_h4.2_22110"></a><b><code>M2_Slot_KeyM_H4.2_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Socket: Key M, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT420M0x001</td></tr>
</table>

#### Slot KeyM H4.8

Model 3D: <code>M2_Slot_KeyM_H4.8_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2230.png" width="400" alt="M2_Slot_KeyM_H4.8_2230"></td><td><a id="m2_slot_keym_h4.8_2230"></a><b><code>M2_Slot_KeyM_H4.8_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Socket: Key M, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2242.png" width="400" alt="M2_Slot_KeyM_H4.8_2242"></td><td><a id="m2_slot_keym_h4.8_2242"></a><b><code>M2_Slot_KeyM_H4.8_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Socket: Key M, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2260.png" width="400" alt="M2_Slot_KeyM_H4.8_2260"></td><td><a id="m2_slot_keym_h4.8_2260"></a><b><code>M2_Slot_KeyM_H4.8_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Socket: Key M, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2280.png" width="400" alt="M2_Slot_KeyM_H4.8_2280"></td><td><a id="m2_slot_keym_h4.8_2280"></a><b><code>M2_Slot_KeyM_H4.8_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Socket: Key M, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_2230-2280.png" width="400" alt="M2_Slot_KeyM_H4.8_2230-2280"></td><td><a id="m2_slot_keym_h4.8_2230-2280"></a><b><code>M2_Slot_KeyM_H4.8_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, hai mặt<br>Socket: Key M, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H4.8_22110.png" width="400" alt="M2_Slot_KeyM_H4.8_22110"></td><td><a id="m2_slot_keym_h4.8_22110"></a><b><code>M2_Slot_KeyM_H4.8_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Socket: Key M, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
</table>

#### Slot KeyM H5.8

Model 3D: <code>M2_Slot_KeyM_H5.8_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2230.png" width="400" alt="M2_Slot_KeyM_H5.8_2230"></td><td><a id="m2_slot_keym_h5.8_2230"></a><b><code>M2_Slot_KeyM_H5.8_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Socket: Key M, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2242.png" width="400" alt="M2_Slot_KeyM_H5.8_2242"></td><td><a id="m2_slot_keym_h5.8_2242"></a><b><code>M2_Slot_KeyM_H5.8_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Socket: Key M, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2260.png" width="400" alt="M2_Slot_KeyM_H5.8_2260"></td><td><a id="m2_slot_keym_h5.8_2260"></a><b><code>M2_Slot_KeyM_H5.8_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Socket: Key M, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2280.png" width="400" alt="M2_Slot_KeyM_H5.8_2280"></td><td><a id="m2_slot_keym_h5.8_2280"></a><b><code>M2_Slot_KeyM_H5.8_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Socket: Key M, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_2230-2280.png" width="400" alt="M2_Slot_KeyM_H5.8_2230-2280"></td><td><a id="m2_slot_keym_h5.8_2230-2280"></a><b><code>M2_Slot_KeyM_H5.8_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, hai mặt<br>Socket: Key M, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H5.8_22110.png" width="400" alt="M2_Slot_KeyM_H5.8_22110"></td><td><a id="m2_slot_keym_h5.8_22110"></a><b><code>M2_Slot_KeyM_H5.8_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Socket: Key M, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT580M0x001</td></tr>
</table>

#### Slot KeyM H6.4

Model 3D: <code>M2_Slot_KeyM_H6.4_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2230.png" width="400" alt="M2_Slot_KeyM_H6.4_2230"></td><td><a id="m2_slot_keym_h6.4_2230"></a><b><code>M2_Slot_KeyM_H6.4_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Socket: Key M, cao 6.40 mm<br>Card: cách mặt PCB 4.92 mm<br>Standoff: 4.87 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2242.png" width="400" alt="M2_Slot_KeyM_H6.4_2242"></td><td><a id="m2_slot_keym_h6.4_2242"></a><b><code>M2_Slot_KeyM_H6.4_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Socket: Key M, cao 6.40 mm<br>Card: cách mặt PCB 4.92 mm<br>Standoff: 4.87 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2260.png" width="400" alt="M2_Slot_KeyM_H6.4_2260"></td><td><a id="m2_slot_keym_h6.4_2260"></a><b><code>M2_Slot_KeyM_H6.4_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Socket: Key M, cao 6.40 mm<br>Card: cách mặt PCB 4.92 mm<br>Standoff: 4.87 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2280.png" width="400" alt="M2_Slot_KeyM_H6.4_2280"></td><td><a id="m2_slot_keym_h6.4_2280"></a><b><code>M2_Slot_KeyM_H6.4_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Socket: Key M, cao 6.40 mm<br>Card: cách mặt PCB 4.92 mm<br>Standoff: 4.87 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_2230-2280.png" width="400" alt="M2_Slot_KeyM_H6.4_2230-2280"></td><td><a id="m2_slot_keym_h6.4_2230-2280"></a><b><code>M2_Slot_KeyM_H6.4_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, hai mặt<br>Socket: Key M, cao 6.40 mm<br>Card: cách mặt PCB 4.92 mm<br>Standoff: 4.87 mm, M2, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.4_22110.png" width="400" alt="M2_Slot_KeyM_H6.4_22110"></td><td><a id="m2_slot_keym_h6.4_22110"></a><b><code>M2_Slot_KeyM_H6.4_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Socket: Key M, cao 6.40 mm<br>Card: cách mặt PCB 4.92 mm<br>Standoff: 4.87 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Foxconn 2E0BC2x-S64BM-xH</td></tr>
</table>

#### Slot KeyM H6.7

Model 3D: <code>M2_Slot_KeyM_H6.7_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2230.png" width="400" alt="M2_Slot_KeyM_H6.7_2230"></td><td><a id="m2_slot_keym_h6.7_2230"></a><b><code>M2_Slot_KeyM_H6.7_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Socket: Key M, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2242.png" width="400" alt="M2_Slot_KeyM_H6.7_2242"></td><td><a id="m2_slot_keym_h6.7_2242"></a><b><code>M2_Slot_KeyM_H6.7_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Socket: Key M, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2260.png" width="400" alt="M2_Slot_KeyM_H6.7_2260"></td><td><a id="m2_slot_keym_h6.7_2260"></a><b><code>M2_Slot_KeyM_H6.7_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Socket: Key M, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2280.png" width="400" alt="M2_Slot_KeyM_H6.7_2280"></td><td><a id="m2_slot_keym_h6.7_2280"></a><b><code>M2_Slot_KeyM_H6.7_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Socket: Key M, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_2230-2280.png" width="400" alt="M2_Slot_KeyM_H6.7_2230-2280"></td><td><a id="m2_slot_keym_h6.7_2230-2280"></a><b><code>M2_Slot_KeyM_H6.7_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, hai mặt<br>Socket: Key M, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, bốn lỗ tại X 0 và Y 29.75, 41.75, 59.75, 79.75. Chỉ gắn cái đang dùng<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H6.7_22110.png" width="400" alt="M2_Slot_KeyM_H6.7_22110"></td><td><a id="m2_slot_keym_h6.7_22110"></a><b><code>M2_Slot_KeyM_H6.7_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Socket: Key M, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT670M0x412</td></tr>
</table>

#### Slot KeyM H8.5

Model 3D: <code>M2_Slot_KeyM_H8.5_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2230.png" width="400" alt="M2_Slot_KeyM_H8.5_2230"></td><td><a id="m2_slot_keym_h8.5_2230"></a><b><code>M2_Slot_KeyM_H8.5_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Socket: Key M, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 29.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 37.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2242.png" width="400" alt="M2_Slot_KeyM_H8.5_2242"></td><td><a id="m2_slot_keym_h8.5_2242"></a><b><code>M2_Slot_KeyM_H8.5_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Socket: Key M, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 41.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 49.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2260.png" width="400" alt="M2_Slot_KeyM_H8.5_2260"></td><td><a id="m2_slot_keym_h8.5_2260"></a><b><code>M2_Slot_KeyM_H8.5_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Socket: Key M, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 59.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 67.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2280.png" width="400" alt="M2_Slot_KeyM_H8.5_2280"></td><td><a id="m2_slot_keym_h8.5_2280"></a><b><code>M2_Slot_KeyM_H8.5_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Socket: Key M, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 79.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 87.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_2230-2280.png" width="400" alt="M2_Slot_KeyM_H8.5_2230-2280"></td><td><a id="m2_slot_keym_h8.5_2230-2280"></a><b><code>M2_Slot_KeyM_H8.5_2230-2280</code></b><br>SSD: 2230, 2242, 2260, 2280, hai mặt<br>Socket: Key M, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, bốn lỗ tại X 0 và Y 29.10, 41.10, 59.10, 79.10. Chỉ gắn cái đang dùng<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 87.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyM/M2_Slot_KeyM_H8.5_22110.png" width="400" alt="M2_Slot_KeyM_H8.5_22110"></td><td><a id="m2_slot_keym_h8.5_22110"></a><b><code>M2_Slot_KeyM_H8.5_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Socket: Key M, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 109.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 117.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
</table>

<a id="slot-b"></a>
## M2_Slot_KeyB

Tương tự cho socket Key B. SSD trong model 3D có cạnh cắm B+M.

Đi tới linh kiện:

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

Model 3D: <code>M2_Slot_KeyB_H2.3_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2230.png" width="400" alt="M2_Slot_KeyB_H2.3_2230"></td><td><a id="m2_slot_keyb_h2.3_2230"></a><b><code>M2_Slot_KeyB_H2.3_2230</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2242.png" width="400" alt="M2_Slot_KeyB_H2.3_2242"></td><td><a id="m2_slot_keyb_h2.3_2242"></a><b><code>M2_Slot_KeyB_H2.3_2242</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2260.png" width="400" alt="M2_Slot_KeyB_H2.3_2260"></td><td><a id="m2_slot_keyb_h2.3_2260"></a><b><code>M2_Slot_KeyB_H2.3_2260</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_2280.png" width="400" alt="M2_Slot_KeyB_H2.3_2280"></td><td><a id="m2_slot_keyb_h2.3_2280"></a><b><code>M2_Slot_KeyB_H2.3_2280</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.3_22110.png" width="400" alt="M2_Slot_KeyB_H2.3_22110"></td><td><a id="m2_slot_keyb_h2.3_22110"></a><b><code>M2_Slot_KeyB_H2.3_22110</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.25 mm<br>Card: cách mặt PCB 0.40 mm<br>Standoff: 0.35 mm, M3, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
</table>

#### Slot KeyB H2.5

Model 3D: <code>M2_Slot_KeyB_H2.5_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2230.png" width="400" alt="M2_Slot_KeyB_H2.5_2230"></td><td><a id="m2_slot_keyb_h2.5_2230"></a><b><code>M2_Slot_KeyB_H2.5_2230</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2242.png" width="400" alt="M2_Slot_KeyB_H2.5_2242"></td><td><a id="m2_slot_keyb_h2.5_2242"></a><b><code>M2_Slot_KeyB_H2.5_2242</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2260.png" width="400" alt="M2_Slot_KeyB_H2.5_2260"></td><td><a id="m2_slot_keyb_h2.5_2260"></a><b><code>M2_Slot_KeyB_H2.5_2260</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_2280.png" width="400" alt="M2_Slot_KeyB_H2.5_2280"></td><td><a id="m2_slot_keyb_h2.5_2280"></a><b><code>M2_Slot_KeyB_H2.5_2280</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.5_22110.png" width="400" alt="M2_Slot_KeyB_H2.5_22110"></td><td><a id="m2_slot_keyb_h2.5_22110"></a><b><code>M2_Slot_KeyB_H2.5_22110</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.45 mm<br>Card: cách mặt PCB 0.60 mm<br>Standoff: 0.55 mm, M3, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT245B0x001</td></tr>
</table>

#### Slot KeyB H2.8

Model 3D: <code>M2_Slot_KeyB_H2.8_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2230.png" width="400" alt="M2_Slot_KeyB_H2.8_2230"></td><td><a id="m2_slot_keyb_h2.8_2230"></a><b><code>M2_Slot_KeyB_H2.8_2230</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2242.png" width="400" alt="M2_Slot_KeyB_H2.8_2242"></td><td><a id="m2_slot_keyb_h2.8_2242"></a><b><code>M2_Slot_KeyB_H2.8_2242</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2260.png" width="400" alt="M2_Slot_KeyB_H2.8_2260"></td><td><a id="m2_slot_keyb_h2.8_2260"></a><b><code>M2_Slot_KeyB_H2.8_2260</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_2280.png" width="400" alt="M2_Slot_KeyB_H2.8_2280"></td><td><a id="m2_slot_keyb_h2.8_2280"></a><b><code>M2_Slot_KeyB_H2.8_2280</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H2.8_22110.png" width="400" alt="M2_Slot_KeyB_H2.8_22110"></td><td><a id="m2_slot_keyb_h2.8_22110"></a><b><code>M2_Slot_KeyB_H2.8_22110</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa B+M<br>Socket: Key B, cao tối đa 2.75 mm<br>Card: cách mặt PCB 0.85 mm<br>Standoff: 0.80 mm, M3, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT275B0x001</td></tr>
</table>

#### Slot KeyB H3.2

Model 3D: <code>M2_Slot_KeyB_H3.2_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2230.png" width="400" alt="M2_Slot_KeyB_H3.2_2230"></td><td><a id="m2_slot_keyb_h3.2_2230"></a><b><code>M2_Slot_KeyB_H3.2_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2242.png" width="400" alt="M2_Slot_KeyB_H3.2_2242"></td><td><a id="m2_slot_keyb_h3.2_2242"></a><b><code>M2_Slot_KeyB_H3.2_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2260.png" width="400" alt="M2_Slot_KeyB_H3.2_2260"></td><td><a id="m2_slot_keyb_h3.2_2260"></a><b><code>M2_Slot_KeyB_H3.2_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_2280.png" width="400" alt="M2_Slot_KeyB_H3.2_2280"></td><td><a id="m2_slot_keyb_h3.2_2280"></a><b><code>M2_Slot_KeyB_H3.2_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H3.2_22110.png" width="400" alt="M2_Slot_KeyB_H3.2_22110"></td><td><a id="m2_slot_keyb_h3.2_22110"></a><b><code>M2_Slot_KeyB_H3.2_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 3.20 mm<br>Card: cách mặt PCB 1.50 mm<br>Standoff: 1.45 mm, M2, tại (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
</table>

#### Slot KeyB H4.2

Model 3D: <code>M2_Slot_KeyB_H4.2_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2230.png" width="400" alt="M2_Slot_KeyB_H4.2_2230"></td><td><a id="m2_slot_keyb_h4.2_2230"></a><b><code>M2_Slot_KeyB_H4.2_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2242.png" width="400" alt="M2_Slot_KeyB_H4.2_2242"></td><td><a id="m2_slot_keyb_h4.2_2242"></a><b><code>M2_Slot_KeyB_H4.2_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2260.png" width="400" alt="M2_Slot_KeyB_H4.2_2260"></td><td><a id="m2_slot_keyb_h4.2_2260"></a><b><code>M2_Slot_KeyB_H4.2_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_2280.png" width="400" alt="M2_Slot_KeyB_H4.2_2280"></td><td><a id="m2_slot_keyb_h4.2_2280"></a><b><code>M2_Slot_KeyB_H4.2_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.2_22110.png" width="400" alt="M2_Slot_KeyB_H4.2_22110"></td><td><a id="m2_slot_keyb_h4.2_22110"></a><b><code>M2_Slot_KeyB_H4.2_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 4.20 mm<br>Card: cách mặt PCB 2.50 mm<br>Standoff: 2.45 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT420B0x001</td></tr>
</table>

#### Slot KeyB H4.8

Model 3D: <code>M2_Slot_KeyB_H4.8_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2230.png" width="400" alt="M2_Slot_KeyB_H4.8_2230"></td><td><a id="m2_slot_keyb_h4.8_2230"></a><b><code>M2_Slot_KeyB_H4.8_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa B+M<br>Socket: Key B, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2242.png" width="400" alt="M2_Slot_KeyB_H4.8_2242"></td><td><a id="m2_slot_keyb_h4.8_2242"></a><b><code>M2_Slot_KeyB_H4.8_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa B+M<br>Socket: Key B, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2260.png" width="400" alt="M2_Slot_KeyB_H4.8_2260"></td><td><a id="m2_slot_keyb_h4.8_2260"></a><b><code>M2_Slot_KeyB_H4.8_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa B+M<br>Socket: Key B, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_2280.png" width="400" alt="M2_Slot_KeyB_H4.8_2280"></td><td><a id="m2_slot_keyb_h4.8_2280"></a><b><code>M2_Slot_KeyB_H4.8_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa B+M<br>Socket: Key B, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H4.8_22110.png" width="400" alt="M2_Slot_KeyB_H4.8_22110"></td><td><a id="m2_slot_keyb_h4.8_22110"></a><b><code>M2_Slot_KeyB_H4.8_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa B+M<br>Socket: Key B, cao 4.80 mm<br>Card: cách mặt PCB 3.20 mm<br>Standoff: 3.15 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
</table>

#### Slot KeyB H5.8

Model 3D: <code>M2_Slot_KeyB_H5.8_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2230.png" width="400" alt="M2_Slot_KeyB_H5.8_2230"></td><td><a id="m2_slot_keyb_h5.8_2230"></a><b><code>M2_Slot_KeyB_H5.8_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2242.png" width="400" alt="M2_Slot_KeyB_H5.8_2242"></td><td><a id="m2_slot_keyb_h5.8_2242"></a><b><code>M2_Slot_KeyB_H5.8_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2260.png" width="400" alt="M2_Slot_KeyB_H5.8_2260"></td><td><a id="m2_slot_keyb_h5.8_2260"></a><b><code>M2_Slot_KeyB_H5.8_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_2280.png" width="400" alt="M2_Slot_KeyB_H5.8_2280"></td><td><a id="m2_slot_keyb_h5.8_2280"></a><b><code>M2_Slot_KeyB_H5.8_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H5.8_22110.png" width="400" alt="M2_Slot_KeyB_H5.8_22110"></td><td><a id="m2_slot_keyb_h5.8_22110"></a><b><code>M2_Slot_KeyB_H5.8_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa B+M<br>Socket: Key B, cao tối đa 5.80 mm<br>Card: cách mặt PCB 4.05 mm<br>Standoff: 4.00 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT580B0x001</td></tr>
</table>

#### Slot KeyB H6.7

Model 3D: <code>M2_Slot_KeyB_H6.7_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2230.png" width="400" alt="M2_Slot_KeyB_H6.7_2230"></td><td><a id="m2_slot_keyb_h6.7_2230"></a><b><code>M2_Slot_KeyB_H6.7_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa B+M<br>Socket: Key B, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 38.15 mm<br>Bản vẽ: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2242.png" width="400" alt="M2_Slot_KeyB_H6.7_2242"></td><td><a id="m2_slot_keyb_h6.7_2242"></a><b><code>M2_Slot_KeyB_H6.7_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa B+M<br>Socket: Key B, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 50.15 mm<br>Bản vẽ: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2260.png" width="400" alt="M2_Slot_KeyB_H6.7_2260"></td><td><a id="m2_slot_keyb_h6.7_2260"></a><b><code>M2_Slot_KeyB_H6.7_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa B+M<br>Socket: Key B, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 68.15 mm<br>Bản vẽ: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_2280.png" width="400" alt="M2_Slot_KeyB_H6.7_2280"></td><td><a id="m2_slot_keyb_h6.7_2280"></a><b><code>M2_Slot_KeyB_H6.7_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa B+M<br>Socket: Key B, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 88.15 mm<br>Bản vẽ: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H6.7_22110.png" width="400" alt="M2_Slot_KeyB_H6.7_22110"></td><td><a id="m2_slot_keyb_h6.7_22110"></a><b><code>M2_Slot_KeyB_H6.7_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa B+M<br>Socket: Key B, cao 6.70 mm<br>Card: cách mặt PCB 5.00 mm<br>Standoff: 4.95 mm, M2, tại (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Diện tích trên PCB: 23.00 × 118.15 mm<br>Bản vẽ: Amphenol MDT670B0x412</td></tr>
</table>

#### Slot KeyB H8.5

Model 3D: <code>M2_Slot_KeyB_H8.5_&lt;cỡ&gt;.step</code>, một file có đủ socket, SSD, standoff và ốc

<table>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2230.png" width="400" alt="M2_Slot_KeyB_H8.5_2230"></td><td><a id="m2_slot_keyb_h8.5_2230"></a><b><code>M2_Slot_KeyB_H8.5_2230</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa B+M<br>Socket: Key B, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 29.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 37.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2242.png" width="400" alt="M2_Slot_KeyB_H8.5_2242"></td><td><a id="m2_slot_keyb_h8.5_2242"></a><b><code>M2_Slot_KeyB_H8.5_2242</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa B+M<br>Socket: Key B, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 41.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 49.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2260.png" width="400" alt="M2_Slot_KeyB_H8.5_2260"></td><td><a id="m2_slot_keyb_h8.5_2260"></a><b><code>M2_Slot_KeyB_H8.5_2260</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa B+M<br>Socket: Key B, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 59.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 67.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_2280.png" width="400" alt="M2_Slot_KeyB_H8.5_2280"></td><td><a id="m2_slot_keyb_h8.5_2280"></a><b><code>M2_Slot_KeyB_H8.5_2280</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa B+M<br>Socket: Key B, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 79.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 87.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Slot_KeyB/M2_Slot_KeyB_H8.5_22110.png" width="400" alt="M2_Slot_KeyB_H8.5_22110"></td><td><a id="m2_slot_keyb_h8.5_22110"></a><b><code>M2_Slot_KeyB_H8.5_22110</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa B+M<br>Socket: Key B, cao 8.50 mm<br>Card: cách mặt PCB 6.66 mm<br>Standoff: 6.60 mm, M2, tại (0, 109.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Diện tích trên PCB: 23.00 × 117.325 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
</table>

<a id="socket"></a>
## M2_Socket

Chỉ có socket. Symbol có tên giống footprint. Lỗ chốt là lỗ không mạ. L là chiều dài SSD, ví dụ 2280 thì L = 80.

Đi tới linh kiện:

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
| **Mid-mount** | [A](#m2_socket_keya_midmount_h1.8) | [B](#m2_socket_keyb_midmount_h1.8) | [E](#m2_socket_keye_midmount_h1.8) | [M](#m2_socket_keym_midmount_h1.8) |
| **Loại đứng** |   |   |   | [M](#m2_socket_keym_vertical_h5.5) |

#### Socket Key A

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H2.3.png" width="400" alt="M2_Socket_KeyA_H2.3"></td><td><a id="m2_socket_keya_h2.3"></a><b><code>M2_Socket_KeyA_H2.3</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao tối đa 2.25 mm, card cách PCB 0.40 mm<br>Standoff: 0.35 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H2.5.png" width="400" alt="M2_Socket_KeyA_H2.5"></td><td><a id="m2_socket_keya_h2.5"></a><b><code>M2_Socket_KeyA_H2.5</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao tối đa 2.45 mm, card cách PCB 0.60 mm<br>Standoff: 0.55 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT245A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H2.8.png" width="400" alt="M2_Socket_KeyA_H2.8"></td><td><a id="m2_socket_keya_h2.8"></a><b><code>M2_Socket_KeyA_H2.8</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao tối đa 2.75 mm, card cách PCB 0.85 mm<br>Standoff: 0.80 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT275A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H3.2.png" width="400" alt="M2_Socket_KeyA_H3.2"></td><td><a id="m2_socket_keya_h3.2"></a><b><code>M2_Socket_KeyA_H3.2</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao tối đa 3.20 mm, card cách PCB 1.50 mm<br>Standoff: 1.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT320A0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H4.2.png" width="400" alt="M2_Socket_KeyA_H4.2"></td><td><a id="m2_socket_keya_h4.2"></a><b><code>M2_Socket_KeyA_H4.2</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao tối đa 4.20 mm, card cách PCB 2.50 mm<br>Standoff: 2.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT420A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H4.8.png" width="400" alt="M2_Socket_KeyA_H4.8"></td><td><a id="m2_socket_keya_h4.8"></a><b><code>M2_Socket_KeyA_H4.8</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao 4.80 mm, card cách PCB 3.20 mm<br>Standoff: 3.15 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H5.8.png" width="400" alt="M2_Socket_KeyA_H5.8"></td><td><a id="m2_socket_keya_h5.8"></a><b><code>M2_Socket_KeyA_H5.8</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao tối đa 5.80 mm, card cách PCB 4.05 mm<br>Standoff: 4.00 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT580A0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H6.7.png" width="400" alt="M2_Socket_KeyA_H6.7"></td><td><a id="m2_socket_keya_h6.7"></a><b><code>M2_Socket_KeyA_H6.7</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao 6.70 mm, card cách PCB 5.00 mm<br>Standoff: 4.95 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT670A0x412</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_H8.5.png" width="400" alt="M2_Socket_KeyA_H8.5"></td><td><a id="m2_socket_keya_h8.5"></a><b><code>M2_Socket_KeyA_H8.5</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Socket cao 8.50 mm, card cách PCB 6.66 mm<br>Standoff: 6.60 mm, tại (0, L - 0.90)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 6.45 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 8.875 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyA_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyA_MidMount_H1.8"></td><td><a id="m2_socket_keya_midmount_h1.8"></a><b><code>M2_Socket_KeyA_MidMount_H1.8</code></b><br>Key A, 67 chân, bước 0.50 mm, bỏ chân 8-15<br>Cao 1.80 mm trên và 0.80 mm dưới mặt PCB, đáy card ngang mặt PCB<br>Phần khoét PCB: rộng 21.00 mm<br>Pad: 0.30 × 1.50 mm, hai hàng cách 2.64 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 22.00 mm<br>Diện tích trên PCB: 24.60 × 10.00 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
</table>

#### Socket Key B

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H2.3.png" width="400" alt="M2_Socket_KeyB_H2.3"></td><td><a id="m2_socket_keyb_h2.3"></a><b><code>M2_Socket_KeyB_H2.3</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao tối đa 2.25 mm, card cách PCB 0.40 mm<br>Standoff: 0.35 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H2.5.png" width="400" alt="M2_Socket_KeyB_H2.5"></td><td><a id="m2_socket_keyb_h2.5"></a><b><code>M2_Socket_KeyB_H2.5</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao tối đa 2.45 mm, card cách PCB 0.60 mm<br>Standoff: 0.55 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT245B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H2.8.png" width="400" alt="M2_Socket_KeyB_H2.8"></td><td><a id="m2_socket_keyb_h2.8"></a><b><code>M2_Socket_KeyB_H2.8</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao tối đa 2.75 mm, card cách PCB 0.85 mm<br>Standoff: 0.80 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT275B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H3.2.png" width="400" alt="M2_Socket_KeyB_H3.2"></td><td><a id="m2_socket_keyb_h3.2"></a><b><code>M2_Socket_KeyB_H3.2</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao tối đa 3.20 mm, card cách PCB 1.50 mm<br>Standoff: 1.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT320B0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H4.2.png" width="400" alt="M2_Socket_KeyB_H4.2"></td><td><a id="m2_socket_keyb_h4.2"></a><b><code>M2_Socket_KeyB_H4.2</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao tối đa 4.20 mm, card cách PCB 2.50 mm<br>Standoff: 2.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT420B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H4.8.png" width="400" alt="M2_Socket_KeyB_H4.8"></td><td><a id="m2_socket_keyb_h4.8"></a><b><code>M2_Socket_KeyB_H4.8</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao 4.80 mm, card cách PCB 3.20 mm<br>Standoff: 3.15 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H5.8.png" width="400" alt="M2_Socket_KeyB_H5.8"></td><td><a id="m2_socket_keyb_h5.8"></a><b><code>M2_Socket_KeyB_H5.8</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao tối đa 5.80 mm, card cách PCB 4.05 mm<br>Standoff: 4.00 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT580B0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H6.7.png" width="400" alt="M2_Socket_KeyB_H6.7"></td><td><a id="m2_socket_keyb_h6.7"></a><b><code>M2_Socket_KeyB_H6.7</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao 6.70 mm, card cách PCB 5.00 mm<br>Standoff: 4.95 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT670B0x412</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_H8.5.png" width="400" alt="M2_Socket_KeyB_H8.5"></td><td><a id="m2_socket_keyb_h8.5"></a><b><code>M2_Socket_KeyB_H8.5</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Socket cao 8.50 mm, card cách PCB 6.66 mm<br>Standoff: 6.60 mm, tại (0, L - 0.90)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 6.45 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 8.875 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyB_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyB_MidMount_H1.8"></td><td><a id="m2_socket_keyb_midmount_h1.8"></a><b><code>M2_Socket_KeyB_MidMount_H1.8</code></b><br>Key B, 67 chân, bước 0.50 mm, bỏ chân 12-19<br>Cao 1.80 mm trên và 0.80 mm dưới mặt PCB, đáy card ngang mặt PCB<br>Phần khoét PCB: rộng 21.00 mm<br>Pad: 0.30 × 1.50 mm, hai hàng cách 2.64 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 22.00 mm<br>Diện tích trên PCB: 24.60 × 10.00 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
</table>

#### Socket Key E

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H2.3.png" width="400" alt="M2_Socket_KeyE_H2.3"></td><td><a id="m2_socket_keye_h2.3"></a><b><code>M2_Socket_KeyE_H2.3</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao tối đa 2.25 mm, card cách PCB 0.40 mm<br>Standoff: 0.35 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H2.5.png" width="400" alt="M2_Socket_KeyE_H2.5"></td><td><a id="m2_socket_keye_h2.5"></a><b><code>M2_Socket_KeyE_H2.5</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao tối đa 2.45 mm, card cách PCB 0.60 mm<br>Standoff: 0.55 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT245E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H2.8.png" width="400" alt="M2_Socket_KeyE_H2.8"></td><td><a id="m2_socket_keye_h2.8"></a><b><code>M2_Socket_KeyE_H2.8</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao tối đa 2.75 mm, card cách PCB 0.85 mm<br>Standoff: 0.80 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT275E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H3.2.png" width="400" alt="M2_Socket_KeyE_H3.2"></td><td><a id="m2_socket_keye_h3.2"></a><b><code>M2_Socket_KeyE_H3.2</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao tối đa 3.20 mm, card cách PCB 1.50 mm<br>Standoff: 1.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT320E0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H4.2.png" width="400" alt="M2_Socket_KeyE_H4.2"></td><td><a id="m2_socket_keye_h4.2"></a><b><code>M2_Socket_KeyE_H4.2</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao tối đa 4.20 mm, card cách PCB 2.50 mm<br>Standoff: 2.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT420E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H4.8.png" width="400" alt="M2_Socket_KeyE_H4.8"></td><td><a id="m2_socket_keye_h4.8"></a><b><code>M2_Socket_KeyE_H4.8</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao 4.80 mm, card cách PCB 3.20 mm<br>Standoff: 3.15 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H5.8.png" width="400" alt="M2_Socket_KeyE_H5.8"></td><td><a id="m2_socket_keye_h5.8"></a><b><code>M2_Socket_KeyE_H5.8</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao tối đa 5.80 mm, card cách PCB 4.05 mm<br>Standoff: 4.00 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT580E0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_H8.5.png" width="400" alt="M2_Socket_KeyE_H8.5"></td><td><a id="m2_socket_keye_h8.5"></a><b><code>M2_Socket_KeyE_H8.5</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Socket cao 8.50 mm, card cách PCB 6.66 mm<br>Standoff: 6.60 mm, tại (0, L - 0.90)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 6.45 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 8.875 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyE_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyE_MidMount_H1.8"></td><td><a id="m2_socket_keye_midmount_h1.8"></a><b><code>M2_Socket_KeyE_MidMount_H1.8</code></b><br>Key E, 67 chân, bước 0.50 mm, bỏ chân 24-31<br>Cao 1.80 mm trên và 0.80 mm dưới mặt PCB, đáy card ngang mặt PCB<br>Phần khoét PCB: rộng 21.00 mm<br>Pad: 0.30 × 1.50 mm, hai hàng cách 2.64 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 22.00 mm<br>Diện tích trên PCB: 24.60 × 10.00 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
</table>

#### Socket Key M

<table>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H2.3.png" width="400" alt="M2_Socket_KeyM_H2.3"></td><td><a id="m2_socket_keym_h2.3"></a><b><code>M2_Socket_KeyM_H2.3</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao tối đa 2.25 mm, card cách PCB 0.40 mm<br>Standoff: 0.35 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H2.5.png" width="400" alt="M2_Socket_KeyM_H2.5"></td><td><a id="m2_socket_keym_h2.5"></a><b><code>M2_Socket_KeyM_H2.5</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao tối đa 2.45 mm, card cách PCB 0.60 mm<br>Standoff: 0.55 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT245M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H2.8.png" width="400" alt="M2_Socket_KeyM_H2.8"></td><td><a id="m2_socket_keym_h2.8"></a><b><code>M2_Socket_KeyM_H2.8</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao tối đa 2.75 mm, card cách PCB 0.85 mm<br>Standoff: 0.80 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT275M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H3.2.png" width="400" alt="M2_Socket_KeyM_H3.2"></td><td><a id="m2_socket_keym_h3.2"></a><b><code>M2_Socket_KeyM_H3.2</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao tối đa 3.20 mm, card cách PCB 1.50 mm<br>Standoff: 1.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT320M0x001, Foxconn AS0BC2x-S30Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H4.2.png" width="400" alt="M2_Socket_KeyM_H4.2"></td><td><a id="m2_socket_keym_h4.2"></a><b><code>M2_Socket_KeyM_H4.2</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao tối đa 4.20 mm, card cách PCB 2.50 mm<br>Standoff: 2.45 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT420M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H4.8.png" width="400" alt="M2_Socket_KeyM_H4.8"></td><td><a id="m2_socket_keym_h4.8"></a><b><code>M2_Socket_KeyM_H4.8</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao 4.80 mm, card cách PCB 3.20 mm<br>Standoff: 3.15 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Foxconn AS0BC2x-S48Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H5.8.png" width="400" alt="M2_Socket_KeyM_H5.8"></td><td><a id="m2_socket_keym_h5.8"></a><b><code>M2_Socket_KeyM_H5.8</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao tối đa 5.80 mm, card cách PCB 4.05 mm<br>Standoff: 4.00 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT580M0x001</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H6.4.png" width="400" alt="M2_Socket_KeyM_H6.4"></td><td><a id="m2_socket_keym_h6.4"></a><b><code>M2_Socket_KeyM_H6.4</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao 6.40 mm, card cách PCB 4.92 mm<br>Standoff: 4.87 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Foxconn 2E0BC2x-S64BM-xH</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H6.7.png" width="400" alt="M2_Socket_KeyM_H6.7"></td><td><a id="m2_socket_keym_h6.7"></a><b><code>M2_Socket_KeyM_H6.7</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao 6.70 mm, card cách PCB 5.00 mm<br>Standoff: 4.95 mm, tại (0, L - 0.25)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 7.55 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 9.60 mm<br>Bản vẽ: Amphenol MDT670M0x412</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_H8.5.png" width="400" alt="M2_Socket_KeyM_H8.5"></td><td><a id="m2_socket_keym_h8.5"></a><b><code>M2_Socket_KeyM_H8.5</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao 8.50 mm, card cách PCB 6.66 mm<br>Standoff: 6.60 mm, tại (0, L - 0.90)<br>Pad: 0.30 × 1.55 mm, hai hàng cách 6.45 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 22.50 × 8.875 mm<br>Bản vẽ: Foxconn AS0BC2x-S85Bx-7H</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_MidMount_H1.8.png" width="400" alt="M2_Socket_KeyM_MidMount_H1.8"></td><td><a id="m2_socket_keym_midmount_h1.8"></a><b><code>M2_Socket_KeyM_MidMount_H1.8</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Cao 1.80 mm trên và 0.80 mm dưới mặt PCB, đáy card ngang mặt PCB<br>Phần khoét PCB: rộng 21.00 mm<br>Pad: 0.30 × 1.50 mm, hai hàng cách 2.64 mm<br>Tai MP: 1.20 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 22.00 mm<br>Diện tích trên PCB: 24.60 × 10.00 mm<br>Bản vẽ: chỉ theo spec M.2</td></tr>
<tr><td width="426"><img src="images/M2_Socket/M2_Socket_KeyM_Vertical_H5.5.png" width="400" alt="M2_Socket_KeyM_Vertical_H5.5"></td><td><a id="m2_socket_keym_vertical_h5.5"></a><b><code>M2_Socket_KeyM_Vertical_H5.5</code></b><br>Key M, 67 chân, bước 0.50 mm, bỏ chân 59-66<br>Socket cao 5.50 mm, SSD đứng thẳng, mép card cách PCB 2.84 mm<br>Pad: 0.30 × 1.375 mm, hai hàng cách 2.625 mm<br>Tai MP: 1.20 × 2.75 và 1.00 × 2.75 mm<br>Lỗ chốt: Ø1.10, Ø1.60, cách nhau 20.00 mm<br>Diện tích trên PCB: 24.70 × 4.70 mm<br>Bản vẽ: Amphenol MDT400M0x001VT</td></tr>
</table>

<a id="outline"></a>
## M2_SSD_Outline

Viền và model 3D của SSD, để thêm vào footprint socket bạn đã có. Loại này chỉ có footprint, không có symbol.

Đi tới linh kiện:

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

Model 3D: <code>SSD_M2_2230_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2230_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H2.3.png" width="400" alt="M2_SSD_2230_H2.3"></td><td><a id="m2_ssd_2230_h2.3"></a><b><code>M2_SSD_2230_H2.3</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa M<br>Cho socket H2.3: card cách PCB 0.40 mm<br>Standoff (đặt riêng): 0.35 mm, (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H2.5.png" width="400" alt="M2_SSD_2230_H2.5"></td><td><a id="m2_ssd_2230_h2.5"></a><b><code>M2_SSD_2230_H2.5</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa M<br>Cho socket H2.5: card cách PCB 0.60 mm<br>Standoff (đặt riêng): 0.55 mm, (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H2.8.png" width="400" alt="M2_SSD_2230_H2.8"></td><td><a id="m2_ssd_2230_h2.8"></a><b><code>M2_SSD_2230_H2.8</code></b><br>SSD: 2230 (22 × 30), một mặt, khóa M<br>Cho socket H2.8: card cách PCB 0.85 mm<br>Standoff (đặt riêng): 0.80 mm, (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H3.2.png" width="400" alt="M2_SSD_2230_H3.2"></td><td><a id="m2_ssd_2230_h3.2"></a><b><code>M2_SSD_2230_H3.2</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Cho socket H3.2: card cách PCB 1.50 mm<br>Standoff (đặt riêng): 1.45 mm, (0, 29.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H4.2.png" width="400" alt="M2_SSD_2230_H4.2"></td><td><a id="m2_ssd_2230_h4.2"></a><b><code>M2_SSD_2230_H4.2</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Cho socket H4.2: card cách PCB 2.50 mm<br>Standoff (đặt riêng): 2.45 mm, (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H4.8.png" width="400" alt="M2_SSD_2230_H4.8"></td><td><a id="m2_ssd_2230_h4.8"></a><b><code>M2_SSD_2230_H4.8</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Cho socket H4.8: card cách PCB 3.20 mm<br>Standoff (đặt riêng): 3.15 mm, (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H5.8.png" width="400" alt="M2_SSD_2230_H5.8"></td><td><a id="m2_ssd_2230_h5.8"></a><b><code>M2_SSD_2230_H5.8</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Cho socket H5.8: card cách PCB 4.05 mm<br>Standoff (đặt riêng): 4.00 mm, (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H6.4.png" width="400" alt="M2_SSD_2230_H6.4"></td><td><a id="m2_ssd_2230_h6.4"></a><b><code>M2_SSD_2230_H6.4</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Cho socket H6.4: card cách PCB 4.92 mm<br>Standoff (đặt riêng): 4.87 mm, (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H6.7.png" width="400" alt="M2_SSD_2230_H6.7"></td><td><a id="m2_ssd_2230_h6.7"></a><b><code>M2_SSD_2230_H6.7</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Cho socket H6.7: card cách PCB 5.00 mm<br>Standoff (đặt riêng): 4.95 mm, (0, 29.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 25.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2230_H8.5.png" width="400" alt="M2_SSD_2230_H8.5"></td><td><a id="m2_ssd_2230_h8.5"></a><b><code>M2_SSD_2230_H8.5</code></b><br>SSD: 2230 (22 × 30), hai mặt, khóa M<br>Cho socket H8.5: card cách PCB 6.66 mm<br>Standoff (đặt riêng): 6.60 mm, (0, 29.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 24.55 mm</td></tr>
</table>

#### SSD 2242

Model 3D: <code>SSD_M2_2242_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2242_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H2.3.png" width="400" alt="M2_SSD_2242_H2.3"></td><td><a id="m2_ssd_2242_h2.3"></a><b><code>M2_SSD_2242_H2.3</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa M<br>Cho socket H2.3: card cách PCB 0.40 mm<br>Standoff (đặt riêng): 0.35 mm, (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H2.5.png" width="400" alt="M2_SSD_2242_H2.5"></td><td><a id="m2_ssd_2242_h2.5"></a><b><code>M2_SSD_2242_H2.5</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa M<br>Cho socket H2.5: card cách PCB 0.60 mm<br>Standoff (đặt riêng): 0.55 mm, (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H2.8.png" width="400" alt="M2_SSD_2242_H2.8"></td><td><a id="m2_ssd_2242_h2.8"></a><b><code>M2_SSD_2242_H2.8</code></b><br>SSD: 2242 (22 × 42), một mặt, khóa M<br>Cho socket H2.8: card cách PCB 0.85 mm<br>Standoff (đặt riêng): 0.80 mm, (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H3.2.png" width="400" alt="M2_SSD_2242_H3.2"></td><td><a id="m2_ssd_2242_h3.2"></a><b><code>M2_SSD_2242_H3.2</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Cho socket H3.2: card cách PCB 1.50 mm<br>Standoff (đặt riêng): 1.45 mm, (0, 41.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H4.2.png" width="400" alt="M2_SSD_2242_H4.2"></td><td><a id="m2_ssd_2242_h4.2"></a><b><code>M2_SSD_2242_H4.2</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Cho socket H4.2: card cách PCB 2.50 mm<br>Standoff (đặt riêng): 2.45 mm, (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H4.8.png" width="400" alt="M2_SSD_2242_H4.8"></td><td><a id="m2_ssd_2242_h4.8"></a><b><code>M2_SSD_2242_H4.8</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Cho socket H4.8: card cách PCB 3.20 mm<br>Standoff (đặt riêng): 3.15 mm, (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H5.8.png" width="400" alt="M2_SSD_2242_H5.8"></td><td><a id="m2_ssd_2242_h5.8"></a><b><code>M2_SSD_2242_H5.8</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Cho socket H5.8: card cách PCB 4.05 mm<br>Standoff (đặt riêng): 4.00 mm, (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H6.4.png" width="400" alt="M2_SSD_2242_H6.4"></td><td><a id="m2_ssd_2242_h6.4"></a><b><code>M2_SSD_2242_H6.4</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Cho socket H6.4: card cách PCB 4.92 mm<br>Standoff (đặt riêng): 4.87 mm, (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H6.7.png" width="400" alt="M2_SSD_2242_H6.7"></td><td><a id="m2_ssd_2242_h6.7"></a><b><code>M2_SSD_2242_H6.7</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Cho socket H6.7: card cách PCB 5.00 mm<br>Standoff (đặt riêng): 4.95 mm, (0, 41.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 37.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2242_H8.5.png" width="400" alt="M2_SSD_2242_H8.5"></td><td><a id="m2_ssd_2242_h8.5"></a><b><code>M2_SSD_2242_H8.5</code></b><br>SSD: 2242 (22 × 42), hai mặt, khóa M<br>Cho socket H8.5: card cách PCB 6.66 mm<br>Standoff (đặt riêng): 6.60 mm, (0, 41.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 36.55 mm</td></tr>
</table>

#### SSD 2260

Model 3D: <code>SSD_M2_2260_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2260_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H2.3.png" width="400" alt="M2_SSD_2260_H2.3"></td><td><a id="m2_ssd_2260_h2.3"></a><b><code>M2_SSD_2260_H2.3</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa M<br>Cho socket H2.3: card cách PCB 0.40 mm<br>Standoff (đặt riêng): 0.35 mm, (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H2.5.png" width="400" alt="M2_SSD_2260_H2.5"></td><td><a id="m2_ssd_2260_h2.5"></a><b><code>M2_SSD_2260_H2.5</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa M<br>Cho socket H2.5: card cách PCB 0.60 mm<br>Standoff (đặt riêng): 0.55 mm, (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H2.8.png" width="400" alt="M2_SSD_2260_H2.8"></td><td><a id="m2_ssd_2260_h2.8"></a><b><code>M2_SSD_2260_H2.8</code></b><br>SSD: 2260 (22 × 60), một mặt, khóa M<br>Cho socket H2.8: card cách PCB 0.85 mm<br>Standoff (đặt riêng): 0.80 mm, (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H3.2.png" width="400" alt="M2_SSD_2260_H3.2"></td><td><a id="m2_ssd_2260_h3.2"></a><b><code>M2_SSD_2260_H3.2</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Cho socket H3.2: card cách PCB 1.50 mm<br>Standoff (đặt riêng): 1.45 mm, (0, 59.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H4.2.png" width="400" alt="M2_SSD_2260_H4.2"></td><td><a id="m2_ssd_2260_h4.2"></a><b><code>M2_SSD_2260_H4.2</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Cho socket H4.2: card cách PCB 2.50 mm<br>Standoff (đặt riêng): 2.45 mm, (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H4.8.png" width="400" alt="M2_SSD_2260_H4.8"></td><td><a id="m2_ssd_2260_h4.8"></a><b><code>M2_SSD_2260_H4.8</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Cho socket H4.8: card cách PCB 3.20 mm<br>Standoff (đặt riêng): 3.15 mm, (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H5.8.png" width="400" alt="M2_SSD_2260_H5.8"></td><td><a id="m2_ssd_2260_h5.8"></a><b><code>M2_SSD_2260_H5.8</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Cho socket H5.8: card cách PCB 4.05 mm<br>Standoff (đặt riêng): 4.00 mm, (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H6.4.png" width="400" alt="M2_SSD_2260_H6.4"></td><td><a id="m2_ssd_2260_h6.4"></a><b><code>M2_SSD_2260_H6.4</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Cho socket H6.4: card cách PCB 4.92 mm<br>Standoff (đặt riêng): 4.87 mm, (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H6.7.png" width="400" alt="M2_SSD_2260_H6.7"></td><td><a id="m2_ssd_2260_h6.7"></a><b><code>M2_SSD_2260_H6.7</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Cho socket H6.7: card cách PCB 5.00 mm<br>Standoff (đặt riêng): 4.95 mm, (0, 59.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 55.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2260_H8.5.png" width="400" alt="M2_SSD_2260_H8.5"></td><td><a id="m2_ssd_2260_h8.5"></a><b><code>M2_SSD_2260_H8.5</code></b><br>SSD: 2260 (22 × 60), hai mặt, khóa M<br>Cho socket H8.5: card cách PCB 6.66 mm<br>Standoff (đặt riêng): 6.60 mm, (0, 59.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 54.55 mm</td></tr>
</table>

#### SSD 2280

Model 3D: <code>SSD_M2_2280_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_2280_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H2.3.png" width="400" alt="M2_SSD_2280_H2.3"></td><td><a id="m2_ssd_2280_h2.3"></a><b><code>M2_SSD_2280_H2.3</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa M<br>Cho socket H2.3: card cách PCB 0.40 mm<br>Standoff (đặt riêng): 0.35 mm, (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H2.5.png" width="400" alt="M2_SSD_2280_H2.5"></td><td><a id="m2_ssd_2280_h2.5"></a><b><code>M2_SSD_2280_H2.5</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa M<br>Cho socket H2.5: card cách PCB 0.60 mm<br>Standoff (đặt riêng): 0.55 mm, (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H2.8.png" width="400" alt="M2_SSD_2280_H2.8"></td><td><a id="m2_ssd_2280_h2.8"></a><b><code>M2_SSD_2280_H2.8</code></b><br>SSD: 2280 (22 × 80), một mặt, khóa M<br>Cho socket H2.8: card cách PCB 0.85 mm<br>Standoff (đặt riêng): 0.80 mm, (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H3.2.png" width="400" alt="M2_SSD_2280_H3.2"></td><td><a id="m2_ssd_2280_h3.2"></a><b><code>M2_SSD_2280_H3.2</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Cho socket H3.2: card cách PCB 1.50 mm<br>Standoff (đặt riêng): 1.45 mm, (0, 79.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H4.2.png" width="400" alt="M2_SSD_2280_H4.2"></td><td><a id="m2_ssd_2280_h4.2"></a><b><code>M2_SSD_2280_H4.2</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Cho socket H4.2: card cách PCB 2.50 mm<br>Standoff (đặt riêng): 2.45 mm, (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H4.8.png" width="400" alt="M2_SSD_2280_H4.8"></td><td><a id="m2_ssd_2280_h4.8"></a><b><code>M2_SSD_2280_H4.8</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Cho socket H4.8: card cách PCB 3.20 mm<br>Standoff (đặt riêng): 3.15 mm, (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H5.8.png" width="400" alt="M2_SSD_2280_H5.8"></td><td><a id="m2_ssd_2280_h5.8"></a><b><code>M2_SSD_2280_H5.8</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Cho socket H5.8: card cách PCB 4.05 mm<br>Standoff (đặt riêng): 4.00 mm, (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H6.4.png" width="400" alt="M2_SSD_2280_H6.4"></td><td><a id="m2_ssd_2280_h6.4"></a><b><code>M2_SSD_2280_H6.4</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Cho socket H6.4: card cách PCB 4.92 mm<br>Standoff (đặt riêng): 4.87 mm, (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H6.7.png" width="400" alt="M2_SSD_2280_H6.7"></td><td><a id="m2_ssd_2280_h6.7"></a><b><code>M2_SSD_2280_H6.7</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Cho socket H6.7: card cách PCB 5.00 mm<br>Standoff (đặt riêng): 4.95 mm, (0, 79.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 75.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_2280_H8.5.png" width="400" alt="M2_SSD_2280_H8.5"></td><td><a id="m2_ssd_2280_h8.5"></a><b><code>M2_SSD_2280_H8.5</code></b><br>SSD: 2280 (22 × 80), hai mặt, khóa M<br>Cho socket H8.5: card cách PCB 6.66 mm<br>Standoff (đặt riêng): 6.60 mm, (0, 79.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 74.55 mm</td></tr>
</table>

#### SSD 22110

Model 3D: <code>SSD_M2_22110_S2_KeyM</code> (H2.3, H2.5, H2.8), <code>SSD_M2_22110_D2_KeyM</code>

<table>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H2.3.png" width="400" alt="M2_SSD_22110_H2.3"></td><td><a id="m2_ssd_22110_h2.3"></a><b><code>M2_SSD_22110_H2.3</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa M<br>Cho socket H2.3: card cách PCB 0.40 mm<br>Standoff (đặt riêng): 0.35 mm, (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H2.5.png" width="400" alt="M2_SSD_22110_H2.5"></td><td><a id="m2_ssd_22110_h2.5"></a><b><code>M2_SSD_22110_H2.5</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa M<br>Cho socket H2.5: card cách PCB 0.60 mm<br>Standoff (đặt riêng): 0.55 mm, (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H2.8.png" width="400" alt="M2_SSD_22110_H2.8"></td><td><a id="m2_ssd_22110_h2.8"></a><b><code>M2_SSD_22110_H2.8</code></b><br>SSD: 22110 (22 × 110), một mặt, khóa M<br>Cho socket H2.8: card cách PCB 0.85 mm<br>Standoff (đặt riêng): 0.80 mm, (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H3.2.png" width="400" alt="M2_SSD_22110_H3.2"></td><td><a id="m2_ssd_22110_h3.2"></a><b><code>M2_SSD_22110_H3.2</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Cho socket H3.2: card cách PCB 1.50 mm<br>Standoff (đặt riêng): 1.45 mm, (0, 109.75)<br>Dưới SSD: không đặt linh kiện<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H4.2.png" width="400" alt="M2_SSD_22110_H4.2"></td><td><a id="m2_ssd_22110_h4.2"></a><b><code>M2_SSD_22110_H4.2</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Cho socket H4.2: card cách PCB 2.50 mm<br>Standoff (đặt riêng): 2.45 mm, (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 0.8 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H4.8.png" width="400" alt="M2_SSD_22110_H4.8"></td><td><a id="m2_ssd_22110_h4.8"></a><b><code>M2_SSD_22110_H4.8</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Cho socket H4.8: card cách PCB 3.20 mm<br>Standoff (đặt riêng): 3.15 mm, (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 1.5 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H5.8.png" width="400" alt="M2_SSD_22110_H5.8"></td><td><a id="m2_ssd_22110_h5.8"></a><b><code>M2_SSD_22110_H5.8</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Cho socket H5.8: card cách PCB 4.05 mm<br>Standoff (đặt riêng): 4.00 mm, (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 2.4 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H6.4.png" width="400" alt="M2_SSD_22110_H6.4"></td><td><a id="m2_ssd_22110_h6.4"></a><b><code>M2_SSD_22110_H6.4</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Cho socket H6.4: card cách PCB 4.92 mm<br>Standoff (đặt riêng): 4.87 mm, (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 3.2 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H6.7.png" width="400" alt="M2_SSD_22110_H6.7"></td><td><a id="m2_ssd_22110_h6.7"></a><b><code>M2_SSD_22110_H6.7</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Cho socket H6.7: card cách PCB 5.00 mm<br>Standoff (đặt riêng): 4.95 mm, (0, 109.75)<br>Dưới SSD: linh kiện cao tối đa 3.3 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 105.20 mm</td></tr>
<tr><td width="426"><img src="images/M2_SSD_Outline/M2_SSD_22110_H8.5.png" width="400" alt="M2_SSD_22110_H8.5"></td><td><a id="m2_ssd_22110_h8.5"></a><b><code>M2_SSD_22110_H8.5</code></b><br>SSD: 22110 (22 × 110), hai mặt, khóa M<br>Cho socket H8.5: card cách PCB 6.66 mm<br>Standoff (đặt riêng): 6.60 mm, (0, 109.10)<br>Dưới SSD: linh kiện cao tối đa 5.0 mm<br>Không có pad, symbol, không vào BOM<br>Diện tích trên PCB: 23.00 × 104.55 mm</td></tr>
</table>

<a id="standoff"></a>
## M2_Standoff

Standoff dán SMT. Kem hàn chỉ nằm trên vành pad, không phủ lên lỗ. Symbol có tên giống footprint.

<table>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.3_L0.35_M3.png" width="400" alt="M2_Standoff_H2.3_L0.35_M3"></td><td><a id="m2_standoff_h2.3_l0.35_m3"></a><b><code>M2_Standoff_H2.3_L0.35_M3</code></b><br>Dùng cho socket H2.3, dài 0.35 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.5_L0.55_M3.png" width="400" alt="M2_Standoff_H2.5_L0.55_M3"></td><td><a id="m2_standoff_h2.5_l0.55_m3"></a><b><code>M2_Standoff_H2.5_L0.55_M3</code></b><br>Dùng cho socket H2.5, dài 0.55 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.8_L0.80_M2.png" width="400" alt="M2_Standoff_H2.8_L0.80_M2"></td><td><a id="m2_standoff_h2.8_l0.80_m2"></a><b><code>M2_Standoff_H2.8_L0.80_M2</code></b><br>Dùng cho socket H2.8, dài 0.80 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H2.8_L0.80_M3.png" width="400" alt="M2_Standoff_H2.8_L0.80_M3"></td><td><a id="m2_standoff_h2.8_l0.80_m3"></a><b><code>M2_Standoff_H2.8_L0.80_M3</code></b><br>Dùng cho socket H2.8, dài 0.80 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H3.2_L1.45_M2.png" width="400" alt="M2_Standoff_H3.2_L1.45_M2"></td><td><a id="m2_standoff_h3.2_l1.45_m2"></a><b><code>M2_Standoff_H3.2_L1.45_M2</code></b><br>Dùng cho socket H3.2, dài 1.45 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H3.2_L1.45_M3.png" width="400" alt="M2_Standoff_H3.2_L1.45_M3"></td><td><a id="m2_standoff_h3.2_l1.45_m3"></a><b><code>M2_Standoff_H3.2_L1.45_M3</code></b><br>Dùng cho socket H3.2, dài 1.45 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.2_L2.45_M2.png" width="400" alt="M2_Standoff_H4.2_L2.45_M2"></td><td><a id="m2_standoff_h4.2_l2.45_m2"></a><b><code>M2_Standoff_H4.2_L2.45_M2</code></b><br>Dùng cho socket H4.2, dài 2.45 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.2_L2.45_M3.png" width="400" alt="M2_Standoff_H4.2_L2.45_M3"></td><td><a id="m2_standoff_h4.2_l2.45_m3"></a><b><code>M2_Standoff_H4.2_L2.45_M3</code></b><br>Dùng cho socket H4.2, dài 2.45 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.8_L3.15_M2.png" width="400" alt="M2_Standoff_H4.8_L3.15_M2"></td><td><a id="m2_standoff_h4.8_l3.15_m2"></a><b><code>M2_Standoff_H4.8_L3.15_M2</code></b><br>Dùng cho socket H4.8, dài 3.15 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H4.8_L3.15_M3.png" width="400" alt="M2_Standoff_H4.8_L3.15_M3"></td><td><a id="m2_standoff_h4.8_l3.15_m3"></a><b><code>M2_Standoff_H4.8_L3.15_M3</code></b><br>Dùng cho socket H4.8, dài 3.15 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H5.8_L4.00_M2.png" width="400" alt="M2_Standoff_H5.8_L4.00_M2"></td><td><a id="m2_standoff_h5.8_l4.00_m2"></a><b><code>M2_Standoff_H5.8_L4.00_M2</code></b><br>Dùng cho socket H5.8, dài 4.00 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H5.8_L4.00_M3.png" width="400" alt="M2_Standoff_H5.8_L4.00_M3"></td><td><a id="m2_standoff_h5.8_l4.00_m3"></a><b><code>M2_Standoff_H5.8_L4.00_M3</code></b><br>Dùng cho socket H5.8, dài 4.00 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.4_L4.87_M2.png" width="400" alt="M2_Standoff_H6.4_L4.87_M2"></td><td><a id="m2_standoff_h6.4_l4.87_m2"></a><b><code>M2_Standoff_H6.4_L4.87_M2</code></b><br>Dùng cho socket H6.4, dài 4.87 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.4_L4.87_M3.png" width="400" alt="M2_Standoff_H6.4_L4.87_M3"></td><td><a id="m2_standoff_h6.4_l4.87_m3"></a><b><code>M2_Standoff_H6.4_L4.87_M3</code></b><br>Dùng cho socket H6.4, dài 4.87 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.7_L4.95_M2.png" width="400" alt="M2_Standoff_H6.7_L4.95_M2"></td><td><a id="m2_standoff_h6.7_l4.95_m2"></a><b><code>M2_Standoff_H6.7_L4.95_M2</code></b><br>Dùng cho socket H6.7, dài 4.95 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H6.7_L4.95_M3.png" width="400" alt="M2_Standoff_H6.7_L4.95_M3"></td><td><a id="m2_standoff_h6.7_l4.95_m3"></a><b><code>M2_Standoff_H6.7_L4.95_M3</code></b><br>Dùng cho socket H6.7, dài 4.95 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H8.5_L6.60_M2.png" width="400" alt="M2_Standoff_H8.5_L6.60_M2"></td><td><a id="m2_standoff_h8.5_l6.60_m2"></a><b><code>M2_Standoff_H8.5_L6.60_M2</code></b><br>Dùng cho socket H8.5, dài 6.60 mm<br>Ren M2, gờ Ø3.00 × 0.65 mm<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
<tr><td width="426"><img src="images/M2_Standoff/M2_Standoff_H8.5_L6.60_M3.png" width="400" alt="M2_Standoff_H8.5_L6.60_M3"></td><td><a id="m2_standoff_h8.5_l6.60_m3"></a><b><code>M2_Standoff_H8.5_L6.60_M3</code></b><br>Dùng cho socket H8.5, dài 6.60 mm<br>Ren M3, mặt phẳng<br>Thân Ø5.50, chốt Ø4.00 × 0.65 mm<br>Lỗ mạ Ø4.20, pad Ø6.50 mm, số pad 1<br>Courtyard Ø7.00 mm</td></tr>
</table>

<a id="symbols"></a>
## Symbol

Mọi slot và socket cùng một khóa dùng chung hình vẽ và bộ chân. Năm symbol sau để bạn tự chọn footprint:

| Symbol | Hình |
|---|---|
| **`M2_Socket_KeyM`**<br>67 chân và `MP`<br>SSD dùng PCIe x4 hoặc SATA | <img src="images/symbols/M2_Socket_KeyM.png" width="400" alt="M2_Socket_KeyM"> |
| **`M2_Socket_KeyB`**<br>67 chân và `MP`<br>SSD dùng SATA hoặc PCIe x2, WWAN | <img src="images/symbols/M2_Socket_KeyB.png" width="400" alt="M2_Socket_KeyB"> |
| **`M2_Socket_KeyE`**<br>67 chân và `MP`<br>Wi-Fi và Bluetooth | <img src="images/symbols/M2_Socket_KeyE.png" width="400" alt="M2_Socket_KeyE"> |
| **`M2_Socket_KeyA`**<br>67 chân và `MP`<br>Wi-Fi, WiGig, DisplayPort | <img src="images/symbols/M2_Socket_KeyA.png" width="400" alt="M2_Socket_KeyA"> |
| **`M2_Standoff`**<br>1 chân, nối GND | <img src="images/symbols/M2_Standoff.png" width="200" alt="M2_Standoff"> |

<a id="pins"></a>
# Bảng chân

<details>
<summary><b>Key M</b>: Socket 3, SSD dùng PCIe x4 hoặc SATA. Chân 59 đến 66 là khóa.</summary>

| Chân | Tín hiệu | Chiều | Chân | Tín hiệu | Chiều |
|---:|---|---|---:|---|---|
| 1 | GND | nguồn | 2 | 3.3V | nguồn |
| 3 | GND | nguồn | 4 | 3.3V | nguồn |
| 5 | PERn3 | ra | 6 | NC | để hở |
| 7 | PERp3 | ra | 8 | NC | để hở |
| 9 | GND | nguồn | 10 | DAS/DSS#/LED1# | hai chiều |
| 11 | PETn3 | vào | 12 | 3.3V | nguồn |
| 13 | PETp3 | vào | 14 | 3.3V | nguồn |
| 15 | GND | nguồn | 16 | 3.3V | nguồn |
| 17 | PERn2 | ra | 18 | 3.3V | nguồn |
| 19 | PERp2 | ra | 20 | NC | để hở |
| 21 | GND | nguồn | 22 | NC | để hở |
| 23 | PETn2 | vào | 24 | NC | để hở |
| 25 | PETp2 | vào | 26 | NC | để hở |
| 27 | GND | nguồn | 28 | NC | để hở |
| 29 | PERn1 | ra | 30 | NC | để hở |
| 31 | PERp1 | ra | 32 | NC | để hở |
| 33 | GND | nguồn | 34 | NC | để hở |
| 35 | PETn1 | vào | 36 | NC | để hở |
| 37 | PETp1 | vào | 38 | DEVSLP | vào |
| 39 | GND | nguồn | 40 | SMB_CLK | hai chiều |
| 41 | PERn0/SATA-B+ | ra | 42 | SMB_DATA | hai chiều |
| 43 | PERp0/SATA-B- | ra | 44 | ALERT# | ra, open drain |
| 45 | GND | nguồn | 46 | NC | để hở |
| 47 | PETn0/SATA-A- | vào | 48 | NC | để hở |
| 49 | PETp0/SATA-A+ | vào | 50 | PERST# | vào |
| 51 | GND | nguồn | 52 | CLKREQ# | hai chiều |
| 53 | REFCLKn | vào | 54 | PEWAKE# | hai chiều |
| 55 | REFCLKp | vào | 56 | NC | để hở |
| 57 | GND | nguồn | 58 | NC | để hở |
| 59 | *khóa* |  | 60 | *khóa* |  |
| 61 | *khóa* |  | 62 | *khóa* |  |
| 63 | *khóa* |  | 64 | *khóa* |  |
| 65 | *khóa* |  | 66 | *khóa* |  |
| 67 | NC | để hở | 68 | SUSCLK | vào |
| 69 | PEDET | thụ động | 70 | 3.3V | nguồn |
| 71 | GND | nguồn | 72 | 3.3V | nguồn |
| 73 | GND | nguồn | 74 | 3.3V | nguồn |
| 75 | GND | nguồn |  | |  |

</details>

<details>
<summary><b>Key B</b>: Socket 2, SSD dùng SATA hoặc PCIe x2, card WWAN. Chân 12 đến 19 là khóa.</summary>

| Chân | Tín hiệu | Chiều | Chân | Tín hiệu | Chiều |
|---:|---|---|---:|---|---|
| 1 | CONFIG_3 | thụ động | 2 | 3.3V | nguồn |
| 3 | GND | nguồn | 4 | 3.3V | nguồn |
| 5 | GND | nguồn | 6 | FULL_CARD_POWER_OFF# | vào |
| 7 | USB_D+ | hai chiều | 8 | W_DISABLE1# | vào |
| 9 | USB_D- | hai chiều | 10 | GPIO_9/DAS/DSS#/LED1# | hai chiều |
| 11 | GND | nguồn | 12 | *khóa* |  |
| 13 | *khóa* |  | 14 | *khóa* |  |
| 15 | *khóa* |  | 16 | *khóa* |  |
| 17 | *khóa* |  | 18 | *khóa* |  |
| 19 | *khóa* |  | 20 | GPIO_5 | hai chiều |
| 21 | CONFIG_0 | thụ động | 22 | GPIO_6 | hai chiều |
| 23 | GPIO_11 | hai chiều | 24 | GPIO_7 | hai chiều |
| 25 | DPR | vào | 26 | GPIO_10 | hai chiều |
| 27 | GND | nguồn | 28 | GPIO_8 | hai chiều |
| 29 | PERn1/USB3.0-Rx-/SSIC-RxN | ra | 30 | UIM-RESET | ra |
| 31 | PERp1/USB3.0-Rx+/SSIC-RxP | ra | 32 | UIM-CLK | ra |
| 33 | GND | nguồn | 34 | UIM-DATA | hai chiều |
| 35 | PETn1/USB3.0-Tx-/SSIC-TxN | vào | 36 | UIM-PWR | nguồn ra |
| 37 | PETp1/USB3.0-Tx+/SSIC-TxP | vào | 38 | DEVSLP | vào |
| 39 | GND | nguồn | 40 | GPIO_0/SMB_CLK | hai chiều |
| 41 | PERn0/SATA-B+ | ra | 42 | GPIO_1/SMB_DATA | hai chiều |
| 43 | PERp0/SATA-B- | ra | 44 | GPIO_2/ALERT# | hai chiều |
| 45 | GND | nguồn | 46 | GPIO_3 | hai chiều |
| 47 | PETn0/SATA-A- | vào | 48 | GPIO_4 | hai chiều |
| 49 | PETp0/SATA-A+ | vào | 50 | PERST# | vào |
| 51 | GND | nguồn | 52 | CLKREQ# | hai chiều |
| 53 | REFCLKn | vào | 54 | PEWAKE# | hai chiều |
| 55 | REFCLKp | vào | 56 | NC | để hở |
| 57 | GND | nguồn | 58 | NC | để hở |
| 59 | ANTCTL0 | ra | 60 | COEX3 | hai chiều |
| 61 | ANTCTL1 | ra | 62 | COEX2/COEX_TXD | hai chiều |
| 63 | ANTCTL2 | ra | 64 | COEX1/COEX_RXD | hai chiều |
| 65 | ANTCTL3 | ra | 66 | SIM_DETECT | vào |
| 67 | RESET# | vào | 68 | SUSCLK | vào |
| 69 | CONFIG_1 | thụ động | 70 | 3.3V | nguồn |
| 71 | GND | nguồn | 72 | 3.3V | nguồn |
| 73 | GND | nguồn | 74 | 3.3V | nguồn |
| 75 | CONFIG_2 | thụ động |  | |  |

</details>

<details>
<summary><b>Key E</b>: Socket 1, card Wi-Fi và Bluetooth. Chân 24 đến 31 là khóa.</summary>

| Chân | Tín hiệu | Chiều | Chân | Tín hiệu | Chiều |
|---:|---|---|---:|---|---|
| 1 | GND | nguồn | 2 | 3.3V | nguồn |
| 3 | USB_D+ | hai chiều | 4 | 3.3V | nguồn |
| 5 | USB_D- | hai chiều | 6 | LED1# | ra, open drain |
| 7 | GND | nguồn | 8 | PCM_CLK/I2S_SCK | hai chiều |
| 9 | SDIO_CLK | vào | 10 | PCM_SYNC/I2S_WS | hai chiều |
| 11 | SDIO_CMD | hai chiều | 12 | PCM_IN/I2S_SD_IN | ra |
| 13 | SDIO_DATA0 | hai chiều | 14 | PCM_OUT/I2S_SD_OUT | vào |
| 15 | SDIO_DATA1 | hai chiều | 16 | LED2# | ra, open drain |
| 17 | SDIO_DATA2 | hai chiều | 18 | GND | nguồn |
| 19 | SDIO_DATA3 | hai chiều | 20 | UART_WAKE# | ra |
| 21 | SDIO_WAKE# | ra | 22 | UART_RXD | ra |
| 23 | SDIO_RESET# | vào | 24 | *khóa* |  |
| 25 | *khóa* |  | 26 | *khóa* |  |
| 27 | *khóa* |  | 28 | *khóa* |  |
| 29 | *khóa* |  | 30 | *khóa* |  |
| 31 | *khóa* |  | 32 | UART_TXD | vào |
| 33 | GND | nguồn | 34 | UART_CTS | ra |
| 35 | PETp0 | vào | 36 | UART_RTS | vào |
| 37 | PETn0 | vào | 38 | VENDOR_DEFINED | thụ động |
| 39 | GND | nguồn | 40 | VENDOR_DEFINED | thụ động |
| 41 | PERp0 | ra | 42 | VENDOR_DEFINED | thụ động |
| 43 | PERn0 | ra | 44 | COEX3 | hai chiều |
| 45 | GND | nguồn | 46 | COEX2/COEX_RXD | hai chiều |
| 47 | REFCLKp0 | vào | 48 | COEX1/COEX_TXD | hai chiều |
| 49 | REFCLKn0 | vào | 50 | SUSCLK | vào |
| 51 | GND | nguồn | 52 | PERST0# | vào |
| 53 | CLKREQ0# | hai chiều | 54 | W_DISABLE2# | vào |
| 55 | PEWAKE0# | hai chiều | 56 | W_DISABLE1# | vào |
| 57 | GND | nguồn | 58 | I2C_DATA | hai chiều |
| 59 | RESERVED/PETp1 | vào | 60 | I2C_CLK | vào |
| 61 | RESERVED/PETn1 | vào | 62 | ALERT# | ra, open drain |
| 63 | GND | nguồn | 64 | RESERVED | thụ động |
| 65 | RESERVED/PERp1 | ra | 66 | UIM_SWP/PERST1# | hai chiều |
| 67 | RESERVED/PERn1 | ra | 68 | UIM_POWER_SNK/CLKREQ1# | hai chiều |
| 69 | GND | nguồn | 70 | UIM_POWER_SRC/GPIO1/PEWAKE1# | hai chiều |
| 71 | RESERVED/REFCLKp1 | vào | 72 | 3.3V | nguồn |
| 73 | RESERVED/REFCLKn1 | vào | 74 | 3.3V | nguồn |
| 75 | GND | nguồn |  | |  |

</details>

<details>
<summary><b>Key A</b>: Socket 1, card Wi-Fi, WiGig và DisplayPort. Chân 8 đến 15 là khóa.</summary>

| Chân | Tín hiệu | Chiều | Chân | Tín hiệu | Chiều |
|---:|---|---|---:|---|---|
| 1 | GND | nguồn | 2 | 3.3V | nguồn |
| 3 | USB_D+ | hai chiều | 4 | 3.3V | nguồn |
| 5 | USB_D- | hai chiều | 6 | LED1# | ra, open drain |
| 7 | GND | nguồn | 8 | *khóa* |  |
| 9 | *khóa* |  | 10 | *khóa* |  |
| 11 | *khóa* |  | 12 | *khóa* |  |
| 13 | *khóa* |  | 14 | *khóa* |  |
| 15 | *khóa* |  | 16 | LED2# | ra, open drain |
| 17 | MLDIR_SENSE | thụ động | 18 | GND | nguồn |
| 19 | DP_ML3n | hai chiều | 20 | DP_AUXn | hai chiều |
| 21 | DP_ML3p | hai chiều | 22 | DP_AUXp | hai chiều |
| 23 | GND | nguồn | 24 | GND | nguồn |
| 25 | DP_ML2n | hai chiều | 26 | DP_ML1n | hai chiều |
| 27 | DP_ML2p | hai chiều | 28 | DP_ML1p | hai chiều |
| 29 | GND | nguồn | 30 | GND | nguồn |
| 31 | DP_HPD | hai chiều | 32 | DP_ML0n | hai chiều |
| 33 | GND | nguồn | 34 | DP_ML0p | hai chiều |
| 35 | PETp0 | vào | 36 | GND | nguồn |
| 37 | PETn0 | vào | 38 | VENDOR_DEFINED | thụ động |
| 39 | GND | nguồn | 40 | VENDOR_DEFINED | thụ động |
| 41 | PERp0 | ra | 42 | VENDOR_DEFINED | thụ động |
| 43 | PERn0 | ra | 44 | COEX3 | hai chiều |
| 45 | GND | nguồn | 46 | COEX2 | hai chiều |
| 47 | REFCLKp0 | vào | 48 | COEX1 | hai chiều |
| 49 | REFCLKn0 | vào | 50 | SUSCLK | vào |
| 51 | GND | nguồn | 52 | PERST0# | vào |
| 53 | CLKREQ0# | hai chiều | 54 | W_DISABLE2# | vào |
| 55 | PEWAKE0# | hai chiều | 56 | W_DISABLE1# | vào |
| 57 | GND | nguồn | 58 | I2C_DATA | hai chiều |
| 59 | PETp1 | vào | 60 | I2C_CLK | vào |
| 61 | PETn1 | vào | 62 | ALERT# | ra, open drain |
| 63 | GND | nguồn | 64 | RESERVED | thụ động |
| 65 | PERp1 | ra | 66 | PERST1# | vào |
| 67 | PERn1 | ra | 68 | CLKREQ1# | hai chiều |
| 69 | GND | nguồn | 70 | PEWAKE1# | hai chiều |
| 71 | REFCLKp1 | vào | 72 | 3.3V | nguồn |
| 73 | REFCLKn1 | vào | 74 | 3.3V | nguồn |
| 75 | GND | nguồn |  | |  |

</details>

**Tên chân lấy từ đâu.** Theo bảng chân phía mạch chủ trong PCI Express M.2 Specification Rev 1.0 (bảng 44, 45, 47 và 48). Chức năng mà các bản sau gán thêm cho cùng một chân được ghi sau dấu gạch chéo. Ba chân SMBus 40, 42 và 44 của Key M còn để trống trong Rev 1.0, phần bổ sung lấy từ [congatec AN43](https://www.congatec.com/fileadmin/user_upload/Documents/Application_Notes/AN43_M.2_Pinout_Descriptions_and_Reference_Designs.pdf), dựa trên Rev 3.0 V1.2. Với Key A và E, Rev 1.0 ghi 3.3 V cho I2C và ALERT#, còn AN43 ghi 1.8 V cho Key E.

**PET và PER.** Tên được đặt theo phía mạch chủ: PET đi từ bộ phát của mạch chủ tới SSD, PER là chiều về. Vì vậy TX của mạch chủ nối PET, RX nối PER, không bắt chéo. Một số datasheet SSD đặt tên theo phía SSD và ghi PETp0 ở chân 43. Hãy đối chiếu theo số chân.

**Chiều.** Là chiều tín hiệu tại chân socket nhìn từ mạch chủ, cũng là kiểu chân điện của symbol.

**Điện trở kéo lên trên mạch chủ.** PEDET và CONFIG_0 đến CONFIG_3 được module nối GND hoặc để hở. CLKREQ#, PEWAKE#, LED1# và ALERT# là open drain. Mạch chủ muốn đọc chân nào thì phải có điện trở kéo lên cho chân đó.

**Chân N/C.** Để hở. Các bản spec mới hơn dùng vài chân trong số này của Key M cho chức năng tùy chọn, ví dụ PWRDIS ở chân 6, PLN# ở chân 8 và PLA_S3# ở chân 30.

`MP` không phải chân tiếp xúc: nó đại diện cho hai tai kim loại của socket và, trong footprint loại Slot, cả standoff. Nối nó xuống GND.

<a id="dimensions"></a>
# Kích thước và nguồn

Đơn vị mm. Gốc của mọi footprint loại top-mount là tâm land pattern, X sang phải, Y xuống dưới (theo KiCad). Chân 1 ở bên trái, SSD cắm vào từ phía +Y.

![Land pattern](images/land_patterns.svg)

| | Top mount H2.3 đến H6.7 | Top mount H8.5 | Loại đứng H5.5 | Mid mount |
|---|---|---|---|---|
| Tâm hàng lẻ, Y | -3.775 | -3.225 | -1.3125 | -4.00 |
| Tâm hàng chẵn, Y | +3.775 | +3.225 | +1.3125 | -1.36 |
| Pad tín hiệu | 0.30 x 1.55 | 0.30 x 1.55 | 0.30 x 1.375 | 0.30 x 1.50 |
| Lỗ chốt Ø1.10 / Ø1.60 | X ±10.00, Y +1.50 | X ±10.00, Y +1.50 | X ±10.00, Y 0 | X ±11.00, Y -2.45 |
| Tai kim loại 1.20 x 2.75 | X ±10.35, Y -3.00 | X ±10.35, Y -3.00 | X ±11.45, Y -0.55 | X ±11.385, Y +2.52 |
| Mép card khi cắm hết | Y -0.25 | Y -0.90 | cách mặt PCB 2.84 | Y +1.55 |
| Tâm standoff, SSD dài L | Y = L - 0.25 | Y = L - 0.90 | | |
| Bản vẽ | [1] hình 51, [2] đến [6] | [7], [8] | [9] | [1] hình 62 |

Bước chân 0.50. Chân lẻ n nằm tại X = -9.25 + 0.25 (n - 1), chân chẵn n tại X = -9.00 + 0.25 (n - 2).

| Khóa | Chân bị bỏ | Tâm khóa, X |
|---|---|---|
| A | 8 đến 15 | -6.625 |
| B | 12 đến 19 | -5.625 |
| E | 24 đến 31 | -2.625 |
| M | 59 đến 66 | +6.125 |

**Loại đứng, hai chỗ cố ý làm khác bản vẽ.** Bản vẽ chỉ chừa 0.05 mm giữa lỗ Ø1.60 và tai bên phải, 0.07 mm tới pad 75, ít hơn mức đa số xưởng PCB chấp nhận. Pad của tai được thu hẹp 0.20 và pad 75 ngắn đi 0.24, nhờ vậy còn 0.25 mm.

**Mid-mount.** Phần khoét PCB rộng 21.00, bắt đầu từ Y = -0.11. Hãy khoét rộng thêm cho SSD. Pad của hai tai cách mép khoét 0.285 mm, nhỏ hơn giới hạn mặc định 0.50 mm từ đồng tới mép board của KiCad.

**Cao độ card.** Spec tính 0.05 kem hàn dưới standoff: đáy card = standoff + 0.05. Bản vẽ nào chỉ ghi tâm card thì trừ 0.40 để ra đáy card.

<a id="h58"></a>
**H5.8.** Bản vẽ [2] không ghi cao độ card. Giới hạn đáy khe 4.14 cho thấy khoảng 4.10, còn model 3D của hãng có khe nằm giữa một card ở 3.96. Bộ này dùng 4.05, khớp với standoff 4.0 mm có bán sẵn.

**Linh kiện dưới SSD.** Lấy đáy card trừ 1.35 (linh kiện cao nhất được phép ở mặt dưới SSD loại D2 hoặc D3) rồi trừ 0.30 dự phòng, làm tròn xuống. Với SSD loại D5 thì trừ thêm 0.15. H2.8 cũng nhận SSD loại D4, có linh kiện mặt dưới thấp hơn 0.70.

**Standoff.** Theo [1] hình 72, 73 và lỗ trong [3]: thân Ø5.50, chốt Ø4.00 x 0.65, lỗ Ø4.20, pad Ø6.50, gờ Ø3.00 x 0.65. Spec không khuyên dùng loại có gờ cho socket chỉ nhận SSD một mặt.

**Mã linh kiện.** Trong mã Amphenol, chữ cái sau chiều cao là loại khóa, hai số tiếp theo là lớp mạ, ví dụ MDT580M01001. H2.3 và loại mid-mount chỉ theo spec, chưa so với bản vẽ của mã nào. Với mã không có trong danh sách, hãy so bản vẽ của nó với bảng trên trước: socket cùng chiều cao của hãng khác có thể khác pad.

**Model SSD.** Viền card theo [1] hình 15 đến 19: rộng 22.00, dày 0.80, lưỡi cắm 19.85, vai ở 4.00, khuyết khóa 1.20 x 3.50, khuyết tròn Ø3.50 ở đuôi. Linh kiện nằm sau mốc 4.00 ở mặt trên và 5.20 ở mặt dưới, cao dưới 1.35, tức loại S2 (một mặt) và D2 (hai mặt). Cách bố trí linh kiện là mẫu chung hợp lý, không sao chép sản phẩm nào.

**Ốc.** Ốc đầu dẹt (wafer head) theo [1] mục 2.5.5: phương án 1 (M3, hình 75) đi với standoff phẳng, phương án 3 (M2, hình 77) đi với standoff có gờ. Đầu ốc vẽ ở kích thước tối đa Ø5.00 x 1.20, thân dài 2.00 (M3) hoặc 2.50 (M2) như số in trong hai hình. Phần chữ của [1] ghi 2 mm là đủ cho mọi standoff và để người thiết kế tự chọn, nên hãy chọn ốc theo standoff bạn mua. Ren không được vẽ, rãnh chữ thập chỉ để minh họa.

![Model SSD](images/ssd_models.png)

**Chưa có:** khóa C, D, F đến L (dự phòng), card WWAN rộng 30 mm, SSD rộng 25 mm (2580, 25110), tản nhiệt, và các socket có land pattern riêng.

<a id="sources"></a>
**Tài liệu nguồn**

1. PCI-SIG, PCI Express M.2 Specification, rev 1.0: hình 15 đến 19, 51, 58 đến 62, 70 đến 73 và bảng 14
2. Amphenol MDTXXXXXX001, rev 4: <https://cdn.amphenol-cs.com/media/wysiwyg/files/drawing/mdtxxxxxx001.pdf>
3. Foxconn 317-0000-2149, rev F (AS0BC2x-S30Bx): <https://static.chipdip.ru/lib/623/DOC041623345.pdf>
4. Foxconn 317-0000-2385, rev B (AS0BC2x-S48Bx): <https://static.chipdip.ru/lib/623/DOC041623111.pdf>
5. Foxconn 317-0000-2909, rev A (2E0BC2x-S64BM): <https://atta.szlcsc.com/upload/public/pdf/source/20220525/A366049BD97B2CDE9A6B9F4795C65F1E.pdf>
6. Amphenol MDT670X0X412, rev 2: <https://cdn.amphenol-cs.com/media/wysiwyg/files/drawing/mdt670x0x412.pdf>
7. Foxconn 317-AS00-2192, rev A (AS0BC2x-S85Bx): <https://atta.szlcsc.com/upload/public/pdf/source/20260811/2379DB3DFF4ACD42783D7ED3147E29D4.pdf>
8. Foxconn 317-0000-2665, rev B (2E0BC2x-S85BB): <https://atta.szlcsc.com/upload/public/pdf/source/20260401/20A78F5B2A59E5E945F3546CDAADF1B9.pdf>
9. Amphenol MDT400X0X001VT, rev 7: <https://cdn.amphenol-cs.com/media/wysiwyg/files/drawing/mdt400m0x001vt.pdf>

<a id="tested"></a>
# Đã kiểm tra

- Symbol: 268 chân của bốn khóa A, B, E, M đã được so với bảng chân trong spec M.2 và với symbol có sẵn của KiCad. Cả 164 symbol có gắn footprint đều khớp chân với pad từng cái một.
- KiCad 10.0.6, đi từ schematic sang PCB: Compute Module 4 nối với slot Key M 2280 qua ERC ở mọi net PCIe, nối chéo TX/RX thì bị báo, và mọi pad đều nhận đúng net.
- KiCad 10.0.6 và 7.0.11: cả 214 footprint nạp được và qua DRC với luật mặc định, kể cả khi có standoff. Cả hai bản đều tìm được model 3D mà không cần biến đường dẫn.
- KiCad 10.0.6: đặt thử một linh kiện dưới từng viền trong 155 viền SSD, lần nào DRC cũng báo. Cửa sổ 3D và file STEP xuất ra có đủ model, đúng vị trí.
- Model STEP: socket, card, standoff và ốc không cắt vào nhau ở mọi chiều cao và loại khóa, mọi chân tiếp xúc đều chạm đúng chân vàng. Cả 95 bộ đã được so với linh kiện rời: đủ khối, đúng màu, đúng vị trí. Trong sáu slot xuất từ KiCad, lỗ trên PCB, standoff và khuyết tròn của SSD trùng trục với nhau.
- H4.2 và H5.8: cao độ card còn được đối chiếu với model 3D gốc của Amphenol cho hai loại socket này (không kèm trong repo). Card khớp với khe của chúng, sai lệch không quá 0.03 mm, và tiếp xúc đủ 67 chân.

**Chưa kiểm tra: mạch thật.** Trước khi đặt mạch, hãy đối chiếu footprint với datasheet của đúng mã socket bạn mua, hoặc in tỉ lệ 1:1 để ướm thử.

# Giấy phép

[MIT](LICENSE). Model là loại chung, không mang nhãn hiệu. Dự án không liên kết với PCI-SIG, KiCad, Amphenol, Foxconn hay hãng SSD nào. Mã linh kiện chỉ để tham khảo tương thích.
