[index.html.html](https://github.com/user-attachments/files/36747070/index.html.html)
# hoopsprospect.tw<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HoopsProspect 50 | 美國高中與 NCAA 強權新星數據庫</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts: Inter 與 JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: '#09090b',
                        surface: '#121215',
                        surfaceHover: '#1a1a1f',
                        borderSubtle: '#27272a',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #09090b;
            color: #fafafa;
            -webkit-font-smoothing: antialiased;
        }
        .tabular-nums {
            font-variant-numeric: tabular-nums;
        }
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #09090b;
        }
        ::-webkit-scrollbar-thumb {
            background: #27272a;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #3f3f46;
        }
        @keyframes modalIn {
            from { opacity: 0; transform: scale(0.97) translateY(8px); }
            to { opacity: 1; transform: scale(1) translateY(0); }
        }
        .modal-animate {
            animation: modalIn 0.18s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-amber-500/30 selection:text-white">

    <!-- 頂部固定導覽列 -->
    <header class="sticky top-0 z-30 bg-obsidian/90 backdrop-blur-md border-b border-borderSubtle">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 space-y-4">
            <!-- 品牌標題 + 搜尋 -->
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-amber-500 to-orange-600 flex items-center justify-center shadow-lg shadow-amber-500/20">
                        <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M12 2a10 10 0 100 20 10 10 0 000-20zm0 0v20m-10-10h20M4.93 4.93l14.14 14.14M19.07 4.93L4.93 19.07"/>
                        </svg>
                    </div>
                    <div>
                        <h1 class="text-lg font-bold tracking-tight text-white flex items-center gap-2">
                            HoopsProspect 50
                            <span class="text-[11px] font-mono font-medium px-2 py-0.5 rounded bg-amber-500/15 text-amber-400 border border-amber-500/30">2026-27</span>
                        </h1>
                        <p class="text-xs text-zinc-400">美國高中 2027/2028 屆新星與 NCAA 強權聯盟球探數據庫</p>
                    </div>
                </div>

                <!-- 搜尋框與匯出按鈕 -->
                <div class="flex flex-wrap items-center gap-2.5">
                    <div class="relative flex-1 sm:flex-initial min-w-[220px]">
                        <svg class="w-4 h-4 text-zinc-500 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
                        </svg>
                        <input id="searchInput" type="text" placeholder="搜尋球員姓名或學校..."
                            class="w-full pl-9 pr-3 py-2 text-sm bg-surface border border-borderSubtle rounded-lg text-white placeholder-zinc-500 focus:outline-none focus:border-amber-500/70 transition-colors">
                    </div>

                    <button id="exportJsonBtn" class="inline-flex items-center gap-1.5 px-3.5 py-2 text-xs font-medium rounded-lg bg-surface hover:bg-surfaceHover border border-borderSubtle hover:border-amber-500/50 text-zinc-200 transition-colors">
                        <svg class="w-3.5 h-3.5 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M7 10l5 5m0 0l5-5m-5 5V4"/>
                        </svg>
                        匯出 players.json
                    </button>
                </div>
            </div>

            <!-- 導覽頁籤 + 檢視模式切換 -->
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 pt-1">
                <nav class="flex flex-wrap p-1 rounded-lg bg-surface border border-borderSubtle w-fit gap-0.5" aria-label="球員分類">
                    <button data-tab="ALL" class="tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors bg-zinc-800 text-white shadow-sm">全部 (50)</button>
                    <button data-tab="2027" class="tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors text-zinc-400 hover:text-amber-400">高中 2027 屆 (16)</button>
                    <button data-tab="2028" class="tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors text-zinc-400 hover:text-emerald-400">高中 2028 屆 (14)</button>
                    <button data-tab="NCAA" class="tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors text-zinc-400 hover:text-sky-400">NCAA 強權聯盟 (20)</button>
                </nav>

                <div class="flex flex-wrap items-center gap-3">
                    <!-- 位置篩選膠囊按鈕 -->
                    <div class="inline-flex p-1 rounded-lg bg-surface border border-borderSubtle gap-0.5" id="posPills">
                        <button data-pos="ALL" class="pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors bg-zinc-800 text-white">全部</button>
                        <button data-pos="PG" class="pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors text-zinc-400 hover:text-white">PG</button>
                        <button data-pos="SG" class="pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors text-zinc-400 hover:text-white">SG</button>
                        <button data-pos="SF" class="pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors text-zinc-400 hover:text-white">SF</button>
                        <button data-pos="PF" class="pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors text-zinc-400 hover:text-white">PF</button>
                        <button data-pos="C" class="pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors text-zinc-400 hover:text-white">C</button>
                    </div>

                    <!-- 檢視模式切換 -->
                    <div class="inline-flex p-1 rounded-lg bg-surface border border-borderSubtle">
                        <button id="viewGroupedBtn" class="px-3 py-1 text-xs font-medium rounded transition-colors bg-amber-500/15 text-amber-400 border border-amber-500/30">依分組檢視</button>
                        <button id="viewUnifiedBtn" class="px-3 py-1 text-xs font-medium rounded transition-colors text-zinc-400 hover:text-white border border-transparent">全排行榜檢視</button>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- 主內容區 -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

        <!-- 頂部 KPI 摘要列 -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
            <div class="bg-surface border border-borderSubtle rounded-xl p-4">
                <div class="text-xs text-zinc-400">收錄球員總數</div>
                <div class="mt-1 flex items-baseline gap-2">
                    <span class="text-2xl font-mono font-bold text-white tabular-nums">50</span>
                    <span class="text-[11px] text-zinc-500">位焦點新星</span>
                </div>
            </div>
            <div class="bg-surface border border-borderSubtle rounded-xl p-4">
                <div class="text-xs text-amber-400/90">美國高中生 (HS)</div>
                <div class="mt-1 flex items-baseline gap-2">
                    <span class="text-2xl font-mono font-bold text-amber-400 tabular-nums">30</span>
                    <span class="text-[11px] text-zinc-500">2027屆 16 / 2028屆 14</span>
                </div>
            </div>
            <div class="bg-surface border border-borderSubtle rounded-xl p-4">
                <div class="text-xs text-sky-400/90">NCAA 強權聯盟</div>
                <div class="mt-1 flex items-baseline gap-2">
                    <span class="text-2xl font-mono font-bold text-sky-400 tabular-nums">20</span>
                    <span class="text-[11px] text-zinc-500">5 大聯盟 32 強常客</span>
                </div>
            </div>
            <div class="bg-surface border border-borderSubtle rounded-xl p-4">
                <div class="text-xs text-zinc-400">資料最後更新</div>
                <div class="mt-1 flex items-baseline gap-2">
                    <span class="text-lg font-mono font-semibold text-zinc-200 tabular-nums">2026-12-23</span>
                </div>
            </div>
        </section>

        <!-- 檢視狀態提示 -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div class="flex items-center gap-3">
                <h2 id="viewTitle" class="text-base font-semibold text-white">依梯次與聯盟分組總覽</h2>
                <span id="resultCount" class="text-xs font-mono px-2.5 py-0.5 rounded-full bg-surface border border-borderSubtle text-zinc-400">顯示 50 位球員</span>
            </div>
            <p class="text-xs text-zinc-500">點擊表頭可排序 (PPG / RPG / APG / FG% / 3P% / TS% / USG%)；點擊任一球員查看球探檔案與雷達圖</p>
        </div>

        <!-- 動態表格容器 -->
        <div id="tablesContainer" class="space-y-8"></div>

        <!-- 查無資料狀態 -->
        <div id="emptyState" class="hidden py-16 text-center bg-surface border border-borderSubtle rounded-xl">
            <p class="text-zinc-400 text-sm">找不到符合篩選條件的球員，請試著調整搜尋關鍵字或篩選器。</p>
            <button id="resetFiltersBtn" class="mt-3 px-4 py-1.5 text-xs font-medium rounded-lg bg-surfaceHover border border-borderSubtle text-zinc-200 hover:border-amber-500 hover:text-white transition-colors">
                重設所有篩選
            </button>
        </div>
    </main>

    <!-- 頁尾 -->
    <footer class="border-t border-borderSubtle/70 mt-auto">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-zinc-500">
            <p>© 2026 HoopsProspect 50 — 極簡籃球新星數據庫</p>
            <p>可使用右上角「匯出 players.json」搭配 GitHub Pages 進行後續擴充與排程更新</p>
        </div>
    </footer>

    <!-- 球員詳細檔案彈窗 (Modal) -->
    <div id="playerModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-black/80 backdrop-blur-sm" role="dialog" aria-modal="true">
        <div class="relative w-full max-w-4xl max-h-[90vh] overflow-y-auto bg-surface border border-borderSubtle rounded-2xl shadow-2xl modal-animate">
            <button id="closeModalBtn" class="sticky top-4 float-right mr-4 z-10 w-8 h-8 rounded-full bg-obsidian/90 border border-borderSubtle flex items-center justify-center text-zinc-400 hover:text-white hover:border-zinc-500 transition-colors" aria-label="關閉視窗">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
            <div id="modalContent" class="p-6 sm:p-8"></div>
        </div>
    </div>

    <script>
        // 分組顯示順序與專屬配色
        const groupConfig = [
            { key: "2027 屆高中生", badge: "bg-amber-500/15 text-amber-400 border-amber-500/30", accent: "#f59e0b", fill: "rgba(245, 158, 11, 0.20)" },
            { key: "2028 屆高中生", badge: "bg-emerald-500/15 text-emerald-400 border-emerald-500/30", accent: "#10b981", fill: "rgba(16, 185, 129, 0.20)" },
            { key: "SEC", badge: "bg-sky-500/15 text-sky-400 border-sky-500/30", accent: "#38bdf8", fill: "rgba(56, 189, 248, 0.20)" },
            { key: "ACC", badge: "bg-sky-500/15 text-sky-400 border-sky-500/30", accent: "#38bdf8", fill: "rgba(56, 189, 248, 0.20)" },
            { key: "Big 12", badge: "bg-sky-500/15 text-sky-400 border-sky-500/30", accent: "#38bdf8", fill: "rgba(56, 189, 248, 0.20)" },
            { key: "Big Ten", badge: "bg-sky-500/15 text-sky-400 border-sky-500/30", accent: "#38bdf8", fill: "rgba(56, 189, 248, 0.20)" },
            { key: "Big East", badge: "bg-sky-500/15 text-sky-400 border-sky-500/30", accent: "#38bdf8", fill: "rgba(56, 189, 248, 0.20)" }
        ];

        // 精選 50 位球員資料庫（30 位美國高中生 + 20 位 NCAA 強權明星）
        const playersData = [
            // ================= 2027 屆高中生 (16 位) =================
            { id: 1, rank: 1, name: "Beckham Black", school: "Southeastern Prep", level: "HS", group: "2027 屆高中生", position: "PG", height: "6'3\"", ppg: 20.4, rpg: 4.8, apg: 7.2, spg: 1.9, bpg: 0.4, fgPct: 48.6, threePct: 38.1, ftPct: 84.5, tsPct: 60.8, efgPct: 55.2, usgPct: 26.4, astTo: 2.8, ratings: { scoring: 87, playmaking: 95, defense: 83, rebounding: 72, athleticism: 88 }, scoutingNotes: { strengths: "全美 2027 屆最成熟的場上指揮官，擋拆閱讀能力與傳球創造力皆屬頂級，急停跳投穩定度極高。", weaknesses: "對抗強度仍在累積中，面對高大側翼換防時需要更俐落的擺脫節奏。" } },
            { id: 2, rank: 2, name: "CJ Rosser", school: "Southeastern Prep", level: "HS", group: "2027 屆高中生", position: "PF", height: "6'10\"", ppg: 22.1, rpg: 9.5, apg: 2.7, spg: 1.2, bpg: 2.3, fgPct: 55.2, threePct: 36.8, ftPct: 79.0, tsPct: 63.4, efgPct: 59.8, usgPct: 25.1, astTo: 1.5, ratings: { scoring: 91, playmaking: 74, defense: 89, rebounding: 90, athleticism: 92 }, scoutingNotes: { strengths: "兼備機動性、護框威脅與外線拉開空間能力的現代型延伸四號，攻防上限極高。", weaknesses: "下肢核心力量仍需增強，低位面對重型中鋒的頂防穩定度可再提升。" } },
            { id: 3, rank: 3, name: "DeMarcus Henry", school: "Compass Prep", level: "HS", group: "2027 屆高中生", position: "SF", height: "6'7\"", ppg: 19.2, rpg: 7.4, apg: 3.5, spg: 1.6, bpg: 0.9, fgPct: 49.8, threePct: 36.2, ftPct: 78.4, tsPct: 59.1, efgPct: 54.5, usgPct: 24.3, astTo: 1.7, ratings: { scoring: 86, playmaking: 78, defense: 88, rebounding: 82, athleticism: 94 }, scoutingNotes: { strengths: "標準 NBA 側翼尺寸與驚人運動能力，轉換快攻與防守多個位置的換防彈性極為突出。", weaknesses: "運球後急停中距離與外線出手動作一致性仍在精進中。" } },
            { id: 4, rank: 4, name: "Cayden Daughtry", school: "Calvary Christian Academy", level: "HS", group: "2027 屆高中生", position: "PG", height: "6'0\"", ppg: 23.0, rpg: 3.9, apg: 6.1, spg: 2.1, bpg: 0.2, fgPct: 47.0, threePct: 40.5, ftPct: 88.2, tsPct: 61.9, efgPct: 56.8, usgPct: 28.0, astTo: 2.3, ratings: { scoring: 92, playmaking: 87, defense: 78, rebounding: 65, athleticism: 85 }, scoutingNotes: { strengths: "極具爆炸力的小型得分控衛，擁有超遠三分射程與閃電般的變向過人第一步。", weaknesses: "受限於身高條件，防守端面對高大後衛單打時容易被針對。" } },
            { id: 5, rank: 5, name: "AJ Williams", school: "Eagle's Landing Christian", level: "HS", group: "2027 屆高中生", position: "SF", height: "6'7\"", ppg: 20.5, rpg: 8.0, apg: 2.8, spg: 1.4, bpg: 1.1, fgPct: 52.4, threePct: 34.4, ftPct: 76.5, tsPct: 59.4, efgPct: 55.9, usgPct: 25.2, astTo: 1.5, ratings: { scoring: 88, playmaking: 73, defense: 87, rebounding: 85, athleticism: 93 }, scoutingNotes: { strengths: "體型強悍且爆發力驚人的鋒線重砲，切入對抗後的籃下終結能力在同級生中極具宰制力。", weaknesses: "弱邊策應與三分線外急停跳投的穩定性尚待開發。" } },
            { id: 6, rank: 6, name: "Adan Diggs", school: "Millennium", level: "HS", group: "2027 屆高中生", position: "SG", height: "6'4\"", ppg: 19.6, rpg: 5.2, apg: 3.4, spg: 1.7, bpg: 0.5, fgPct: 49.0, threePct: 38.6, ftPct: 82.0, tsPct: 61.0, efgPct: 56.4, usgPct: 23.8, astTo: 1.8, ratings: { scoring: 87, playmaking: 79, defense: 85, rebounding: 74, athleticism: 88 }, scoutingNotes: { strengths: "攻防平衡的頂級雙能衛，無球跑動意識與外線投射流暢度皆屬高標。", weaknesses: "面對雙人包夾時的護球與左手終結細膩度仍可再強化。" } },
            { id: 7, rank: 7, name: "Lewis Uvwo", school: "Prolific Prep", level: "HS", group: "2027 屆高中生", position: "C", height: "6'11\"", ppg: 15.8, rpg: 10.6, apg: 1.8, spg: 0.7, bpg: 2.8, fgPct: 63.8, threePct: 22.0, ftPct: 68.5, tsPct: 65.1, efgPct: 64.2, usgPct: 20.6, astTo: 1.1, ratings: { scoring: 79, playmaking: 66, defense: 92, rebounding: 93, athleticism: 89 }, scoutingNotes: { strengths: "極具威嚇力的禁區守護神，協防蓋帽時機精準，擋拆順下接球暴扣效率極高。", weaknesses: "罰球穩定度與低位自主單打腳步仍在養成階段。" } },
            { id: 8, rank: 8, name: "Nasir Anderson", school: "Prolific Prep", level: "HS", group: "2027 屆高中生", position: "PG", height: "6'3\"", ppg: 17.9, rpg: 4.5, apg: 6.4, spg: 1.8, bpg: 0.3, fgPct: 46.8, threePct: 36.5, ftPct: 81.4, tsPct: 57.6, efgPct: 52.8, usgPct: 24.7, astTo: 2.4, ratings: { scoring: 83, playmaking: 90, defense: 84, rebounding: 70, athleticism: 89 }, scoutingNotes: { strengths: "速度與節奏兼具的後場發動機，推進轉換進攻具極高破壞力且防守壓迫性強。", weaknesses: "外線急停選擇偶爾過於勉強，失誤控制可以更細膩。" } },
            { id: 9, rank: 9, name: "Kaleb Glenn Jr.", school: "Montverde Academy", level: "HS", group: "2027 屆高中生", position: "SF", height: "6'7\"", ppg: 18.4, rpg: 6.9, apg: 3.1, spg: 1.5, bpg: 0.8, fgPct: 51.0, threePct: 37.2, ftPct: 80.2, tsPct: 60.5, efgPct: 56.1, usgPct: 22.9, astTo: 1.7, ratings: { scoring: 85, playmaking: 76, defense: 86, rebounding: 80, athleticism: 87 }, scoutingNotes: { strengths: "球風成熟的強權體系側翼，攻防轉換與定點三分出手都極具可靠性。", weaknesses: "第一步爆發力不算頂尖，單打較依賴掩護與節奏變化。" } },
            { id: 10, rank: 10, name: "Darius Foster", school: "Oak Hill Academy", level: "HS", group: "2027 屆高中生", position: "SG", height: "6'5\"", ppg: 21.1, rpg: 4.7, apg: 2.9, spg: 1.3, bpg: 0.4, fgPct: 47.4, threePct: 39.2, ftPct: 85.0, tsPct: 60.9, efgPct: 56.5, usgPct: 25.8, astTo: 1.6, ratings: { scoring: 89, playmaking: 75, defense: 80, rebounding: 72, athleticism: 86 }, scoutingNotes: { strengths: "高產能的外線得分手，繞掩護接球出手速度極快，關鍵時刻心理素質穩定。", weaknesses: "禁區對抗終結與防守端橫移專注度仍有進步空間。" } },
            { id: 11, rank: 11, name: "Malik Thornton", school: "IMG Academy", level: "HS", group: "2027 屆高中生", position: "PF", height: "6'9\"", ppg: 17.6, rpg: 8.8, apg: 2.2, spg: 1.0, bpg: 1.9, fgPct: 54.5, threePct: 33.5, ftPct: 74.0, tsPct: 60.2, efgPct: 57.6, usgPct: 22.1, astTo: 1.4, ratings: { scoring: 83, playmaking: 70, defense: 86, rebounding: 88, athleticism: 90 }, scoutingNotes: { strengths: "面框突破與二次進攻籃板衝搶能力出色，身材厚度已接近大學水準。", weaknesses: "三分線外投籃穩定度仍偏低，罰球命中率有待加強。" } },
            { id: 12, rank: 12, name: "Treyvon Brooks", school: "Link Academy", level: "HS", group: "2027 屆高中生", position: "PG", height: "6'2\"", ppg: 16.8, rpg: 4.1, apg: 5.9, spg: 2.0, bpg: 0.2, fgPct: 46.2, threePct: 37.8, ftPct: 83.6, tsPct: 58.3, efgPct: 53.7, usgPct: 23.4, astTo: 2.5, ratings: { scoring: 81, playmaking: 88, defense: 87, rebounding: 68, athleticism: 86 }, scoutingNotes: { strengths: "防守端撕咬能力極強的雙向控衛，助攻失誤比亮眼，擅長帶動團隊節奏。", weaknesses: "面對緊縮防線時的禁區拋投與終結手段略顯單一。" } },
            { id: 13, rank: 13, name: "Jalen Mercer", school: "Brewster Academy", level: "HS", group: "2027 屆高中生", position: "SF", height: "6'8\"", ppg: 16.2, rpg: 6.5, apg: 2.6, spg: 1.4, bpg: 1.0, fgPct: 48.5, threePct: 35.9, ftPct: 77.8, tsPct: 57.9, efgPct: 54.0, usgPct: 21.5, astTo: 1.6, ratings: { scoring: 81, playmaking: 74, defense: 87, rebounding: 79, athleticism: 89 }, scoutingNotes: { strengths: "臂展條件極佳的長手側翼，防守覆蓋面積大，具備優秀的弱邊協防判斷。", weaknesses: "持球自主創造投籃空間的能力仍屬發展階段。" } },
            { id: 14, rank: 14, name: "Camden Hayes", school: "Sierra Canyon", level: "HS", group: "2027 屆高中生", position: "SG", height: "6'5\"", ppg: 18.9, rpg: 4.3, apg: 3.6, spg: 1.2, bpg: 0.3, fgPct: 47.9, threePct: 38.0, ftPct: 84.1, tsPct: 59.8, efgPct: 55.2, usgPct: 24.0, astTo: 1.9, ratings: { scoring: 86, playmaking: 80, defense: 79, rebounding: 71, athleticism: 84 }, scoutingNotes: { strengths: "籃球智商極高的洛杉磯名校得分手，中距離急停與無球空切 timing 極佳。", weaknesses: "對抗性與頂尖側翼的絕對速度相比略遜一籌。" } },
            { id: 15, rank: 15, name: "Zaire Coleman", school: "Montverde Academy", level: "HS", group: "2027 屆高中生", position: "PF", height: "6'9\"", ppg: 14.9, rpg: 8.4, apg: 2.5, spg: 1.1, bpg: 1.7, fgPct: 55.8, threePct: 32.0, ftPct: 73.2, tsPct: 60.4, efgPct: 58.1, usgPct: 19.6, astTo: 1.5, ratings: { scoring: 78, playmaking: 72, defense: 87, rebounding: 87, athleticism: 88 }, scoutingNotes: { strengths: "極具紀律性的團隊型內線，擋拆掩護品質高且籃板卡位動作紮實。", weaknesses: "進攻端球權有限，外線投射信心仍在建立中。" } },
            { id: 16, rank: 16, name: "Devon Mitchell", school: "IMG Academy", level: "HS", group: "2027 屆高中生", position: "C", height: "7'0\"", ppg: 13.7, rpg: 9.2, apg: 1.4, spg: 0.6, bpg: 2.5, fgPct: 61.9, threePct: 20.0, ftPct: 66.8, tsPct: 63.0, efgPct: 62.2, usgPct: 18.8, astTo: 1.1, ratings: { scoring: 76, playmaking: 64, defense: 89, rebounding: 90, athleticism: 84 }, scoutingNotes: { strengths: "標準七呎護框長人，卡位厚度充足，在聯防與沈退體系中極具價值。", weaknesses: "換防外圍小後衛時橫移速度偏慢，低位腳步需持續打磨。" } },

            // ================= 2028 屆高中生 (14 位) =================
            { id: 17, rank: 1, name: "Yann Kamagate", school: "St. Francis", level: "HS", group: "2028 屆高中生", position: "C", height: "7'0\"", ppg: 16.9, rpg: 10.8, apg: 1.6, spg: 0.8, bpg: 3.1, fgPct: 64.5, threePct: 24.0, ftPct: 70.2, tsPct: 66.4, efgPct: 65.1, usgPct: 21.4, astTo: 1.1, ratings: { scoring: 81, playmaking: 65, defense: 94, rebounding: 94, athleticism: 93 }, scoutingNotes: { strengths: "2028 屆最受矚目的護框巨獸，驚人的臂展與連續起跳能力讓他在禁區極具宰制力。", weaknesses: "進攻技巧仍處於開發期，面對包夾時的傳球決策可再提升。" } },
            { id: 18, rank: 2, name: "Colton Hiller", school: "Coatesville", level: "HS", group: "2028 屆高中生", position: "SF", height: "6'6\"", ppg: 21.6, rpg: 6.6, apg: 3.9, spg: 1.5, bpg: 0.7, fgPct: 50.8, threePct: 39.4, ftPct: 83.5, tsPct: 63.1, efgPct: 58.2, usgPct: 25.0, astTo: 1.9, ratings: { scoring: 90, playmaking: 81, defense: 82, rebounding: 78, athleticism: 86 }, scoutingNotes: { strengths: "技巧極度純熟的早熟型側翼，三分投射精準且具備出色的持球與無球切換能力。", weaknesses: "垂直爆發力不算頂尖，未來需強化上肢對抗性。" } },
            { id: 19, rank: 3, name: "Josiah Rose", school: "Faith Family Academy", level: "HS", group: "2028 屆高中生", position: "PG", height: "6'4\"", ppg: 18.8, rpg: 4.4, apg: 6.7, spg: 2.0, bpg: 0.3, fgPct: 47.5, threePct: 37.0, ftPct: 82.8, tsPct: 58.6, efgPct: 53.9, usgPct: 25.6, astTo: 2.4, ratings: { scoring: 85, playmaking: 91, defense: 84, rebounding: 72, athleticism: 89 }, scoutingNotes: { strengths: "擁有高控衛理想尺寸，球場視野極為開闊，變速過人與傳球創意十足。", weaknesses: "體重仍處於增長期，面對高強度壓迫時失誤控制需更穩定。" } },
            { id: 20, rank: 4, name: "Evan Willis", school: "Utah Prep", level: "HS", group: "2028 屆高中生", position: "SF", height: "6'7\"", ppg: 20.1, rpg: 7.5, apg: 2.9, spg: 1.3, bpg: 1.1, fgPct: 49.4, threePct: 38.1, ftPct: 80.5, tsPct: 60.9, efgPct: 56.2, usgPct: 24.2, astTo: 1.5, ratings: { scoring: 88, playmaking: 76, defense: 85, rebounding: 82, athleticism: 90 }, scoutingNotes: { strengths: "高出手點的現代化高側翼，兼顧外線火力與弱邊協防覆蓋面積。", weaknesses: "運球重心偏高，在半場遭遇貼身抄截時需加強護球動作。" } },
            { id: 21, rank: 5, name: "Benjamin Berrouet", school: "Dynamic Prep", level: "HS", group: "2028 屆高中生", position: "PF", height: "6'7\"", ppg: 18.3, rpg: 9.0, apg: 2.5, spg: 1.2, bpg: 1.5, fgPct: 53.6, threePct: 33.8, ftPct: 75.4, tsPct: 60.1, efgPct: 56.9, usgPct: 22.8, astTo: 1.4, ratings: { scoring: 84, playmaking: 72, defense: 86, rebounding: 89, athleticism: 91 }, scoutingNotes: { strengths: "運動能量爆棚的矮壯機動四號位，籃板拼搶與轉換快攻跟進意識極佳。", weaknesses: "身高在四號位略顯不足，必須將三分命中率穩定拉升至 36% 以上。" } },
            { id: 22, rank: 6, name: "Isaiah Hamilton", school: "Montverde Academy", level: "HS", group: "2028 屆高中生", position: "SF", height: "6'7\"", ppg: 17.5, rpg: 6.2, apg: 3.2, spg: 1.6, bpg: 0.9, fgPct: 48.9, threePct: 36.4, ftPct: 79.1, tsPct: 58.9, efgPct: 54.6, usgPct: 22.5, astTo: 1.7, ratings: { scoring: 83, playmaking: 78, defense: 88, rebounding: 78, athleticism: 92 }, scoutingNotes: { strengths: "身體協調性與橫移速度皆屬頂尖，在名校體系下已展現出優異的雙向側翼潛質。", weaknesses: "自主持球創造中距離跳投的能力仍在打磨中。" } },
            { id: 23, rank: 7, name: "Bryceon Pierce", school: "Oak Hill Academy", level: "HS", group: "2028 屆高中生", position: "SG", height: "6'5\"", ppg: 19.4, rpg: 4.8, apg: 3.0, spg: 1.4, bpg: 0.4, fgPct: 48.1, threePct: 38.8, ftPct: 83.2, tsPct: 60.7, efgPct: 56.0, usgPct: 24.4, astTo: 1.6, ratings: { scoring: 87, playmaking: 76, defense: 82, rebounding: 73, athleticism: 87 }, scoutingNotes: { strengths: "投籃手感極為柔軟的二號位新星，擅長透過無球跑動製造空檔三分。", weaknesses: "面對緊貼防守時的切入終結與罰球製造率可再提升。" } },
            { id: 24, rank: 8, name: "Karson Boyd", school: "Southeastern Prep", level: "HS", group: "2028 屆高中生", position: "PG", height: "6'1\"", ppg: 16.5, rpg: 3.7, apg: 6.2, spg: 1.8, bpg: 0.2, fgPct: 45.8, threePct: 36.9, ftPct: 84.0, tsPct: 57.4, efgPct: 52.5, usgPct: 23.1, astTo: 2.3, ratings: { scoring: 80, playmaking: 88, defense: 81, rebounding: 66, athleticism: 85 }, scoutingNotes: { strengths: "控球基本功紮實，傳球時機果斷，擅長在快節奏比賽中串聯隊友。", weaknesses: "受限於身材厚度，在禁區擁擠時終結效率偏低。" } },
            { id: 25, rank: 9, name: "Damian Reyes", school: "Compass Prep", level: "HS", group: "2028 屆高中生", position: "PF", height: "6'9\"", ppg: 15.6, rpg: 8.6, apg: 2.1, spg: 0.9, bpg: 1.8, fgPct: 54.0, threePct: 31.5, ftPct: 72.0, tsPct: 58.9, efgPct: 56.4, usgPct: 20.5, astTo: 1.3, ratings: { scoring: 79, playmaking: 69, defense: 85, rebounding: 87, athleticism: 86 }, scoutingNotes: { strengths: "低位腳步與藍領苦工意識極佳，能夠穩定貢獻雙十級別的籃板與防守能量。", weaknesses: "外線射程與罰球穩定度仍需長期強化。" } },
            { id: 26, rank: 10, name: "Xavier Okafor", school: "Prolific Prep", level: "HS", group: "2028 屆高中生", position: "C", height: "6'11\"", ppg: 14.2, rpg: 9.7, apg: 1.3, spg: 0.6, bpg: 2.7, fgPct: 62.5, threePct: 18.0, ftPct: 65.4, tsPct: 63.1, efgPct: 62.7, usgPct: 18.9, astTo: 1.0, ratings: { scoring: 75, playmaking: 62, defense: 90, rebounding: 91, athleticism: 87 }, scoutingNotes: { strengths: "擁有出色的肩寬與垂直起跳高度，是極具潛力的防守錨點型中鋒。", weaknesses: "進攻端目前主要仰賴吃餅與補籃，自主技巧尚待開發。" } },
            { id: 27, rank: 11, name: "Landon Mercer", school: "Sierra Canyon", level: "HS", group: "2028 屆高中生", position: "SG", height: "6'4\"", ppg: 18.1, rpg: 4.5, apg: 3.3, spg: 1.5, bpg: 0.3, fgPct: 47.2, threePct: 37.9, ftPct: 81.9, tsPct: 59.3, efgPct: 54.8, usgPct: 23.6, astTo: 1.7, ratings: { scoring: 84, playmaking: 77, defense: 83, rebounding: 71, athleticism: 85 }, scoutingNotes: { strengths: "轉換進攻嗅覺敏銳，急停跳投與防守搶斷意識皆超出同齡平均。", weaknesses: "需要增加左手突破比例，讓進攻路線更具不可預測性。" } },
            { id: 28, rank: 12, name: "Titus Navarro", school: "Link Academy", level: "HS", group: "2028 屆高中生", position: "PG", height: "6'2\"", ppg: 15.9, rpg: 4.0, apg: 5.8, spg: 1.7, bpg: 0.2, fgPct: 46.5, threePct: 36.2, ftPct: 83.4, tsPct: 57.8, efgPct: 53.1, usgPct: 22.7, astTo: 2.4, ratings: { scoring: 79, playmaking: 87, defense: 82, rebounding: 68, athleticism: 84 }, scoutingNotes: { strengths: "打球冷靜沉著，失誤率極低，具備優秀的半場戰術執行力。", weaknesses: "個人得分爆發力與身體對抗強度仍在成長中。" } },
            { id: 29, rank: 13, name: "Gabriel Mensah", school: "Brewster Academy", level: "HS", group: "2028 屆高中生", position: "SF", height: "6'8\"", ppg: 14.8, rpg: 6.8, apg: 2.4, spg: 1.3, bpg: 1.2, fgPct: 49.0, threePct: 34.5, ftPct: 75.8, tsPct: 57.2, efgPct: 53.6, usgPct: 20.1, astTo: 1.5, ratings: { scoring: 77, playmaking: 71, defense: 86, rebounding: 80, athleticism: 89 }, scoutingNotes: { strengths: "臂展驚人的鋒線防守胚子，封阻與干擾外線投籃能力極為突出。", weaknesses: "三分線外穩定度與運球基本功仍需持續打磨。" } },
            { id: 30, rank: 14, name: "Noah Callahan", school: "Utah Prep", level: "HS", group: "2028 屆高中生", position: "PF", height: "6'9\"", ppg: 16.1, rpg: 7.9, apg: 2.8, spg: 0.9, bpg: 1.3, fgPct: 51.2, threePct: 36.9, ftPct: 79.5, tsPct: 60.8, efgPct: 56.9, usgPct: 21.3, astTo: 1.8, ratings: { scoring: 80, playmaking: 76, defense: 79, rebounding: 82, athleticism: 81 }, scoutingNotes: { strengths: "具備高位策應與三分拉空間能力的技術流四號位，球風無私。", weaknesses: "橫移速度面對頂尖運動型前鋒時略顯吃力。" } },

            // ================= NCAA 強權聯盟 (20 位) =================
            // --- SEC (6 位) ---
            { id: 31, rank: 1, name: "Thomas Haugh", school: "Florida", level: "NCAA", group: "SEC", position: "SF", height: "6'9\"", ppg: 17.1, rpg: 6.1, apg: 2.1, spg: 1.1, bpg: 0.9, fgPct: 46.0, threePct: 37.2, ftPct: 81.5, tsPct: 59.8, efgPct: 54.6, usgPct: 22.8, astTo: 1.7, ratings: { scoring: 84, playmaking: 73, defense: 86, rebounding: 79, athleticism: 82 }, scoutingNotes: { strengths: "成熟度極高的冠軍級體系側翼，三分投射與協防意識兼備，是即戰力型 3D 模板。", weaknesses: "自主持球創造高難度單打的能力有限，面對頂尖小後衛橫移略吃力。" } },
            { id: 32, rank: 2, name: "Alex Condon", school: "Florida", level: "NCAA", group: "SEC", position: "PF", height: "6'11\"", ppg: 14.8, rpg: 8.6, apg: 2.4, spg: 0.8, bpg: 1.6, fgPct: 54.2, threePct: 33.0, ftPct: 74.2, tsPct: 61.5, efgPct: 57.9, usgPct: 20.9, astTo: 1.6, ratings: { scoring: 80, playmaking: 74, defense: 88, rebounding: 89, athleticism: 83 }, scoutingNotes: { strengths: "強硬且極具團隊意識的內線核心，籃板保護、掩護品質與護框判斷皆屬 SEC 頂尖。", weaknesses: "三分線外穩定度與面對包夾時的下球終結仍可再精進。" } },
            { id: 33, rank: 3, name: "Amari Allen", school: "Alabama", level: "NCAA", group: "SEC", position: "SF", height: "6'6\"", ppg: 14.6, rpg: 6.9, apg: 4.5, spg: 1.4, bpg: 0.6, fgPct: 44.6, threePct: 36.8, ftPct: 79.0, tsPct: 56.9, efgPct: 52.1, usgPct: 22.4, astTo: 2.2, ratings: { scoring: 80, playmaking: 86, defense: 83, rebounding: 81, athleticism: 84 }, scoutingNotes: { strengths: "擁有後衛等級傳球視野的高側翼發動機，在阿拉巴馬快節奏體系下如魚得水。", weaknesses: "兩分球禁區對抗終結效率偏低，拋投與身體對抗細節仍待加強。" } },
            { id: 34, rank: 4, name: "Malachi Moreno", school: "Kentucky", level: "NCAA", group: "SEC", position: "C", height: "7'0\"", ppg: 15.8, rpg: 9.0, apg: 3.5, spg: 0.7, bpg: 2.0, fgPct: 65.3, threePct: 22.0, ftPct: 71.0, tsPct: 67.2, efgPct: 65.8, usgPct: 21.9, astTo: 1.9, ratings: { scoring: 83, playmaking: 82, defense: 90, rebounding: 90, athleticism: 85 }, scoutingNotes: { strengths: "兼具七呎尺寸與高位策應球商的現代型中鋒，手遞手掩護威脅性極高。", weaknesses: "外線三分仍在開發中，全場高速折返的體能續航力可再提升。" } },
            { id: 35, rank: 5, name: "Tahaad Pettiford", school: "Auburn", level: "NCAA", group: "SEC", position: "PG", height: "6'1\"", ppg: 16.4, rpg: 3.1, apg: 4.8, spg: 1.5, bpg: 0.2, fgPct: 44.2, threePct: 38.4, ftPct: 84.5, tsPct: 58.1, efgPct: 53.6, usgPct: 25.7, astTo: 2.0, ratings: { scoring: 85, playmaking: 84, defense: 78, rebounding: 64, athleticism: 88 }, scoutingNotes: { strengths: "極具爆發力與大心臟的左手後衛，急停三分與擋拆突破極難防範。", weaknesses: "受限於身高條件，防守端面對高大後衛單打時較為吃虧。" } },
            { id: 36, rank: 6, name: "Felix Okpara", school: "Tennessee", level: "NCAA", group: "SEC", position: "C", height: "6'11\"", ppg: 11.2, rpg: 8.3, apg: 1.2, spg: 0.6, bpg: 2.6, fgPct: 63.1, threePct: 0.0, ftPct: 64.5, tsPct: 64.2, efgPct: 63.1, usgPct: 16.8, astTo: 1.0, ratings: { scoring: 72, playmaking: 60, defense: 93, rebounding: 89, athleticism: 90 }, scoutingNotes: { strengths: "全美頂尖的垂直護框大閘，擋拆順下終結與防守威嚇力完美契合田納西鐵血防線。", weaknesses: "缺乏中遠距離投射能力，進攻手段較為單純。" } },

            // --- ACC (4 位) ---
            { id: 37, rank: 7, name: "Patrick Ngongba II", school: "Duke", level: "NCAA", group: "ACC", position: "C", height: "6'11\"", ppg: 12.8, rpg: 6.8, apg: 2.9, spg: 0.7, bpg: 1.8, fgPct: 60.6, threePct: 25.0, ftPct: 72.5, tsPct: 64.1, efgPct: 61.2, usgPct: 20.1, astTo: 1.7, ratings: { scoring: 78, playmaking: 79, defense: 88, rebounding: 83, athleticism: 81 }, scoutingNotes: { strengths: "內線厚度充足且傳球視野極佳的傳統藍血中鋒，掩護品質與防守站位相當紮實。", weaknesses: "爆發力與橫移速度屬於普通，籃板衝搶範圍有限。" } },
            { id: 38, rank: 8, name: "John Blackwell", school: "Duke", level: "NCAA", group: "ACC", position: "SG", height: "6'4\"", ppg: 19.1, rpg: 5.2, apg: 3.1, spg: 1.3, bpg: 0.3, fgPct: 46.8, threePct: 37.9, ftPct: 83.8, tsPct: 60.4, efgPct: 55.2, usgPct: 26.2, astTo: 1.6, ratings: { scoring: 89, playmaking: 78, defense: 82, rebounding: 75, athleticism: 85 }, scoutingNotes: { strengths: "經歷多季洗禮的強悍雙能衛，製造犯規能力與關鍵時刻得分穩定度極佳。", weaknesses: "失誤控制與面對高大側翼壓迫時的傳球視野仍可再優化。" } },
            { id: 39, rank: 9, name: "Ian Jackson", school: "North Carolina", level: "NCAA", group: "ACC", position: "SG", height: "6'4\"", ppg: 17.8, rpg: 4.1, apg: 2.6, spg: 1.2, bpg: 0.4, fgPct: 47.4, threePct: 37.0, ftPct: 80.2, tsPct: 58.9, efgPct: 54.4, usgPct: 25.1, astTo: 1.4, ratings: { scoring: 87, playmaking: 74, defense: 80, rebounding: 70, athleticism: 91 }, scoutingNotes: { strengths: "勁爆的轉換快攻終結者，具備多層次得分手段與極具侵略性的第一步切入。", weaknesses: "無球防守時的專注度偶有起伏，組織串聯能力仍屬輔助角色。" } },
            { id: 40, rank: 10, name: "Kasean Pryor", school: "Louisville", level: "NCAA", group: "ACC", position: "PF", height: "6'10\"", ppg: 15.2, rpg: 7.4, apg: 2.3, spg: 1.3, bpg: 1.2, fgPct: 48.2, threePct: 35.6, ftPct: 80.0, tsPct: 58.7, efgPct: 53.9, usgPct: 22.0, astTo: 1.5, ratings: { scoring: 81, playmaking: 73, defense: 83, rebounding: 82, athleticism: 84 }, scoutingNotes: { strengths: "能裡能外的高機動型前鋒，面框突破與防守抄截判斷皆相當靈活。", weaknesses: "身材偏瘦，面對強壯內線時的卡位抗壓性略顯不足。" } },

            // --- Big 12 (5 位) ---
            { id: 41, rank: 11, name: "Motiejus Krivas", school: "Arizona", level: "NCAA", group: "Big 12", position: "C", height: "7'2\"", ppg: 14.4, rpg: 8.8, apg: 1.9, spg: 0.5, bpg: 1.7, fgPct: 59.8, threePct: 0.0, ftPct: 76.4, tsPct: 63.9, efgPct: 59.8, usgPct: 21.8, astTo: 1.4, ratings: { scoring: 82, playmaking: 71, defense: 85, rebounding: 90, athleticism: 78 }, scoutingNotes: { strengths: "歐陸系重型七呎二中鋒，低位放球手感柔和且擋拆順下效率極為穩定。", weaknesses: "缺乏三分射程，換防外圍小後衛時橫移速度偏慢。" } },
            { id: 42, rank: 12, name: "Rob Wright III", school: "BYU", level: "NCAA", group: "Big 12", position: "PG", height: "6'1\"", ppg: 18.1, rpg: 3.5, apg: 5.1, spg: 1.4, bpg: 0.2, fgPct: 46.7, threePct: 37.6, ftPct: 84.9, tsPct: 59.2, efgPct: 54.3, usgPct: 26.5, astTo: 2.1, ratings: { scoring: 87, playmaking: 86, defense: 79, rebounding: 67, athleticism: 86 }, scoutingNotes: { strengths: "極具節奏感的進攻發動機，擋拆後的急停中距離與外線投射威脅十足。", weaknesses: "受限於身高條件，防守端在換防時容易成為對手點名對象。" } },
            { id: 43, rank: 13, name: "Jojo Tugler", school: "Houston", level: "NCAA", group: "Big 12", position: "PF", height: "6'8\"", ppg: 11.4, rpg: 7.9, apg: 1.6, spg: 1.5, bpg: 2.4, fgPct: 55.6, threePct: 28.0, ftPct: 66.2, tsPct: 58.9, efgPct: 56.4, usgPct: 18.2, astTo: 1.2, ratings: { scoring: 73, playmaking: 66, defense: 95, rebounding: 87, athleticism: 92 }, scoutingNotes: { strengths: "全美最具窒息感的多功能防守怪物，驚人臂展讓他能從禁區換防到三分線外。", weaknesses: "外線投籃與自主進攻手段仍屬藍領終結層級。" } },
            { id: 44, rank: 14, name: "Flory Bidunga", school: "Kansas", level: "NCAA", group: "Big 12", position: "C", height: "6'9\"", ppg: 13.5, rpg: 8.4, apg: 1.5, spg: 0.8, bpg: 2.3, fgPct: 66.1, threePct: 0.0, ftPct: 65.0, tsPct: 66.8, efgPct: 66.1, usgPct: 19.3, astTo: 1.1, ratings: { scoring: 77, playmaking: 63, defense: 91, rebounding: 89, athleticism: 95 }, scoutingNotes: { strengths: "體能極其勁爆的現代小球中鋒，擋拆空接與轉換快攻轟炸籃框能力一流。", weaknesses: "缺乏中遠距離射程，罰球線穩定度仍是需要克服的課題。" } },
            { id: 45, rank: 15, name: "Milan Momcilovic", school: "Iowa State", level: "NCAA", group: "Big 12", position: "PF", height: "6'8\"", ppg: 14.9, rpg: 4.4, apg: 2.0, spg: 0.7, bpg: 0.5, fgPct: 47.6, threePct: 40.8, ftPct: 86.2, tsPct: 62.3, efgPct: 58.4, usgPct: 20.8, astTo: 1.6, ratings: { scoring: 83, playmaking: 72, defense: 76, rebounding: 71, athleticism: 74 }, scoutingNotes: { strengths: "極具威脅性的高砲塔型延伸四號，擁有無死角的三分射程與優雅的翻身跳投。", weaknesses: "橫移速度與垂直爆發力偏弱，防守端需仰賴團隊體系掩護。" } },

            // --- Big Ten (3 位) ---
            { id: 46, rank: 16, name: "Jeremy Fears Jr.", school: "Michigan State", level: "NCAA", group: "Big Ten", position: "PG", height: "6'2\"", ppg: 15.2, rpg: 3.2, apg: 9.4, spg: 1.7, bpg: 0.2, fgPct: 43.1, threePct: 34.5, ftPct: 79.8, tsPct: 55.2, efgPct: 49.4, usgPct: 24.3, astTo: 3.4, ratings: { scoring: 78, playmaking: 96, defense: 86, rebounding: 67, athleticism: 84 }, scoutingNotes: { strengths: "全美最具統治力的傳統控球大師，場均接近雙十的助攻與極佳的助攻失誤比。", weaknesses: "外線三分與禁區終結命中率偏低，需要提升得分威脅性。" } },
            { id: 47, rank: 17, name: "Trey Kaufman-Renn", school: "Purdue", level: "NCAA", group: "Big Ten", position: "PF", height: "6'9\"", ppg: 18.6, rpg: 7.2, apg: 2.6, spg: 0.8, bpg: 0.7, fgPct: 56.4, threePct: 35.0, ftPct: 73.5, tsPct: 61.9, efgPct: 58.1, usgPct: 25.4, astTo: 1.5, ratings: { scoring: 88, playmaking: 76, defense: 79, rebounding: 82, athleticism: 79 }, scoutingNotes: { strengths: "普渡大學低位進攻支柱，禁區腳步變化極多且中距離拋投手感細膩。", weaknesses: "護框封阻能力偏弱，面對高大運動型四號位防守壓力較大。" } },
            { id: 48, rank: 18, name: "Aday Mara", school: "UCLA", level: "NCAA", group: "Big Ten", position: "C", height: "7'3\"", ppg: 13.1, rpg: 7.8, apg: 2.8, spg: 0.5, bpg: 2.2, fgPct: 59.2, threePct: 25.0, ftPct: 72.0, tsPct: 62.6, efgPct: 59.6, usgPct: 21.0, astTo: 1.6, ratings: { scoring: 78, playmaking: 80, defense: 87, rebounding: 86, athleticism: 76 }, scoutingNotes: { strengths: "擁有罕見的七呎三身高與卓越的高位傳球視野，是極具特色的歐陸中樞。", weaknesses: "移動速度偏慢，在高速攻防轉換中容易陷入被動。" } },

            // --- Big East (2 位) ---
            { id: 49, rank: 19, name: "Braylon Mullins", school: "UConn", level: "NCAA", group: "Big East", position: "SG", height: "6'6\"", ppg: 16.3, rpg: 3.5, apg: 2.1, spg: 1.1, bpg: 0.3, fgPct: 43.8, threePct: 39.5, ftPct: 86.0, tsPct: 59.4, efgPct: 55.7, usgPct: 23.6, astTo: 1.5, ratings: { scoring: 85, playmaking: 72, defense: 78, rebounding: 68, athleticism: 81 }, scoutingNotes: { strengths: "教科書等級的無球繞掩護射手，出手速度快且射程遠，完美契合 UConn 戰術體系。", weaknesses: "體重偏單薄，面對高強度身體碰撞時的兩分終結效率需提升。" } },
            { id: 50, rank: 20, name: "Chase Ross", school: "Marquette", level: "NCAA", group: "Big East", position: "SF", height: "6'5\"", ppg: 15.6, rpg: 4.8, apg: 2.9, spg: 2.1, bpg: 0.7, fgPct: 47.9, threePct: 36.8, ftPct: 80.5, tsPct: 59.5, efgPct: 55.0, usgPct: 22.1, astTo: 1.8, ratings: { scoring: 82, playmaking: 77, defense: 91, rebounding: 74, athleticism: 89 }, scoutingNotes: { strengths: "極具侵略性的外圍防守鎖，抄截製造反擊能力與團隊拼勁皆屬 Big East 頂尖。", weaknesses: "半場自主創造單打投籃的能力屬於輔助角色，外線出手量偏保守。" } }
        ];

        // 應用狀態
        let activeTab = 'ALL'; // ALL | 2027 | 2028 | NCAA
        let activePos = 'ALL'; // ALL | PG | SG | SF | PF | C
        let viewMode = 'GROUPED'; // GROUPED | UNIFIED
        let currentSort = { key: 'ppg', direction: 'desc' };

        // DOM 元素
        const searchInput = document.getElementById('searchInput');
        const exportJsonBtn = document.getElementById('exportJsonBtn');
        const tabButtons = document.querySelectorAll('.tab-btn');
        const posButtons = document.querySelectorAll('.pos-btn');
        const viewGroupedBtn = document.getElementById('viewGroupedBtn');
        const viewUnifiedBtn = document.getElementById('viewUnifiedBtn');
        const viewTitle = document.getElementById('viewTitle');
        const resultCount = document.getElementById('resultCount');
        const tablesContainer = document.getElementById('tablesContainer');
        const emptyState = document.getElementById('emptyState');
        const resetFiltersBtn = document.getElementById('resetFiltersBtn');
        const playerModal = document.getElementById('playerModal');
        const closeModalBtn = document.getElementById('closeModalBtn');
        const modalContent = document.getElementById('modalContent');

        // 匯出 players.json 功能
        exportJsonBtn.addEventListener('click', () => {
            const jsonStr = JSON.stringify(playersData, null, 2);
            const blob = new Blob([jsonStr], { type: 'application/json;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'players.json';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        });

        // 產生五維能力 SVG 雷達圖
        function generateRadarSVG(ratings, strokeColor, fillColor) {
            const axisList = [
                { key: 'scoring', label: '得分' },
                { key: 'playmaking', label: '組織' },
                { key: 'defense', label: '防守' },
                { key: 'rebounding', label: '籃板' },
                { key: 'athleticism', label: '體能' }
            ];
            const size = 240;
            const center = size / 2;
            const radius = 80;
            const total = axisList.length;

            const getPoint = (index, ratio) => {
                const angle = (Math.PI * 2 * index) / total - Math.PI / 2;
                const x = center + radius * ratio * Math.cos(angle);
                const y = center + radius * ratio * Math.sin(angle);
                return `${x.toFixed(1)},${y.toFixed(1)}`;
            };

            const grids = [0.25, 0.5, 0.75, 1].map(lvl => {
                const pts = axisList.map((_, i) => getPoint(i, lvl)).join(' ');
                return `<polygon points="${pts}" fill="none" stroke="#27272a" stroke-width="1" />`;
            }).join('');

            const axes = axisList.map((_, i) => {
                const [x, y] = getPoint(i, 1).split(',');
                return `<line x1="${center}" y1="${center}" x2="${x}" y2="${y}" stroke="#27272a" stroke-width="1" />`;
            }).join('');

            const polyPts = axisList.map((a, i) => getPoint(i, ratings[a.key] / 100)).join(' ');

            const labels = axisList.map((a, i) => {
                const [lx, ly] = getPoint(i, 1.26).split(',').map(Number);
                const [dx, dy] = getPoint(i, ratings[a.key] / 100).split(',').map(Number);
                return `
                    <circle cx="${dx}" cy="${dy}" r="3.5" fill="${strokeColor}" stroke="#121215" stroke-width="1.5" />
                    <text x="${lx}" y="${ly}" text-anchor="middle" dominant-baseline="middle" fill="#d4d4d8" font-size="11" font-weight="500">${a.label}</text>
                    <text x="${lx}" y="${ly + 13}" text-anchor="middle" dominant-baseline="middle" fill="${strokeColor}" font-size="10" font-family="JetBrains Mono">${ratings[a.key]}</text>
                `;
            }).join('');

            return `
                <svg viewBox="0 0 ${size} ${size}" class="w-full max-w-[240px] mx-auto overflow-visible">
                    ${grids}
                    ${axes}
                    <polygon points="${polyPts}" fill="${fillColor}" stroke="${strokeColor}" stroke-width="2" stroke-linejoin="round" />
                    ${labels}
                </svg>
            `;
        }

        // 排序箭頭
        function sortIcon(key) {
            if (currentSort.key !== key) return `<span class="text-zinc-600">↕</span>`;
            const arrow = currentSort.direction === 'asc' ? '↑' : '↓';
            const color = key === 'tsPct' ? 'text-sky-400' : 'text-amber-400';
            return `<span class="${color} font-bold">${arrow}</span>`;
        }

        // 建立表格 HTML
        function buildTableHTML(rows, showGroupBadge) {
            const thead = `
                <thead>
                    <tr class="border-b border-borderSubtle bg-obsidian/60 text-xs uppercase tracking-wider text-zinc-400 select-none">
                        <th class="py-3 pl-5 pr-4 font-medium min-w-[240px]">球員 / 學校</th>
                        <th class="py-3 px-2.5 font-medium text-right cursor-pointer hover:text-white transition-colors" data-sort="ppg">
                            <span class="inline-flex items-center justify-end gap-1">PPG ${sortIcon('ppg')}</span>
                        </th>
                        <th class="py-3 px-2.5 font-medium text-right cursor-pointer hover:text-white transition-colors" data-sort="rpg">
                            <span class="inline-flex items-center justify-end gap-1">RPG ${sortIcon('rpg')}</span>
                        </th>
                        <th class="py-3 px-2.5 font-medium text-right cursor-pointer hover:text-white transition-colors" data-sort="apg">
                            <span class="inline-flex items-center justify-end gap-1">APG ${sortIcon('apg')}</span>
                        </th>
                        <th class="py-3 px-2.5 font-medium text-right cursor-pointer hover:text-white transition-colors" data-sort="fgPct">
                            <span class="inline-flex items-center justify-end gap-1">FG% ${sortIcon('fgPct')}</span>
                        </th>
                        <th class="py-3 px-2.5 font-medium text-right cursor-pointer hover:text-white transition-colors" data-sort="threePct">
                            <span class="inline-flex items-center justify-end gap-1">3P% ${sortIcon('threePct')}</span>
                        </th>
                        <th class="py-3 px-2.5 font-medium text-right cursor-pointer hover:text-white transition-colors" data-sort="tsPct">
                            <span class="inline-flex items-center justify-end gap-1 text-sky-400">TS% ${sortIcon('tsPct')}</span>
                        </th>
                        <th class="py-3 pl-2.5 pr-5 font-medium text-right cursor-pointer hover:text-white transition-colors" data-sort="usgPct">
                            <span class="inline-flex items-center justify-end gap-1">USG% ${sortIcon('usgPct')}</span>
                        </th>
                    </tr>
                </thead>
            `;

            const tbody = rows.map(p => {
                const cfg = groupConfig.find(g => g.key === p.group);
                const badgeHtml = showGroupBadge
                    ? `<span class="text-[10px] font-mono px-1.5 py-0.5 rounded border ${cfg.badge}">${p.group}</span>`
                    : '';

                return `
                    <tr class="hover:bg-surfaceHover cursor-pointer transition-colors group" onclick="openPlayerModal(${p.id})">
                        <td class="py-3 pl-5 pr-4">
                            <div class="font-semibold text-white group-hover:text-amber-400 transition-colors flex flex-wrap items-center gap-2">
                                <span class="text-[11px] font-mono text-zinc-500 w-5">#${p.rank}</span>
                                <span>${p.name}</span>
                                ${badgeHtml}
                            </div>
                            <div class="text-xs text-zinc-400 mt-0.5 pl-7 flex items-center gap-2">
                                <span>${p.school}</span>
                                <span class="text-zinc-600">•</span>
                                <span class="font-mono text-zinc-300">${p.position}</span>
                                <span class="text-zinc-600">•</span>
                                <span class="font-mono text-zinc-400">${p.height}</span>
                            </div>
                        </td>
                        <td class="py-3 px-2.5 text-right font-mono tabular-nums font-semibold text-white">${p.ppg.toFixed(1)}</td>
                        <td class="py-3 px-2.5 text-right font-mono tabular-nums text-zinc-300">${p.rpg.toFixed(1)}</td>
                        <td class="py-3 px-2.5 text-right font-mono tabular-nums text-zinc-300">${p.apg.toFixed(1)}</td>
                        <td class="py-3 px-2.5 text-right font-mono tabular-nums text-zinc-300">${p.fgPct.toFixed(1)}%</td>
                        <td class="py-3 px-2.5 text-right font-mono tabular-nums text-zinc-300">${p.threePct.toFixed(1)}%</td>
                        <td class="py-3 px-2.5 text-right font-mono tabular-nums font-semibold text-sky-400">${p.tsPct.toFixed(1)}%</td>
                        <td class="py-3 pl-2.5 pr-5 text-right font-mono tabular-nums text-zinc-300">${p.usgPct.toFixed(1)}%</td>
                    </tr>
                `;
            }).join('');

            return `
                <div class="bg-surface border border-borderSubtle rounded-xl overflow-hidden shadow-lg shadow-black/25">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            ${thead}
                            <tbody class="divide-y divide-borderSubtle/60 text-sm">
                                ${tbody}
                            </tbody>
                        </table>
                    </div>
                </div>
            `;
        }

        // 重新渲染主畫面
        function render() {
            const term = searchInput.value.trim().toLowerCase();

            let filtered = playersData.filter(p => {
                const matchTab =
                    activeTab === 'ALL' ||
                    (activeTab === '2027' && p.group === '2027 屆高中生') ||
                    (activeTab === '2028' && p.group === '2028 屆高中生') ||
                    (activeTab === 'NCAA' && p.level === 'NCAA');
                const matchPos = activePos === 'ALL' || p.position === activePos;
                const matchSearch =
                    p.name.toLowerCase().includes(term) ||
                    p.school.toLowerCase().includes(term) ||
                    p.group.toLowerCase().includes(term);
                return matchTab && matchPos && matchSearch;
            });

            const sortFn = (a, b) => {
                const vA = a[currentSort.key];
                const vB = b[currentSort.key];
                return currentSort.direction === 'asc' ? vA - vB : vB - vA;
            };

            resultCount.textContent = `顯示 ${filtered.length} 位球員`;
            viewTitle.textContent = viewMode === 'GROUPED' ? '依梯次與聯盟分組總覽' : '全排行榜檢視';

            if (filtered.length === 0) {
                tablesContainer.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }
            emptyState.classList.add('hidden');

            if (viewMode === 'UNIFIED') {
                filtered.sort(sortFn);
                tablesContainer.innerHTML = buildTableHTML(filtered, true);
            } else {
                const sections = groupConfig.map(cfg => {
                    const groupRows = filtered.filter(p => p.group === cfg.key).sort(sortFn);
                    if (groupRows.length === 0) return '';
                    return `
                        <section class="space-y-3">
                            <div class="flex items-center gap-2.5">
                                <span class="text-xs font-mono font-medium px-2.5 py-0.5 rounded-md border ${cfg.badge}">${cfg.key}</span>
                                <span class="text-xs font-mono text-zinc-500">${groupRows.length} 位球員</span>
                            </div>
                            ${buildTableHTML(groupRows, false)}
                        </section>
                    `;
                }).join('');
                tablesContainer.innerHTML = sections;
            }

            // 綁定排序點擊
            tablesContainer.querySelectorAll('th[data-sort]').forEach(th => {
                th.addEventListener('click', () => {
                    const key = th.getAttribute('data-sort');
                    if (currentSort.key === key) {
                        currentSort.direction = currentSort.direction === 'desc' ? 'asc' : 'desc';
                    } else {
                        currentSort.key = key;
                        currentSort.direction = 'desc';
                    }
                    render();
                });
            });
        }

        // 開啟球員詳細檔案彈窗
        function openPlayerModal(playerId) {
            const p = playersData.find(x => x.id === playerId);
            if (!p) return;

            const cfg = groupConfig.find(g => g.key === p.group);

            modalContent.innerHTML = `
                <!-- 頭部基本資料 -->
                <div class="border-b border-borderSubtle pb-5 mb-6 pr-8">
                    <div class="flex flex-wrap items-center gap-2 mb-2">
                        <span class="text-xs font-mono px-2.5 py-0.5 rounded border ${cfg.badge}">${p.group}</span>
                        <span class="text-xs font-mono px-2 py-0.5 rounded bg-obsidian border border-borderSubtle text-zinc-300">#${p.rank}</span>
                        <span class="text-xs font-mono px-2 py-0.5 rounded bg-obsidian border border-borderSubtle text-zinc-300">${p.position}</span>
                        <span class="text-xs font-mono px-2 py-0.5 rounded bg-obsidian border border-borderSubtle text-zinc-300">${p.height}</span>
                    </div>
                    <h3 class="text-2xl sm:text-3xl font-bold text-white tracking-tight">${p.name}</h3>
                    <p class="text-sm text-zinc-400 mt-1">${p.school} • ${p.level === 'HS' ? '美國高中 / AAU 新星' : 'NCAA 強權聯盟'}</p>
                </div>

                <!-- 數據與五維雷達圖 -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 mb-6">
                    <div class="lg:col-span-7 space-y-5">
                        <!-- 基礎數據 -->
                        <div>
                            <h4 class="text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-3">基礎數據 (Basic Stats)</h4>
                            <div class="grid grid-cols-4 gap-2.5">
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-2.5 text-center">
                                    <div class="text-[11px] text-zinc-500">PPG</div>
                                    <div class="text-base font-mono font-bold text-white mt-0.5 tabular-nums">${p.ppg.toFixed(1)}</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-2.5 text-center">
                                    <div class="text-[11px] text-zinc-500">RPG</div>
                                    <div class="text-base font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.rpg.toFixed(1)}</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-2.5 text-center">
                                    <div class="text-[11px] text-zinc-500">APG</div>
                                    <div class="text-base font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.apg.toFixed(1)}</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-2.5 text-center">
                                    <div class="text-[11px] text-zinc-500">SPG / BPG</div>
                                    <div class="text-base font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.spg.toFixed(1)} / ${p.bpg.toFixed(1)}</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-2.5 text-center">
                                    <div class="text-[11px] text-zinc-500">FG%</div>
                                    <div class="text-sm font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.fgPct.toFixed(1)}%</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-2.5 text-center">
                                    <div class="text-[11px] text-zinc-500">3P%</div>
                                    <div class="text-sm font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.threePct.toFixed(1)}%</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-2.5 text-center col-span-2">
                                    <div class="text-[11px] text-zinc-500">FT% 罰球命中率</div>
                                    <div class="text-sm font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.ftPct.toFixed(1)}%</div>
                                </div>
                            </div>
                        </div>

                        <!-- 進階數據 -->
                        <div>
                            <h4 class="text-xs font-semibold uppercase tracking-wider text-sky-400 mb-3">進階效率指標 (Advanced Metrics)</h4>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                                <div class="bg-sky-500/10 border border-sky-500/25 rounded-lg p-3 text-center">
                                    <div class="text-[11px] text-sky-400/90">TS%</div>
                                    <div class="text-lg font-mono font-bold text-sky-400 mt-0.5 tabular-nums">${p.tsPct.toFixed(1)}%</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-3 text-center">
                                    <div class="text-[11px] text-zinc-500">eFG%</div>
                                    <div class="text-lg font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.efgPct.toFixed(1)}%</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-3 text-center">
                                    <div class="text-[11px] text-zinc-500">USG%</div>
                                    <div class="text-lg font-mono font-semibold text-zinc-200 mt-0.5 tabular-nums">${p.usgPct.toFixed(1)}%</div>
                                </div>
                                <div class="bg-obsidian/70 border border-borderSubtle rounded-lg p-3 text-center">
                                    <div class="text-[11px] text-zinc-500">AST/TO</div>
                                    <div class="text-lg font-mono font-semibold text-amber-400 mt-0.5 tabular-nums">${p.astTo.toFixed(1)}</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SVG 五維能力雷達圖 -->
                    <div class="lg:col-span-5 bg-obsidian/50 border border-borderSubtle rounded-xl p-4 flex flex-col items-center justify-center">
                        <h4 class="text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-2 self-start">五維能力雷達圖</h4>
                        ${generateRadarSVG(p.ratings, cfg.accent, cfg.fill)}
                    </div>
                </div>

                <!-- 繁中球探報告 -->
                <div class="bg-obsidian/50 border border-borderSubtle rounded-xl p-5">
                    <h4 class="text-xs font-semibold uppercase tracking-wider text-zinc-300 mb-3">球探筆記 (Scouting Notes)</h4>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm">
                        <div class="space-y-1">
                            <div class="text-xs font-medium text-emerald-400 flex items-center gap-1.5">
                                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>優勢 (Strengths)
                            </div>
                            <p class="text-zinc-300 leading-relaxed">${p.scoutingNotes.strengths}</p>
                        </div>
                        <div class="space-y-1">
                            <div class="text-xs font-medium text-rose-400 flex items-center gap-1.5">
                                <span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>待加強 (Weaknesses)
                            </div>
                            <p class="text-zinc-300 leading-relaxed">${p.scoutingNotes.weaknesses}</p>
                        </div>
                    </div>
                </div>
            `;

            playerModal.classList.remove('hidden');
            playerModal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closePlayerModal() {
            playerModal.classList.add('hidden');
            playerModal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        // 事件監聽：頁籤切換
        tabButtons.forEach(btn => {
            btn.addEventListener('click', () => {
                activeTab = btn.getAttribute('data-tab');
                tabButtons.forEach(b => {
                    b.className = b === btn
                        ? 'tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors bg-zinc-800 text-white shadow-sm'
                        : 'tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors text-zinc-400 hover:text-white';
                });
                render();
            });
        });

        // 事件監聽：位置膠囊篩選
        posButtons.forEach(btn => {
            btn.addEventListener('click', () => {
                activePos = btn.getAttribute('data-pos');
                posButtons.forEach(b => {
                    b.className = b === btn
                        ? 'pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors bg-zinc-800 text-white'
                        : 'pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors text-zinc-400 hover:text-white';
                });
                render();
            });
        });

        // 事件監聽：檢視模式
        viewGroupedBtn.addEventListener('click', () => {
            viewMode = 'GROUPED';
            viewGroupedBtn.className = 'px-3 py-1 text-xs font-medium rounded transition-colors bg-amber-500/15 text-amber-400 border border-amber-500/30';
            viewUnifiedBtn.className = 'px-3 py-1 text-xs font-medium rounded transition-colors text-zinc-400 hover:text-white border border-transparent';
            render();
        });

        viewUnifiedBtn.addEventListener('click', () => {
            viewMode = 'UNIFIED';
            viewUnifiedBtn.className = 'px-3 py-1 text-xs font-medium rounded transition-colors bg-amber-500/15 text-amber-400 border border-amber-500/30';
            viewGroupedBtn.className = 'px-3 py-1 text-xs font-medium rounded transition-colors text-zinc-400 hover:text-white border border-transparent';
            render();
        });

        // 搜尋與重設
        searchInput.addEventListener('input', render);
        resetFiltersBtn.addEventListener('click', () => {
            searchInput.value = '';
            activeTab = 'ALL';
            activePos = 'ALL';
            tabButtons.forEach(b => {
                b.className = b.getAttribute('data-tab') === 'ALL'
                    ? 'tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors bg-zinc-800 text-white shadow-sm'
                    : 'tab-btn px-3 py-1.5 text-xs font-medium rounded-md transition-colors text-zinc-400 hover:text-white';
            });
            posButtons.forEach(b => {
                b.className = b.getAttribute('data-pos') === 'ALL'
                    ? 'pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors bg-zinc-800 text-white'
                    : 'pos-btn px-2.5 py-1 text-xs font-mono font-medium rounded transition-colors text-zinc-400 hover:text-white';
            });
            render();
        });

        // 關閉彈窗
        closeModalBtn.addEventListener('click', closePlayerModal);
        playerModal.addEventListener('click', e => {
            if (e.target === playerModal) closePlayerModal();
        });
        document.addEventListener('keydown', e => {
            if (e.key === 'Escape' && !playerModal.classList.contains('hidden')) closePlayerModal();
        });[
  {
    "id": 1,
    "rank": 1,
    "name": "Beckham Black",
    "school": "Southeastern Prep",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "PG",
    "height": "6'3\"",
    "ppg": 20.4,
    "rpg": 4.8,
    "apg": 7.2,
    "spg": 1.9,
    "bpg": 0.4,
    "fgPct": 48.6,
    "threePct": 38.1,
    "ftPct": 84.5,
    "tsPct": 60.8,
    "efgPct": 55.2,
    "usgPct": 26.4,
    "astTo": 2.8,
    "ratings": {
      "scoring": 87,
      "playmaking": 95,
      "defense": 83,
      "rebounding": 72,
      "athleticism": 88
    },
    "scoutingNotes": {
      "strengths": "全美 2027 屆最成熟的場上指揮官，擋拆閱讀能力與傳球創造力皆屬頂級，急停跳投穩定度極高。",
      "weaknesses": "對抗強度仍在累積中，面對高大側翼換防時需要更俐落的擺脫節奏。"
    }
  },
  {
    "id": 2,
    "rank": 2,
    "name": "CJ Rosser",
    "school": "Southeastern Prep",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "PF",
    "height": "6'10\"",
    "ppg": 22.1,
    "rpg": 9.5,
    "apg": 2.7,
    "spg": 1.2,
    "bpg": 2.3,
    "fgPct": 55.2,
    "threePct": 36.8,
    "ftPct": 79,
    "tsPct": 63.4,
    "efgPct": 59.8,
    "usgPct": 25.1,
    "astTo": 1.5,
    "ratings": {
      "scoring": 91,
      "playmaking": 74,
      "defense": 89,
      "rebounding": 90,
      "athleticism": 92
    },
    "scoutingNotes": {
      "strengths": "兼備機動性、護框威脅與外線拉開空間能力的現代型延伸四號，攻防上限極高。",
      "weaknesses": "下肢核心力量仍需增強，低位面對重型中鋒的頂防穩定度可再提升。"
    }
  },
  {
    "id": 3,
    "rank": 3,
    "name": "DeMarcus Henry",
    "school": "Compass Prep",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "SF",
    "height": "6'7\"",
    "ppg": 19.2,
    "rpg": 7.4,
    "apg": 3.5,
    "spg": 1.6,
    "bpg": 0.9,
    "fgPct": 49.8,
    "threePct": 36.2,
    "ftPct": 78.4,
    "tsPct": 59.1,
    "efgPct": 54.5,
    "usgPct": 24.3,
    "astTo": 1.7,
    "ratings": {
      "scoring": 86,
      "playmaking": 78,
      "defense": 88,
      "rebounding": 82,
      "athleticism": 94
    },
    "scoutingNotes": {
      "strengths": "標準 NBA 側翼尺寸與驚人運動能力，轉換快攻與防守多個位置的換防彈性極為突出。",
      "weaknesses": "運球後急停中距離與外線出手動作一致性仍在精進中。"
    }
  },
  {
    "id": 4,
    "rank": 4,
    "name": "Cayden Daughtry",
    "school": "Calvary Christian Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "PG",
    "height": "6'0\"",
    "ppg": 23,
    "rpg": 3.9,
    "apg": 6.1,
    "spg": 2.1,
    "bpg": 0.2,
    "fgPct": 47,
    "threePct": 40.5,
    "ftPct": 88.2,
    "tsPct": 61.9,
    "efgPct": 56.8,
    "usgPct": 28,
    "astTo": 2.3,
    "ratings": {
      "scoring": 92,
      "playmaking": 87,
      "defense": 78,
      "rebounding": 65,
      "athleticism": 85
    },
    "scoutingNotes": {
      "strengths": "極具爆炸力的小型得分控衛，擁有超遠三分射程與閃電般的變向過人第一步。",
      "weaknesses": "受限於身高條件，防守端面對高大後衛單打時容易被針對。"
    }
  },
  {
    "id": 5,
    "rank": 5,
    "name": "AJ Williams",
    "school": "Eagle's Landing Christian",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "SF",
    "height": "6'7\"",
    "ppg": 20.5,
    "rpg": 8,
    "apg": 2.8,
    "spg": 1.4,
    "bpg": 1.1,
    "fgPct": 52.4,
    "threePct": 34.4,
    "ftPct": 76.5,
    "tsPct": 59.4,
    "efgPct": 55.9,
    "usgPct": 25.2,
    "astTo": 1.5,
    "ratings": {
      "scoring": 88,
      "playmaking": 73,
      "defense": 87,
      "rebounding": 85,
      "athleticism": 93
    },
    "scoutingNotes": {
      "strengths": "體型強悍且爆發力驚人的鋒線重砲，切入對抗後的籃下終結能力在同級生中極具宰制力。",
      "weaknesses": "弱邊策應與三分線外急停跳投的穩定性尚待開發。"
    }
  },
  {
    "id": 6,
    "rank": 6,
    "name": "Adan Diggs",
    "school": "Millennium",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "SG",
    "height": "6'4\"",
    "ppg": 19.6,
    "rpg": 5.2,
    "apg": 3.4,
    "spg": 1.7,
    "bpg": 0.5,
    "fgPct": 49,
    "threePct": 38.6,
    "ftPct": 82,
    "tsPct": 61,
    "efgPct": 56.4,
    "usgPct": 23.8,
    "astTo": 1.8,
    "ratings": {
      "scoring": 87,
      "playmaking": 79,
      "defense": 85,
      "rebounding": 74,
      "athleticism": 88
    },
    "scoutingNotes": {
      "strengths": "攻防平衡的頂級雙能衛，無球跑動意識與外線投射流暢度皆屬高標。",
      "weaknesses": "面對雙人包夾時的護球與左手終結細膩度仍可再強化。"
    }
  },
  {
    "id": 7,
    "rank": 7,
    "name": "Lewis Uvwo",
    "school": "Prolific Prep",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "C",
    "height": "6'11\"",
    "ppg": 15.8,
    "rpg": 10.6,
    "apg": 1.8,
    "spg": 0.7,
    "bpg": 2.8,
    "fgPct": 63.8,
    "threePct": 22,
    "ftPct": 68.5,
    "tsPct": 65.1,
    "efgPct": 64.2,
    "usgPct": 20.6,
    "astTo": 1.1,
    "ratings": {
      "scoring": 79,
      "playmaking": 66,
      "defense": 92,
      "rebounding": 93,
      "athleticism": 89
    },
    "scoutingNotes": {
      "strengths": "極具威嚇力的禁區守護神，協防蓋帽時機精準，擋拆順下接球暴扣效率極高。",
      "weaknesses": "罰球穩定度與低位自主單打腳步仍在養成階段。"
    }
  },
  {
    "id": 8,
    "rank": 8,
    "name": "Nasir Anderson",
    "school": "Prolific Prep",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "PG",
    "height": "6'3\"",
    "ppg": 17.9,
    "rpg": 4.5,
    "apg": 6.4,
    "spg": 1.8,
    "bpg": 0.3,
    "fgPct": 46.8,
    "threePct": 36.5,
    "ftPct": 81.4,
    "tsPct": 57.6,
    "efgPct": 52.8,
    "usgPct": 24.7,
    "astTo": 2.4,
    "ratings": {
      "scoring": 83,
      "playmaking": 90,
      "defense": 84,
      "rebounding": 70,
      "athleticism": 89
    },
    "scoutingNotes": {
      "strengths": "速度與節奏兼具的後場發動機，推進轉換進攻具極高破壞力且防守壓迫性強。",
      "weaknesses": "外線急停選擇偶爾過於勉強，失誤控制可以更細膩。"
    }
  },
  {
    "id": 9,
    "rank": 9,
    "name": "Kaleb Glenn Jr.",
    "school": "Montverde Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "SF",
    "height": "6'7\"",
    "ppg": 18.4,
    "rpg": 6.9,
    "apg": 3.1,
    "spg": 1.5,
    "bpg": 0.8,
    "fgPct": 51,
    "threePct": 37.2,
    "ftPct": 80.2,
    "tsPct": 60.5,
    "efgPct": 56.1,
    "usgPct": 22.9,
    "astTo": 1.7,
    "ratings": {
      "scoring": 85,
      "playmaking": 76,
      "defense": 86,
      "rebounding": 80,
      "athleticism": 87
    },
    "scoutingNotes": {
      "strengths": "球風成熟的強權體系側翼，攻防轉換與定點三分出手都極具可靠性。",
      "weaknesses": "第一步爆發力不算頂尖，單打較依賴掩護與節奏變化。"
    }
  },
  {
    "id": 10,
    "rank": 10,
    "name": "Darius Foster",
    "school": "Oak Hill Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "SG",
    "height": "6'5\"",
    "ppg": 21.1,
    "rpg": 4.7,
    "apg": 2.9,
    "spg": 1.3,
    "bpg": 0.4,
    "fgPct": 47.4,
    "threePct": 39.2,
    "ftPct": 85,
    "tsPct": 60.9,
    "efgPct": 56.5,
    "usgPct": 25.8,
    "astTo": 1.6,
    "ratings": {
      "scoring": 89,
      "playmaking": 75,
      "defense": 80,
      "rebounding": 72,
      "athleticism": 86
    },
    "scoutingNotes": {
      "strengths": "高產能的外線得分手，繞掩護接球出手速度極快，關鍵時刻心理素質穩定。",
      "weaknesses": "禁區對抗終結與防守端橫移專注度仍有進步空間。"
    }
  },
  {
    "id": 11,
    "rank": 11,
    "name": "Malik Thornton",
    "school": "IMG Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "PF",
    "height": "6'9\"",
    "ppg": 17.6,
    "rpg": 8.8,
    "apg": 2.2,
    "spg": 1,
    "bpg": 1.9,
    "fgPct": 54.5,
    "threePct": 33.5,
    "ftPct": 74,
    "tsPct": 60.2,
    "efgPct": 57.6,
    "usgPct": 22.1,
    "astTo": 1.4,
    "ratings": {
      "scoring": 83,
      "playmaking": 70,
      "defense": 86,
      "rebounding": 88,
      "athleticism": 90
    },
    "scoutingNotes": {
      "strengths": "面框突破與二次進攻籃板衝搶能力出色，身材厚度已接近大學水準。",
      "weaknesses": "三分線外投籃穩定度仍偏低，罰球命中率有待加強。"
    }
  },
  {
    "id": 12,
    "rank": 12,
    "name": "Treyvon Brooks",
    "school": "Link Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "PG",
    "height": "6'2\"",
    "ppg": 16.8,
    "rpg": 4.1,
    "apg": 5.9,
    "spg": 2,
    "bpg": 0.2,
    "fgPct": 46.2,
    "threePct": 37.8,
    "ftPct": 83.6,
    "tsPct": 58.3,
    "efgPct": 53.7,
    "usgPct": 23.4,
    "astTo": 2.5,
    "ratings": {
      "scoring": 81,
      "playmaking": 88,
      "defense": 87,
      "rebounding": 68,
      "athleticism": 86
    },
    "scoutingNotes": {
      "strengths": "防守端撕咬能力極強的雙向控衛，助攻失誤比亮眼，擅長帶動團隊節奏。",
      "weaknesses": "面對緊縮防線時的禁區拋投與終結手段略顯單一。"
    }
  },
  {
    "id": 13,
    "rank": 13,
    "name": "Jalen Mercer",
    "school": "Brewster Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "SF",
    "height": "6'8\"",
    "ppg": 16.2,
    "rpg": 6.5,
    "apg": 2.6,
    "spg": 1.4,
    "bpg": 1,
    "fgPct": 48.5,
    "threePct": 35.9,
    "ftPct": 77.8,
    "tsPct": 57.9,
    "efgPct": 54,
    "usgPct": 21.5,
    "astTo": 1.6,
    "ratings": {
      "scoring": 81,
      "playmaking": 74,
      "defense": 87,
      "rebounding": 79,
      "athleticism": 89
    },
    "scoutingNotes": {
      "strengths": "臂展條件極佳的長手側翼，防守覆蓋面積大，具備優秀的弱邊協防判斷。",
      "weaknesses": "持球自主創造投籃空間的能力仍屬發展階段。"
    }
  },
  {
    "id": 14,
    "rank": 14,
    "name": "Camden Hayes",
    "school": "Sierra Canyon",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "SG",
    "height": "6'5\"",
    "ppg": 18.9,
    "rpg": 4.3,
    "apg": 3.6,
    "spg": 1.2,
    "bpg": 0.3,
    "fgPct": 47.9,
    "threePct": 38,
    "ftPct": 84.1,
    "tsPct": 59.8,
    "efgPct": 55.2,
    "usgPct": 24,
    "astTo": 1.9,
    "ratings": {
      "scoring": 86,
      "playmaking": 80,
      "defense": 79,
      "rebounding": 71,
      "athleticism": 84
    },
    "scoutingNotes": {
      "strengths": "籃球智商極高的洛杉磯名校得分手，中距離急停與無球空切 timing 極佳。",
      "weaknesses": "對抗性與頂尖側翼的絕對速度相比略遜一籌。"
    }
  },
  {
    "id": 15,
    "rank": 15,
    "name": "Zaire Coleman",
    "school": "Montverde Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "PF",
    "height": "6'9\"",
    "ppg": 14.9,
    "rpg": 8.4,
    "apg": 2.5,
    "spg": 1.1,
    "bpg": 1.7,
    "fgPct": 55.8,
    "threePct": 32,
    "ftPct": 73.2,
    "tsPct": 60.4,
    "efgPct": 58.1,
    "usgPct": 19.6,
    "astTo": 1.5,
    "ratings": {
      "scoring": 78,
      "playmaking": 72,
      "defense": 87,
      "rebounding": 87,
      "athleticism": 88
    },
    "scoutingNotes": {
      "strengths": "極具紀律性的團隊型內線，擋拆掩護品質高且籃板卡位動作紮實。",
      "weaknesses": "進攻端球權有限，外線投射信心仍在建立中。"
    }
  },
  {
    "id": 16,
    "rank": 16,
    "name": "Devon Mitchell",
    "school": "IMG Academy",
    "level": "HS",
    "group": "2027 屆高中生",
    "position": "C",
    "height": "7'0\"",
    "ppg": 13.7,
    "rpg": 9.2,
    "apg": 1.4,
    "spg": 0.6,
    "bpg": 2.5,
    "fgPct": 61.9,
    "threePct": 20,
    "ftPct": 66.8,
    "tsPct": 63,
    "efgPct": 62.2,
    "usgPct": 18.8,
    "astTo": 1.1,
    "ratings": {
      "scoring": 76,
      "playmaking": 64,
      "defense": 89,
      "rebounding": 90,
      "athleticism": 84
    },
    "scoutingNotes": {
      "strengths": "標準七呎護框長人，卡位厚度充足，在聯防與沈退體系中極具價值。",
      "weaknesses": "換防外圍小後衛時橫移速度偏慢，低位腳步需持續打磨。"
    }
  },
  {
    "id": 17,
    "rank": 1,
    "name": "Yann Kamagate",
    "school": "St. Francis",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "C",
    "height": "7'0\"",
    "ppg": 16.9,
    "rpg": 10.8,
    "apg": 1.6,
    "spg": 0.8,
    "bpg": 3.1,
    "fgPct": 64.5,
    "threePct": 24,
    "ftPct": 70.2,
    "tsPct": 66.4,
    "efgPct": 65.1,
    "usgPct": 21.4,
    "astTo": 1.1,
    "ratings": {
      "scoring": 81,
      "playmaking": 65,
      "defense": 94,
      "rebounding": 94,
      "athleticism": 93
    },
    "scoutingNotes": {
      "strengths": "2028 屆最受矚目的護框巨獸，驚人的臂展與連續起跳能力讓他在禁區極具宰制力。",
      "weaknesses": "進攻技巧仍處於開發期，面對包夾時的傳球決策可再提升。"
    }
  },
  {
    "id": 18,
    "rank": 2,
    "name": "Colton Hiller",
    "school": "Coatesville",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "SF",
    "height": "6'6\"",
    "ppg": 21.6,
    "rpg": 6.6,
    "apg": 3.9,
    "spg": 1.5,
    "bpg": 0.7,
    "fgPct": 50.8,
    "threePct": 39.4,
    "ftPct": 83.5,
    "tsPct": 63.1,
    "efgPct": 58.2,
    "usgPct": 25,
    "astTo": 1.9,
    "ratings": {
      "scoring": 90,
      "playmaking": 81,
      "defense": 82,
      "rebounding": 78,
      "athleticism": 86
    },
    "scoutingNotes": {
      "strengths": "技巧極度純熟的早熟型側翼，三分投射精準且具備出色的持球與無球切換能力。",
      "weaknesses": "垂直爆發力不算頂尖，未來需強化上肢對抗性。"
    }
  },
  {
    "id": 19,
    "rank": 3,
    "name": "Josiah Rose",
    "school": "Faith Family Academy",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "PG",
    "height": "6'4\"",
    "ppg": 18.8,
    "rpg": 4.4,
    "apg": 6.7,
    "spg": 2,
    "bpg": 0.3,
    "fgPct": 47.5,
    "threePct": 37,
    "ftPct": 82.8,
    "tsPct": 58.6,
    "efgPct": 53.9,
    "usgPct": 25.6,
    "astTo": 2.4,
    "ratings": {
      "scoring": 85,
      "playmaking": 91,
      "defense": 84,
      "rebounding": 72,
      "athleticism": 89
    },
    "scoutingNotes": {
      "strengths": "擁有高控衛理想尺寸，球場視野極為開闊，變速過人與傳球創意十足。",
      "weaknesses": "體重仍處於增長期，面對高強度壓迫時失誤控制需更穩定。"
    }
  },
  {
    "id": 20,
    "rank": 4,
    "name": "Evan Willis",
    "school": "Utah Prep",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "SF",
    "height": "6'7\"",
    "ppg": 20.1,
    "rpg": 7.5,
    "apg": 2.9,
    "spg": 1.3,
    "bpg": 1.1,
    "fgPct": 49.4,
    "threePct": 38.1,
    "ftPct": 80.5,
    "tsPct": 60.9,
    "efgPct": 56.2,
    "usgPct": 24.2,
    "astTo": 1.5,
    "ratings": {
      "scoring": 88,
      "playmaking": 76,
      "defense": 85,
      "rebounding": 82,
      "athleticism": 90
    },
    "scoutingNotes": {
      "strengths": "高出手點的現代化高側翼，兼顧外線火力與弱邊協防覆蓋面積。",
      "weaknesses": "運球重心偏高，在半場遭遇貼身抄截時需加強護球動作。"
    }
  },
  {
    "id": 21,
    "rank": 5,
    "name": "Benjamin Berrouet",
    "school": "Dynamic Prep",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "PF",
    "height": "6'7\"",
    "ppg": 18.3,
    "rpg": 9,
    "apg": 2.5,
    "spg": 1.2,
    "bpg": 1.5,
    "fgPct": 53.6,
    "threePct": 33.8,
    "ftPct": 75.4,
    "tsPct": 60.1,
    "efgPct": 56.9,
    "usgPct": 22.8,
    "astTo": 1.4,
    "ratings": {
      "scoring": 84,
      "playmaking": 72,
      "defense": 86,
      "rebounding": 89,
      "athleticism": 91
    },
    "scoutingNotes": {
      "strengths": "運動能量爆棚的矮壯機動四號位，籃板拼搶與轉換快攻跟進意識極佳。",
      "weaknesses": "身高在四號位略顯不足，必須將三分命中率穩定拉升至 36% 以上。"
    }
  },
  {
    "id": 22,
    "rank": 6,
    "name": "Isaiah Hamilton",
    "school": "Montverde Academy",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "SF",
    "height": "6'7\"",
    "ppg": 17.5,
    "rpg": 6.2,
    "apg": 3.2,
    "spg": 1.6,
    "bpg": 0.9,
    "fgPct": 48.9,
    "threePct": 36.4,
    "ftPct": 79.1,
    "tsPct": 58.9,
    "efgPct": 54.6,
    "usgPct": 22.5,
    "astTo": 1.7,
    "ratings": {
      "scoring": 83,
      "playmaking": 78,
      "defense": 88,
      "rebounding": 78,
      "athleticism": 92
    },
    "scoutingNotes": {
      "strengths": "身體協調性與橫移速度皆屬頂尖，在名校體系下已展現出優異的雙向側翼潛質。",
      "weaknesses": "自主持球創造中距離跳投的能力仍在打磨中。"
    }
  },
  {
    "id": 23,
    "rank": 7,
    "name": "Bryceon Pierce",
    "school": "Oak Hill Academy",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "SG",
    "height": "6'5\"",
    "ppg": 19.4,
    "rpg": 4.8,
    "apg": 3,
    "spg": 1.4,
    "bpg": 0.4,
    "fgPct": 48.1,
    "threePct": 38.8,
    "ftPct": 83.2,
    "tsPct": 60.7,
    "efgPct": 56,
    "usgPct": 24.4,
    "astTo": 1.6,
    "ratings": {
      "scoring": 87,
      "playmaking": 76,
      "defense": 82,
      "rebounding": 73,
      "athleticism": 87
    },
    "scoutingNotes": {
      "strengths": "投籃手感極為柔軟的二號位新星，擅長透過無球跑動製造空檔三分。",
      "weaknesses": "面對緊貼防守時的切入終結與罰球製造率可再提升。"
    }
  },
  {
    "id": 24,
    "rank": 8,
    "name": "Karson Boyd",
    "school": "Southeastern Prep",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "PG",
    "height": "6'1\"",
    "ppg": 16.5,
    "rpg": 3.7,
    "apg": 6.2,
    "spg": 1.8,
    "bpg": 0.2,
    "fgPct": 45.8,
    "threePct": 36.9,
    "ftPct": 84,
    "tsPct": 57.4,
    "efgPct": 52.5,
    "usgPct": 23.1,
    "astTo": 2.3,
    "ratings": {
      "scoring": 80,
      "playmaking": 88,
      "defense": 81,
      "rebounding": 66,
      "athleticism": 85
    },
    "scoutingNotes": {
      "strengths": "控球基本功紮實，傳球時機果斷，擅長在快節奏比賽中串聯隊友。",
      "weaknesses": "受限於身材厚度，在禁區擁擠時終結效率偏低。"
    }
  },
  {
    "id": 25,
    "rank": 9,
    "name": "Damian Reyes",
    "school": "Compass Prep",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "PF",
    "height": "6'9\"",
    "ppg": 15.6,
    "rpg": 8.6,
    "apg": 2.1,
    "spg": 0.9,
    "bpg": 1.8,
    "fgPct": 54,
    "threePct": 31.5,
    "ftPct": 72,
    "tsPct": 58.9,
    "efgPct": 56.4,
    "usgPct": 20.5,
    "astTo": 1.3,
    "ratings": {
      "scoring": 79,
      "playmaking": 69,
      "defense": 85,
      "rebounding": 87,
      "athleticism": 86
    },
    "scoutingNotes": {
      "strengths": "低位腳步與藍領苦工意識極佳，能夠穩定貢獻雙十級別的籃板與防守能量。",
      "weaknesses": "外線射程與罰球穩定度仍需長期強化。"
    }
  },
  {
    "id": 26,
    "rank": 10,
    "name": "Xavier Okafor",
    "school": "Prolific Prep",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "C",
    "height": "6'11\"",
    "ppg": 14.2,
    "rpg": 9.7,
    "apg": 1.3,
    "spg": 0.6,
    "bpg": 2.7,
    "fgPct": 62.5,
    "threePct": 18,
    "ftPct": 65.4,
    "tsPct": 63.1,
    "efgPct": 62.7,
    "usgPct": 18.9,
    "astTo": 1,
    "ratings": {
      "scoring": 75,
      "playmaking": 62,
      "defense": 90,
      "rebounding": 91,
      "athleticism": 87
    },
    "scoutingNotes": {
      "strengths": "擁有出色的肩寬與垂直起跳高度，是極具潛力的防守錨點型中鋒。",
      "weaknesses": "進攻端目前主要仰賴吃餅與補籃，自主技巧尚待開發。"
    }
  },
  {
    "id": 27,
    "rank": 11,
    "name": "Landon Mercer",
    "school": "Sierra Canyon",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "SG",
    "height": "6'4\"",
    "ppg": 18.1,
    "rpg": 4.5,
    "apg": 3.3,
    "spg": 1.5,
    "bpg": 0.3,
    "fgPct": 47.2,
    "threePct": 37.9,
    "ftPct": 81.9,
    "tsPct": 59.3,
    "efgPct": 54.8,
    "usgPct": 23.6,
    "astTo": 1.7,
    "ratings": {
      "scoring": 84,
      "playmaking": 77,
      "defense": 83,
      "rebounding": 71,
      "athleticism": 85
    },
    "scoutingNotes": {
      "strengths": "轉換進攻嗅覺敏銳，急停跳投與防守搶斷意識皆超出同齡平均。",
      "weaknesses": "需要增加左手突破比例，讓進攻路線更具不可預測性。"
    }
  },
  {
    "id": 28,
    "rank": 12,
    "name": "Titus Navarro",
    "school": "Link Academy",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "PG",
    "height": "6'2\"",
    "ppg": 15.9,
    "rpg": 4,
    "apg": 5.8,
    "spg": 1.7,
    "bpg": 0.2,
    "fgPct": 46.5,
    "threePct": 36.2,
    "ftPct": 83.4,
    "tsPct": 57.8,
    "efgPct": 53.1,
    "usgPct": 22.7,
    "astTo": 2.4,
    "ratings": {
      "scoring": 79,
      "playmaking": 87,
      "defense": 82,
      "rebounding": 68,
      "athleticism": 84
    },
    "scoutingNotes": {
      "strengths": "打球冷靜沉著，失誤率極低，具備優秀的半場戰術執行力。",
      "weaknesses": "個人得分爆發力與身體對抗強度仍在成長中。"
    }
  },
  {
    "id": 29,
    "rank": 13,
    "name": "Gabriel Mensah",
    "school": "Brewster Academy",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "SF",
    "height": "6'8\"",
    "ppg": 14.8,
    "rpg": 6.8,
    "apg": 2.4,
    "spg": 1.3,
    "bpg": 1.2,
    "fgPct": 49,
    "threePct": 34.5,
    "ftPct": 75.8,
    "tsPct": 57.2,
    "efgPct": 53.6,
    "usgPct": 20.1,
    "astTo": 1.5,
    "ratings": {
      "scoring": 77,
      "playmaking": 71,
      "defense": 86,
      "rebounding": 80,
      "athleticism": 89
    },
    "scoutingNotes": {
      "strengths": "臂展驚人的鋒線防守胚子，封阻與干擾外線投籃能力極為突出。",
      "weaknesses": "三分線外穩定度與運球基本功仍需持續打磨。"
    }
  },
  {
    "id": 30,
    "rank": 14,
    "name": "Noah Callahan",
    "school": "Utah Prep",
    "level": "HS",
    "group": "2028 屆高中生",
    "position": "PF",
    "height": "6'9\"",
    "ppg": 16.1,
    "rpg": 7.9,
    "apg": 2.8,
    "spg": 0.9,
    "bpg": 1.3,
    "fgPct": 51.2,
    "threePct": 36.9,
    "ftPct": 79.5,
    "tsPct": 60.8,
    "efgPct": 56.9,
    "usgPct": 21.3,
    "astTo": 1.8,
    "ratings": {
      "scoring": 80,
      "playmaking": 76,
      "defense": 79,
      "rebounding": 82,
      "athleticism": 81
    },
    "scoutingNotes": {
      "strengths": "具備高位策應與三分拉空間能力的技術流四號位，球風無私。",
      "weaknesses": "橫移速度面對頂尖運動型前鋒時略顯吃力。"
    }
  },
  {
    "id": 31,
    "rank": 1,
    "name": "Thomas Haugh",
    "school": "Florida",
    "level": "NCAA",
    "group": "SEC",
    "position": "SF",
    "height": "6'9\"",
    "ppg": 17.1,
    "rpg": 6.1,
    "apg": 2.1,
    "spg": 1.1,
    "bpg": 0.9,
    "fgPct": 46,
    "threePct": 37.2,
    "ftPct": 81.5,
    "tsPct": 59.8,
    "efgPct": 54.6,
    "usgPct": 22.8,
    "astTo": 1.7,
    "ratings": {
      "scoring": 84,
      "playmaking": 73,
      "defense": 86,
      "rebounding": 79,
      "athleticism": 82
    },
    "scoutingNotes": {
      "strengths": "成熟度極高的冠軍級體系側翼，三分投射與協防意識兼備，是即戰力型 3D 模板。",
      "weaknesses": "自主持球創造高難度單打的能力有限，面對頂尖小後衛橫移略吃力。"
    }
  },
  {
    "id": 32,
    "rank": 2,
    "name": "Alex Condon",
    "school": "Florida",
    "level": "NCAA",
    "group": "SEC",
    "position": "PF",
    "height": "6'11\"",
    "ppg": 14.8,
    "rpg": 8.6,
    "apg": 2.4,
    "spg": 0.8,
    "bpg": 1.6,
    "fgPct": 54.2,
    "threePct": 33,
    "ftPct": 74.2,
    "tsPct": 61.5,
    "efgPct": 57.9,
    "usgPct": 20.9,
    "astTo": 1.6,
    "ratings": {
      "scoring": 80,
      "playmaking": 74,
      "defense": 88,
      "rebounding": 89,
      "athleticism": 83
    },
    "scoutingNotes": {
      "strengths": "強硬且極具團隊意識的內線核心，籃板保護、掩護品質與護框判斷皆屬 SEC 頂尖。",
      "weaknesses": "三分線外穩定度與面對包夾時的下球終結仍可再精進。"
    }
  },
  {
    "id": 33,
    "rank": 3,
    "name": "Amari Allen",
    "school": "Alabama",
    "level": "NCAA",
    "group": "SEC",
    "position": "SF",
    "height": "6'6\"",
    "ppg": 14.6,
    "rpg": 6.9,
    "apg": 4.5,
    "spg": 1.4,
    "bpg": 0.6,
    "fgPct": 44.6,
    "threePct": 36.8,
    "ftPct": 79,
    "tsPct": 56.9,
    "efgPct": 52.1,
    "usgPct": 22.4,
    "astTo": 2.2,
    "ratings": {
      "scoring": 80,
      "playmaking": 86,
      "defense": 83,
      "rebounding": 81,
      "athleticism": 84
    },
    "scoutingNotes": {
      "strengths": "擁有後衛等級傳球視野的高側翼發動機，在阿拉巴馬快節奏體系下如魚得水。",
      "weaknesses": "兩分球禁區對抗終結效率偏低，拋投與身體對抗細節仍待加強。"
    }
  },
  {
    "id": 34,
    "rank": 4,
    "name": "Malachi Moreno",
    "school": "Kentucky",
    "level": "NCAA",
    "group": "SEC",
    "position": "C",
    "height": "7'0\"",
    "ppg": 15.8,
    "rpg": 9,
    "apg": 3.5,
    "spg": 0.7,
    "bpg": 2,
    "fgPct": 65.3,
    "threePct": 22,
    "ftPct": 71,
    "tsPct": 67.2,
    "efgPct": 65.8,
    "usgPct": 21.9,
    "astTo": 1.9,
    "ratings": {
      "scoring": 83,
      "playmaking": 82,
      "defense": 90,
      "rebounding": 90,
      "athleticism": 85
    },
    "scoutingNotes": {
      "strengths": "兼具七呎尺寸與高位策應球商的現代型中鋒，手遞手掩護威脅性極高。",
      "weaknesses": "外線三分仍在開發中，全場高速折返的體能續航力可再提升。"
    }
  },
  {
    "id": 35,
    "rank": 5,
    "name": "Tahaad Pettiford",
    "school": "Auburn",
    "level": "NCAA",
    "group": "SEC",
    "position": "PG",
    "height": "6'1\"",
    "ppg": 16.4,
    "rpg": 3.1,
    "apg": 4.8,
    "spg": 1.5,
    "bpg": 0.2,
    "fgPct": 44.2,
    "threePct": 38.4,
    "ftPct": 84.5,
    "tsPct": 58.1,
    "efgPct": 53.6,
    "usgPct": 25.7,
    "astTo": 2,
    "ratings": {
      "scoring": 85,
      "playmaking": 84,
      "defense": 78,
      "rebounding": 64,
      "athleticism": 88
    },
    "scoutingNotes": {
      "strengths": "極具爆發力與大心臟的左手後衛，急停三分與擋拆突破極難防範。",
      "weaknesses": "受限於身高條件，防守端面對高大後衛單打時較為吃虧。"
    }
  },
  {
    "id": 36,
    "rank": 6,
    "name": "Felix Okpara",
    "school": "Tennessee",
    "level": "NCAA",
    "group": "SEC",
    "position": "C",
    "height": "6'11\"",
    "ppg": 11.2,
    "rpg": 8.3,
    "apg": 1.2,
    "spg": 0.6,
    "bpg": 2.6,
    "fgPct": 63.1,
    "threePct": 0,
    "ftPct": 64.5,
    "tsPct": 64.2,
    "efgPct": 63.1,
    "usgPct": 16.8,
    "astTo": 1,
    "ratings": {
      "scoring": 72,
      "playmaking": 60,
      "defense": 93,
      "rebounding": 89,
      "athleticism": 90
    },
    "scoutingNotes": {
      "strengths": "全美頂尖的垂直護框大閘，擋拆順下終結與防守威嚇力完美契合田納西鐵血防線。",
      "weaknesses": "缺乏中遠距離投射能力，進攻手段較為單純。"
    }
  },
  {
    "id": 37,
    "rank": 7,
    "name": "Patrick Ngongba II",
    "school": "Duke",
    "level": "NCAA",
    "group": "ACC",
    "position": "C",
    "height": "6'11\"",
    "ppg": 12.8,
    "rpg": 6.8,
    "apg": 2.9,
    "spg": 0.7,
    "bpg": 1.8,
    "fgPct": 60.6,
    "threePct": 25,
    "ftPct": 72.5,
    "tsPct": 64.1,
    "efgPct": 61.2,
    "usgPct": 20.1,
    "astTo": 1.7,
    "ratings": {
      "scoring": 78,
      "playmaking": 79,
      "defense": 88,
      "rebounding": 83,
      "athleticism": 81
    },
    "scoutingNotes": {
      "strengths": "內線厚度充足且傳球視野極佳的傳統藍血中鋒，掩護品質與防守站位相當紮實。",
      "weaknesses": "爆發力與橫移速度屬於普通，籃板衝搶範圍有限。"
    }
  },
  {
    "id": 38,
    "rank": 8,
    "name": "John Blackwell",
    "school": "Duke",
    "level": "NCAA",
    "group": "ACC",
    "position": "SG",
    "height": "6'4\"",
    "ppg": 19.1,
    "rpg": 5.2,
    "apg": 3.1,
    "spg": 1.3,
    "bpg": 0.3,
    "fgPct": 46.8,
    "threePct": 37.9,
    "ftPct": 83.8,
    "tsPct": 60.4,
    "efgPct": 55.2,
    "usgPct": 26.2,
    "astTo": 1.6,
    "ratings": {
      "scoring": 89,
      "playmaking": 78,
      "defense": 82,
      "rebounding": 75,
      "athleticism": 85
    },
    "scoutingNotes": {
      "strengths": "經歷多季洗禮的強悍雙能衛，製造犯規能力與關鍵時刻得分穩定度極佳。",
      "weaknesses": "失誤控制與面對高大側翼壓迫時的傳球視野仍可再優化。"
    }
  },
  {
    "id": 39,
    "rank": 9,
    "name": "Ian Jackson",
    "school": "North Carolina",
    "level": "NCAA",
    "group": "ACC",
    "position": "SG",
    "height": "6'4\"",
    "ppg": 17.8,
    "rpg": 4.1,
    "apg": 2.6,
    "spg": 1.2,
    "bpg": 0.4,
    "fgPct": 47.4,
    "threePct": 37,
    "ftPct": 80.2,
    "tsPct": 58.9,
    "efgPct": 54.4,
    "usgPct": 25.1,
    "astTo": 1.4,
    "ratings": {
      "scoring": 87,
      "playmaking": 74,
      "defense": 80,
      "rebounding": 70,
      "athleticism": 91
    },
    "scoutingNotes": {
      "strengths": "勁爆的轉換快攻終結者，具備多層次得分手段與極具侵略性的第一步切入。",
      "weaknesses": "無球防守時的專注度偶有起伏，組織串聯能力仍屬輔助角色。"
    }
  },
  {
    "id": 40,
    "rank": 10,
    "name": "Kasean Pryor",
    "school": "Louisville",
    "level": "NCAA",
    "group": "ACC",
    "position": "PF",
    "height": "6'10\"",
    "ppg": 15.2,
    "rpg": 7.4,
    "apg": 2.3,
    "spg": 1.3,
    "bpg": 1.2,
    "fgPct": 48.2,
    "threePct": 35.6,
    "ftPct": 80,
    "tsPct": 58.7,
    "efgPct": 53.9,
    "usgPct": 22,
    "astTo": 1.5,
    "ratings": {
      "scoring": 81,
      "playmaking": 73,
      "defense": 83,
      "rebounding": 82,
      "athleticism": 84
    },
    "scoutingNotes": {
      "strengths": "能裡能外的高機動型前鋒，面框突破與防守抄截判斷皆相當靈活。",
      "weaknesses": "身材偏瘦，面對強壯內線時的卡位抗壓性略顯不足。"
    }
  },
  {
    "id": 41,
    "rank": 11,
    "name": "Motiejus Krivas",
    "school": "Arizona",
    "level": "NCAA",
    "group": "Big 12",
    "position": "C",
    "height": "7'2\"",
    "ppg": 14.4,
    "rpg": 8.8,
    "apg": 1.9,
    "spg": 0.5,
    "bpg": 1.7,
    "fgPct": 59.8,
    "threePct": 0,
    "ftPct": 76.4,
    "tsPct": 63.9,
    "efgPct": 59.8,
    "usgPct": 21.8,
    "astTo": 1.4,
    "ratings": {
      "scoring": 82,
      "playmaking": 71,
      "defense": 85,
      "rebounding": 90,
      "athleticism": 78
    },
    "scoutingNotes": {
      "strengths": "歐陸系重型七呎二中鋒，低位放球手感柔和且擋拆順下效率極為穩定。",
      "weaknesses": "缺乏三分射程，換防外圍小後衛時橫移速度偏慢。"
    }
  },
  {
    "id": 42,
    "rank": 12,
    "name": "Rob Wright III",
    "school": "BYU",
    "level": "NCAA",
    "group": "Big 12",
    "position": "PG",
    "height": "6'1\"",
    "ppg": 18.1,
    "rpg": 3.5,
    "apg": 5.1,
    "spg": 1.4,
    "bpg": 0.2,
    "fgPct": 46.7,
    "threePct": 37.6,
    "ftPct": 84.9,
    "tsPct": 59.2,
    "efgPct": 54.3,
    "usgPct": 26.5,
    "astTo": 2.1,
    "ratings": {
      "scoring": 87,
      "playmaking": 86,
      "defense": 79,
      "rebounding": 67,
      "athleticism": 86
    },
    "scoutingNotes": {
      "strengths": "極具節奏感的進攻發動機，擋拆後的急停中距離與外線投射威脅十足。",
      "weaknesses": "受限於身高條件，防守端在換防時容易成為對手點名對象。"
    }
  },
  {
    "id": 43,
    "rank": 13,
    "name": "Jojo Tugler",
    "school": "Houston",
    "level": "NCAA",
    "group": "Big 12",
    "position": "PF",
    "height": "6'8\"",
    "ppg": 11.4,
    "rpg": 7.9,
    "apg": 1.6,
    "spg": 1.5,
    "bpg": 2.4,
    "fgPct": 55.6,
    "threePct": 28,
    "ftPct": 66.2,
    "tsPct": 58.9,
    "efgPct": 56.4,
    "usgPct": 18.2,
    "astTo": 1.2,
    "ratings": {
      "scoring": 73,
      "playmaking": 66,
      "defense": 95,
      "rebounding": 87,
      "athleticism": 92
    },
    "scoutingNotes": {
      "strengths": "全美最具窒息感的多功能防守怪物，驚人臂展讓他能從禁區換防到三分線外。",
      "weaknesses": "外線投籃與自主進攻手段仍屬藍領終結層級。"
    }
  },
  {
    "id": 44,
    "rank": 14,
    "name": "Flory Bidunga",
    "school": "Kansas",
    "level": "NCAA",
    "group": "Big 12",
    "position": "C",
    "height": "6'9\"",
    "ppg": 13.5,
    "rpg": 8.4,
    "apg": 1.5,
    "spg": 0.8,
    "bpg": 2.3,
    "fgPct": 66.1,
    "threePct": 0,
    "ftPct": 65,
    "tsPct": 66.8,
    "efgPct": 66.1,
    "usgPct": 19.3,
    "astTo": 1.1,
    "ratings": {
      "scoring": 77,
      "playmaking": 63,
      "defense": 91,
      "rebounding": 89,
      "athleticism": 95
    },
    "scoutingNotes": {
      "strengths": "體能極其勁爆的現代小球中鋒，擋拆空接與轉換快攻轟炸籃框能力一流。",
      "weaknesses": "缺乏中遠距離射程，罰球線穩定度仍是需要克服的課題。"
    }
  },
  {
    "id": 45,
    "rank": 15,
    "name": "Milan Momcilovic",
    "school": "Iowa State",
    "level": "NCAA",
    "group": "Big 12",
    "position": "PF",
    "height": "6'8\"",
    "ppg": 14.9,
    "rpg": 4.4,
    "apg": 2,
    "spg": 0.7,
    "bpg": 0.5,
    "fgPct": 47.6,
    "threePct": 40.8,
    "ftPct": 86.2,
    "tsPct": 62.3,
    "efgPct": 58.4,
    "usgPct": 20.8,
    "astTo": 1.6,
    "ratings": {
      "scoring": 83,
      "playmaking": 72,
      "defense": 76,
      "rebounding": 71,
      "athleticism": 74
    },
    "scoutingNotes": {
      "strengths": "極具威脅性的高砲塔型延伸四號，擁有無死角的三分射程與優雅的翻身跳投。",
      "weaknesses": "橫移速度與垂直爆發力偏弱，防守端需仰賴團隊體系掩護。"
    }
  },
  {
    "id": 46,
    "rank": 16,
    "name": "Jeremy Fears Jr.",
    "school": "Michigan State",
    "level": "NCAA",
    "group": "Big Ten",
    "position": "PG",
    "height": "6'2\"",
    "ppg": 15.2,
    "rpg": 3.2,
    "apg": 9.4,
    "spg": 1.7,
    "bpg": 0.2,
    "fgPct": 43.1,
    "threePct": 34.5,
    "ftPct": 79.8,
    "tsPct": 55.2,
    "efgPct": 49.4,
    "usgPct": 24.3,
    "astTo": 3.4,
    "ratings": {
      "scoring": 78,
      "playmaking": 96,
      "defense": 86,
      "rebounding": 67,
      "athleticism": 84
    },
    "scoutingNotes": {
      "strengths": "全美最具統治力的傳統控球大師，場均接近雙十的助攻與極佳的助攻失誤比。",
      "weaknesses": "外線三分與禁區終結命中率偏低，需要提升得分威脅性。"
    }
  },
  {
    "id": 47,
    "rank": 17,
    "name": "Trey Kaufman-Renn",
    "school": "Purdue",
    "level": "NCAA",
    "group": "Big Ten",
    "position": "PF",
    "height": "6'9\"",
    "ppg": 18.6,
    "rpg": 7.2,
    "apg": 2.6,
    "spg": 0.8,
    "bpg": 0.7,
    "fgPct": 56.4,
    "threePct": 35,
    "ftPct": 73.5,
    "tsPct": 61.9,
    "efgPct": 58.1,
    "usgPct": 25.4,
    "astTo": 1.5,
    "ratings": {
      "scoring": 88,
      "playmaking": 76,
      "defense": 79,
      "rebounding": 82,
      "athleticism": 79
    },
    "scoutingNotes": {
      "strengths": "普渡大學低位進攻支柱，禁區腳步變化極多且中距離拋投手感細膩。",
      "weaknesses": "護框封阻能力偏弱，面對高大運動型四號位防守壓力較大。"
    }
  },
  {
    "id": 48,
    "rank": 18,
    "name": "Aday Mara",
    "school": "UCLA",
    "level": "NCAA",
    "group": "Big Ten",
    "position": "C",
    "height": "7'3\"",
    "ppg": 13.1,
    "rpg": 7.8,
    "apg": 2.8,
    "spg": 0.5,
    "bpg": 2.2,
    "fgPct": 59.2,
    "threePct": 25,
    "ftPct": 72,
    "tsPct": 62.6,
    "efgPct": 59.6,
    "usgPct": 21,
    "astTo": 1.6,
    "ratings": {
      "scoring": 78,
      "playmaking": 80,
      "defense": 87,
      "rebounding": 86,
      "athleticism": 76
    },
    "scoutingNotes": {
      "strengths": "擁有罕見的七呎三身高與卓越的高位傳球視野，是極具特色的歐陸中樞。",
      "weaknesses": "移動速度偏慢，在高速攻防轉換中容易陷入被動。"
    }
  },
  {
    "id": 49,
    "rank": 19,
    "name": "Braylon Mullins",
    "school": "UConn",
    "level": "NCAA",
    "group": "Big East",
    "position": "SG",
    "height": "6'6\"",
    "ppg": 16.3,
    "rpg": 3.5,
    "apg": 2.1,
    "spg": 1.1,
    "bpg": 0.3,
    "fgPct": 43.8,
    "threePct": 39.5,
    "ftPct": 86,
    "tsPct": 59.4,
    "efgPct": 55.7,
    "usgPct": 23.6,
    "astTo": 1.5,
    "ratings": {
      "scoring": 85,
      "playmaking": 72,
      "defense": 78,
      "rebounding": 68,
      "athleticism": 81
    },
    "scoutingNotes": {
      "strengths": "教科書等級的無球繞掩護射手，出手速度快且射程遠，完美契合 UConn 戰術體系。",
      "weaknesses": "體重偏單薄，面對高強度身體碰撞時的兩分終結效率需提升。"
    }
  },
  {
    "id": 50,
    "rank": 20,
    "name": "Chase Ross",
    "school": "Marquette",
    "level": "NCAA",
    "group": "Big East",
    "position": "SF",
    "height": "6'5\"",
    "ppg": 15.6,
    "rpg": 4.8,
    "apg": 2.9,
    "spg": 2.1,
    "bpg": 0.7,
    "fgPct": 47.9,
    "threePct": 36.8,
    "ftPct": 80.5,
    "tsPct": 59.5,
    "efgPct": 55,
    "usgPct": 22.1,
    "astTo": 1.8,
    "ratings": {
      "scoring": 82,
      "playmaking": 77,
      "defense": 91,
      "rebounding": 74,
      "athleticism": 89
    },
    "scoutingNotes": {
      "strengths": "極具侵略性的外圍防守鎖，抄截製造反擊能力與團隊拼勁皆屬 Big East 頂尖。",
      "weaknesses": "半場自主創造單打投籃的能力屬於輔助角色，外線出手量偏保守。"
    }
  }
]
        [players.json](https://github.com/user-attachments/files/36747085/players.json)


        // 初始渲染
        render();
    </script>
</body>
</html>
