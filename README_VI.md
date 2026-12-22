# RallyPilot Mobile 1.0 — OPPO A5 2025 / Android 15

Ứng dụng Android native viết lại từ logic nhận diện RallyPilot 2.7 Windows.
Không dùng ADB, LDPlayer, root, máy chủ, tài khoản ChatGPT hoặc máy tính khi chạy.
Yêu cầu Android 11 trở lên (API 30), tối ưu màn hình dọc tỉ lệ khoảng 20:9.
Đây là mã nguồn Android Studio có cấu hình build APK, chưa phải file APK đã biên dịch.

## Sau khi có APK

1. Cài APK do chính bạn build (hoặc người bạn tin cậy build từ mã nguồn này).
2. Mở RallyPilot Mobile. Cấp quyền thông báo cho nút Dừng.
3. Mở Cài đặt Trợ năng từ app, bật dịch vụ RallyPilot. Android 13+ có thể hạn chế
   quyền Trợ năng cho app cài ngoài cửa hàng. Nếu tin cậy nguồn, vào Thông tin ứng
   dụng > menu ba chấm > Cho phép chế độ cài đặt hạn chế (nếu có). Trợ năng có
   quyền đọc và thao tác màn hình; tắt quyền khi không sử dụng.
4. Chọn trò chơi Chiến Thú Hỗn Chiến / Clash of Critters đúng phiên bản đã cài.
   Mở game và vào Săn Vàng > Mê Cung Cát > chat Phe (ảnh mẫu là Phe Vàng).
5. Lần đầu chọn "Chỉ quan sát" để kiểm tra nhật ký nhận diện; trở lại app,
   dừng, bỏ chỉ quan sát, bấm Chạy Auto. App mở game; nếu game chưa ở đúng màn
   hình, hãy vào chat Phe. Không cần máy tính.
6. Không tắt màn hình, không khóa máy, không xoay ngang; dùng game toàn màn hình.
   OPPO có thể giới hạn ứng dụng chạy nền: trong quản lý pin ứng dụng, cho phép
   RallyPilot tiếp tục hoạt động nếu bạn thấy ColorOS ngắt dịch vụ.
7. Dừng bằng thông báo "Auto Rally đang hoạt động" hoặc nút Dừng trong app.
   Khi bật tự phục hồi, nếu game về launcher Android, app thử mở lại game tối đa
   3 lần. Vì Android không phân biệt bạn chủ động bấm Home và game bị văng, hãy
   dừng trước khi ra Home. Nếu sang app khác, tool dừng, không thao tác app đó.

## Chức năng

- Nhận diện bằng ảnh màn hình qua AccessibilityService.takeScreenshot; không ghi
  video. Không có quyền INTERNET, không gửi ảnh hoặc chat lên mạng, chỉ dùng ảnh
  trong RAM, không lưu ảnh. Các mẫu là mô tả đặc trưng xám, không kèm ảnh game.
- Bấm nút xanh đã nhận diện chính xác; bỏ nút xám. Quét từng lời mời theo người
  gửi + mục tiêu; những người gửi khác nhau dù cùng mục tiêu vẫn được kiểm tra.
- Giới hạn 2 hoặc 3 lượt bấm lại cho từng lời mời trong một phạm vi (chat/danh sách)
  theo bộ nhớ 6 phút. Nút xác nhận tham gia trong trang chi tiết có tối đa một lần
  thử lại. Không coi "đã đầy" là tham gia thành công.
- Xác nhận lỗi không thể tấn công, kết quả Rally, báo cáo trận đấu, quay lại chat.
- Nút bấm 65 ms. Ảnh tiếp theo thường cách tối thiểu vài trăm mili giây do giới
  hạn của Android. Vuốt chậm 900 ms, đợi ít nhất 3 ảnh ổn định trước khi quét.
- Chat tùy chọn: mặc định tắt; chỉ sau khi đối chiếu được trạng thái đang chờ
  hoặc đã tham gia, chèn văn bản đã đặt bằng ACTION_SET_TEXT (tương đương paste)
  và nhấn OK nếu tìm thấy đúng ô nhập + nút OK của game. Không tự chat nếu không
  xác minh được. Nếu game dùng bàn phím/ô nhập không cho Trợ năng đọc, tool dừng
  an toàn; phiên bản này chưa được xác minh trên thiết bị thực.
- Tự mở lại game khi nhận diện launcher Android, và chạm Săn Vàng khi nhận diện
  đúng màn hình chính game. Nếu game mở màn khác hoặc có popup chưa học, sẽ chờ
  nhận diện tối đa 90 giây rồi dừng; không chạm dò. Nếu có màn trung gian riêng
  trước Mê Cung Cát, cần ảnh màn hình đó để bổ sung bộ nhận diện.
- Giới hạn: không chạy game khi màn hình tắt hoặc khi game nằm nền; không tự
  bật màn hình hay mở khóa. Mẫu hiện có được tạo từ ảnh game trước đây, chưa có
  ảnh chụp trực tiếp trên OPPO A5 2025. Game cập nhật/đổi ngôn ngữ có thể làm sai
  bố cục; dùng Chỉ quan sát trước. Tuân thủ điều khoản game khi dùng auto.

## Đóng APK (một lần)

### Cách A: Android Studio (Windows/macOS/Linux)

- Cài Android Studio bản hỗ trợ Android Gradle Plugin 8.7.3.
- Giải nén ZIP, mở thư mục gốc chứa settings.gradle. Cài Android SDK 35 và
  chọn Gradle JDK 17 (Gradle 8.9). Đồng bộ dự án; cần Internet để tải công cụ.
- Build > Build App Bundle(s) / APK(s) > Build APK(s).
- APK debug ở app/build/outputs/apk/debug/app-debug.apk. Chuyển APK qua điện
  thoại và cài. Không cần máy tính khi chạy auto.
- Hoặc dùng Gradle 8.9 đã cài và SDK 35:
  gradle --no-daemon :app:assembleDebug
- APK debug do Gradle tự ký. Chọn release/signing nếu muốn tạo bản phân phối
  lâu dài, không chia sẻ keystore. Không dùng app debug không rõ nguồn gốc.

### Cách B: Build trên GitHub Actions, không cài Android SDK trên máy cá nhân

- Tạo repository GitHub **private**, đưa toàn bộ các file đã giải nén vào gốc
  repo, bao gồm thư mục ẩn .github/workflows/build.yml.
- Trong tab Actions chọn "Build RallyPilot APK", Run workflow. Push lên nhánh
  main cũng tự build. GitHub tải JDK, Android SDK và Gradle trên máy chủ.
- Khi job thành công, mở Artifacts > RallyPilot_Mobile_1.0; tải ZIP artifact,
  giải nén để lấy RallyPilot_Mobile_1.0.apk và cài.
- Workflow là cấu hình sẵn, chưa được thực thi trong môi trường hiện tại; build
  có thể cần chỉnh nếu SDK/runner đổi. Chỉ upload mã nguồn nếu bạn đồng ý.

## Kiểm thử

TEST_REPORT.txt ghi những gì đã thử. tests/VisionTest.java và EngineTest.java
có thể chạy bằng JDK mà không cần Android SDK; cần ảnh mẫu của chính bạn đã
chuẩn hóa 375x812 PNG, đặt tên như danh sách trong EngineTest. Các ảnh gốc không
được đóng vào ZIP. Không có tuyên bố rằng APK đã được biên dịch hoặc đã chạy
trên OPPO thực tế.
