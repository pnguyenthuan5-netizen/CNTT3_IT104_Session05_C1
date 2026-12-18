# Báo cáo kiểm tra phông chữ (N4)

Đo thực tế trên trình duyệt Chrome (bật **Disable cache**, kiểm tra qua Network lọc `Font` và Elements → Computed → Rendered Fonts).

## 1. Số tệp phông tải về (DevTools → Network → lọc `Font`, bật `Disable cache`)

### Trang `index.html`
- **Số tệp phông tải về:** `5`
- **Tên các tệp phông:**
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2` (Literata)
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2` (Literata)
  - `wlpwgwvFAVdoq2_v9KQU4Wc.woff2` (Lexend)
  - `wlpwgwvFAVdoq2_v-6QU.woff2` (Lexend)
  - `wlpwgwvFAVdoq2_v9aQU4Wc.woff2` (Lexend)

### Trang `dat-lich.html`
- **Số tệp phông tải về:** `6`
- **Tên các tệp phông:**
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2` (Literata)
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2` (Literata)
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTFCW.woff2` (Literata)
  - `wlpwgwvFAVdoq2_v9KQU4Wc.woff2` (Lexend)
  - `wlpwgwvFAVdoq2_v-6QU.woff2` (Lexend)
  - `wlpwgwvFAVdoq2_v9aQU4Wc.woff2` (Lexend)

## 2. Rendered Fonts (DevTools → Elements → Computed → Rendered Fonts)

| Phần tử | Trang | Rendered Fonts đo được | Nguồn |
|---|---|---|---|
| `h1` ("Tiệm may áo dài Lụa Mây") | `index.html` | `Literata` | Network resource (`Literata-Bold`) |
| `h1` ("Đặt lịch đo áo dài") | `dat-lich.html` | `Literata` | Network resource (`Literata-Bold`) |
| Liên kết "Đặt lịch đo" (`nav a`) | `index.html` | `Lexend` | Network resource (`Lexend-Medium`) |
| Ô "Kiểu áo" (`th`) | `index.html` | `Lexend` | Network resource (`Lexend-Medium`) |
| Nhãn "Họ tên" (`label`) | `dat-lich.html` | `Lexend` | Network resource (`Lexend-Medium`) |
| Ô nhập "Họ tên" (`input#ho-ten`) | `dat-lich.html` | `Arial` | Local file |

### Giải thích vì sao ô nhập "Họ tên" (`input`) khác phông với nhãn (`label`)
- Nhãn (`label`) kế thừa thuộc tính `font-family: 'Lexend', Arial, sans-serif;` từ `body`, nên trình duyệt hiển thị bằng phông **Lexend** (Network resource).
- Các phần tử điều khiển biểu mẫu như `input`, `select`, `textarea` và `button` mặc định **không tự kế thừa `font-family` từ `body`** (do user-agent stylesheet của trình duyệt gán riêng phông hệ thống mặc định cho chúng — trên Chrome/Windows là **Arial**), trừ khi CSS khai báo rõ `font-family: inherit;` cho các thẻ này.
