# Hướng dẫn Khóa Bảo mật `dailyworkplan` & Chuyển sang Repo Private Miễn phí

Ứng dụng đã được tích hợp màn hình **Đăng nhập Google (Firebase Authentication)** và quy tắc khóa chặt **Realtime Database** (`database.rules.json`).

## 1. Bật Google Sign-In & Khóa Realtime Database (BẮT BUỘC — làm ngay trong 3 phút)
1. Mở [Firebase Console](https://console.firebase.google.com/) → chọn dự án **`dailyworkplan-de669`**.
2. Vào **Authentication → Sign-in method** → bật **Google** → Lưu.
3. Vào **Authentication → Settings → Authorized domains**: thêm `dailyworkplan-de669.web.app` và `nguyenhoangninh.github.io` (nếu còn dùng tạm).
4. Mở trang web của bạn và bấm **Đăng nhập bằng Google** một lần → màn hình sẽ hiện **Mã UID** của bạn (hoặc vào **Authentication → Users** để copy UID).
5. Vào **Realtime Database → Data**: tạo node `allowedUsers` và thêm đúng UID của những người được phép dùng:
   ```json
   {
     "allowedUsers": {
       "<UID_CUA_BAN>": true
     }
   }
   ```
6. Vào **Realtime Database → Rules**: dán toàn bộ nội dung file `database.rules.json` và bấm **Publish**.
   - Kiểm tra ngay: mở `https://dailyworkplan-de669-default-rtdb.asia-southeast1.firebasedatabase.app/tasks.json` bằng tab ẩn danh → phải báo `{"error":"Permission denied"}` mới là đã khóa thành công!

## 2. Giới hạn API Key trên Google Cloud Console
1. Vào [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials) (dự án `dailyworkplan-de669`).
2. Chọn **Browser key (`AIzaSy...`)** → **Application restrictions → Websites**: chỉ cho phép `https://dailyworkplan-de669.web.app/*` và `https://dailyworkplan-de669.firebaseapp.com/*`.
3. Bấm **Save**.

## 3. Chuyển GitHub sang Private + Host miễn phí 0 đồng
- **Cách 1 (Firebase Hosting):** tạo Service Account key của `dailyworkplan-de669`, dán vào GitHub repo → *Settings → Secrets → Actions* tên `FIREBASE_SERVICE_ACCOUNT_DAILYWORKPLAN`, chạy workflow **Deploy Firebase Hosting**, kiểm tra link `https://dailyworkplan-de669.web.app` rồi chuyển repo sang **Private**.
- **Cách 2 (Cloudflare Pages):** kết nối repo Private trực tiếp trên Cloudflare Pages (miễn phí 100%, không cần Service Account), thêm domain `*.pages.dev` vào Authorized domains rồi chuyển repo sang **Private**.
