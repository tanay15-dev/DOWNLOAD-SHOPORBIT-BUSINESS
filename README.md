# ShopOrbit Business — Official Downloads (v1.0.4)

Direct download links for shop owners and staff. **No ZIP extraction required.**

---

## Direct Downloads

| Platform | File | Size | Download |
| --- | --- | --- | --- |
| **Windows PC (Shop Computer)** | `ShopOrbit-Setup.exe` | ~10.6 MB | [Download Windows Installer](https://raw.githubusercontent.com/tanay15-dev/DOWNLOAD-SHOPORBIT-BUSINESS/main/ShopOrbit-Setup.exe) |
| **Android Phone (Staff App)** | `ShopOrbit-Android.apk` | ~51.7 MB | [Download Android APK](https://raw.githubusercontent.com/tanay15-dev/DOWNLOAD-SHOPORBIT-BUSINESS/main/ShopOrbit-Android.apk) |

> **Backend API:** Automatically connected (`https://shoporbit-api.onrender.com`). No shortcut editing needed.

---

## Windows PC Setup (Shop Computer)

### First-Time Install or Update
1. Click **[Download Windows Installer](https://raw.githubusercontent.com/tanay15-dev/DOWNLOAD-SHOPORBIT-BUSINESS/main/ShopOrbit-Setup.exe)**.
2. Double-click **`ShopOrbit-Setup.exe`** once downloaded.
3. Click **Next → Install → Finish** (if Windows SmartScreen shows a warning, click **More info → Run anyway**).
4. A **`ShopOrbit`** icon will appear on your Desktop automatically.

> **Updating an existing PC?** Just run the new `ShopOrbit-Setup.exe`. Your existing **`shop-agent\.env`**, **WhatsApp session (`shop-agent\data\`)**, **Ollama**, and **Whisper** are **not** deleted or overwritten.

### Daily Morning Startup (रोज़ सुबह क्या करें)
1. Double-click the **`ShopOrbit`** icon on your Desktop.
2. Sign in (if not already signed in).
3. Go to **Integrations → WhatsApp connection** and click **Connect WhatsApp**.
4. Inside **Notifications (bell icon)**, tap **Test sound** once to verify the loud new-order alarm volume.

---

## Android Phone Setup (Staff App)

1. Tap **[Download Android APK](https://raw.githubusercontent.com/tanay15-dev/DOWNLOAD-SHOPORBIT-BUSINESS/main/ShopOrbit-Android.apk)** on your Android phone.
2. Open the downloaded **`ShopOrbit-Android.apk`** file.
3. If asked, allow **Install from unknown sources / this browser**, then tap **Install**.
4. Sign in with your shop account — loud order alerts + vibration work automatically.

---

## हिंदी में आसान गाइड

### Windows कंप्यूटर पर इंस्टॉल / अपडेट कैसे करें
1. ऊपर दिए **`Download Windows Installer`** लिंक पर क्लिक करें।
2. डाउनलोड हुई **`ShopOrbit-Setup.exe`** फ़ाइल पर डबल-क्लिक करें।
3. **Next → Install → Finish** दबाएँ। *(कोई ZIP extract नहीं करना है।)*
4. Desktop पर **`ShopOrbit`** आइकन अपने आप बन जाएगा।
5. पहले से सेटअप किए हुए कंप्यूटर पर भी यही फ़ाइल चला दें — आपकी **`.env`**, **WhatsApp सेशन**, **Ollama**, और **Whisper** बिल्कुल सुरक्षित रहेंगे।

### रोज़ सुबह दुकान पर क्या करें
1. Desktop से **`ShopOrbit`** खोलें।
2. **Integrations → WhatsApp connection → Connect WhatsApp** दबाएँ।
3. घंटी (Notifications) आइकन में **`Test sound`** दबाकर देख लें कि नए ऑर्डर की तेज़ आवाज़ आ रही है।

### Android फ़ोन (स्टाफ़) के लिए
1. ऊपर **`Download Android APK`** पर टैप करें।
2. डाउनलोड फ़ाइल खोलकर **Install** करें।
3. अपने लॉगिन से साइन-इन करें — नया ऑर्डर आने पर **तेज़ अलार्म और वाइब्रेशन** बजेगा।

---

## What's New in v1.0.4
- **Loud New-Order Alert Sound** on Windows PC, Android APK, and Web dashboard (with **4s polling**, red high-visibility banner, and **Test sound** button).
- **WhatsApp Poll Selection Fix** (proper AES-GCM decryption for phone and `@lid` customer votes).
- **Improved Excel Product Import** (handles formulas, richText, currency symbols, multiple sheets, and common kirana header names).
- **Fine-Tuned Bilingual Catalogue Matching** (Hindi/Hinglish/English grocery aliases).
- **Single `.exe` Installer** with built-in Render API connection — no shortcut property edits needed.
