# zengame-play

Repo host các bản prototype HTML5 chơi thử được, build bởi pipeline zengame (bản build dùng một lần để chọn game).

## Cấu trúc

`<yyyy-mm-dd>-<slug>/<game>/` - mỗi thư mục là một webapp TeaVM (`index.html` cùng asset).

URL: `https://teekay-bot.github.io/zengame-play/<run>/<game>/`

## Lưu ý

- Repo công khai và chỉ chứa output build, không có source.
- Để repo nhỏ, mỗi lần deploy thay thế các run cũ thay vì tích lũy lịch sử (chi tiết chốt ở M3).
- `.nojekyll` giữ GitHub Pages không chạy Jekyll (Jekyll bỏ file bắt đầu bằng `_`).
