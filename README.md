<!DOCTYPE html>
<html lang="ta">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>திருவாலங்காட்டு மூத்த திருப்பதிகம் - சனாதன சேவா அறக்கட்டளை</title>
<style>
  :root {
    --primary: #800020;
    --secondary: #d97706;
    --bg-color: #fffbf5;
    --card-bg: #ffffff;
    --padal-text: #7f1d1d;
    --vilakkam-bg: #f8fafc;
    --vilakkam-text: #334155;
    --text-dark: #1f2937;
    --text-muted: #4b5563;
    --border-gold: #fde68a;
    --header-card-bg: linear-gradient(90deg, #fff8eb 0%, #fef3c7 100%);
  }

  body.dark-mode {
    --bg-color: #111827;
    --card-bg: #1f2937;
    --padal-text: #fca5a5;
    --vilakkam-bg: #111827;
    --vilakkam-text: #e5e7eb;
    --text-dark: #f9fafb;
    --text-muted: #9ca3af;
    --border-gold: #374151;
    --header-card-bg: linear-gradient(90deg, #291d1e 0%, #372315 100%);
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  body {
    font-family: 'Noto Sans Tamil', 'Latha', 'Vijaya', system-ui, -apple-system, sans-serif;
    background-color: var(--bg-color);
    color: var(--text-dark);
    line-height: 1.75;
    padding-bottom: 30px;
    transition: background-color 0.3s ease, color 0.3s ease;
  }

  header {
    background: linear-gradient(135deg, #6b0f1a 0%, #b91c1c 60%, #d97706 100%);
    color: #ffffff;
    text-align: center;
    padding: 24px 16px 20px;
    border-bottom: 4px solid #fbbf24;
    box-shadow: 0 4px 12px rgba(0,0,0,0.2);
    position: relative;
  }

  .top-bar {
    display: flex;
    justify-content: flex-end;
    max-width: 800px;
    margin: 0 auto 10px;
  }

  .dark-toggle {
    background: rgba(0, 0, 0, 0.35);
    color: #fef3c7;
    border: 1px solid #fbbf24;
    padding: 6px 14px;
    border-radius: 20px;
    font-family: inherit;
    font-size: 0.82rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }

  header h1 {
    font-size: 1.5rem;
    font-weight: 700;
    margin-bottom: 6px;
    text-shadow: 1px 1px 3px rgba(0,0,0,0.3);
  }

  header p {
    font-size: 0.9rem;
    color: #fef3c7;
  }

  .controls {
    max-width: 800px;
    margin: 18px auto 10px;
    padding: 0 15px;
  }

  .search-box {
    width: 100%;
    padding: 12px 16px;
    font-size: 0.95rem;
    font-family: inherit;
    border: 2px solid #f59e0b;
    border-radius: 25px;
    outline: none;
    background: var(--card-bg);
    color: var(--text-dark);
    margin-bottom: 14px;
    box-shadow: 0 2px 6px rgba(217, 119, 6, 0.12);
  }

  .tabs {
    display: flex;
    gap: 8px;
    justify-content: center;
    flex-wrap: wrap;
  }

  .tab-btn {
    flex: 1;
    min-width: 95px;
    padding: 10px 10px;
    border-radius: 12px;
    font-family: inherit;
    font-weight: 600;
    font-size: 0.86rem;
    cursor: pointer;
    background: #fef3c7;
    color: #92400e;
    transition: all 0.3s ease;
    border: 1px solid #fcd34d;
  }

  .tab-btn.active {
    background: var(--primary);
    color: #ffffff;
    border-color: var(--primary);
    box-shadow: 0 4px 8px rgba(128, 0, 32, 0.25);
  }

  .container {
    max-width: 800px;
    margin: 15px auto;
    padding: 0 15px;
  }

  .section-title {
    background: var(--header-card-bg);
    border-left: 5px solid var(--secondary);
    padding: 10px 14px;
    margin: 22px 0 14px;
    border-radius: 0 8px 8px 0;
    font-size: 1.08rem;
    font-weight: 700;
    color: var(--padal-text);
  }

  .card {
    background: var(--card-bg);
    border-radius: 14px;
    margin-bottom: 20px;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
    border: 1px solid var(--border-gold);
    overflow: hidden;
  }

  .card-header {
    background: var(--header-card-bg);
    padding: 10px 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--border-gold);
  }

  .badge {
    background: var(--primary);
    color: #fff;
    padding: 3px 12px;
    border-radius: 20px;
    font-size: 0.82rem;
    font-weight: 600;
  }

  .pann-tag {
    font-size: 0.8rem;
    color: #d97706;
    font-weight: 700;
  }

  .padal-box {
    padding: 16px;
    font-weight: 600;
    font-size: 0.98rem;
    color: var(--padal-text);
    border-bottom: 1px dashed #f59e0b;
  }

  .vilakkam-box {
    padding: 15px 16px;
    background-color: var(--vilakkam-bg);
    font-size: 0.94rem;
    color: var(--vilakkam-text);
  }

  .vilakkam-label {
    display: inline-block;
    background: #dbeafe;
    color: #1e40af;
    font-size: 0.78rem;
    font-weight: 700;
    padding: 2px 8px;
    border-radius: 6px;
    margin-bottom: 6px;
  }

  .card-actions {
    display: flex;
    gap: 10px;
    padding: 10px 16px;
    background: var(--card-bg);
    border-top: 1px solid var(--border-gold);
    justify-content: space-between;
  }

  .action-btn {
    flex: 1;
    padding: 8px 12px;
    border: none;
    border-radius: 8px;
    font-family: inherit;
    font-size: 0.84rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    transition: opacity 0.2s;
  }

  .action-btn:active {
    opacity: 0.8;
  }

  .audio-btn {
    background-color: #fef3c7;
    color: #92400e;
    border: 1px solid #f59e0b;
  }

  .audio-btn.playing {
    background-color: #dc2626;
    color: #ffffff;
    border-color: #dc2626;
  }

  .wa-btn {
    background-color: #16a34a;
    color: #ffffff;
  }

  .prepared-by-card {
    max-width: 800px;
    margin: 30px auto 10px;
    padding: 0 15px;
  }

  .author-box {
    background: linear-gradient(135deg, #fffbeb 0%, #fef3c7 100%);
    border: 2px solid #f59e0b;
    border-radius: 16px;
    padding: 20px;
    text-align: center;
    box-shadow: 0 4px 12px rgba(217, 119, 6, 0.15);
    color: #1f2937;
  }

  body.dark-mode .author-box {
    background: linear-gradient(135deg, #1f2937 0%, #291d1e 100%);
    color: #f9fafb;
    border-color: #b45309;
  }

  .author-title {
    font-size: 0.82rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #b45309;
    font-weight: 700;
    margin-bottom: 6px;
  }

  body.dark-mode .author-title {
    color: #fbbf24;
  }

  .author-name {
    font-size: 1.15rem;
    font-weight: 700;
    color: #800020;
    margin-bottom: 4px;
  }

  body.dark-mode .author-name {
    color: #fca5a5;
  }

  .author-org {
    font-size: 0.98rem;
    font-weight: 600;
    margin-bottom: 10px;
  }

  .author-contact {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
    font-size: 0.88rem;
  }

  .author-contact a {
    text-decoration: none;
    background: #800020;
    color: #ffffff;
    padding: 6px 14px;
    border-radius: 20px;
    font-weight: 600;
  }

  .blessings {
    text-align: center;
    margin-top: 20px;
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--text-muted);
  }

  @media (max-width: 480px) {
    header h1 { font-size: 1.28rem; }
    .padal-box { font-size: 0.93rem; }
    .vilakkam-box { font-size: 0.89rem; }
    .action-btn { font-size: 0.8rem; padding: 8px 6px; }
  }
</style>
</head>
<body>

<header>
  <div class="top-bar">
    <button class="dark-toggle" id="darkModeBtn" onclick="toggleDarkMode()">🌙 Dark Mode</button>
  </div>
  <h1>🕉️ திருவாலங்காட்டு மூத்த திருப்பதிகம்</h1>
  <p>காரைக்கால் அம்மையார் அருளியது • 11-ஆம் திருமுறை (22 பாடல்கள்)</p>
</header>

<div class="controls">
  <input type="text" id="searchInput" class="search-box" placeholder="🔍 பாடல் வரி அல்லது விளக்கத்தைத் தேடுக..." onkeyup="filterCards()">
  <div class="tabs">
    <button class="tab-btn active" onclick="filterPathigam('all', this)">அனைத்தும் (22)</button>
    <button class="tab-btn" onclick="filterPathigam('p1', this)">பதிகம் 1 (1-11)</button>
    <button class="tab-btn" onclick="filterPathigam('p2', this)">பதிகம் 2 (12-22)</button>
  </div>
</div>

<div class="container" id="contentContainer">

  <div class="section-title pathigam-header" data-group="p1">முதல் பதிகம் (பண்: நைவளம்)</div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 1</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      கொங்கை திரங்கி நரம்பெ ழுந்து குண்டுகண் வெண்பற் குழிவ யிற்றுப்<br>பங்கி சிவந்திரு பற்கள் நீண்டு பரடுயர் நீள்கணைக் காலோர் பெண்பேய்<br>தங்கி யலறி யுலறு காட்டில் தாழ்சடை எட்டுத் திசையும் வீசி<br>அங்கங் குளிர்ந்தன லாடும் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      சுருங்கிய மார்பும், வெளியே தெரியும் நரம்புகளும், குழி விழுந்த கண்களும், வெண்ணிறப் பற்களும், ஒட்டிய வயிறும், செம்பட்டைத் தலைமுடியும், நீண்ட கணுக்கால்களும் கொண்ட பெண் பேய் தங்கி அலறும் சுடுகாட்டில், நீண்ட சடைமுடி எட்டுத் திசைகளிலும் வீசும்படி, உள்ளமும் உடலும் குளிர்ந்து கையில் நெருப்பை ஏந்தி எங்கள் தந்தை சிவபெருமான் நடனமாடும் இடம் திருவாலங்காடு ஆகும்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 2</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      கள்ளிக் கவட்டிடைக் காலை நீட்டிக் கடைக்கொள்ளி வாங்கி மசித்து மையை<br>விள்ள எழுதி வெடுவெ டென்ன நக்கு வெருண்டு விலங்கு பார்த்துத்<br>துள்ளிச் சுடலைச் சுடுபி ணத்தீச் சுட்டிட முற்றுஞ் சுளிந்து பூழ்தி<br>அள்ளி அவிக்கநின் றாடும் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      கள்ளிச் செடியின் கிளைகளுக்கு இடையே காலை நீட்டி அமர்ந்துள்ள பேய், எரியும் கொள்ளிக்கட்டையை எடுத்து மசித்துத் தன் கண்களுக்கு மையாகத் தீட்டிக்கொள்கிறது. பயத்துடன் விலங்குகளைப் பார்த்து, எரியும் பிணத்தின் தீ தன்னைச் சுடுவதால் சினங்கொண்டு புழுதியை அள்ளி வீசி அணைக்கிறது. இத்தகைய சுடுகாட்டில் எங்கள் அப்பன் நின்று ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 3</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      வாகை விரிந்து வெண்ணெற் றொலிப்ப மயங்கிருள் கூர்நடு நாளையாங்கே<br>கூகையொ டாண்டலை பாட ஆந்தை கோடதன் மேற்குதித் தோடவீசி<br>ஈகை படர்தொடர் கள்ளி நீழல் ஈமம் இடுசுடு காட்டகத்தே<br>ஆகங் குளிர்ந்தனல் ஆடும் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      நள்ளிரவு இருளில் வாகை மரத்தின் காய்ந்த நெற்றுகள் சத்தமிட, கோட்டானும் ஆண்டலைப் பறவையும் கூவுகின்றன. ஆந்தை மரக்கிளைகளின் மேல் குதித்து ஓடுகிறது. ஈகைக் கொடியும் கள்ளிச் செடியும் படர்ந்த நிழலில் பிணங்களை எரிக்கும் சுடுகாட்டில், திருமேனி குளிரக் கையில் தீயை ஏந்தி எங்கள் தந்தை ஆலங்காட்டில் ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 4</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      குண்டில் ஓமக் குழிசோற்றை வாங்கிக் குறுநரி தின்ன அதனை முன்னே<br>கண்டிலோம் என்று கனன்று பேய்கள் கையடித் தோடிடு காடரங்கா<br>மண்டலம் நின்றங் குளாளம் இட்டு வாதித்து வீசி எடுத்தபாதம்<br>அண்டம் உறநிமிர்ந் தாடும் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      பிணத்திற்குச் சடங்கு செய்யும்போது ஓமக் குழியில் இடப்பட்ட சோற்றைக் குறுநரி எடுத்துத் தின்கிறது. "இதை நாம் முன்பே பார்க்காமல் விட்டுவிட்டோமே!" என்று பேய்கள் கோபத்துடன் கைகொட்டி ஓடுகின்றன. அத்தகைய சுடுகாட்டை அரங்கமாகக் கொண்டு, சிவபெருமான் தன் திருவடியை அண்டம் முட்டும்படி உயரத் தூக்கி ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 5</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      விழுது நிணத்தை விழுங்கி யிட்டு வெண்தலை மாலை விரவப் பூட்டிக்<br>கழுதுதன் பிள்ளையைக் காளி யென்று பேரிட்டுச் சீருடைத் தாவளர்த்துப்<br>புழுதி துடைத்து முலைகொ டுத்துப் போயின தாயை வரவு காணா<br>தழுதுறங் கும்புறங் காட்டில் ஆடும் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      கொழுப்புச் சதையை விழுங்கிவிட்டு, மண்டையோட்டு மாலையை அணிந்துள்ள தாய்ப் பேய், தன் குழந்தைக்கு 'காளி' என்று பெயரிட்டுச் சீராட்டி வளர்க்கிறது. புழுதியைத் துடைத்துப் பாலூட்டிவிட்டு இரை தேடச் சென்ற தாய் திரும்பி வராததால், அக்குழந்தை அழுது கொண்டே உறங்கும் புறங்காட்டில் எங்கள் தந்தை ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 6</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      பட்டடி நெட்டுகிர்ப் பாறு காற்பேய் பருந்தொடு கூகை பகண்டை ஆந்தை<br>குட்டியிட முட்டை கூகை பேய்கள் குறுநரி சென்றணங் காடுகாட்டில்<br>பிட்டடித் துப்புறங் காட்டில் இட்ட பிணத்தினைப் பேரப் புரட்டி ஆங்கே<br>அட்டமே பாயநின் றாடும் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      அகன்ற பாதங்களும் நீண்ட நகங்களும் கொண்ட பேய்களோடு பருந்து, கூகை, பகண்டை, ஆந்தை ஆகிய பறவைகள் குட்டியிட்டும் முட்டையிட்டும் வாழ்கின்றன. குறுநரிகளும் பேய்களும் நடமாடும் அக்காட்டில், சுடுகாட்டில் போடப்பட்ட பிணங்களைப் புரட்டிப் போட்டு, எட்டுத் திசைகளிலும் பரவும்படி எங்கள் தந்தை நின்று ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 7</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      சுழலும் அழல்விழிக் கொள்ளி வாய்ப்பேய் சூழ்ந்து துணங்கையிட் டோடி ஆடித்<br>தழலுள் எரியும் பிணத்தை வாங்கித் தான்தடி தின்றணங் காடுகாட்டில்<br>கழல்ஒலி ஓசைச் சிலம்பொ லிப்பக் காலுயர் வட்டணை இட்டு நட்டம்<br>அழல்உமிழ்ந் தோரி கதிக்க ஆடும் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      நெருப்புப் போல் சுழலும் கண்களை உடைய கொள்ளிவாய்ப் பேய்கள் கூட்டமாகச் சேர்ந்து 'துணங்கை' கூத்தாடுகின்றன. எரியும் தீயிலிருந்து பிணத்தை இழுத்துத் தின்னும் அக்காட்டில், காலில் அணிந்த வீரக்கழலும் சிலம்பும் ஒலிக்க, காலை உயரத் தூக்கி வட்டமாகச் சுழன்று சிவபெருமான் ஆடுகிறார்; அப்போது நெருப்பை உமிழும் நரிகள் திகைத்து நிற்கின்றன.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 8</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      நாடும் நகரும் திரிந்து சென்று நன்னெறி நாடி நயந்தவரை<br>மூடி முதுபிணத் திட்ட மாடே முன்னிய பேய்க்கணம் சூழச் சூழக்<br>காடுங் கடலும் மலையும் மண்ணும் விண்ணுஞ் சுழல அனல்கை யேந்தி<br>ஆடும் அரவப் புயங்கன் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      நாட்டிலும் நகரத்திலும் வாழ்ந்து, நல்லறங்களைத் தேடி வாழ்ந்தவர்கள் இறந்தபின் அவர்களின் பிணங்களை மூடிய சுடுகாட்டில் பேய்க் கூட்டங்கள் சூழ்ந்துள்ளன. அங்கே காடும், கடலும், மலையும், மண்ணும், விண்ணும் சுழலும்படி கையில் அனலை ஏந்தி, பாம்பை அணிகலனாகப் பூண்ட எங்கள் தந்தை ஆலங்காட்டில் ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 9</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      துத்தங் கைக்கிளை விளரி தாரம் உழைஇளி ஓசைபண் கெழுமப்பாடிச்<br>சச்சரி கொக்கரை தக்கை யோடு தகுணிதம் துந்துபி தாளம் வீணை<br>மத்தளங் கரடிகை வன்கை மென்றோல் தமருகங் குடமுழா மொந்தை வாசித்<br>தத்தனை விரவினோ டாடும் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      துத்தம், கைக்கிளை, விளரி, தாரம், உழை, இளி ஆகிய இசைச் சுரங்கள் பண்களோடு பொருந்தப் பாடப்படுகின்றன. சச்சரி, கொக்கரை, தக்கை, தகுணிதம், துந்துபி, தாளம், வீணை, மத்தளம், கரடிகை, உடுக்கை (தமருகம்), குடமுழா, மொந்தை ஆகிய 12 வாத்தியங்கள் இசைக்கப்பட, அவற்றோடு இணைந்து எங்கள் தந்தை ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 10</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      புந்தி கலங்கி மதிம யங்கி இறந்தவ ரைப்புறங் காட்டில் இட்டுச்<br>சந்தியில் வைத்துக் கடமை செய்து தக்கவர் இட்டசெந் தீவி ளக்கா<br>முந்தி அமரர் முழவின் ஓசை திசைகது வச்சிலம் பார்க்க ஆர்க்க<br>அந்தியில் மாநடம் ஆடும் எங்கள் அப்ப னிடந்திரு ஆலங் காடே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      உறவினர் இறந்ததால் மனம் கலங்கி அறிவு மயங்கியவர்கள், பிணத்தைச் சுடுகாட்டில் கொண்டு வந்து இறுதிச் சடங்குகளைச் செய்து எரியூட்டுகின்றனர். அந்தச் சிதைத் தீயே விளக்காக ஒளிர, தேவர்கள் முழக்கும் முரசின் ஓசை எட்டுத் திசைகளிலும் எதிரொலிக்க, மாலைப் பொழுதில் (அந்தியில்) எங்கள் தந்தை பெருநடனம் ஆடுகிறார்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio(this)">🔊 கேட்க</button>
      <button class="action-btn wa-btn" onclick="shareWhatsApp(this)">📲 WhatsApp-ல் பகிர்க</button>
    </div>
  </div>

  <div class="card" data-group="p1">
    <div class="card-header">
      <span class="badge">பாடல் 11 (திருக்கடைக்காப்பு)</span>
      <span class="pann-tag">பண்: நைவளம்</span>
    </div>
    <div class="padal-box">
      ஒப்பினை இல்லவன் பேய்கள் கூடி ஒன்றினை ஒன்றடித் தொக்க லித்துப்<br>பப்பினை யிட்டுப் பகண்டை யாடப் பாடிருந் தந்நரி யாழ்அ மைப்ப<br>அப்பனை அணிதிரு ஆலங் காட்டுள் அடிகளைச் செடிதலைக் காரைக் காற்பேய்<br>செப்பிய செந்தமிழ் பத்தும் வல்லார் சிவகதி சேர்ந்தின்பம் எய்து வாரே.
    </div>
    <div class="vilakkam-box">
      <span class="vilakkam-label">விளக்கம்</span><br>
      தனக்கு ஒப்பில்லாத சிவபெருமானுக்காகப் பேய்கள் ஒன்றுகூடித் தாளமிட, பகண்டைப் பறவை பாட, நரி யாழ் போல் ஊளையிட, திருவாலங்காட்டில் ஆடும் எங்கள் தலைவனை, பரட்டைத் தலையுடைய காரைக்கால் பேய் (காரைக்கால் அம்மையார்) பாடிய இச்செந்தமிழ்ப் பாடல்கள் பத்தையும் கற்று வல்லவர்கள் சிவலோகப் பதவியை அடைந்து பேரின்பம் பெறுவார்கள்.
    </div>
    <div class="card-actions">
      <button class="action-btn audio-btn" onclick="toggleAudio
