# Ghép Tranh Cho Bé
Game ghép tranh offline (PWA), chạy trên PC, iPad, iPhone.

## Đẩy lên GitHub + bật GitHub Pages
```
git init && git add . && git commit -m "v1.0.0"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```
Repo > Settings > Pages > Branch `main` / root. Mở link trên iPhone/iPad > Chia sẻ > Thêm vào MH chính.

## Phát hành bản mới
Sửa `VER` trong index.html, `C` trong sw.js và `version.json` (cùng số), rồi push. Game sẽ báo popup cập nhật khi mở.

## Thêm tranh
Bỏ ảnh vào `art/`, thêm `{n:'Tên',s:'art/ten.jpg'}` vào mảng ART, và thêm đường dẫn vào `A` trong sw.js để chơi offline.
