# GHN Logistics Service – FastAPI + Swagger UI

Demo tích hợp **GHN (Giao Hàng Nhanh) API** vào microservice Python:
1. Ước tính phí vận chuyển  2. Tạo đơn  3. Theo dõi vận đơn

## Cấu trúc
```
ghn-api-seminar/
├── app/
│   ├── main.py         # Các endpoint FastAPI (Swagger UI tự sinh)
│   ├── ghn_client.py   # Wrapper gọi GHN API (xử lý header, timeout, lỗi)
│   ├── schemas.py      # Pydantic models (validate request)
│   └── config.py       # Đọc cấu hình từ .env
├── GHN_API_Slides.pdf  # Slide seminar
├── run.py              # Khởi chạy server (uvicorn)
├── requirements.txt
└── .env.example        # File .env mẫu
```

## Bước 1 – Chuẩn bị môi trường
```bash
python -m venv venv
venv\Scripts\activate    # Windows   (Linux/Mac: source venv/bin/activate)
pip install -r requirements.txt
```

## Bước 2 – Lấy Token & ShopId của GHN (môi trường TEST)
1. Đăng ký tại https://5sao.ghn.dev/account (tài khoản dev, miễn phí).
2. Vào **Cài đặt → Thông tin cá nhân/API** để lấy **Token**.
3. Tạo cửa hàng (shop) → lấy **ShopId**.

## Bước 3 – Cấu hình `.env`
Repo chỉ kèm file mẫu `.env.example`; bạn tự sao chép nó thành `.env` rồi điền giá trị của mình.

**Sao chép file mẫu:**
```bash
# Windows / Linux / macOS
cp .env.example .env
```

**Mở `.env` và điền giá trị:**
```env
GHN_ENV=dev                    # dev = môi trường test, giá trị khác = môi trường thật
GHN_TOKEN=<token của bạn>
GHN_SHOP_ID=<shop id của bạn>
GHN_FROM_DISTRICT_ID=1454      # Quận/huyện lấy hàng (mặc định 1454)
GHN_FROM_WARD_CODE=21211       # Phường/xã lấy hàng (mặc định 21211)
```

> Địa chỉ lấy hàng (`GHN_FROM_*`) nên trùng với địa chỉ đã đăng ký cho shop, nếu không có thể bị lỗi khi tạo đơn.

## Bước 4 – Chạy server
```bash
python run.py
```
Mở **http://127.0.0.1:8000/docs** → Swagger UI.

## Bước 5 – Demo theo thứ tự trên Swagger UI
| # | Endpoint | Mục đích |
|---|----------|----------|
| 1 | `GET /master-data/provinces` → `GET /master-data/districts?province_id=` → `GET /master-data/wards?district_id=` | Lấy `district_id`, `ward_code` của người nhận |
| 2 | `POST /shipping/fee` | Ước tính phí vận chuyển |
| 3 | `POST /orders` | Tạo đơn → nhận `order_code` |
| 4 | `GET /orders/{order_code}/tracking` | Theo dõi trạng thái và lịch sử vận đơn |
| 5 | `POST /orders/{order_code}/cancel` | Huỷ đơn (nếu cần) |

> `district_id` và `ward_code` dùng trong các body bên dưới chỉ là ví dụ. Hãy lấy giá trị thật (khớp nhau) từ bước 1.

### Ví dụ body `POST /shipping/fee`
```json
{
  "to_district_id": 1442,
  "to_ward_code": "20314",
  "weight": 500,
  "length": 20,
  "width": 15,
  "height": 10,
  "insurance_value": 200000
}
```
Không cần gửi `service_type_id`: server tự chọn theo khối lượng (`weight` tính bằng gram).

| Khối lượng | Dịch vụ tự chọn |
|------------|-----------------|
| < 20.000 g (20 kg) | `service_type_id = 2` (hàng nhẹ) |
| ≥ 20.000 g | `service_type_id = 5` (hàng nặng, server tự thêm `items`) |

### Ví dụ body `POST /orders`
```json
{
  "to_name": "Nguyễn Văn A",
  "to_phone": "0987654321",
  "to_address": "72 Thành Thái, Phường 14, Quận 10, TP.HCM",
  "to_ward_code": "20308",
  "to_district_id": 1444,
  "cod_amount": 0,
  "weight": 500,
  "payment_type_id": 2,
  "required_note": "KHONGCHOXEMHANG",
  "content": "Quần áo"
}
```
- Thay `to_district_id` và `to_ward_code` bằng cặp mã thật (khớp địa chỉ) lấy từ master-data.
- `payment_type_id`: `1` = Shop trả phí, `2` = Người nhận trả phí.
- `required_note`: `CHOTHUHANG` | `CHOXEMHANGKHONGTHU` | `KHONGCHOXEMHANG`.
- Nếu không gửi `items`, server tự tạo 1 mục từ `content` và `weight`.
- Response chứa `order_code` → dùng cho tracking và huỷ đơn.

### Định dạng lỗi
Mọi lỗi từ GHN hoặc lỗi kết nối đều được trả về thống nhất:
```json
{ "error": "<thông báo lỗi>", "ghn_code": 400 }
```

## Lỗi thường gặp
| Lỗi | Nguyên nhân / cách xử lý |
|-----|--------------------------|
| "Chưa cấu hình GHN_TOKEN trong file .env" | Chưa điền `GHN_TOKEN` hoặc chưa tạo file `.env` |
| 401 / "Token is invalid" | Sai Token hoặc dùng token dev cho môi trường thật (kiểm tra `GHN_ENV`) |
| "ShopId not found" | Chưa điền `GHN_SHOP_ID` hoặc điền sai |
| "route not found service" | Tuyến lấy–giao không được hỗ trợ → kiểm tra `from/to district` và `ward_code` |
| Sai `ward_code` | `ward_code` là **chuỗi**, phải lấy từ master-data và thuộc đúng `district_id` |
| 503 "Không kết nối được GHN" | Mất mạng hoặc GHN không phản hồi trong 15 giây |
| 404 "Không tìm thấy đơn hàng" | `order_code` sai hoặc không thuộc shop này |
