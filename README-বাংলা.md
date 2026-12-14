# Porichoy OCR — সাদা ডিজাইনের Android starter project

এই ZIP একটি Android starter project; এটি নিজে APK নয়।

## এখন কী কাজ করে
- সাদা/হালকা ডিজাইন
- বাংলা ও ইংরেজি নাম, জন্মতারিখ, পিতা-মাতা, ID নম্বরের সম্পাদনাযোগ্য ফিল্ড
- প্রতিটি ফিল্ড আলাদাভাবে কপি
- সব ফিল্ড একসঙ্গে কপি
- সব তথ্য মুছে ফেলা
- অ্যাপের মধ্যে তথ্য কোনো সার্ভারে পাঠানো হয় না

## এখনো যোগ করা হয়নি
ক্যামেরা/গ্যালারি থেকে ছবি বেছে OCR করে স্বয়ংক্রিয়ভাবে তথ্য বের করার ফিচার এখনো এই starter-এ যুক্ত নয়। ক্যামেরা ও গ্যালারির বোতাম বর্তমানে placeholder বার্তা দেখায়। OCR এবং ফিল্ড শনাক্তকরণ যুক্ত করতে আলাদা উন্নয়ন দরকার। তাই এটিকে সম্পূর্ণ OCR অ্যাপ হিসেবে ব্যবহার করবেন না।

## ফোন থেকে APK তৈরি
1. ZIP extract করুন।
2. ফাইল ও `.github` ফোল্ডারসহ সব project content একটি GitHub repository-তে upload করুন।
3. Repository → Actions → `Build Android APK` workflow নির্বাচন করুন।
4. `Run workflow` চাপুন।
5. সফল হলে run-এর পেজের নিচে Artifacts থেকে `PorichoyOCR-debug-apk` download করুন।
6. ZIP artifact extract করে `app-debug.apk` ইনস্টল করুন।

এই project build করার জন্য GitHub Actions-এ JDK 17, Gradle 8.9 এবং Android SDK ব্যবহার করা হয়।
