DAILY TOOLS HUB — সহজ নির্দেশিকা (বাংলা)

তোমার ওয়েবসাইটের প্রথম ভার্সন তৈরি করা হয়েছে।

ফোল্ডারের মধ্যে:
- index.html = মূল ওয়েবসাইট
- assets/styles.css = ডিজাইন
- assets/app.js = টুলগুলোর কাজ
- about.html / privacy.html / terms.html / contact.html = প্রয়োজনীয় পেজ
- robots.txt / sitemap.xml = সার্চ ইঞ্জিনের প্রাথমিক ফাইল

গুরুত্বপূর্ণ:
১. এখনো Monetag বিজ্ঞাপন চালু করা হয়নি। Monetag account থেকে website approval এবং ad code/zone ID লাগবে।
২. Telegram Mini App-এর জন্য BotFather-এ bot তৈরি করে web app URL সেট করতে হবে। Telegram bot token কখনো কাউকে বা GitHub-এ প্রকাশ করবে না।
৩. Contact পেজে [Add your support email before launch] লেখা আছে। নিজের সাপোর্ট ইমেইল দিয়ে বদলাতে হবে।
৪. robots.txt এবং sitemap.xml-এ YOUR-SITE-URL লেখা আছে। ওয়েবসাইট অনলাইনে প্রকাশের পরে আসল URL বসাতে হবে।
৫. Privacy Policy-তে analytics ও advertising চালু করার আগে প্রকৃত provider অনুযায়ী তথ্য আপডেট করতে হবে।
৬. PDF ও QR টুলের কিছু লাইব্রেরি CDN থেকে লোড হয়, তাই এগুলোর জন্য ইন্টারনেট সংযোগ দরকার।
৭. এটি প্রথম কাজের ভার্সন; প্রকাশের আগে বিভিন্ন ফোন/ব্রাউজারে পরীক্ষা করা প্রয়োজন।

কীভাবে চালু করবে:
প্রথমে পুরো ZIP GitHub repository-তে upload করবে। এরপর Cloudflare Pages-এ GitHub repository connect করবে।
Framework preset: None
Build command: (খালি)
Build output directory: /
তারপর Deploy চাপবে।

পরের ধাপে Telegram ও Monetag যুক্ত করা হবে। এগুলো এখন placeholder/প্রস্তুতির পর্যায়ে আছে; কোনো বিজ্ঞাপন বা Telegram bot স্বয়ংক্রিয়ভাবে চালু নয়।
