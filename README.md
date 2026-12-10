<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Family Income (फैमिली इनकम) - Smart Family Ledger</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans Devanagari & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Devanagari:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- Firebase Compat SDK (App, Auth, Firestore, Analytics for HTML & Android WebView/APK) -->
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-analytics-compat.js"></script>

  <style>
    body {
      font-family: 'Noto Sans Devanagari', 'Inter', sans-serif;
      background-color: #f1f5f9;
      color: #0f172a;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    @keyframes marqueeScroll {
      0% { transform: translateX(0%); }
      100% { transform: translateX(-50%); }
    }
    .animate-marquee {
      display: flex;
      width: max-content;
      animation: marqueeScroll 22s linear infinite;
    }
    .animate-marquee:hover {
      animation-play-state: paused;
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float {
      animation: floatSlow 3s ease-in-out infinite;
    }

    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    ::-webkit-scrollbar-track {
      background: #e2e8f0;
    }
    ::-webkit-scrollbar-thumb {
      background: #94a3b8;
      border-radius: 9999px;
    }

    @media print {
      body * {
        visibility: hidden !important;
      }
      #print-area, #print-area * {
        visibility: visible !important;
      }
      #print-area {
        display: block !important;
        position: absolute !important;
        left: 0 !important;
        top: 0 !important;
        width: 100% !important;
        background: #ffffff !important;
        color: #000000 !important;
        padding: 16px !important;
        margin: 0 !important;
        box-shadow: none !important;
        z-index: 99999 !important;
      }
      .no-print {
        display: none !important;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- TOAST NOTIFICATION CONTAINER -->
  <div id="toast-container" class="fixed top-4 right-4 z-[9999] flex flex-col gap-2 max-w-xs w-full pointer-events-none no-print"></div>

  <!-- DEDICATED PRINT VIEW CONTAINER -->
  <div id="print-area" class="hidden print:block bg-white text-black p-6"></div>

  <!-- PRINT PREVIEW FALLBACK MODAL -->
  <div id="print-preview-modal" class="fixed inset-0 z-[9500] bg-slate-950/80 backdrop-blur-xs hidden items-center justify-center p-3 sm:p-5 no-print">
    <div class="bg-white w-full max-w-2xl rounded-3xl shadow-2xl border border-slate-200 max-h-[92vh] flex flex-col overflow-hidden">
      <div class="bg-slate-900 text-white px-4 py-3.5 flex items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <i class="fa-solid fa-print text-amber-400"></i>
          <h3 id="print-modal-title" class="font-extrabold text-sm sm:text-base">प्रिंट आउट प्रीव्यू (A4 Print Preview)</h3>
        </div>
        <button type="button" onclick="closeModal('print-preview-modal')" class="w-8 h-8 rounded-xl bg-white/15 hover:bg-white/25 text-white flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="print-preview-body" class="p-4 sm:p-6 overflow-y-auto flex-1 bg-slate-100"></div>
      <div class="p-3 sm:p-4 bg-white border-t border-slate-200 grid grid-cols-1 sm:grid-cols-3 gap-2 text-xs font-extrabold">
        <button type="button" onclick="executeBrowserPrint()" class="py-3 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white flex items-center justify-center gap-2 shadow">
          <i class="fa-solid fa-print text-amber-400"></i> Print Now (प्रिंट करें)
        </button>
        <button type="button" onclick="downloadReceiptFile()" class="py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white flex items-center justify-center gap-2 shadow">
          <i class="fa-solid fa-file-arrow-down"></i> डाउनलोड रसीद (Save HTML)
        </button>
        <button type="button" onclick="shareCurrentPrintReceipt()" class="py-3 px-4 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 flex items-center justify-center gap-2 shadow">
          <i class="fa-brands fa-whatsapp text-sm"></i> शेयर / कॉपी करें
        </button>
      </div>
    </div>
  </div>

  <!-- UNIVERSAL EDIT MODAL -->
  <div id="universal-edit-modal" class="fixed inset-0 z-[9200] bg-slate-950/75 backdrop-blur-xs hidden items-center justify-center p-4 no-print">
    <div class="bg-white w-full max-w-lg rounded-3xl p-5 shadow-2xl border border-slate-200 max-h-[90vh] flex flex-col">
      <div class="flex items-center justify-between pb-3 border-b border-slate-200">
        <h3 id="universal-edit-title" class="font-extrabold text-base text-slate-900 flex items-center gap-2">
          <i class="fa-solid fa-pen-to-square text-amber-500"></i> विवरण एडिट करें (Edit Record)
        </h3>
        <button type="button" onclick="closeModal('universal-edit-modal')" class="w-8 h-8 rounded-xl bg-slate-100 text-slate-600 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <form id="universal-edit-form" onsubmit="submitUniversalEdit(event)" class="py-3 overflow-y-auto flex-1 space-y-3 text-xs"></form>
    </div>
  </div>

  <!-- VOICE MIC MODAL -->
  <div id="voice-mic-modal" class="fixed inset-0 z-[9300] bg-slate-950/80 backdrop-blur-xs hidden items-center justify-center p-4 no-print">
    <div class="bg-white w-full max-w-md rounded-3xl p-5 shadow-2xl border border-slate-200 text-center">
      <div class="flex items-center justify-between pb-2 border-b border-slate-100">
        <span class="text-xs font-extrabold text-rose-600 flex items-center gap-1.5">
          <i class="fa-solid fa-microphone-lines"></i> माइक / बोलकर टाइपिंग (Voice Typing)
        </span>
        <button type="button" onclick="stopVoiceMicModal()" class="w-7 h-7 rounded-lg bg-slate-100 text-slate-600 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="py-4">
        <div id="mic-pulse-circle" class="w-20 h-20 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto text-3xl shadow-inner">
          <i class="fa-solid fa-microphone"></i>
        </div>
        <div id="mic-status-text" class="font-extrabold text-sm text-slate-900 mt-3">माइक तैयार है — बोलना शुरू करें</div>
        <div class="flex justify-center gap-2 mt-2">
          <button type="button" onclick="setVoiceLang('hi-IN')" id="vlang-hi" class="px-3 py-1 rounded-full text-[11px] font-extrabold bg-emerald-600 text-white">हिंदी (hi-IN)</button>
          <button type="button" onclick="setVoiceLang('en-IN')" id="vlang-en" class="px-3 py-1 rounded-full text-[11px] font-extrabold bg-slate-100 text-slate-700">English (en-IN)</button>
          <button type="button" onclick="restartSpeechRecognition()" class="px-3 py-1 rounded-full text-[11px] font-extrabold bg-rose-100 text-rose-700">
            <i class="fa-solid fa-rotate-right mr-1"></i> फिर सुनें
          </button>
        </div>
      </div>
      <div class="text-left space-y-2">
        <label class="text-[11px] font-bold text-slate-500">लाइव ट्रांसक्रिप्ट / टेक्स्ट (Live Transcript):</label>
        <textarea id="voice-transcript-box" rows="3" placeholder="यहाँ आपकी आवाज के शब्द दिखेंगे या आप टेक्स्ट लिख सकते हैं..."
          class="w-full px-3 py-2.5 rounded-2xl border-2 border-indigo-300 text-sm font-medium focus:outline-none focus:border-indigo-500"></textarea>
      </div>
      <div id="voice-fallback-phrases" class="mt-3 text-left">
        <div class="text-[10px] font-extrabold text-slate-400 uppercase mb-1">त्वरित वाक्यांश:</div>
        <div class="flex flex-wrap gap-1.5 text-[11px]">
          <button type="button" onclick="appendVoicePhrase('आज का राशन और सब्जी का खर्च')" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-700 font-bold">+ राशन व सब्जी खर्च</button>
          <button type="button" onclick="appendVoicePhrase('महीने की सैलरी और PF विवरण')" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-700 font-bold">+ सैलरी व PF विवरण</button>
          <button type="button" onclick="appendVoicePhrase('बैंक लोन किस्त और बीमा प्रीमियम')" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-700 font-bold">+ लोन व बीमा किस्त</button>
        </div>
      </div>
      <div class="mt-4 flex gap-2">
        <button type="button" onclick="stopVoiceMicModal()" class="flex-1 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">रद्द करें</button>
        <button type="button" onclick="applyVoiceTranscript()" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-xs shadow">
          <i class="fa-solid fa-check mr-1"></i> टेक्स्ट डालें
        </button>
      </div>
    </div>
  </div>

  <!-- AUTHENTICATION SCREEN (Email/Password + Google + Phone OTP) -->
  <div id="auth-screen" class="min-h-screen flex items-center justify-center bg-gradient-to-br from-slate-950 via-emerald-950 to-slate-900 p-4 text-white no-print">
    <div class="w-full max-w-md bg-slate-900/95 border border-emerald-700/40 rounded-3xl p-5 sm:p-6 shadow-2xl">
      <div class="text-center mb-4">
        <div class="w-16 h-16 rounded-2xl bg-gradient-to-tr from-amber-400 to-emerald-400 p-0.5 mx-auto mb-3 animate-float shadow-lg">
          <div class="w-full h-full bg-slate-900 rounded-[14px] flex items-center justify-center text-amber-400 font-extrabold text-2xl">₹</div>
        </div>
        <h1 class="text-xl font-extrabold tracking-tight">Family Income (फैमिली इनकम)</h1>
        <p class="text-xs text-emerald-300 mt-1">Firebase Auth & Firestore • Project: family-income-c6ebd</p>
      </div>

      <!-- Auth Mode Switcher -->
      <div class="grid grid-cols-3 gap-1.5 bg-slate-800/90 p-1 rounded-2xl mb-4 text-xs font-extrabold">
        <button type="button" id="tab-email" onclick="switchAuthTab('email')" class="py-2 rounded-xl bg-emerald-500 text-slate-950 shadow transition">Email</button>
        <button type="button" id="tab-phone" onclick="switchAuthTab('phone')" class="py-2 rounded-xl text-slate-300 hover:text-white transition">Phone OTP</button>
        <button type="button" id="tab-register" onclick="switchAuthTab('register')" class="py-2 rounded-xl text-slate-300 hover:text-white transition">नया खाता</button>
      </div>

      <!-- 1. EMAIL / PASSWORD LOGIN FORM -->
      <form id="email-login-form" onsubmit="handleFirebaseEmailLogin(event)" class="space-y-3 text-xs">
        <div>
          <label class="block text-slate-300 font-bold mb-1">ईमेल पता (Email)*</label>
          <input type="email" id="login-email" required placeholder="famousphotopoint@gmail.com"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white focus:outline-none focus:border-emerald-400" />
        </div>
        <div>
          <label class="block text-slate-300 font-bold mb-1">पासवर्ड (Password)*</label>
          <input type="password" id="login-password" required placeholder="पासवर्ड दर्ज करें"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white focus:outline-none focus:border-emerald-400" />
        </div>
        <button type="submit" id="email-login-btn" class="w-full py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-sm shadow">
          <i class="fa-solid fa-right-to-bracket mr-1"></i> Email से लॉगिन करें
        </button>
      </form>

      <!-- 2. PHONE AUTHENTICATION (OTP) FORM -->
      <div id="phone-auth-box" class="space-y-3 text-xs hidden">
        <div>
          <label class="block text-slate-300 font-bold mb-1">मोबाइल नंबर (भारत +91)*</label>
          <div class="flex gap-2">
            <span class="px-3 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-amber-300 font-extrabold flex items-center">+91</span>
            <input type="tel" id="phone-auth-number" maxlength="10" placeholder="10 अंकों का मोबाइल नंबर"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white focus:outline-none focus:border-amber-400" />
          </div>
        </div>
        <div id="recaptcha-container" class="my-2 flex justify-center"></div>
        <button type="button" onclick="sendFirebasePhoneOTP()" id="send-otp-btn" class="w-full py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-xs shadow">
          <i class="fa-solid fa-message-sms mr-1"></i> OTP भेजें (Send SMS Code)
        </button>

        <div id="otp-verify-section" class="hidden space-y-2 pt-2 border-t border-slate-800">
          <label class="block text-emerald-300 font-bold">6-अंकों का OTP कोड दर्ज करें*</label>
          <input type="text" id="phone-otp-code" maxlength="6" inputmode="numeric" placeholder="123456"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border-2 border-emerald-400 text-white tracking-[0.4em] text-center font-extrabold text-sm" />
          <button type="button" onclick="verifyFirebasePhoneOTP()" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs shadow">
            <i class="fa-solid fa-circle-check mr-1"></i> OTP सत्यापित करें व लॉगिन करें
          </button>
        </div>
      </div>

      <!-- 3. EMAIL / PASSWORD REGISTER FORM -->
      <form id="register-form" onsubmit="handleFirebaseRegister(event)" class="space-y-3 text-xs hidden">
        <div>
          <label class="block text-slate-300 font-bold mb-1">पूरा नाम (Full Name)*</label>
          <input type="text" id="reg-name" required placeholder="अपना नाम लिखें"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white focus:outline-none focus:border-amber-400" />
        </div>
        <div>
          <label class="block text-slate-300 font-bold mb-1">ईमेल पता (Email)*</label>
          <input type="email" id="reg-email" required placeholder="name@example.com"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white focus:outline-none focus:border-amber-400" />
        </div>
        <div>
          <label class="block text-slate-300 font-bold mb-1">नया पासवर्ड (Min 6 chars)*</label>
          <input type="password" id="reg-password" minlength="6" required placeholder="कम से कम 6 अक्षर"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white focus:outline-none focus:border-amber-400" />
        </div>
        <button type="submit" class="w-full py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-sm shadow">
          नया Firebase खाता बनाएं
        </button>
      </form>

      <!-- GOOGLE SIGN-IN & OFFLINE DEMO -->
      <div class="mt-4 pt-3 border-t border-slate-800 space-y-2 text-xs">
        <button type="button" onclick="handleFirebaseGoogleSignIn()" class="w-full py-2.5 rounded-xl bg-white hover:bg-slate-100 text-slate-900 font-extrabold flex items-center justify-center gap-2 shadow">
          <i class="fa-brands fa-google text-rose-600 text-sm"></i> Google से साइन-इन करें (Google Sign-In)
        </button>
        <button type="button" onclick="demoLogin()" class="w-full py-2 rounded-xl bg-white/10 hover:bg-white/15 text-amber-300 font-bold">
          <i class="fa-solid fa-bolt mr-1"></i> ऑफ़लाइन डेमो प्रवेश (Raja Babu)
        </button>
      </div>
    </div>
  </div>

  <!-- APP LOCK OVERLAY -->
  <div id="applock-overlay" class="fixed inset-0 z-[9000] bg-slate-950/95 backdrop-blur-lg hidden flex-col items-center justify-center p-4 text-white no-print">
    <div class="w-full max-w-xs bg-slate-900 border border-slate-700 rounded-3xl p-6 text-center shadow-2xl">
      <div class="w-16 h-16 rounded-2xl bg-amber-500/20 text-amber-400 flex items-center justify-center mx-auto mb-3 text-2xl">
        <i class="fa-solid fa-shield-halved"></i>
      </div>
      <h2 id="applock-title" class="text-lg font-bold">ऐप लॉक (App Lock)</h2>
      <p id="applock-subtitle" class="text-xs text-slate-400 mt-1 mb-4">सुरक्षा के लिए 4-अंकों का PIN दर्ज करें</p>
      <input type="password" id="applock-input" maxlength="4" inputmode="numeric" placeholder="••••"
        class="w-40 text-center tracking-[0.6em] text-2xl font-extrabold py-3 rounded-2xl bg-slate-800 border border-slate-600 text-amber-400 focus:outline-none focus:border-amber-400 mb-4" />
      <div class="flex gap-2">
        <button type="button" id="applock-cancel-btn" onclick="closeAppLockModal()" class="flex-1 py-2.5 rounded-xl bg-slate-800 text-slate-300 text-xs font-bold">रद्द करें</button>
        <button type="button" onclick="submitAppLockPin()" class="flex-1 py-2.5 rounded-xl bg-amber-400 text-slate-950 text-xs font-extrabold">पुष्टि करें</button>
      </div>
    </div>
  </div>

  <!-- MAIN APPLICATION SHELL -->
  <div id="main-app" class="hidden flex-col min-h-screen pb-10 no-print">

    <!-- TOP COMPACT UTILITY HEADER -->
    <header class="sticky top-0 z-40 bg-gradient-to-r from-emerald-900 via-teal-900 to-slate-900 text-white shadow-lg border-b border-emerald-700/40">
      <div class="max-w-6xl mx-auto px-3 py-2 flex items-center justify-between gap-1.5">
        <div onclick="navigateTo('desktop')" class="flex items-center gap-2 cursor-pointer shrink-0">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-amber-400 to-emerald-400 p-0.5 shadow">
            <div class="w-full h-full bg-slate-900 rounded-[10px] flex items-center justify-center text-amber-400 font-extrabold text-sm">₹</div>
          </div>
          <div class="leading-tight">
            <div class="font-extrabold text-sm sm:text-base tracking-tight text-white">Family Income</div>
            <div class="text-[10px] text-emerald-300 font-medium" data-i18n="appSub">फैमिली इनकम</div>
          </div>
        </div>

        <div class="flex items-center gap-1 sm:gap-1.5 flex-wrap justify-end">
          <button type="button" onclick="openCameraModal()" title="Camera / फोटो खींचें" class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-emerald-200 transition">
            <i class="fa-solid fa-camera text-xs sm:text-sm"></i>
          </button>

          <button type="button" onclick="openSelectedCartModal()" title="Selected Cart / चुने हुए आइटम" class="relative w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-amber-300 transition">
            <i class="fa-solid fa-cart-shopping text-xs sm:text-sm"></i>
            <span id="cart-badge" class="absolute -top-1 -right-1 min-w-[18px] h-[18px] px-1 rounded-full bg-rose-500 text-white text-[10px] font-extrabold flex items-center justify-center">0</span>
          </button>

          <button type="button" onclick="toggleLanguage()" id="lang-toggle-btn" title="भाषा बदलें" class="px-2 h-8 sm:h-9 rounded-xl bg-amber-400/20 hover:bg-amber-400/30 border border-amber-400/40 text-amber-300 font-extrabold text-[11px] transition">
            हिंदी / EN
          </button>

          <button type="button" onclick="openCalculatorModal()" title="Calculator" class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-sky-300 transition">
            <i class="fa-solid fa-calculator text-xs sm:text-sm"></i>
          </button>

          <button type="button" onclick="syncStateToFirestore(true)" title="Firestore Cloud Sync" class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-400/30 flex items-center justify-center text-emerald-300 transition">
            <i class="fa-solid fa-rotate text-xs sm:text-sm"></i>
          </button>

          <button type="button" onclick="openBackupModal()" title="Backup & Restore" class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-teal-300 transition">
            <i class="fa-solid fa-cloud-arrow-up text-xs sm:text-sm"></i>
          </button>

          <button type="button" onclick="triggerAppLockSetup()" title="App Lock" class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-rose-300 transition">
            <i class="fa-solid fa-lock text-xs sm:text-sm"></i>
          </button>

          <button type="button" onclick="toggleSidebar(true)" title="Profile & Menu" class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 flex items-center justify-center font-bold shadow transition">
            <i class="fa-solid fa-bars text-xs sm:text-sm"></i>
          </button>
        </div>
      </div>

      <!-- Row 2: Search Box + Voice Mic + Camera Scan -->
      <div class="max-w-6xl mx-auto px-3 pb-2.5">
        <div class="flex items-center bg-slate-950/60 border border-white/15 rounded-2xl px-3 py-1.5 gap-2">
          <i class="fa-solid fa-magnifying-glass text-emerald-400 text-xs"></i>
          <input type="text" id="global-search-input" oninput="handleGlobalSearch(this.value)"
            placeholder="राशन, फैशन, लोन, बीमा, खर्च या नोट्स खोजें..."
            class="w-full bg-transparent text-white placeholder-slate-400 text-xs sm:text-sm focus:outline-none" />
          <button type="button" onclick="startVoiceSearch()" id="voice-search-btn" title="बोलकर खोजें (Voice Mic)" class="w-7 h-7 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/40 text-emerald-300 flex items-center justify-center shrink-0 transition">
            <i class="fa-solid fa-microphone text-xs"></i>
          </button>
          <button type="button" onclick="openCameraModal()" title="फोटो से स्कैन करें" class="w-7 h-7 rounded-lg bg-amber-500/20 hover:bg-amber-500/40 text-amber-300 flex items-center justify-center shrink-0 transition">
            <i class="fa-solid fa-camera-retro text-xs"></i>
          </button>
        </div>
        <div id="global-search-results" class="hidden mt-1.5 bg-white text-slate-900 rounded-2xl shadow-2xl border border-slate-200 max-h-64 overflow-y-auto p-2 text-xs"></div>
      </div>
    </header>

    <!-- TOP LIVE NET BALANCE SUMMARY CARD -->
    <section class="max-w-6xl w-full mx-auto px-3 pt-3">
      <div class="bg-gradient-to-br from-slate-900 via-emerald-950 to-slate-900 text-white rounded-3xl p-4 sm:p-5 shadow-xl border border-emerald-700/40 relative overflow-hidden">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div>
            <span class="text-[11px] uppercase tracking-wider text-emerald-300 font-bold flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
              <span data-i18n="netBalanceTitle">कुल शेष बैलेंस (Live Net Wallet Balance)</span>
            </span>
            <div id="top-net-balance" class="text-2xl sm:text-4xl font-extrabold text-amber-300 mt-0.5 tracking-tight">
              ₹ 0
            </div>
          </div>
          <div class="text-right">
            <div class="text-[11px] text-slate-300">यूजर: <span id="header-user-name" class="font-bold text-white">Raja Babu</span></div>
            <div class="text-[11px] text-emerald-300 mt-0.5">दैनिक बचत: <span id="top-bachat-pill" class="font-bold text-white">₹ 0</span></div>
            <div id="firestore-sync-status" class="text-[10px] text-amber-300 mt-0.5 font-bold">Firestore: Ready</div>
          </div>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-5 gap-2 pt-2.5 border-t border-white/10 text-xs">
          <div class="bg-emerald-500/15 border border-emerald-400/20 rounded-xl px-2.5 py-1.5">
            <div class="text-[10px] text-emerald-300" data-i18n="totalIncomeLabel">+ कुल इनकम (Income)</div>
            <div id="stat-total-income" class="font-extrabold text-emerald-200">₹ 0</div>
          </div>
          <div class="bg-rose-500/15 border border-rose-400/20 rounded-xl px-2.5 py-1.5">
            <div class="text-[10px] text-rose-300" data-i18n="totalKharchLabel">- कुल खर्च (Kharch)</div>
            <div id="stat-total-kharch" class="font-extrabold text-rose-200">₹ 0</div>
          </div>
          <div class="bg-orange-500/15 border border-orange-400/20 rounded-xl px-2.5 py-1.5">
            <div class="text-[10px] text-orange-300" data-i18n="totalShoppingLabel">- शॉपिंग (Shopping)</div>
            <div id="stat-total-shopping" class="font-extrabold text-orange-200">₹ 0</div>
          </div>
          <div class="bg-purple-500/15 border border-purple-400/20 rounded-xl px-2.5 py-1.5">
            <div class="text-[10px] text-purple-300" data-i18n="totalLoanPaidLabel">- लोन जमा (Loan Paid)</div>
            <div id="stat-total-loan-paid" class="font-extrabold text-purple-200">₹ 0</div>
          </div>
          <div class="bg-sky-500/15 border border-sky-400/20 rounded-xl px-2.5 py-1.5 col-span-2 sm:col-span-1">
            <div class="text-[10px] text-sky-300" data-i18n="totalBimaPaidLabel">- बीमा EMI (LIC/Bima)</div>
            <div id="stat-total-bima-paid" class="font-extrabold text-sky-200">₹ 0</div>
          </div>
        </div>
      </div>

      <!-- RUNNING MINI-LOGO TICKER -->
      <div class="mt-2.5 bg-white border border-slate-200 rounded-2xl py-1.5 px-2 shadow-sm overflow-hidden flex items-center gap-2">
        <span class="shrink-0 bg-emerald-600 text-white text-[10px] font-extrabold px-2 py-1 rounded-lg flex items-center gap-1">
          <i class="fa-solid fa-sparkles"></i> 8 सेवाएं
        </span>
        <div class="overflow-hidden flex-1">
          <div class="animate-marquee gap-4 items-center text-xs font-bold text-slate-700">
            <span onclick="navigateTo('ration')" class="cursor-pointer flex items-center gap-1.5 bg-amber-50 px-2.5 py-1 rounded-lg border border-amber-200"><i class="fa-solid fa-basket-shopping text-amber-600"></i> 1. राशन (200 आइटम)</span>
            <span onclick="navigateTo('fashion')" class="cursor-pointer flex items-center gap-1.5 bg-pink-50 px-2.5 py-1 rounded-lg border border-pink-200"><i class="fa-solid fa-shirt text-pink-600"></i> 2. फैशन (Fashion)</span>
            <span onclick="navigateTo('income')" class="cursor-pointer flex items-center gap-1.5 bg-emerald-50 px-2.5 py-1 rounded-lg border border-emerald-200"><i class="fa-solid fa-money-bill-trend-up text-emerald-600"></i> 3. इनकम (Income & PF)</span>
            <span onclick="navigateTo('kharch')" class="cursor-pointer flex items-center gap-1.5 bg-rose-50 px-2.5 py-1 rounded-lg border border-rose-200"><i class="fa-solid fa-receipt text-rose-600"></i> 4. खर्च (Kharch)</span>
            <span onclick="navigateTo('loan')" class="cursor-pointer flex items-center gap-1.5 bg-purple-50 px-2.5 py-1 rounded-lg border border-purple-200"><i class="fa-solid fa-hand-holding-dollar text-purple-600"></i> 5. लोन (Loan & ब्याज)</span>
            <span onclick="navigateTo('bima')" class="cursor-pointer flex items-center gap-1.5 bg-sky-50 px-2.5 py-1 rounded-lg border border-sky-200"><i class="fa-solid fa-shield-heart text-sky-600"></i> 6. बीमा (Bima & EMI)</span>
            <span onclick="navigateTo('bachat')" class="cursor-pointer flex items-center gap-1.5 bg-teal-50 px-2.5 py-1 rounded-lg border border-teal-200"><i class="fa-solid fa-piggy-bank text-teal-600"></i> 7. बचत (₹20 रोज ऑटो)</span>
            <span onclick="navigateTo('notebook')" class="cursor-pointer flex items-center gap-1.5 bg-indigo-50 px-2.5 py-1 rounded-lg border border-indigo-200"><i class="fa-solid fa-book-open text-indigo-600"></i> 8. नोटबुक (बोलकर लिखें)</span>
            <span onclick="navigateTo('ration')" class="cursor-pointer flex items-center gap-1.5 bg-amber-50 px-2.5 py-1 rounded-lg border border-amber-200"><i class="fa-solid fa-basket-shopping text-amber-600"></i> 1. राशन (200 आइटम)</span>
            <span onclick="navigateTo('fashion')" class="cursor-pointer flex items-center gap-1.5 bg-pink-50 px-2.5 py-1 rounded-lg border border-pink-200"><i class="fa-solid fa-shirt text-pink-600"></i> 2. फैशन (Fashion)</span>
            <span onclick="navigateTo('income')" class="cursor-pointer flex items-center gap-1.5 bg-emerald-50 px-2.5 py-1 rounded-lg border border-emerald-200"><i class="fa-solid fa-money-bill-trend-up text-emerald-600"></i> 3. इनकम (Income & PF)</span>
            <span onclick="navigateTo('kharch')" class="cursor-pointer flex items-center gap-1.5 bg-rose-50 px-2.5 py-1 rounded-lg border border-rose-200"><i class="fa-solid fa-receipt text-rose-600"></i> 4. खर्च (Kharch)</span>
          </div>
        </div>
      </div>
    </section>

    <!-- MAIN DYNAMIC CONTENT VIEWPORT -->
    <main id="app-viewport" class="max-w-6xl w-full mx-auto px-3 pt-4 flex-1"></main>
  </div>

  <!-- SLIDE-OUT MENU BAR -->
  <div id="sidebar-backdrop" onclick="toggleSidebar(false)" class="fixed inset-0 bg-slate-950/60 backdrop-blur-xs z-50 hidden no-print"></div>
  <aside id="sidebar-drawer" class="fixed top-0 right-0 h-full w-80 max-w-[88vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col no-print">
    <div class="bg-gradient-to-r from-emerald-800 to-teal-800 text-white p-5 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-12 h-12 rounded-2xl bg-amber-400 text-slate-950 flex items-center justify-center font-extrabold text-xl shadow">RB</div>
        <div>
          <h3 class="font-extrabold text-base">Family Income</h3>
          <p class="text-xs text-emerald-200">प्रोफाइल और ऐप मेनू</p>
        </div>
      </div>
      <button type="button" onclick="toggleSidebar(false)" class="w-8 h-8 rounded-xl bg-white/15 hover:bg-white/25 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="p-4 overflow-y-auto flex-1 space-y-4 text-sm">
      <div class="bg-amber-50 border border-amber-200 rounded-2xl p-3.5">
        <div class="text-[11px] font-extrabold uppercase text-amber-700 mb-1 flex items-center gap-1.5">
          <i class="fa-solid fa-user-tie"></i> मालिक का विवरण (Owner Details)
        </div>
        <div class="font-extrabold text-slate-900 text-base">राजा बाबू (Raja Babu)</div>
        <div class="text-xs text-slate-700 mt-1 flex items-center gap-1.5 break-all">
          <i class="fa-solid fa-envelope text-amber-600"></i>
          <a href="mailto:famousphotopoint@gmail.com" class="underline font-medium">famousphotopoint@gmail.com</a>
        </div>
        <div class="text-[11px] text-emerald-800 mt-1 font-bold">
          Project: family-income-c6ebd
        </div>
      </div>

      <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5">
        <div class="text-xs font-extrabold text-slate-800 mb-1 flex items-center gap-1.5">
          <i class="fa-solid fa-circle-info text-emerald-600"></i> ऐप के बारे में (About App)
        </div>
        <p class="text-xs text-slate-600 leading-relaxed">
          <strong>Family Income (फैमिली इनकम)</strong> आपके पूरे परिवार की आय (Income & PF), दैनिक खर्च, 200+ राशन व फैशन शॉपिंग लिस्ट, लोन व ब्याज हिसाब, सरकारी/LIC बीमा EMI, रोज़ ₹20 ऑटो बचत और बोलकर लिखने वाली स्मार्ट नोटबुक का संपूर्ण डिजिटल खाता है।
        </p>
      </div>

      <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3.5 space-y-2">
        <div class="text-xs font-extrabold text-emerald-900">ऐप शेयर करें (Share App)</div>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" onclick="shareAppLink()" class="py-2.5 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs flex items-center justify-center gap-1.5 shadow-sm">
            <i class="fa-solid fa-share-nodes"></i> शेयर करें
          </button>
          <button type="button" onclick="copyAppLink()" class="py-2.5 px-3 rounded-xl bg-white hover:bg-emerald-100 text-emerald-800 border border-emerald-300 font-bold text-xs flex items-center justify-center gap-1.5">
            <span>🔗</span> लिंक कॉपी
          </button>
        </div>
      </div>

      <div class="bg-rose-50/70 border border-rose-200 rounded-2xl p-3.5">
        <div class="text-xs font-extrabold text-rose-900 mb-2 flex items-center gap-1.5">
          <i class="fa-solid fa-headset text-rose-600"></i> मालिक को शिकायत / सुझाव भेजें
        </div>
        <form onsubmit="submitOwnerComplaint(event)" class="space-y-2">
          <input type="text" id="complaint-name" required placeholder="आपका नाम व मोबाइल नंबर"
            class="w-full px-3 py-2 rounded-xl bg-white border border-rose-200 text-xs focus:outline-none focus:border-rose-400" />
          <textarea id="complaint-msg" rows="2" required placeholder="अपनी शिकायत या सुझाव लिखें..."
            class="w-full px-3 py-2 rounded-xl bg-white border border-rose-200 text-xs focus:outline-none focus:border-rose-400"></textarea>
          <button type="submit" class="w-full py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs shadow">
            शिकायत दर्ज करें व ईमेल खोलें
          </button>
        </form>
        <div id="saved-complaints-list" class="mt-2 space-y-1 max-h-24 overflow-y-auto text-[11px] text-slate-600"></div>
      </div>
    </div>

    <div class="p-4 border-t border-slate-200">
      <button type="button" onclick="handleLogout()" class="w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs flex items-center justify-center gap-2">
        <i class="fa-solid fa-right-from-bracket"></i> लॉगआउट करें (Logout)
      </button>
    </div>
  </aside>

  <!-- POPUP CALCULATOR MODAL -->
  <div id="calculator-modal" class="fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs hidden items-center justify-center p-4 no-print">
    <div class="bg-slate-900 text-white w-full max-w-xs rounded-3xl p-4 shadow-2xl border border-slate-700">
      <div class="flex items-center justify-between mb-2">
        <span class="text-xs font-bold text-emerald-400"><i class="fa-solid fa-calculator mr-1"></i> स्मार्ट कैलकुलेटर</span>
        <button type="button" onclick="closeModal('calculator-modal')" class="w-7 h-7 rounded-lg bg-slate-800 text-slate-300 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <input type="text" id="calc-display" readonly value="0"
        class="w-full bg-slate-950 border border-slate-800 rounded-2xl px-3 py-3 text-right text-2xl font-extrabold text-amber-300 mb-3 focus:outline-none" />
      <div class="grid grid-cols-4 gap-2 text-sm font-bold">
        <button type="button" onclick="calcInput('C')" class="py-3 rounded-xl bg-rose-600/80 hover:bg-rose-600">C</button>
        <button type="button" onclick="calcInput('DEL')" class="py-3 rounded-xl bg-slate-700 hover:bg-slate-600">⌫</button>
        <button type="button" onclick="calcInput('%')" class="py-3 rounded-xl bg-slate-700 hover:bg-slate-600">%</button>
        <button type="button" onclick="calcInput('/')" class="py-3 rounded-xl bg-amber-500 text-slate-950">÷</button>

        <button type="button" onclick="calcInput('7')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">7</button>
        <button type="button" onclick="calcInput('8')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">8</button>
        <button type="button" onclick="calcInput('9')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">9</button>
        <button type="button" onclick="calcInput('*')" class="py-3 rounded-xl bg-amber-500 text-slate-950">×</button>

        <button type="button" onclick="calcInput('4')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">4</button>
        <button type="button" onclick="calcInput('5')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">5</button>
        <button type="button" onclick="calcInput('6')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">6</button>
        <button type="button" onclick="calcInput('-')" class="py-3 rounded-xl bg-amber-500 text-slate-950">−</button>

        <button type="button" onclick="calcInput('1')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">1</button>
        <button type="button" onclick="calcInput('2')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">2</button>
        <button type="button" onclick="calcInput('3')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">3</button>
        <button type="button" onclick="calcInput('+')" class="py-3 rounded-xl bg-amber-500 text-slate-950">+</button>

        <button type="button" onclick="calcInput('0')" class="col-span-2 py-3 rounded-xl bg-slate-800 hover:bg-slate-700">0</button>
        <button type="button" onclick="calcInput('.')" class="py-3 rounded-xl bg-slate-800 hover:bg-slate-700">.</button>
        <button type="button" onclick="calcInput('=')" class="py-3 rounded-xl bg-emerald-500 text-slate-950 font-extrabold">=</button>
      </div>
    </div>
  </div>

  <!-- CAMERA QUICK-SNAP MODAL -->
  <div id="camera-modal" class="fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-xs hidden items-center justify-center p-4 no-print">
    <div class="bg-white w-full max-w-md rounded-3xl p-5 shadow-2xl">
      <div class="flex items-center justify-between pb-3 border-b border-slate-200">
        <h3 class="font-extrabold text-slate-900 flex items-center gap-2">
          <i class="fa-solid fa-camera text-emerald-600"></i> कैमरा / रसीद फोटो कैप्चर
        </h3>
        <button type="button" onclick="closeModal('camera-modal')" class="w-8 h-8 rounded-xl bg-slate-100 text-slate-600 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="mt-4 space-y-3 text-center">
        <p class="text-xs text-slate-600">किसी भी बिल, राशन सामान या दस्तावेज की फोटो खींचें और सीधे नोटबुक में सेव करें।</p>
        <label class="block w-full py-6 border-2 border-dashed border-emerald-400 rounded-2xl bg-emerald-50/50 cursor-pointer hover:bg-emerald-50 transition">
          <i class="fa-solid fa-camera-retro text-3xl text-emerald-600 mb-2"></i>
          <div class="text-xs font-extrabold text-emerald-800">कैमरा खोलें या गैलरी से फोटो चुनें</div>
          <input type="file" accept="image/*" capture="environment" onchange="handleQuickCameraCapture(event)" class="hidden" />
        </label>
        <div id="camera-preview-box" class="hidden space-y-2">
          <img id="camera-preview-img" src="" alt="Captured" class="max-h-48 mx-auto rounded-xl border border-slate-200 shadow" />
          <input type="text" id="camera-note-title" placeholder="इस फोटो का नाम लिखें (जैसे: राशन बिल)"
            class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          <button type="button" onclick="saveCapturedPhotoToNotebook()" class="w-full py-2.5 rounded-xl bg-emerald-600 text-white font-bold text-xs shadow">
            <i class="fa-solid fa-floppy-disk mr-1"></i> नोटबुक में सेव करें
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- BACKUP & RESTORE MODAL -->
  <div id="backup-modal" class="fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-xs hidden items-center justify-center p-4 no-print">
    <div class="bg-white w-full max-w-md rounded-3xl p-5 shadow-2xl">
      <div class="flex items-center justify-between pb-3 border-b border-slate-200">
        <h3 class="font-extrabold text-slate-900 flex items-center gap-2">
          <i class="fa-solid fa-cloud-arrow-up text-teal-600"></i> बैकअप और Firestore सिंक (Backup)
        </h3>
        <button type="button" onclick="closeModal('backup-modal')" class="w-8 h-8 rounded-xl bg-slate-100 text-slate-600 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="mt-4 space-y-3 text-xs">
        <p class="text-slate-600">अपना डेटा Firestore क्लाउड पर सिंक करें, JSON फाइल डाउनलोड करें या रिस्टोर करें।</p>
        <button type="button" onclick="syncStateToFirestore(true)" class="w-full py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold flex items-center justify-center gap-2 shadow">
          <i class="fa-solid fa-database"></i> अभी Firestore में सिंक करें
        </button>
        <button type="button" onclick="exportBackupJSON()" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold flex items-center justify-center gap-2 shadow">
          <i class="fa-solid fa-download"></i> पूरा बैकअप डाउनलोड करें (Export JSON)
        </button>
        <label class="w-full py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-300 font-bold flex items-center justify-center gap-2 cursor-pointer">
          <i class="fa-solid fa-upload"></i> बैकअप फाइल अपलोड करें (Restore JSON)
          <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
        </label>
      </div>
    </div>
  </div>

  <!-- SELECTED CART SUMMARY MODAL -->
  <div id="cart-modal" class="fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-xs hidden items-center justify-center p-4 no-print">
    <div class="bg-white w-full max-w-lg rounded-3xl p-5 shadow-2xl max-h-[88vh] flex flex-col">
      <div class="flex items-center justify-between pb-3 border-b border-slate-200">
        <h3 class="font-extrabold text-slate-900 flex items-center gap-2">
          <i class="fa-solid fa-cart-check text-amber-500"></i> चुने हुए आइटम लिस्ट (Selected Items)
        </h3>
        <button type="button" onclick="closeModal('cart-modal')" class="w-8 h-8 rounded-xl bg-slate-100 text-slate-600 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="cart-modal-body" class="py-3 overflow-y-auto flex-1 space-y-2 text-xs"></div>
      <div class="pt-3 border-t border-slate-200 flex flex-wrap gap-2">
        <button type="button" onclick="printSelectedShoppingList()" class="flex-1 py-2.5 px-3 rounded-xl bg-slate-900 text-white font-bold text-xs flex items-center justify-center gap-1.5">
          <i class="fa-solid fa-print"></i> एक साथ प्रिंट आउट
        </button>
        <button type="button" onclick="shareSelectedShoppingList()" class="flex-1 py-2.5 px-3 rounded-xl bg-emerald-600 text-white font-bold text-xs flex items-center justify-center gap-1.5">
          <i class="fa-brands fa-whatsapp"></i> लिस्ट शेयर करें
        </button>
        <button type="button" onclick="confirmPurchaseFromCart()" class="w-full py-2.5 px-3 rounded-xl bg-amber-400 text-slate-950 font-extrabold text-xs flex items-center justify-center gap-1.5">
          <i class="fa-solid fa-wallet"></i> बिल फाइनल करें (बैलेंस से घटाएं)
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================
    // 0. FIREBASE CONFIGURATION (PROJECT: family-income-c6ebd, APP ID: 1:1070849237857:web:66ec419b368967c876db20)
    // =========================================================
    const firebaseConfig = {
      apiKey: "AIzaSyBrEKBsU4o5EGGAjztQiE5CetOcgcxWfGY",
      authDomain: "family-income-c6ebd.firebaseapp.com",
      projectId: "family-income-c6ebd",
      storageBucket: "family-income-c6ebd.firebasestorage.app",
      messagingSenderId: "1070849237857",
      appId: "1:1070849237857:web:66ec419b368967c876db20",
      measurementId: "G-WCYJ4VYL9V"
    };

    let firebaseApp = null;
    let firebaseAuth = null;
    let firestoreDb = null;
    let analytics = null;
    let phoneConfirmationResult = null;
    let phoneRecaptchaVerifier = null;
    let isOfflineDemoMode = false;

    try {
      if (window.firebase) {
        firebaseApp = firebase.apps.length ? firebase.app() : firebase.initializeApp(firebaseConfig);
        if (typeof firebase.auth === 'function') firebaseAuth = firebase.auth();
        if (typeof firebase.firestore === 'function') {
          firestoreDb = firebase.firestore();
          firestoreDb.enablePersistence?.().catch(() => {});
        }
        if (typeof firebase.analytics === 'function') {
          firebase.analytics().isSupported?.().then(ok => {
            if (ok) analytics = firebase.analytics();
          }).catch(() => {});
        }
      }
    } catch (fbErr) {
      console.warn('Firebase init fallback:', fbErr);
    }

    function logFirebaseEvent(eventName, params = {}) {
      try {
        if (analytics && typeof analytics.logEvent === 'function') {
          analytics.logEvent(eventName, params);
        }
      } catch (e) {}
    }

    // =========================================================
    // 1. 200 PRE-LOADED DISTINCT INDIAN RATION ITEMS GENERATOR
    // =========================================================
    function build200RationItems() {
      const baseCatalog = [
        ["गेहूं का आटा (Wheat Atta 10kg)", "अनाज", "🌾", 380],
        ["बासमती चावल (Basmati Rice 5kg)", "अनाज", "🍚", 450],
        ["सादा चावल (Daily Rice 10kg)", "अनाज", "🍚", 420],
        ["मक्का आटा (Makka Atta 1kg)", "अनाज", "🌽", 55],
        ["बाजरा आटा (Bajra Atta 1kg)", "अनाज", "🌾", 60],
        ["रागी आटा (Ragi Flour 1kg)", "अनाज", "🌾", 75],
        ["बेसन (Gram Flour 1kg)", "अनाज", "🟡", 95],
        ["सूजी / रवा (Sooji 1kg)", "अनाज", "🥣", 52],
        ["मैदा (Maida 1kg)", "अनाज", "🥡", 45],
        ["पोहा (Poha Flakes 1kg)", "अनाज", "🥣", 58],
        ["दलिया (Broken Wheat 1kg)", "अनाज", "🌾", 62],
        ["साबूदाना (Sabudana 1kg)", "अनाज", "⚪", 85],
        ["ओट्स (Oats 1kg)", "अनाज", "🥣", 160],
        ["मुरमुरा (Puffed Rice 500g)", "अनाज", "🍚", 40],
        ["चूड़ा (Roasted Chuda 1kg)", "अनाज", "🌾", 65],
        ["सत्तू (Chana Sattu 1kg)", "अनाज", "🟡", 120],
        ["ज्वार आटा (Jowar Atta 1kg)", "अनाज", "🌾", 65],
        ["सिंघाड़ा आटा (Singhara Atta 500g)", "अनाज", "🌰", 110],
        ["कुट्टू आटा (Kuttu Atta 500g)", "अनाज", "🌾", 95],
        ["कॉर्नफ्लेक्स (Cornflakes 500g)", "अनाज", "🌽", 145],
        ["सेवई (Vermicelli 500g)", "अनाज", "🍜", 48],
        ["पास्ता (Macaroni Pasta 500g)", "अनाज", "🍝", 65],
        ["नूडल्स पैक (Noodles Family Pack)", "अनाज", "🍜", 84],
        ["ब्रेड (Whole Wheat Bread)", "अनाज", "🍞", 45],
        ["रस्क / टोस्ट (Tea Rusk 400g)", "अनाज", "🥖", 60],

        ["अरहर / तूर दाल (Toor Dal 1kg)", "दालें", "🍲", 155],
        ["मूंग दाल धुली (Moong Dal 1kg)", "दालें", "🍲", 125],
        ["साबुत हरी मूंग (Green Moong 1kg)", "दालें", "🟢", 130],
        ["मसूर दाल लाल (Masoor Dal 1kg)", "दालें", "🟠", 105],
        ["काली मसूर साबुत (Whole Masoor 1kg)", "दालें", "🟤", 110],
        ["चना दाल (Chana Dal 1kg)", "दालें", "🟡", 92],
        ["काला चना (Black Chana 1kg)", "दालें", "🟤", 88],
        ["काबुली चना (Kabuli Chana 1kg)", "दालें", "⚪", 145],
        ["उड़द दाल धुली (Urad White Dal 1kg)", "दालें", "⚪", 140],
        ["काली उड़द साबुत (Black Urad 1kg)", "दालें", "⚫", 138],
        ["राजमा चित्रा (Rajma Chitra 1kg)", "दालें", "🫘", 150],
        ["लाल राजमा (Red Rajma 1kg)", "दालें", "🫘", 160],
        ["लोबिया (Lobia / Black Eyed Peas 1kg)", "दालें", "🫘", 115],
        ["सफेद मटर (White Matar 1kg)", "दालें", "⚪", 95],
        ["हरी मटर सूखी (Dry Green Peas 1kg)", "दालें", "🟢", 105],
        ["सोयाबीन बड़ी (Soya Chunks 500g)", "दालें", "🧆", 75],
        ["मिक्स दाल (Panchratna Dal 1kg)", "दालें", "🍲", 135],
        ["मूंग छिलका दाल (Moong Chilka 1kg)", "दालें", "🟢", 122],
        ["उड़द छिलका दाल (Urad Chilka 1kg)", "दालें", "⚫", 132],
        ["कुलथी दाल (Horse Gram 500g)", "दालें", "🟤", 70],

        ["सरसों का तेल (Mustard Oil 1L)", "तेल और घी", "🫒", 145],
        ["सरसों का तेल कैन (Mustard Oil 5L)", "तेल और घी", "🛢️", 710],
        ["रिफाइंड सूरजमुखी तेल (Sunflower Oil 1L)", "तेल और घी", "🌻", 135],
        ["सोयाबीन तेल (Soyabean Oil 1L)", "तेल और घी", "🫗", 128],
        ["मूंगफली तेल (Groundnut Oil 1L)", "तेल और घी", "🥜", 185],
        ["शुद्ध देसी घी (Pure Desi Ghee 1L)", "तेल और घी", "🧈", 620],
        ["गाय का घी (Cow Ghee 500ml)", "तेल और घी", "🧈", 340],
        ["वनस्पति घी (Vanaspati 1kg)", "तेल और घी", "🧈", 140],
        ["नारियल खाने वाला तेल (Coconut Oil 500ml)", "तेल और घी", "🥥", 150],
        ["तिल का तेल (Sesame Oil 500ml)", "तेल और घी", "🫗", 175],
        ["जैतून का तेल (Olive Oil 500ml)", "तेल और घी", "🫒", 450],
        ["मक्खन (Salted Butter 500g)", "तेल और घी", "🧈", 275],
        ["राइस ब्रान ऑयल (Rice Bran Oil 1L)", "तेल और घी", "🫗", 142],
        ["कच्ची घानी तेल (Kachi Ghani 2L)", "तेल और घी", "🫒", 290],
        ["पनीर पैक (Fresh Paneer 500g)", "तेल और घी", "🧀", 190],

        ["हल्दी पाउडर (Turmeric Powder 500g)", "मसाले", "🟡", 125],
        ["लाल मिर्च पाउडर (Red Chilli Powder 500g)", "मसाले", "🌶️", 165],
        ["कश्मीरी लाल मिर्च (Kashmiri Mirch 200g)", "मसाले", "🌶️", 115],
        ["धनिया पाउडर (Coriander Powder 500g)", "मसाले", "🌿", 110],
        ["साबुत जीरा (Cumin Seeds / Jeera 500g)", "मसाले", "🌰", 210],
        ["राई / सरसों दाना (Mustard Seeds 250g)", "मसाले", "⚫", 45],
        ["गरम मसाला (Garam Masala 200g)", "मसाले", "🍛", 135],
        ["सब्जी मसाला (Sabji Masala 200g)", "मसाले", "🍛", 95],
        ["किचन किंग मसाला (Kitchen King 200g)", "मसाले", "🍛", 120],
        ["छोले मसाला (Chole Masala 100g)", "मसाले", "🍛", 65],
        ["पाव भाजी मसाला (Pav Bhaji Masala 100g)", "मसाले", "🍛", 68],
        ["सांभर मसाला (Sambar Masala 100g)", "मसाले", "🍛", 65],
        ["चाट मसाला (Chaat Masala 100g)", "मसाले", "🧂", 58],
        ["काली मिर्च साबुत (Black Pepper 100g)", "मसाले", "⚫", 95],
        ["लौंग (Cloves / Laung 50g)", "मसाले", "🌰", 65],
        ["हरी इलायची (Green Cardamom 50g)", "मसाले", "🟢", 140],
        ["बड़ी इलायची (Black Cardamom 50g)", "मसाले", "🟤", 85],
        ["दालचीनी (Cinnamon Stick 100g)", "मसाले", "🪵", 60],
        ["तेजपत्ता (Bay Leaf 100g)", "मसाले", "🍃", 35],
        ["हींग डिब्बी (Asafoetida / Hing 50g)", "मसाले", "🧂", 95],
        ["मेथी दाना (Fenugreek Seeds 250g)", "मसाले", "🟡", 42],
        ["सौंफ (Fennel Seeds / Saunf 250g)", "मसाले", "🌿", 75],
        ["अजवाइन (Carom Seeds / Ajwain 250g)", "मसाले", "🌿", 78],
        ["कलौंजी (Nigella Seeds 100g)", "मसाले", "⚫", 40],
        ["अमचूर पाउडर (Dry Mango Powder 200g)", "मसाले", "🥭", 85],
        ["कसूरी मेथी (Kasuri Methi 100g)", "मसाले", "🍃", 55],
        ["सफेद तिल (White Sesame 250g)", "मसाले", "⚪", 68],
        ["साबुत लाल मिर्च (Whole Red Chilli 250g)", "मसाले", "🌶️", 85],
        ["साबुत धनिया (Whole Coriander 250g)", "मसाले", "🌿", 55],
        ["जायफल (Nutmeg 50g)", "मसाले", "🌰", 55],
        ["जावित्री (Mace 25g)", "मसाले", "🌺", 75],
        ["चक्रफूल (Star Anise 50g)", "मसाले", "⭐", 60],
        ["पुदीना पाउडर (Mint Powder 100g)", "मसाले", "🌿", 45],
        ["अदरक पाउडर / सोंठ (Dry Ginger 100g)", "मसाले", "🫚", 55],
        ["बिरयानी मसाला (Biryani Masala 100g)", "मसाले", "🍛", 75],

        ["आयोडीन नमक (Iodized Salt 1kg)", "नमक-चीनी-चाय", "🧂", 28],
        ["सेंधा नमक (Rock Salt 1kg)", "नमक-चीनी-चाय", "🧂", 45],
        ["काला नमक (Black Salt 500g)", "नमक-चीनी-चाय", "🧂", 32],
        ["चीनी (Refined Sugar 5kg)", "नमक-चीनी-चाय", "🍚", 225],
        ["गुड़ (Organic Jaggery / Gud 1kg)", "नमक-चीनी-चाय", "🟫", 65],
        ["शक्कर पाउडर (Jaggery Powder 1kg)", "नमक-चीनी-चाय", "🟫", 75],
        ["मिश्री (Rock Sugar / Mishri 500g)", "नमक-चीनी-चाय", "💎", 50],
        ["चाय पत्ती (Premium Tea Leaves 1kg)", "नमक-चीनी-चाय", "🫖", 340],
        ["मसाला चाय पत्ती (Masala Tea 500g)", "नमक-चीनी-चाय", "☕", 190],
        ["ग्रीन टी (Green Tea 25 Bags)", "नमक-चीनी-चाय", "🍵", 145],
        ["कॉफी जार (Instant Coffee 100g)", "नमक-चीनी-चाय", "☕", 210],
        ["शहद (Pure Honey 500g)", "नमक-चीनी-चाय", "🍯", 220],
        ["टोमैटो केचप (Tomato Ketchup 1kg)", "नमक-चीनी-चाय", "🍅", 130],
        ["मिक्स फ्रूट जैम (Fruit Jam 500g)", "नमक-चीनी-चाय", "🍓", 145],
        ["आम का अचार (Mango Pickle 1kg)", "नमक-चीनी-चाय", "🥭", 160],
        ["नींबू का अचार (Lemon Pickle 500g)", "नमक-चीनी-चाय", "🍋", 95],
        ["पापड़ पैक (Urad Dal Papad 400g)", "नमक-चीनी-चाय", "🫓", 90],
        ["बोरनविटा / हेल्थ ड्रिंक (Health Drink 500g)", "नमक-चीनी-चाय", "🥛", 240],
        ["रूह अफजा शरबत (Rose Sharbat 750ml)", "नमक-चीनी-चाय", "🍹", 175],
        ["नींबू पानी पाउडर (Lemonade Mix 500g)", "नमक-चीनी-चाय", "🍋", 110],

        ["बादाम (California Almonds 500g)", "ड्राई फ्रूट्स", "🌰", 410],
        ["काजू (Whole Cashews / Kaju 500g)", "ड्राई फ्रूट्स", "🥜", 440],
        ["किशमिश (Raisins / Kishmish 500g)", "ड्राई फ्रूट्स", "🍇", 165],
        ["अखरोट (Walnuts / Akhrot 250g)", "ड्राई फ्रूट्स", "🧠", 280],
        ["पिस्ता (Roasted Pista 250g)", "ड्राई फ्रूट्स", "🟢", 295],
        ["खजूर (Seedless Dates 500g)", "ड्राई फ्रूट्स", "🌴", 150],
        ["अंजीर (Dry Figs / Anjeer 250g)", "ड्राई फ्रूट्स", "🤎", 270],
        ["मखाना (Fox Nuts / Makhana 250g)", "ड्राई फ्रूट्स", "⚪", 210],
        ["मूंगफली दाना (Raw Peanuts 1kg)", "ड्राई फ्रूट्स", "🥜", 135],
        ["छुहारा (Dry Dates / Chhuhara 500g)", "ड्राई फ्रूट्स", "🤎", 120],
        ["नारियल गोला (Dry Coconut 500g)", "ड्राई फ्रूट्स", "🥥", 115],
        ["नारियल बुरादा (Coconut Powder 250g)", "ड्राई फ्रूट्स", "🥥", 75],
        ["चिरौंजी (Chironji 100g)", "ड्राई फ्रूट्स", "🌰", 145],
        ["खरबूजा बीज (Muskmelon Seeds 200g)", "ड्राई फ्रूट्स", "🌱", 95],
        ["आलू भुजिया (Aloo Bhujia 1kg)", "ड्राई फ्रूट्स", "🥨", 210],
        ["मिक्सचर नमकीन (Navratan Mixture 1kg)", "ड्राई फ्रूट्स", "🥨", 195],
        ["ग्लूकोज बिस्किट (Parle-G Family Pack)", "ड्राई फ्रूट्स", "🍪", 80],
        ["क्रीम बिस्किट (Cream Biscuits Pack)", "ड्राई फ्रूट्स", "🍪", 60],
        ["डाइजेस्टिव बिस्किट (Digestive Pack)", "ड्राई फ्रूट्स", "🍪", 95],
        ["चॉकलेट पैक (Family Chocolate Pack)", "ड्राई फ्रूट्स", "🍫", 150],

        ["आलू (Fresh Potatoes 5kg)", "सब्जी-डेयरी", "🥔", 120],
        ["प्याज (Red Onions 5kg)", "सब्जी-डेयरी", "🧅", 160],
        ["टमाटर (Fresh Tomatoes 2kg)", "सब्जी-डेयरी", "🍅", 80],
        ["लहसुन (Garlic / Lahsun 500g)", "सब्जी-डेयरी", "🧄", 90],
        ["अदरक (Fresh Ginger / Adrak 250g)", "सब्जी-डेयरी", "🫚", 45],
        ["हरी मिर्च (Green Chillies 250g)", "सब्जी-डेयरी", "🌶️", 25],
        ["नींबू (Fresh Lemons 250g)", "सब्जी-डेयरी", "🍋", 35],
        ["हरा धनिया (Fresh Coriander Bunch)", "सब्जी-डेयरी", "🌿", 20],
        ["फूलगोभी (Cauliflower 1kg)", "सब्जी-डेयरी", "🥦", 45],
        ["पत्तागोभी (Cabbage 1kg)", "सब्जी-डेयरी", "🥬", 35],
        ["भिंडी (Lady Finger 1kg)", "सब्जी-डेयरी", "🥒", 50],
        ["बैंगन (Brinjal 1kg)", "सब्जी-डेयरी", "🍆", 40],
        ["लौकी (Bottle Gourd 1kg)", "सब्जी-डेयरी", "🥒", 35],
        ["पालक (Fresh Spinach 500g)", "सब्जी-डेयरी", "🥬", 25],
        ["गाजर (Carrots 1kg)", "सब्जी-डेयरी", "🥕", 40],
        ["खीरा (Cucumber 1kg)", "सब्जी-डेयरी", "🥒", 35],
        ["दूध पैकेट (Full Cream Milk 2L)", "सब्जी-डेयरी", "🥛", 132],
        ["दही कप (Fresh Curd / Dahi 1kg)", "सब्जी-डेयरी", "🥣", 75],
        ["छाछ / मट्ठा (Buttermilk 1L)", "सब्जी-डेयरी", "🥛", 40],
        ["अंडे ट्रे (Farm Eggs 12 pcs)", "सब्जी-डेयरी", "🥚", 84],

        ["कपड़े धोने का सर्फ (Detergent Powder 4kg)", "सफाई-घरेलू", "🧺", 440],
        ["लिक्विड डिटर्जेंट (Liquid Detergent 2L)", "सफाई-घरेलू", "🧴", 320],
        ["कपड़े धोने का साबुन (Detergent Bar 4 Pack)", "सफाई-घरेलू", "🧼", 85],
        ["बर्तन धोने का लिक्विड (Dishwash Gel 750ml)", "सफाई-घरेलू", "🍽️", 155],
        ["बर्तन धोने का बार (Dishwash Bar 3 Pack)", "सफाई-घरेलू", "🧼", 60],
        ["बर्तन जूना स्टील (Steel Scrubber 3 pcs)", "सफाई-घरेलू", "🧽", 45],
        ["फिनाइल / फ्लोर क्लीनर (Floor Cleaner 2L)", "सफाई-घरेलू", "🧹", 190],
        ["टॉयलेट क्लीनर (Harpic Toilet Cleaner 1L)", "सफाई-घरेलू", "🚽", 175],
        ["ग्लास क्लीनर (Colin Spray 500ml)", "सफाई-घरेलू", "🪟", 95],
        ["फूल झाड़ू (Soft Broom / Jhadu)", "सफाई-घरेलू", "🧹", 110],
        ["सींक झाड़ू (Hard Broom)", "सफाई-घरेलू", "🧹", 65],
        ["पोंछा मॉप (Floor Mop Stick)", "सफाई-घरेलू", "🪣", 240],
        ["कचरा बैग (Garbage Bags Roll 30 pcs)", "सफाई-घरेलू", "🗑️", 75],
        ["एल्युमिनियम फॉयल (Aluminium Foil 18m)", "सफाई-घरेलू", "🧻", 115],
        ["टिश्यू पेपर बॉक्स (Facial Tissues)", "सफाई-घरेलू", "🧻", 65],
        ["किचन टॉवल रोल (Kitchen Tissue Roll)", "सफाई-घरेलू", "🧻", 85],
        ["मच्छर भगाने की कॉइल (Mosquito Coil)", "सफाई-घरेलू", "🦟", 48],
        ["मच्छर लिक्विड रिफिल (All-Out Refill 2 Pack)", "सफाई-घरेलू", "🔌", 145],
        ["रूम फ्रेशनर स्प्रे (Room Freshener)", "सफाई-घरेलू", "🌸", 150],
        ["कपूर की टिकिया (Camphor / Kapoor 100g)", "सफाई-घरेलू", "🕯️", 85],
        ["अगरबत्ती पैक (Incense Sticks Pack)", "सफाई-घरेलू", "🪔", 50],
        ["धूप बत्ती (Dhoop Cones Box)", "सफाई-घरेलू", "🪔", 45],
        ["पूजा का तेल (Puja Til Oil 500ml)", "सफाई-घरेलू", "🪔", 95],
        ["माचिस बंडल (Matchbox 10 Pack)", "सफाई-घरेलू", "🔥", 20],
        ["एलईडी बल्ब (9W LED Bulb)", "सफाई-घरेलू", "💡", 90],

        ["नहाने का साबुन (Bathing Soap 4 Pack)", "पर्सनल केयर", "🧼", 145],
        ["हैंडवॉश रिफिल (Liquid Handwash 750ml)", "पर्सनल केयर", "🧴", 115],
        ["शैम्पू बोतल (Hair Shampoo 650ml)", "पर्सनल केयर", "🧴", 340],
        ["हेयर कंडीशनर (Hair Conditioner 200ml)", "पर्सनल केयर", "🧴", 180],
        ["नारियल हेयर ऑयल (Coconut Hair Oil 500ml)", "पर्सनल केयर", "🥥", 175],
        ["आंवला हेयर ऑयल (Amla Hair Oil 450ml)", "पर्सनल केयर", "🌿", 160],
        ["टूथपेस्ट फैमिली पैक (Toothpaste 300g)", "पर्सनल केयर", "🪥", 145],
        ["टूथब्रश सेट (Toothbrush 4 Pack)", "पर्सनल केयर", "🪥", 95],
        ["माउथवॉश (Mouthwash 250ml)", "पर्सनल केयर", "💧", 125],
        ["फेस वॉश (Neem Face Wash 150ml)", "पर्सनल केयर", "🧴", 140],
        ["बॉडी लोशन (Moisturizing Lotion 400ml)", "पर्सनल केयर", "🧴", 230],
        ["कोल्ड क्रीम (Winter Cream 100ml)", "पर्सनल केयर", "❄️", 110],
        ["टैल्कम पाउडर (Talcum Powder 400g)", "पर्सनल केयर", "✨", 165],
        ["डियोड्रेंट स्प्रे (Deodorant Body Spray)", "पर्सनल केयर", "💨", 185],
        ["शेविंग रेजर पैक (Shaving Razor 5 pcs)", "पर्सनल केयर", "🪒", 95],
        ["शेविंग क्रीम (Shaving Cream Tube)", "पर्सनल केयर", "🪒", 75],
        ["सैनिटरी पैड्स (Sanitary Pads XL 15 pcs)", "पर्सनल केयर", "🩷", 140],
        ["नेल कटर (Stainless Nail Cutter)", "पर्सनल केयर", "✂️", 45],
        ["कंघी सेट (Hair Comb Set)", "पर्सनल केयर", "💇", 40],
        ["बैंड-एड और फर्स्ट एड (Band-Aid 20 Strips)", "पर्सनल केयर", "🩹", 50]
      ];

      return baseCatalog.slice(0, 200).map((item, idx) => ({
        id: 'rat_' + (idx + 1),
        sr: idx + 1,
        name: item[0],
        category: item[1],
        icon: item[2],
        price: item[3],
        photo: null,
        selected: false
      }));
    }

    // =========================================================
    // 2. APPLICATION STATE, LOCAL CACHE & FIRESTORE CLOUD SYNC
    // =========================================================
    const STORAGE_KEY = 'family_income_app_v1';

    const defaultState = {
      lang: 'hi',
      user: null,
      appLockPin: null,
      isLocked: false,
      activeView: 'desktop',
      rationFilter: 'ALL',
      rationSearch: '',
      rationItems: build200RationItems(),
      fashionItems: [
        { id: 'fash_1', name: 'बनारसी सिल्क साड़ी (Banarasi Saree)', size: 'Free Size', price: 1450, icon: '🥻', photo: null, selected: false },
        { id: 'fash_2', name: 'डिजाइनर ब्लाउज पीस (Blouse Piece)', size: '1 Meter', price: 320, icon: '👚', photo: null, selected: false },
        { id: 'fash_3', name: 'कॉटन पेटीकोट (Cotton Petticoat)', size: 'XL', price: 220, icon: '👗', photo: null, selected: false },
        { id: 'fash_4', name: 'लेडीज कॉटन कुर्ती सेट (Kurti Set)', size: 'L', price: 780, icon: '👘', photo: null, selected: false },
        { id: 'fash_5', name: 'मेन्स फॉर्मल शर्ट (Men Formal Shirt)', size: '40 / L', price: 650, icon: '👔', photo: null, selected: false },
        { id: 'fash_6', name: 'मेन्स जींस पैंट (Denim Jeans)', size: '32', price: 950, icon: '👖', photo: null, selected: false },
        { id: 'fash_7', name: 'बच्चों का पार्टी ड्रेस (Kids Dress)', size: '6-8 Yrs', price: 540, icon: '🧒', photo: null, selected: false },
        { id: 'fash_8', name: 'दुपट्टा / चुन्नी (Chiffon Dupatta)', size: '2.25m', price: 180, icon: '🧣', photo: null, selected: false }
      ],
      shoppingHistory: [],
      incomeRecords: [
        {
          id: 'inc_1',
          companyName: 'Raja Babu Digital Services',
          companyAddress: 'Main Market, India',
          companyMobile: '9876543210',
          personName: 'राजा बाबू (Raja Babu)',
          personAddress: 'वार्ड नं. 5, मुख्य बाजार',
          personMobile: '9876543210',
          pfAccount: 'PF-IN-8849201',
          govtAccount: 'SBI-30981234567',
          pfAmount: 3600,
          amount: 45000,
          date: new Date().toISOString().slice(0, 10),
          selected: true
        }
      ],
      kharchRecords: [
        {
          id: 'kh_1',
          whoSpent: 'राजा बाबू',
          paidTo: 'शर्मा किराना स्टोर',
          shopName: 'शर्मा जनरल स्टोर',
          itemDetails: 'घर का मासिक राशन व सब्जी',
          amount: 3200,
          date: new Date().toISOString().slice(0, 10)
        }
      ],
      loanRecords: [
        {
          id: 'ln_1',
          loanType: 'सरकारी लोन (Government Loan - MUDRA)',
          companyDetails: 'State Bank of India (SBI)',
          borrowerName: 'राजा बाबू',
          borrowerAddress: 'मुख्य बाजार',
          principalAmount: 50000,
          interestRate: 8,
          interestAdded: 0,
          paidAmount: 5000,
          takenDate: '2026-01-10',
          dueDate: '2026-12-30'
        }
      ],
      bimaRecords: [
        {
          id: 'bm_1',
          bimaType: 'LIC जीवन बीमा (LIC Policy)',
          companyBank: 'LIC of India',
          policyNumber: 'LIC-784512963',
          holderName: 'राजा बाबू',
          nominee: 'परिवार सदस्य',
          emiAmount: 1500,
          emiDayOfMonth: 15,
          paidCount: 1,
          totalPaid: 1500,
          lastPaidDate: new Date().toISOString().slice(0, 10),
          lastAutoCycle: ''
        }
      ],
      bachatData: {
        startDate: new Date(Date.now() - 4 * 86400000).toISOString().slice(0, 10),
        dailyRate: 20,
        manualExtraDays: 0,
        transactions: [
          {
            id: 'bc_init',
            type: 'AUTO_DEPOSIT',
            personName: 'ऑटो दैनिक बचत सिस्टम (₹20/दिन)',
            details: 'प्रारंभिक 5 दिनों की स्वतः जमा राशि',
            address: 'Family Income Piggy Bank',
            mobile: '9876543210',
            amount: 100,
            date: new Date().toISOString().slice(0, 10)
          }
        ]
      },
      notebookRecords: [
        {
          id: 'nb_1',
          title: 'परिवार का जरूरी हिसाब और नोट्स',
          content: 'इस महीने बच्चों की स्कूल फीस और बिजली बिल समय पर जमा करना है।',
          photo: null,
          date: new Date().toLocaleString('hi-IN')
        }
      ],
      complaints: []
    };

    let state = loadState();

    function normalizeStateShape(parsed) {
      const base = JSON.parse(JSON.stringify(defaultState));
      return {
        ...base,
        ...parsed,
        rationItems: Array.isArray(parsed?.rationItems) && parsed.rationItems.length >= 200 ? parsed.rationItems : base.rationItems,
        fashionItems: Array.isArray(parsed?.fashionItems) ? parsed.fashionItems : base.fashionItems,
        shoppingHistory: Array.isArray(parsed?.shoppingHistory) ? parsed.shoppingHistory : base.shoppingHistory,
        incomeRecords: Array.isArray(parsed?.incomeRecords) ? parsed.incomeRecords : base.incomeRecords,
        kharchRecords: Array.isArray(parsed?.kharchRecords) ? parsed.kharchRecords : base.kharchRecords,
        loanRecords: Array.isArray(parsed?.loanRecords) ? parsed.loanRecords : base.loanRecords,
        bimaRecords: Array.isArray(parsed?.bimaRecords) ? parsed.bimaRecords : base.bimaRecords,
        bachatData: {
          ...base.bachatData,
          ...(parsed?.bachatData || {}),
          transactions: Array.isArray(parsed?.bachatData?.transactions) ? parsed.bachatData.transactions : base.bachatData.transactions
        },
        notebookRecords: Array.isArray(parsed?.notebookRecords) ? parsed.notebookRecords : base.notebookRecords,
        complaints: Array.isArray(parsed?.complaints) ? parsed.complaints : base.complaints
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return JSON.parse(JSON.stringify(defaultState));
        return normalizeStateShape(JSON.parse(raw));
      } catch (e) {
        return JSON.parse(JSON.stringify(defaultState));
      }
    }

    function setSyncBadge(text, cls = 'text-emerald-300') {
      const el = document.getElementById('firestore-sync-status');
      if (el) {
        el.textContent = text;
        el.className = `text-[10px] mt-0.5 font-bold ${cls}`;
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast('Storage warning: कुछ बड़ी फोटो लोकल कैश में सेव नहीं हो पाईं', 'error');
      }
      updateTopSummaryCards();
      updateCartBadge();
      syncStateToFirestore(false);
    }

    let firestoreSyncTimer = null;
    function syncStateToFirestore(showFeedback = false) {
      const currentFirebaseUser = firebaseAuth?.currentUser;
      if (!firestoreDb || !currentFirebaseUser) {
        setSyncBadge(isOfflineDemoMode ? 'Mode: Offline Demo' : 'Firestore: Local Cache', 'text-amber-300');
        if (showFeedback) showToast('लोकल कैश सेव है। क्लाउड सिंक के लिए Firebase से लॉगिन करें।', 'info');
        return;
      }

      if (firestoreSyncTimer) clearTimeout(firestoreSyncTimer);
      firestoreSyncTimer = setTimeout(async () => {
        setSyncBadge('Firestore: Syncing...', 'text-amber-300');
        try {
          const payload = {
            ...state,
            user: {
              uid: currentFirebaseUser.uid,
              name: state.user?.name || currentFirebaseUser.displayName || 'User',
              email: currentFirebaseUser.email || '',
              phoneNumber: currentFirebaseUser.phoneNumber || ''
            },
            updatedAt: new Date().toISOString()
          };
          await firestoreDb.collection('users').doc(currentFirebaseUser.uid).collection('ledger').doc('main').set(payload, { merge: true });
          setSyncBadge('Firestore: Cloud Synced ✓', 'text-emerald-300');
          if (showFeedback) showToast('Firestore क्लाउड पर डेटा सिंक हो गया!', 'success');
        } catch (err) {
          console.error('Firestore write error:', err);
          setSyncBadge('Firestore: Sync Pending', 'text-rose-300');
          if (showFeedback) showToast('Firestore सिंक में त्रुटि: ' + (err.message || err), 'error');
        }
      }, showFeedback ? 0 : 450);
    }

    async function loadUserStateFromFirestore(fbUser) {
      if (!firestoreDb || !fbUser) return;
      setSyncBadge('Firestore: Loading...', 'text-amber-300');
      try {
        const docRef = firestoreDb.collection('users').doc(fbUser.uid).collection('ledger').doc('main');
        const snap = await docRef.get();
        const displayName = fbUser.displayName || fbUser.email || fbUser.phoneNumber || 'Raja Babu';
        const userObj = {
          uid: fbUser.uid,
          name: displayName,
          email: fbUser.email || '',
          phoneNumber: fbUser.phoneNumber || ''
        };

        if (snap.exists) {
          const cloudData = snap.data();
          state = normalizeStateShape({ ...state, ...cloudData, user: userObj });
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
          setSyncBadge('Firestore: Cloud Synced ✓', 'text-emerald-300');
        } else {
          state.user = userObj;
          saveState();
          setSyncBadge('Firestore: New Cloud Doc Ready ✓', 'text-emerald-300');
        }
      } catch (err) {
        console.warn('Firestore read error:', err);
        setSyncBadge('Firestore: Offline Cache', 'text-amber-300');
      }
    }

    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function compressImageFile(file, maxWidth = 800, quality = 0.72, callback) {
      if (!file) return callback(null);
      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          try {
            const scale = img.width > maxWidth ? maxWidth / img.width : 1;
            const canvas = document.createElement('canvas');
            canvas.width = Math.max(1, Math.round(img.width * scale));
            canvas.height = Math.max(1, Math.round(img.height * scale));
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            callback(canvas.toDataURL('image/jpeg', quality));
          } catch (err) {
            callback(ev.target.result);
          }
        };
        img.onerror = () => callback(ev.target.result);
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    // =========================================================
    // 3. BILINGUAL DICTIONARY & HELPERS
    // =========================================================
    const i18nDict = {
      hi: {
        appSub: 'फैमिली इनकम',
        netBalanceTitle: 'कुल शेष बैलेंस (Live Net Wallet Balance)',
        totalIncomeLabel: '+ कुल इनकम (Income)',
        totalKharchLabel: '- कुल खर्च (Kharch)',
        totalShoppingLabel: '- शॉपिंग (Shopping)',
        totalLoanPaidLabel: '- लोन जमा (Loan Paid)',
        totalBimaPaidLabel: '- बीमा EMI (LIC/Bima)'
      },
      en: {
        appSub: 'Smart Family Ledger',
        netBalanceTitle: 'Live Net Wallet Balance',
        totalIncomeLabel: '+ Total Income',
        totalKharchLabel: '- Total Expenses',
        totalShoppingLabel: '- Shopping Bills',
        totalLoanPaidLabel: '- Loan Paid',
        totalBimaPaidLabel: '- Bima EMI Paid'
      }
    };

    function toggleLanguage() {
      state.lang = state.lang === 'hi' ? 'en' : 'hi';
      saveState();
      applyLanguage();
      renderCurrentView();
      showToast(state.lang === 'hi' ? 'भाषा हिंदी में बदल गई है' : 'Language switched to English', 'success');
    }

    function applyLanguage() {
      const dict = i18nDict[state.lang] || i18nDict.hi;
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (dict[key]) el.textContent = dict[key];
      });
      const btn = document.getElementById('lang-toggle-btn');
      if (btn) btn.textContent = state.lang === 'hi' ? 'हिंदी / EN' : 'EN / हिंदी';
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      const colors = {
        success: 'bg-emerald-600 text-white border-emerald-400',
        error: 'bg-rose-600 text-white border-rose-400',
        info: 'bg-slate-900 text-white border-slate-700'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto px-4 py-3 rounded-2xl shadow-xl border text-xs font-bold flex items-center justify-between gap-2 transition transform ${colors[type] || colors.info}`;
      el.innerHTML = `<span>${escapeHtml(msg)}</span><button type="button" onclick="this.parentElement.remove()" class="opacity-75 hover:opacity-100"><i class="fa-solid fa-xmark"></i></button>`;
      container.appendChild(el);
      setTimeout(() => {
        if (el.parentElement) el.remove();
      }, 3500);
    }

    function openModal(id) {
      const m = document.getElementById(id);
      if (m) {
        m.classList.remove('hidden');
        m.classList.add('flex');
      }
    }

    function closeModal(id) {
      const m = document.getElementById(id);
      if (m) {
        m.classList.add('hidden');
        m.classList.remove('flex');
      }
    }

    // =========================================================
    // 4. FIREBASE AUTHENTICATION (EMAIL/PASSWORD, GOOGLE, PHONE OTP) & SIDEBAR
    // =========================================================
    function switchAuthTab(tab) {
      const emailForm = document.getElementById('email-login-form');
      const phoneBox = document.getElementById('phone-auth-box');
      const regForm = document.getElementById('register-form');

      const tabEmail = document.getElementById('tab-email');
      const tabPhone = document.getElementById('tab-phone');
      const tabReg = document.getElementById('tab-register');

      emailForm.classList.add('hidden');
      phoneBox.classList.add('hidden');
      regForm.classList.add('hidden');

      tabEmail.className = 'py-2 rounded-xl text-slate-300 hover:text-white transition';
      tabPhone.className = 'py-2 rounded-xl text-slate-300 hover:text-white transition';
      tabReg.className = 'py-2 rounded-xl text-slate-300 hover:text-white transition';

      if (tab === 'email') {
        emailForm.classList.remove('hidden');
        tabEmail.className = 'py-2 rounded-xl bg-emerald-500 text-slate-950 shadow transition';
      } else if (tab === 'phone') {
        phoneBox.classList.remove('hidden');
        tabPhone.className = 'py-2 rounded-xl bg-amber-400 text-slate-950 shadow transition';
        setupPhoneRecaptcha();
      } else {
        regForm.classList.remove('hidden');
        tabReg.className = 'py-2 rounded-xl bg-sky-400 text-slate-950 shadow transition';
      }
    }

    function setupPhoneRecaptcha() {
      if (!firebaseAuth || typeof firebase.auth.RecaptchaVerifier !== 'function') return;
      try {
        if (!phoneRecaptchaVerifier) {
          phoneRecaptchaVerifier = new firebase.auth.RecaptchaVerifier('recaptcha-container', {
            size: 'normal'
          });
          phoneRecaptchaVerifier.render().catch(() => {});
        }
      } catch (err) {
        console.warn('reCAPTCHA init note:', err);
      }
    }

    async function handleFirebaseRegister(e) {
      e.preventDefault();
      if (!firebaseAuth) {
        showToast('Firebase Auth उपलब्ध नहीं है', 'error');
        return;
      }
      const name = document.getElementById('reg-name').value.trim();
      const email = document.getElementById('reg-email').value.trim();
      const password = document.getElementById('reg-password').value;

      try {
        isOfflineDemoMode = false;
        const cred = await firebaseAuth.createUserWithEmailAndPassword(email, password);
        if (cred.user && name) {
          await cred.user.updateProfile({ displayName: name });
        }
        state.user = {
          uid: cred.user.uid,
          name: name || email,
          email: cred.user.email,
          phoneNumber: ''
        };
        saveState();
        logFirebaseEvent('sign_up', { method: 'email_password' });
        showToast('नया Firebase खाता बन गया!', 'success');
      } catch (err) {
        showToast('रजिस्ट्रेशन त्रुटि: ' + (err.message || err), 'error');
      }
    }

    async function handleFirebaseEmailLogin(e) {
      e.preventDefault();
      if (!firebaseAuth) {
        showToast('Firebase Auth उपलब्ध नहीं है', 'error');
        return;
      }
      const email = document.getElementById('login-email').value.trim();
      const password = document.getElementById('login-password').value;

      try {
        isOfflineDemoMode = false;
        const cred = await firebaseAuth.signInWithEmailAndPassword(email, password);
        state.user = {
          uid: cred.user.uid,
          name: cred.user.displayName || cred.user.email,
          email: cred.user.email,
          phoneNumber: cred.user.phoneNumber || ''
        };
        logFirebaseEvent('login', { method: 'email_password' });
        showToast('Email से लॉगिन सफल!', 'success');
      } catch (err) {
        showToast('लॉगिन त्रुटि: ' + (err.message || err), 'error');
      }
    }

    async function handleFirebaseGoogleSignIn() {
      if (!firebaseAuth) {
        showToast('Firebase Auth उपलब्ध नहीं है', 'error');
        return;
      }
      try {
        isOfflineDemoMode = false;
        const provider = new firebase.auth.GoogleAuthProvider();
        provider.addScope('email');
        provider.addScope('profile');
        const result = await firebaseAuth.signInWithPopup(provider);
        const u = result.user;
        state.user = {
          uid: u.uid,
          name: u.displayName || u.email || 'Google User',
          email: u.email || '',
          phoneNumber: u.phoneNumber || ''
        };
        logFirebaseEvent('login', { method: 'google' });
        showToast('Google साइन-इन सफल!', 'success');
      } catch (err) {
        if (err.code === 'auth/popup-blocked' || err.code === 'auth/operation-not-supported-in-this-environment') {
          try {
            const provider = new firebase.auth.GoogleAuthProvider();
            await firebaseAuth.signInWithRedirect(provider);
          } catch (redirErr) {
            showToast('Google लॉगिन त्रुटि: ' + (redirErr.message || redirErr), 'error');
          }
        } else {
          showToast('Google लॉगिन त्रुटि: ' + (err.message || err), 'error');
        }
      }
    }

    async function sendFirebasePhoneOTP() {
      if (!firebaseAuth) {
        showToast('Firebase Auth उपलब्ध नहीं है', 'error');
        return;
      }
      const rawPhone = document.getElementById('phone-auth-number').value.trim().replace(/\D/g, '');
      if (rawPhone.length < 10) {
        showToast('कृपया 10 अंकों का सही मोबाइल नंबर डालें', 'error');
        return;
      }
      const fullPhone = rawPhone.startsWith('91') && rawPhone.length === 12 ? '+' + rawPhone : '+91' + rawPhone.slice(-10);

      try {
        isOfflineDemoMode = false;
        setupPhoneRecaptcha();
        phoneConfirmationResult = await firebaseAuth.signInWithPhoneNumber(fullPhone, phoneRecaptchaVerifier);
        document.getElementById('otp-verify-section').classList.remove('hidden');
        logFirebaseEvent('phone_otp_sent', { country: 'IN' });
        showToast(`${fullPhone} पर OTP भेज दिया गया है!`, 'success');
      } catch (err) {
        showToast('OTP भेजने में त्रुटि: ' + (err.message || err), 'error');
      }
    }

    async function verifyFirebasePhoneOTP() {
      const code = document.getElementById('phone-otp-code').value.trim();
      if (!code || code.length < 4) {
        showToast('कृपया सही OTP कोड दर्ज करें', 'error');
        return;
      }
      if (!phoneConfirmationResult) {
        showToast('पहले OTP भेजें', 'error');
        return;
      }
      try {
        const cred = await phoneConfirmationResult.confirm(code);
        const u = cred.user;
        state.user = {
          uid: u.uid,
          name: u.phoneNumber || 'Phone User',
          email: u.email || '',
          phoneNumber: u.phoneNumber || ''
        };
        logFirebaseEvent('login', { method: 'phone_otp' });
        showToast('फोन OTP सत्यापित — लॉगिन सफल!', 'success');
      } catch (err) {
        showToast('गलत OTP या त्रुटि: ' + (err.message || err), 'error');
      }
    }

    function demoLogin() {
      isOfflineDemoMode = true;
      state.user = { uid: 'demo_raja_babu', name: 'राजा बाबू (Raja Babu)', email: 'famousphotopoint@gmail.com', phoneNumber: '+919876543210' };
      saveState();
      enterMainApp();
      showToast('ऑफ़लाइन डेमो मोड शुरू हो गया है!', 'info');
    }

    async function handleLogout() {
      toggleSidebar(false);
      isOfflineDemoMode = false;
      try {
        if (firebaseAuth && firebaseAuth.currentUser) {
          await firebaseAuth.signOut();
        }
      } catch (e) {}
      state.user = null;
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      document.getElementById('main-app').classList.add('hidden');
      document.getElementById('main-app').classList.remove('flex');
      document.getElementById('auth-screen').classList.remove('hidden');
      showToast('लॉगआउट हो गया है', 'info');
    }

    function enterMainApp() {
      document.getElementById('auth-screen').classList.add('hidden');
      document.getElementById('main-app').classList.remove('hidden');
      document.getElementById('main-app').classList.add('flex');
      document.getElementById('header-user-name').textContent = state.user ? state.user.name : 'Raja Babu';

      syncDailyBachatAuto();
      syncAutoBimaEMI();
      updateTopSummaryCards();
      updateCartBadge();
      applyLanguage();
      renderComplaintsList();

      if (state.appLockPin && state.isLocked) {
        showAppLockScreen('unlock');
      }
      navigateTo(state.activeView || 'desktop');
    }

    function toggleSidebar(open) {
      const backdrop = document.getElementById('sidebar-backdrop');
      const drawer = document.getElementById('sidebar-drawer');
      if (open) {
        backdrop.classList.remove('hidden');
        setTimeout(() => drawer.classList.remove('translate-x-full'), 10);
      } else {
        drawer.classList.add('translate-x-full');
        setTimeout(() => backdrop.classList.add('hidden'), 250);
      }
    }

    function shareAppLink() {
      shareTextRecord(`Family Income (फैमिली इनकम) - स्मार्ट पारिवारिक आय, खर्च, लोन, बीमा व बचत खाता ऐप।\nलिंक: ${window.location.href}`);
    }

    function copyAppLink() {
      navigator.clipboard?.writeText(window.location.href).then(() => {
        showToast('ऐप लिंक कॉपी हो गया!', 'success');
      }).catch(() => {
        showToast('लिंक: ' + window.location.href, 'info');
      });
    }

    function submitOwnerComplaint(e) {
      e.preventDefault();
      const name = document.getElementById('complaint-name').value.trim();
      const msg = document.getElementById('complaint-msg').value.trim();
      state.complaints.unshift({ name, msg, date: new Date().toLocaleDateString('hi-IN') });
      saveState();
      logFirebaseEvent('owner_complaint_submitted');
      renderComplaintsList();
      document.getElementById('complaint-name').value = '';
      document.getElementById('complaint-msg').value = '';
      const subject = encodeURIComponent('Family Income Complaint / Feedback - ' + name);
      const body = encodeURIComponent(`नाम/मोबाइल: ${name}\nसंदेश: ${msg}`);
      window.open(`mailto:famousphotopoint@gmail.com?subject=${subject}&body=${body}`, '_blank');
      showToast('शिकायत सेव हो गई है!', 'success');
    }

    function renderComplaintsList() {
      const el = document.getElementById('saved-complaints-list');
      if (!el) return;
      el.innerHTML = state.complaints.slice(0, 3).map(c => `
        <div class="bg-white p-2 rounded-lg border border-rose-100">
          <strong>${escapeHtml(c.name)}</strong> (${escapeHtml(c.date)}): ${escapeHtml(c.msg)}
        </div>
      `).join('');
    }

    // App Lock PIN
    let appLockMode = 'unlock';
    function triggerAppLockSetup() {
      if (state.appLockPin) {
        state.isLocked = true;
        saveState();
        showAppLockScreen('unlock');
      } else {
        showAppLockScreen('setup');
      }
    }

    function showAppLockScreen(mode) {
      appLockMode = mode;
      const overlay = document.getElementById('applock-overlay');
      const title = document.getElementById('applock-title');
      const sub = document.getElementById('applock-subtitle');
      const cancelBtn = document.getElementById('applock-cancel-btn');
      const input = document.getElementById('applock-input');
      input.value = '';
      if (mode === 'setup') {
        title.textContent = 'नया 4-अंकों का ऐप लॉक सेट करें';
        sub.textContent = 'अपना गुप्त PIN बनाएं (जैसे: 1234)';
        cancelBtn.classList.remove('hidden');
      } else {
        title.textContent = 'ऐप लॉक है (App Locked)';
        sub.textContent = 'खोलने के लिए अपना 4-अंकों का PIN डालें';
        cancelBtn.classList.add('hidden');
      }
      overlay.classList.remove('hidden');
      overlay.classList.add('flex');
    }

    function closeAppLockModal() {
      const overlay = document.getElementById('applock-overlay');
      overlay.classList.add('hidden');
      overlay.classList.remove('flex');
    }

    function submitAppLockPin() {
      const val = document.getElementById('applock-input').value.trim();
      if (val.length !== 4 || isNaN(val)) {
        showToast('कृपया 4 अंकों का नंबर दर्ज करें', 'error');
        return;
      }
      if (appLockMode === 'setup') {
        state.appLockPin = val;
        state.isLocked = true;
        saveState();
        closeAppLockModal();
        showToast('ऐप लॉक PIN सेट हो गया!', 'success');
      } else {
        if (val === state.appLockPin) {
          state.isLocked = false;
          saveState();
          closeAppLockModal();
          showToast('ऐप अनलॉक हो गया!', 'success');
        } else {
          showToast('गलत PIN! पुनः प्रयास करें', 'error');
        }
      }
    }

    // =========================================================
    // 5. AUTOMATIC NET BALANCE, BACHAT & BIMA EMI ENGINE
    // =========================================================
    function syncDailyBachatAuto() {
      const start = new Date(state.bachatData.startDate);
      const validStart = isNaN(start.getTime()) ? new Date() : start;
      const now = new Date();
      const diffDays = Math.max(1, Math.floor((now - validStart) / 86400000) + 1);
      const totalDays = diffDays + Number(state.bachatData.manualExtraDays || 0);
      const rate = Number(state.bachatData.dailyRate || 20);
      const autoEarned = totalDays * rate;

      const autoIdx = state.bachatData.transactions.findIndex(t => t.type === 'AUTO_DEPOSIT');
      const autoEntry = {
        id: 'bc_auto',
        type: 'AUTO_DEPOSIT',
        personName: `ऑटो दैनिक बचत सिस्टम (${totalDays} दिन × ₹${rate})`,
        details: `रोज ₹${rate} के हिसाब से स्वतः जुड़ने वाली बचत राशि`,
        address: 'Family Income Digital Gulak',
        mobile: state.user?.phoneNumber || '9876543210',
        amount: autoEarned,
        date: new Date().toISOString().slice(0, 10)
      };
      if (autoIdx >= 0) {
        state.bachatData.transactions[autoIdx] = autoEntry;
      } else {
        state.bachatData.transactions.unshift(autoEntry);
      }
    }

    function syncAutoBimaEMI() {
      const now = new Date();
      const todayDay = now.getDate();
      const cycleKey = `${now.getFullYear()}-${now.getMonth() + 1}`;
      let changed = false;

      state.bimaRecords.forEach(bm => {
        if (todayDay >= Number(bm.emiDayOfMonth || 15) && bm.lastAutoCycle !== cycleKey) {
          bm.lastAutoCycle = cycleKey;
          bm.paidCount = Number(bm.paidCount || 0) + 1;
          bm.totalPaid = Number(bm.totalPaid || 0) + Number(bm.emiAmount || 0);
          bm.lastPaidDate = now.toISOString().slice(0, 10);
          changed = true;
        }
      });

      if (changed) saveState();
    }

    function getBachatBalance() {
      syncDailyBachatAuto();
      let total = 0;
      state.bachatData.transactions.forEach(t => {
        if (t.type === 'WITHDRAW') total -= Number(t.amount || 0);
        else total += Number(t.amount || 0);
      });
      return Math.max(0, total);
    }

    function computeFinancialSummary() {
      const totalIncome = state.incomeRecords.reduce((sum, r) => sum + Number(r.amount || 0), 0);
      const totalKharch = state.kharchRecords.reduce((sum, r) => sum + Number(r.amount || 0), 0);
      const totalShopping = state.shoppingHistory.reduce((sum, r) => sum + Number(r.totalAmount || 0), 0);
      const totalLoanPaid = state.loanRecords.reduce((sum, r) => sum + Number(r.paidAmount || 0), 0);
      const totalBimaPaid = state.bimaRecords.reduce((sum, r) => sum + Number(r.totalPaid || 0), 0);
      const bachatBalance = getBachatBalance();

      const netBalance = totalIncome - totalKharch - totalShopping - totalLoanPaid - totalBimaPaid;

      return {
        totalIncome,
        totalKharch,
        totalShopping,
        totalLoanPaid,
        totalBimaPaid,
        bachatBalance,
        netBalance
      };
    }

    function updateTopSummaryCards() {
      const s = computeFinancialSummary();
      const fmt = n => '₹ ' + Number(n).toLocaleString('en-IN');
      const netEl = document.getElementById('top-net-balance');
      if (netEl) {
        netEl.textContent = fmt(s.netBalance);
        netEl.className = s.netBalance >= 0
          ? 'text-2xl sm:text-4xl font-extrabold text-amber-300 mt-0.5 tracking-tight'
          : 'text-2xl sm:text-4xl font-extrabold text-rose-400 mt-0.5 tracking-tight';
      }
      if (document.getElementById('stat-total-income')) document.getElementById('stat-total-income').textContent = fmt(s.totalIncome);
      if (document.getElementById('stat-total-kharch')) document.getElementById('stat-total-kharch').textContent = fmt(s.totalKharch);
      if (document.getElementById('stat-total-shopping')) document.getElementById('stat-total-shopping').textContent = fmt(s.totalShopping);
      if (document.getElementById('stat-total-loan-paid')) document.getElementById('stat-total-loan-paid').textContent = fmt(s.totalLoanPaid);
      if (document.getElementById('stat-total-bima-paid')) document.getElementById('stat-total-bima-paid').textContent = fmt(s.totalBimaPaid);
      if (document.getElementById('top-bachat-pill')) document.getElementById('top-bachat-pill').textContent = fmt(s.bachatBalance);
    }

    // =========================================================
    // 6. CART / SELECTED ITEMS MANAGEMENT
    // =========================================================
    function getAllSelectedShoppingItems() {
      const rSel = state.rationItems.filter(i => i.selected).map(i => ({ ...i, source: 'राशन (Ration)' }));
      const fSel = state.fashionItems.filter(i => i.selected).map(i => ({ ...i, source: 'फैशन (Fashion)' }));
      return [...rSel, ...fSel];
    }

    function updateCartBadge() {
      const count = getAllSelectedShoppingItems().length;
      const badge = document.getElementById('cart-badge');
      if (badge) badge.textContent = count;
    }

    function openSelectedCartModal() {
      const items = getAllSelectedShoppingItems();
      const body = document.getElementById('cart-modal-body');
      if (items.length === 0) {
        body.innerHTML = `<div class="text-center py-8 text-slate-500">अभी कोई आइटम नहीं चुना गया है। राशन या फैशन कैटलॉग से आइटम चुनें।</div>`;
      } else {
        const total = items.reduce((s, i) => s + Number(i.price || 0), 0);
        body.innerHTML = items.map((item, idx) => `
          <div class="flex items-center justify-between bg-slate-50 p-2.5 rounded-xl border border-slate-200">
            <div class="flex items-center gap-2.5">
              ${item.photo
                ? `<img src="${item.photo}" class="w-10 h-10 rounded-lg object-cover border" />`
                : `<span class="w-10 h-10 rounded-lg bg-white border flex items-center justify-center text-lg">${escapeHtml(item.icon || '📦')}</span>`
              }
              <div>
                <div class="font-bold text-slate-900">${idx + 1}. ${escapeHtml(item.name)}</div>
                <div class="text-[11px] text-slate-500">${escapeHtml(item.source)} • ₹${Number(item.price)}</div>
              </div>
            </div>
            <button type="button" onclick="deselectAnyItem('${item.id}')" class="px-2 py-1 rounded-lg bg-rose-100 text-rose-700 font-bold">हटाएं</button>
          </div>
        `).join('') + `
          <div class="mt-3 p-3 rounded-xl bg-emerald-50 border border-emerald-200 flex justify-between items-center font-extrabold text-sm text-emerald-900">
            <span>कुल चुने गए आइटम (${items.length}):</span>
            <span>₹ ${total.toLocaleString('en-IN')}</span>
          </div>
        `;
      }
      openModal('cart-modal');
    }

    function deselectAnyItem(id) {
      const r = state.rationItems.find(i => i.id === id);
      if (r) r.selected = false;
      const f = state.fashionItems.find(i => i.id === id);
      if (f) f.selected = false;
      saveState();
      openSelectedCartModal();
      if (state.activeView === 'ration' || state.activeView === 'fashion') renderCurrentView();
    }

    function confirmPurchaseFromCart() {
      const items = getAllSelectedShoppingItems();
      if (items.length === 0) {
        showToast('पहले कुछ आइटम चुनें', 'error');
        return;
      }
      const totalAmount = items.reduce((s, i) => s + Number(i.price || 0), 0);
      state.shoppingHistory.unshift({
        id: 'shop_' + Date.now(),
        itemsCount: items.length,
        summary: items.map(i => i.name).join(', '),
        totalAmount,
        date: new Date().toISOString().slice(0, 10)
      });
      state.rationItems.forEach(i => i.selected = false);
      state.fashionItems.forEach(i => i.selected = false);
      saveState();
      logFirebaseEvent('shopping_checkout', { items_count: items.length, total_amount: totalAmount });
      closeModal('cart-modal');
      renderCurrentView();
      showToast(`₹${totalAmount} का शॉपिंग बिल मुख्य बैलेंस से घट गया है!`, 'success');
    }

    // =========================================================
    // 7. NAVIGATION & ALL 8 CATALOGUES RENDERER
    // =========================================================
    function navigateTo(view) {
      state.activeView = view;
      saveState();
      logFirebaseEvent('screen_view', { view_name: view });
      renderCurrentView();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function renderCurrentView() {
      const vp = document.getElementById('app-viewport');
      if (!vp) return;

      switch (state.activeView) {
        case 'desktop': vp.innerHTML = renderDesktopGrid(); break;
        case 'shopping': vp.innerHTML = renderShoppingHub(); break;
        case 'ration': vp.innerHTML = renderRationView(); break;
        case 'fashion': vp.innerHTML = renderFashionView(); break;
        case 'income': vp.innerHTML = renderIncomeView(); break;
        case 'kharch': vp.innerHTML = renderKharchView(); break;
        case 'loan': vp.innerHTML = renderLoanView(); break;
        case 'bima': vp.innerHTML = renderBimaView(); break;
        case 'bachat': vp.innerHTML = renderBachatView(); break;
        case 'notebook': vp.innerHTML = renderNotebookView(); break;
        default: vp.innerHTML = renderDesktopGrid();
      }
    }

    function renderDesktopGrid() {
      const bachatBal = getBachatBalance();
      const totalLoanDue = state.loanRecords.reduce((s, l) => s + Math.max(0, (Number(l.principalAmount) + Number(l.interestAdded || 0)) - Number(l.paidAmount || 0)), 0);

      const catalogues = [
        { id: 'shopping', num: '1 & 2', title: 'शॉपिंग (Shopping)', sub: '1. राशन (200 आइटम) • 2. फैशन', badge: `${getAllSelectedShoppingItems().length} चुने हुए`, color: 'from-amber-500 to-orange-600', bg: 'bg-amber-50 border-amber-200', icon: 'fa-bag-shopping' },
        { id: 'ration', num: '1A', title: 'राशन लिस्ट (Ration)', sub: '200 घरेलू सामान • फोटो व प्रिंट', badge: `${state.rationItems.length} आइटम`, color: 'from-emerald-500 to-green-600', bg: 'bg-emerald-50 border-emerald-200', icon: 'fa-basket-shopping' },
        { id: 'fashion', num: '2', title: 'फैशन (Fashion)', sub: 'कपड़े रजिस्टर, फोटो व प्रिंट', badge: `${state.fashionItems.length} आइटम`, color: 'from-pink-500 to-rose-600', bg: 'bg-pink-50 border-pink-200', icon: 'fa-shirt' },
        { id: 'income', num: '3', title: 'इनकम (Income & PF)', sub: 'सैलरी, PF खाता, 10 व्यक्ति प्रिंट', badge: `${state.incomeRecords.length} रिकॉर्ड`, color: 'from-teal-500 to-emerald-700', bg: 'bg-teal-50 border-teal-200', icon: 'fa-money-bill-trend-up' },
        { id: 'kharch', num: '4', title: 'खर्च (Kharch)', sub: 'दुकान, सामान व दैनिक खर्च', badge: `${state.kharchRecords.length} एंट्री`, color: 'from-rose-500 to-red-600', bg: 'bg-rose-50 border-rose-200', icon: 'fa-receipt' },
        { id: 'loan', num: '5', title: 'लोन (Loan & ब्याज)', sub: 'बैंक/सरकारी लोन, बकाया जमा, ब्याज', badge: `बकाया ₹${totalLoanDue.toLocaleString('en-IN')}`, color: 'from-purple-600 to-indigo-700', bg: 'bg-purple-50 border-purple-200', icon: 'fa-hand-holding-dollar' },
        { id: 'bima', num: '6', title: 'बीमा (Bima & LIC)', sub: 'सरकारी बीमा, पॉलिसी व ऑटो EMI', badge: `${state.bimaRecords.length} पॉलिसी`, color: 'from-sky-500 to-blue-700', bg: 'bg-sky-50 border-sky-200', icon: 'fa-shield-heart' },
        { id: 'bachat', num: '7', title: 'बचत (Daily ₹20)', sub: 'रोज ₹20 ऑटो प्लस • निकासी फॉर्म', badge: `₹${bachatBal.toLocaleString('en-IN')}`, color: 'from-cyan-600 to-teal-700', bg: 'bg-cyan-50 border-cyan-200', icon: 'fa-piggy-bank' },
        { id: 'notebook', num: '8', title: 'नोटबुक (Notebook)', sub: 'मुंह से बोलकर लिखें • फोटो जोड़ें', badge: `${state.notebookRecords.length} नोट्स`, color: 'from-indigo-500 to-violet-700', bg: 'bg-indigo-50 border-indigo-200', icon: 'fa-microphone-lines' }
      ];

      return `
        <div class="mb-3 flex items-center justify-between">
          <h2 class="text-base sm:text-lg font-extrabold text-slate-800 flex items-center gap-2">
            <i class="fa-solid fa-grid-2 text-emerald-600"></i>
            <span>सभी कैटलॉग (All 8 Catalogues)</span>
          </h2>
          <button type="button" onclick="printFullMasterSummary()" class="px-3 py-1.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold flex items-center gap-1.5 shadow">
            <i class="fa-solid fa-print"></i> मास्टर रिपोर्ट प्रिंट
          </button>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 sm:gap-4">
          ${catalogues.map(cat => `
            <div onclick="navigateTo('${cat.id}')"
              class="cursor-pointer group rounded-3xl p-4 border ${cat.bg} shadow-sm hover:shadow-xl transition transform hover:-translate-y-0.5 flex flex-col justify-between">
              <div class="flex items-start justify-between gap-2">
                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br ${cat.color} text-white flex items-center justify-center text-xl shadow-md group-hover:scale-105 transition">
                  <i class="fa-solid ${cat.icon}"></i>
                </div>
                <span class="text-[10px] font-extrabold px-2 py-1 rounded-full bg-white/90 text-slate-800 border border-slate-200 shadow-2xs">
                  ${escapeHtml(cat.badge)}
                </span>
              </div>
              <div class="mt-3">
                <div class="text-[11px] font-bold text-slate-500">कैटलॉग #${escapeHtml(cat.num)}</div>
                <h3 class="font-extrabold text-sm sm:text-base text-slate-900 leading-snug">${escapeHtml(cat.title)}</h3>
                <p class="text-[11px] text-slate-600 mt-0.5 line-clamp-2">${escapeHtml(cat.sub)}</p>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function renderSubHeader(title, subtitle, iconClass, colorClass = 'text-emerald-600') {
      return `
        <div class="bg-white rounded-3xl p-4 border border-slate-200 shadow-sm mb-4 flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <button type="button" onclick="navigateTo('desktop')" class="w-10 h-10 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 flex items-center justify-center font-bold transition">
              <i class="fa-solid fa-arrow-left"></i>
            </button>
            <div>
              <h2 class="font-extrabold text-base sm:text-lg text-slate-900 flex items-center gap-2">
                <i class="fa-solid ${iconClass} ${colorClass}"></i> ${escapeHtml(title)}
              </h2>
              <p class="text-xs text-slate-500">${escapeHtml(subtitle)}</p>
            </div>
          </div>
          <button type="button" onclick="navigateTo('desktop')" class="px-3 py-1.5 rounded-xl bg-emerald-50 text-emerald-700 border border-emerald-200 text-xs font-bold">
            <i class="fa-solid fa-house mr-1"></i> डेस्कटॉप
          </button>
        </div>
      `;
    }

    // SHOPPING HUB, RATION, FASHION
    function renderShoppingHub() {
      return `
        ${renderSubHeader('1. शॉपिंग कैटलॉग (Shopping)', 'राशन (200 आइटम) और फैशन चुनें', 'fa-bag-shopping', 'text-amber-600')}
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div onclick="navigateTo('ration')" class="cursor-pointer bg-gradient-to-br from-emerald-600 to-teal-700 text-white rounded-3xl p-6 shadow-lg hover:shadow-xl transition">
            <div class="w-14 h-14 rounded-2xl bg-white/20 flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-basket-shopping"></i></div>
            <h3 class="text-xl font-extrabold">1. राशन (Ration Store)</h3>
            <p class="text-xs text-emerald-100 mt-1">200 अलग-अलग घरेलू राशन आइटम पहले से सेट हैं। नया आइटम फोटो सहित जोड़ें, चुनें और एक साथ प्रिंट व शेयर करें।</p>
            <div class="mt-4 inline-flex items-center gap-2 bg-white text-emerald-900 px-4 py-2 rounded-xl text-xs font-extrabold">
              राशन खोलें (${state.rationItems.length} आइटम) <i class="fa-solid fa-arrow-right"></i>
            </div>
          </div>

          <div onclick="navigateTo('fashion')" class="cursor-pointer bg-gradient-to-br from-pink-600 to-rose-700 text-white rounded-3xl p-6 shadow-lg hover:shadow-xl transition">
            <div class="w-14 h-14 rounded-2xl bg-white/20 flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-shirt"></i></div>
            <h3 class="text-xl font-extrabold">2. फैशन (Fashion Store)</h3>
            <p class="text-xs text-pink-100 mt-1">कपड़े और फैशन आइटम फोटो सहित अपलोड/रजिस्टर करें, एक साथ चुनकर प्रिंट आउट निकालें, एडिट व शेयर करें।</p>
            <div class="mt-4 inline-flex items-center gap-2 bg-white text-pink-900 px-4 py-2 rounded-xl text-xs font-extrabold">
              फैशन खोलें (${state.fashionItems.length} आइटम) <i class="fa-solid fa-arrow-right"></i>
            </div>
          </div>
        </div>
      `;
    }

    function renderRationView() {
      const categories = ['ALL', 'अनाज', 'दालें', 'तेल और घी', 'मसाले', 'नमक-चीनी-चाय', 'ड्राई फ्रूट्स', 'सब्जी-डेयरी', 'सफाई-घरेलू', 'पर्सनल केयर', 'कस्टम'];
      const filtered = state.rationItems.filter(item => {
        const matchCat = state.rationFilter === 'ALL' || item.category === state.rationFilter;
        const matchText = !state.rationSearch || item.name.toLowerCase().includes(state.rationSearch.toLowerCase());
        return matchCat && matchText;
      });
      const selectedCount = state.rationItems.filter(i => i.selected).length;
      const selectedTotal = state.rationItems.filter(i => i.selected).reduce((s, i) => s + Number(i.price || 0), 0);

      return `
        ${renderSubHeader('1. राशन कैटलॉग (200+ आइटम)', 'आइटम चुनें, नया रजिस्टर करें, एक साथ जोड़कर प्रिंट व शेयर करें', 'fa-basket-shopping', 'text-emerald-600')}

        <div class="bg-emerald-900 text-white rounded-2xl p-3 mb-4 flex flex-wrap items-center justify-between gap-2 shadow-md">
          <div class="text-xs">
            <span class="font-extrabold text-amber-300">चुने गए राशन आइटम: ${selectedCount}</span>
            <span class="ml-2 bg-white/15 px-2 py-0.5 rounded-lg font-bold">कुल राशि: ₹ ${selectedTotal.toLocaleString('en-IN')}</span>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="printSelectedShoppingList('ration')" class="px-3 py-1.5 rounded-xl bg-amber-400 text-slate-950 font-extrabold text-xs flex items-center gap-1">
              <i class="fa-solid fa-print"></i> एक साथ प्रिंट आउट
            </button>
            <button type="button" onclick="shareSelectedShoppingList('ration')" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-slate-950 font-extrabold text-xs flex items-center gap-1">
              <i class="fa-brands fa-whatsapp"></i> लिस्ट शेयर
            </button>
            <button type="button" onclick="openSelectedCartModal()" class="px-3 py-1.5 rounded-xl bg-white/20 text-white font-bold text-xs">
              बिल फाइनल करें
            </button>
          </div>
        </div>

        <details class="bg-white rounded-3xl p-4 border border-slate-200 shadow-sm mb-4">
          <summary class="cursor-pointer font-extrabold text-sm text-emerald-800 flex items-center justify-between">
            <span><i class="fa-solid fa-circle-plus mr-1.5"></i> नया राशन आइटम अपलोड / रजिस्टर करें</span>
            <span class="text-xs bg-emerald-100 px-2.5 py-1 rounded-lg">खोलें +</span>
          </summary>
          <form onsubmit="addRationItem(event)" class="mt-3 pt-3 border-t border-slate-100 grid grid-cols-1 sm:grid-cols-4 gap-3 text-xs">
            <input type="text" id="new-rat-name" required placeholder="आइटम का नाम (जैसे: देसी गुड़ 2kg)"
              class="px-3 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emerald-500" />
            <input type="number" id="new-rat-price" required min="0" placeholder="रेट / कीमत (₹)"
              class="px-3 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emerald-500" />
            <input type="file" id="new-rat-photo" accept="image/*"
              class="px-3 py-2 rounded-xl border border-slate-300 bg-slate-50" />
            <button type="submit" class="py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold shadow">
              <i class="fa-solid fa-upload mr-1"></i> रजिस्टर करें
            </button>
          </form>
        </details>

        <div class="bg-white rounded-2xl p-3 border border-slate-200 mb-3 space-y-2">
          <input type="text" value="${escapeHtml(state.rationSearch)}" oninput="state.rationSearch = this.value; renderCurrentView();"
            placeholder="200 राशन आइटम में नाम से खोजें (जैसे: आटा, दाल, तेल, साबुन)..."
            class="w-full px-3 py-2 rounded-xl bg-slate-50 border border-slate-200 text-xs focus:outline-none focus:border-emerald-500" />
          <div class="flex gap-1.5 overflow-x-auto pb-1">
            ${categories.map(c => `
              <button type="button" onclick="state.rationFilter='${c}'; renderCurrentView();"
                class="shrink-0 px-3 py-1 rounded-full text-[11px] font-bold transition ${state.rationFilter === c ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'}">
                ${c === 'ALL' ? 'सभी (200)' : escapeHtml(c)}
              </button>
            `).join('')}
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5">
          ${filtered.map(item => `
            <div class="bg-white rounded-2xl p-3 border ${item.selected ? 'border-emerald-500 ring-2 ring-emerald-200 bg-emerald-50/30' : 'border-slate-200'} flex items-center justify-between gap-2 transition">
              <div onclick="toggleRationSelect('${item.id}')" class="flex items-center gap-2.5 cursor-pointer flex-1 min-w-0">
                <input type="checkbox" ${item.selected ? 'checked' : ''} class="w-4 h-4 accent-emerald-600 rounded shrink-0" />
                ${item.photo
                  ? `<img src="${item.photo}" class="w-11 h-11 rounded-xl object-cover border shrink-0" />`
                  : `<div class="w-11 h-11 rounded-xl bg-amber-50 border border-amber-200 flex items-center justify-center text-xl shrink-0">${escapeHtml(item.icon)}</div>`
                }
                <div class="min-w-0">
                  <div class="text-[10px] font-bold text-emerald-700">#${item.sr} • ${escapeHtml(item.category)}</div>
                  <div class="font-bold text-xs text-slate-900 truncate">${escapeHtml(item.name)}</div>
                  <div class="text-xs font-extrabold text-slate-700">₹ ${Number(item.price)}</div>
                </div>
              </div>
              <div class="flex items-center gap-1 shrink-0">
                <button type="button" onclick="editRationPrice('${item.id}')" title="रेट बदलें" class="w-7 h-7 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-600 text-xs flex items-center justify-center">
                  <i class="fa-solid fa-pen"></i>
                </button>
                <button type="button" onclick="shareRationItemById('${item.id}')" title="शेयर करें" class="w-7 h-7 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-700 text-xs flex items-center justify-center">
                  <i class="fa-solid fa-share-nodes"></i>
                </button>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function shareRationItemById(id) {
      const item = state.rationItems.find(i => i.id === id);
      if (item) shareSingleItem(item.name, item.price);
    }

    function toggleRationSelect(id) {
      const item = state.rationItems.find(i => i.id === id);
      if (item) {
        item.selected = !item.selected;
        saveState();
        renderCurrentView();
      }
    }

    function editRationPrice(id) {
      const item = state.rationItems.find(i => i.id === id);
      if (!item) return;
      const existing = document.getElementById('inline-edit-bar');
      if (existing) existing.remove();
      const bar = document.createElement('div');
      bar.id = 'inline-edit-bar';
      bar.className = 'fixed bottom-4 left-4 right-4 max-w-md mx-auto z-50 bg-slate-900 text-white p-4 rounded-2xl shadow-2xl border border-slate-700 flex items-center gap-2';
      bar.innerHTML = `
        <div class="flex-1">
          <div class="text-[11px] text-amber-300 font-bold truncate">${escapeHtml(item.name)}</div>
          <input type="number" id="edit-rat-price-val" value="${Number(item.price)}" class="w-full mt-1 px-3 py-1.5 rounded-lg bg-slate-800 text-white text-xs border border-slate-600" />
        </div>
        <button type="button" onclick="saveRationPriceEdit('${id}')" class="px-3 py-2 rounded-xl bg-emerald-500 text-slate-950 font-extrabold text-xs">सेव</button>
        <button type="button" onclick="this.parentElement.remove()" class="px-2.5 py-2 rounded-xl bg-slate-700 text-xs">✕</button>
      `;
      document.body.appendChild(bar);
    }

    function saveRationPriceEdit(id) {
      const item = state.rationItems.find(i => i.id === id);
      const val = Number(document.getElementById('edit-rat-price-val').value);
      if (item && val >= 0) {
        item.price = val;
        saveState();
        renderCurrentView();
        showToast('रेट अपडेट हो गया!', 'success');
      }
      const bar = document.getElementById('inline-edit-bar');
      if (bar) bar.remove();
    }

    function addRationItem(e) {
      e.preventDefault();
      const name = document.getElementById('new-rat-name').value.trim();
      const price = Number(document.getElementById('new-rat-price').value);
      const fileInput = document.getElementById('new-rat-photo');

      const finishAdd = (photoData) => {
        state.rationItems.unshift({
          id: 'rat_' + Date.now(),
          sr: state.rationItems.length + 1,
          name,
          category: 'कस्टम',
          icon: '🛒',
          price,
          photo: photoData,
          selected: true
        });
        saveState();
        renderCurrentView();
        showToast('नया राशन आइटम जुड़ गया है!', 'success');
      };

      if (fileInput.files && fileInput.files[0]) {
        compressImageFile(fileInput.files[0], 800, 0.72, finishAdd);
      } else {
        finishAdd(null);
      }
    }

    function renderFashionView() {
      const selected = state.fashionItems.filter(i => i.selected);
      const total = selected.reduce((s, i) => s + Number(i.price || 0), 0);

      return `
        ${renderSubHeader('2. फैशन कैटलॉग (Fashion)', 'कपड़े अपलोड/रजिस्टर करें, चुनें, एक साथ प्रिंट, शेयर और एडिट करें', 'fa-shirt', 'text-pink-600')}

        <div class="bg-pink-900 text-white rounded-2xl p-3 mb-4 flex flex-wrap items-center justify-between gap-2 shadow">
          <div class="text-xs">
            <span class="font-extrabold text-amber-300">चुने गए कपड़े: ${selected.length}</span>
            <span class="ml-2 bg-white/15 px-2 py-0.5 rounded-lg font-bold">कुल: ₹ ${total.toLocaleString('en-IN')}</span>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" onclick="printSelectedShoppingList('fashion')" class="px-3 py-1.5 rounded-xl bg-amber-400 text-slate-950 font-extrabold text-xs">
              <i class="fa-solid fa-print mr-1"></i> एक साथ प्रिंट आउट
            </button>
            <button type="button" onclick="shareSelectedShoppingList('fashion')" class="px-3 py-1.5 rounded-xl bg-emerald-400 text-slate-950 font-extrabold text-xs">
              <i class="fa-brands fa-whatsapp mr-1"></i> शेयर करें
            </button>
          </div>
        </div>

        <div class="bg-white rounded-3xl p-4 border border-pink-200 shadow-sm mb-4">
          <h3 class="font-extrabold text-sm text-pink-800 mb-3"><i class="fa-solid fa-cloud-arrow-up mr-1.5"></i> नया फैशन आइटम अपलोड / रजिस्टर करें</h3>
          <form onsubmit="addFashionItem(event)" class="grid grid-cols-1 sm:grid-cols-5 gap-2.5 text-xs">
            <input type="text" id="fash-name" required placeholder="कपड़े का नाम (जैसे: सिल्क साड़ी)"
              class="px-3 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-pink-500" />
            <input type="text" id="fash-size" placeholder="साइज / विवरण (जैसे: XL / Free)"
              class="px-3 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-pink-500" />
            <input type="number" id="fash-price" required min="0" placeholder="कीमत / रेट (₹)"
              class="px-3 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-pink-500" />
            <input type="file" id="fash-photo" accept="image/*"
              class="px-2.5 py-2 rounded-xl border border-slate-300 bg-slate-50" />
            <button type="submit" class="py-2.5 px-4 rounded-xl bg-pink-600 hover:bg-pink-700 text-white font-extrabold shadow">
              सबमिट / अपलोड
            </button>
          </form>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
          ${state.fashionItems.map(item => `
            <div class="bg-white rounded-2xl p-3.5 border ${item.selected ? 'border-pink-500 ring-2 ring-pink-200 bg-pink-50/20' : 'border-slate-200'} shadow-xs flex flex-col justify-between">
              <div onclick="toggleFashionSelect('${item.id}')" class="flex items-center gap-3 cursor-pointer">
                <input type="checkbox" ${item.selected ? 'checked' : ''} class="w-4 h-4 accent-pink-600 rounded" />
                ${item.photo
                  ? `<img src="${item.photo}" class="w-16 h-16 rounded-xl object-cover border" />`
                  : `<div class="w-16 h-16 rounded-xl bg-pink-50 border border-pink-200 flex items-center justify-center text-3xl">${escapeHtml(item.icon || '👗')}</div>`
                }
                <div>
                  <div class="font-extrabold text-sm text-slate-900">${escapeHtml(item.name)}</div>
                  <div class="text-xs text-slate-500">साइज: ${escapeHtml(item.size || 'Standard')}</div>
                  <div class="text-sm font-extrabold text-pink-700 mt-0.5">₹ ${Number(item.price)}</div>
                </div>
              </div>
              <div class="mt-3 pt-2 border-t border-slate-100 flex justify-end gap-1.5 text-xs">
                <button type="button" onclick="editFashionItem('${item.id}')" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold">
                  <i class="fa-solid fa-pen mr-1"></i> एडिट
                </button>
                <button type="button" onclick="shareFashionItemById('${item.id}')" class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 font-bold">
                  <i class="fa-solid fa-share-nodes mr-1"></i> शेयर
                </button>
                <button type="button" onclick="deleteFashionItem('${item.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 font-bold">
                  <i class="fa-solid fa-trash"></i>
                </button>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function shareFashionItemById(id) {
      const item = state.fashionItems.find(i => i.id === id);
      if (item) shareSingleItem(`${item.name} (${item.size || 'Standard'})`, item.price);
    }

    function toggleFashionSelect(id) {
      const f = state.fashionItems.find(i => i.id === id);
      if (f) {
        f.selected = !f.selected;
        saveState();
        renderCurrentView();
      }
    }

    function addFashionItem(e) {
      e.preventDefault();
      const name = document.getElementById('fash-name').value.trim();
      const size = document.getElementById('fash-size').value.trim() || 'Free Size';
      const price = Number(document.getElementById('fash-price').value);
      const fileInput = document.getElementById('fash-photo');

      const finish = (photoData) => {
        state.fashionItems.unshift({
          id: 'fash_' + Date.now(),
          name,
          size,
          price,
          icon: '👗',
          photo: photoData,
          selected: true
        });
        saveState();
        renderCurrentView();
        showToast('फैशन आइटम अपलोड हो गया!', 'success');
      };

      if (fileInput.files && fileInput.files[0]) {
        compressImageFile(fileInput.files[0], 800, 0.72, finish);
      } else {
        finish(null);
      }
    }

    function editFashionItem(id) {
      const item = state.fashionItems.find(i => i.id === id);
      if (!item) return;
      const existing = document.getElementById('inline-edit-bar');
      if (existing) existing.remove();
      const bar = document.createElement('div');
      bar.id = 'inline-edit-bar';
      bar.className = 'fixed bottom-4 left-4 right-4 max-w-md mx-auto z-50 bg-slate-900 text-white p-4 rounded-2xl shadow-2xl border border-slate-700 space-y-2';
      bar.innerHTML = `
        <div class="text-xs font-bold text-pink-300">फैशन आइटम एडिट करें</div>
        <input type="text" id="ed-fash-name" value="${escapeHtml(item.name)}" class="w-full px-3 py-1.5 rounded-lg bg-slate-800 text-xs border border-slate-600" />
        <div class="flex gap-2">
          <input type="number" id="ed-fash-price" value="${Number(item.price)}" class="flex-1 px-3 py-1.5 rounded-lg bg-slate-800 text-xs border border-slate-600" />
          <button type="button" onclick="saveFashionEdit('${id}')" class="px-4 py-1.5 rounded-xl bg-emerald-500 text-slate-950 font-extrabold text-xs">सेव</button>
          <button type="button" onclick="this.parentElement.parentElement.remove()" class="px-3 py-1.5 rounded-xl bg-slate-700 text-xs">✕</button>
        </div>
      `;
      document.body.appendChild(bar);
    }

    function saveFashionEdit(id) {
      const item = state.fashionItems.find(i => i.id === id);
      if (item) {
        item.name = document.getElementById('ed-fash-name').value.trim() || item.name;
        item.price = Number(document.getElementById('ed-fash-price').value) || item.price;
        saveState();
        renderCurrentView();
        showToast('अपडेट हो गया!', 'success');
      }
      const bar = document.getElementById('inline-edit-bar');
      if (bar) bar.remove();
    }

    function deleteFashionItem(id) {
      state.fashionItems = state.fashionItems.filter(i => i.id !== id);
      saveState();
      renderCurrentView();
      showToast('आइटम हटा दिया गया', 'info');
    }

    // =========================================================
    // VIEW 3: INCOME CATALOGUE
    // =========================================================
    function renderIncomeView() {
      const selectedCount = state.incomeRecords.filter(r => r.selected).length;

      return `
        ${renderSubHeader('3. इनकम कैटलॉग (Income & PF)', 'कंपनी, PF खाता, सरकारी खाता व 10 व्यक्तियों का एक साथ प्रिंट आउट', 'fa-money-bill-trend-up', 'text-emerald-600')}

        <div class="bg-white rounded-3xl p-4 sm:p-5 border border-emerald-200 shadow-sm mb-4">
          <h3 class="font-extrabold text-sm text-emerald-900 mb-3">
            <i class="fa-solid fa-file-signature mr-1.5"></i> नया इनकम / सैलरी विवरण रजिस्टर करें
          </h3>
          <form onsubmit="saveIncomeRecord(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 text-xs">
            <div>
              <label class="font-bold text-slate-600 block mb-1">कंपनी का नाम (Company Name)*</label>
              <input type="text" id="inc-company" required placeholder="कंपनी / संस्था का नाम" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">कंपनी का पता (Company Address)*</label>
              <input type="text" id="inc-comp-addr" required placeholder="कंपनी का पूरा पता" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">कंपनी मोबाइल नंबर</label>
              <input type="tel" id="inc-comp-mob" placeholder="कंपनी संपर्क नंबर" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">व्यक्ति का नाम (Person Name)*</label>
              <input type="text" id="inc-person" required placeholder="कर्मचारी / व्यक्ति का नाम" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">व्यक्ति का पता (Person Address)*</label>
              <input type="text" id="inc-person-addr" required placeholder="घर का पता" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">व्यक्ति का मोबाइल नंबर*</label>
              <input type="tel" id="inc-person-mob" required placeholder="मोबाइल नंबर" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">PF खाता नंबर (PF Account No.)</label>
              <input type="text" id="inc-pf-acc" placeholder="UAN / PF Account Number" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">सरकारी / बैंक खाता नंबर</label>
              <input type="text" id="inc-govt-acc" placeholder="Govt / Bank Account Number" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">PF राशि (PF Amount ₹)</label>
              <input type="number" id="inc-pf-amt" value="0" placeholder="PF राशि" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-emerald-700 block mb-1">सैलरी / आय राशि (Income Amount ₹)*</label>
              <input type="number" id="inc-amount" required placeholder="कुल प्राप्त राशि (मुख्य बैलेंस में जुड़ेगी)" class="w-full px-3 py-2.5 rounded-xl border-2 border-emerald-400 font-bold" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">तारीख (Date)</label>
              <input type="date" id="inc-date" value="${new Date().toISOString().slice(0, 10)}" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div class="flex items-end gap-2">
              <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold shadow">
                <i class="fa-solid fa-check-circle mr-1"></i> सबमिट करें (Save)
              </button>
            </div>
          </form>
        </div>

        <div class="bg-slate-900 text-white rounded-2xl p-3 mb-3 flex flex-wrap items-center justify-between gap-2">
          <div class="text-xs font-bold">
            चयनित व्यक्ति: <span class="text-amber-300">${selectedCount}</span> (10 व्यक्तियों तक एक साथ प्रिंट निकालें)
          </div>
          <div class="flex gap-2">
            <button type="button" onclick="selectTop10Income()" class="px-3 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold">
              10 व्यक्ति चुनें
            </button>
            <button type="button" onclick="printSelectedIncomeRecords()" class="px-3 py-1.5 rounded-xl bg-amber-400 text-slate-950 font-extrabold text-xs flex items-center gap-1">
              <i class="fa-solid fa-print"></i> एक साथ प्रिंट आउट (${selectedCount})
            </button>
          </div>
        </div>

        <div class="space-y-3">
          ${state.incomeRecords.map((rec, idx) => `
            <div class="bg-white rounded-2xl p-4 border ${rec.selected ? 'border-emerald-500 ring-1 ring-emerald-300' : 'border-slate-200'} shadow-xs">
              <div class="flex flex-wrap items-start justify-between gap-2">
                <div class="flex items-start gap-2.5">
                  <input type="checkbox" ${rec.selected ? 'checked' : ''} onchange="toggleIncomeSelect('${rec.id}')" class="mt-1 w-4 h-4 accent-emerald-600" />
                  <div>
                    <div class="font-extrabold text-sm text-slate-900">${idx + 1}. ${escapeHtml(rec.personName)} <span class="text-xs font-normal text-slate-500">(${escapeHtml(rec.personMobile)})</span></div>
                    <div class="text-xs text-slate-600">कंपनी: <strong>${escapeHtml(rec.companyName)}</strong> • ${escapeHtml(rec.companyAddress)}</div>
                    <div class="text-[11px] text-slate-500 mt-1 flex flex-wrap gap-3">
                      <span>PF खाता: <strong>${escapeHtml(rec.pfAccount || 'N/A')}</strong> (₹${Number(rec.pfAmount || 0)})</span>
                      <span>सरकारी खाता: <strong>${escapeHtml(rec.govtAccount || 'N/A')}</strong></span>
                      <span>तारीख: ${escapeHtml(rec.date)}</span>
                    </div>
                  </div>
                </div>
                <div class="text-right">
                  <div class="text-base font-extrabold text-emerald-700">+ ₹ ${Number(rec.amount).toLocaleString('en-IN')}</div>
                  <div class="flex gap-1.5 mt-2 justify-end text-xs">
                    <button type="button" onclick="printSingleIncome('${rec.id}')" class="px-2.5 py-1 rounded-lg bg-slate-900 text-white font-bold"><i class="fa-solid fa-print"></i> प्रिंट</button>
                    <button type="button" onclick="shareIncomeById('${rec.id}')" class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 font-bold"><i class="fa-solid fa-share-nodes"></i> शेयर</button>
                    <button type="button" onclick="openEditModal('income', '${rec.id}')" class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800 font-bold"><i class="fa-solid fa-pen"></i> एडिट</button>
                    <button type="button" onclick="deleteIncome('${rec.id}')" class="px-2.5 py-1 rounded-lg bg-rose-100 text-rose-700 font-bold"><i class="fa-solid fa-trash"></i></button>
                  </div>
                </div>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function shareIncomeById(id) {
      const r = state.incomeRecords.find(x => x.id === id);
      if (r) shareTextRecord(`इनकम विवरण: ${r.personName} | कंपनी: ${r.companyName} | PF: ${r.pfAccount || '-'} | राशि: ₹${r.amount}`);
    }

    function saveIncomeRecord(e) {
      e.preventDefault();
      const rec = {
        id: 'inc_' + Date.now(),
        companyName: document.getElementById('inc-company').value.trim(),
        companyAddress: document.getElementById('inc-comp-addr').value.trim(),
        companyMobile: document.getElementById('inc-comp-mob').value.trim(),
        personName: document.getElementById('inc-person').value.trim(),
        personAddress: document.getElementById('inc-person-addr').value.trim(),
        personMobile: document.getElementById('inc-person-mob').value.trim(),
        pfAccount: document.getElementById('inc-pf-acc').value.trim(),
        govtAccount: document.getElementById('inc-govt-acc').value.trim(),
        pfAmount: Number(document.getElementById('inc-pf-amt').value || 0),
        amount: Number(document.getElementById('inc-amount').value || 0),
        date: document.getElementById('inc-date').value,
        selected: true
      };
      state.incomeRecords.unshift(rec);
      saveState();
      logFirebaseEvent('income_added', { amount: rec.amount });
      renderCurrentView();
      showToast(`₹${rec.amount} इनकम मुख्य बैलेंस में जुड़ गई!`, 'success');
    }

    function toggleIncomeSelect(id) {
      const r = state.incomeRecords.find(x => x.id === id);
      if (r) {
        r.selected = !r.selected;
        saveState();
        renderCurrentView();
      }
    }

    function selectTop10Income() {
      state.incomeRecords.forEach((r, idx) => r.selected = idx < 10);
      saveState();
      renderCurrentView();
      showToast('10 व्यक्तियों तक का चयन हो गया है', 'info');
    }

    function deleteIncome(id) {
      state.incomeRecords = state.incomeRecords.filter(x => x.id !== id);
      saveState();
      renderCurrentView();
      showToast('रिकॉर्ड हटाया गया', 'info');
    }

    // =========================================================
    // VIEW 4: KHARCH CATALOGUE
    // =========================================================
    function renderKharchView() {
      const totalKharch = state.kharchRecords.reduce((s, k) => s + Number(k.amount || 0), 0);

      return `
        ${renderSubHeader('4. खर्च कैटलॉग (Kharch Ledger)', 'किसने खर्च किया, किसको दिया, दुकान व सामान का अनलिमिटेड हिसाब', 'fa-receipt', 'text-rose-600')}

        <div class="bg-white rounded-3xl p-4 sm:p-5 border border-rose-200 shadow-sm mb-4">
          <h3 class="font-extrabold text-sm text-rose-900 mb-3">
            <i class="fa-solid fa-pen-to-square mr-1.5"></i> नया खर्च रजिस्टर करें (ऑटो बैलेंस से घटेगा)
          </h3>
          <form onsubmit="saveKharchRecord(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 text-xs">
            <div>
              <label class="font-bold text-slate-600 block mb-1">किसने खर्च किया (Who Spent)*</label>
              <input type="text" id="kh-who" required placeholder="जैसे: राजा बाबू / पत्नी" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">किसको दिया (Paid To Whom)*</label>
              <input type="text" id="kh-to" required placeholder="दुकानदार या व्यक्ति का नाम" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">किस दुकान से सामान लिया (Shop Name)</label>
              <input type="text" id="kh-shop" placeholder="दुकान का नाम व पता" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">क्या सामान लिया (Item Details)*</label>
              <input type="text" id="kh-item" required placeholder="सामान का पूरा विवरण" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-rose-700 block mb-1">राशि (Amount ₹)*</label>
              <input type="number" id="kh-amount" required placeholder="खर्च की राशि" class="w-full px-3 py-2.5 rounded-xl border-2 border-rose-400 font-bold" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">तारीख (Date)</label>
              <input type="date" id="kh-date" value="${new Date().toISOString().slice(0, 10)}" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div class="sm:col-span-2 lg:col-span-3">
              <button type="submit" class="w-full sm:w-auto py-2.5 px-6 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold shadow">
                <i class="fa-solid fa-check mr-1"></i> खर्च सबमिट करें
              </button>
            </div>
          </form>
        </div>

        <div class="bg-rose-950 text-white rounded-2xl p-3 mb-3 flex items-center justify-between">
          <div class="text-xs font-bold">कुल खर्च एंट्री: ${state.kharchRecords.length} • कुल राशि: <span class="text-amber-300">₹ ${totalKharch.toLocaleString('en-IN')}</span></div>
          <button type="button" onclick="printAllKharch()" class="px-3 py-1.5 rounded-xl bg-amber-400 text-slate-950 font-extrabold text-xs">
            <i class="fa-solid fa-print mr-1"></i> सभी खर्च प्रिंट करें
          </button>
        </div>

        <div class="space-y-2.5">
          ${state.kharchRecords.map((k, idx) => `
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-xs flex flex-wrap items-center justify-between gap-2">
              <div>
                <div class="font-extrabold text-sm text-slate-900">${idx + 1}. ${escapeHtml(k.itemDetails)}</div>
                <div class="text-xs text-slate-600 mt-0.5">
                  खर्चकर्ता: <strong>${escapeHtml(k.whoSpent)}</strong> • दिया: <strong>${escapeHtml(k.paidTo)}</strong> • दुकान: <strong>${escapeHtml(k.shopName || 'N/A')}</strong>
                </div>
                <div class="text-[11px] text-slate-400 mt-0.5">तारीख: ${escapeHtml(k.date)}</div>
              </div>
              <div class="text-right">
                <div class="text-base font-extrabold text-rose-600">- ₹ ${Number(k.amount).toLocaleString('en-IN')}</div>
                <div class="flex gap-1.5 mt-1.5 text-xs">
                  <button type="button" onclick="printSingleKharch('${k.id}')" class="px-2.5 py-1 rounded-lg bg-slate-900 text-white font-bold"><i class="fa-solid fa-print"></i> प्रिंट</button>
                  <button type="button" onclick="shareKharchById('${k.id}')" class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 font-bold"><i class="fa-solid fa-share-nodes"></i> शेयर</button>
                  <button type="button" onclick="openEditModal('kharch', '${k.id}')" class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800 font-bold"><i class="fa-solid fa-pen"></i> एडिट</button>
                  <button type="button" onclick="deleteKharch('${k.id}')" class="px-2.5 py-1 rounded-lg bg-rose-100 text-rose-700 font-bold"><i class="fa-solid fa-trash"></i></button>
                </div>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function shareKharchById(id) {
      const k = state.kharchRecords.find(x => x.id === id);
      if (k) shareTextRecord(`खर्च रसीद: ${k.itemDetails} | दुकान: ${k.shopName || '-'} | राशि: ₹${k.amount} | तारीख: ${k.date}`);
    }

    function saveKharchRecord(e) {
      e.preventDefault();
      const item = {
        id: 'kh_' + Date.now(),
        whoSpent: document.getElementById('kh-who').value.trim(),
        paidTo: document.getElementById('kh-to').value.trim(),
        shopName: document.getElementById('kh-shop').value.trim(),
        itemDetails: document.getElementById('kh-item').value.trim(),
        amount: Number(document.getElementById('kh-amount').value || 0),
        date: document.getElementById('kh-date').value
      };
      state.kharchRecords.unshift(item);
      saveState();
      logFirebaseEvent('expense_added', { amount: item.amount });
      renderCurrentView();
      showToast(`₹${item.amount} खर्च दर्ज हो गया और मुख्य बैलेंस से घट गया!`, 'success');
    }

    function deleteKharch(id) {
      state.kharchRecords = state.kharchRecords.filter(x => x.id !== id);
      saveState();
      renderCurrentView();
      showToast('खर्च हटाया गया', 'info');
    }

    // =========================================================
    // VIEW 5: LOAN CATALOGUE
    // =========================================================
    const LOAN_CATEGORIES = [
      'सामाजिक लोन (Social Loan)',
      'पर्सनल लोन (Personal Loan)',
      'फैमिली लोन (Family Loan)',
      'सरकारी लोन (Government Loan - PMMY / MUDRA)',
      'भारतीय स्टेट बैंक (SBI Bank Loan)',
      'पंजाब नेशनल बैंक (PNB Bank Loan)',
      'बैंक ऑफ इंडिया (Bank of India Loan)',
      'बैंक ऑफ बड़ौदा (Bank of Baroda Loan)',
      'HDFC / ICICI प्राइवेट बैंक लोन',
      'सहकारी समिति / माइक्रोफाइनेंस लोन'
    ];

    function renderLoanView() {
      return `
        ${renderSubHeader('5. लोन कैटलॉग (Loan & ब्याज हिसाब)', 'बकाया जमा बटन, अमाउंट जोड़ने व ब्याज पैदा करने का सिस्टम', 'fa-hand-holding-dollar', 'text-purple-600')}

        <div class="bg-white rounded-3xl p-4 sm:p-5 border border-purple-200 shadow-sm mb-4">
          <h3 class="font-extrabold text-sm text-purple-900 mb-3">
            <i class="fa-solid fa-landmark mr-1.5"></i> नया लोन रजिस्टर करें (अनलिमिटेड व्यक्ति जोड़ें)
          </h3>
          <form onsubmit="saveLoanRecord(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 text-xs">
            <div>
              <label class="font-bold text-purple-800 block mb-1">लोन व बैंक का प्रकार चुनें*</label>
              <select id="ln-type" class="w-full px-3 py-2.5 rounded-xl border-2 border-purple-300 bg-purple-50/40 font-bold text-slate-900">
                ${LOAN_CATEGORIES.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">किस से लोन लिया / कंपनी विवरण*</label>
              <input type="text" id="ln-company" required placeholder="बैंक शाखा / कंपनी / व्यक्ति का नाम" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">किसने लिया (Borrower Name)*</label>
              <input type="text" id="ln-borrower" required placeholder="लोन लेने वाले का नाम" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">पता (Address)*</label>
              <input type="text" id="ln-address" required placeholder="पूरा पता व मोबाइल" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-purple-800 block mb-1">कितना अमाउंट लिया (Principal ₹)*</label>
              <input type="number" id="ln-amount" required placeholder="लोन की राशि" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">कितना ब्याज दर (%)*</label>
              <input type="number" step="0.1" id="ln-rate" required value="10" placeholder="ब्याज दर (%)" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">कब लिया था (Date Taken)*</label>
              <input type="date" id="ln-taken" value="${new Date().toISOString().slice(0, 10)}" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">कब देना है (Due Date)*</label>
              <input type="date" id="ln-due" value="2026-12-31" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div class="flex items-end">
              <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-purple-700 hover:bg-purple-800 text-white font-extrabold shadow">
                <i class="fa-solid fa-check-circle mr-1"></i> लोन सबमिट करें
              </button>
            </div>
          </form>
        </div>

        <div class="space-y-3">
          ${state.loanRecords.map((ln, idx) => {
            const totalPayable = Number(ln.principalAmount) + Number(ln.interestAdded || 0);
            const remainingDue = Math.max(0, totalPayable - Number(ln.paidAmount || 0));
            return `
              <div class="bg-white rounded-3xl p-4 border border-purple-200 shadow-sm">
                <div class="flex flex-wrap items-start justify-between gap-2 border-b border-slate-100 pb-3">
                  <div>
                    <span class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-purple-100 text-purple-800">${escapeHtml(ln.loanType)}</span>
                    <h4 class="font-extrabold text-base text-slate-900 mt-1">${idx + 1}. ${escapeHtml(ln.borrowerName)} <span class="text-xs font-normal text-slate-500">(${escapeHtml(ln.borrowerAddress)})</span></h4>
                    <div class="text-xs text-slate-600">दाता/कंपनी: <strong>${escapeHtml(ln.companyDetails)}</strong> • ब्याज दर: <strong>${Number(ln.interestRate)}%</strong></div>
                    <div class="text-[11px] text-slate-500 mt-0.5">लिया: ${escapeHtml(ln.takenDate)} • देना है: <strong>${escapeHtml(ln.dueDate)}</strong></div>
                  </div>
                  <div class="text-right">
                    <div class="text-xs text-slate-500">मूलधन: ₹${Number(ln.principalAmount).toLocaleString('en-IN')} | ब्याज: ₹${Number(ln.interestAdded || 0).toLocaleString('en-IN')}</div>
                    <div class="text-xs text-emerald-700 font-bold">जमा किया: ₹${Number(ln.paidAmount || 0).toLocaleString('en-IN')}</div>
                    <div class="text-base font-extrabold text-rose-600 mt-0.5">शेष बकाया: ₹${remainingDue.toLocaleString('en-IN')}</div>
                  </div>
                </div>

                <div class="mt-3 flex flex-wrap gap-2 text-xs">
                  <button type="button" onclick="openLoanActionPrompt('${ln.id}', 'PAY')" class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold shadow-xs">
                    <i class="fa-solid fa-indian-rupee-sign mr-1"></i> बकाया जमा बटन
                  </button>
                  <button type="button" onclick="openLoanActionPrompt('${ln.id}', 'ADD')" class="px-3 py-2 rounded-xl bg-purple-600 hover:bg-purple-700 text-white font-extrabold shadow-xs">
                    <i class="fa-solid fa-plus mr-1"></i> अमाउंट और जोड़ें
                  </button>
                  <button type="button" onclick="generateLoanInterest('${ln.id}')" class="px-3 py-2 rounded-xl bg-amber-400 hover:bg-amber-500 text-slate-950 font-extrabold shadow-xs">
                    <i class="fa-solid fa-percent mr-1"></i> ब्याज जोड़ें (${Number(ln.interestRate)}%)
                  </button>
                  <button type="button" onclick="printSingleLoan('${ln.id}')" class="px-3 py-2 rounded-xl bg-slate-900 text-white font-bold">
                    <i class="fa-solid fa-print mr-1"></i> प्रिंट
                  </button>
                  <button type="button" onclick="shareLoanById('${ln.id}')" class="px-3 py-2 rounded-xl bg-emerald-100 text-emerald-800 font-bold">
                    <i class="fa-solid fa-share-nodes mr-1"></i> शेयर
                  </button>
                  <button type="button" onclick="openEditModal('loan', '${ln.id}')" class="px-3 py-2 rounded-xl bg-amber-100 text-amber-900 font-bold">
                    <i class="fa-solid fa-pen mr-1"></i> एडिट
                  </button>
                  <button type="button" onclick="deleteLoan('${ln.id}')" class="px-3 py-2 rounded-xl bg-rose-100 text-rose-700 font-bold">
                    <i class="fa-solid fa-trash"></i>
                  </button>
                </div>
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    function shareLoanById(id) {
      const ln = state.loanRecords.find(x => x.id === id);
      if (!ln) return;
      const totalPayable = Number(ln.principalAmount) + Number(ln.interestAdded || 0);
      const remainingDue = Math.max(0, totalPayable - Number(ln.paidAmount || 0));
      shareTextRecord(`लोन खाता: ${ln.borrowerName} | बैंक: ${ln.companyDetails} | कुल: ₹${totalPayable} | जमा: ₹${ln.paidAmount} | शेष बकाया: ₹${remainingDue}`);
    }

    function saveLoanRecord(e) {
      e.preventDefault();
      const item = {
        id: 'ln_' + Date.now(),
        loanType: document.getElementById('ln-type').value,
        companyDetails: document.getElementById('ln-company').value.trim(),
        borrowerName: document.getElementById('ln-borrower').value.trim(),
        borrowerAddress: document.getElementById('ln-address').value.trim(),
        principalAmount: Number(document.getElementById('ln-amount').value || 0),
        interestRate: Number(document.getElementById('ln-rate').value || 0),
        interestAdded: 0,
        paidAmount: 0,
        takenDate: document.getElementById('ln-taken').value,
        dueDate: document.getElementById('ln-due').value
      };
      state.loanRecords.unshift(item);
      saveState();
      renderCurrentView();
      showToast('नया लोन खाता जुड़ गया!', 'success');
    }

    function openLoanActionPrompt(id, actionType) {
      const ln = state.loanRecords.find(x => x.id === id);
      if (!ln) return;
      const existing = document.getElementById('inline-edit-bar');
      if (existing) existing.remove();
      const bar = document.createElement('div');
      bar.id = 'inline-edit-bar';
      bar.className = 'fixed bottom-4 left-4 right-4 max-w-md mx-auto z-50 bg-slate-900 text-white p-4 rounded-2xl shadow-2xl border border-slate-700 space-y-2';
      bar.innerHTML = `
        <div class="text-xs font-extrabold ${actionType === 'PAY' ? 'text-emerald-400' : 'text-purple-300'}">
          ${actionType === 'PAY' ? 'बकाया लोन जमा करें (मुख्य बैलेंस से घटेगा)' : 'लोन में और अमाउंट जोड़ें (Top-up)'}
        </div>
        <div class="flex gap-2">
          <input type="number" id="loan-action-amt" placeholder="राशि दर्ज करें (₹)" class="flex-1 px-3 py-2 rounded-xl bg-slate-800 text-white text-xs border border-slate-600" />
          <button type="button" onclick="executeLoanAction('${id}', '${actionType}')" class="px-4 py-2 rounded-xl bg-amber-400 text-slate-950 font-extrabold text-xs">पुष्टि करें</button>
          <button type="button" onclick="this.parentElement.parentElement.remove()" class="px-3 py-2 rounded-xl bg-slate-700 text-xs">✕</button>
        </div>
      `;
      document.body.appendChild(bar);
    }

    function executeLoanAction(id, actionType) {
      const ln = state.loanRecords.find(x => x.id === id);
      const val = Number(document.getElementById('loan-action-amt').value || 0);
      if (ln && val > 0) {
        if (actionType === 'PAY') {
          ln.paidAmount = Number(ln.paidAmount || 0) + val;
          showToast(`₹${val} लोन बकाया जमा हुआ और मुख्य बैलेंस से घट गया!`, 'success');
        } else {
          ln.principalAmount = Number(ln.principalAmount || 0) + val;
          showToast(`₹${val} अतिरिक्त लोन राशि जुड़ गई!`, 'success');
        }
        saveState();
        renderCurrentView();
      }
      const bar = document.getElementById('inline-edit-bar');
      if (bar) bar.remove();
    }

    function generateLoanInterest(id) {
      const ln = state.loanRecords.find(x => x.id === id);
      if (!ln) return;
      const interest = Math.round((Number(ln.principalAmount) * Number(ln.interestRate)) / 100);
      ln.interestAdded = Number(ln.interestAdded || 0) + interest;
      saveState();
      renderCurrentView();
      showToast(`${ln.interestRate}% के हिसाब से ₹${interest} ब्याज जोड़ा गया!`, 'info');
    }

    function deleteLoan(id) {
      state.loanRecords = state.loanRecords.filter(x => x.id !== id);
      saveState();
      renderCurrentView();
      showToast('लोन रिकॉर्ड हटाया गया', 'info');
    }

    // =========================================================
    // VIEW 6: BIMA CATALOGUE
    // =========================================================
    function renderBimaView() {
      const todayDay = new Date().getDate();
      const bimaTypes = [
        'प्रधानमंत्री जीवन ज्योति बीमा (PMJJBY)',
        'प्रधानमंत्री सुरक्षा बीमा योजना (PMSBY)',
        'अटल पेंशन योजना (APY Govt)',
        'LIC जीवन बीमा (LIC Policy)',
        'स्वास्थ्य बीमा (Ayushman / Health Insurance)',
        'वाहन बीमा (Bike / Car Insurance)',
        'फसल / ग्रामीण डाक जीवन बीमा (PLI / RPLI)'
      ];

      return `
        ${renderSubHeader('6. बीमा कैटलॉग (Bima & LIC EMI)', 'सरकारी बीमा, पॉलिसी नंबर और ऑटोमैटिक मासिक EMI सिस्टम', 'fa-shield-heart', 'text-sky-600')}

        <div class="bg-white rounded-3xl p-4 sm:p-5 border border-sky-200 shadow-sm mb-4">
          <h3 class="font-extrabold text-sm text-sky-900 mb-3">
            <i class="fa-solid fa-file-shield mr-1.5"></i> नया बीमा / पॉलिसी रजिस्टर करें
          </h3>
          <form onsubmit="saveBimaRecord(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 text-xs">
            <div>
              <label class="font-bold text-sky-800 block mb-1">बीमा योजना चुनें (Govt / LIC)*</label>
              <select id="bm-type" class="w-full px-3 py-2.5 rounded-xl border-2 border-sky-300 bg-sky-50/40 font-bold">
                ${bimaTypes.map(t => `<option value="${escapeHtml(t)}">${escapeHtml(t)}</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">बैंक / बीमा कंपनी का नाम*</label>
              <input type="text" id="bm-bank" required placeholder="जैसे: LIC / SBI / Post Office" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">पॉलिसी नंबर (Policy Number)*</label>
              <input type="text" id="bm-policy" required placeholder="सरकारी या LIC पॉलिसी नंबर" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">बीमा धारक का नाम (Holder Name)*</label>
              <input type="text" id="bm-holder" required placeholder="जिसके नाम बीमा है" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">नॉमिनी का नाम (Nominee)</label>
              <input type="text" id="bm-nominee" placeholder="वारिस / नॉमिनी का नाम" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div>
              <label class="font-bold text-sky-800 block mb-1">EMI / प्रीमियम राशि (₹)*</label>
              <input type="number" id="bm-emi" required placeholder="मासिक/वार्षिक किस्त राशि" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold" />
            </div>
            <div>
              <label class="font-bold text-slate-600 block mb-1">हर महीने EMI की तारीख (1-31)*</label>
              <input type="number" id="bm-day" min="1" max="31" required value="15" placeholder="तारीख (जैसे: 15)" class="w-full px-3 py-2.5 rounded-xl border border-slate-300" />
            </div>
            <div class="sm:col-span-2 flex items-end">
              <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-extrabold shadow">
                <i class="fa-solid fa-check-circle mr-1"></i> बीमा सबमिट करें
              </button>
            </div>
          </form>
        </div>

        <div class="space-y-3">
          ${state.bimaRecords.map((bm, idx) => {
            const isDueSoon = Math.abs(Number(bm.emiDayOfMonth) - todayDay) <= 5;
            return `
              <div class="bg-white rounded-3xl p-4 border ${isDueSoon ? 'border-amber-400 ring-2 ring-amber-100' : 'border-sky-200'} shadow-sm">
                <div class="flex flex-wrap items-start justify-between gap-2">
                  <div>
                    <div class="flex flex-wrap items-center gap-2">
                      <span class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-sky-100 text-sky-800">${escapeHtml(bm.bimaType)}</span>
                      <span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-800">ऑटो EMI तारीख: हर माह ${Number(bm.emiDayOfMonth)}</span>
                    </div>
                    <h4 class="font-extrabold text-base text-slate-900 mt-1">${idx + 1}. ${escapeHtml(bm.holderName)} • <span class="text-sky-700">${escapeHtml(bm.policyNumber)}</span></h4>
                    <div class="text-xs text-slate-600">कंपनी/बैंक: <strong>${escapeHtml(bm.companyBank)}</strong> • नॉमिनी: <strong>${escapeHtml(bm.nominee || 'N/A')}</strong></div>
                    <div class="text-[11px] text-slate-500 mt-0.5">अंतिम भुगतान: ${escapeHtml(bm.lastPaidDate || '-')} • कुल किस्तें जमा: ${Number(bm.paidCount || 0)}</div>
                  </div>
                  <div class="text-right">
                    <div class="text-xs text-slate-500">मासिक EMI: <strong>₹ ${Number(bm.emiAmount).toLocaleString('en-IN')}</strong></div>
                    <div class="text-base font-extrabold text-sky-700 mt-0.5">कुल जमा: ₹ ${Number(bm.totalPaid || 0).toLocaleString('en-IN')}</div>
                    <div class="flex flex-wrap gap-1.5 mt-2 justify-end text-xs">
                      <button type="button" onclick="payBimaEMINow('${bm.id}')" class="px-2.5 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold">
                        <i class="fa-solid fa-indian-rupee-sign mr-1"></i> EMI जमा करें
                      </button>
                      <button type="button" onclick="printSingleBima('${bm.id}')" class="px-2.5 py-1.5 rounded-xl bg-slate-900 text-white font-bold">
                        <i class="fa-solid fa-print"></i> प्रिंट
                      </button>
                      <button type="button" onclick="shareBimaById('${bm.id}')" class="px-2.5 py-1.5 rounded-xl bg-emerald-100 text-emerald-800 font-bold">
                        <i class="fa-solid fa-share-nodes"></i> शेयर
                      </button>
                      <button type="button" onclick="openEditModal('bima', '${bm.id}')" class="px-2.5 py-1.5 rounded-xl bg-amber-100 text-amber-800 font-bold">
                        <i class="fa-solid fa-pen"></i> एडिट
                      </button>
                      <button type="button" onclick="deleteBima('${bm.id}')" class="px-2.5 py-1.5 rounded-xl bg-rose-100 text-rose-700 font-bold">
                        <i class="fa-solid fa-trash"></i>
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    function shareBimaById(id) {
      const bm = state.bimaRecords.find(x => x.id === id);
      if (bm) shareTextRecord(`बीमा पॉलिसी: ${bm.bimaType} | पॉलिसी नं: ${bm.policyNumber} | नाम: ${bm.holderName} | EMI: ₹${bm.emiAmount} (तारीख ${bm.emiDayOfMonth})`);
    }

    function saveBimaRecord(e) {
      e.preventDefault();
      const item = {
        id: 'bm_' + Date.now(),
        bimaType: document.getElementById('bm-type').value,
        companyBank: document.getElementById('bm-bank').value.trim(),
        policyNumber: document.getElementById('bm-policy').value.trim(),
        holderName: document.getElementById('bm-holder').value.trim(),
        nominee: document.getElementById('bm-nominee').value.trim(),
        emiAmount: Number(document.getElementById('bm-emi').value || 0),
        emiDayOfMonth: Number(document.getElementById('bm-day').value || 15),
        paidCount: 0,
        totalPaid: 0,
        lastPaidDate: '-',
        lastAutoCycle: ''
      };
      state.bimaRecords.unshift(item);
      syncAutoBimaEMI();
      saveState();
      renderCurrentView();
      showToast('नई बीमा पॉलिसी जुड़ गई!', 'success');
    }

    function payBimaEMINow(id) {
      const bm = state.bimaRecords.find(x => x.id === id);
      if (!bm) return;
      bm.paidCount = Number(bm.paidCount || 0) + 1;
      bm.totalPaid = Number(bm.totalPaid || 0) + Number(bm.emiAmount || 0);
      bm.lastPaidDate = new Date().toISOString().slice(0, 10);
      saveState();
      renderCurrentView();
      showToast(`₹${bm.emiAmount} बीमा EMI जमा हो गई और मुख्य बैलेंस से घट गई!`, 'success');
    }

    function deleteBima(id) {
      state.bimaRecords = state.bimaRecords.filter(x => x.id !== id);
      saveState();
      renderCurrentView();
      showToast('बीमा पॉलिसी हटाई गई', 'info');
    }

    // =========================================================
    // VIEW 7: BACHAT CATALOGUE
    // =========================================================
    function renderBachatView() {
      const bal = getBachatBalance();

      return `
        ${renderSubHeader('7. दैनिक ₹20 बचत खाता (Bachat Ledger)', 'रोज ₹20 स्वतः जुड़ने वाला सिस्टम • निकासी फॉर्म, प्रिंट व शेयर', 'fa-piggy-bank', 'text-teal-600')}

        <div class="bg-gradient-to-r from-teal-700 to-emerald-800 text-white rounded-3xl p-5 shadow-lg mb-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <div class="text-xs text-teal-200 font-bold">कुल उपलब्ध दैनिक बचत (₹20/दिन ऑटो सिस्टम)</div>
            <div class="text-3xl font-extrabold text-amber-300 mt-1">₹ ${bal.toLocaleString('en-IN')}</div>
            <div class="text-[11px] text-emerald-100 mt-1">शुरुआत तिथि: ${escapeHtml(state.bachatData.startDate)} • अतिरिक्त दिन: +${Number(state.bachatData.manualExtraDays || 0)}</div>
          </div>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="addOneMoreBachatDay()" class="px-4 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-xs shadow">
              <i class="fa-solid fa-plus mr-1"></i> + ₹20 आज की बचत जोड़ें
            </button>
            <button type="button" onclick="printBachatPassbook()" class="px-4 py-2.5 rounded-xl bg-slate-950/70 hover:bg-slate-950 text-white font-bold text-xs">
              <i class="fa-solid fa-print mr-1"></i> पासबुक प्रिंट
            </button>
          </div>
        </div>

        <div class="bg-white rounded-3xl p-4 sm:p-5 border border-teal-200 shadow-sm mb-4">
          <h3 class="font-extrabold text-sm text-teal-900 mb-3">
            <i class="fa-solid fa-arrow-up-from-bracket mr-1.5"></i> बचत खाते से पैसे निकालने का फॉर्म (Withdrawal Form)
          </h3>
          <form onsubmit="withdrawFromBachat(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-2.5 text-xs">
            <input type="text" id="bc-w-name" required placeholder="निकालने वाले का नाम*" class="px-3 py-2.5 rounded-xl border border-slate-300" />
            <input type="text" id="bc-w-details" required placeholder="किस कारण / विवरण*" class="px-3 py-2.5 rounded-xl border border-slate-300" />
            <input type="text" id="bc-w-addr" required placeholder="पता (Address)*" class="px-3 py-2.5 rounded-xl border border-slate-300" />
            <input type="tel" id="bc-w-mob" required placeholder="10 अंकों का मोबाइल*" class="px-3 py-2.5 rounded-xl border border-slate-300" />
            <div class="flex gap-1.5">
              <input type="number" id="bc-w-amount" required min="1" placeholder="राशि (₹)*" class="w-full px-3 py-2.5 rounded-xl border-2 border-rose-400 font-bold" />
              <button type="submit" class="px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold shrink-0">निकालें</button>
            </div>
          </form>
        </div>

        <div class="space-y-2.5">
          ${state.bachatData.transactions.map((t, idx) => `
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-xs flex flex-wrap items-center justify-between gap-2">
              <div>
                <span class="text-[10px] font-extrabold px-2 py-0.5 rounded-full ${t.type === 'WITHDRAW' ? 'bg-rose-100 text-rose-700' : 'bg-emerald-100 text-emerald-700'}">
                  ${t.type === 'WITHDRAW' ? 'निकासी (WITHDRAW)' : 'बचत जमा (DEPOSIT)'}
                </span>
                <div class="font-extrabold text-sm text-slate-900 mt-1">${idx + 1}. ${escapeHtml(t.personName)} <span class="text-xs font-normal text-slate-500">(${escapeHtml(t.mobile)})</span></div>
                <div class="text-xs text-slate-600">${escapeHtml(t.details)} • पता: ${escapeHtml(t.address)}</div>
                <div class="text-[11px] text-slate-400 mt-0.5">दिनांक: ${escapeHtml(t.date)}</div>
              </div>
              <div class="text-right">
                <div class="text-base font-extrabold ${t.type === 'WITHDRAW' ? 'text-rose-600' : 'text-emerald-700'}">
                  ${t.type === 'WITHDRAW' ? '-' : '+'} ₹ ${Number(t.amount).toLocaleString('en-IN')}
                </div>
                <div class="flex gap-1.5 mt-1 justify-end text-xs">
                  ${t.type === 'WITHDRAW' ? `
                    <button type="button" onclick="openEditModal('bachat', '${t.id}')" class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800 font-bold">
                      <i class="fa-solid fa-pen"></i> एडिट
                    </button>
                  ` : ''}
                  <button type="button" onclick="shareBachatById('${t.id}')" class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 font-bold">
                    <i class="fa-solid fa-share-nodes"></i> शेयर
                  </button>
                </div>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function shareBachatById(id) {
      const t = state.bachatData.transactions.find(x => x.id === id);
      if (t) shareTextRecord(`बचत रसीद: ${t.personName} | ${t.details} | राशि: ₹${t.amount} | मोबाइल: ${t.mobile}`);
    }

    function addOneMoreBachatDay() {
      state.bachatData.manualExtraDays = Number(state.bachatData.manualExtraDays || 0) + 1;
      syncDailyBachatAuto();
      saveState();
      renderCurrentView();
      showToast('₹20 दैनिक बचत में जुड़ गए!', 'success');
    }

    function withdrawFromBachat(e) {
      e.preventDefault();
      const name = document.getElementById('bc-w-name').value.trim();
      const details = document.getElementById('bc-w-details').value.trim();
      const address = document.getElementById('bc-w-addr').value.trim();
      const mobile = document.getElementById('bc-w-mob').value.trim();
      const amount = Number(document.getElementById('bc-w-amount').value || 0);
      const currentBal = getBachatBalance();

      if (mobile.length < 10) {
        showToast('कृपया 10 अंकों का सही मोबाइल नंबर भरें', 'error');
        return;
      }
      if (amount > currentBal) {
        showToast(`बचत खाते में केवल ₹${currentBal} उपलब्ध हैं!`, 'error');
        return;
      }
      state.bachatData.transactions.unshift({
        id: 'bc_w_' + Date.now(),
        type: 'WITHDRAW',
        personName: name,
        details,
        address,
        mobile,
        amount,
        date: new Date().toISOString().slice(0, 10)
      });
      saveState();
      renderCurrentView();
      showToast(`₹${amount} बचत खाते से निकाल लिए गए!`, 'success');
    }

    // =========================================================
    // VIEW 8: NOTEBOOK CATALOGUE
    // =========================================================
    function renderNotebookView() {
      return `
        ${renderSubHeader('8. स्मार्ट नोटबुक (Voice Typing & Photo Notes)', 'मुंह से बोलकर टाइप करें, फोटो जोड़ें, एडिट, शेयर व प्रिंट करें', 'fa-book-open', 'text-indigo-600')}

        <div class="bg-white rounded-3xl p-4 sm:p-5 border border-indigo-200 shadow-sm mb-4">
          <h3 class="font-extrabold text-sm text-indigo-900 mb-3">
            <i class="fa-solid fa-pen-nib mr-1.5"></i> नया नोट लिखें या बोलकर टाइप करें
          </h3>
          <form onsubmit="saveNotebookNote(event)" class="space-y-3 text-xs">
            <input type="text" id="nb-title" required placeholder="नोट का शीर्षक (Title)"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 font-bold" />
            <div>
              <textarea id="nb-content" rows="4" required placeholder="यहाँ लिखें या नीचे दिए गए 'मुंह से बोलकर टाइपिंग' बटन को दबाएं..."
                class="w-full px-3.5 py-3 rounded-2xl border border-slate-300 text-sm focus:outline-none focus:border-indigo-500"></textarea>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button type="button" onclick="startVoiceNoteDictation()" id="nb-mic-btn"
                class="px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold flex items-center gap-1.5 shadow">
                <i class="fa-solid fa-microphone"></i> मुंह से बोलकर टाइपिंग (Voice Mic)
              </button>
              <label class="px-4 py-2.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-800 border border-indigo-200 font-bold cursor-pointer flex items-center gap-1.5">
                <i class="fa-solid fa-image"></i> फोटो जोड़ें (Add Photo)
                <input type="file" id="nb-photo" accept="image/*" class="hidden" />
              </label>
              <button type="submit" class="ml-auto px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold shadow">
                <i class="fa-solid fa-floppy-disk mr-1"></i> नोट सेव करें
              </button>
            </div>
          </form>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          ${state.notebookRecords.map((note, idx) => `
            <div class="bg-white rounded-3xl p-4 border border-slate-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1">
                  <span>नोट #${idx + 1}</span>
                  <span>${escapeHtml(note.date)}</span>
                </div>
                <h4 class="font-extrabold text-base text-slate-900">${escapeHtml(note.title)}</h4>
                <p class="text-xs text-slate-700 mt-1.5 whitespace-pre-line leading-relaxed">${escapeHtml(note.content)}</p>
                ${note.photo ? `<img src="${note.photo}" class="mt-3 max-h-44 w-full object-cover rounded-2xl border border-slate-200" />` : ''}
              </div>
              <div class="mt-3 pt-2.5 border-t border-slate-100 flex flex-wrap gap-1.5 justify-end text-xs">
                <button type="button" onclick="printSingleNote('${note.id}')" class="px-2.5 py-1.5 rounded-xl bg-slate-900 text-white font-bold">
                  <i class="fa-solid fa-print mr-1"></i> प्रिंट
                </button>
                <button type="button" onclick="shareNoteById('${note.id}')" class="px-2.5 py-1.5 rounded-xl bg-emerald-100 text-emerald-800 font-bold">
                  <i class="fa-solid fa-share-nodes mr-1"></i> शेयर
                </button>
                <button type="button" onclick="openEditModal('notebook', '${note.id}')" class="px-2.5 py-1.5 rounded-xl bg-amber-100 text-amber-800 font-bold">
                  <i class="fa-solid fa-pen mr-1"></i> एडिट
                </button>
                <button type="button" onclick="deleteNote('${note.id}')" class="px-2.5 py-1.5 rounded-xl bg-rose-100 text-rose-700 font-bold">
                  <i class="fa-solid fa-trash"></i>
                </button>
              </div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function shareNoteById(id) {
      const n = state.notebookRecords.find(x => x.id === id);
      if (n) shareTextRecord(`${n.title}: ${n.content}`);
    }

    function saveNotebookNote(e) {
      e.preventDefault();
      const title = document.getElementById('nb-title').value.trim();
      const content = document.getElementById('nb-content').value.trim();
      const fileInput = document.getElementById('nb-photo');

      const finish = (photoData) => {
        state.notebookRecords.unshift({
          id: 'nb_' + Date.now(),
          title,
          content,
          photo: photoData,
          date: new Date().toLocaleString('hi-IN')
        });
        saveState();
        renderCurrentView();
        showToast('नोट सेव हो गया!', 'success');
      };

      if (fileInput.files && fileInput.files[0]) {
        compressImageFile(fileInput.files[0], 800, 0.72, finish);
      } else {
        finish(null);
      }
    }

    function deleteNote(id) {
      state.notebookRecords = state.notebookRecords.filter(x => x.id !== id);
      saveState();
      renderCurrentView();
      showToast('नोट हटाया गया', 'info');
    }

    // =========================================================
    // 8. VOICE MIC, GLOBAL SEARCH, CALCULATOR, CAMERA & BACKUP
    // =========================================================
    let activeSpeechRec = null;
    let voiceTargetMode = 'search';
    let voiceRecLang = state.lang === 'en' ? 'en-IN' : 'hi-IN';

    function startVoiceSearch() { openVoiceMicModal('search'); }
    function startVoiceNoteDictation() { openVoiceMicModal('notebook'); }

    function openVoiceMicModal(mode) {
      voiceTargetMode = mode;
      voiceRecLang = state.lang === 'en' ? 'en-IN' : 'hi-IN';
      setVoiceLang(voiceRecLang, false);
      const box = document.getElementById('voice-transcript-box');
      if (box) {
        box.value = mode === 'search'
          ? (document.getElementById('global-search-input')?.value || '')
          : (document.getElementById('nb-content')?.value || '');
      }
      openModal('voice-mic-modal');
      restartSpeechRecognition();
    }

    function setVoiceLang(lang, shouldRestart = true) {
      voiceRecLang = lang;
      const hiBtn = document.getElementById('vlang-hi');
      const enBtn = document.getElementById('vlang-en');
      if (hiBtn) hiBtn.className = lang === 'hi-IN'
        ? 'px-3 py-1 rounded-full text-[11px] font-extrabold bg-emerald-600 text-white'
        : 'px-3 py-1 rounded-full text-[11px] font-extrabold bg-slate-100 text-slate-700';
      if (enBtn) enBtn.className = lang === 'en-IN'
        ? 'px-3 py-1 rounded-full text-[11px] font-extrabold bg-emerald-600 text-white'
        : 'px-3 py-1 rounded-full text-[11px] font-extrabold bg-slate-100 text-slate-700';
      if (shouldRestart) restartSpeechRecognition();
    }

    function restartSpeechRecognition() {
      if (activeSpeechRec) {
        try { activeSpeechRec.abort(); } catch (e) {}
        activeSpeechRec = null;
      }

      const statusEl = document.getElementById('mic-status-text');
      const pulseEl = document.getElementById('mic-pulse-circle');
      const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;

      if (!SpeechRec) {
        statusEl.textContent = 'इस ब्राउज़र में लाइव माइक समर्थित नहीं है — नीचे से शब्द चुनें या टाइप करें';
        pulseEl.className = 'w-20 h-20 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center mx-auto text-3xl';
        return;
      }

      try {
        const rec = new SpeechRec();
        activeSpeechRec = rec;
        rec.lang = voiceRecLang;
        rec.continuous = false;
        rec.interimResults = true;

        const baseText = document.getElementById('voice-transcript-box').value.trim();

        rec.onstart = () => {
          statusEl.textContent = '🎤 सुन रहा हूँ... स्पष्ट बोलिए';
          pulseEl.className = 'w-20 h-20 rounded-full bg-rose-600 text-white flex items-center justify-center mx-auto text-3xl animate-pulse shadow-lg';
        };

        rec.onresult = (event) => {
          let finalPart = '';
          let interimPart = '';
          for (let i = 0; i < event.results.length; i++) {
            const t = event.results[i][0].transcript;
            if (event.results[i].isFinal) finalPart += t + ' ';
            else interimPart += t;
          }
          document.getElementById('voice-transcript-box').value = [baseText, finalPart.trim(), interimPart.trim()].filter(Boolean).join(' ');
        };

        rec.onerror = (err) => {
          pulseEl.className = 'w-20 h-20 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center mx-auto text-3xl';
          if (err.error === 'not-allowed' || err.error === 'service-not-allowed') {
            statusEl.textContent = 'माइक अनुमति ब्लॉक है — नीचे से वाक्यांश चुनें या टेक्स्ट लिखें';
          } else {
            statusEl.textContent = 'आवाज नहीं मिली — "फिर सुनें" दबाएं या नीचे से शब्द चुनें';
          }
        };

        rec.onend = () => {
          pulseEl.className = 'w-20 h-20 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center mx-auto text-3xl';
          statusEl.textContent = 'सुनना पूरा हुआ — "टेक्स्ट डालें" दबाएं या "फिर सुनें"';
        };

        rec.start();
      } catch (e) {
        statusEl.textContent = 'माइक प्रारंभ नहीं हो सका — नीचे से वाक्यांश चुनें या टेक्स्ट लिखें';
      }
    }

    function appendVoicePhrase(phrase) {
      const box = document.getElementById('voice-transcript-box');
      if (!box) return;
      box.value = (box.value.trim() ? box.value.trim() + ' ' : '') + phrase;
    }

    function applyVoiceTranscript() {
      const text = document.getElementById('voice-transcript-box').value.trim();
      stopVoiceMicModal();
      if (!text) return;
      if (voiceTargetMode === 'search') {
        const searchInput = document.getElementById('global-search-input');
        if (searchInput) {
          searchInput.value = text;
          handleGlobalSearch(text);
        }
        showToast('खोज बॉक्स में टेक्स्ट भर दिया गया!', 'success');
      } else {
        const noteArea = document.getElementById('nb-content');
        if (noteArea) noteArea.value = text;
        showToast('नोटबुक में टेक्स्ट लिख दिया गया!', 'success');
      }
    }

    function stopVoiceMicModal() {
      if (activeSpeechRec) {
        try { activeSpeechRec.abort(); } catch (e) {}
        activeSpeechRec = null;
      }
      closeModal('voice-mic-modal');
    }

    // Global Search
    function handleGlobalSearch(query) {
      const box = document.getElementById('global-search-results');
      const q = (query || '').trim().toLowerCase();
      if (!q) {
        box.classList.add('hidden');
        box.innerHTML = '';
        return;
      }

      const matches = [];
      state.rationItems.forEach(i => {
        if (i.name.toLowerCase().includes(q) || i.category.toLowerCase().includes(q)) {
          matches.push({ label: `राशन: ${i.name} (₹${i.price})`, view: 'ration' });
        }
      });
      state.fashionItems.forEach(i => {
        if (i.name.toLowerCase().includes(q) || (i.size || '').toLowerCase().includes(q)) {
          matches.push({ label: `फैशन: ${i.name} (₹${i.price})`, view: 'fashion' });
        }
      });
      state.incomeRecords.forEach(r => {
        if (r.personName.toLowerCase().includes(q) || r.companyName.toLowerCase().includes(q)) {
          matches.push({ label: `इनकम: ${r.personName} - ${r.companyName} (₹${r.amount})`, view: 'income' });
        }
      });
      state.kharchRecords.forEach(k => {
        if (k.itemDetails.toLowerCase().includes(q) || k.whoSpent.toLowerCase().includes(q) || (k.shopName || '').toLowerCase().includes(q)) {
          matches.push({ label: `खर्च: ${k.itemDetails} (-₹${k.amount})`, view: 'kharch' });
        }
      });
      state.loanRecords.forEach(l => {
        if (l.borrowerName.toLowerCase().includes(q) || l.loanType.toLowerCase().includes(q) || l.companyDetails.toLowerCase().includes(q)) {
          matches.push({ label: `लोन: ${l.borrowerName} - ${l.companyDetails}`, view: 'loan' });
        }
      });
      state.bimaRecords.forEach(b => {
        if (b.holderName.toLowerCase().includes(q) || b.policyNumber.toLowerCase().includes(q) || b.bimaType.toLowerCase().includes(q)) {
          matches.push({ label: `बीमा: ${b.holderName} (${b.policyNumber})`, view: 'bima' });
        }
      });
      state.notebookRecords.forEach(n => {
        if (n.title.toLowerCase().includes(q) || n.content.toLowerCase().includes(q)) {
          matches.push({ label: `नोटबुक: ${n.title}`, view: 'notebook' });
        }
      });

      box.classList.remove('hidden');
      if (matches.length === 0) {
        box.innerHTML = `<div class="p-3 text-center text-slate-500">"${escapeHtml(query)}" के लिए कोई परिणाम नहीं मिला</div>`;
      } else {
        box.innerHTML = matches.slice(0, 12).map(m => `
          <div onclick="navigateTo('${m.view}'); document.getElementById('global-search-results').classList.add('hidden');"
            class="cursor-pointer px-3 py-2 rounded-xl hover:bg-emerald-50 font-bold text-slate-800 flex items-center justify-between">
            <span>${escapeHtml(m.label)}</span>
            <i class="fa-solid fa-arrow-up-right-from-square text-emerald-600 text-[10px]"></i>
          </div>
        `).join('');
      }
    }

    // Calculator
    let calcExpr = '';
    function openCalculatorModal() {
      calcExpr = '';
      document.getElementById('calc-display').value = '0';
      openModal('calculator-modal');
    }

    function calcInput(val) {
      const disp = document.getElementById('calc-display');
      if (val === 'C') {
        calcExpr = '';
        disp.value = '0';
        return;
      }
      if (val === 'DEL') {
        calcExpr = calcExpr.slice(0, -1);
        disp.value = calcExpr || '0';
        return;
      }
      if (val === '=') {
        try {
          const withPercent = calcExpr.replace(/(\d+(?:\.\d+)?)%/g, '($1/100)');
          const clean = withPercent.replace(/[^0-9+\-*/.()]/g, '');
          const res = Function('"use strict";return (' + clean + ')')();
          if (!Number.isFinite(res)) throw new Error('Invalid');
          calcExpr = String(Math.round(res * 1000000) / 1000000);
          disp.value = calcExpr;
        } catch (e) {
          disp.value = 'Error';
          calcExpr = '';
        }
        return;
      }
      calcExpr += val;
      disp.value = calcExpr;
    }

    // Camera
    let capturedCameraDataUrl = null;
    function openCameraModal() {
      capturedCameraDataUrl = null;
      document.getElementById('camera-preview-box').classList.add('hidden');
      openModal('camera-modal');
    }

    function handleQuickCameraCapture(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      compressImageFile(file, 800, 0.72, (dataUrl) => {
        capturedCameraDataUrl = dataUrl;
        document.getElementById('camera-preview-img').src = capturedCameraDataUrl;
        document.getElementById('camera-preview-box').classList.remove('hidden');
      });
    }

    function saveCapturedPhotoToNotebook() {
      if (!capturedCameraDataUrl) return;
      const title = document.getElementById('camera-note-title').value.trim() || 'कैमरा रसीद / फोटो';
      state.notebookRecords.unshift({
        id: 'nb_' + Date.now(),
        title,
        content: 'कैमरा से खींची गई फोटो / दस्तावेज',
        photo: capturedCameraDataUrl,
        date: new Date().toLocaleString('hi-IN')
      });
      saveState();
      closeModal('camera-modal');
      if (state.activeView === 'notebook') renderCurrentView();
      showToast('फोटो नोटबुक में सेव हो गई!', 'success');
    }

    // Backup & Restore
    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Family_Income_Backup_${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      logFirebaseEvent('backup_exported');
      showToast('बैकअप फाइल डाउनलोड हो गई!', 'success');
    }

    function importBackupJSON(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const imported = JSON.parse(reader.result);
          state = normalizeStateShape({ ...state, ...imported });
          saveState();
          logFirebaseEvent('backup_restored');
          closeModal('backup-modal');
          renderCurrentView();
          showToast('बैकअप सफलतापूर्वक रिस्टोर हो गया!', 'success');
        } catch (err) {
          showToast('अमान्य बैकअप फाइल!', 'error');
        }
      };
      reader.readAsText(file);
    }

    function shareSingleItem(name, price) {
      shareTextRecord(`आइटम विवरण: ${name} — रेट: ₹${price}`);
    }

    function shareTextRecord(text) {
      if (navigator.share) {
        navigator.share({ title: 'Family Income', text }).catch(() => {});
      } else {
        navigator.clipboard?.writeText(text).then(() => {
          showToast('विवरण क्लिपबोर्ड में कॉपी हो गया! WhatsApp पर पेस्ट करें।', 'success');
        }).catch(() => {
          showToast('शेयर टेक्स्ट तैयार है', 'info');
        });
      }
    }

    // =========================================================
    // 9. UNIVERSAL EDIT MODAL SYSTEM
    // =========================================================
    let currentEditContext = { type: null, id: null };

    function openEditModal(type, id) {
      currentEditContext = { type, id };
      const form = document.getElementById('universal-edit-form');
      const titleEl = document.getElementById('universal-edit-title');
      let fieldsHtml = '';

      if (type === 'income') {
        const r = state.incomeRecords.find(x => x.id === id);
        if (!r) return;
        titleEl.innerHTML = `<i class="fa-solid fa-pen-to-square text-emerald-600"></i> इनकम रिकॉर्ड एडिट करें`;
        fieldsHtml = `
          <div><label class="font-bold text-slate-600">व्यक्ति का नाम*</label><input type="text" id="ued-person" value="${escapeHtml(r.personName)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-slate-600">व्यक्ति मोबाइल</label><input type="tel" id="ued-pmob" value="${escapeHtml(r.personMobile || '')}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
            <div><label class="font-bold text-slate-600">व्यक्ति पता</label><input type="text" id="ued-paddr" value="${escapeHtml(r.personAddress || '')}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          </div>
          <div><label class="font-bold text-slate-600">कंपनी का नाम*</label><input type="text" id="ued-company" value="${escapeHtml(r.companyName)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div><label class="font-bold text-slate-600">कंपनी पता</label><input type="text" id="ued-caddr" value="${escapeHtml(r.companyAddress || '')}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-slate-600">PF खाता नंबर</label><input type="text" id="ued-pfacc" value="${escapeHtml(r.pfAccount || '')}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
            <div><label class="font-bold text-slate-600">सरकारी खाता नंबर</label><input type="text" id="ued-govtacc" value="${escapeHtml(r.govtAccount || '')}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-slate-600">PF राशि (₹)</label><input type="number" id="ued-pfamt" value="${Number(r.pfAmount || 0)}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
            <div><label class="font-bold text-emerald-700">सैलरी / आय राशि (₹)*</label><input type="number" id="ued-amount" value="${Number(r.amount)}" required class="w-full mt-1 px-3 py-2 rounded-xl border-2 border-emerald-400 font-bold" /></div>
          </div>
        `;
      } else if (type === 'kharch') {
        const k = state.kharchRecords.find(x => x.id === id);
        if (!k) return;
        titleEl.innerHTML = `<i class="fa-solid fa-pen-to-square text-rose-600"></i> खर्च विवरण एडिट करें`;
        fieldsHtml = `
          <div><label class="font-bold text-slate-600">किसने खर्च किया*</label><input type="text" id="ued-who" value="${escapeHtml(k.whoSpent)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div><label class="font-bold text-slate-600">किसको दिया*</label><input type="text" id="ued-to" value="${escapeHtml(k.paidTo)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div><label class="font-bold text-slate-600">दुकान का नाम</label><input type="text" id="ued-shop" value="${escapeHtml(k.shopName || '')}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div><label class="font-bold text-slate-600">सामान का विवरण*</label><input type="text" id="ued-item" value="${escapeHtml(k.itemDetails)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-rose-700">राशि (₹)*</label><input type="number" id="ued-amount" value="${Number(k.amount)}" required class="w-full mt-1 px-3 py-2 rounded-xl border-2 border-rose-400 font-bold" /></div>
            <div><label class="font-bold text-slate-600">तारीख</label><input type="date" id="ued-date" value="${escapeHtml(k.date)}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          </div>
        `;
      } else if (type === 'loan') {
        const ln = state.loanRecords.find(x => x.id === id);
        if (!ln) return;
        titleEl.innerHTML = `<i class="fa-solid fa-pen-to-square text-purple-600"></i> लोन खाता एडिट करें`;
        fieldsHtml = `
          <div><label class="font-bold text-slate-600">लोन व बैंक प्रकार*</label><select id="ued-lntype" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300">${LOAN_CATEGORIES.map(c => `<option value="${escapeHtml(c)}" ${ln.loanType === c ? 'selected' : ''}>${escapeHtml(c)}</option>`).join('')}</select></div>
          <div><label class="font-bold text-slate-600">बैंक / कंपनी विवरण*</label><input type="text" id="ued-company" value="${escapeHtml(ln.companyDetails)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-slate-600">ऋणी का नाम*</label><input type="text" id="ued-borrower" value="${escapeHtml(ln.borrowerName)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
            <div><label class="font-bold text-slate-600">पता*</label><input type="text" id="ued-addr" value="${escapeHtml(ln.borrowerAddress)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          </div>
          <div class="grid grid-cols-3 gap-2">
            <div><label class="font-bold text-slate-600">मूलधन (₹)</label><input type="number" id="ued-principal" value="${Number(ln.principalAmount)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>
            <div><label class="font-bold text-slate-600">ब्याज (%)</label><input type="number" step="0.1" id="ued-rate" value="${Number(ln.interestRate)}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
            <div><label class="font-bold text-emerald-700">जमा राशि (₹)</label><input type="number" id="ued-paid" value="${Number(ln.paidAmount || 0)}" class="w-full mt-1 px-3 py-2 rounded-xl border border-emerald-400 font-bold" /></div>
          </div>
          <div><label class="font-bold text-slate-600">देने की तारीख (Due Date)</label><input type="date" id="ued-due" value="${escapeHtml(ln.dueDate || '')}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
        `;
      } else if (type === 'bima') {
        const bm = state.bimaRecords.find(x => x.id === id);
        if (!bm) return;
        titleEl.innerHTML = `<i class="fa-solid fa-pen-to-square text-sky-600"></i> बीमा पॉलिसी एडिट करें`;
        fieldsHtml = `
          <div><label class="font-bold text-slate-600">बैंक / बीमा कंपनी*</label><input type="text" id="ued-bank" value="${escapeHtml(bm.companyBank)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-slate-600">पॉलिसी नंबर*</label><input type="text" id="ued-policy" value="${escapeHtml(bm.policyNumber)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>
            <div><label class="font-bold text-slate-600">बीमा धारक*</label><input type="text" id="ued-holder" value="${escapeHtml(bm.holderName)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-sky-700">EMI राशि (₹)*</label><input type="number" id="ued-emi" value="${Number(bm.emiAmount)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-sky-400 font-bold" /></div>
            <div><label class="font-bold text-slate-600">EMI तारीख (1-31)</label><input type="number" min="1" max="31" id="ued-day" value="${Number(bm.emiDayOfMonth)}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          </div>
        `;
      } else if (type === 'bachat') {
        const tx = state.bachatData.transactions.find(x => x.id === id);
        if (!tx) return;
        titleEl.innerHTML = `<i class="fa-solid fa-pen-to-square text-teal-600"></i> बचत निकासी विवरण एडिट करें`;
        fieldsHtml = `
          <div><label class="font-bold text-slate-600">व्यक्ति का नाम*</label><input type="text" id="ued-name" value="${escapeHtml(tx.personName)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div><label class="font-bold text-slate-600">विवरण*</label><input type="text" id="ued-details" value="${escapeHtml(tx.details)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="font-bold text-slate-600">पता*</label><input type="text" id="ued-addr" value="${escapeHtml(tx.address)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
            <div><label class="font-bold text-slate-600">मोबाइल नंबर*</label><input type="tel" id="ued-mob" value="${escapeHtml(tx.mobile)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300" /></div>
          </div>
          <div><label class="font-bold text-rose-700">राशि (₹)*</label><input type="number" id="ued-amount" value="${Number(tx.amount)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-rose-300 font-bold" /></div>
        `;
      } else if (type === 'notebook') {
        const n = state.notebookRecords.find(x => x.id === id);
        if (!n) return;
        titleEl.innerHTML = `<i class="fa-solid fa-pen-to-square text-indigo-600"></i> नोटबुक नोट एडिट करें`;
        fieldsHtml = `
          <div><label class="font-bold text-slate-600">नोट का शीर्षक*</label><input type="text" id="ued-title" value="${escapeHtml(n.title)}" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>
          <div><label class="font-bold text-slate-600">नोट विवरण*</label><textarea id="ued-content" rows="4" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-300 text-sm">${escapeHtml(n.content)}</textarea></div>
        `;
      }

      form.innerHTML = fieldsHtml + `
        <div class="pt-3 border-t border-slate-200 flex gap-2">
          <button type="button" onclick="closeModal('universal-edit-modal')" class="flex-1 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold">रद्द करें</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold shadow">बदलाव सेव करें</button>
        </div>
      `;
      openModal('universal-edit-modal');
    }

    function submitUniversalEdit(e) {
      e.preventDefault();
      const { type, id } = currentEditContext;
      if (type === 'income') {
        const r = state.incomeRecords.find(x => x.id === id);
        if (r) {
          r.personName = document.getElementById('ued-person').value.trim();
          r.personMobile = document.getElementById('ued-pmob').value.trim();
          r.personAddress = document.getElementById('ued-paddr').value.trim();
          r.companyName = document.getElementById('ued-company').value.trim();
          r.companyAddress = document.getElementById('ued-caddr').value.trim();
          r.pfAccount = document.getElementById('ued-pfacc').value.trim();
          r.govtAccount = document.getElementById('ued-govtacc').value.trim();
          r.pfAmount = Number(document.getElementById('ued-pfamt').value || 0);
          r.amount = Number(document.getElementById('ued-amount').value || 0);
        }
      } else if (type === 'kharch') {
        const k = state.kharchRecords.find(x => x.id === id);
        if (k) {
          k.whoSpent = document.getElementById('ued-who').value.trim();
          k.paidTo = document.getElementById('ued-to').value.trim();
          k.shopName = document.getElementById('ued-shop').value.trim();
          k.itemDetails = document.getElementById('ued-item').value.trim();
          k.amount = Number(document.getElementById('ued-amount').value || 0);
          k.date = document.getElementById('ued-date').value;
        }
      } else if (type === 'loan') {
        const ln = state.loanRecords.find(x => x.id === id);
        if (ln) {
          ln.loanType = document.getElementById('ued-lntype').value;
          ln.companyDetails = document.getElementById('ued-company').value.trim();
          ln.borrowerName = document.getElementById('ued-borrower').value.trim();
          ln.borrowerAddress = document.getElementById('ued-addr').value.trim();
          ln.principalAmount = Number(document.getElementById('ued-principal').value || 0);
          ln.interestRate = Number(document.getElementById('ued-rate').value || 0);
          ln.paidAmount = Number(document.getElementById('ued-paid').value || 0);
          ln.dueDate = document.getElementById('ued-due').value;
        }
      } else if (type === 'bima') {
        const bm = state.bimaRecords.find(x => x.id === id);
        if (bm) {
          bm.companyBank = document.getElementById('ued-bank').value.trim();
          bm.policyNumber = document.getElementById('ued-policy').value.trim();
          bm.holderName = document.getElementById('ued-holder').value.trim();
          bm.emiAmount = Number(document.getElementById('ued-emi').value || 0);
          bm.emiDayOfMonth = Number(document.getElementById('ued-day').value || 15);
        }
      } else if (type === 'bachat') {
        const tx = state.bachatData.transactions.find(x => x.id === id);
        if (tx) {
          tx.personName = document.getElementById('ued-name').value.trim();
          tx.details = document.getElementById('ued-details').value.trim();
          tx.address = document.getElementById('ued-addr').value.trim();
          tx.mobile = document.getElementById('ued-mob').value.trim();
          tx.amount = Number(document.getElementById('ued-amount').value || 0);
        }
      } else if (type === 'notebook') {
        const n = state.notebookRecords.find(x => x.id === id);
        if (n) {
          n.title = document.getElementById('ued-title').value.trim();
          n.content = document.getElementById('ued-content').value.trim();
        }
      }
      saveState();
      closeModal('universal-edit-modal');
      renderCurrentView();
      showToast('रिकॉर्ड अपडेट हो गया और बैलेंस री-कैलकुलेट हुआ!', 'success');
    }

    // =========================================================
    // 10. PRINT OUT SYSTEM
    // =========================================================
    let lastPrintedDocumentData = { title: '', html: '', plainText: '' };

    function triggerPrintDocument(title, htmlBody) {
      const fullReceiptHtml = `
        <div style="font-family: 'Noto Sans Devanagari', 'Inter', sans-serif; background:#ffffff; color:#0f172a; border: 2px solid #0f172a; padding: 20px; border-radius: 12px;">
          <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:2px solid #0f172a; padding-bottom:10px; margin-bottom:15px;">
            <div>
              <h1 style="font-size:20px; font-weight:800; margin:0; color:#065f46;">Family Income (फैमिली इनकम)</h1>
              <div style="font-size:11px; color:#334155;">Owner: Raja Babu • Email: famousphotopoint@gmail.com</div>
            </div>
            <div style="text-align:right; font-size:11px;">
              <strong>${escapeHtml(title)}</strong><br/>
              दिनांक: ${new Date().toLocaleDateString('hi-IN')}
            </div>
          </div>
          ${htmlBody}
        </div>
      `;
      const pa = document.getElementById('print-area');
      const modalBody = document.getElementById('print-preview-body');
      const modalTitle = document.getElementById('print-modal-title');
      if (pa) pa.innerHTML = fullReceiptHtml;
      if (modalBody) modalBody.innerHTML = fullReceiptHtml;
      if (modalTitle) modalTitle.textContent = title;

      const tmp = document.createElement('div');
      tmp.innerHTML = htmlBody;
      lastPrintedDocumentData = {
        title,
        html: fullReceiptHtml,
        plainText: `*Family Income - ${title}*\n${tmp.innerText.replace(/\n\s*\n/g, '\n').trim()}`
      };
      openModal('print-preview-modal');
    }

    function executeBrowserPrint() {
      try {
        window.focus();
        window.print();
      } catch (e) {
        showToast('प्रिंटर डायलॉग ब्लॉक होने पर "डाउनलोड रसीद" का उपयोग करें', 'info');
      }
    }

    function downloadReceiptFile() {
      const blob = new Blob([`<!DOCTYPE html><html lang="hi"><head><meta charset="UTF-8"><title>${escapeHtml(lastPrintedDocumentData.title)}</title></head><body style="padding:20px;">${lastPrintedDocumentData.html}</body></html>`], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Family_Income_${Date.now()}.html`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('रसीद डाउनलोड हो गई!', 'success');
    }

    function shareCurrentPrintReceipt() {
      shareTextRecord(lastPrintedDocumentData.plainText);
    }

    function printSelectedShoppingList(mode = 'all') {
      let items = [];
      if (mode === 'ration') items = state.rationItems.filter(i => i.selected);
      else if (mode === 'fashion') items = state.fashionItems.filter(i => i.selected);
      else items = getAllSelectedShoppingItems();

      if (items.length === 0) {
        showToast('प्रिंट करने के लिए पहले आइटम चुनें!', 'error');
        return;
      }
      const total = items.reduce((s, i) => s + Number(i.price || 0), 0);
      const rows = items.map((it, idx) => `
        <tr>
          <td style="border:1px solid #cbd5e1; padding:6px;">${idx + 1}</td>
          <td style="border:1px solid #cbd5e1; padding:6px;">${escapeHtml(it.name)}</td>
          <td style="border:1px solid #cbd5e1; padding:6px; text-align:right;">₹ ${Number(it.price)}</td>
        </tr>
      `).join('');

      triggerPrintDocument('शॉपिंग / राशन संयुक्त बिल (Combined Bill)', `
        <table style="width:100%; border-collapse:collapse; font-size:13px;">
          <thead>
            <tr style="background:#f1f5f9;">
              <th style="border:1px solid #cbd5e1; padding:6px; text-align:left;">क्र.</th>
              <th style="border:1px solid #cbd5e1; padding:6px; text-align:left;">आइटम का नाम</th>
              <th style="border:1px solid #cbd5e1; padding:6px; text-align:right;">कीमत (₹)</th>
            </tr>
          </thead>
          <tbody>${rows}</tbody>
          <tfoot>
            <tr style="background:#ecfdf5; font-weight:800;">
              <td colspan="2" style="border:1px solid #cbd5e1; padding:8px; text-align:right;">कुल योग (${items.length} आइटम):</td>
              <td style="border:1px solid #cbd5e1; padding:8px; text-align:right;">₹ ${total.toLocaleString('en-IN')}</td>
            </tr>
          </tfoot>
        </table>
      `);
    }

    function shareSelectedShoppingList(mode = 'all') {
      let items = [];
      if (mode === 'ration') items = state.rationItems.filter(i => i.selected);
      else if (mode === 'fashion') items = state.fashionItems.filter(i => i.selected);
      else items = getAllSelectedShoppingItems();

      if (items.length === 0) {
        showToast('शेयर करने के लिए पहले आइटम चुनें!', 'error');
        return;
      }
      const total = items.reduce((s, i) => s + Number(i.price || 0), 0);
      const lines = items.map((it, idx) => `${idx + 1}. ${it.name} - ₹${it.price}`).join('\n');
      shareTextRecord(`*Family Income शॉपिंग लिस्ट*\n${lines}\n------------------\nकुल राशि: ₹${total}`);
    }

    function printSingleIncome(id) {
      const r = state.incomeRecords.find(x => x.id === id);
      if (!r) return;
      triggerPrintDocument('इनकम / सैलरी रसीद (Income Receipt)', `
        <p><strong>व्यक्ति का नाम:</strong> ${escapeHtml(r.personName)} (${escapeHtml(r.personMobile)})</p>
        <p><strong>पता:</strong> ${escapeHtml(r.personAddress)}</p>
        <p><strong>कंपनी:</strong> ${escapeHtml(r.companyName)} (${escapeHtml(r.companyAddress)})</p>
        <p><strong>PF खाता:</strong> ${escapeHtml(r.pfAccount || 'N/A')} | <strong>PF राशि:</strong> ₹${Number(r.pfAmount || 0)}</p>
        <p><strong>सरकारी खाता:</strong> ${escapeHtml(r.govtAccount || 'N/A')}</p>
        <p style="font-size:16px; color:#065f46;"><strong>प्राप्त सैलरी / आय: ₹ ${Number(r.amount).toLocaleString('en-IN')}</strong></p>
      `);
    }

    function printSelectedIncomeRecords() {
      const list = state.incomeRecords.filter(r => r.selected).slice(0, 10);
      if (list.length === 0) {
        showToast('कृपया कम से कम 1 व्यक्ति चुनें', 'error');
        return;
      }
      const rows = list.map((r, i) => `
        <tr>
          <td style="border:1px solid #cbd5e1; padding:6px;">${i + 1}</td>
          <td style="border:1px solid #cbd5e1; padding:6px;"><strong>${escapeHtml(r.personName)}</strong><br/><small>${escapeHtml(r.personMobile)}</small></td>
          <td style="border:1px solid #cbd5e1; padding:6px;">${escapeHtml(r.companyName)}</td>
          <td style="border:1px solid #cbd5e1; padding:6px;">PF: ${escapeHtml(r.pfAccount || '-')}<br/>Govt: ${escapeHtml(r.govtAccount || '-')}</td>
          <td style="border:1px solid #cbd5e1; padding:6px; text-align:right; font-weight:700;">₹ ${Number(r.amount).toLocaleString('en-IN')}</td>
        </tr>
      `).join('');
      const sum = list.reduce((s, x) => s + Number(x.amount || 0), 0);
      triggerPrintDocument(`इनकम रिपोर्ट (${list.length} व्यक्ति - Max 10)`, `
        <table style="width:100%; border-collapse:collapse; font-size:12px;">
          <thead>
            <tr style="background:#f1f5f9;">
              <th style="border:1px solid #cbd5e1; padding:6px;">क्र.</th>
              <th style="border:1px solid #cbd5e1; padding:6px; text-align:left;">व्यक्ति</th>
              <th style="border:1px solid #cbd5e1; padding:6px; text-align:left;">कंपनी</th>
              <th style="border:1px solid #cbd5e1; padding:6px; text-align:left;">खाता विवरण</th>
              <th style="border:1px solid #cbd5e1; padding:6px; text-align:right;">राशि (₹)</th>
            </tr>
          </thead>
          <tbody>${rows}</tbody>
          <tfoot>
            <tr style="background:#ecfdf5; font-weight:800;">
              <td colspan="4" style="border:1px solid #cbd5e1; padding:7px; text-align:right;">कुल योग:</td>
              <td style="border:1px solid #cbd5e1; padding:7px; text-align:right;">₹ ${sum.toLocaleString('en-IN')}</td>
            </tr>
          </tfoot>
        </table>
      `);
    }

    function printSingleKharch(id) {
      const k = state.kharchRecords.find(x => x.id === id);
      if (!k) return;
      triggerPrintDocument('खर्च रसीद (Kharch Voucher)', `
        <p><strong>सामान / विवरण:</strong> ${escapeHtml(k.itemDetails)}</p>
        <p><strong>किसने खर्च किया:</strong> ${escapeHtml(k.whoSpent)} • <strong>किसको दिया:</strong> ${escapeHtml(k.paidTo)}</p>
        <p><strong>दुकान:</strong> ${escapeHtml(k.shopName || 'N/A')} • <strong>तारीख:</strong> ${escapeHtml(k.date)}</p>
        <p style="font-size:16px; color:#b91c1c;"><strong>खर्च राशि: ₹ ${Number(k.amount).toLocaleString('en-IN')}</strong></p>
      `);
    }

    function printAllKharch() {
      const total = state.kharchRecords.reduce((s, k) => s + Number(k.amount || 0), 0);
      const rows = state.kharchRecords.map((k, i) => `
        <tr>
          <td style="border:1px solid #cbd5e1; padding:5px;">${i + 1}</td>
          <td style="border:1px solid #cbd5e1; padding:5px;">${escapeHtml(k.date)}</td>
          <td style="border:1px solid #cbd5e1; padding:5px;">${escapeHtml(k.whoSpent)} → ${escapeHtml(k.paidTo)}</td>
          <td style="border:1px solid #cbd5e1; padding:5px;">${escapeHtml(k.itemDetails)} (${escapeHtml(k.shopName || '-')})</td>
          <td style="border:1px solid #cbd5e1; padding:5px; text-align:right;">₹ ${Number(k.amount).toLocaleString('en-IN')}</td>
        </tr>
      `).join('');
      triggerPrintDocument('संपूर्ण खर्च खाता (All Kharch Records)', `
        <table style="width:100%; border-collapse:collapse; font-size:12px;">
          <thead><tr style="background:#f1f5f9;"><th style="border:1px solid #cbd5e1; padding:5px;">क्र.</th><th style="border:1px solid #cbd5e1; padding:5px;">तारीख</th><th style="border:1px solid #cbd5e1; padding:5px;">किसने → किसको</th><th style="border:1px solid #cbd5e1; padding:5px;">सामान / दुकान</th><th style="border:1px solid #cbd5e1; padding:5px; text-align:right;">राशि</th></tr></thead>
          <tbody>${rows}</tbody>
          <tfoot><tr style="background:#fef2f2; font-weight:800;"><td colspan="4" style="border:1px solid #cbd5e1; padding:6px; text-align:right;">कुल खर्च:</td><td style="border:1px solid #cbd5e1; padding:6px; text-align:right;">₹ ${total.toLocaleString('en-IN')}</td></tr></tfoot>
        </table>
      `);
    }

    function printSingleLoan(id) {
      const ln = state.loanRecords.find(x => x.id === id);
      if (!ln) return;
      const totalPayable = Number(ln.principalAmount) + Number(ln.interestAdded || 0);
      const remainingDue = Math.max(0, totalPayable - Number(ln.paidAmount || 0));
      triggerPrintDocument('लोन खाता स्टेटमेंट (Loan Statement)', `
        <p><strong>लोन प्रकार:</strong> ${escapeHtml(ln.loanType)}</p>
        <p><strong>ऋणी का नाम:</strong> ${escapeHtml(ln.borrowerName)} (${escapeHtml(ln.borrowerAddress)})</p>
        <p><strong>बैंक / कंपनी:</strong> ${escapeHtml(ln.companyDetails)} • <strong>ब्याज दर:</strong> ${Number(ln.interestRate)}%</p>
        <p><strong>लिया:</strong> ${escapeHtml(ln.takenDate)} • <strong>देना है:</strong> ${escapeHtml(ln.dueDate)}</p>
        <p><strong>मूलधन:</strong> ₹${Number(ln.principalAmount).toLocaleString('en-IN')} | <strong>ब्याज:</strong> ₹${Number(ln.interestAdded || 0).toLocaleString('en-IN')} | <strong>जमा:</strong> ₹${Number(ln.paidAmount || 0).toLocaleString('en-IN')}</p>
        <p style="font-size:16px; color:#6b21a8;"><strong>शेष बकाया राशि: ₹ ${remainingDue.toLocaleString('en-IN')}</strong></p>
      `);
    }

    function printSingleBima(id) {
      const bm = state.bimaRecords.find(x => x.id === id);
      if (!bm) return;
      triggerPrintDocument('बीमा पॉलिसी विवरण (Insurance Certificate)', `
        <p><strong>योजना:</strong> ${escapeHtml(bm.bimaType)}</p>
        <p><strong>पॉलिसी नंबर:</strong> ${escapeHtml(bm.policyNumber)} • <strong>कंपनी/बैंक:</strong> ${escapeHtml(bm.companyBank)}</p>
        <p><strong>बीमा धारक:</strong> ${escapeHtml(bm.holderName)} • <strong>नॉमिनी:</strong> ${escapeHtml(bm.nominee || 'N/A')}</p>
        <p><strong>मासिक EMI:</strong> ₹${Number(bm.emiAmount).toLocaleString('en-IN')} (हर माह ${Number(bm.emiDayOfMonth)} तारीख) • <strong>कुल जमा:</strong> ₹${Number(bm.totalPaid || 0).toLocaleString('en-IN')}</p>
      `);
    }

    function printBachatPassbook() {
      const bal = getBachatBalance();
      const rows = state.bachatData.transactions.map((t, i) => `
        <tr>
          <td style="border:1px solid #cbd5e1; padding:5px;">${i + 1}</td>
          <td style="border:1px solid #cbd5e1; padding:5px;">${escapeHtml(t.date)}</td>
          <td style="border:1px solid #cbd5e1; padding:5px;">${t.type === 'WITHDRAW' ? 'निकासी' : 'जमा'}</td>
          <td style="border:1px solid #cbd5e1; padding:5px;">${escapeHtml(t.personName)} (${escapeHtml(t.mobile)}) - ${escapeHtml(t.details)}</td>
          <td style="border:1px solid #cbd5e1; padding:5px; text-align:right;">${t.type === 'WITHDRAW' ? '-' : '+'} ₹${Number(t.amount).toLocaleString('en-IN')}</td>
        </tr>
      `).join('');
      triggerPrintDocument('दैनिक ₹20 बचत पासबुक (Bachat Passbook)', `
        <p style="font-size:15px; font-weight:800; color:#0f766e;">कुल उपलब्ध बचत बैलेंस: ₹ ${bal.toLocaleString('en-IN')}</p>
        <table style="width:100%; border-collapse:collapse; font-size:12px;">
          <thead><tr style="background:#f1f5f9;"><th style="border:1px solid #cbd5e1; padding:5px;">क्र.</th><th style="border:1px solid #cbd5e1; padding:5px;">दिनांक</th><th style="border:1px solid #cbd5e1; padding:5px;">प्रकार</th><th style="border:1px solid #cbd5e1; padding:5px;">विवरण</th><th style="border:1px solid #cbd5e1; padding:5px; text-align:right;">राशि</th></tr></thead>
          <tbody>${rows}</tbody>
        </table>
      `);
    }

    function printSingleNote(id) {
      const n = state.notebookRecords.find(x => x.id === id);
      if (!n) return;
      triggerPrintDocument(`नोटबुक: ${n.title}`, `
        <p style="font-size:11px; color:#64748b;">दिनांक: ${escapeHtml(n.date)}</p>
        <h3 style="font-size:16px; font-weight:800; margin:8px 0;">${escapeHtml(n.title)}</h3>
        <p style="white-space:pre-line; font-size:13px;">${escapeHtml(n.content)}</p>
        ${n.photo ? `<img src="${n.photo}" style="max-width:300px; margin-top:12px; border-radius:8px; border:1px solid #cbd5e1;" />` : ''}
      `);
    }

    function printFullMasterSummary() {
      const s = computeFinancialSummary();
      triggerPrintDocument('संपूर्ण पारिवारिक आर्थिक रिपोर्ट (Master Summary)', `
        <table style="width:100%; border-collapse:collapse; font-size:13px;">
          <tr><td style="border:1px solid #cbd5e1; padding:8px;">(+) कुल इनकम / सैलरी</td><td style="border:1px solid #cbd5e1; padding:8px; text-align:right; color:#065f46; font-weight:700;">₹ ${s.totalIncome.toLocaleString('en-IN')}</td></tr>
          <tr><td style="border:1px solid #cbd5e1; padding:8px;">(-) कुल दैनिक खर्च</td><td style="border:1px solid #cbd5e1; padding:8px; text-align:right; color:#b91c1c;">₹ ${s.totalKharch.toLocaleString('en-IN')}</td></tr>
          <tr><td style="border:1px solid #cbd5e1; padding:8px;">(-) कुल शॉपिंग / राशन बिल</td><td style="border:1px solid #cbd5e1; padding:8px; text-align:right; color:#b45309;">₹ ${s.totalShopping.toLocaleString('en-IN')}</td></tr>
          <tr><td style="border:1px solid #cbd5e1; padding:8px;">(-) लोन बकाया जमा</td><td style="border:1px solid #cbd5e1; padding:8px; text-align:right; color:#6b21a8;">₹ ${s.totalLoanPaid.toLocaleString('en-IN')}</td></tr>
          <tr><td style="border:1px solid #cbd5e1; padding:8px;">(-) बीमा / LIC EMI जमा</td><td style="border:1px solid #cbd5e1; padding:8px; text-align:right; color:#0369a1;">₹ ${s.totalBimaPaid.toLocaleString('en-IN')}</td></tr>
          <tr style="background:#f0fdf4; font-size:15px; font-weight:800;">
            <td style="border:1px solid #cbd5e1; padding:10px;">कुल शेष बैलेंस (Net Balance)</td>
            <td style="border:1px solid #cbd5e1; padding:10px; text-align:right;">₹ ${s.netBalance.toLocaleString('en-IN')}</td>
          </tr>
          <tr style="background:#fefce8; font-weight:700;">
            <td style="border:1px solid #cbd5e1; padding:8px;">दैनिक ₹20 बचत खाता बैलेंस</td>
            <td style="border:1px solid #cbd5e1; padding:8px; text-align:right;">₹ ${s.bachatBalance.toLocaleString('en-IN')}</td>
          </tr>
        </table>
      `);
    }

    // =========================================================
    // 11. FIREBASE AUTH STATE OBSERVER & INITIALIZATION
    // =========================================================
    (function initApp() {
      syncDailyBachatAuto();
      syncAutoBimaEMI();
      updateTopSummaryCards();
      updateCartBadge();
      applyLanguage();

      if (firebaseAuth) {
        firebaseAuth.getRedirectResult?.().catch(() => {});
        firebaseAuth.onAuthStateChanged(async (fbUser) => {
          if (fbUser) {
            isOfflineDemoMode = false;
            await loadUserStateFromFirestore(fbUser);
            enterMainApp();
          } else if (!isOfflineDemoMode) {
            state.user = null;
            document.getElementById('main-app').classList.add('hidden');
            document.getElementById('main-app').classList.remove('flex');
            document.getElementById('auth-screen').classList.remove('hidden');
          }
        });
      } else if (state.user) {
        enterMainApp();
      }
    })();
  </script>
</body>
</html>
