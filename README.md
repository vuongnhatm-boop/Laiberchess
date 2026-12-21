# Laiberchess

Web đấu cờ với Bot Laiberchess ở mức tối đa, không nhường, không nhận hòa, không đi lại — chơi tới cùng. Ván tự lưu trên thiết bị, chơi được trên điện thoại, máy tính bảng và máy tính.

## Chế độ bot

- **Nhanh**: bot nghĩ tối đa 3 giây mỗi nước.
- **Mạnh**: bot nghĩ tối đa 8 giây mỗi nước.
- **Max**: nghĩ sâu nhất, tối đa 30 giây ở thế cân bằng hoặc khó (mặc định). Nước rõ và khai cuộc quen vẫn đáp nhanh hơn.

## Deploy

Repo này nối với Vercel, project **laiberchess**: https://laiberchess.vercel.app

Mỗi lần cập nhật mã nguồn trên nhánh `main` của GitHub, Vercel tự deploy lại bản mới. Không cần lệnh build, thư mục gốc repo là thư mục xuất.

## Quản lí mã nguồn

Mã nguồn gồm `index.html`, `README.md` và thư mục `assets/` ở gốc repo. Cập nhật các file này trên GitHub là web tự cập nhật theo.
