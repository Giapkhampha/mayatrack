# 🌱 MayaTrack

> Theo dõi hành trình 90 buổi học tối của con — ghi nhận, đo lường và ăn mừng từng bước trưởng thành.

## Tính năng

- 📊 Theo dõi tiến độ 13 tuần · 4 giai đoạn · 90 buổi
- ✏️ Ghi lại từng buổi học, đánh sao, ghi chú
- 🌟 Bản đồ kỹ năng & cột mốc phát triển
- 🏆 Huy hiệu thành tích tự động mở khoá
- 📅 Lịch học trực quan 90 ngày
- 📓 Nhật ký kỷ niệm
- ☁️ Đăng nhập & lưu trữ đám mây (Firebase)

## Deploy

Xem file [`HUONG_DAN_DEPLOY.md`](./HUONG_DAN_DEPLOY.md) để biết hướng dẫn chi tiết.

## Cấu trúc

```
mayatrack/
├── index.html          # Toàn bộ app (HTML + CSS + JS)
├── netlify.toml        # Config cho Netlify
├── vercel.json         # Config cho Vercel
├── README.md
└── HUONG_DAN_DEPLOY.md # Hướng dẫn deploy từng bước
```

## Công nghệ

- **Frontend:** Vanilla HTML/CSS/JS — không cần build, không cần npm
- **Auth + Database:** Firebase (Firestore + Authentication)
- **Hosting:** Netlify hoặc Vercel (miễn phí)
