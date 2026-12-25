# QuickTest Android APK Build Kit

यह फोल्डर आपके **QuickTest** ऐप (`www/index.html`) को **GitHub Actions** की मदद से बिल्कुल **फ्री** में एक क्लीन, साइन किए हुए Android **`QuickTest.apk`** में बदल देता है।

## इसमें क्या-क्या पहले से तैयार है
- `www/index.html` — आपका लेटेस्ट `quicktest_app.html` (`DEV_BYPASS_LOGIN = false`)
- `assets/android-res/` — ऑफिशियल QuickTest गोल्डन `Q` लोगो से बने सभी Android आइकन साइज़
- `capacitor.config.json` — App Name: `QuickTest`, Package ID: `in.quicktest.app`, Background: `#fffdf5`
- `.github/workflows/build-apk.yml` — ऑटोमैटिक क्लाउड बिल्ड स्क्रिप्ट जिसमें **`windowSoftInputMode="adjustResize"`** सेट है (ताकि कीबोर्ड खुलने पर `QuickTest Ai Support` हेडर WhatsApp की तरह ऊपर बिल्कुल लॉक रहे)

## लैपटॉप ओपन करने के बाद बस ये 4 स्टेप करें
1. **GitHub** पर एक नई **Public** रिपॉजिटरी बनाएं (नाम: `quicktest-app`)।
2. इस `quicktest-apk` फोल्डर की **सारी फ़ाइलें** (`.github` फोल्डर सहित) उस रिपॉजिटरी में अपलोड / push करें।
3. रिपॉजिटरी के **Actions** टैब में जाएं → **Build QuickTest Android APK** अपने आप चलेगा (लगभग 3–4 मिनट)।
4. पूरा होने पर नीचे **Artifacts** में से **`QuickTest-APK`** डाउनलोड करें और अनज़िप करके **`QuickTest.apk`** फोन में इंस्टॉल करें।

### सीधा डाउनलोड लिंक पाने के लिए (अपनी वेबसाइट के लिए)
जब टेस्टिंग पूरी हो जाए, रिपॉजिटरी में एक tag पुश करें (जैसे `v1.0`) या **Releases → Create a new release** करके `QuickTest.apk` अटैच करें। फिर उस डायरेक्ट डाउनलोड लिंक को `quicktest_website.html` के `QT_CONFIG.APP_DOWNLOAD_URL` में पेस्ट कर दें!
