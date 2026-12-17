# 🎮 চৌদ্দগুষ্টির রাস্তা

**Created by Ratul**

এটি প্রথম GitHub Pages-উপযোগী 3D browser game foundation — সম্পূর্ণ MVP নয়।

## ফিচার
- 3D শহর ও গ্রামের procedural scenery
- তৃতীয়-পার্সন ক্যামেরা, হাঁটা, দৌড়, লাফ
- Desktop keyboard ও Android touch joystick
- বাংলা মেনু, pause, দুটি গন্তব্যভিত্তিক মিশন ও কয়েন

## Controls
- WASD / Arrow Keys: চলাফেরা
- Shift: দৌড়; Space: লাফ; Mouse drag: ক্যামেরা ঘোরানো
- Android: joystick, Run, Jump

## GitHub Pages চালু করো
Repository → Settings → Pages → Build and deployment → Deploy from a branch → Branch: main, Folder: /(root) → Save.

Pages প্রকাশিত হলে: https://mdmorshedsarwar.github.io/choddogustir-rasta/

## সীমাবদ্ধতা
- গাড়ি/বাইক বর্তমানে শুধু দৃশ্যমান props; ড্রাইভিং বা enter/exit এখনও নেই।
- আসল animated character rig, voice, admin panel ও multiplayer এখনও নেই।
- Three.js CDN থেকে লোড হয়; ইন্টারনেট দরকার।
- প্রকৃত Android device-এ সম্পূর্ণ gameplay verification এখনও হয়নি।

## সর্বশেষ আপডেট — ড্রাইভিং Alpha
- দুইটি গাড়িতে ওঠা ও নামা: গাড়ির কাছে গিয়ে E অথবা অনস্ক্রিন বাটন।
- WASD / মোবাইল joystick দিয়ে গাড়ি চালানো, ঘোরানো, ব্রেক এবং উল্টো দিকে চলা।
- বাংলা বাজারের দোকানের স্টল, সাইনবোর্ড ও ফসলের জমিতে নতুন props।
- Procedural walking leg/arm swing (এটি এখনও rigged animated character নয়)।

**পরীক্ষার সীমা:** GitHub-এ কোড লেখার ও আবার পড়ে যাচাই সম্পন্ন; Android/Chrome-এ end-to-end gameplay test এখনও নিশ্চিত নয়। গাড়ির physics arcade-style, advanced physics নয়।
