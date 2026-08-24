# Hướng dẫn tạo game cơ bản với Pixi.js

Tài liệu này sẽ hướng dẫn bạn các bước cơ bản để tạo một game 2D đơn giản bằng thư viện Pixi.js, dựa trên cấu trúc của project "Save the Dog" mà chúng ta đã làm việc.

## Pixi.js là gì?

Pixi.js là một thư viện render 2D siêu nhanh cho web. Nó giúp bạn tạo ra các trải nghiệm tương tác, game và ứng dụng phong phú bằng cách sử dụng sức mạnh của WebGL, nhưng vẫn có thể hoạt động trên các trình duyệt cũ hơn không hỗ trợ WebGL.

---

### Bước 1: Chuẩn bị cấu trúc thư mục

Một project Pixi.js đơn giản thường có cấu trúc như sau:

```
/your-game-project
|-- index.html
|-- /js
|   |-- /libs
|   |   |-- pixi.js  (Thư viện Pixi.js)
|   |-- game.js      (Mã nguồn chính của game)
|-- /img
|   |-- player.png
|   |-- enemy.png
|   |-- (các hình ảnh khác)
```

1.  **Tạo file `index.html`:** Đây là file chính sẽ được mở trong trình duyệt.
2.  **Tạo thư mục `js`:** Chứa các file JavaScript.
3.  **Tải `pixi.js`:** Bạn có thể tải phiên bản mới nhất từ trang chủ của Pixi.js và đặt vào thư mục `js/libs`. Trong project này, chúng ta đã có sẵn file `pixi.js`.
4.  **Tạo thư mục `img`:** Chứa tất cả các tài sản hình ảnh của bạn.

---

### Bước 2: Thiết lập file `index.html`

File `index.html` của bạn cần phải nạp thư viện Pixi.js và file mã nguồn game của bạn.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>My Pixi.js Game</title>
    <style>
        body, html { margin: 0; padding: 0; background-color: #000; }
        canvas { display: block; margin: auto; }
    </style>
</head>
<body>
    <!-- Nạp thư viện Pixi.js -->
    <script type="text/javascript" src="js/libs/pixi.js"></script>
    
    <!-- Nạp file game của bạn -->
    <script type="text/javascript" src="js/game.js"></script>
</body>
</html>
```

---

### Bước 3: Viết mã game trong `game.js`

Đây là nơi logic chính của game được viết.

#### 1. Khởi tạo ứng dụng Pixi

Đầu tiên, bạn cần tạo một đối tượng `PIXI.Application`. Đối tượng này sẽ tự động tạo một thẻ `<canvas>` để vẽ game của bạn.

```javascript
// js/game.js

// Định nghĩa kích thước màn hình game
const WIDTH = 800;
const HEIGHT = 600;

// Tạo ứng dụng Pixi
const app = new PIXI.Application({
    width: WIDTH,
    height: HEIGHT,
    backgroundColor: 0x1099bb, // Màu nền (xanh dương)
    antialias: true // Bật khử răng cưa
});

// Thêm canvas vào trang web
document.body.appendChild(app.view);
```

#### 2. Thêm đối tượng vào game (Sprites)

Mọi thứ bạn thấy trong game đều được thêm vào một "sân khấu" (stage). Bạn có thể tạo các đối tượng đồ họa (Graphics) hoặc các hình ảnh (Sprites).

```javascript
// Tạo một sprite từ file ảnh
let player = PIXI.Sprite.from('img/player.png');

// Đặt vị trí cho sprite
player.x = app.screen.width / 2;
player.y = app.screen.height / 2;

// Đặt điểm neo ở giữa sprite để xoay và thay đổi kích thước từ tâm
player.anchor.set(0.5);

// Thêm sprite vào stage để nó được hiển thị
app.stage.addChild(player);
```

#### 3. Tạo vòng lặp game (Game Loop)

Vòng lặp game là một hàm được gọi liên tục mỗi khung hình. Đây là nơi bạn cập nhật trạng thái game, di chuyển nhân vật, kiểm tra va chạm, v.v.

Pixi.js cung cấp `app.ticker` để thực hiện việc này.

```javascript
// Lắng nghe sự kiện 'update' của ticker
app.ticker.add((delta) => {
    // delta là thời gian trôi qua giữa các khung hình, hữu ích cho chuyển động mượt mà
    
    // Ví dụ: xoay người chơi
    player.rotation += 0.1 * delta;
});
```

---

### Bước 4: Tích hợp tài nguyên RPG Maker MV (Nâng cao)

Trong project "Save the Dog", chúng ta đã sử dụng một số tài nguyên từ RPG Maker MV.

*   **Các file `rpg_*.js`:** Các file này cung cấp các lớp hữu ích như `ImageManager` (để quản lý và cache hình ảnh) và `Sprite_Animation` (để phát các hiệu ứng phức tạp).
*   **`data/Animations.json`:** Đây là file cơ sở dữ liệu chứa định nghĩa của tất cả các hiệu ứng trong game RPG Maker MV. Demo "Save the Dog" đọc file này để lấy dữ liệu hiệu ứng và phát nó bằng `Sprite_Animation`.

Để sử dụng chúng, bạn cần nạp các file `rpg_*.js` vào `index.html` và sau đó sử dụng các lớp tương ứng trong mã game của mình, tương tự như cách `save-the-dog.js` đã làm.

---

### Bước 5: Chạy game trên máy chủ cục bộ

Do chính sách bảo mật của trình duyệt (CORS), bạn không thể tải tài nguyên (như hình ảnh) nếu chỉ mở file `index.html` trực tiếp. Bạn cần chạy game thông qua một máy chủ web cục bộ.

Cách đơn giản nhất là sử dụng Python:

1.  Mở terminal hoặc command prompt trong thư mục gốc của project.
2.  Chạy lệnh sau:
    ```bash
    # Nếu bạn có Python 3
    py -m http.server 8000
    ```
3.  Mở trình duyệt và truy cập vào địa chỉ: `http://localhost:8000`.

Bây giờ bạn sẽ thấy game của mình đang chạy!