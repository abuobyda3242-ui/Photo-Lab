PHOTO LAB — Android APK build package (phone-friendly)
========================================================
এটি একটি সম্পূর্ণ Android Studio/Gradle প্রজেক্ট। GitHub Actions দিয়ে বিনামূল্যে APK build করার workflow যুক্ত আছে।

ফোন থেকে করণীয়:
1. GitHub account-এ sign in করো।
2. New repository তৈরি করো; নাম দাও Photo-Lab এবং Public বা Private যেকোনোটি।
3. এই ZIP extract করে ভেতরের সব ফাইল GitHub repository-তে upload করো (Add file > Upload files)।
4. Commit changes চাপো।
5. Repository-র Actions tab খোলো। "Build Photo Lab APK" workflow চলবে।
6. Build শেষ হলে workflow run-এ গিয়ে Artifacts থেকে Photo-Lab-debug ডাউনলোড করো।
7. ZIP artifact extract করে app-debug.apk ইনস্টল করো।

নোট:
- APK debug build; ব্যক্তিগত পরীক্ষার জন্য।
- Android 14+ এ Full access দিলে সব ছবি, Selected photos দিলে শুধু নির্বাচিত ছবি দেখা যাবে।
- এই প্রথম build-এ ছবি scan + thumbnail, UI, local browser storage রয়েছে। AI face/object model এবং স্থায়ী database এখনো যোগ হয়নি।
- ডুপ্লিকেট চেক এখনো সাধারণ filename/size heuristic।
- নিরাপত্তার জন্য app নিজে থেকে কোনো ছবি delete করে না।
