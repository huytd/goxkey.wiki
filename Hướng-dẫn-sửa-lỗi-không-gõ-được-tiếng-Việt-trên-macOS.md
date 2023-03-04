Trên macOS, hầu hết các bộ gõ sẽ hoạt động theo cơ chế "lắng nghe" (listen) các sự kiện phím được nhấn, nhận diện xem có phải user đang muốn gõ tiếng Việt không, và can thiệp vào các sự kiện đó để gửi phím tiếng Việt mà user mong muốn. Cách hoạt động này dễ xảy ra nhiều trường hợp lỗi khiến cho chúng ta không gõ được tiếng Việt.

## Trường hợp lỗi do chưa cấp quyền Accessibility

Đứng ở góc độ hệ điều hành, thì mấy cái app kiểu này hoạt động không khác gì mấy con key logger :joy: cho nên cần được người dùng tự tay cấp quyền Accessibility.

<img width="461" alt="image" src="https://user-images.githubusercontent.com/613943/222930115-2d088814-39c8-4a3c-a3fd-a70c85f9bf34.png">

Trong một số trường hợp, ví dụ như sau khi update phiên bản mới, mà cụ thể là cập nhật file `Gõ Key.app` trong thư mục `/Applications`, hoặc lúc mới cài đặt GõKey lần đầu, thì sẽ xảy ra hiện tượng bộ gõ không hoạt động, không bắt được phím tắt. Chúng ta cần cấp lại quyền Accessibility cho `Gõ Key.app`. Các bạn có thể làm theo các bước sau đây.

**Bước 0:** Đầu tiên, bạn cần thoát app GõKey nếu nó đang chạy, bằng tổ hợp phím <kbd>⌘ Cmd</kbd> <kbd>Q</kbd>

**Bước 1:** Mở **System Preferences** -> **Security & Privacy** -> Chọn mục **Accessibility**, click vào biểu tượng hình chiếc khoá để mở khoá.

![image](https://user-images.githubusercontent.com/613943/219125049-1efae5d5-2bff-4799-a0d6-9768438ba085.png)

**Bước 2:** Nếu đã có `Gõ Key.app` ở trong danh sách các app được cấp quyền, thì chúng ta phải remove nó ra, bằng cách chọn app rồi nhấn nút dấu trừ như trên hình.

![image](https://user-images.githubusercontent.com/613943/219125422-5e0cd113-f580-40fc-89da-5dc93ea57933.png)

**Bước 3:** Gỡ ra xong thì giờ chúng ta add vô lại :)) đây là thao tác bắt buộc để cấp lại quyền Accessibility cho bất kì phiên bản mới của mọi app, không riêng gì GõKey.

![image](https://user-images.githubusercontent.com/613943/219125696-1a110d01-1553-4b26-a760-93420c86be70.png)

![image](https://user-images.githubusercontent.com/613943/219125987-b7ca5a0a-7601-46d1-a7a5-fb225d7d7fe8.png)

Bây giờ bạn có thể mở lại app GõKey và sử dụng bình thường.

## Trường hợp lỗi do Secure Keyboard Input được bật 

Trong trường hợp chúng ta đã cấp quyền Accessibility nhưng vẫn không gõ được tiếng Việt, thì nhiều khả năng là do Secure Keyboard Input mode đang được kích hoạt. Đây là chế độ bảo mật của macOS, có nhiệm vụ ngăn chặn các ứng dụng đang chạy listen các sự kiện phím khi người dùng đang nhập nội dung nhạy cảm (ví dụ như password), tuy nhiên chức năng nhận diện nhiều khi không hoạt động chính xác, chi tiết có thể xem tại [Issue #9](https://github.com/huytd/goxkey/issues/9).

Để nhận biết khi nào Secure Keyboard Input đang bật, chúng ta có thể chạy lệnh sau trên terminal:

```
$ ioreg -l -w 0 | grep SecureInput   
```

Output sẽ có dạng như sau:

```
"IOConsoleUsers" = ({"kCGSSessionOnConsoleKey"=Yes,"kSCSecuritySessionID"=100005,"kCGSSessionSecureInputPID"=196, ...
```

- Nếu ứng dụng đang chặn keyboard input là một ứng dụng bình thường (ví dụ các password manager như 1Password, Bitwarden,...) thì chúng ta chỉ việc **tắt ứng dụng đó** đi là xong.
- Nếu ứng dụng đang chặn là `IOConsoleUsers`, thì rất có thể Secure Keyboard Input đã được kích hoạt từ lúc bạn vừa login vào máy (hoặc vừa mở khoá, sau khi đã khoá máy đi uống cà phê), cách giải quyết là **khoá máy và mở khoá lại** (có thể phải thực hiện một hoặc hai lần)