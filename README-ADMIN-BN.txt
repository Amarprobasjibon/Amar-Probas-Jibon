আমার প্রবাস জীবনের গল্প — Admin Panel ব্যবহার নির্দেশিকা

Admin URL: https://amar-probas-jiboner-golpo.netlify.app/admin/
GitHub repository: amarprobasjibonergolpo/amarprobasjibonergolpo
Branch: main

গুরুত্বপূর্ণ: Admin Panel চালাতে Netlify site-টি অবশ্যই এই GitHub repository-র সঙ্গে connect থাকতে হবে। Netlify-তে Identity/অনুমোদিত authentication এবং Git Gateway চালু ও কনফিগার করতে হবে। Netlify dashboard-এর বর্তমান UI অনুযায়ী Identity বা authentication provider এবং Git Gateway সেটিংস খুঁজে চালু করুন।

প্রথমবার চালু করার ধাপ:
1. ZIP Extract করে amar-probas-jibon ফোল্ডারের সব ফাইল GitHub repository-র main branch-এ upload/commit করুন।
2. Netlify-তে একই GitHub repository-টি site-এর সঙ্গে connect করুন এবং deploy সম্পন্ন হতে দিন।
3. Netlify site-এ Identity/authentication চালু করুন এবং Git Gateway enable করুন।
4. প্রয়োজন হলে অনুমোদিত admin email-এ Identity invite পাঠিয়ে invite গ্রহণ করুন। Public signup চালু করবেন না; শুধু বিশ্বস্ত admin-দের access দিন।
5. https://amar-probas-jiboner-golpo.netlify.app/admin/ খুলে লগইন করুন।
6. “প্রবাস জীবনের গল্প” collection-এ গিয়ে New গল্প তৈরি করুন। শিরোনাম, তারিখ, বিভাগ, ছবি এবং সম্পূর্ণ গল্প লিখে Publish করুন।
7. GitHub-এ stories/ ফোল্ডারে নতুন .md ফাইল commit হবে। Netlify deploy শেষ হলে গল্প মূল ওয়েবসাইটের Published Stories অংশে দেখা যাবে।

গল্পের ছবি uploads/ ফোল্ডারে সংরক্ষিত হবে। Admin config ফাইলের সঠিক নাম admin/config.yml — এই নাম পরিবর্তন করবেন না।

নিরাপত্তা:
- GitHub personal access token, OAuth client secret বা password কোনো HTML/JS/YAML ফাইলে লিখবেন না।
- কাউকে Netlify/GitHub admin access দেবেন না যদি সে বিশ্বস্ত না হয়।
- Admin URL লুকানো থাকাকে নিরাপত্তা মনে করবেন না; authentication অবশ্যই চালু রাখুন।

সমস্যা হলে:
- Admin page-এ CMS না এলে admin/config.yml path এবং Netlify deploy log পরীক্ষা করুন।
- Login না হলে Netlify Identity/Git Gateway settings এবং admin user invite পরীক্ষা করুন।
- গল্প প্রকাশের পর না এলে GitHub stories/ ফোল্ডারে .md ফাইল তৈরি হয়েছে কি না এবং Netlify deploy সফল হয়েছে কি না দেখুন।
