# zengame-play

Repo host các bản prototype HTML5 chơi thử được, build bởi pipeline zengame (bản build dùng một lần để chọn game).

## Cấu trúc

`<yyyy-mm-dd>-<slug>/<game>/` - mỗi thư mục là một webapp TeaVM (`index.html` cùng asset).

URL: `https://teekay-bot.github.io/zengame-play/<run>/<game>/`

## Lưu ý

- Repo công khai và chỉ chứa output build, không có source.
- Mỗi lần publish là một commit thường, không force-push. Một run 10 prototype khoảng 25 MB nên khoảng 40 run mới chạm giới hạn ~1 GB của Pages; khi gần tới, xoá các thư mục run cũ (`publish_web.py` cảnh báo khi vượt 500 MB).
- `.gitattributes` có `* -text` để git không đổi line ending, Pages phục vụ output build đúng từng byte (`proto.json` giữ sha256/size của từng file, `smoke_web.py` kiểm tra).
- Các thư mục chỉ được ghi bởi `skills/ref2libgdx/scripts/publish_web.py` (repo zengame-pipeline), script này cũng sinh lại `index.html` gốc; không sửa tay.
- `.nojekyll` giữ GitHub Pages không chạy Jekyll (Jekyll bỏ file bắt đầu bằng `_`).
