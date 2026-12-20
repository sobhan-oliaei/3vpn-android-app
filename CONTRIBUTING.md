# مشارکت در 3vpn

از مشارکت شما ممنونیم.

## شروع

1. مخزن را کلون کنید.
2. فایل‌های باینری (آیکون، فونت، عکس) به‌صورت base64 ذخیره شده‌اند؛ یک بار اجرا کنید:
   `bash scripts/decode-assets.sh`
3. هسته سبک sing-box را بسازید: `bash scripts/build-slim-core.sh`
   (به Go 1.26+، Android SDK/NDK و JDK 17/21 نیاز دارد)
4. `flutter pub get && flutter analyze && flutter test`

## نکات

- کلید امضا و `android/key.properties` هرگز نباید کامیت شوند.
- دامنه پنل در `lib/app_config.dart` تنظیم می‌شود؛ برای فورک خودتان آن را عوض کنید.
- تغییرات را با توضیح کوتاه و تست همراه کنید.
