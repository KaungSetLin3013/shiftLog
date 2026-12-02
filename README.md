# 🕒 ShiftLog

**Track your shift work hours, wages and take-home pay, all in one friendly place.**

Working part-time or across a few jobs? ShiftLog helps you log your shifts, see what you've earned, keep an eye on your bills, and estimate what lands in your pocket after tax. It's free, it works offline, and it speaks seven languages.

🌐 **Try it now:** [kaungsetlinn.com/shiftLog](https://kaungsetlinn.com/shiftLog/)
📱 **Android app:** [Download the latest APK](https://github.com/KaungSetLin3013/ShiftLog/releases/latest/download/ShiftLog.apk)

---

## ✨ What you can do

- **Add your jobs** with hourly rate, daily transport fee, night-shift hours and bonus, income tax %, and payday.
- **Log shifts** for one day or many days at once, with break times.
- **Fix mistakes easily**: tap any shift to change its date, times or break, or delete it.
- **See a whole day at once**: in Monthly, tap a date to open its details, then use the ✏️ pencil to edit any shift or expense.
- **Auto-calculate wages**, including night-shift bonuses.
- **See your month at a glance** on the calendar.
- **Track expenses and recurring bills** so nothing sneaks up on you.
- **Check your pay** and estimate take-home pay after tax.
- **Back up your data** as a file, restore it any time, or export a CSV.
- **Make it yours** with dark or light mode and a choice of color palettes.
- **Use your language**: English, 日本語, မြန်မာ, नेपाली, සිංහල, Tiếng Việt and 中文.
- **A quick guide for new users**: a short checklist walks you through *Add your job → Add a shift → See your pay*.

## 🚀 Getting started

1. Open the app and tap **Jobs**, then add your first job.
2. Go to **Shifts** and add a shift.
3. Open **Pay** to see how much you've earned.

That's it! The checklist at the top will tick each step off for you.

## 📲 Install it

**Android**
1. Download `ShiftLog.apk` from the [Releases page](https://github.com/KaungSetLin3013/ShiftLog/releases/latest).
2. Open the file on your phone.
3. If Android asks, allow installs from that source, then tap **Install**.

> Android may show an "unknown app" warning, because the app isn't from the Play Store. That's normal for apps you install from a file.

On the website you can also find the download button under **Settings → Android app**, even after closing the banner at the top.

**iPhone / iPad**
Open [kaungsetlinn.com/shiftLog](https://kaungsetlinn.com/shiftLog/) in Safari, tap **Share**, then **Add to Home Screen**.

**Any computer**
Just open the website in your browser. 

## 🔒 Your data

- Everything is **saved on your own device** first, so ShiftLog works without internet.
- If you want your data on more than one device, you can **sign in with an account** and sync through [Supabase](https://supabase.com).
- You're always in control: export a **backup file** whenever you like.
- ⚠️ If you uninstall the app or clear its data, local data is deleted. Make a backup first!

## 🛠️ Run it yourself

ShiftLog is a single web page, so there's nothing to build.

```bash
# from the project folder
python3 -m http.server 8000
# then open http://localhost:8000
```

### Connect your own Supabase (optional)

Only needed if you want account login and cloud sync.

1. Create a free project at [supabase.com](https://supabase.com).
2. Run `supabase-setup.sql` in the Supabase SQL editor. It turns on Row Level Security so each person can only see their own data.
3. Open `config.js` and fill in your **Project URL** and **anon (public) key**:

   ```js
   window.SHIFTLOG_CONFIG = {
     supabaseUrl:     'https://YOUR-PROJECT.supabase.co',
     supabaseAnonKey: 'YOUR-ANON-OR-PUBLISHABLE-KEY'
   };
   ```

> 🔑 Use only the **public** key here. Never put a `service_role` or secret key in this file, because everyone who opens the page can read it.

### Point the download button at your own APK

The website shows a "Get the Android app" banner and a **Settings → Android app** button. To change where both link, add `apkUrl` to `config.js`:

```js
apkUrl: 'https://github.com/YOUR-NAME/YOUR-REPO/releases/latest/download/ShiftLog.apk'
```

## 📁 What's inside

| File | What it is |
| --- | --- |
| `index.html` | The ready-to-use app page |
| `index_source.html` | The readable source version, for editing |
| `config.js` | Your Supabase settings (and optional APK link) |
| `supabase-setup.sql` | Database setup for cloud sync |

The Android app is this same page, wrapped in a small native app so it installs like any other app.

## 💛 Credits

A big thank-you to everyone whose work makes ShiftLog possible.

**Made by**
- **Kaung Set Lin**: idea, design and development. [GitHub @KaungSetLin3013](https://github.com/KaungSetLin3013) · [kaungsetlinn.com](https://kaungsetlinn.com)

**Built with help from**
- **[Claude](https://claude.ai) by Anthropic**: helped build the Android app, the first-steps guide, the clearer tab bar and the download banner.

**Color palettes**
- Palette colors are based on *A Dictionary of Color Combinations* (配色総鑑, *Haishoku Soukan*) by **Sanzo Wada** (和田三造, 1883–1967), published by Seigensha Art Publishing. If you like these colors, please support the book. ShiftLog is not affiliated with or endorsed by the author, his estate or the publisher.
- Color values come from the open dataset [dictionary-of-colour-combinations](https://github.com/mattdesl/dictionary-of-colour-combinations) by **Matt DesLauriers** (MIT License, © 2020), originally compiled by **Dain M. Blodorn Kim** in [sanzo-wada](https://github.com/dblodorn/sanzo-wada).

**Fonts** (all under the [SIL Open Font License 1.1](https://openfontlicense.org), served by Google Fonts)
- **Syne** by Bonjour Monde
- **JetBrains Mono** by JetBrains
- **Noto Sans**, **Noto Sans Myanmar**, **Noto Sans Devanagari** and **Noto Sans Sinhala** by Google

**Libraries and services**
- [supabase-js](https://github.com/supabase/supabase-js) (MIT License) and [Supabase](https://supabase.com) for accounts and cloud sync.
- Android's built-in WebView, which runs the app inside the Android version.

## 📄 License

© 2026 Kaung Set Lin. All rights reserved.

Third-party works above keep their own licenses.

## 🙌 Feedback

Found a bug or have an idea? Please [open an issue](https://github.com/KaungSetLin3013/ShiftLog/issues). Every message helps make ShiftLog better.

Thanks for using ShiftLog, and good luck with the shifts! 🌟
