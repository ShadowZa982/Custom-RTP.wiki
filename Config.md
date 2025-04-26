Tệp cấu hình chính, các tính năng tuỳ chỉnh và cấu hình các tham số rtp.

# Tóm tắt
- Ngôn ngữ tệp tin
- Cài đặt
- Mặc định
- Thế giới tuỳ chỉnh
- Gui chỉnh sửa

### Ngôn ngữ hệ thống
> Thiết lập ngôn ngữ, có thể truy cập tại tệp messages

### Cài đặt
Cài đặt plugin cơ bản có thể được vô hiệu hóa/thay đổi

- **Sự tôn trọng**  <br>
   Bật Plugin hooks để không cho phép người chơi dịch chuyển ngẫu nhiên đến các vùng đã xác định.
Xem các plugin nào được hỗ trợ [tại đây](https://github.com/SuperRonanCraft/BetterRTP/tree/master/src/main/resources/config)

- **Số lần thử tối đa**<br>
   Số lần thử tối đa để tìm vị trí an toàn trước khi bỏ cuộc.
Có thể gây ra sự cố về hiệu suất nếu đặt trên 100!
Không thể tìm thấy vị trí hầu hết thời gian? Hãy thử tăng khu vực tìm kiếm và/hoặc đảm bảo có nhiều đất xung quanh khu vực tìm kiếm!

- Thời gian hồi chiêu
Khoảng thời gian (tính bằng giây) mà người không có quyền 'betterrtp.bypass.cooldown' phải đợi trước khi rtp tiếp.
PerWorldThiết lập này cho phép mỗi thế giới có thời gian hồi chiêu và người chơi có thể rtp ngay lập tức sau khi rtp vào thế giới khác, thay vì phải đợi thời gian hồi chiêu gần đây nhất.
    <pre>Cooldown:
      Enabled: true
      LockAfter: 0 #Lock the player in infinite cooldown after X rtp's
      Time: 60 #In seconds
      PerWorld: false #Cooldowns handled only for each world? If disabled, player cannot rtp in another world until cooldown has passed
</pre>
<div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0" data-copy-feedback="Copied!" data-tooltip-direction="w" value="    Cooldown:
      Enabled: true
      LockAfter: 0 #Lock the player in infinite cooldown after X rtp's
      Time: 60 #In seconds
      PerWorld: false #Cooldowns handled only for each world? If disabled, player cannot rtp in another world until cooldown has passed" tabindex="0" role="button" style="display: inherit;">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div>


