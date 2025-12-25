# Hướng Dẫn Setup và Tóm Tắt Các Thao Tác Đã Thực Hiện

Đây là tài liệu ghi lại các bước đã được thực hiện để tạo ra cấu trúc thư mục `Muti-bot-syns`, nhằm hợp nhất hai codebase `Azuris_refactor_code_base` và `Fuge_refactor_code_base`.

## Mục Tiêu

Hợp nhất code logic vào một nơi duy nhất (`common_src`) để dễ dàng bảo trì và cập nhật, trong khi vẫn cho phép mỗi bot (`azuris` và `fuge`) chạy như một instance riêng biệt với cấu hình và "tính cách" độc lập.

## Các Thao Tác Đã Thực Hiện

1.  **Tạo Cấu Trúc Thư Mục Gốc:**
    *   Một thư mục chính tên là `Muti-bot-syns` đã được tạo.
    *   Bên trong, các thư mục con sau được thiết lập:
        *   `common_src`: Để chứa toàn bộ code Python dùng chung cho cả hai bot.
        *   `instances`: Để chứa các file cấu hình riêng biệt cho mỗi bot.
        *   `instances/azuris`: Thư mục dành riêng cho bot Azuris.
        *   `instances/fuge`: Thư mục dành riêng cho bot Fuge.

2.  **Sao Chép Mã Nguồn Dùng Chung:**
    *   Toàn bộ mã nguồn từ `Azuris_refactor_code_base/src` đã được sao chép vào thư mục `Muti-bot-syns/common_src`. Vì code của Fuge và Azuris giống hệt nhau, chúng ta chỉ cần lấy từ một nguồn.

3.  **Tách Biệt Các File Cấu Hình Riêng:**
    *   **Đối với Azuris:**
        *   File `.env` từ `Azuris_refactor_code_base` được sao chép vào `Muti-bot-syns/instances/azuris/`.
        *   Thư mục `instructions` (chứa "tính cách" của bot) được tạo bên trong `Muti-bot-syns/instances/azuris/`.
    *   **Đối với Fuge:**
        *   File `.env` từ `Fuge_refactor_code_base` được sao chép vào `Muti-bot-syns/instances/fuge/`.
        *   Thư mục `instructions` được tạo bên trong `Muti-bot-syns/instances/fuge/`.

4.  **Tạo Script Khởi Chạy (Launcher):**
    *   Một file `run.py` tùy chỉnh đã được tạo trong mỗi thư mục instance (`azuris` và `fuge`).
    *   **Nhiệm vụ của `run.py`:**
        1.  Thêm thư mục `common_src` vào `sys.path` của Python, cho phép import các module dùng chung.
        2.  **Thay đổi thư mục làm việc hiện tại (`os.chdir`)** về chính thư mục của instance đó. Điều này rất quan trọng để bot có thể đọc đúng file `.env` và tạo các file log, database tại đúng vị trí của nó.
        3.  Gọi và chạy logic bot từ `common_src`.

5.  **Hợp Nhất File Dependencies và .gitignore:**
    *   Một file `requirements.txt` chung đã được tạo tại thư mục gốc `Muti-bot-syns/`.
    *   Một file `.gitignore` chung cũng đã được tạo để bỏ qua các file không cần thiết.

## Hướng Dẫn Sử Dụng

1.  **Cài đặt các thư viện cần thiết:**
    Mở terminal tại thư mục `Muti-bot-syns` và chạy lệnh:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Để chạy bot Azuris:**
    ```bash
    cd Muti-bot-syns/instances/azuris
    python run.py
    ```

3.  **Để chạy bot Fuge:**
    ```bash
    cd Muti-bot-syns/instances/fuge
    python run.py
    ```

Với cấu trúc này, khi bạn cần cập nhật logic hoặc sửa lỗi cho bot, bạn chỉ cần chỉnh sửa các file trong `Muti-bot-syns/common_src`, và cả hai bot sẽ tự động được áp dụng thay đổi sau khi khởi động lại.
