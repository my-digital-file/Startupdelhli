# Startup Delhi (स्टार्टअप करो दिल्ली) — GitHub Pages Upload Guide

यह पूरी वेबसाइट **अलग-अलग फ़ाइलों (बिना ZIP के)** तैयार की गई है ताकि आप सीधे GitHub Repository में अपलोड करके **GitHub Pages** से लाइव कर सकें।

## फ़ाइलों की सूची
- `index.html` — मुख्य वेबसाइट (High SEO Meta Tags, Open Graph, JSON-LD Schema, Hindi + English + Hinglish Keywords के साथ)
- `style.css` — पूरा थीम और रिस्पॉन्सिव डिजाइन (`#F8F7F3` warm paper, `#14191F` slate ink, `#C2410C` saffron, tactile green/blue buttons)
- `script.js` — 65 यूनिक स्टार्टअप आइडिया (बिना किसी डुप्लीकेट के!), लाइव सर्च, कैटेगरी फिल्टर, डिटेल पॉपअप, 3-डॉट मेनू और स्मार्ट WhatsApp मैसेज सिस्टम
- `robots.txt` — Google/Bing SEO क्रॉलिंग सेटिंग्स
- `sitemap.xml` — Google Search Console के लिए साइटमैप
- `site.webmanifest` — मोबाइल थीम मैनिफ़ेस्ट
- `404.html` — कस्टम 404 एरर पेज
- `hero-delhi-startup.jpg` — हीरो सेक्शन की मुख्य फोटो
- `ad-agency.jpg`, `ad-tech-ai.jpg`, `ad-legal.jpg`, `ad-funding-seo.jpg` — 4-फोटो `YOUR AD` बैनर की हाई-क्वालिटी तस्वीरें

## अपनी DP फोटो कैसे लगाएं?
1. अपनी फोटो को एडिट करके उसका नाम ठीक **`dinesh-dp.jpg`** रखें।
2. उसी फोल्डर में बाकी फ़ाइलों के साथ GitHub पर अपलोड कर दें।
3. `index.html` में हेडर DP चिप और फाउंडर प्रोफ़ाइल पॉपअप पहले से `dinesh-dp.jpg` से जुड़े हैं। (जब तक आप फोटो अपलोड नहीं करते, तब तक साफ `D` मोनोग्राम दिखता रहेगा ताकि साइट टूटी हुई न लगे।)

## GitHub Pages पर लाइव करने के चरण
1. GitHub पर नई Public Repository बनाएं (उदाहरण: `Startupdelhli`)।
2. इस फोल्डर की **सभी फ़ाइलें** (+ आपकी `dinesh-dp.jpg`) सीधे root में अपलोड करें।
3. Repository की **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root)** चुनकर Save करें।
4. अगर आपका GitHub URL `https://my-digital-file.github.io/Startupdelhli/` से अलग हो, तो `index.html` (canonical & og:url), `robots.txt` और `sitemap.xml` में अपना असली URL अपडेट कर दें।
5. लाइव होने के बाद Google Search Console में `sitemap.xml` सबमिट करें।

## संपर्क जानकारी (पहले से सेट)
- नाम: **दिनेश (Dinesh)**
- कॉल / WhatsApp: **+91 7851848679**
- Email: **dineshsankhla804@gmail.com**
- WhatsApp प्री-फ़िल्ड फॉर्मेट: हर बटन क्लिक करने पर मैसेज **`स्टार्टअप करो | <बटन/स्टार्टअप का नाम> — <उपयोगकर्ता क्या चाहता है>`** के साथ अपने-आप लिखा हुआ आता है।
