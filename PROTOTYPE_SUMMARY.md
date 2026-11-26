# TriRing Match — Prototype Summary & Design Documentation

Tài liệu tổng hợp thiết kế, hình học, kiến trúc kỹ thuật và hướng phát triển cho bản prototype game giải đố **Rotating-Rings Match** dựng bằng **Three.js** (đóng gói gọn trong 1 file duy nhất [index.html](file:///d:/Projects_UNITY/Prototype2/index.html)).

---

## 1. Tổng quan ý tưởng & Core Mechanic

- **Thể loại:** Casual / Hybrid-Casual Geometric Puzzle.
- **Bàn chơi cốt lõi:** Gồm các vòng tròn chứa các viên bi màu cách đều nhau, giao hoặc tiếp xúc với **vòng tròn vàng ở tâm** (Clear Zone).
- **Thao tác điều khiển:**
  - **Kéo 4 hướng (4-Direction Drag & Snap):** Kéo thẳng theo 4 hướng **lên / xuống / trái / phải** trên bất kỳ vòng tròn nào (vòng ngoài lẫn vòng tâm); bi trượt xoay theo thời gian thực và tự động **snap** về nấc góc gần nhất khi thả tay (hỗ trợ cả vuốt ngắn để xoay nhanh 1 nấc). Khi kéo từ giao điểm chung của nhiều vòng, hệ thống tự nhận diện vòng khớp với hướng kéo 4 chiều.
  - **Xoay nhanh từng nấc (Quick Tap/Click):** Click chuột trái (CW) hoặc chuột phải (CCW) vào vòng để xoay 1 nấc.
  - **Phím tắt:** `Z` (Undo), `R` (Restart Level).
- **Luật Clear & Điều kiện thắng:**
  - Khi **tất cả các vị trí trên một vòng vàng ở tâm đều có cùng màu**, toàn bộ các bi trên vòng tâm đó lập tức **clear** (nổ hiệu ứng hạt + shockwave), để lại các **slot trống** vẫn xoay được bình thường.
  - Trò chơi kết thúc (**Victory**) khi toàn bộ bi trên bàn chơi được clear sạch.

---

## 2. Danh sách 6 Map trong Prototype

Tất cả các map đều được tính toán hình học chính xác (giao điểm khớp tuyệt đối giữa các vòng) và đảm bảo tổng số bi chia hết cho số bi mỗi lượt clear:

| # | Tên Map | Cấu trúc vòng | Tổng bi & Màu | Luật Clear | Điểm nổi bật |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | **Tri-5** | 3 vòng lớn (5 điểm, $72^\circ$) + 1 vòng tâm (3 điểm, $120^\circ$) | 12 bi · 4 màu | **Match-3** ở tâm | Map chuẩn gốc; Level 1 có sẵn gợi ý clear ngay ở nước đầu. |
| 2 | **Tri-6** | 3 vòng lớn tiếp xúc (6 điểm, $60^\circ$) + 1 vòng tâm (3 điểm) | 15 bi · 5 màu | **Match-3** ở tâm | 3 vòng tiếp xúc hoàn hảo ($d = 2R$), thêm 1 màu tăng nhẹ độ khó. |
| 3 | **Twin Core** | 4 vòng lớn hình thoi (6 điểm) + **2 vòng vàng tâm** (3 điểm/tâm) | 18 bi · 6 màu (+1 hub trống giữa) | **Match-3** trên mỗi tâm | 2 vùng Clear song song, hỗ trợ **Double Clear**; hợp màn hình dọc. |
| 4 | **Quad-4** | 4 vòng lớn hình vuông (5 điểm, $72^\circ$) + 1 vòng tâm (4 điểm, $90^\circ$) | 16 bi · 4 màu | **Match-4** ở tâm | Nâng nhịp chơi lên gom đủ 4 bi cùng màu. |
| 5 | **Quad Flower** | 4 vòng cánh hoa tiếp xúc (3 điểm, $120^\circ$) + 1 vòng tâm (4 điểm) | 12 bi · 3 màu | **Match-4** ở tâm | Bố cục thoáng, dễ đọc, tốc độ giải nhanh. |
| 6 | **Hex Boss** | 6 vòng cánh hoa (3 điểm, $120^\circ$) + 1 vòng tâm lớn (6 điểm, $60^\circ$) | 18 bi · 3 màu | **Match-6** toàn vòng tâm | Map Boss hoành tráng: gom đủ 6 bi cùng màu bao quanh vòng tâm. |

### Công thức hình học tiêu biểu
- **Tri-5:** Với bán kính vòng lớn $R$, khoảng cách từ gốc tới tâm vòng lớn là $D = R\left(\cos 36^\circ + \frac{\sin 36^\circ}{\sqrt{3}}\right) \approx 1.1484R$, bán kính vòng tâm $r_c = \frac{2R\sin 36^\circ}{\sqrt{3}} \approx 0.6787R$.
- **Tri-6 & Twin Core:** Khoảng cách tâm các vòng kề nhau $= 2R$, bán kính vòng tâm $r_c = \frac{R}{\sqrt{3}} \approx 0.5774R$.
- **Quad-4:** $D = \sqrt{2}\,R\cos 9^\circ \approx 1.3968R$, bán kính vòng tâm $r_c = R(\cos 9^\circ - \sin 9^\circ) \approx 0.8313R$.
- **Quad Flower & Hex Boss:** Vòng cánh hoa tiếp xúc ngoài với vòng tâm ($D = r_c + R$), mỗi cánh hoa chia đều 3 điểm ($120^\circ$).

---

## 3. Kiến trúc kỹ thuật (Single-File Standalone)

Toàn bộ giao diện, CSS và logic Three.js đã được gộp vào **1 file HTML duy nhất**:
- [index.html](file:///d:/Projects_UNITY/Prototype2/index.html)
  - **Rendering:** Three.js `v0.170.0` qua ES Module `importmap` (CDN jsDelivr), `ACESFilmicToneMapping`, ánh sáng PBR phản chiếu bằng `RoomEnvironment` + `PMREMGenerator`.
  - **Tài nguyên thủ tục (Procedural Assets):** Không cần file ảnh hay file âm thanh ngoài — hào quang vòng tâm (`CanvasTexture`), hạt nổ clear (`THREE.Points`), vòng shockwave, và hiệu ứng âm thanh (tick, snap, clear chime, win chord, undo) đều được sinh trực tiếp bằng Canvas 2D & Web Audio API.
  - **Engine tách lớp rõ ràng bên trong `<script type="module">`:**
    1. `maps` — Khai báo và biên dịch topology 6 map (tự động gộp giao điểm dùng chung & tính bounding box cho camera).
    2. `puzzle` — Quản lý trạng thái bàn chơi, xoay vòng hoán vị, kiểm tra đa vùng clear, sinh level theo seed, và stack `Undo`.
    3. `audio` — Bộ tổng hợp âm thanh Web Audio.
    4. `main` — Dựng scene 3D động theo map, xử lý kéo/snap/tap, animation, VFX và HUD.

---

## 4. Cách chạy & chia sẻ

Vì chỉ còn duy nhất 1 file [index.html](file:///d:/Projects_UNITY/Prototype2/index.html) (dùng ES Module import Three.js từ CDN), chỉ cần phục vụ qua bất kỳ local HTTP server nào:

```powershell
# Chạy bằng Python trong thư mục d:\Projects_UNITY\Prototype2
python -m http.server 8080 --bind 127.0.0.1
```

Sau đó mở trình duyệt tại `http://127.0.0.1:8080` (tương thích cả Desktop lẫn Mobile touch).

---

## 5. Đánh giá thị trường & Hướng mở rộng tiếp theo

- **Tiềm năng thị trường:** Cơ chế xoay vòng giao nhau kết hợp **vòng tâm Match-Clear** tạo cảm giác thỏa mãn (càng giải bàn càng thoáng) và thân thiện với người chơi casual hơn nhiều so với *Hungarian Rings* cổ điển, đồng thời rất trực quan để làm Playable Ad / UA creative.
- **Các mechanic mở rộng đề xuất cho bản Full / Production:**
  1. **Color Sequence + Move Par:** Yêu cầu clear đúng thứ tự màu trong giới hạn nước đi (sinh level bằng phương pháp đi ngược từ trạng thái thắng).
  2. **One-way Ring & Coupled Gear Rings:** Vòng chỉ xoay 1 chiều hoặc 2 vòng ăn khớp xoay đồng thời.
  3. **Special Orbs:** Bi đóng băng (Frozen), bi đổi màu theo nhịp (Chameleon), bi cầu vồng (Wildcard).
  4. **Multi-Wave Queue:** Khi clear vòng tâm, 3 bi mới trồi lên từ hàng đợi để kéo dài ván chơi và gắn hệ thống Booster (Undo, Swap 2 bi, Magnet Clear).
