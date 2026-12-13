আমার প্রবাস জীবনের গল্প — Admin Panel ব্যবহার নির্দেশিকা

ওয়েবসাইট: https://amar-probas-jiboner-golpo.netlify.app
Admin URL: https://amar-probas-jiboner-golpo.netlify.app/admin/
GitHub repository: Amarprobasjibon/Amar-Probas-Jibon
Branch: main

এই ZIP-এ মূল ওয়েবসাইটের index.html, ভিডিও গ্যালারি/এম্বেড কোড, গল্প প্রদর্শনের কোড এবং Decap CMS Admin Panel রয়েছে। Admin Panel-এর প্রবেশ ফাইল admin/index.html এবং কনফিগারেশন admin/config.yml।

GitHub-এ আপলোড:
1. ZIP Extract করুন।
2. amar-probas-jibon ফোল্ডারের ভেতরের সব ফাইল/ফোল্ডার Repository-র main branch-এর root-এ আপলোড করুন; amar-probas-jibon নামের বাইরের ফোল্ডারটি আরেকটি স্তর হিসেবে আপলোড করবেন না।
3. Commit changes করুন।

Netlify:
1. Netlify-তে এই GitHub repository-টি connect করুন।
2. Base directory ফাঁকা রাখুন; publish directory হিসেবে root (.) ব্যবহার করুন; build command লাগবে না।
3. Deploy সফল হলে /admin/ খুলুন।

গুরুত্বপূর্ণ Admin authentication:
এই CMS config-এ git-gateway backend আছে। এটি কাজ করতে Netlify-তে সমর্থিত Identity/authentication এবং Git Gateway সেবা সক্রিয় ও সঠিকভাবে configure থাকতে হবে। Netlify-র বর্তমান account UI-তে Git Gateway/Identity অপশন না থাকলে Admin login কাজ করবে না; সে ক্ষেত্রে CMS backend পদ্ধতি বদলাতে হবে। Public signup চালু না করে শুধু বিশ্বস্ত admin-দের অনুমতি দিন।

গল্প প্রকাশ:
Admin-এ লগইন করে “প্রবাস জীবনের গল্প” collection-এ New গল্প তৈরি করুন। শিরোনাম, তারিখ, বিভাগ, ছবি এবং গল্প লিখে Publish করুন। সফল হলে stories/ ফোল্ডারে Markdown ফাইল তৈরি হবে এবং Netlify deploy শেষে গল্প সাইটে দেখাবে।

নিরাপত্তা:
- GitHub token, password, OAuth secret বা ব্যক্তিগত key কোনো ফাইলে রাখবেন না।
- Admin URL লুকিয়ে রাখা নিরাপত্তা নয়; authentication আবশ্যক।
- Netlify-তে সাইট Public হলেও Admin-এর access আলাদাভাবে সুরক্ষিত রাখতে হবে।

নোট:
- এই ZIP-এ আগের সাইটের ভিডিও embed/link কোড index.html-এ আছে। ভিডিওগুলো যদি Facebook/YouTube-এর বাইরের privacy, availability বা embed permission-এর ওপর নির্ভর করে, সেগুলো সাইটে সবসময় নাও চলতে পারে।
- পুরোনো GitHub repository বা Netlify site এখনই delete করবেন না; নতুন deploy যাচাই না হওয়া পর্যন্ত backup হিসেবে রাখুন।
