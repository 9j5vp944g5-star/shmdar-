<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>שמדר טכנולוגיות בע"מ | نظام إدارة الورديات والماكينات</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cairo (Arabic) & Heebo (Hebrew) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Heebo:wght@500;700;800;900&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        cairo: ['Cairo', 'sans-serif'],
                        heebo: ['Heebo', 'sans-serif'],
                    },
                    colors: {
                        obsidian: '#090D16',
                        slateDark: '#111827',
                        shamdarRed: '#E11D48',
                        laserCyan: '#00E5FF',
                        laserGreen: '#22C55E',
                        kfoofBlue: '#3B82F6',
                        vipGold: '#F59E0B',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Cairo', 'Heebo', sans-serif;
            background-color: #090D16;
            color: #F8FAFC;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 15% 8%, rgba(225, 29, 72, 0.08) 0%, transparent 35%),
                radial-gradient(circle at 85% 15%, rgba(0, 229, 255, 0.08) 0%, transparent 40%),
                radial-gradient(circle at 50% 90%, rgba(59, 130, 246, 0.08) 0%, transparent 45%),
                linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
            background-size: 100% 100%, 100% 100%, 100% 100%, 34px 34px, 34px 34px;
        }

        .hebrew-font {
            font-family: 'Heebo', sans-serif;
        }

        .glass-card {
            background: rgba(17, 24, 39, 0.78);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            box-shadow: 0 12px 36px -6px rgba(0, 0, 0, 0.7);
        }

        /* VIP Gold Card */
        .vip-card {
            background: linear-gradient(135deg, rgba(245, 158, 11, 0.16) 0%, rgba(17, 24, 39, 0.9) 100%);
            border: 1px solid rgba(245, 158, 11, 0.45);
            box-shadow: 0 0 20px rgba(245, 158, 11, 0.12);
        }

        /* Laser Window Glow & Beam Animation when 3/3 Active */
        @keyframes laserSpark {
            0%, 100% { opacity: 0.75; filter: drop-shadow(0 0 6px #4ade80); }
            50% { opacity: 1; filter: drop-shadow(0 0 14px #22c55e); }
        }
        @keyframes beamSweep {
            0% { transform: translateX(-18px); }
            50% { transform: translateX(18px); }
            100% { transform: translateX(-18px); }
        }
        .machine-active-laser .laser-window-glow {
            animation: laserSpark 1.6s infinite ease-in-out;
        }
        .machine-active-laser .laser-head-beam {
            animation: beamSweep 1.8s infinite ease-in-out;
            opacity: 1 !important;
        }

        /* Bending Machine Active Glow */
        @keyframes pressPulse {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(5px); }
        }
        .machine-active-kfoof .press-ram-moving {
            animation: pressPulse 2.2s infinite ease-in-out;
        }

        /* Smooth Fade In */
        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-up {
            animation: fadeUp 0.35s ease-out forwards;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #090D16; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 999px; }
        ::-webkit-scrollbar-thumb:hover { background: #E11D48; }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-rose-600 selection:text-white">

    <!-- Toast Notifications Container -->
    <div id="toast-container" class="fixed bottom-5 left-5 z-50 flex flex-col gap-2.5 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- ========================================================= -->
    <!-- TOP HEADER: שמדר טכנולוגיות בע"מ                          -->
    <!-- ========================================================= -->
    <header class="sticky top-0 z-40 glass-card border-b border-slate-800/90">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-4">
            
            <!-- Brand Identity: Custom Embroidered Red/White Shamdar Logo -->
            <div class="flex items-center gap-3.5">
                <!-- Embroidered Shamdar Logo SVG -->
                <div class="relative flex items-center gap-3 bg-slate-950/90 px-3.5 py-2 rounded-2xl border border-rose-500/30 shadow-lg shadow-rose-950/30">
                    <svg class="w-11 h-11 shrink-0" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <!-- Outer Stitched Red Ring -->
                        <circle cx="50" cy="50" r="44" stroke="#E11D48" stroke-width="7" stroke-linecap="round"/>
                        <circle cx="50" cy="50" r="44" stroke="#FDA4AF" stroke-width="1" stroke-dasharray="3 3" opacity="0.5"/>
                        <!-- Inner Geometric Industrial Profile (Matching Photo 3) -->
                        <path d="M22 54 C22 33, 78 33, 78 54 L78 64 L58 64 L58 51 L43 51 L43 60 L22 60 Z" fill="#E11D48"/>
                        <path d="M27 56 L39 56 L39 46 L62 46 L62 59 L73 59" stroke="#090D16" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                    <div class="leading-none text-right" dir="rtl">
                        <div class="hebrew-font text-2xl sm:text-3xl font-black tracking-tight text-[#E11D48]" style="text-shadow: 0 2px 10px rgba(225,29,72,0.35);">
                            שמדר
                        </div>
                        <div class="hebrew-font text-[11px] sm:text-xs font-extrabold text-white tracking-wider mt-0.5">
                            טכנולוגיות בע"מ
                        </div>
                    </div>
                </div>

                <!-- Arabic Subtitle & Status -->
                <div class="hidden md:block border-r border-slate-800 pr-3.5">
                    <h1 class="text-sm sm:text-base font-black text-white flex items-center gap-2">
                        <span>نظام إدارة الورديات وتوزيع العمال</span>
                        <span class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span>
                            مباشر
                        </span>
                    </h1>
                    <p class="text-xs text-slate-400 mt-0.5">
                        شمدار تكنولوجيات • خطوط إنتاج الليزر والكفوف
                    </p>
                </div>
            </div>

            <!-- Controls: Shift Selector, Clock & WhatsApp Report -->
            <div class="flex flex-wrap items-center gap-2.5">
                
                <!-- Shift Selector -->
                <div class="flex items-center bg-slate-900/90 border border-slate-700/80 rounded-xl p-1 text-xs font-bold">
                    <button onclick="setShift('صباحية')" id="shift-صباحية" class="shift-btn px-2.5 py-1.5 rounded-lg bg-rose-600 text-white transition-all">صباحية</button>
                    <button onclick="setShift('مسائية')" id="shift-مسائية" class="shift-btn px-2.5 py-1.5 rounded-lg text-slate-400 hover:text-white transition-all">مسائية</button>
                    <button onclick="setShift('ليلية')" id="shift-ليلية" class="shift-btn px-2.5 py-1.5 rounded-lg text-slate-400 hover:text-white transition-all">ليلية</button>
                </div>

                <!-- Live Digital Clock -->
                <div class="hidden sm:flex items-center gap-2 px-3 py-2 rounded-xl bg-slate-900/90 border border-slate-800 text-xs font-mono font-bold text-cyan-300" dir="ltr">
                    <i class="fa-regular fa-clock text-slate-400"></i>
                    <span id="live-clock">--:--:--</span>
                </div>

                <!-- WhatsApp Shift Report Button -->
                <button onclick="openReportModal()"
                        class="flex items-center gap-2 px-3.5 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-green-600 hover:from-emerald-400 hover:to-green-500 text-slate-950 font-black text-xs sm:text-sm shadow-lg shadow-emerald-500/20 transition-all cursor-pointer">
                    <i class="fa-brands fa-whatsapp text-base"></i>
                    <span>تقرير الوردية</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- MAIN CONTENT CONTAINER                                    -->
    <!-- ========================================================= -->
    <main class="max-w-7xl mx-auto w-full px-4 py-6 flex-1">

        <!-- DEPARTMENT SWITCHER (מחלקות) -->
        <section class="mb-7">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                <h2 class="text-sm font-bold text-slate-400 flex items-center gap-2">
                    <i class="fa-solid fa-industry text-rose-500"></i>
                    <span>اختر المحلكاه (<span class="hebrew-font text-slate-200">בחירת מחלקה</span>)</span>
                </h2>

                <!-- Quick Action Buttons -->
                <div class="flex items-center gap-2">
                    <button onclick="autoAssignCurrentDept()"
                            class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-500/40 text-cyan-300 text-xs font-extrabold transition-all cursor-pointer">
                        <i class="fa-solid fa-wand-magic-sparkles"></i>
                        <span>توزيع تلقائي ذكي</span>
                    </button>
                    <button onclick="resetCurrentDept()"
                            class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/40 text-rose-300 text-xs font-extrabold transition-all cursor-pointer">
                        <i class="fa-solid fa-rotate-right"></i>
                        <span>إعادة ضبط</span>
                    </button>
                </div>
            </div>

            <!-- Two Department Tabs -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <!-- TAB 1: מחלקת לייזר -->
                <button id="tab-laser" onclick="switchDepartment('laser')"
                        class="text-right p-4 sm:p-5 rounded-2xl transition-all duration-300 border-2 border-cyan-400 bg-gradient-to-br from-cyan-950/60 via-slate-900/90 to-slate-950 shadow-lg shadow-cyan-500/15 cursor-pointer">
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-3.5">
                            <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-cyan-500/20 border border-cyan-400/40 flex items-center justify-center text-cyan-300 text-xl sm:text-2xl">
                                <i class="fa-solid fa-crosshairs"></i>
                            </div>
                            <div>
                                <div class="flex flex-wrap items-center gap-2">
                                    <span class="hebrew-font text-xl sm:text-2xl font-black text-white">מחלקת לייזר</span>
                                    <span class="px-2.5 py-0.5 rounded-lg bg-cyan-500/20 text-cyan-300 text-xs font-bold border border-cyan-400/30">
                                        محلكاه الليزر
                                    </span>
                                </div>
                                <p class="text-xs text-slate-400 mt-1">
                                    ماكينتين (<span class="hebrew-font font-bold text-slate-300">לייזר 1</span> & <span class="hebrew-font font-bold text-slate-300">לייזר 2</span>) • 3 عمال لكل ماكينة
                                </p>
                            </div>
                        </div>
                        <div class="text-left shrink-0">
                            <div id="badge-count-laser" class="text-lg sm:text-xl font-black text-cyan-400 font-mono">0 / 6</div>
                            <span class="text-[11px] text-slate-400">عمال</span>
                        </div>
                    </div>
                </button>

                <!-- TAB 2: מחלקת כיפוף (الكفوف) -->
                <button id="tab-kfoof" onclick="switchDepartment('kfoof')"
                        class="text-right p-4 sm:p-5 rounded-2xl transition-all duration-300 border border-slate-800 bg-slate-900/60 hover:border-blue-500/50 cursor-pointer">
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-3.5">
                            <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-blue-500/15 border border-blue-500/30 flex items-center justify-center text-blue-400 text-xl sm:text-2xl">
                                <i class="fa-solid fa-layer-group"></i>
                            </div>
                            <div>
                                <div class="flex flex-wrap items-center gap-2">
                                    <span class="hebrew-font text-xl sm:text-2xl font-black text-white">מחלקת כיפוף</span>
                                    <span class="px-2.5 py-0.5 rounded-lg bg-blue-500/15 text-blue-300 text-xs font-bold border border-blue-500/30">
                                        محلكاه الكفوف
                                    </span>
                                </div>
                                <p class="text-xs text-slate-400 mt-1">
                                    ماكينة الثني CNC • طاقم 3 عمال مسجلين
                                </p>
                            </div>
                        </div>
                        <div class="text-left shrink-0">
                            <div id="badge-count-kfoof" class="text-lg sm:text-xl font-black text-blue-400 font-mono">0 / 3</div>
                            <span class="text-[11px] text-slate-400">عمال</span>
                        </div>
                    </div>
                </button>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- VIEW 1: מחלקת לייזר (LASER DEPARTMENT)                    -->
        <!-- ========================================================= -->
        <div id="view-laser" class="animate-fade-up space-y-6">
            
            <!-- Two Laser Machines Side-by-Side -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                
                <!-- MACHINE 1: לייזר 1 -->
                <div id="card-laser1" class="glass-card rounded-3xl p-5 sm:p-6 border border-cyan-500/30 transition-all duration-300">
                    <!-- Machine Top Title & Capacity -->
                    <div class="flex items-center justify-between pb-4 border-b border-slate-800/80">
                        <div class="flex items-center gap-3">
                            <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-cyan-500 to-blue-700 flex items-center justify-center text-white font-black text-lg shadow-lg shadow-cyan-500/25">
                                01
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                    <h3 class="hebrew-font text-2xl font-black text-white">לייזר 1</h3>
                                    <span class="text-xs font-bold text-cyan-300 bg-cyan-950/90 px-2.5 py-0.5 rounded-md border border-cyan-500/30">ليزر واحد</span>
                                </div>
                                <p id="status-laser1" class="text-xs text-amber-400 mt-0.5 flex items-center gap-1.5 font-semibold">
                                    <i class="fa-solid fa-clock"></i> بانتظار اكتمال الطاقم (3 عمال)
                                </p>
                            </div>
                        </div>
                        <div id="cap-laser1" class="px-3.5 py-1.5 rounded-xl bg-slate-900 border border-slate-700 font-mono font-black text-sm text-cyan-300">
                            0 / 3
                        </div>
                    </div>

                    <!-- Realistic Han's Laser G6020HF SVG Illustration -->
                    <div class="my-4 bg-slate-950/70 rounded-2xl p-3 border border-slate-800/80 flex items-center justify-center">
                        <svg id="svg-laser1" class="w-full max-w-md h-44" viewBox="0 0 460 190" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Floor Shadow -->
                            <ellipse cx="230" cy="176" rx="205" ry="8" fill="#020617" opacity="0.85"/>
                            <!-- Machine Leveling Feet -->
                            <rect x="42" y="165" width="10" height="9" fill="#334155"/>
                            <rect x="155" y="165" width="10" height="9" fill="#334155"/>
                            <rect x="285" y="165" width="10" height="9" fill="#334155"/>
                            <rect x="395" y="165" width="10" height="9" fill="#334155"/>
                            
                            <!-- Status Tower Light on Top (Turns Bright Green when 3/3) -->
                            <rect x="196" y="14" width="6" height="14" fill="#64748B"/>
                            <rect id="tower-laser1" x="194" y="4" width="10" height="11" rx="2" fill="#F59E0B"/>

                            <!-- Rear Shuttle Table Extension (Right Side) -->
                            <polygon points="390,122 448,128 448,154 390,158" fill="#1E3A8A"/>
                            <polygon points="390,122 448,128 438,132 390,127" fill="#64748B"/>

                            <!-- Main White Upper Canopy -->
                            <path d="M26 42 L195 26 L402 48 L402 68 L195 52 L26 64 Z" fill="#F8FAFC"/>
                            <!-- Main Deep Blue Body -->
                            <path d="M26 64 L195 52 L402 68 L402 162 L195 166 L26 160 Z" fill="#1D4ED8"/>
                            <!-- Darker Blue Shading on Side -->
                            <path d="M195 52 L402 68 L402 162 L195 166 Z" fill="#1E3A8A"/>

                            <!-- Side White Panel & Model G6020HF -->
                            <polygon points="242,66 392,76 392,118 242,114" fill="#F1F5F9"/>
                            <polygon points="204,63 238,65 238,114 204,113" fill="#0F172A"/>
                            <text x="207" y="77" fill="#E2E8F0" font-size="7" font-weight="bold" font-family="monospace">G6020HF</text>
                            <!-- Side Green Window -->
                            <polygon class="laser-window-glow" points="210,84 232,85 232,106 210,105" fill="#4D7C0F" stroke="#84CC16" stroke-width="1"/>
                            <text x="285" y="99" fill="#1E40AF" font-size="10" font-weight="900" font-family="sans-serif" letter-spacing="0.5">HAN'S LASER</text>

                            <!-- Front Cabin Black Frame -->
                            <polygon points="64,59 178,53 178,136 64,138" fill="#0F172A"/>
                            <!-- Front Left Green Laser Viewing Window -->
                            <polygon class="laser-window-glow" points="72,72 116,70 116,128 72,129" fill="#4D7C0F" stroke="#65A30D" stroke-width="1.5"/>
                            <!-- Front Right Green Laser Viewing Window -->
                            <polygon class="laser-window-glow" points="126,69 170,67 170,127 126,128" fill="#4D7C0F" stroke="#65A30D" stroke-width="1.5"/>
                            
                            <!-- Animated Laser Cutting Beam Inside Windows (Visible when 3/3) -->
                            <g class="laser-head-beam" opacity="0">
                                <line x1="94" y1="73" x2="94" y2="126" stroke="#A3E635" stroke-width="2.5"/>
                                <circle cx="94" cy="118" r="4" fill="#FEF08A"/>
                                <line x1="148" y1="70" x2="148" y2="125" stroke="#A3E635" stroke-width="2.5"/>
                                <circle cx="148" cy="116" r="4" fill="#FEF08A"/>
                            </g>

                            <!-- Door Handles -->
                            <rect x="118" y="75" width="2.5" height="46" rx="1" fill="#CBD5E1"/>
                            <rect x="122" y="75" width="2.5" height="46" rx="1" fill="#CBD5E1"/>

                            <!-- Front White Lower Doors -->
                            <polygon points="64,138 178,136 178,163 64,161" fill="#E2E8F0"/>
                            <line x1="121" y1="137" x2="121" y2="162" stroke="#94A3B8" stroke-width="1.5"/>

                            <!-- Front Left Brand & LED Strip -->
                            <text x="31" y="76" fill="#93C5FD" font-size="6.5" font-weight="bold" font-family="sans-serif">HAN'S LASER</text>
                            <line x1="44" y1="86" x2="44" y2="144" stroke="#38BDF8" stroke-width="2.5" stroke-linecap="round"/>

                            <!-- CNC Control Console Arm & Screen -->
                            <rect x="172" y="112" width="16" height="8" rx="2" fill="#94A3B8"/>
                            <rect x="148" y="88" width="34" height="24" rx="3" fill="#1E293B" stroke="#CBD5E1" stroke-width="2"/>
                            <rect x="151" y="91" width="28" height="17" fill="#0284C7"/>
                            <!-- Control Buttons Panel -->
                            <rect x="146" y="114" width="36" height="9" rx="2" fill="#E2E8F0"/>
                            <circle cx="152" cy="118.5" r="2" fill="#EF4444"/>
                            <circle cx="158" cy="118.5" r="2" fill="#22C55E"/>
                            <rect x="164" y="117" width="12" height="3" rx="1" fill="#475569"/>
                        </svg>
                    </div>

                    <!-- 3 Worker Slots for לייזר 1 -->
                    <div id="slots-laser1" class="space-y-2.5">
                        <!-- Rendered by JS -->
                    </div>
                </div>

                <!-- MACHINE 2: לייזר 2 -->
                <div id="card-laser2" class="glass-card rounded-3xl p-5 sm:p-6 border border-cyan-500/30 transition-all duration-300">
                    <!-- Machine Top Title & Capacity -->
                    <div class="flex items-center justify-between pb-4 border-b border-slate-800/80">
                        <div class="flex items-center gap-3">
                            <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-blue-500 to-indigo-700 flex items-center justify-center text-white font-black text-lg shadow-lg shadow-blue-500/25">
                                02
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                    <h3 class="hebrew-font text-2xl font-black text-white">לייזר 2</h3>
                                    <span class="text-xs font-bold text-blue-300 bg-blue-950/90 px-2.5 py-0.5 rounded-md border border-blue-500/30">ليزر اثنين</span>
                                </div>
                                <p id="status-laser2" class="text-xs text-amber-400 mt-0.5 flex items-center gap-1.5 font-semibold">
                                    <i class="fa-solid fa-clock"></i> بانتظار اكتمال الطاقم (3 عمال)
                                </p>
                            </div>
                        </div>
                        <div id="cap-laser2" class="px-3.5 py-1.5 rounded-xl bg-slate-900 border border-slate-700 font-mono font-black text-sm text-blue-300">
                            0 / 3
                        </div>
                    </div>

                    <!-- Realistic Han's Laser G6020HF SVG Illustration -->
                    <div class="my-4 bg-slate-950/70 rounded-2xl p-3 border border-slate-800/80 flex items-center justify-center">
                        <svg id="svg-laser2" class="w-full max-w-md h-44" viewBox="0 0 460 190" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Floor Shadow -->
                            <ellipse cx="230" cy="176" rx="205" ry="8" fill="#020617" opacity="0.85"/>
                            <!-- Machine Leveling Feet -->
                            <rect x="42" y="165" width="10" height="9" fill="#334155"/>
                            <rect x="155" y="165" width="10" height="9" fill="#334155"/>
                            <rect x="285" y="165" width="10" height="9" fill="#334155"/>
                            <rect x="395" y="165" width="10" height="9" fill="#334155"/>
                            
                            <!-- Status Tower Light on Top -->
                            <rect x="196" y="14" width="6" height="14" fill="#64748B"/>
                            <rect id="tower-laser2" x="194" y="4" width="10" height="11" rx="2" fill="#F59E0B"/>

                            <!-- Rear Shuttle Table Extension -->
                            <polygon points="390,122 448,128 448,154 390,158" fill="#1E3A8A"/>
                            <polygon points="390,122 448,128 438,132 390,127" fill="#64748B"/>

                            <!-- Main White Upper Canopy -->
                            <path d="M26 42 L195 26 L402 48 L402 68 L195 52 L26 64 Z" fill="#F8FAFC"/>
                            <!-- Main Deep Blue Body -->
                            <path d="M26 64 L195 52 L402 68 L402 162 L195 166 L26 160 Z" fill="#1D4ED8"/>
                            <!-- Darker Blue Shading on Side -->
                            <path d="M195 52 L402 68 L402 162 L195 166 Z" fill="#1E3A8A"/>

                            <!-- Side White Panel & Model G6020HF -->
                            <polygon points="242,66 392,76 392,118 242,114" fill="#F1F5F9"/>
                            <polygon points="204,63 238,65 238,114 204,113" fill="#0F172A"/>
                            <text x="207" y="77" fill="#E2E8F0" font-size="7" font-weight="bold" font-family="monospace">G6020HF</text>
                            <!-- Side Green Window -->
                            <polygon class="laser-window-glow" points="210,84 232,85 232,106 210,105" fill="#4D7C0F" stroke="#84CC16" stroke-width="1"/>
                            <text x="285" y="99" fill="#1E40AF" font-size="10" font-weight="900" font-family="sans-serif" letter-spacing="0.5">HAN'S LASER</text>

                            <!-- Front Cabin Black Frame -->
                            <polygon points="64,59 178,53 178,136 64,138" fill="#0F172A"/>
                            <!-- Front Left Green Laser Viewing Window -->
                            <polygon class="laser-window-glow" points="72,72 116,70 116,128 72,129" fill="#4D7C0F" stroke="#65A30D" stroke-width="1.5"/>
                            <!-- Front Right Green Laser Viewing Window -->
                            <polygon class="laser-window-glow" points="126,69 170,67 170,127 126,128" fill="#4D7C0F" stroke="#65A30D" stroke-width="1.5"/>
                            
                            <!-- Animated Laser Cutting Beam Inside Windows -->
                            <g class="laser-head-beam" opacity="0">
                                <line x1="94" y1="73" x2="94" y2="126" stroke="#A3E635" stroke-width="2.5"/>
                                <circle cx="94" cy="118" r="4" fill="#FEF08A"/>
                                <line x1="148" y1="70" x2="148" y2="125" stroke="#A3E635" stroke-width="2.5"/>
                                <circle cx="148" cy="116" r="4" fill="#FEF08A"/>
                            </g>

                            <!-- Door Handles -->
                            <rect x="118" y="75" width="2.5" height="46" rx="1" fill="#CBD5E1"/>
                            <rect x="122" y="75" width="2.5" height="46" rx="1" fill="#CBD5E1"/>

                            <!-- Front White Lower Doors -->
                            <polygon points="64,138 178,136 178,163 64,161" fill="#E2E8F0"/>
                            <line x1="121" y1="137" x2="121" y2="162" stroke="#94A3B8" stroke-width="1.5"/>

                            <!-- Front Left Brand & LED Strip -->
                            <text x="31" y="76" fill="#93C5FD" font-size="6.5" font-weight="bold" font-family="sans-serif">HAN'S LASER</text>
                            <line x1="44" y1="86" x2="44" y2="144" stroke="#38BDF8" stroke-width="2.5" stroke-linecap="round"/>

                            <!-- CNC Control Console Arm & Screen -->
                            <rect x="172" y="112" width="16" height="8" rx="2" fill="#94A3B8"/>
                            <rect x="148" y="88" width="34" height="24" rx="3" fill="#1E293B" stroke="#CBD5E1" stroke-width="2"/>
                            <rect x="151" y="91" width="28" height="17" fill="#0284C7"/>
                            <!-- Control Buttons Panel -->
                            <rect x="146" y="114" width="36" height="9" rx="2" fill="#E2E8F0"/>
                            <circle cx="152" cy="118.5" r="2" fill="#EF4444"/>
                            <circle cx="158" cy="118.5" r="2" fill="#22C55E"/>
                            <rect x="164" y="117" width="12" height="3" rx="1" fill="#475569"/>
                        </svg>
                    </div>

                    <!-- 3 Worker Slots for לייזר 2 -->
                    <div id="slots-laser2" class="space-y-2.5">
                        <!-- Rendered by JS -->
                    </div>
                </div>
            </div>

            <!-- Laser Department Worker Pool (6 Workers) -->
            <div class="glass-card rounded-3xl p-5 sm:p-6 border border-slate-800">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-5">
                    <div>
                        <h3 class="text-lg font-black text-white flex items-center gap-2">
                            <i class="fa-solid fa-users-gear text-cyan-400"></i>
                            <span>طاقم عمال <span class="hebrew-font text-cyan-400">מחלקת לייזר</span> (6 عمال)</span>
                        </h3>
                        <p class="text-xs text-slate-400 mt-0.5">
                            اضغط على <span class="hebrew-font font-bold text-cyan-300">לייזר 1</span> أو <span class="hebrew-font font-bold text-blue-300">לייזר 2</span> لتعيين العامل (الحد الأقصى 3 عمال فقط لكل ماكينة)
                        </p>
                    </div>
                    <span id="laser-unassigned-pill" class="px-3.5 py-1.5 rounded-full bg-slate-900 text-xs font-bold text-slate-300 border border-slate-700">
                        متاح للتوزيع: 6
                    </span>
                </div>

                <!-- 6 Worker Cards -->
                <div id="pool-laser" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                    <!-- Rendered by JS -->
                </div>
            </div>
        </div>

        <!-- ========================================================= -->
        <!-- VIEW 2: מחלקת כיפוף (KFOOF / BENDING DEPARTMENT)          -->
        <!-- ========================================================= -->
        <div id="view-kfoof" class="hidden animate-fade-up space-y-6">
            
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                
                <!-- Left/Right: CNC Press Brake Machine Card (7 Cols) -->
                <div id="card-kfoof-machine" class="lg:col-span-7 glass-card rounded-3xl p-5 sm:p-6 border border-blue-500/30 transition-all duration-300">
                    <div class="flex items-center justify-between pb-4 border-b border-slate-800/80">
                        <div class="flex items-center gap-3.5">
                            <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-blue-500 to-sky-600 flex items-center justify-center text-white font-black text-xl shadow-lg shadow-blue-500/25">
                                <i class="fa-solid fa-compress"></i>
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                    <h3 class="hebrew-font text-2xl font-black text-white">מכונת כיפוף CNC</h3>
                                    <span class="text-xs font-bold text-blue-300 bg-blue-950/90 px-2.5 py-0.5 rounded-md border border-blue-500/30">ماكينة الكفوف</span>
                                </div>
                                <p id="status-kfoof" class="text-xs text-amber-400 mt-0.5 flex items-center gap-1.5 font-semibold">
                                    <i class="fa-solid fa-clock"></i> بانتظار تعيين طاقم الكفوف
                                </p>
                            </div>
                        </div>
                        <div id="cap-kfoof" class="px-3.5 py-1.5 rounded-xl bg-slate-900 border border-slate-700 font-mono font-black text-sm text-blue-300">
                            0 / 3
                        </div>
                    </div>

                    <!-- Realistic CNC Press Brake (ماكينة الكفوف) SVG Illustration Matching Photo 2 -->
                    <div class="my-5 bg-slate-950/75 rounded-2xl p-4 border border-slate-800/80 flex items-center justify-center">
                        <svg id="svg-kfoof" class="w-full max-w-lg h-56" viewBox="0 0 500 230" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Floor Shadow -->
                            <ellipse cx="250" cy="216" rx="220" ry="9" fill="#020617" opacity="0.85"/>
                            
                            <!-- Left Perforated White Safety Side Door (Matching Photo 2) -->
                            <rect x="44" y="88" width="42" height="114" rx="2" fill="#E2E8F0" stroke="#94A3B8" stroke-width="1.5"/>
                            <!-- Perforation Dots Pattern -->
                            <g fill="#64748B">
                                <circle cx="54" cy="100" r="2"/><circle cx="65" cy="100" r="2"/><circle cx="76" cy="100" r="2"/>
                                <circle cx="54" cy="112" r="2"/><circle cx="65" cy="112" r="2"/><circle cx="76" cy="112" r="2"/>
                                <circle cx="54" cy="124" r="2"/><circle cx="65" cy="124" r="2"/><circle cx="76" cy="124" r="2"/>
                                <circle cx="54" cy="136" r="2"/><circle cx="65" cy="136" r="2"/><circle cx="76" cy="136" r="2"/>
                                <circle cx="54" cy="148" r="2"/><circle cx="65" cy="148" r="2"/><circle cx="76" cy="148" r="2"/>
                                <circle cx="54" cy="160" r="2"/><circle cx="65" cy="160" r="2"/><circle cx="76" cy="160" r="2"/>
                                <circle cx="54" cy="172" r="2"/><circle cx="65" cy="172" r="2"/><circle cx="76" cy="172" r="2"/>
                                <circle cx="54" cy="184" r="2"/><circle cx="65" cy="184" r="2"/><circle cx="76" cy="184" r="2"/>
                            </g>

                            <!-- Right Safety Door & Blue Window -->
                            <rect x="404" y="88" width="34" height="114" rx="2" fill="#E2E8F0" stroke="#94A3B8" stroke-width="1.5"/>
                            <rect x="412" y="98" width="16" height="65" rx="2" fill="#1D4ED8"/>

                            <!-- CNC Control Arm on Far Right -->
                            <path d="M404 42 L462 42 L462 66" stroke="#CBD5E1" stroke-width="5" stroke-linecap="round"/>
                            <rect x="438" y="64" width="46" height="36" rx="3" fill="#F8FAFC" stroke="#94A3B8" stroke-width="2"/>
                            <rect x="443" y="69" width="36" height="21" fill="#0EA5E9"/>
                            <circle cx="472" cy="94" r="2.5" fill="#EF4444"/>

                            <!-- Main Machine Frame: Upper White Header & Side Columns -->
                            <rect x="86" y="18" width="318" height="192" rx="4" fill="#F8FAFC"/>
                            <!-- Left & Right Hydraulic Cylinder Housings -->
                            <rect x="86" y="18" width="56" height="78" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1.5"/>
                            <rect x="348" y="18" width="56" height="78" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1.5"/>

                            <!-- Signature Blue Upper Ram Panel (Moves slightly when staffed) -->
                            <g class="press-ram-moving">
                                <rect x="142" y="54" width="206" height="58" fill="#1D70B8"/>
                                <rect x="86" y="96" width="318" height="18" fill="#1D70B8"/>
                                <!-- Yellow Safety Strip -->
                                <rect x="86" y="114" width="318" height="4" fill="#EAB308"/>
                                <!-- Row of Black Clamping Dies / Fingers (الكفوف) -->
                                <g fill="#0F172A">
                                    <rect x="92" y="118" width="18" height="15" rx="1"/>
                                    <rect x="115" y="118" width="18" height="15" rx="1"/>
                                    <rect x="138" y="118" width="18" height="15" rx="1"/>
                                    <rect x="161" y="118" width="18" height="15" rx="1"/>
                                    <rect x="184" y="118" width="18" height="15" rx="1"/>
                                    <rect x="207" y="118" width="18" height="15" rx="1"/>
                                    <rect x="230" y="118" width="18" height="15" rx="1"/>
                                    <rect x="253" y="118" width="18" height="15" rx="1"/>
                                    <rect x="276" y="118" width="18" height="15" rx="1"/>
                                    <rect x="299" y="118" width="18" height="15" rx="1"/>
                                    <rect x="322" y="118" width="18" height="15" rx="1"/>
                                    <rect x="345" y="118" width="18" height="15" rx="1"/>
                                    <rect x="368" y="118" width="18" height="15" rx="1"/>
                                </g>
                                <!-- Red Clamping Levers on Fingers -->
                                <g fill="#EF4444">
                                    <rect x="98" y="123" width="6" height="3"/><rect x="121" y="123" width="6" height="3"/>
                                    <rect x="144" y="123" width="6" height="3"/><rect x="167" y="123" width="6" height="3"/>
                                    <rect x="190" y="123" width="6" height="3"/><rect x="213" y="123" width="6" height="3"/>
                                    <rect x="236" y="123" width="6" height="3"/><rect x="259" y="123" width="6" height="3"/>
                                    <rect x="282" y="123" width="6" height="3"/><rect x="305" y="123" width="6" height="3"/>
                                    <rect x="328" y="123" width="6" height="3"/><rect x="351" y="123" width="6" height="3"/>
                                    <rect x="374" y="123" width="6" height="3"/>
                                </g>
                            </g>

                            <!-- Steel Bending Bed & Linear Guide Rails -->
                            <rect x="86" y="136" width="318" height="12" fill="#94A3B8"/>
                            <rect x="86" y="148" width="318" height="8" fill="#475569"/>
                            <!-- Front Support Brackets -->
                            <rect x="108" y="146" width="12" height="14" rx="2" fill="#0F172A"/>
                            <rect x="370" y="146" width="12" height="14" rx="2" fill="#0F172A"/>
                            <!-- Lower White Base with Guide Rails -->
                            <rect x="86" y="156" width="318" height="54" fill="#F1F5F9"/>
                            <line x1="86" y1="168" x2="404" y2="168" stroke="#334155" stroke-width="2.5"/>
                            <line x1="86" y1="178" x2="404" y2="178" stroke="#64748B" stroke-width="2"/>
                            <!-- Green Linear Bearing Blocks -->
                            <rect x="188" y="165" width="14" height="6" rx="1" fill="#16A34A"/>
                            <rect x="218" y="165" width="14" height="6" rx="1" fill="#16A34A"/>
                            <!-- Base Anchors -->
                            <rect x="96" y="204" width="16" height="8" fill="#1E293B"/>
                            <rect x="378" y="204" width="16" height="8" fill="#1E293B"/>
                        </svg>
                    </div>

                    <!-- 3 Slots on Kfoof Machine -->
                    <div id="slots-kfoof" class="space-y-2.5">
                        <!-- Rendered by JS -->
                    </div>
                </div>

                <!-- Kfoof Registered Crew Pool (5 Cols) -->
                <div class="lg:col-span-5 glass-card rounded-3xl p-5 sm:p-6 border border-slate-800 flex flex-col justify-between">
                    <div>
                        <div class="pb-4 border-b border-slate-800/80 mb-5">
                            <h3 class="text-lg font-black text-white flex items-center gap-2">
                                <i class="fa-solid fa-user-shield text-blue-400"></i>
                                <span>طاقم <span class="hebrew-font text-blue-400">מחלקת כיפוף</span> (الكفوف)</span>
                            </h3>
                            <p class="text-xs text-slate-400 mt-1">
                                العمال المسجلون في قسم الكفوف — اضغط لتعيينهم على الماكينة
                            </p>
                        </div>

                        <!-- 3 Kfoof Workers -->
                        <div id="pool-kfoof" class="space-y-3.5">
                            <!-- Rendered by JS -->
                        </div>
                    </div>

                    <!-- Department Note Box -->
                    <div class="mt-6 p-4 rounded-2xl bg-blue-950/30 border border-blue-500/20 text-xs text-slate-300 leading-relaxed">
                        <div class="font-bold text-blue-300 mb-1 flex items-center gap-1.5">
                            <i class="fa-solid fa-circle-info"></i>
                            <span>ملاحظة التشغيل — שמדר טכנולוגיות</span>
                        </div>
                        يتم إشراف القسم بواسطة <strong class="text-amber-400">المنهيل شبابو</strong> بالتنسيق مع الفنيين <strong class="text-white">حجاب</strong> و <strong class="text-white">جواد</strong> لتجهيز قوالب الثني حسب أمر العمل.
                    </div>
                </div>

            </div>
        </div>

    </main>

    <!-- ========================================================= -->
    <!-- WHATSAPP SHIFT REPORT MODAL                               -->
    <!-- ========================================================= -->
    <div id="report-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
        <div class="glass-card rounded-3xl max-w-lg w-full p-6 border border-slate-700 shadow-2xl animate-fade-up">
            <div class="flex items-center justify-between pb-4 border-b border-slate-800">
                <div class="flex items-center gap-2.5">
                    <div class="w-10 h-10 rounded-xl bg-emerald-500/20 border border-emerald-500/40 flex items-center justify-center text-emerald-400 text-xl">
                        <i class="fa-brands fa-whatsapp"></i>
                    </div>
                    <div>
                        <h3 class="text-lg font-black text-white">تقرير توزيع الوردية</h3>
                        <p class="text-xs text-slate-400 hebrew-font">שמדר טכנולוגיות בע"מ</p>
                    </div>
                </div>
                <button onclick="closeReportModal()" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white flex items-center justify-center cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Formatted Report Text Area -->
            <div class="my-4">
                <textarea id="report-textarea" readonly rows="11"
                    class="w-full rounded-2xl bg-slate-950/90 border border-slate-800 p-4 text-xs sm:text-sm text-slate-200 font-cairo leading-relaxed focus:outline-none resize-none"></textarea>
            </div>

            <div class="flex items-center gap-3">
                <button onclick="copyWhatsAppReport()"
                        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-green-600 hover:from-emerald-400 hover:to-green-500 text-slate-950 font-black text-sm shadow-lg shadow-emerald-500/25 transition-all cursor-pointer">
                    <i class="fa-regular fa-copy"></i>
                    <span>نسخ التقرير للواتساب</span>
                </button>
                <button onclick="closeReportModal()"
                        class="px-5 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold text-sm transition-all cursor-pointer">
                    إغلاق
                </button>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- FOOTER                                                    -->
    <!-- ========================================================= -->
    <footer class="border-t border-slate-800/70 bg-slate-950/60 py-4 px-4 mt-8">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
            <div class="flex items-center gap-2">
                <span class="hebrew-font font-bold text-rose-500">שמדר טכנולוגיות בע"מ</span>
                <span>•</span>
                <span>نظام توزيع العمال والماكينات الذكي</span>
            </div>
            <div>
                <span class="hebrew-font text-slate-400">מחלקת לייזר (לייזר 1 / לייזר 2) & מחלקת כיפוף</span>
            </div>
        </div>
    </footer>

    <!-- ========================================================= -->
    <!-- JAVASCRIPT LOGIC                                          -->
    <!-- ========================================================= -->
    <script>
        // 1. STATE & DATA DEFINITIONS
        let activeDept = 'laser';
        let currentShift = 'صباحية';

        const laserWorkers = [
            { id: 'amjad', name: 'أمجد', role: 'المسؤول', isLeader: true },
            { id: 'amir', name: 'أمير', role: 'مشغل ليزر', isLeader: false },
            { id: 'abed', name: 'عبد', role: 'مشغل ليزر', isLeader: false },
            { id: 'nimer', name: 'نمر', role: 'مشغل ليزر', isLeader: false },
            { id: 'hamoudi', name: 'حمودي', role: 'مشغل ليزر', isLeader: false },
            { id: 'jay', name: 'چاي', role: 'مشغل ليزر', isLeader: false }
        ];

        const kfoofWorkers = [
            { id: 'shababo', name: 'المنهيل شبابو', role: 'المسؤول / המנהל', isLeader: true },
            { id: 'hijab', name: 'حجاب', role: 'فني ثني وكفوف', isLeader: false },
            { id: 'jawad', name: 'جواد', role: 'فني ثني وكفوف', isLeader: false }
        ];

        // Assignments State
        const assignments = {
            laser1: [], // Max 3 IDs
            laser2: [], // Max 3 IDs
            kfoof: []   // Max 3 IDs
        };

        // 2. LIVE DIGITAL CLOCK
        function updateClock() {
            const now = new Date();
            const timeStr = now.toLocaleTimeString('en-GB', { hour12: false });
            const clockEl = document.getElementById('live-clock');
            if (clockEl) clockEl.textContent = timeStr;
        }
        setInterval(updateClock, 1000);
        updateClock();

        // 3. SHIFT SELECTOR
        function setShift(shiftName) {
            currentShift = shiftName;
            document.querySelectorAll('.shift-btn').forEach(btn => {
                btn.classList.remove('bg-rose-600', 'text-white');
                btn.classList.add('text-slate-400');
            });
            const activeBtn = document.getElementById(`shift-${shiftName}`);
            if (activeBtn) {
                activeBtn.classList.remove('text-slate-400');
                activeBtn.classList.add('bg-rose-600', 'text-white');
            }
            showToast(`تم تفعيل الوردية ال${shiftName}`, 'info');
        }

        // 4. DEPARTMENT TAB SWITCHING
        function switchDepartment(dept) {
            activeDept = dept;
            const tabLaser = document.getElementById('tab-laser');
            const tabKfoof = document.getElementById('tab-kfoof');
            const viewLaser = document.getElementById('view-laser');
            const viewKfoof = document.getElementById('view-kfoof');

            if (dept === 'laser') {
                tabLaser.className = "text-right p-4 sm:p-5 rounded-2xl transition-all duration-300 border-2 border-cyan-400 bg-gradient-to-br from-cyan-950/60 via-slate-900/90 to-slate-950 shadow-lg shadow-cyan-500/15 cursor-pointer";
                tabKfoof.className = "text-right p-4 sm:p-5 rounded-2xl transition-all duration-300 border border-slate-800 bg-slate-900/60 hover:border-blue-500/50 cursor-pointer";
                viewLaser.classList.remove('hidden');
                viewKfoof.classList.add('hidden');
            } else {
                tabKfoof.className = "text-right p-4 sm:p-5 rounded-2xl transition-all duration-300 border-2 border-blue-400 bg-gradient-to-br from-blue-950/60 via-slate-900/90 to-slate-950 shadow-lg shadow-blue-500/15 cursor-pointer";
                tabLaser.className = "text-right p-4 sm:p-5 rounded-2xl transition-all duration-300 border border-slate-800 bg-slate-900/60 hover:border-cyan-500/50 cursor-pointer";
                viewKfoof.classList.remove('hidden');
                viewLaser.classList.add('hidden');
            }
        }

        // 5. ASSIGN & REMOVE WORKERS (WITH STRICT 3-WORKER CAP)
        function assignLaserWorker(workerId, targetMachine) {
            // Remove from both laser machines first if already assigned
            assignments.laser1 = assignments.laser1.filter(id => id !== workerId);
            assignments.laser2 = assignments.laser2.filter(id => id !== workerId);

            // Check strict max 3 limit
            if (assignments[targetMachine].length >= 3) {
                showToast('⚠️ الحد الأقصى 3 عمال فقط لكل ماكينة ليزر!', 'warning');
                return;
            }

            assignments[targetMachine].push(workerId);
            const worker = laserWorkers.find(w => w.id === workerId);
            const machineLabel = targetMachine === 'laser1' ? 'לייזר 1' : 'לייזר 2';
            showToast(`تم تعيين ${worker.name} على ${machineLabel}`, 'success');

            if (assignments[targetMachine].length === 3) {
                triggerMiniConfetti();
            }
            renderAll();
        }

        function removeLaserWorker(workerId, machineKey) {
            assignments[machineKey] = assignments[machineKey].filter(id => id !== workerId);
            renderAll();
        }

        function toggleKfoofWorker(workerId) {
            if (assignments.kfoof.includes(workerId)) {
                assignments.kfoof = assignments.kfoof.filter(id => id !== workerId);
            } else {
                if (assignments.kfoof.length >= 3) {
                    showToast('⚠️ الحد الأقصى 3 عمال في قسم الكفوف!', 'warning');
                    return;
                }
                assignments.kfoof.push(workerId);
                const worker = kfoofWorkers.find(w => w.id === workerId);
                showToast(`تم تعيين ${worker.name} في מחלקת כיפוף`, 'success');
                if (assignments.kfoof.length === 3) {
                    triggerMiniConfetti();
                }
            }
            renderAll();
        }

        // 6. SMART AUTO-ASSIGN & RESET
        function autoAssignCurrentDept() {
            if (activeDept === 'laser') {
                // Shuffle workers for fun variety while keeping 3 & 3
                const shuffled = [...laserWorkers].sort(() => Math.random() - 0.5);
                assignments.laser1 = shuffled.slice(0, 3).map(w => w.id);
                assignments.laser2 = shuffled.slice(3, 6).map(w => w.id);
                showToast('✨ تم توزيع الـ 6 عمال تلقائياً (3 على לייזר 1 و 3 على לייזר 2)', 'success');
                triggerMiniConfetti();
            } else {
                assignments.kfoof = kfoofWorkers.map(w => w.id);
                showToast('✨ تم تعيين كامل طاقم الكفوف بنجاح', 'success');
                triggerMiniConfetti();
            }
            renderAll();
        }

        function resetCurrentDept() {
            if (activeDept === 'laser') {
                assignments.laser1 = [];
                assignments.laser2 = [];
                showToast('تم تفريغ ماكينات الليزر', 'info');
            } else {
                assignments.kfoof = [];
                showToast('تم تفريغ ماكينة الكفوف', 'info');
            }
            renderAll();
        }

        // 7. RENDER UI FUNCTIONS
        function renderAll() {
            renderLaserDepartment();
            renderKfoofDepartment();
            updateCounters();
        }

        function updateCounters() {
            const totalLaser = assignments.laser1.length + assignments.laser2.length;
            document.getElementById('badge-count-laser').textContent = `${totalLaser} / 6`;
            document.getElementById('laser-unassigned-pill').textContent = `متاح للتوزيع: ${6 - totalLaser}`;
            document.getElementById('badge-count-kfoof').textContent = `${assignments.kfoof.length} / 3`;
        }

        function renderLaserDepartment() {
            ['laser1', 'laser2'].forEach(machineKey => {
                const list = assignments[machineKey];
                const isFull = list.length === 3;
                const card = document.getElementById(`card-${machineKey}`);
                const statusEl = document.getElementById(`status-${machineKey}`);
                const capEl = document.getElementById(`cap-${machineKey}`);
                const towerEl = document.getElementById(`tower-${machineKey}`);
                const slotsEl = document.getElementById(`slots-${machineKey}`);

                capEl.textContent = `${list.length} / 3`;

                if (isFull) {
                    card.classList.add('machine-active-laser', 'border-emerald-400/70', 'shadow-lg', 'shadow-emerald-500/10');
                    card.classList.remove('border-cyan-500/30');
                    statusEl.innerHTML = `<i class="fa-solid fa-circle-check text-emerald-400"></i> <span class="text-emerald-400">الماكينة جاهزة وتعمل بكامل الطاقم (3/3)</span>`;
                    capEl.className = "px-3.5 py-1.5 rounded-xl bg-emerald-500/20 border border-emerald-400/50 font-mono font-black text-sm text-emerald-300";
                    if (towerEl) towerEl.setAttribute('fill', '#22C55E');
                } else {
                    card.classList.remove('machine-active-laser', 'border-emerald-400/70', 'shadow-lg', 'shadow-emerald-500/10');
                    card.classList.add('border-cyan-500/30');
                    statusEl.innerHTML = `<i class="fa-solid fa-clock"></i> بانتظار اكتمال الطاقم (متبقي ${3 - list.length})`;
                    capEl.className = "px-3.5 py-1.5 rounded-xl bg-slate-900 border border-slate-700 font-mono font-black text-sm text-cyan-300";
                    if (towerEl) towerEl.setAttribute('fill', '#F59E0B');
                }

                // Render 3 Slots
                let slotsHTML = '';
                for (let i = 0; i < 3; i++) {
                    const workerId = list[i];
                    if (workerId) {
                        const w = laserWorkers.find(item => item.id === workerId);
                        slotsHTML += `
                            <div class="flex items-center justify-between px-4 py-2.5 rounded-2xl ${w.isLeader ? 'vip-card' : 'bg-slate-900/90 border border-slate-700/80'} transition-all">
                                <div class="flex items-center gap-3">
                                    <span class="w-7 h-7 rounded-xl ${w.isLeader ? 'bg-amber-500 text-slate-950' : 'bg-cyan-500/20 text-cyan-300'} font-black text-xs flex items-center justify-center">
                                        ${w.isLeader ? '<i class="fa-solid fa-crown"></i>' : (i + 1)}
                                    </span>
                                    <div>
                                        <div class="text-sm font-black text-white flex items-center gap-2">
                                            <span>${w.name}</span>
                                            ${w.isLeader ? '<span class="text-[10px] px-2 py-0.5 rounded-md bg-amber-500/20 text-amber-300 border border-amber-500/40">المسؤول</span>' : ''}
                                        </div>
                                    </div>
                                </div>
                                <button onclick="removeLaserWorker('${w.id}', '${machineKey}')" title="إزالة من الماكينة"
                                        class="w-7 h-7 rounded-lg bg-rose-500/15 hover:bg-rose-500 text-rose-400 hover:text-white flex items-center justify-center transition-colors cursor-pointer">
                                    <i class="fa-solid fa-xmark text-xs"></i>
                                </button>
                            </div>
                        `;
                    } else {
                        slotsHTML += `
                            <div class="flex items-center justify-between px-4 py-2.5 rounded-2xl border border-dashed border-slate-700/80 bg-slate-950/40 text-slate-500 text-xs">
                                <div class="flex items-center gap-2.5">
                                    <span class="w-7 h-7 rounded-xl bg-slate-900 border border-slate-800 flex items-center justify-center font-mono text-[11px]">0${i + 1}</span>
                                    <span>مكان شاغر — اختر عاملاً من القائمة بالأسفل</span>
                                </div>
                                <i class="fa-solid fa-user-plus text-slate-600"></i>
                            </div>
                        `;
                    }
                }
                slotsEl.innerHTML = slotsHTML;
            });

            // Render 6 Workers Pool
            const poolEl = document.getElementById('pool-laser');
            poolEl.innerHTML = laserWorkers.map(w => {
                const inL1 = assignments.laser1.includes(w.id);
                const inL2 = assignments.laser2.includes(w.id);
                const isAssigned = inL1 || inL2;

                return `
                    <div class="p-4 rounded-2xl transition-all ${w.isLeader ? 'vip-card' : 'bg-slate-900/80 border border-slate-800'} ${isAssigned ? 'ring-1 ring-emerald-500/40' : ''}">
                        <div class="flex items-center justify-between mb-3">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 rounded-xl ${w.isLeader ? 'bg-gradient-to-br from-amber-400 to-amber-600 text-slate-950' : 'bg-slate-800 text-cyan-300 border border-slate-700'} flex items-center justify-center font-black text-base">
                                    ${w.isLeader ? '<i class="fa-solid fa-crown"></i>' : w.name.charAt(0)}
                                </div>
                                <div>
                                    <div class="font-black text-white text-sm sm:text-base flex items-center gap-1.5">
                                        <span>${w.name}</span>
                                    </div>
                                    <div class="text-[11px] ${w.isLeader ? 'text-amber-300 font-bold' : 'text-slate-400'}">
                                        ${w.role}
                                    </div>
                                </div>
                            </div>
                            ${isAssigned ? `
                                <span class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 hebrew-font">
                                    ${inL1 ? 'לייזר 1' : 'לייזר 2'}
                                </span>
                            ` : `
                                <span class="px-2 py-0.5 rounded-lg text-[10px] font-semibold bg-slate-800 text-slate-400">غير موزع</span>
                            `}
                        </div>

                        <!-- Machine Assignment Buttons -->
                        <div class="grid grid-cols-2 gap-2 pt-2 border-t border-slate-800/80">
                            <button onclick="assignLaserWorker('${w.id}', 'laser1')"
                                    class="py-2 px-3 rounded-xl font-heebo font-extrabold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer
                                    ${inL1 ? 'bg-cyan-500 text-slate-950 shadow-md shadow-cyan-500/25' : 'bg-slate-800/90 hover:bg-cyan-500/20 text-cyan-300 border border-cyan-500/30'}">
                                <i class="fa-solid fa-crosshairs text-[10px]"></i>
                                <span>לייזר 1</span>
                            </button>
                            <button onclick="assignLaserWorker('${w.id}', 'laser2')"
                                    class="py-2 px-3 rounded-xl font-heebo font-extrabold text-xs transition-all flex items-center justify-center gap-1.5 cursor-pointer
                                    ${inL2 ? 'bg-blue-500 text-white shadow-md shadow-blue-500/25' : 'bg-slate-800/90 hover:bg-blue-500/20 text-blue-300 border border-blue-500/30'}">
                                <i class="fa-solid fa-crosshairs text-[10px]"></i>
                                <span>לייזר 2</span>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function renderKfoofDepartment() {
            const list = assignments.kfoof;
            const isFull = list.length === 3;
            const card = document.getElementById('card-kfoof-machine');
            const statusEl = document.getElementById('status-kfoof');
            const capEl = document.getElementById('cap-kfoof');
            const slotsEl = document.getElementById('slots-kfoof');

            capEl.textContent = `${list.length} / 3`;

            if (list.length > 0) {
                card.classList.add('machine-active-kfoof');
            } else {
                card.classList.remove('machine-active-kfoof');
            }

            if (isFull) {
                card.classList.add('border-emerald-400/70', 'shadow-lg', 'shadow-emerald-500/10');
                card.classList.remove('border-blue-500/30');
                statusEl.innerHTML = `<i class="fa-solid fa-circle-check text-emerald-400"></i> <span class="text-emerald-400">ماكينة الكفوف جاهزة بكامل الطاقم (3/3)</span>`;
                capEl.className = "px-3.5 py-1.5 rounded-xl bg-emerald-500/20 border border-emerald-400/50 font-mono font-black text-sm text-emerald-300";
            } else {
                card.classList.remove('border-emerald-400/70', 'shadow-lg', 'shadow-emerald-500/10');
                card.classList.add('border-blue-500/30');
                statusEl.innerHTML = `<i class="fa-solid fa-clock"></i> معين حالياً ${list.length} من 3 عمال`;
                capEl.className = "px-3.5 py-1.5 rounded-xl bg-slate-900 border border-slate-700 font-mono font-black text-sm text-blue-300";
            }

            // Render 3 Slots on Kfoof Machine
            let slotsHTML = '';
            for (let i = 0; i < 3; i++) {
                const workerId = list[i];
                if (workerId) {
                    const w = kfoofWorkers.find(item => item.id === workerId);
                    slotsHTML += `
                        <div class="flex items-center justify-between px-4 py-2.5 rounded-2xl ${w.isLeader ? 'vip-card' : 'bg-slate-900/90 border border-slate-700/80'}">
                            <div class="flex items-center gap-3">
                                <span class="w-7 h-7 rounded-xl ${w.isLeader ? 'bg-amber-500 text-slate-950' : 'bg-blue-500/20 text-blue-300'} font-black text-xs flex items-center justify-center">
                                    ${w.isLeader ? '<i class="fa-solid fa-crown"></i>' : (i + 1)}
                                </span>
                                <div>
                                    <div class="text-sm font-black text-white flex items-center gap-2">
                                        <span>${w.name}</span>
                                        ${w.isLeader ? '<span class="text-[10px] px-2 py-0.5 rounded-md bg-amber-500/20 text-amber-300 border border-amber-500/40">المسؤول</span>' : ''}
                                    </div>
                                </div>
                            </div>
                            <button onclick="toggleKfoofWorker('${w.id}')" title="إزالة من الماكينة"
                                    class="w-7 h-7 rounded-lg bg-rose-500/15 hover:bg-rose-500 text-rose-400 hover:text-white flex items-center justify-center transition-colors cursor-pointer">
                                <i class="fa-solid fa-xmark text-xs"></i>
                            </button>
                        </div>
                    `;
                } else {
                    slotsHTML += `
                        <div class="flex items-center justify-between px-4 py-2.5 rounded-2xl border border-dashed border-slate-700/80 bg-slate-950/40 text-slate-500 text-xs">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-xl bg-slate-900 border border-slate-800 flex items-center justify-center font-mono text-[11px]">0${i + 1}</span>
                                <span>مكان شاغر على ماكينة الكفوف</span>
                            </div>
                            <i class="fa-solid fa-user-plus text-slate-600"></i>
                        </div>
                    `;
                }
            }
            slotsEl.innerHTML = slotsHTML;

            // Render Kfoof Pool
            const poolEl = document.getElementById('pool-kfoof');
            poolEl.innerHTML = kfoofWorkers.map(w => {
                const isAssigned = list.includes(w.id);
                return `
                    <div onclick="toggleKfoofWorker('${w.id}')"
                         class="p-4 rounded-2xl transition-all cursor-pointer flex items-center justify-between
                         ${w.isLeader ? 'vip-card' : 'bg-slate-900/85 border border-slate-800 hover:border-blue-500/40'}
                         ${isAssigned ? 'ring-2 ring-emerald-400/60' : ''}">
                        <div class="flex items-center gap-3.5">
                            <div class="w-11 h-11 rounded-xl ${w.isLeader ? 'bg-gradient-to-br from-amber-400 to-amber-600 text-slate-950' : 'bg-blue-500/20 text-blue-300 border border-blue-500/30'} flex items-center justify-center font-black text-base">
                                ${w.isLeader ? '<i class="fa-solid fa-crown"></i>' : w.name.charAt(0)}
                            </div>
                            <div>
                                <div class="font-black text-white text-base">${w.name}</div>
                                <div class="text-xs ${w.isLeader ? 'text-amber-300 font-bold' : 'text-slate-400'}">${w.role}</div>
                            </div>
                        </div>
                        <div>
                            ${isAssigned ? `
                                <span class="px-3 py-1.5 rounded-xl bg-emerald-500 text-slate-950 font-black text-xs flex items-center gap-1.5">
                                    <i class="fa-solid fa-check"></i> معيّن
                                </span>
                            ` : `
                                <span class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-blue-600 text-slate-300 hover:text-white font-bold text-xs transition-colors">
                                    + تعيين
                                </span>
                            `}
                        </div>
                    </div>
                `;
            }).join('');
        }

        // 8. WHATSAPP REPORT MODAL & CLIPBOARD COPY
        function generateReportText() {
            const today = new Date().toLocaleDateString('ar-EG', { weekday: 'long', year: 'numeric', month: 'numeric', day: 'numeric' });
            const getNames = (ids, source) => {
                if (!ids.length) return '• لا يوجد عمال معينين بعد';
                return ids.map((id, idx) => {
                    const w = source.find(item => item.id === id);
                    return `  ${idx + 1}. ${w.name}${w.isLeader ? ' 👑 (المسؤول)' : ''}`;
                }).join('\n');
            };

            return `🏭 *שמדר טכנולוגיות בע"מ — شمدار تكنولوجيات*
📋 *تقرير توزيع العمال على المحلكوت*
📅 التاريخ: ${today}
⏰ الوردية: *${currentShift}*
━━━━━━━━━━━━━━━━━━━━
🔹 *מחלקת לייזר (قسم الليزر):*

⚡ *לייזר 1 (${assignments.laser1.length}/3):*
${getNames(assignments.laser1, laserWorkers)}

⚡ *לייזר 2 (${assignments.laser2.length}/3):*
${getNames(assignments.laser2, laserWorkers)}

━━━━━━━━━━━━━━━━━━━━
🔸 *מחלקת כיפוף (قسم الكفوف - ${assignments.kfoof.length}/3):*
${getNames(assignments.kfoof, kfoofWorkers)}
━━━━━━━━━━━━━━━━━━━━
✅ تم الإصدار عبر نظام إدارة المحلكوت`;
        }

        function openReportModal() {
            const modal = document.getElementById('report-modal');
            const textarea = document.getElementById('report-textarea');
            textarea.value = generateReportText();
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeReportModal() {
            const modal = document.getElementById('report-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function copyWhatsAppReport() {
            const textarea = document.getElementById('report-textarea');
            textarea.select();
            textarea.setSelectionRange(0, 99999);
            try {
                document.execCommand('copy');
                showToast('✅ تم نسخ تقرير الوردية! جاهز للصق في الواتساب', 'success');
                closeReportModal();
            } catch (err) {
                showToast('حدث خطأ أثناء النسخ، يرجى النسخ يدوياً', 'warning');
            }
        }

        // 9. TOAST & CONFETTI HELPERS
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            let styles = 'bg-slate-900 border-slate-700 text-white';
            let icon = '<i class="fa-solid fa-circle-info text-cyan-400"></i>';
            if (type === 'success') {
                styles = 'bg-emerald-950/95 border-emerald-500/50 text-emerald-100';
                icon = '<i class="fa-solid fa-circle-check text-emerald-400"></i>';
            } else if (type === 'warning') {
                styles = 'bg-amber-950/95 border-amber-500/60 text-amber-100';
                icon = '<i class="fa-solid fa-triangle-exclamation text-amber-400"></i>';
            }

            toast.className = `pointer-events-auto flex items-center gap-3 px-4 py-3 rounded-2xl border shadow-xl backdrop-blur-md text-xs sm:text-sm font-bold animate-fade-up ${styles}`;
            toast.innerHTML = `${icon}<span>${message}</span>`;
            container.appendChild(toast);

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(8px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function triggerMiniConfetti() {
            if (typeof confetti === 'function') {
                confetti({
                    particleCount: 45,
                    spread: 60,
                    origin: { y: 0.7 }
                });
            }
        }

        // Initialize App
        renderAll();
    </script>
</body>
</html>