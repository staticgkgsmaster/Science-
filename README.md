<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STATIC GK GS MASTER - General Science Hard MCQ</title>
<style>
  body { font-family: -apple-system, BlinkMacSystemFont, sans-serif; background: #0a1120; color: #fff; margin: 0; padding: 16px; }
  .header { text-align: left; max-width: 540px; margin: 0 auto 16px; }
  .brand { font-size: 13px; color: #8b9bb4; font-weight: 700; letter-spacing: 0.5px; }
  .tg-link { color: #38bdf8; text-decoration: none; font-size: 14px; display: block; margin: 4px 0 10px; }
  .card { background: #131c31; border-top: 4px solid #f59e0b; border-radius: 14px; padding: 20px; max-width: 540px; margin: 0 auto; box-shadow: 0 10px 25px rgba(0,0,0,0.4); }
  h2 { text-align: center; color: #93c5fd; margin-top: 0; font-size: 20px; }
  .sub { text-align: center; color: #94a3b8; font-size: 13px; margin-bottom: 18px; }
  .btn-start { width: 100%; background: #f59e0b; color: #fff; border: none; border-radius: 10px; padding: 14px; font-size: 16px; font-weight: 700; cursor: pointer; margin-bottom: 12px; }
  .btn-start span, .btn-practice span { display: block; font-size: 11px; font-weight: 400; margin-top: 4px; opacity: 0.95; }
  .btn-practice { width: 100%; background: #172544; color: #fff; border: 1px solid #2d4373; border-radius: 10px; padding: 14px; font-size: 16px; font-weight: 700; cursor: pointer; margin-bottom: 18px; }
  .lang-toggle { display: flex; justify-content: center; gap: 8px; }
  .lang-btn { background: #1e293b; color: #94a3b8; border: 1px solid #334155; padding: 7px 18px; border-radius: 8px; cursor: pointer; font-weight: 600; }
  .lang-btn.active { background: #2563eb; color: #fff; border-color: #2563eb; }
  .hidden { display: none; }
  .opt { display: block; width: 100%; text-align: left; background: #1e293b; color: #e2e8f0; border: 1px solid #334155; padding: 12px; border-radius: 8px; margin: 8px 0; cursor: pointer; font-size: 14px; line-height: 1.4; }
  .opt.correct { background: #14532d; border-color: #22c55e; }
  .opt.wrong { background: #7f1d1d; border-color: #ef4444; }
  .opt.selected { border-color: #f59e0b; background: #292524; }
  .exp { background: #0f172a; border-left: 3px solid #38bdf8; padding: 10px; margin-top: 10px; font-size: 13px; color: #cbd5e1; border-radius: 4px; line-height: 1.5; }
  .top-bar { display: flex; justify-content: space-between; font-size: 13px; color: #fbbf24; margin-bottom: 12px; font-weight: 600; }
  .nav-row { display: flex; gap: 10px; margin-top: 14px; }
  .btn-prev { width: 40%; background: #334155; color: #fff; border: none; border-radius: 10px; padding: 14px; font-size: 15px; font-weight: 600; cursor: pointer; }
  .review-box { background: #0f172a; border: 1px solid #1e293b; border-radius: 10px; padding: 14px; margin-top: 14px; font-size: 13.5px; line-height: 1.5; }
  .badge-ok { color: #4ade80; font-weight: 700; }
  .badge-no { color: #f87171; font-weight: 700; }
  .badge-skip { color: #94a3b8; font-weight: 700; }
</style>
</head>
<body>
<div class="header">
  <div class="brand">STATIC GK GS MASTER</div>
  <a class="tg-link" href="https://t.me/staticgkgsmaster" target="_blank">t.me/staticgkgsmaster</a>
</div>

<div id="home-screen" class="card">
  <h2>General Science Hard MCQ – Set 1</h2>
  <div class="sub">20 Questions · 10 Minutes · No Negative Marking</div>
  <button class="btn-start" onclick="startQuiz('test')">Start Test<span>10 minutes · timer · submit · full result & explanation</span></button>
  <button class="btn-practice" onclick="startQuiz('practice')">Practice Mode<span>no timer · answer and explanation instantly</span></button>
  <div class="lang-toggle">
    <button id="btn-en" class="lang-btn active" onclick="setLang('en')">English</button>
    <button id="btn-hi" class="lang-btn" onclick="setLang('hi')">हिंदी</button>
  </div>
</div>

<div id="quiz-screen" class="card hidden">
  <div class="top-bar">
    <span id="q-count">Q 1/20</span>
    <span id="timer">10:00</span>
  </div>
  <div id="q-text" style="font-size:15.5px; font-weight:600; margin-bottom:12px; line-height:1.5; white-space:pre-line;"></div>
  <div id="options"></div>
  <div id="explanation" class="exp hidden"></div>
  <div class="nav-row">
    <button id="prev-btn" class="btn-prev" onclick="prevQuestion()">Previous</button>
    <button id="next-btn" class="btn-start" style="margin-bottom:0;" onclick="nextQuestion()">Next</button>
  </div>
</div>

<div id="result-screen" class="card hidden">
  <h2>Test Result & Solutions</h2>
  <div id="score-summary" style="text-align:center; background:#0f172a; padding:14px; border-radius:10px; margin-bottom:14px;"></div>
  <div id="solutions-list"></div>
  <button class="btn-start" style="margin-top:16px;" onclick="location.reload()">Restart Test</button>
</div>

<script>
const questions = [
  {
    en: "Which phenomenon is responsible for the brilliant sparkle of a cut diamond?",
    hi: "तराशे गए हीरे की अत्यधिक चमक के लिए कौन-सी प्रकाशीय घटना उत्तरदायी है?",
    opts_en: ["(a) Diffraction of light", "(b) Total Internal Reflection", "(c) Polarization of light", "(d) Scattering of light"],
    opts_hi: ["(a) प्रकाश का विवर्तन", "(b) पूर्ण आंतरिक परावर्तन", "(c) प्रकाश का ध्रुवण", "(d) प्रकाश का प्रकीर्णन"],
    ans: 1,
    exp_en: "Diamond has a very high refractive index (~2.42) and a small critical angle (~24.4°), causing light entering it to undergo multiple Total Internal Reflections.",
    exp_hi: "हीरे का अपवर्तनांक अत्यधिक (~2.42) तथा क्रांतिक कोण बहुत कम (~24.4°) होता है, जिससे अंदर प्रवेश करने वाला प्रकाश बार-बार पूर्ण आंतरिक परावर्तित होकर चमक उत्पन्न करता है।"
  },
  {
    en: "When a body is taken from the Earth's equator to the poles, its weight:",
    hi: "जब किसी पिंड को पृथ्वी की भूमध्य रेखा से ध्रुवों की ओर ले जाया जाता है, तो उसका भार:",
    opts_en: ["(a) Decreases", "(b) Increases", "(c) Remains unchanged", "(d) Becomes zero at the poles"],
    opts_hi: ["(a) घटता है", "(b) बढ़ता है", "(c) अपरिवर्तित रहता है", "(d) ध्रुवों पर शून्य हो जाता है"],
    ans: 1,
    exp_en: "Acceleration due to gravity (g) is minimum at the equator and maximum at the poles due to Earth's oblate shape and rotation; hence weight (W = mg) increases.",
    exp_hi: "पृथ्वी के चपटे आकार और घूर्णन के कारण गुरुत्वीय त्वरण (g) का मान भूमध्य रेखा पर न्यूनतम तथा ध्रुवों पर अधिकतम होता है, इसलिए भार (W = mg) बढ़ता है।"
  },
  {
    en: "Which of the following instruments is used to measure the relative density of liquids?",
    hi: "द्रवों के आपेक्षिक घनत्व (Relative Density) को मापने के लिए निम्नलिखित में से किस यंत्र का उपयोग किया जाता है?",
    opts_en: ["(a) Hygrometer", "(b) Hydrometer", "(c) Pyrometer", "(d) Bolometer"],
    opts_hi: ["(a) हाइग्रोमीटर", "(b) हाइड्रोमीटर", "(c) पाइरोमीटर", "(d) बोलोमीटर"],
    ans: 1,
    exp_en: "Hydrometer works on Archimedes' principle to measure relative density of liquids, whereas Hygrometer measures atmospheric humidity.",
    exp_hi: "हाइड्रोमीटर आर्किमिडीज के सिद्धांत पर कार्य करते हुए द्रवों का आपेक्षिक घनत्व मापता है, जबकि हाइग्रोमीटर वायुमंडलीय आर्द्रता मापता है।"
  },
  {
    en: "In a nuclear reactor, which of the following is commonly used as a 'Moderator' to slow down fast-moving neutrons?",
    hi: "नाभिकीय रिएक्टर में तीव्र गति वाले न्यूट्रॉनों की गति को धीमा करने के लिए 'मंदक' (Moderator) के रूप में सामान्यतः किसका उपयोग किया जाता है?",
    opts_en: ["(a) Liquid Sodium", "(b) Cadmium rods", "(c) Heavy Water (D₂O)", "(d) Boron carbide"],
    opts_hi: ["(a) द्रव सोडियम", "(b) कैडमियम की छड़ें", "(c) भारी जल (D₂O)", "(d) बोरॉन कार्बाइड"],
    ans: 2,
    exp_en: "Heavy water (D₂O) and graphite act as moderators to slow down neutrons, whereas Cadmium and Boron rods act as control rods to absorb neutrons.",
    exp_hi: "भारी जल (D₂O) और ग्रेफाइट न्यूट्रॉनों की गति धीमी करने वाले मंदक हैं, जबकि कैडमियम और बोरॉन की छड़ें न्यूट्रॉन अवशोषित करने वाली नियंत्रक छड़ें हैं।"
  },
  {
    en: "Which acid is present in ant stings and nettle leaves, causing a burning sensation?",
    hi: "चींटी के डंक और बिच्छू-बूटी (Nettle) की पत्तियों में कौन-सा अम्ल पाया जाता है, जिससे जलन होती है?",
    opts_en: ["(a) Ethanoic acid", "(b) Methanoic acid", "(c) Tartaric acid", "(d) Oxalic acid"],
    opts_hi: ["(a) एथेनोइक अम्ल", "(b) मेथेनोइक अम्ल", "(c) टार्टरिक अम्ल", "(d) ऑक्सैलिक अम्ल"],
    ans: 1,
    exp_en: "Methanoic acid (commonly known as Formic acid, HCOOH) is injected by ant stings and nettle hair, causing pain and irritation.",
    exp_hi: "मेथेनोइक अम्ल (जिसे सामान्यतः फॉर्मिक अम्ल, HCOOH कहते हैं) चींटी के डंक और नेटल के रोम में पाया जाता है।"
  },
  {
    en: "Aqua Regia, capable of dissolving noble metals like gold and platinum, is a freshly prepared mixture of:",
    hi: "अम्लराज (Aqua Regia), जो सोना और प्लैटिनम जैसी उत्कृष्ट धातुओं को गलाने में सक्षम है, किसका ताजा मिश्रण होता है?",
    opts_en: ["(a) Conc. HCl and Conc. HNO₃ in 3:1 ratio", "(b) Conc. HCl and Conc. HNO₃ in 1:3 ratio", "(c) Conc. H₂SO₄ and Conc. HCl in 3:1 ratio", "(d) Conc. HNO₃ and Conc. H₂SO₄ in 1:3 ratio"],
    opts_hi: ["(a) सांद्र HCl और सांद्र HNO₃ (3:1 अनुपात में)", "(b) सांद्र HCl और सांद्र HNO₃ (1:3 अनुपात में)", "(c) सांद्र H₂SO₄ और सांद्र HCl (3:1 अनुपात में)", "(d) सांद्र HNO₃ और सांद्र H₂SO₄ (1:3 अनुपात में)"],
    ans: 0,
    exp_en: "Aqua Regia consists of 3 parts concentrated Hydrochloric acid (HCl) and 1 part concentrated Nitric acid (HNO₃) by volume.",
    exp_hi: "अम्लराज (Aqua Regia) आयतन के अनुसार 3 भाग सांद्र हाइड्रोक्लोरिक अम्ल (HCl) और 1 भाग सांद्र नाइट्रिक अम्ल (HNO₃) का मिश्रण होता है।"
  },
  {
    en: "Which of the following is used as a fire-extinguishing agent in electrical fires because it is a non-conductor of electricity?",
    hi: "विद्युत उपकरणों में लगी आग बुझाने के लिए किसका उपयोग किया जाता है क्योंकि यह विद्युत का कुचालक होता है?",
    opts_en: ["(a) Sodium bicarbonate solution", "(b) Carbon tetrachloride (Pyrene)", "(c) Dilute sulphuric acid", "(d) Aqueous foam"],
    opts_hi: ["(a) सोडियम बाइकार्बोनेट विलयन", "(b) कार्बन टेट्राक्लोराइड (पाइरीन)", "(c) तनु सल्फ्यूरिक अम्ल", "(d) जलीय झाग (Foam)"],
    ans: 1,
    exp_en: "Carbon tetrachloride (CCl₄), sold commercially as Pyrene, produces dense non-flammable vapors that smother electrical fires without conducting electricity.",
    exp_hi: "कार्बन टेट्राक्लोराइड (CCl₄), जिसे व्यापारिक रूप से पाइरीन कहा जाता है, विद्युत का कुचालक होने के कारण बिजली की आग बुझाने में प्रयुक्त होता है।"
  },
  {
    en: "Galvanization protects iron from rusting by coating it with a thin layer of:",
    hi: "गैल्वनीकरण (Galvanization) प्रक्रिया में लोहे को जंग लगने से बचाने के लिए उस पर किसकी पतली परत चढ़ाई जाती है?",
    opts_en: ["(a) Tin", "(b) Zinc", "(c) Nickel", "(d) Chromium"],
    opts_hi: ["(a) टिन", "(b) जस्ता (Zinc)", "(c) निकेल", "(d) क्रोमियम"],
    ans: 1,
    exp_en: "Zinc is more reactive than iron and undergoes sacrificial oxidation first, protecting the underlying iron even if the coating is scratched.",
    exp_hi: "जस्ता (Zinc) लोहे की तुलना में अधिक क्रियाशील होता है, इसलिए परत खुरच जाने पर भी यह स्वयं ऑक्सीकृत होकर लोहे को जंग से बचाए रखता है।"
  },
  {
    en: "Which cell organelle contains its own circular DNA and 70S ribosomes, and is known as a 'semi-autonomous organelle'?",
    hi: "किस कोशिकांग में स्वयं का वृत्ताकार DNA और 70S राइबोसोम पाया जाता है, तथा इसे 'अर्ध-स्वायत्त कोशिकांग' कहा जाता है?",
    opts_en: ["(a) Golgi Apparatus", "(b) Lysosome", "(c) Mitochondria", "(d) Endoplasmic Reticulum"],
    opts_hi: ["(a) गॉल्जीकाय", "(b) लाइसोसोम", "(c) माइटोकॉन्ड्रिया", "(d) अंतःप्रद्रव्यी जालिका"],
    ans: 2,
    exp_en: "Both Mitochondria and Chloroplasts possess their own circular DNA and 70S ribosomes, allowing them to synthesize some of their own proteins.",
    exp_hi: "माइटोकॉन्ड्रिया और हरितलवक दोनों में स्वयं का वृत्ताकार DNA तथा 70S राइबोसोम होता है, जिससे वे अपने कुछ प्रोटीन स्वयं बना सकते हैं।"
  },
  {
    en: "Which hormone is responsible for the 'Fight or Flight' response during emergency situations in humans?",
    hi: "मनुष्य में आपातकालीन स्थितियों के दौरान 'लड़ो या उड़ो' (Fight or Flight) प्रतिक्रिया के लिए कौन-सा हार्मोन उत्तरदायी है?",
    opts_en: ["(a) Thyroxine", "(b) Adrenaline", "(c) Insulin", "(d) Melatonin"],
    opts_hi: ["(a) थायरॉक्सिन", "(b) एड्रीनलीन", "(c) इंसुलिन", "(d) मेलाटोनिन"],
    ans: 1,
    exp_en: "Adrenaline (epinephrine), secreted by the adrenal medulla, increases heart rate, blood pressure, and blood glucose during stress or emergencies.",
    exp_hi: "अधिवृक्क मध्यांश (Adrenal medulla) से स्रावित एड्रीनलीन हार्मोन आपातकाल में हृदय गति, रक्तचाप और शर्करा स्तर बढ़ाकर शरीर को तैयार करता है।"
  },
  {
    en: "Deficiency of which vitamin leads to 'Megaloblastic Anemia' and neural tube defects during pregnancy?",
    hi: "किस विटामिन की कमी से 'मेगालोब्लास्टिक एनीमिया' तथा गर्भावस्था के दौरान न्यूरल ट्यूब दोष होता है?",
    opts_en: ["(a) Vitamin B1 (Thiamine)", "(b) Vitamin B6 (Pyridoxine)", "(c) Vitamin B9 (Folic Acid)", "(d) Vitamin K (Phylloquinone)"],
    opts_hi: ["(a) विटामिन B1 (थायमीन)", "(b) विटामिन B6 (पाइरिडॉक्सिन)", "(c) विटामिन B9 (फोलिक अम्ल)", "(d) विटामिन K (फिलोक्विनोन)"],
    ans: 2,
    exp_en: "Vitamin B9 (Folate / Folic Acid) is essential for DNA synthesis and red blood cell maturation; its deficiency causes megaloblastic anemia.",
    exp_hi: "विटामिन B9 (फोलिक अम्ल) DNA संश्लेषण और लाल रक्त कणिकाओं के निर्माण के लिए अनिवार्य है; इसकी कमी से मेगालोब्लास्टिक एनीमिया होता है।"
  },
  {
    en: "In human blood circulation, which blood vessel carries oxygenated blood from the lungs to the left atrium of the heart?",
    hi: "मानव रक्त परिसंचरण में कौन-सी रक्त वाहिनी फेफड़ों से ऑक्सीजन युक्त रक्त को हृदय के बाएं आलिंद तक ले जाती है?",
    opts_en: ["(a) Pulmonary Artery", "(b) Pulmonary Vein", "(c) Superior Vena Cava", "(d) Aorta"],
    opts_hi: ["(a) फुफ्फुस धमनी (Pulmonary Artery)", "(b) फुफ्फुस शिरा (Pulmonary Vein)", "(c) महाशिरा (Superior Vena Cava)", "(d) महाधमनी (Aorta)"],
    ans: 1,
    exp_en: "Pulmonary veins are the only veins in the adult human body that carry oxygenated blood, transporting it from the lungs to the left atrium.",
    exp_hi: "फुफ्फुस शिराएं (Pulmonary veins) शरीर की एकमात्र शिराएं हैं जो शुद्ध (ऑक्सीजन युक्त) रक्त को फेफड़ों से बाएं आलिंद में लाती हैं।"
  },
  {
    en: "Why does the sky appear black instead of blue to an astronaut in outer space?",
    hi: "बाह्य अंतरिक्ष में स्थित किसी अंतरिक्ष यात्री को आकाश नीले के बजाय काला क्यों दिखाई देता है?",
    opts_en: ["(a) Due to absorption of blue light by ozone", "(b) Absence of atmosphere and scattering of light", "(c) High speed of the spacecraft", "(d) Reflection of dark ocean waters"],
    opts_hi: ["(a) ओजोन द्वारा नीले प्रकाश के अवशोषण के कारण", "(b) वायुमंडल की अनुपस्थिति और प्रकाश का प्रकीर्णन न होने के कारण", "(c) अंतरिक्ष यान की अत्यधिक गति के कारण", "(d) गहरे महासागरों के परावर्तन के कारण"],
    ans: 1,
    exp_en: "In outer space, there is no atmosphere or dust particles to scatter sunlight (Rayleigh scattering), so no scattered light reaches the astronaut's eyes.",
    exp_hi: "अंतरिक्ष में वायुमंडल और धूल के कण नहीं होने के कारण सूर्य के प्रकाश का प्रकीर्णन नहीं हो पाता, जिससे आकाश काला दिखाई देता है।"
  },
  {
    en: "Which law of thermodynamics defines 'Temperature' and forms the basis of thermometry?",
    hi: "ऊष्मागतिकी (Thermodynamics) का कौन-सा नियम 'तापमान' को परिभाषित करता है और तापमिति (Thermometry) का आधार बनता है?",
    opts_en: ["(a) Zeroth Law of Thermodynamics", "(b) First Law of Thermodynamics", "(c) Second Law of Thermodynamics", "(d) Third Law of Thermodynamics"],
    opts_hi: ["(a) ऊष्मागतिकी का शून्यवां नियम", "(b) ऊष्मागतिकी का प्रथम नियम", "(c) ऊष्मागतिकी का द्वितीय नियम", "(d) ऊष्मागतिकी का तृतीय नियम"],
    ans: 0,
    exp_en: "The Zeroth Law states that if two systems are each in thermal equilibrium with a third system, they are in thermal equilibrium with each other, defining temperature.",
    exp_hi: "शून्यवें नियम के अनुसार यदि दो निकाय किसी तीसरे निकाय के साथ अलग-अलग तापीय साम्य में हैं, तो वे आपस में भी तापीय साम्य में होंगे; यही तापमान की अवधारणा देता है।"
  },
  {
    en: "Which gas is primarily responsible for the characteristic smell near public urinals due to bacterial decomposition of urea?",
    hi: "यूरिया के जीवाणु अपघटन के कारण सार्वजनिक मूत्रालयों के पास आने वाली विशिष्ट तीक्ष्ण गंध मुख्यतः किस गैस के कारण होती है?",
    opts_en: ["(a) Sulphur dioxide", "(b) Ammonia", "(c) Hydrogen sulphide", "(d) Nitrous oxide"],
    opts_hi: ["(a) सल्फर डाइऑक्साइड", "(b) अमोनिया", "(c) हाइड्रोजन सल्फाइड", "(d) नाइट्रस ऑक्साइड"],
    ans: 1,
    exp_en: "Bacteria break down urea present in urine into pungent-smelling Ammonia (NH₃) gas.",
    exp_hi: "जीवाणु मूत्र में उपस्थित यूरिया का अपघटन करके तीक्ष्ण गंध वाली अमोनिया (NH₃) गैस मुक्त करते हैं।"
  },
  {
    en: "Which isotope of Cobalt is widely used in radiation therapy for the treatment of cancer?",
    hi: "कैंसर के उपचार में विकिरण चिकित्सा (Radiation Therapy) के लिए कोबाल्ट के किस समस्थानिक का व्यापक उपयोग किया जाता है?",
    opts_en: ["(a) Cobalt-58", "(b) Cobalt-59", "(c) Cobalt-60", "(d) Cobalt-62"],
    opts_hi: ["(a) कोबाल्ट-58", "(b) कोबाल्ट-59", "(c) कोबाल्ट-60", "(d) कोबाल्ट-62"],
    ans: 2,
    exp_en: "Cobalt-60 emits high-energy gamma rays that destroy malignant cancer cells in teletherapy.",
    exp_hi: "कोबाल्ट-60 उच्च ऊर्जा वाली गामा किरणें उत्सर्जित करता है, जिनका उपयोग कैंसर कोशिकाओं को नष्ट करने में किया जाता है।"
  },
  {
    en: "In plants, which tissue is responsible for the upward transport of water and dissolved minerals from roots to leaves?",
    hi: "पौधों में जड़ों से पत्तियों तक जल और घुलित खनिज लवणों के ऊर्ध्वमुखी संवहन के लिए कौन-सा ऊतक उत्तरदायी है?",
    opts_en: ["(a) Phloem", "(b) Xylem", "(c) Cambium", "(d) Collenchyma"],
    opts_hi: ["(a) फ्लोएम (Phloem)", "(b) जाइलम (Xylem)", "(c) कैम्बियम (Cambium)", "(d) कॉलेन्काइमा (Collenchyma)"],
    ans: 1,
    exp_en: "Xylem conducts water and minerals unidirectionally upward from roots to aerial parts, while Phloem transports food bidirectionally.",
    exp_hi: "जाइलम जड़ों से पत्तियों तक जल व खनिजों का एकदिशीय संवहन करता है, जबकि फ्लोएम भोजन का द्विदिशीय संवहन करता है।"
  },
  {
    en: "Which part of the human brain regulates body temperature, hunger, thirst, and links the nervous system to the endocrine system via the pituitary gland?",
    hi: "मानव मस्तिष्क का कौन-सा भाग शरीर के तापमान, भूख और प्यास को नियंत्रित करता है तथा पीयूष ग्रंथि के माध्यम से तंत्रिका तंत्र को अंतःस्रावी तंत्र से जोड़ता है?",
    opts_en: ["(a) Cerebellum", "(b) Medulla Oblongata", "(c) Hypothalamus", "(d) Thalamus"],
    opts_hi: ["(a) अनुमस्तिष्क (Cerebellum)", "(b) मेडुला ऑब्लांगेटा", "(c) हाइपोथैलेमस (Hypothalamus)", "(d) थैलेमस (Thalamus)"],
    ans: 2,
    exp_en: "The Hypothalamus acts as the body's thermostat, controls hunger/thirst, and regulates the pituitary gland.",
    exp_hi: "हाइपोथैलेमस शरीर के ताप-नियंत्रक (Thermostat) के रूप में कार्य करता है, भूख-प्यास नियंत्रित करता है और पीयूष ग्रंथि का नियमन करता है।"
  },
  {
    en: "An ultrasonic sound wave has a frequency:",
    hi: "पराश्रव्य ध्वनि तरंगों (Ultrasonic waves) की आवृत्ति होती है:",
    opts_en: ["(a) Less than 20 Hz", "(b) Between 20 Hz and 20,000 Hz", "(c) Greater than 20,000 Hz", "(d) Equal to 0 Hz"],
    opts_hi: ["(a) 20 Hz से कम", "(b) 20 Hz से 20,000 Hz के बीच", "(c) 20,000 Hz से अधिक", "(d) 0 Hz के बराबर"],
    ans: 2,
    exp_en: "Sound waves above 20 kHz (20,000 Hz) are ultrasonic; below 20 Hz are infrasonic; and 20 Hz–20 kHz is the human audible range.",
    exp_hi: "20,000 Hz (20 kHz) से अधिक आवृत्ति वाली तरंगें पराश्रव्य (Ultrasonic), 20 Hz से कम अवश्रव्य (Infrasonic) तथा 20 Hz–20 kHz श्रव्य होती हैं।"
  },
  {
    en: "Which of the following is an example of a 'Thermosetting Plastic' that cannot be softened by heating once molded?",
    hi: "निम्नलिखित में से कौन 'थर्मोसेटिंग प्लास्टिक' का उदाहरण है, जिसे एक बार ढालने के बाद गर्म करके नरम नहीं किया जा सकता?",
    opts_en: ["(a) Polythene", "(b) Polyvinyl Chloride (PVC)", "(c) Bakelite", "(d) Polystyrene"],
    opts_hi: ["(a) पॉलिथीन", "(b) पॉलीविनाइल क्लोराइड (PVC)", "(c) बैकेलाइट (Bakelite)", "(d) पॉलीस्टाइरीन"],
    ans: 2,
    exp_en: "Bakelite and Melamine are thermosetting plastics with cross-linked polymer chains, used in electrical switches and utensil handles.",
    exp_hi: "बैकेलाइट और मेलामाइन थर्मोसेटिंग प्लास्टिक हैं जिनमें क्रॉस-लिंक्ड श्रृंखलाएं होती हैं; इनका उपयोग बिजली के स्विच और बर्तनों के हैंडल बनाने में होता है।"
  }
];

let lang = 'en', mode = 'test', idx = 0, userAns = [], timeLeft = 600, timerId;

function setLang(l) {
  lang = l;
  document.getElementById('btn-en').classList.toggle('active', l === 'en');
  document.getElementById('btn-hi').classList.toggle('active', l === 'hi');
}

function startQuiz(m) {
  mode = m; idx = 0; userAns = new Array(questions.length).fill(null); timeLeft = 600;
  document.getElementById('home-screen').classList.add('hidden');
  document.getElementById('quiz-screen').classList.remove('hidden');
  if (mode === 'test') {
    timerId = setInterval(() => {
      timeLeft--;
      let min = String(Math.floor(timeLeft/60)).padStart(2,'0');
      let sec = String(timeLeft%60).padStart(2,'0');
      document.getElementById('timer').innerText = min + ":" + sec;
      if (timeLeft <= 0) showResult();
    }, 1000);
  } else {
    document.getElementById('timer').innerText = "Practice Mode";
  }
  renderQ();
}

function renderQ() {
  const q = questions[idx];
  document.getElementById('q-count').innerText = `Q ${idx+1}/${questions.length}`;
  document.getElementById('q-text').innerText = lang === 'en' ? q.en : q.hi;
  const optsDiv = document.getElementById('options');
  optsDiv.innerHTML = '';
  const expBox = document.getElementById('explanation');
  expBox.classList.add('hidden');

  const opts = lang === 'en' ? q.opts_en : q.opts_hi;
  opts.forEach((o, i) => {
    const btn = document.createElement('button');
    btn.className = 'opt';
    btn.innerText = o;
    if (userAns[idx] !== null) {
      if (mode === 'practice') {
        btn.disabled = true;
        if (i === q.ans) btn.classList.add('correct');
        else if (i === userAns[idx]) btn.classList.add('wrong');
      } else if (i === userAns[idx]) {
        btn.classList.add('selected');
      }
    }
    btn.onclick = () => selectOpt(i, btn);
    optsDiv.appendChild(btn);
  });

  if (mode === 'practice' && userAns[idx] !== null) {
    expBox.innerText = lang === 'en' ? q.exp_en : q.exp_hi;
    expBox.classList.remove('hidden');
  }

  document.getElementById('prev-btn').style.visibility = idx === 0 ? 'hidden' : 'visible';
  document.getElementById('next-btn').innerText = idx === questions.length - 1 ? "Submit Test" : "Next";
}

function selectOpt(i, btn) {
  const q = questions[idx];
  const all = document.querySelectorAll('.opt');
  userAns[idx] = i;
  if (mode === 'practice') {
    all.forEach(b => b.disabled = true);
    if (i === q.ans) btn.classList.add('correct');
    else { btn.classList.add('wrong'); all[q.ans].classList.add('correct'); }
    const exp = document.getElementById('explanation');
    exp.innerText = lang === 'en' ? q.exp_en : q.exp_hi;
    exp.classList.remove('hidden');
  } else {
    all.forEach(b => b.classList.remove('selected'));
    btn.classList.add('selected');
  }
}

function prevQuestion() {
  if (idx > 0) { idx--; renderQ(); }
}

function nextQuestion() {
  if (idx < questions.length - 1) { idx++; renderQ(); }
  else showResult();
}

function showResult() {
  clearInterval(timerId);
  document.getElementById('quiz-screen').classList.add('hidden');
  document.getElementById('result-screen').classList.remove('hidden');

  let correct = 0, wrong = 0, unattempted = 0;
  questions.forEach((q, i) => {
    if (userAns[i] === null) unattempted++;
    else if (userAns[i] === q.ans) correct++;
    else wrong++;
  });

  document.getElementById('score-summary').innerHTML = `
    <div style="font-size:20px; font-weight:700; color:#fbbf24; margin-bottom:6px;">Score: ${correct} / ${questions.length}</div>
    <div style="font-size:13px; color:#cbd5e1;">
      ✅ Correct: <b>${correct}</b> &nbsp;|&nbsp; ❌ Wrong: <b>${wrong}</b> &nbsp;|&nbsp; ⚪ Skipped: <b>${unattempted}</b><br>
      <span style="color:#94a3b8; font-size:12px;">(No Negative Marking)</span>
    </div>
  `;

  const list = document.getElementById('solutions-list');
  list.innerHTML = '';
  questions.forEach((q, i) => {
    const qTitle = lang === 'en' ? q.en : q.hi;
    const opts = lang === 'en' ? q.opts_en : q.opts_hi;
    const exp = lang === 'en' ? q.exp_en : q.exp_hi;
    const uChoice = userAns[i];

    let statusHtml = '';
    if (uChoice === null) statusHtml = `<span class="badge-skip">Not Attempted</span>`;
    else if (uChoice === q.ans) statusHtml = `<span class="badge-ok">Your Answer: ${opts[uChoice]} (Correct)</span>`;
    else statusHtml = `<span class="badge-no">Your Answer: ${opts[uChoice]} (Wrong)</span>`;

    const div = document.createElement('div');
    div.className = 'review-box';
    div.innerHTML = `
      <div style="font-weight:700; color:#93c5fd; margin-bottom:6px;">Q${i+1}. ${qTitle}</div>
      <div style="margin-bottom:4px;">${statusHtml}</div>
      <div style="color:#4ade80; font-weight:600; margin-bottom:6px;">Correct Answer: ${opts[q.ans]}</div>
      <div class="exp" style="margin-top:6px;"><b>Explanation:</b> ${exp}</div>
    `;
    list.appendChild(div);
  });
}
</script>
</body>
</html>
