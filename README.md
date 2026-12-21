# Laiberchess

Web đấu cờ với Bot Laiberchess ở mức tối đa, nghĩ 15 giây ở thế cân bằng, không nhường, không nhận hòa. Ván tự lưu trên thiết bị, chơi được trên điện thoại, máy tính bảng và máy tính.

## Deploy

Nối repo này với Cloudflare Pages:

1. Vào Cloudflare, mục **Workers & Pages**, chọn **Create**, chọn **Pages**, chọn **Connect to Git**.
2. Chọn repo **Laiberchess**, nhánh chính `main`.
3. Không cần lệnh build, thư mục xuất để trống (gốc repo). Bấm **Save and Deploy**.

Mỗi lần cập nhật mã nguồn trên GitHub, Cloudflare Pages tự deploy lại bản mới.

## Quản lí mã nguồn

Mã nguồn gồm `index.html`, `README.md` và thư mục `assets/` ở gốc repo. Cập nhật các file này trên GitHub là web tự cập nhật theo.
