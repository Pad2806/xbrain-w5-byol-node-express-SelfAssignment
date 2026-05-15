# Ghi chú triển khai Lambda

## Strategy đã chọn

Tôi chọn strategy sử dụng `serverless-http`.

## Lý do chọn

Tôi chọn `serverless-http` vì đây là cách đơn giản và thay đổi ít code nhất để chuyển Express application hiện tại sang chạy trên AWS Lambda.

Với strategy này:

- File `app.js` được giữ nguyên.
- Không cần rewrite route hay middleware.
- Logic Lambda được tách riêng trong `lambda.js`.
- Có thể tiếp tục chạy local bằng `npm start` như Express app bình thường.

Các thay đổi chính:

- Thêm dependency `serverless-http`.
- Tạo file `lambda.js` làm Lambda entrypoint.
- Cập nhật `template.yaml` để `Handler` trỏ tới `lambda.handler`.

## Các file đã thay đổi


### Thêm file `lambda.js`

```js
const serverless = require('serverless-http');
const app = require('./app');

module.exports.handler = serverless(app);
```

##API=https://7exc1p9qc8.execute-api.us-west-2.amazonaws.com 

![alt text](image.png)

## Kết quả smoke test

GET `/`

```json
{"ok":true,"runtime":"express","message":"hello from your existing app"}
```

GET `/api/hello/Lan`

```json
{"greeting":"Hello, Lan!","timestamp":"2026-05-15T13:11:05.776Z"}
```

POST `/api/echo`

```json
{
  "echo": {
    "hi": "there"
  }
}
```

## Cold start

Init Duration: 289.81 ms