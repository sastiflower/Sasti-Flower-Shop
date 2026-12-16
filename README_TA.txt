SASTI FLOWER SHOP PWA – தொடக்கத் தொகுப்பு

இந்த ZIP-இல் உங்கள் V5.5 கணக்குப் பயன்பாட்டை PWA ஆக மாற்றிய கோப்புகள் உள்ளன.

கோப்புகள்:
- index.html: தற்போதைய கணக்குப் பயன்பாடு
- manifest.webmanifest: Home Screen App அமைப்பு
- service-worker.js: Offline cache
- icons/: App icon

முக்கியம்: Android Chrome-இல் Install / Add to Home Screen செய்ய, இந்தக் கோப்புகள் HTTPS உள்ள இணைய முகவரியில் host செய்யப்பட வேண்டும் (அல்லது localhost-இல் சோதிக்கலாம்). வெறும் ZIP-ஐ தொலைபேசியில் திறந்தால் PWA install ஆகாது. அடுத்த படியில் இலவச hosting-க்கு வெளியிட வழிகாட்டுவேன்.

தரவு localStorage-இல் சேமிக்கப்படுகிறது. Browser/site data அழிக்க வேண்டாம்; அடிக்கடி உள்ள Backup வசதியைப் பயன்படுத்தவும்.
