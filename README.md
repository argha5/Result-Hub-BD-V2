# Result-Hub-BD-V2 Remote Configuration Guide 🚀

এই রেপোজিটরিতে **Result Hub BD** অ্যাপের জন্য Dynamic Scraper Configuration (`scraper_config.json`) এবং Notice Data (`data.json`) সংরক্ষিত থাকে। 

সরকারি ওয়েবসাইটের (Education Board & Eboard Results) URL, Endpoints, Headers বা Captcha প্রসেস পরিবর্তন হলে প্লে-স্টোরে অ্যাপের নতুন ভার্সন আপডেট দেওয়া ছাড়াই এই রেপোজিটরির JSON ফাইল এডিট করে অ্যাপ ইনস্ট্যান্ট ফিক্স করা যায়।

---

## 📂 ফাইলসমূহ

* `scraper_config.json`: Scraper-এর জন্য Base URL, Endpoints, Headers ও User-Agent কনফিগারেশন।
* `data.json`: অ্যাপের হোম স্ক্রিনে দেখানো নোটিশ মেসেজ।

---

## 🔍 ব্রাউজার (DevTools) থেকে কীভাবে নতুন Endpoint & Headers বের করবেন?

সরকারি ওয়েবসাইটে কোনো পরিবর্তন আসলে নিচের ধাপগুলো অনুসরণ করে নতুন Endpoint ও Header তথ্যগুলো খুঁজে বের করুন:

### **ধাপ ১: Chrome Browser-এ Network Tab চালু করা**
1. আপনার পিসির Google Chrome ব্রাউজার থেকে সাইটে যান:
   * **Education Board:** `https://www.educationboardresults.gov.bd/`
   * **Eboard Results:** `https://eboardresults.com/`
2. কীবোর্ডে `F12` চাপুন অথবা রাইট ক্লিক করে **Inspect**-এ যান।
3. উপরের ট্যাবগুলো থেকে **Network** ট্যাবে ক্লিক করুন।
4. Network ট্যাবের ফিল্টারে **Fetch/XHR** অপশনটি সিলেক্ট করে রাখুন।

---

### **ধাপ ২: Endpoints ও Headers খুঁজে বের করা**

#### **১. Captcha Endpoint:**
* পেজটি রিফ্রেশ দিন বা ক্যাপচা ছবির ওপর ক্লিক করুন।
* Network ট্যাবে `captcha` নামের একটি Request দেখতে পাবেন।
* এতে ক্লিক করে **Headers** ট্যাবে যান:
  * **Request URL:** `https://www.educationboardresults.gov.bd/v2/captcha` (এখান থেকে `base_url` এবং `captcha_endpoint` পাবেন)।

#### **২. Get Result (Form Submit) Endpoint:**
* রোল, রেজিস্ট্রেশন ও ক্যাপচা পূরণ করে **Get Result** বাটন চাপুন।
* Network ট্যাবে `getres` (বা রেজাল্ট সাবমিট ফর্মের নামের) একটি POST Request আসবে।
* এতে ক্লিক করে **Headers** ট্যাবে যান:
  * **Request URL:** `https://www.educationboardresults.gov.bd/v2/getres` (`getres_endpoint` পাবেন `/getres`)
  * **Request Headers** সেকশন থেকে নিচের মানগুলো দেখুন:
    * `User-Agent`: (যেমন: `Mozilla/5.0 ...`)
    * `Referer`: (যেমন: `https://www.educationboardresults.gov.bd/v2/home`)
    * `Origin`: (যেমন: `https://www.educationboardresults.gov.bd`)

#### **৩. Challenge Verify Endpoint (Cloudflare / Security Challenge থাকলে):**
* যদি সিকিউরিটি পাজল ভেরিফাই পেজ আসে, তবে ভেরিফাই এর সময় `_challenge-verify` নামের request দেখতে পাবেন।
* এর Path হবে `challenge_verify_endpoint` (সাধারণত `/_challenge-verify`)।

---

## 🛠️ GitHub-এ `scraper_config.json` কীভাবে এডিট করবেন?

1. GitHub-এ [scraper_config.json](https://github.com/argha5/Result-Hub-BD-V2/blob/main/scraper_config.json) ফাইলে ঢুকুন।
2. উপরে ডান কোণায় **Edit this file** (কলম ✏️ আইকন) এ ক্লিক করুন।
3. প্রয়োজন অনুযায়ী নতুন URL/Endpoint বসান।

### **`scraper_config.json` এর স্ট্রাকচার:**

```json
{
  "version": 1,
  "last_updated": "2026-08-09",
  "education_board": {
    "base_url": "https://www.educationboardresults.gov.bd/v2",
    "captcha_endpoint": "/captcha",
    "getres_endpoint": "/getres",
    "challenge_verify_endpoint": "/_challenge-verify",
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0.0.0 Safari/537.36",
    "referer": "https://www.educationboardresults.gov.bd/v2/home",
    "origin": "https://www.educationboardresults.gov.bd"
  },
  "eboard": {
    "base_url": "https://eboardresults.com/v2",
    "captcha_endpoint": "/captcha",
    "getres_endpoint": "/getres",
    "challenge_verify_endpoint": "/_challenge-verify",
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0.0.0 Safari/537.36",
    "referer": "https://eboardresults.com/v2/home",
    "origin": "https://eboardresults.com"
  }
}
```

4. এডিট শেষ হলে নিচে **Commit changes...** বাটনে চাপ দিয়ে কমিট করে দিন।
5. প্লে-স্টোরে কোনো নতুন ভার্সন আপলোড করার দরকার নেই! ইউজারের অ্যাপ চালু হলেই নতুন কনফিগ অটোমেটিক ফেচ হয়ে সমস্যার সমাধান হয়ে যাবে।