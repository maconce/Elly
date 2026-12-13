<!DOCTYPE html>
<html lang="sw">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Login | Account Ledge — ELLY TECH COMPANY LTD.</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f1f5f9;
      color: #0f172a;
    }
    .calc-btn {
      transition: all 0.12s ease;
    }
    .calc-btn:active {
      transform: scale(0.95);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- TOAST NOTIFICATION -->
  <div id="toast" class="fixed top-4 right-4 z-50 hidden max-w-sm bg-slate-900 text-white px-4 py-3 rounded-xl shadow-2xl border border-slate-700 flex items-center gap-3 text-sm font-medium">
    <i id="toast-icon" class="fa-solid fa-circle-check text-emerald-400 text-lg"></i>
    <span id="toast-msg">Ujumbe</span>
  </div>

  <!-- AUTHENTICATION / LOGIN VIEW -->
  <div id="auth-screen" class="flex-1 flex items-center justify-center p-4 bg-gradient-to-br from-slate-900 via-blue-950 to-slate-900">
    <div class="w-full max-w-md bg-white rounded-2xl shadow-2xl overflow-hidden border border-slate-200">
      <div class="bg-slate-900 text-white p-6 text-center border-b border-slate-800">
        <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl bg-blue-600 text-white text-2xl font-extrabold shadow-lg mb-3">
          <i class="fa-solid fa-right-to-bracket"></i>
        </div>
        <h1 class="text-2xl font-extrabold tracking-tight">ACCOUNT LEDGE</h1>
        <p class="text-xs text-blue-300 font-semibold tracking-widest uppercase mt-1">ELLY TECH COMPANY LTD.</p>
        <p class="text-xs text-slate-400 mt-2">Ukurasa wa Kuingia (Admin & Members)</p>
      </div>

      <!-- STEP 1: FIRST-TIME OWNER SETUP -->
      <div id="owner-setup-box" class="p-6 hidden">
        <div class="bg-amber-50 border border-amber-200 text-amber-900 rounded-xl p-3.5 text-xs mb-4 flex items-start gap-2.5">
          <i class="fa-solid fa-crown text-amber-600 text-base mt-0.5"></i>
          <div>
            <p class="font-bold">Usajili wa Kwanza wa Admin</p>
            <p class="mt-0.5 leading-relaxed">Fungua akaunti yako na biashara yako ya kwanza. Baada ya hapa, ukurasa utafunguka moja kwa moja kwenye Login.</p>
          </div>
        </div>

        <form id="owner-setup-form" class="space-y-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Jina la Biashara / Kundi Lako</label>
            <input type="text" id="setup-group-name" required placeholder="Mfano: Elly Tech & Mobile Service" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Jina Kamili</label>
            <input type="text" id="setup-fullname" required placeholder="Jina lako kamili" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Username</label>
            <input type="text" id="setup-username" required placeholder="Username yako" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Password</label>
            <input type="password" id="setup-password" required minlength="4" placeholder="Weka password imara" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
          </div>
          <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl shadow-lg transition flex items-center justify-center gap-2 mt-2">
            <i class="fa-solid fa-shield-halved"></i>
            <span>Kamilisha & Fungua Login</span>
          </button>
        </form>
      </div>

      <!-- STEP 2: LOGIN DEFAULT VIEW + NEW ADMIN & MEMBER TABS -->
      <div id="auth-tabs-box" class="p-6 hidden">
        <div class="grid grid-cols-3 bg-slate-100 p-1 rounded-xl mb-5 gap-1">
          <button type="button" id="tab-login" onclick="switchAuthTab('login')" class="py-2 text-[11px] font-bold rounded-lg bg-white text-slate-900 shadow-sm transition">
            Login
          </button>
          <button type="button" id="tab-new-admin" onclick="switchAuthTab('new-admin')" class="py-2 text-[11px] font-bold rounded-lg text-slate-600 hover:text-slate-900 transition">
            Admin Mpya
          </button>
          <button type="button" id="tab-member" onclick="switchAuthTab('member')" class="py-2 text-[11px] font-bold rounded-lg text-slate-600 hover:text-slate-900 transition">
            Member
          </button>
        </div>

        <!-- LOGIN FORM -->
        <form id="login-form" class="space-y-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Username</label>
            <div class="relative">
              <i class="fa-solid fa-user absolute left-3.5 top-3 text-slate-400 text-sm"></i>
              <input type="text" id="login-username" required placeholder="Ingiza username yako" class="w-full pl-10 pr-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Password</label>
            <div class="relative">
              <i class="fa-solid fa-lock absolute left-3.5 top-3 text-slate-400 text-sm"></i>
              <input type="password" id="login-password" required placeholder="Ingiza password yako" class="w-full pl-10 pr-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
            </div>
          </div>
          <div id="auth-alert" class="hidden p-3 rounded-xl text-xs font-medium"></div>
          <button type="submit" class="w-full bg-slate-900 hover:bg-blue-700 text-white font-bold py-3 rounded-xl shadow-md transition flex items-center justify-center gap-2">
            <i class="fa-solid fa-right-to-bracket"></i>
            <span>Ingia (Login)</span>
          </button>
        </form>

        <!-- NEW GROUP ADMIN REGISTRATION -->
        <form id="new-admin-form" class="space-y-3 hidden">
          <div class="bg-blue-50 border border-blue-200 text-blue-900 rounded-xl p-3 text-xs">
            Fungua <strong>Kundi / Biashara yako inayojitegemea</strong> na uwe Admin wake.
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Jina la Kundi / Biashara</label>
            <input type="text" id="ga-group-name" required placeholder="Mfano: Tawi la Dodoma" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Jina Lako Kamili</label>
            <input type="text" id="ga-fullname" required placeholder="Jina lako kamili" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Username</label>
              <input type="text" id="ga-username" required placeholder="Username" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Password</label>
              <input type="password" id="ga-password" required minlength="4" placeholder="Password" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
          </div>
          <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl shadow-md transition">
            Fungua Kundi Langu
          </button>
        </form>

        <!-- MEMBER REGISTRATION -->
        <form id="member-reg-form" class="space-y-3 hidden">
          <div class="bg-emerald-50 border border-emerald-200 text-emerald-900 rounded-xl p-3 text-xs">
            Jisajili kama <strong>Member</strong> kwenye kundi unalofanya nalo kazi.
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Chagua Kundi</label>
            <select id="mem-group-select" required class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold"></select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Jina Lako Kamili</label>
            <input type="text" id="mem-fullname" required placeholder="Jina lako kamili" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Username</label>
              <input type="text" id="mem-username" required placeholder="Username" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Password</label>
              <input type="password" id="mem-password" required minlength="4" placeholder="Password" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            </div>
          </div>
          <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 rounded-xl shadow-md transition">
            Tuma Maombi ya Member
          </button>
        </form>
      </div>
    </div>
  </div>

  <!-- MAIN APPLICATION SHELL -->
  <div id="app-screen" class="hidden flex-1 flex flex-col">
    <header class="bg-slate-900 text-white border-b border-slate-800 sticky top-0 z-30">
      <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-blue-600 flex items-center justify-center text-white font-extrabold text-lg shadow">
            <i class="fa-solid fa-book-open-reader"></i>
          </div>
          <div>
            <div class="flex items-center flex-wrap gap-2">
              <h1 id="header-group-name" class="font-extrabold text-base sm:text-lg tracking-tight leading-none">ACCOUNT LEDGE</h1>
              <span id="user-role-badge" class="text-[10px] font-bold uppercase px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/40">ADMIN</span>
              <span id="plan-status-badge" class="text-[10px] font-bold uppercase px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">ACTIVE</span>
            </div>
            <p class="text-[11px] text-slate-400 mt-0.5">ELLY TECH COMPANY LTD. • <span id="header-user-name" class="text-slate-200 font-medium"></span></p>
          </div>
        </div>

        <div class="flex items-center flex-wrap gap-2">
          <div id="super-group-switcher" class="hidden items-center gap-1.5 bg-slate-800 px-2.5 py-1.5 rounded-xl border border-slate-700">
            <i class="fa-solid fa-layer-group text-blue-400 text-xs"></i>
            <select id="active-group-select" onchange="switchActiveGroup(this.value)" class="bg-transparent text-xs font-bold text-white focus:outline-none cursor-pointer"></select>
          </div>

          <button onclick="toggleCalculator()" class="bg-blue-600 hover:bg-blue-500 text-white text-xs font-bold px-3.5 py-2 rounded-xl flex items-center gap-2 shadow transition">
            <i class="fa-solid fa-calculator"></i>
            <span>Kikokotoo</span>
          </button>
          <button onclick="logout()" class="bg-slate-800 hover:bg-rose-600 text-slate-200 hover:text-white text-xs font-bold px-3.5 py-2 rounded-xl flex items-center gap-2 border border-slate-700 transition">
            <i class="fa-solid fa-right-from-bracket"></i>
            <span class="hidden sm:inline">Toka</span>
          </button>
        </div>
      </div>

      <!-- Direct Login Link Bar -->
      <div class="bg-slate-950/80 border-t border-slate-800/80 px-4 py-2">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2 text-xs">
          <div class="flex items-center gap-2 text-slate-300 overflow-hidden">
            <span class="text-emerald-400 font-bold whitespace-nowrap"><i class="fa-solid fa-key mr-1"></i>Link ya Login:</span>
            <code id="login-url-display" class="bg-slate-900 border border-slate-700 px-2.5 py-0.5 rounded text-blue-300 font-mono truncate"></code>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="copyLoginLink()" class="bg-slate-800 hover:bg-slate-700 text-white px-2.5 py-1 rounded-lg font-semibold flex items-center gap-1.5 transition">
              <i class="fa-regular fa-copy"></i> Nakili Link ya Login
            </button>
            <button onclick="shareWhatsApp()" class="bg-emerald-600 hover:bg-emerald-500 text-white px-2.5 py-1 rounded-lg font-semibold flex items-center gap-1.5 transition">
              <i class="fa-brands fa-whatsapp"></i> Tuma WhatsApp
            </button>
          </div>
        </div>
      </div>
    </header>

    <!-- Navigation Tabs -->
    <nav class="bg-white border-b border-slate-200 shadow-sm">
      <div class="max-w-7xl mx-auto px-4 flex overflow-x-auto gap-1 py-2">
        <button onclick="switchMainTab('dashboard')" id="nav-dashboard" class="nav-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-900 text-white flex items-center gap-2 whitespace-nowrap">
          <i class="fa-solid fa-chart-line"></i> Tathmini & Grafu
        </button>
        <button onclick="switchMainTab('record')" id="nav-record" class="nav-tab px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap">
          <i class="fa-solid fa-plus-circle"></i> Andika Mauzo / Matumizi
        </button>
        <button onclick="switchMainTab('ledger')" id="nav-ledger" class="nav-tab px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap">
          <i class="fa-solid fa-table-list"></i> Daftari la Miamala
        </button>
        <button onclick="switchMainTab('members')" id="nav-members" class="nav-tab hidden px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap">
          <i class="fa-solid fa-users-gear"></i> Ruhusu Members
          <span id="pending-count-badge" class="hidden bg-rose-600 text-white text-[10px] px-1.5 rounded-full">0</span>
        </button>
        <button onclick="switchMainTab('billing')" id="nav-billing" class="nav-tab hidden px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap">
          <i class="fa-solid fa-coins"></i> Vifurushi & Malipo
        </button>
        <button onclick="switchMainTab('backup')" id="nav-backup" class="nav-tab hidden px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap">
          <i class="fa-solid fa-database"></i> Backup & Excel
        </button>
      </div>
    </nav>

    <main class="max-w-7xl w-full mx-auto px-4 py-6 flex-1 space-y-6">

      <!-- ADMIN COMMENT BANNER -->
      <div id="admin-comment-card" class="bg-blue-50 border border-blue-200 rounded-2xl p-4 shadow-sm">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-start gap-3">
            <div class="w-9 h-9 rounded-xl bg-blue-600 text-white flex items-center justify-center shrink-0 mt-0.5">
              <i class="fa-solid fa-comment-dots text-sm"></i>
            </div>
            <div>
              <span class="text-[10px] font-extrabold uppercase tracking-wider text-blue-700">Comment ya Admin wa Kundi</span>
              <p id="admin-comment-text" class="text-xs sm:text-sm font-semibold text-slate-800 mt-0.5"></p>
            </div>
          </div>
          <button id="edit-comment-btn" onclick="toggleCommentEditor()" class="hidden self-start sm:self-center bg-white hover:bg-blue-100 text-blue-700 border border-blue-300 text-xs font-bold px-3 py-1.5 rounded-xl transition shrink-0">
            <i class="fa-solid fa-pen mr-1"></i> Hariri Comment
          </button>
        </div>
        <form id="admin-comment-form" onsubmit="saveAdminComment(event)" class="hidden mt-3 pt-3 border-t border-blue-200 flex flex-col sm:flex-row gap-2">
          <input type="text" id="admin-comment-input" required placeholder="Andika maagizo au comment yako kwa members..." class="flex-1 px-3.5 py-2 rounded-xl border border-blue-300 bg-white text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-blue-600" />
          <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-4 py-2 rounded-xl transition">Hifadhi</button>
        </form>
      </div>

      <!-- TAB 1: DASHBOARD & EVALUATION -->
      <section id="view-dashboard" class="space-y-6">
        <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm flex flex-wrap items-center justify-between gap-4">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">Tathmini Halisi ya Siku, Wiki na Mwezi</h2>
            <p class="text-xs text-slate-500">Mauzo ya Service na Products, Mapato, Matumizi na Grafu</p>
          </div>
          <div class="flex flex-wrap items-center gap-3">
            <div>
              <label class="block text-[10px] font-bold text-slate-500 uppercase">Tarehe ya Siku</label>
              <input type="date" id="eval-date" onchange="renderAll()" class="px-3 py-1.5 rounded-xl border border-slate-300 text-xs font-semibold" />
            </div>
            <div>
              <label class="block text-[10px] font-bold text-slate-500 uppercase">Mwezi</label>
              <input type="month" id="eval-month" onchange="renderAll()" class="px-3 py-1.5 rounded-xl border border-slate-300 text-xs font-semibold" />
            </div>
          </div>
        </div>

        <div id="limited-member-banner" class="hidden bg-amber-50 border border-amber-200 rounded-2xl p-5 text-amber-900">
          <p class="text-xs font-bold"><i class="fa-solid fa-eye-slash mr-1 text-amber-600"></i> Akaunti yako imeruhusiwa kurekodi miamala pekee. Nenda kwenye <strong>Andika Mauzo / Matumizi</strong>.</p>
        </div>

        <div id="financial-summary-grid" class="grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- DAILY -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <div class="bg-blue-600 text-white px-5 py-3.5 flex items-center justify-between">
              <div>
                <span class="text-[10px] font-bold uppercase bg-blue-800/60 px-2 py-0.5 rounded">Siku</span>
                <h3 id="daily-label" class="font-extrabold text-sm mt-1">Leo</h3>
              </div>
              <i class="fa-solid fa-calendar-day text-2xl text-blue-200"></i>
            </div>
            <div class="p-5 space-y-2.5 text-xs">
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Mauzo Yote:</span>
                <span id="day-sales" class="font-bold text-slate-900">TZS 0</span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100 text-[11px]">
                <span class="text-slate-500">Service: <strong id="day-service" class="text-blue-700">TZS 0</strong></span>
                <span class="text-slate-500">Products: <strong id="day-products" class="text-indigo-700">TZS 0</strong></span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Imepatikana:</span>
                <span id="day-total-in" class="font-extrabold text-blue-700">TZS 0</span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Imetumika:</span>
                <span id="day-expense" class="font-bold text-rose-600">TZS 0</span>
              </div>
              <div class="pt-1 flex justify-between items-center">
                <span class="font-extrabold uppercase text-slate-700">Baki / Faida:</span>
                <span id="day-net" class="text-sm font-extrabold text-emerald-700">TZS 0</span>
              </div>
            </div>
          </div>

          <!-- WEEKLY -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <div class="bg-indigo-600 text-white px-5 py-3.5 flex items-center justify-between">
              <div>
                <span class="text-[10px] font-bold uppercase bg-indigo-800/60 px-2 py-0.5 rounded">Wiki (Jtt–Jpili)</span>
                <h3 id="weekly-label" class="font-extrabold text-sm mt-1">Wiki Hii</h3>
              </div>
              <i class="fa-solid fa-calendar-week text-2xl text-indigo-200"></i>
            </div>
            <div class="p-5 space-y-2.5 text-xs">
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Mauzo Yote:</span>
                <span id="week-sales" class="font-bold text-slate-900">TZS 0</span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100 text-[11px]">
                <span class="text-slate-500">Service: <strong id="week-service" class="text-blue-700">TZS 0</strong></span>
                <span class="text-slate-500">Products: <strong id="week-products" class="text-indigo-700">TZS 0</strong></span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Imepatikana:</span>
                <span id="week-total-in" class="font-extrabold text-indigo-700">TZS 0</span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Imetumika:</span>
                <span id="week-expense" class="font-bold text-rose-600">TZS 0</span>
              </div>
              <div class="pt-1 flex justify-between items-center">
                <span class="font-extrabold uppercase text-slate-700">Baki / Faida:</span>
                <span id="week-net" class="text-sm font-extrabold text-emerald-700">TZS 0</span>
              </div>
            </div>
          </div>

          <!-- MONTHLY -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
              <div>
                <span class="text-[10px] font-bold uppercase bg-emerald-500/20 text-emerald-300 px-2 py-0.5 rounded">Mwezi</span>
                <h3 id="monthly-label" class="font-extrabold text-sm mt-1">Mwezi Huu</h3>
              </div>
              <i class="fa-solid fa-calendar-check text-2xl text-emerald-400"></i>
            </div>
            <div class="p-5 space-y-2.5 text-xs">
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Mauzo Yote:</span>
                <span id="month-sales" class="font-bold text-slate-900">TZS 0</span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100 text-[11px]">
                <span class="text-slate-500">Service: <strong id="month-service" class="text-blue-700">TZS 0</strong></span>
                <span class="text-slate-500">Products: <strong id="month-products" class="text-indigo-700">TZS 0</strong></span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Imepatikana:</span>
                <span id="month-total-in" class="font-extrabold text-slate-900">TZS 0</span>
              </div>
              <div class="flex justify-between pb-2 border-b border-slate-100">
                <span class="text-slate-500">Imetumika:</span>
                <span id="month-expense" class="font-bold text-rose-600">TZS 0</span>
              </div>
              <div class="pt-1 flex justify-between items-center">
                <span class="font-extrabold uppercase text-slate-700">Baki / Faida:</span>
                <span id="month-net" class="text-sm font-extrabold text-emerald-700">TZS 0</span>
              </div>
            </div>
          </div>
        </div>

        <div id="charts-grid" class="grid grid-cols-1 lg:grid-cols-3 gap-5">
          <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
            <h3 class="text-sm font-extrabold text-slate-900 mb-1">Grafu ya Mapato vs Matumizi (Siku 7)</h3>
            <p class="text-xs text-slate-500 mb-4">Mwenendo wa fedha zilizoingia na zilizotumika</p>
            <div class="h-64"><canvas id="cashflowChart"></canvas></div>
          </div>
          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
            <h3 class="text-sm font-extrabold text-slate-900 mb-1">Service vs Products (Mwezi)</h3>
            <p class="text-xs text-slate-500 mb-4">Mgawanyo wa mapato ya huduma na bidhaa</p>
            <div class="h-64"><canvas id="categoryChart"></canvas></div>
          </div>
        </div>

        <div id="monthly-statement-box" class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
          <h3 class="text-sm font-extrabold text-slate-900 mb-2">Muhtasari wa Taarifa ya Mwezi</h3>
          <p id="monthly-narrative" class="text-sm text-slate-700 leading-relaxed bg-slate-50 p-4 rounded-xl border border-slate-200"></p>
        </div>
      </section>

      <!-- TAB 2: RECORD -->
      <section id="view-record" class="hidden max-w-2xl mx-auto">
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="bg-slate-900 text-white px-6 py-4">
            <h2 class="text-base font-extrabold">Andika Mauzo (Service / Products), Mapato au Matumizi</h2>
          </div>
          <form id="transaction-form" class="p-6 space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
              <div>
                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Aina</label>
                <select id="tx-type" onchange="toggleCategoryField()" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold">
                  <option value="sale">Mauzo (Sales)</option>
                  <option value="income">Mapato Mengine</option>
                  <option value="expense">Matumizi</option>
                </select>
              </div>
              <div id="tx-category-wrap">
                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Kundi la Mauzo</label>
                <select id="tx-category" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold text-blue-800">
                  <option value="service">Service (Huduma / Simu)</option>
                  <option value="products">Products (Bidhaa / Vifaa)</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Tarehe</label>
                <input type="date" id="tx-date" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Maelezo</label>
              <input type="text" id="tx-desc" required placeholder="Mfano: Kubadilisha kioo cha simu / Kuuza betri / Matumizi" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Kiasi (TZS)</label>
                <input type="number" id="tx-amount" required min="1" step="any" placeholder="Mfano: 35000" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Njia ya Malipo</label>
                <select id="tx-method" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm">
                  <option value="Taslimu (Cash)">Taslimu (Cash)</option>
                  <option value="Simu (M-Pesa / Mixx / Airtel)">Simu (M-Pesa / Mixx / Airtel)</option>
                  <option value="Benki (Bank)">Benki (Bank)</option>
                </select>
              </div>
            </div>

            <div class="pt-2 flex gap-3">
              <button type="submit" class="flex-1 bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-5 rounded-xl shadow transition">
                <i class="fa-solid fa-floppy-disk mr-1"></i> Hifadhi Muamala
              </button>
              <button type="button" onclick="toggleCalculator()" class="bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold py-3 px-4 rounded-xl border border-slate-300 text-sm">
                <i class="fa-solid fa-calculator text-blue-600 mr-1"></i> Hesabu
              </button>
            </div>
          </form>
        </div>
      </section>

      <!-- TAB 3: LEDGER -->
      <section id="view-ledger" class="hidden space-y-4">
        <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm flex flex-wrap items-center justify-between gap-3">
          <h2 class="text-base font-extrabold text-slate-900">Daftari la Miamala</h2>
          <div class="flex flex-wrap gap-2">
            <select id="ledger-filter-type" onchange="renderLedger()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold">
              <option value="all">Aina Zote</option>
              <option value="sale:service">Service</option>
              <option value="sale:products">Products</option>
              <option value="income">Mapato Mengine</option>
              <option value="expense">Matumizi</option>
            </select>
            <input type="text" id="ledger-search" oninput="renderLedger()" placeholder="Tafuta..." class="px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-slate-900 text-white text-[11px] uppercase">
                  <th class="py-3 px-4">Tarehe</th>
                  <th class="py-3 px-4">Aina</th>
                  <th class="py-3 px-4">Maelezo</th>
                  <th class="py-3 px-4">Njia</th>
                  <th class="py-3 px-4">Aliyeandika</th>
                  <th class="py-3 px-4 text-right">Kiasi (TZS)</th>
                  <th id="ledger-action-th" class="py-3 px-4 text-center">Futa</th>
                </tr>
              </thead>
              <tbody id="ledger-tbody" class="divide-y divide-slate-200 text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- TAB 4: MEMBERS -->
      <section id="view-members" class="hidden space-y-5">
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
          <h2 class="text-base font-extrabold text-slate-900">Ruhusu na Dhibiti Members wa Kundi Hili</h2>
          <div id="members-list" class="mt-4 grid grid-cols-1 md:grid-cols-2 gap-4"></div>
        </div>
      </section>

      <!-- TAB 5: BILLING -->
      <section id="view-billing" class="hidden space-y-5">
        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-5">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">Vifurushi na Malipo ya Mfumo</h2>
            <p class="text-xs text-slate-500 mt-1">Chagua kifurushi na uweke Transaction ID / Reference ya malipo yako.</p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="p-4 rounded-xl border border-slate-200 bg-slate-50">
              <div class="flex justify-between"><span class="text-xs font-extrabold text-blue-700">Kifurushi cha Mwezi</span><span class="text-sm font-extrabold">TZS 15,000</span></div>
            </div>
            <div class="p-4 rounded-xl border border-blue-200 bg-blue-50/60">
              <div class="flex justify-between"><span class="text-xs font-extrabold text-indigo-700">Robo Mwaka</span><span class="text-sm font-extrabold">TZS 40,000</span></div>
            </div>
          </div>
          <form id="payment-proof-form" onsubmit="submitPaymentProof(event)" class="p-4 rounded-xl border border-slate-200 bg-slate-50 grid grid-cols-1 sm:grid-cols-3 gap-3">
            <select id="pay-plan" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="Mwezi (TZS 15,000)">Mwezi - TZS 15,000</option>
              <option value="Robo Mwaka (TZS 40,000)">Robo Mwaka - TZS 40,000</option>
            </select>
            <input type="text" id="pay-ref" required placeholder="Transaction ID / Ref" class="px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
            <button type="submit" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold py-2 px-4 rounded-xl">Tuma Malipo</button>
          </form>
          <div id="super-billing-queue" class="hidden space-y-3 pt-2 border-t border-slate-200">
            <h3 class="text-xs font-extrabold uppercase">Thibitisha Malipo ya Makundi</h3>
            <div id="billing-groups-list" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
          </div>
        </div>
      </section>

      <!-- TAB 6: BACKUP -->
      <section id="view-backup" class="hidden max-w-3xl mx-auto">
        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-5">
          <h2 class="text-base font-extrabold text-slate-900">Backup (.JSON) na Ripoti ya Excel (.CSV)</h2>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <button onclick="exportCSV()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold py-3 px-4 rounded-xl">Pakua Excel (.CSV)</button>
            <button onclick="downloadBackup()" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold py-3 px-4 rounded-xl">Pakua Backup (.JSON)</button>
          </div>
          <div class="p-4 rounded-xl border border-amber-200 bg-amber-50/70 space-y-2">
            <label class="block text-xs font-bold text-amber-900">Rudisha Backup (.JSON)</label>
            <input type="file" accept=".json" onchange="restoreBackup(event)" class="block w-full text-xs" />
          </div>
        </div>
      </section>

    </main>

    <footer class="bg-white border-t border-slate-200 py-4 px-4 text-center text-xs text-slate-500">
      <p class="font-bold text-slate-700">Account Ledge &copy; 2026 — ELLY TECH COMPANY LTD.</p>
    </footer>
  </div>

  <!-- FLOATING CALCULATOR -->
  <div id="calculator-modal" class="fixed bottom-4 right-4 z-50 hidden w-80 bg-slate-900 text-white rounded-2xl shadow-2xl border border-slate-700 overflow-hidden">
    <div class="bg-slate-950 px-4 py-3 flex items-center justify-between border-b border-slate-800">
      <span class="text-xs font-extrabold uppercase"><i class="fa-solid fa-calculator text-blue-400 mr-1"></i> Kikokotoo</span>
      <button onclick="toggleCalculator()" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark"></i></button>
    </div>
    <div class="p-4 space-y-3">
      <div class="bg-slate-950 p-3 rounded-xl border border-slate-800 text-right">
        <div id="calc-history" class="text-[11px] text-slate-400 h-4">0</div>
        <div id="calc-display" class="text-2xl font-extrabold font-mono text-emerald-400 truncate mt-1">0</div>
      </div>
      <div class="grid grid-cols-3 gap-1.5">
        <button onclick="calcQuickOp('vat')" class="calc-btn bg-slate-800 text-[11px] font-bold py-1.5 rounded-lg text-blue-300">+18% VAT</button>
        <button onclick="calcQuickOp('disc10')" class="calc-btn bg-slate-800 text-[11px] font-bold py-1.5 rounded-lg text-amber-300">-10%</button>
        <button onclick="sendCalcToForm()" class="calc-btn bg-emerald-600 text-[11px] font-bold py-1.5 rounded-lg text-white">Tumia</button>
      </div>
      <div class="grid grid-cols-4 gap-1.5 font-bold text-sm">
        <button onclick="calcClear()" class="calc-btn bg-rose-600 py-2.5 rounded-xl">C</button>
        <button onclick="calcBackspace()" class="calc-btn bg-slate-800 py-2.5 rounded-xl"><i class="fa-solid fa-delete-left"></i></button>
        <button onclick="calcInput('/')" class="calc-btn bg-slate-800 py-2.5 rounded-xl text-blue-400">÷</button>
        <button onclick="calcInput('*')" class="calc-btn bg-slate-800 py-2.5 rounded-xl text-blue-400">×</button>
        <button onclick="calcInput('7')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">7</button>
        <button onclick="calcInput('8')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">8</button>
        <button onclick="calcInput('9')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">9</button>
        <button onclick="calcInput('-')" class="calc-btn bg-slate-800 py-2.5 rounded-xl text-blue-400">−</button>
        <button onclick="calcInput('4')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">4</button>
        <button onclick="calcInput('5')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">5</button>
        <button onclick="calcInput('6')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">6</button>
        <button onclick="calcInput('+')" class="calc-btn bg-slate-800 py-2.5 rounded-xl text-blue-400">+</button>
        <button onclick="calcInput('1')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">1</button>
        <button onclick="calcInput('2')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">2</button>
        <button onclick="calcInput('3')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">3</button>
        <button onclick="calcEvaluate()" class="calc-btn row-span-2 bg-blue-600 py-2.5 rounded-xl text-lg">=</button>
        <button onclick="calcInput('0')" class="calc-btn col-span-2 bg-slate-800/70 py-2.5 rounded-xl">0</button>
        <button onclick="calcInput('.')" class="calc-btn bg-slate-800/70 py-2.5 rounded-xl">.</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'ellytech_account_ledge_v4';
    let appState = { superAdmin: null, groups: [] };
    let currentUser = null;
    let activeGroupId = null;
    let cashflowChartInstance = null, categoryChartInstance = null;

    function loadState() {
      const s = localStorage.getItem(STORAGE_KEY);
      if (s) { try { appState = JSON.parse(s); } catch (e) {} }
    }
    function saveState() { localStorage.setItem(STORAGE_KEY, JSON.stringify(appState)); }
    function getTodayISO() {
      const now = new Date();
      return new Date(now - now.getTimezoneOffset() * 60000).toISOString().split('T')[0];
    }
    function getActiveGroup() {
      return appState.groups.find(g => g.id === activeGroupId) || appState.groups[0] || null;
    }

    function getDirectLoginUrl() {
      const base = window.location.href.startsWith('http')
        ? (window.location.origin + window.location.pathname).split('#')[0]
        : 'https://ellytech-accountledge.netlify.app/';
      return base + '#login';
    }

    function initApp() {
      loadState();
      const today = getTodayISO();
      document.getElementById('eval-date').value = today;
      document.getElementById('eval-month').value = today.slice(0, 7);
      document.getElementById('tx-date').value = today;

      const loginUrl = getDirectLoginUrl();
      document.getElementById('login-url-display').textContent = loginUrl;

      if (!appState.superAdmin || appState.groups.length === 0) {
        document.getElementById('owner-setup-box').classList.remove('hidden');
        document.getElementById('auth-tabs-box').classList.add('hidden');
      } else {
        document.getElementById('owner-setup-box').classList.add('hidden');
        document.getElementById('auth-tabs-box').classList.remove('hidden');
        switchAuthTab('login');
        populateMemberGroupSelect();
      }
    }

    window.addEventListener('hashchange', () => {
      if (window.location.hash === '#login' && !currentUser && appState.superAdmin) {
        switchAuthTab('login');
      }
    });

    function populateMemberGroupSelect() {
      document.getElementById('mem-group-select').innerHTML = appState.groups.map(g => `<option value="${g.id}">${escapeHtml(g.name)}</option>`).join('');
    }

    document.getElementById('owner-setup-form').addEventListener('submit', function(e) {
      e.preventDefault();
      const groupName = document.getElementById('setup-group-name').value.trim();
      const fullName = document.getElementById('setup-fullname').value.trim();
      const username = document.getElementById('setup-username').value.trim();
      const password = document.getElementById('setup-password').value;
      const gid = 'GRP-' + Date.now();
      appState.superAdmin = { fullName, username, password };
      appState.groups = [{ id: gid, name: groupName, admin: { fullName, username, password }, adminComment: 'Karibu kwenye Account Ledge.', billing: { status: 'active', plan: 'Owner Plan', lastRef: 'OWNER' }, members: [], transactions: [] }];
      saveState();
      currentUser = { role: 'super_admin', username, fullName, groupId: gid, canViewTotals: true };
      activeGroupId = gid;
      enterDashboard();
    });

    function switchAuthTab(tab) {
      ['login', 'new-admin', 'member'].forEach(t => {
        document.getElementById('tab-' + t).className = 'py-2 text-[11px] font-bold rounded-lg text-slate-600 hover:text-slate-900 transition';
      });
      document.getElementById('tab-' + tab).className = 'py-2 text-[11px] font-bold rounded-lg bg-white text-slate-900 shadow-sm transition';
      document.getElementById('login-form').classList.toggle('hidden', tab !== 'login');
      document.getElementById('new-admin-form').classList.toggle('hidden', tab !== 'new-admin');
      document.getElementById('member-reg-form').classList.toggle('hidden', tab !== 'member');
      document.getElementById('auth-alert').classList.add('hidden');
      if (tab === 'login') window.location.hash = 'login';
      if (tab === 'member') populateMemberGroupSelect();
    }

    function usernameExists(u) {
      const low = u.toLowerCase();
      if (appState.superAdmin && appState.superAdmin.username.toLowerCase() === low) return true;
      for (const g of appState.groups) {
        if (g.admin && g.admin.username.toLowerCase() === low) return true;
        if (g.members.some(m => m.username.toLowerCase() === low)) return true;
      }
      return false;
    }

    document.getElementById('new-admin-form').addEventListener('submit', function(e) {
      e.preventDefault();
      const groupName = document.getElementById('ga-group-name').value.trim();
      const fullName = document.getElementById('ga-fullname').value.trim();
      const username = document.getElementById('ga-username').value.trim();
      const password = document.getElementById('ga-password').value;
      if (usernameExists(username)) return showToast('Username tayari ipo.', 'error');
      const gid = 'GRP-' + Date.now();
      appState.groups.push({ id: gid, name: groupName, admin: { fullName, username, password }, adminComment: `Karibu ${groupName}.`, billing: { status: 'active', plan: 'Trial', lastRef: 'NEW' }, members: [], transactions: [] });
      saveState(); this.reset();
      currentUser = { role: 'group_admin', username, fullName, groupId: gid, canViewTotals: true };
      activeGroupId = gid; enterDashboard();
    });

    document.getElementById('member-reg-form').addEventListener('submit', function(e) {
      e.preventDefault();
      const gid = document.getElementById('mem-group-select').value;
      const fullName = document.getElementById('mem-fullname').value.trim();
      const username = document.getElementById('mem-username').value.trim();
      const password = document.getElementById('mem-password').value;
      if (usernameExists(username)) return showToast('Username tayari inatumika.', 'error');
      const grp = appState.groups.find(g => g.id === gid);
      if (!grp) return;
      grp.members.push({ id: 'MBR-' + Date.now(), fullName, username, password, status: 'pending', canViewTotals: true });
      saveState(); this.reset(); switchAuthTab('login');
      const al = document.getElementById('auth-alert');
      al.className = 'p-3 rounded-xl text-xs font-medium bg-amber-50 border border-amber-200 text-amber-900';
      al.textContent = 'Usajili umetumwa! Subiri Admin akuruhusu.';
      al.classList.remove('hidden');
    });

    document.getElementById('login-form').addEventListener('submit', function(e) {
      e.preventDefault();
      const username = document.getElementById('login-username').value.trim();
      const password = document.getElementById('login-password').value;
      const al = document.getElementById('auth-alert');

      if (appState.superAdmin && appState.superAdmin.username.toLowerCase() === username.toLowerCase() && appState.superAdmin.password === password) {
        currentUser = { role: 'super_admin', username: appState.superAdmin.username, fullName: appState.superAdmin.fullName, groupId: appState.groups[0].id, canViewTotals: true };
        activeGroupId = appState.groups[0].id; this.reset(); enterDashboard(); return;
      }

      for (const grp of appState.groups) {
        if (grp.admin && grp.admin.username.toLowerCase() === username.toLowerCase() && grp.admin.password === password) {
          currentUser = { role: 'group_admin', username: grp.admin.username, fullName: grp.admin.fullName, groupId: grp.id, canViewTotals: true };
          activeGroupId = grp.id; this.reset(); enterDashboard(); return;
        }
        const mem = grp.members.find(m => m.username.toLowerCase() === username.toLowerCase() && m.password === password);
        if (mem) {
          if (mem.status !== 'approved') {
            al.className = 'p-3 rounded-xl text-xs font-medium bg-amber-50 border border-amber-200 text-amber-900';
            al.textContent = mem.status === 'pending' ? 'Subiri ruhusa ya Admin.' : 'Akaunti imezuiwa.';
            al.classList.remove('hidden'); return;
          }
          currentUser = { role: 'member', id: mem.id, username: mem.username, fullName: mem.fullName, groupId: grp.id, canViewTotals: mem.canViewTotals !== false };
          activeGroupId = grp.id; this.reset(); enterDashboard(); return;
        }
      }

      al.className = 'p-3 rounded-xl text-xs font-medium bg-rose-50 border border-rose-200 text-rose-800';
      al.textContent = 'Username au Password si sahihi.';
      al.classList.remove('hidden');
    });

    function enterDashboard() {
      document.getElementById('auth-screen').classList.add('hidden');
      document.getElementById('app-screen').classList.remove('hidden');
      const grp = getActiveGroup();
      document.getElementById('header-group-name').textContent = grp ? grp.name : 'ACCOUNT LEDGE';
      document.getElementById('header-user-name').textContent = currentUser.fullName;
      const isAnyAdmin = currentUser.role !== 'member';
      document.getElementById('user-role-badge').textContent = currentUser.role === 'super_admin' ? 'SUPER ADMIN' : (currentUser.role === 'group_admin' ? 'GROUP ADMIN' : 'MEMBER');
      document.getElementById('super-group-switcher').classList.toggle('hidden', currentUser.role !== 'super_admin');
      document.getElementById('super-group-switcher').classList.toggle('flex', currentUser.role === 'super_admin');
      ['nav-members', 'nav-billing', 'nav-backup', 'ledger-action-th', 'edit-comment-btn'].forEach(id => document.getElementById(id).classList.toggle('hidden', !isAnyAdmin));
      document.getElementById('super-billing-queue').classList.toggle('hidden', currentUser.role !== 'super_admin');

      if (currentUser.role === 'super_admin') {
        document.getElementById('active-group-select').innerHTML = appState.groups.map(g => `<option value="${g.id}" ${g.id === activeGroupId ? 'selected' : ''}>${escapeHtml(g.name)}</option>`).join('');
      }
      switchMainTab('dashboard');
      renderAll();
    }

    function switchActiveGroup(id) { activeGroupId = id; renderAll(); }
    function logout() { currentUser = null; document.getElementById('app-screen').classList.add('hidden'); document.getElementById('auth-screen').classList.remove('hidden'); switchAuthTab('login'); }

    function renderAdminComment() {
      const grp = getActiveGroup();
      document.getElementById('admin-comment-text').textContent = (grp && grp.adminComment) ? grp.adminComment : 'Hakuna comment ya Admin bado.';
    }
    function toggleCommentEditor() {
      const grp = getActiveGroup(); const f = document.getElementById('admin-comment-form');
      f.classList.toggle('hidden');
      if (!f.classList.contains('hidden')) document.getElementById('admin-comment-input').value = grp ? (grp.adminComment || '') : '';
    }
    function saveAdminComment(e) {
      e.preventDefault(); const grp = getActiveGroup(); if (!grp) return;
      grp.adminComment = document.getElementById('admin-comment-input').value.trim();
      saveState(); document.getElementById('admin-comment-form').classList.add('hidden'); renderAdminComment(); showToast('Comment imehifadhiwa!');
    }

    function switchMainTab(tab) {
      ['dashboard', 'record', 'ledger', 'members', 'billing', 'backup'].forEach(t => {
        document.getElementById('view-' + t).classList.add('hidden');
        const b = document.getElementById('nav-' + t);
        if (b) b.className = 'nav-tab px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 flex items-center gap-2 whitespace-nowrap';
      });
      document.getElementById('view-' + tab).classList.remove('hidden');
      const active = document.getElementById('nav-' + tab);
      if (active) active.className = 'nav-tab px-4 py-2 rounded-xl text-xs font-bold bg-slate-900 text-white flex items-center gap-2 whitespace-nowrap';
    }

    function formatTZS(n) { return 'TZS ' + Number(n || 0).toLocaleString('en-US', { maximumFractionDigits: 0 }); }
    function getWeekBounds(dateStr) {
      const [y, m, d] = dateStr.split('-').map(Number);
      const dt = new Date(y, m - 1, d);
      const day = dt.getDay();
      const diff = day === 0 ? -6 : 1 - day;
      const mon = new Date(dt); mon.setDate(dt.getDate() + diff);
      const sun = new Date(mon); sun.setDate(mon.getDate() + 6);
      const iso = x => `${x.getFullYear()}-${String(x.getMonth() + 1).padStart(2, '0')}-${String(x.getDate()).padStart(2, '0')}`;
      return { start: iso(mon), end: iso(sun) };
    }
    function calcStats(list) {
      let sales = 0, serviceSales = 0, productSales = 0, otherIncome = 0, expense = 0;
      list.forEach(t => {
        const amt = Number(t.amount) || 0;
        if (t.type === 'sale') { sales += amt; if (t.category === 'products') productSales += amt; else serviceSales += amt; }
        else if (t.type === 'income') otherIncome += amt;
        else if (t.type === 'expense') expense += amt;
      });
      const totalIn = sales + otherIncome;
      return { sales, serviceSales, productSales, otherIncome, totalIn, expense, net: totalIn - expense };
    }

    function renderAll() { renderAdminComment(); renderBillingBadges(); renderEvaluations(); renderLedger(); renderMembers(); renderSuperBillingQueue(); }

    function renderBillingBadges() {
      const grp = getActiveGroup(); const badge = document.getElementById('plan-status-badge');
      if (!grp || !grp.billing) return;
      badge.textContent = grp.billing.status === 'active' ? ('ACTIVE • ' + grp.billing.plan) : 'INAKAGULIWA';
    }

    function renderEvaluations() {
      const grp = getActiveGroup(); const txs = grp ? grp.transactions : [];
      const canView = currentUser && (currentUser.role !== 'member' || currentUser.canViewTotals);
      ['financial-summary-grid', 'charts-grid', 'monthly-statement-box'].forEach(id => document.getElementById(id).classList.toggle('hidden', !canView));
      document.getElementById('limited-member-banner').classList.toggle('hidden', canView);
      if (!canView) return;

      const date = document.getElementById('eval-date').value || getTodayISO();
      const month = document.getElementById('eval-month').value || date.slice(0, 7);
      const wk = getWeekBounds(date);
      document.getElementById('daily-label').textContent = date;
      document.getElementById('weekly-label').textContent = `${wk.start} – ${wk.end}`;
      document.getElementById('monthly-label').textContent = month;

      const dS = calcStats(txs.filter(t => t.date === date));
      const wS = calcStats(txs.filter(t => t.date >= wk.start && t.date <= wk.end));
      const mList = txs.filter(t => t.date.startsWith(month));
      const mS = calcStats(mList);

      const map = { day: dS, week: wS, month: mS };
      Object.entries(map).forEach(([p, s]) => {
        document.getElementById(`${p}-sales`).textContent = formatTZS(s.sales);
        document.getElementById(`${p}-service`).textContent = formatTZS(s.serviceSales);
        document.getElementById(`${p}-products`).textContent = formatTZS(s.productSales);
        document.getElementById(`${p}-total-in`).textContent = formatTZS(s.totalIn);
        document.getElementById(`${p}-expense`).textContent = formatTZS(s.expense);
        document.getElementById(`${p}-net`).textContent = formatTZS(s.net);
      });

      document.getElementById('monthly-narrative').innerHTML = mList.length === 0
        ? `Hakuna miamala kwa mwezi <strong>${month}</strong>.`
        : `Mwezi <strong>${month}</strong>: Imepatikana <strong>${formatTZS(mS.totalIn)}</strong> (Service: ${formatTZS(mS.serviceSales)}, Products: ${formatTZS(mS.productSales)}), imetumika <strong>${formatTZS(mS.expense)}</strong>, baki/faida ni <strong>${formatTZS(mS.net)}</strong>.`;

      drawCharts(txs, date, mS);
    }

    function drawCharts(txs, anchor, mS) {
      const labels = [], inArr = [], outArr = [];
      const [y, m, d] = anchor.split('-').map(Number);
      const base = new Date(y, m - 1, d);
      for (let i = 6; i >= 0; i--) {
        const dt = new Date(base); dt.setDate(base.getDate() - i);
        const iso = `${dt.getFullYear()}-${String(dt.getMonth() + 1).padStart(2, '0')}-${String(dt.getDate()).padStart(2, '0')}`;
        labels.push(iso.slice(5));
        const st = calcStats(txs.filter(t => t.date === iso));
        inArr.push(st.totalIn); outArr.push(st.expense);
      }
      if (cashflowChartInstance) cashflowChartInstance.destroy();
      cashflowChartInstance = new Chart(document.getElementById('cashflowChart').getContext('2d'), {
        type: 'bar',
        data: { labels, datasets: [{ label: 'Mapato', data: inArr, backgroundColor: '#2563eb', borderRadius: 6 }, { label: 'Matumizi', data: outArr, backgroundColor: '#e11d48', borderRadius: 6 }] },
        options: { responsive: true, maintainAspectRatio: false, scales: { y: { beginAtZero: true } } }
      });
      if (categoryChartInstance) categoryChartInstance.destroy();
      categoryChartInstance = new Chart(document.getElementById('categoryChart').getContext('2d'), {
        type: 'doughnut',
        data: { labels: ['Service', 'Products'], datasets: [{ data: [mS.serviceSales, mS.productSales], backgroundColor: ['#0284c7', '#4f46e5'] }] },
        options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom' } } }
      });
    }

    function toggleCategoryField() { document.getElementById('tx-category-wrap').classList.toggle('hidden', document.getElementById('tx-type').value !== 'sale'); }

    document.getElementById('transaction-form').addEventListener('submit', function(e) {
      e.preventDefault(); const grp = getActiveGroup(); if (!grp) return;
      const type = document.getElementById('tx-type').value;
      const category = type === 'sale' ? document.getElementById('tx-category').value : null;
      const date = document.getElementById('tx-date').value;
      const desc = document.getElementById('tx-desc').value.trim();
      const amount = parseFloat(document.getElementById('tx-amount').value);
      const method = document.getElementById('tx-method').value;
      if (!date || !desc || isNaN(amount) || amount <= 0) return;
      grp.transactions.unshift({ id: 'TX-' + Date.now(), type, category, date, desc, amount, method, recordedBy: currentUser.fullName });
      saveState(); this.reset(); document.getElementById('tx-date').value = getTodayISO(); toggleCategoryField(); showToast('Muamala umehifadhiwa!'); renderAll();
    });

    function renderLedger() {
      const grp = getActiveGroup(); const tbody = document.getElementById('ledger-tbody');
      const filter = document.getElementById('ledger-filter-type').value;
      const q = document.getElementById('ledger-search').value.toLowerCase().trim();
      const isAnyAdmin = currentUser && currentUser.role !== 'member';
      let list = grp ? [...grp.transactions].sort((a, b) => b.date.localeCompare(a.date)) : [];
      if (!isAnyAdmin && currentUser && !currentUser.canViewTotals) list = list.filter(t => t.recordedBy === currentUser.fullName);
      if (filter === 'sale:service') list = list.filter(t => t.type === 'sale' && t.category !== 'products');
      else if (filter === 'sale:products') list = list.filter(t => t.type === 'sale' && t.category === 'products');
      else if (filter !== 'all') list = list.filter(t => t.type === filter);
      if (q) list = list.filter(t => t.desc.toLowerCase().includes(q) || t.date.includes(q));
      if (list.length === 0) { tbody.innerHTML = `<tr><td colspan="${isAnyAdmin ? 7 : 6}" class="py-8 text-center text-slate-400">Hakuna miamala.</td></tr>`; return; }
      tbody.innerHTML = list.map(t => {
        const badge = t.type === 'sale' ? `<span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${t.category === 'products' ? 'bg-indigo-100 text-indigo-800' : 'bg-sky-100 text-sky-800'}">${t.category === 'products' ? 'PRODUCTS' : 'SERVICE'}</span>`
          : (t.type === 'income' ? '<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-100 text-emerald-800">MAPATO</span>' : '<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-rose-100 text-rose-800">MATUMIZI</span>');
        const del = isAnyAdmin ? `<td class="py-3 px-4 text-center"><button onclick="deleteTx('${t.id}')" class="text-rose-500 hover:text-rose-700"><i class="fa-solid fa-trash-can"></i></button></td>` : '';
        return `<tr class="hover:bg-slate-50"><td class="py-3 px-4 font-semibold">${t.date}</td><td class="py-3 px-4">${badge}</td><td class="py-3 px-4">${escapeHtml(t.desc)}</td><td class="py-3 px-4 text-slate-500">${escapeHtml(t.method)}</td><td class="py-3 px-4 text-slate-600">${escapeHtml(t.recordedBy)}</td><td class="py-3 px-4 text-right font-bold ${t.type === 'expense' ? 'text-rose-600' : 'text-emerald-700'}">${formatTZS(t.amount)}</td>${del}</tr>`;
      }).join('');
    }

    function deleteTx(id) { const grp = getActiveGroup(); if (!grp || !confirm('Futa muamala?')) return; grp.transactions = grp.transactions.filter(t => t.id !== id); saveState(); renderAll(); }

    function renderMembers() {
      const grp = getActiveGroup(); const members = grp ? grp.members : [];
      const pending = members.filter(m => m.status === 'pending').length;
      const badge = document.getElementById('pending-count-badge'); badge.textContent = pending; badge.classList.toggle('hidden', pending === 0);
      const box = document.getElementById('members-list');
      if (members.length === 0) { box.innerHTML = `<div class="col-span-full p-6 text-center bg-slate-50 rounded-xl border border-dashed text-xs text-slate-500">Hakuna members bado.</div>`; return; }
      box.innerHTML = members.map(m => `<div class="p-4 rounded-xl border border-slate-200 bg-slate-50 space-y-3"><div class="flex justify-between"><div><h4 class="font-bold text-sm">${escapeHtml(m.fullName)}</h4><p class="text-xs text-slate-500">@${escapeHtml(m.username)}</p></div><span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${m.status === 'approved' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">${m.status.toUpperCase()}</span></div><label class="flex items-center justify-between text-xs bg-white p-2.5 rounded-lg border"><span>Aone jumla ya hesabu?</span><input type="checkbox" ${m.canViewTotals !== false ? 'checked' : ''} onchange="toggleMemView('${m.id}', this.checked)" /></label><div class="flex gap-2">${m.status !== 'approved' ? `<button onclick="setMemStatus('${m.id}','approved')" class="flex-1 bg-emerald-600 text-white text-xs font-bold py-2 rounded-lg">Ruhusu</button>` : `<button onclick="setMemStatus('${m.id}','revoked')" class="flex-1 bg-amber-600 text-white text-xs font-bold py-2 rounded-lg">Zuia</button>`}<button onclick="delMem('${m.id}')" class="bg-rose-100 text-rose-700 text-xs font-bold px-3 py-2 rounded-lg"><i class="fa-solid fa-trash"></i></button></div></div>`).join('');
    }
    function setMemStatus(id, st) { const grp = getActiveGroup(); const m = grp.members.find(x => x.id === id); if (!m) return; m.status = st; saveState(); renderMembers(); showToast('Imesasishwa!'); }
    function toggleMemView(id, v) { const grp = getActiveGroup(); const m = grp.members.find(x => x.id === id); if (!m) return; m.canViewTotals = v; saveState(); }
    function delMem(id) { const grp = getActiveGroup(); if (!grp || !confirm('Futa member?')) return; grp.members = grp.members.filter(x => x.id !== id); saveState(); renderMembers(); }

    function submitPaymentProof(e) {
      e.preventDefault(); const grp = getActiveGroup(); if (!grp) return;
      grp.billing = { status: 'pending_payment', plan: document.getElementById('pay-plan').value, lastRef: document.getElementById('pay-ref').value.trim() };
      saveState(); e.target.reset(); renderAll(); showToast('Malipo yametumwa!');
    }
    function renderSuperBillingQueue() {
      if (!currentUser || currentUser.role !== 'super_admin') return;
      document.getElementById('billing-groups-list').innerHTML = appState.groups.map(g => `<div class="p-3.5 rounded-xl border bg-slate-50 flex items-center justify-between gap-2"><div><p class="font-bold text-xs">${escapeHtml(g.name)}</p><p class="text-[11px] text-slate-500">${escapeHtml(g.billing?.plan || '')} • <code>${escapeHtml(g.billing?.lastRef || '')}</code></p></div><button onclick="approveGroupBilling('${g.id}')" class="bg-emerald-600 text-white text-[11px] font-bold px-3 py-1.5 rounded-lg">Thibitisha</button></div>`).join('');
    }
    function approveGroupBilling(gid) { const g = appState.groups.find(x => x.id === gid); if (!g) return; g.billing.status = 'active'; saveState(); renderAll(); showToast('Imethibitishwa!'); }

    function exportCSV() {
      const grp = getActiveGroup(); if (!grp || grp.transactions.length === 0) return showToast('Hakuna data.', 'error');
      const rows = [['Tarehe', 'Aina', 'Kundi', 'Maelezo', 'Njia', 'Aliyeandika', 'Kiasi']];
      grp.transactions.forEach(t => rows.push([t.date, t.type, t.category || '-', `"${t.desc.replace(/"/g, '""')}"`, `"${t.method}"`, `"${t.recordedBy}"`, t.amount]));
      const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([rows.map(r => r.join(',')).join('\n')], { type: 'text/csv;charset=utf-8;' })); a.download = `Account_Ledge_${getTodayISO()}.csv`; a.click();
    }
    function downloadBackup() {
      const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([JSON.stringify(appState, null, 2)], { type: 'application/json' })); a.download = `Account_Ledge_Backup_${getTodayISO()}.json`; a.click();
    }
    function restoreBackup(ev) {
      const f = ev.target.files[0]; if (!f) return; const r = new FileReader();
      r.onload = e => { try { const p = JSON.parse(e.target.result); if (!p.superAdmin || !Array.isArray(p.groups)) throw new Error(); appState = p; activeGroupId = p.groups[0]?.id || null; saveState(); renderAll(); showToast('Backup imerudishwa!'); } catch { showToast('Faili si sahihi.', 'error'); } };
      r.readAsText(f);
    }

    function copyLoginLink() { navigator.clipboard.writeText(getDirectLoginUrl()).then(() => showToast('Link ya Login imenakiliwa!')); }
    function shareWhatsApp() { window.open(`https://wa.me/?text=${encodeURIComponent('Ingia kwenye mfumo wa Account Ledge (ELLY TECH COMPANY LTD.): ' + getDirectLoginUrl())}`, '_blank'); }

    let calcExpr = '';
    function toggleCalculator() { document.getElementById('calculator-modal').classList.toggle('hidden'); }
    function calcInput(v) { calcExpr += v; document.getElementById('calc-display').textContent = calcExpr; }
    function calcClear() { calcExpr = ''; document.getElementById('calc-history').textContent = '0'; document.getElementById('calc-display').textContent = '0'; }
    function calcBackspace() { calcExpr = calcExpr.slice(0, -1); document.getElementById('calc-display').textContent = calcExpr || '0'; }
    function calcEvaluate() {
      if (!calcExpr) return;
      try { const res = Function('"use strict";return (' + calcExpr.replace(/[^0-9+\-*/.()]/g, '') + ')')(); if (!isFinite(res)) throw new Error(); document.getElementById('calc-history').textContent = calcExpr + ' ='; calcExpr = String(Math.round(res * 100) / 100); document.getElementById('calc-display').textContent = calcExpr; } catch { document.getElementById('calc-display').textContent = 'Hitilafu'; calcExpr = ''; }
    }
    function calcQuickOp(op) { calcEvaluate(); const v = parseFloat(calcExpr); if (isNaN(v)) return; calcExpr = String(Math.round((op === 'vat' ? v * 1.18 : v * 0.9) * 100) / 100); document.getElementById('calc-display').textContent = calcExpr; }
    function sendCalcToForm() { calcEvaluate(); const v = parseFloat(calcExpr); if (isNaN(v) || v <= 0) return showToast('Piga hesabu kwanza.', 'error'); switchMainTab('record'); document.getElementById('tx-amount').value = v; toggleCalculator(); }

    function showToast(msg, type = 'success') {
      const t = document.getElementById('toast'); document.getElementById('toast-msg').textContent = msg;
      document.getElementById('toast-icon').className = type === 'error' ? 'fa-solid fa-circle-xmark text-rose-400 text-lg' : 'fa-solid fa-circle-check text-emerald-400 text-lg';
      t.classList.remove('hidden'); setTimeout(() => t.classList.add('hidden'), 3500);
    }
    function escapeHtml(s) { return String(s || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;'); }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
