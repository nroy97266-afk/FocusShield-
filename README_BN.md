# FocusShield — ফোন থেকেই APK বানানোর সম্পূর্ণ গাইড

এই জিপ ফাইলে **FocusShield** অ্যাপের মূল Kotlin কোড এবং **GitHub Actions অটো-APK বিল্ডার** (`.github/workflows/build-apk.yml`) যুক্ত করা আছে। এতে কম্পিউটার বা Android Studio ছাড়াই ফোন থেকে APK বানানো যাবে।

## ফোন দিয়ে APK বানানোর ধাপগুলো

1. প্রথমে `FocusShield_Android_Project.zip` ফাইলটি ফোনে আনজিপ (Extract) করো।
2. ফোনের **Chrome ব্রাউজারে** `https://github.com` খুলে লগইন করো (Desktop site অন করে নিলে সহজ হবে)।
3. **New repository**-তে ক্লিক করে নাম দাও `FocusShield`, **Public** সিলেক্ট করো (যাতে সবাই ডাউনলোড করতে পারে) এবং **Create repository** চাপো।
4. রিপোজিটরি তৈরি হলে **uploading an existing file**-এ ক্লিক করো এবং আনজিপ করা `FocusShield` ফোল্ডারের ভেতরের ফাইলগুলো আপলোড করে **Commit changes** চাপো।
   - *জরুরি:* `.github/workflows/build-apk.yml` ফাইলটি যেন অবশ্যই থাকে। ফোনে লুকানো (hidden) ফোল্ডার না দেখালে File Manager-এ **Show hidden files** চালু করো।
5. ফাইল আপলোড হলে রিপোজিটরির উপরের **Actions** ট্যাবে যাও।
6. **Build FocusShield APK** নামের একটি কাজ চলতে দেখবে (সবুজ টিক চিহ্ন আসতে ২–৪ মিনিট লাগবে)।
   - কাজটি নিজে থেকে শুরু না হলে **Run workflow** বাটনে চাপ দাও।
7. সবুজ টিক এলে ওই নামের ওপর ক্লিক করে নিচে **Artifacts** অংশ থেকে **`FocusShield-APK`** ডাউনলোড করো।
8. ডাউনলোড করা জিপটি আনজিপ করলেই ভেতরে **`app-debug.apk`** পাবে—এটি নিজের ফোনে ইনস্টল করতে ও সবার সাথে শেয়ার করতে পারবে।

## সবাইকে শেয়ার করার সহজ উপায়

- **`app-debug.apk`** ফাইলটি সরাসরি WhatsApp, Telegram বা Google Drive-এ আপলোড করে লিংক শেয়ার করতে পারো।
- অথবা GitHub রিপোজিটরির **Releases → Create a new release**-এ গিয়ে APK ফাইলটি আপলোড করে পাবলিক ডাউনলোড লিংক তৈরি করতে পারো।
