# All-in-One Calculator (অল-ইন-ওয়ান ক্যালকুলেটর)

A free, offline-capable calculator app for your phone, built as a Progressive Web App (PWA). The interface is in Bengali.

*বাংলায় সংক্ষেপে:* এটি একটি ক্যালকুলেটর অ্যাপ, যাতে সাধারণ ও বৈজ্ঞানিক হিসাব, ইউনিট কনভার্টার, কিস্তি/সুদ, ছাড়/ভ্যাট, বয়স ও তারিখের হিসাব, টাকা কথায় লেখা এবং মুদ্রা কনভার্টার আছে। ফোনের হোম স্ক্রিনে ইনস্টল করে ইন্টারনেট ছাড়াই চালানো যায়।

**Live app:** `https://<your-username>.github.io/calculator/` (replace with your own GitHub Pages link)

## Features

### Calculator
- Basic and scientific math: `+ − × ÷`, `%`, `^`, `!`, parentheses, `sin cos tan` (DEG/RAD), `log`, `ln`, `√`, `π`, `e`
- Live result preview while typing, and implicit multiplication such as `2π` or `3(4+5)`
- History of the last 50 calculations (tap one to reuse it)
- Tap the result to copy it, long-press ⌫ to clear everything
- Keyboard support on desktop
- Optional Bengali digits (১২৩)

### Unit converter
Length, weight, temperature, area, volume, speed and data size. Area includes শতক, কাঠা and বিঘা.

### Tools
| Tool | What it does |
|---|---|
| কিস্তি/সুদ | Monthly loan installment (EMI), simple interest, compound interest |
| ছাড়/ভ্যাট | Price after discount and VAT |
| বয়স/তারিখ | Age or the gap between two dates, in years, months, days, weeks |
| তারিখ যোগ | Add or subtract days from a date, with the weekday |
| টাকা কথায় | Writes an amount in Bengali words (taka and poisha, lakh/crore system) |
| মুদ্রা | Currency converter for BDT, USD, EUR, GBP, INR, SAR, AED, MYR, QAR, KWD, JPY, CAD, AUD |

## Install on your phone

1. Open the live link in Chrome (Android) while online.
2. Open the ⋮ menu and choose **Install app** or **Add to Home screen**.
3. On iPhone, use Safari → Share → **Add to Home Screen**.

After the first visit the app files are cached, so it can open without internet. Menu names vary by phone and browser.

## Offline behavior

- The calculator, unit converter and all tools except currency work fully offline.
- Currency rates need one online update: open **টুলস → মুদ্রা** and tap **রেট আপডেট করুন**. The rates are then saved on the device and stay available offline.
- History and settings are stored in the browser's local storage. Clearing the browser's site data erases them.

## Deploy your own copy (GitHub Pages)

1. Create a **public** repository and upload all files from this folder to the root.
2. Go to **Settings → Pages**, choose Branch `main` and folder `/ (root)`, then Save.
3. After a minute or two, your site is live at the link shown on the Pages screen.

### Updating
Upload the changed files again with the same names. If you change the app files, also change the cache name in `sw.js` (for example `calc-v2` to `calc-v3`) so phones pick up the new version. You may need to close and reopen the app once or twice.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | App name, colors and icons for installing |
| `sw.js` | Service worker that caches the app for offline use |
| `icon-192.png`, `icon-512.png` | App icons |

There are no dependencies and no build step. Expressions are evaluated by a small hand-written parser, not `eval`.

## Known limitations

- Currency rates come from the free open endpoint of [ExchangeRate-API](https://www.exchangerate-api.com), which updates about once a day and requires attribution. The rates are approximate and will not match a bank or money exchange.
- Land units (শতক, কাঠা, বিঘা) vary by region. The app assumes 1 শতক = 435.6 sq ft, 1 কাঠা = 720 sq ft and 1 বিঘা = 20 কাঠা.
- The Bengali number words in "টাকা কথায়" were written by hand, and some spellings have valid variants. Double-check before using on official documents.
- Not every phone, browser and iOS version has been tested.

## License

No license has been chosen yet. Add a `LICENSE` file if you want others to be able to reuse the code.
