
# 📥 Supjav Video Downloader

**Video download · Quality selection · Resume support · Batch queue · Export-ready**

<a href="https://share.google/EaqFUIFMa6W8u69kE"> <img width="239" height="40" alt="btn-solid-star" src="https://github.com/user-attachments/assets/6b610ad1-4996-4917-815f-1439cd5637f6" /> </a>

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#)
[![Version](https://img.shields.io/badge/version-1.3.0-00b4d8?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/status-active-success?style=for-the-badge)](#)

</div>

## 📥 इंस्टॉलेशन

| चरण | क्रिया |
|---|---|
| 1 | ऊपर दिए बटन पर क्लिक करें और आर्काइव डाउनलोड करें |
| 2 | ऐसे पाथ में एक्सट्रैक्ट करें जिसमें नॉन-ASCII अक्षर न हों, जैसे `D:\Tools\Supjav` |
| 3 | `Supjav.exe` चलाएँ और गाइडेड सेटअप पूरा करें |
| 4 | वीडियो URL पेस्ट करें और क्वालिटी चुनें |
| 5 | «डाउनलोड» दबाएँ और प्रगति देखें |

**आवश्यकताएँ**

- **OS:** Windows 10 21H2 / Windows 11 x64
- **RAM:** 2 GB या अधिक
- **नेटवर्क:** वीडियो स्रोतों तक पहुँच के लिए इंटरनेट कनेक्शन
- **स्टोरेज:** डाउनलोड के लिए पर्याप्त जगह
- **डिपेंडेंसी:** .NET 6 Desktop Runtime (इंस्टॉलर में शामिल)

## 🌟 प्रोग्राम के बारे में

**Supjav Video Downloader** एक डेस्कटॉप टूल है जो सपोर्टेड वीडियो पेजों से स्ट्रीम लिंक निकालता है और चुनी गई क्वालिटी में वीडियो सेव करता है। इसमें बैच कतार, रिज़्यूम सपोर्ट और डाउनलोड इतिहास शामिल है।

यह क्या करता है:

- वीडियो पेज से उपलब्ध क्वालिटी की सूची निकालता है
- चुनी गई क्वालिटी में डाउनलोड, रिज़्यूम सपोर्ट के साथ
- बैच कतार: कई URL एक साथ जोड़ना
- डाउनलोड इतिहास और पूर्ण/अपूर्ण स्थिति
- निर्यात: JSON / CSV / TXT
- कमांड-लाइन मोड

<img width="700" height="386" alt="16559670318032261-img" src="https://github.com/user-attachments/assets/f89228ad-178e-4f15-a3ea-edf2a1af6571" />

## ⚠️ ध्यान दें

- टूल केवल वही सामग्री डाउनलोड करता है जिसे आप स्वयं खोल सकते हैं
- स्रोतों की उपलब्धता और वैधता आपकी ज़िम्मेदारी है
- कुछ स्रोत लेआउट बदल सकते हैं; पार्सर कॉन्फ़िग संपादन योग्य है
- केवल वहीं उपयोग करें जहाँ अनुमति हो

## ✨ मुख्य विशेषताएँ

| 📥 डाउनलोड | ⚙️ उपयोगिता |
|---|---|
| क्वालिटी सूची और चयन | बैच कतार |
| रिज़्यूम सपोर्ट | डाउनलोड इतिहास |
| प्रगति और गति दिखाना | निर्यात: JSON / CSV / TXT |
| समानांतर डाउनलोड | कमांड-लाइन मोड |

| 🛡 व्यवहार | 🧩 संगतता |
|---|---|
| लोकल डेटाबेस, कोई टेलीमेट्री नहीं | प्रॉक्सी समर्थन |
| बंद करने पर बैकग्राउंड में नहीं रहता | सादा-टेक्स्ट कॉन्फ़िग |
| एक क्लिक में इतिहास मिटाना | Windows 10 1809+ और Windows 11 x64 |

<details>
<summary>📸 स्क्रीनशॉट (खोलें)</summary>

| ![](https://via.placeholder.com/640x360/0a0f1e/00b4d8?text=मुख्य+विंडो+%E2%80%94+URL+इनपुट) | ![](https://via.placeholder.com/640x360/0a0f1e/48cae4?text=क्वालिटी+चयन+%E2%80%94+सूची) |
|---|---|
| ![](https://via.placeholder.com/640x360/0a0f1e/00b4d8?text=प्रगति+%E2%80%94+डाउनलोड) | ![](https://via.placeholder.com/640x360/0a0f1e/48cae4?text=इतिहास+%E2%80%94+पूर्ण%2Fअपूर्ण) |

</details>

## 🚀 उपयोग उदाहरण

```powershell
# ग्राफ़िकल इंटरफ़ेस खोलें
Supjav.exe

# CLI: एक URL डाउनलोड करें
Supjav.exe --url "https://example.com/video" --quality 1080p

# CLI: बैच कतार
Supjav.exe --batch urls.txt --quality 720p --export log.csv --format csv

# CLI: डाउनलोड इतिहास देखें
Supjav.exe --history
```

## 📦 डायरेक्टरी संरचना

```
Supjav/
├─ Supjav.exe            मुख्य प्रोग्राम
├─ parsers/              स्रोत पार्सर कॉन्फ़िग
├─ downloads/            डिफ़ॉल्ट डाउनलोड फ़ोल्डर
├─ data/                 लोकल इतिहास डेटाबेस
├─ logs/                 लॉग
└─ docs/                 दस्तावेज़: PARSERS.md / EXPORT.md
```

## ❓ सामान्य प्रश्न

<details><summary>क्या यह DRM सामग्री डाउनलोड करता है?</summary>नहीं। यह केवल सामान्य स्ट्रीम लिंक के साथ काम करता है।</details>
<details><summary>क्या यह किसी आधिकारिक सेवा से जुड़ा है?</summary>नहीं। यह एक स्वतंत्र तृतीय-पक्ष टूल है।</details>
<details><summary>क्या डाउनलोड रिज़्यूम हो सकता है?</summary>हाँ, रिज़्यूम सपोर्ट शामिल है।</details>
<details><summary>कौन से निर्यात प्रारूप समर्थित हैं?</summary>JSON, CSV और TXT।</details>
<details><summary>क्या कमांड-लाइन मोड है?</summary>हाँ। `--url`, `--batch`, `--quality`, `--export` और `--history` फ़्लैग ऊपर दिए हैं।</details>

## 🗺 रोडमैप

- [x] क्वालिटी सूची और चयन
- [x] रिज़्यूम और इतिहास
- [x] बैच कतार
- [ ] प्रति-स्रोत पार्सर टेम्पलेट
- [ ] ऑटो-टैगिंग
- [ ] मोबाइल व्यूअर

<div align="center">

**Supjav Video Downloader** · तृतीय-पक्ष टूल · किसी आधिकारिक सेवा से संबद्ध नहीं

<a href="https://share.google/EaqFUIFMa6W8u69kE"> <img width="239" height="40" alt="btn-solid-star" src="https://github.com/user-attachments/assets/6b610ad1-4996-4917-815f-1439cd5637f6" /> </a>

</div>