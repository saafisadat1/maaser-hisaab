# 💰 Maaser Hisaab — মাসের হিসাব

Monthly income & expense tracker in Bengali that shows not just what you spent, but what you could have saved.

## ✨ Features

- ➕ Daily income/expense entry with categories and notes
- ✅ Every expense marked **necessary** or ⚠️ **avoidable**
- 📊 Monthly dashboard: income, expense, balance, savings rate
- 💡 Avoidable-spending analysis — monthly and yearly saving if skipped, by category
- 🎯 Monthly budget target with pace warning
- 📥 CSV export and JSON backup/import

## 🛠️ Tech

Android WebView app (Java shell + HTML/CSS/JavaScript, Bengali UI), localStorage persistence. Min Android 7.0 (API 24).

## 🔨 Build

Requires JDK 17 and Android SDK build-tools (aapt2, d8, zipalign, apksigner). No Gradle needed — the project builds with the included script:

```bash
export KEYSTORE_PASS=your-keystore-password
./build.sh
```

The signing keystore is **not** included in this repository. Create your own and never commit it.

## 🔒 Privacy

All data stays on the device. No analytics, no tracking, no data is sent anywhere.

---

**Author:** MD. Shamsul Islam — Diploma in Power Engineering · Spare Parts Division, Nitol Motors Limited
