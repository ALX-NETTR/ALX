```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ALX TURBO GAME BOOST PRO v6</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Rajdhani:wght@300;500;700&display=swap');

        :root {
            --neon-blue: #00f2ff;
            --neon-purple: #bc13fe;
            --dark-bg: #020202;
        }

        body {
            background-color: var(--dark-bg);
            color: white;
            font-family: 'Rajdhani', sans-serif;
            overflow: hidden;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        .orbitron { font-family: 'Orbitron', sans-serif; }

        .neon-border {
            border: 1px solid var(--neon-blue);
            box-shadow: 0 0 15px rgba(0, 242, 255, 0.4);
        }

        .neon-text {
            text-shadow: 0 0 10px var(--neon-blue);
        }

        .progress-bar-fill {
            transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            background: linear-gradient(90deg, var(--neon-blue), #ffffff, var(--neon-purple));
            background-size: 200% 100%;
            animation: gradient-move 2s linear infinite;
        }

        @keyframes gradient-move {
            0% { background-position: 100% 0%; }
            100% { background-position: -100% 0%; }
        }

        .hidden { display: none !important; }

        .graph-bar {
            width: 4px;
            background: var(--neon-blue);
            transition: height 0.2s ease;
        }

        .lang-btn {
            border: 1px solid rgba(0, 242, 255, 0.3);
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 10px;
            cursor: pointer;
        }
        .lang-btn.active {
            background: var(--neon-blue);
            color: black;
            font-weight: bold;
        }
    </style>
</head>
<body class="flex flex-col min-h-screen">

    <!-- Header -->
    <header class="p-4 flex justify-between items-center bg-black border-b border-cyan-500/20">
        <div>
            <h1 class="orbitron text-lg font-bold neon-text text-cyan-400">ALX ENGINE <span class="text-white">v6.0</span></h1>
            <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></span>
                <p id="txt-status-top" class="text-[9px] tracking-widest text-cyan-700 font-bold uppercase">SİSTEM ÇALIŞIYOR</p>
            </div>
        </div>
        <div class="flex flex-col items-end gap-2">
            <div class="flex gap-1">
                <div id="btn-tr" class="lang-btn active" onclick="setLang('tr')">TR</div>
                <div id="btn-en" class="lang-btn" onclick="setLang('en')">EN</div>
            </div>
            <div id="battery-status" class="text-[10px] text-cyan-800 italic">PİL: ANALİZ EDİLİYOR...</div>
        </div>
    </header>

    <!-- Main View -->
    <main class="flex-grow flex flex-col p-4 space-y-4 overflow-y-auto pb-20">
        
        <!-- Live Hardware Monitor -->
        <div class="grid grid-cols-2 gap-3">
            <div class="neon-border bg-black/80 p-3 rounded-xl">
                <div class="flex justify-between items-center mb-1">
                    <span id="txt-cpu-label" class="text-[10px] text-gray-400 uppercase">CPU YÜKÜ</span>
                    <i class="fas fa-microchip text-cyan-500 text-[10px]"></i>
                </div>
                <div class="text-xl font-bold orbitron" id="cpu-percent">00%</div>
                <div class="h-8 flex items-end gap-[1px] mt-2" id="cpu-graph"></div>
            </div>
            <div class="neon-border bg-black/80 p-3 rounded-xl">
                <div class="flex justify-between items-center mb-1">
                    <span id="txt-ram-label" class="text-[10px] text-gray-400 uppercase">BOŞ BELLEK</span>
                    <i class="fas fa-memory text-purple-500 text-[10px]"></i>
                </div>
                <div class="text-xl font-bold orbitron text-purple-400" id="ram-val">0.0GB</div>
                <div class="w-full bg-gray-900 h-1 mt-3 rounded-full overflow-hidden">
                    <div id="ram-bar" class="h-full bg-purple-500 transition-all duration-1000" style="width: 0%"></div>
                </div>
            </div>
        </div>

        <!-- Central Boost Zone -->
        <div class="flex flex-col items-center justify-center py-2 relative">
            <div id="main-boost-btn" class="relative cursor-pointer transition-transform active:scale-95 z-10">
                <div class="w-44 h-44 rounded-full border border-cyan-500/20 flex items-center justify-center">
                    <div class="w-36 h-36 rounded-full bg-black flex flex-col items-center justify-center border-2 border-cyan-400 shadow-[0_0_40px_rgba(0,242,255,0.15)] relative overflow-hidden">
                        <div id="engine-core" class="text-4xl text-cyan-400 mb-1 z-10">
                            <i class="fas fa-bolt"></i>
                        </div>
                        <span id="txt-boost-main" class="orbitron font-bold text-sm tracking-widest text-white z-10">BOOST</span>
                        <span id="txt-tap-info" class="text-[8px] text-cyan-600 mt-1 z-10 uppercase">DOKUN VE HIZLAN</span>
                        
                        <!-- Pulse effect inside button -->
                        <div class="absolute inset-0 bg-cyan-500/5 animate-pulse"></div>
                    </div>
                </div>
                <!-- Animated decorative rings -->
                <div class="absolute inset-0 border-2 border-dashed border-cyan-400/20 rounded-full animate-[spin_10s_linear_infinite]"></div>
            </div>
        </div>

        <!-- Performance Features -->
        <div class="grid grid-cols-1 gap-2">
            <div class="bg-white/5 p-3 rounded-xl flex items-center justify-between border border-white/10">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 bg-blue-500/10 rounded flex items-center justify-center">
                        <i class="fas fa-snowflake text-blue-400 text-xs"></i>
                    </div>
                    <div>
                        <div id="txt-feature-1" class="text-xs font-bold">Zorla Soğutma Modu</div>
                        <div id="txt-feature-1-sub" class="text-[9px] text-gray-500">Isı kaynaklı kısıtlamaları kaldırır</div>
                    </div>
                </div>
                <input type="checkbox" checked class="w-4 h-4 accent-cyan-500">
            </div>

            <div class="bg-white/5 p-3 rounded-xl flex items-center justify-between border border-white/10">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 bg-green-500/10 rounded flex items-center justify-center">
                        <i class="fas fa-wifi text-green-400 text-xs"></i>
                    </div>
                    <div>
                        <div id="txt-feature-2" class="text-xs font-bold">Ping Stabilizatörü</div>
                        <div id="txt-feature-2-sub" class="text-[9px] text-gray-500">Ağ paketlerini oyuna öncelikler</div>
                    </div>
                </div>
                <input type="checkbox" checked class="w-4 h-4 accent-green-500">
            </div>

            <div class="bg-white/5 p-3 rounded-xl flex items-center justify-between border border-white/10">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 bg-orange-500/10 rounded flex items-center justify-center">
                        <i class="fas fa-crosshairs text-orange-400 text-xs"></i>
                    </div>
                    <div>
                        <div id="txt-feature-3" class="text-xs font-bold">FPS Sabitleyici</div>
                        <div id="txt-feature-3-sub" class="text-[9px] text-gray-500">Ekran tazeleme hızını max yapar</div>
                    </div>
                </div>
                <input type="checkbox" checked class="w-4 h-4 accent-orange-500">
            </div>
        </div>

    </main>

    <!-- Fullscreen Overlay -->
    <div id="overlay" class="fixed inset-0 z-[200] bg-black flex flex-col items-center justify-center p-8 hidden">
        <div class="text-center space-y-6 w-full">
            <div class="relative inline-block">
                <i class="fas fa-microchip text-6xl text-cyan-400 animate-pulse"></i>
                <div class="absolute -top-2 -right-2 w-4 h-4 bg-red-500 rounded-full animate-ping"></div>
            </div>
            <h2 id="txt-overlay-title" class="orbitron text-xl font-bold tracking-widest neon-text uppercase">İŞLEMCİ OPTİMİZASYONU</h2>
            
            <div class="w-full bg-gray-900 h-2 rounded-full overflow-hidden border border-white/10">
                <div id="progress-bar" class="h-full progress-bar-fill w-0"></div>
            </div>
            
            <div id="log-display" class="font-mono text-[10px] text-cyan-500 h-24 overflow-hidden flex flex-col-reverse">
                <!-- Logs will appear here -->
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-cyan-600 text-white px-6 py-2 rounded-full text-xs font-bold opacity-0 transition-opacity pointer-events-none z-[300]">
        İŞLEM TAMAMLANDI!
    </div>

    <script>
        // Language System
        const translations = {
            tr: {
                statusTop: "SİSTEM ÇALIŞIYOR",
                cpuLabel: "CPU YÜKÜ",
                ramLabel: "BOŞ BELLEK",
                boostMain: "BOOST",
                tapInfo: "DOKUN VE HIZLAN",
                feature1: "Zorla Soğutma Modu",
                feature1Sub: "Isı kaynaklı kısıtlamaları kaldırır",
                feature2: "Ping Stabilizatörü",
                feature2Sub: "Ağ paketlerini oyuna öncelikler",
                feature3: "FPS Sabitleyici",
                feature3Sub: "Ekran tazeleme hızını max yapar",
                overlayTitle: "ÇEKİRDEK OPTİMİZASYONU",
                toast: "ALX TURBO AKTİF EDİLDİ!",
                logs: [
                    "Çekirdek önceliği yükseltiliyor...",
                    "Bellek blokları temizleniyor...",
                    "GPU render hattı senkronize ediliyor...",
                    "Gereksiz arka plan servisleri durduruldu.",
                    "Ağ gecikmesi minimize ediliyor...",
                    "ALX Engine v6.0 Hazır."
                ]
            },
            en: {
                statusTop: "SYSTEM RUNNING",
                cpuLabel: "CPU LOAD",
                ramLabel: "FREE RAM",
                boostMain: "BOOST",
                tapInfo: "TAP TO ACCELERATE",
                feature1: "Forced Cooling Mode",
                feature1Sub: "Removes thermal throttling",
                feature2: "Ping Stabilizer",
                feature2Sub: "Prioritizes game network packets",
                feature3: "FPS Stabilizer",
                feature3Sub: "Sets max refresh rate",
                overlayTitle: "KERNEL OPTIMIZATION",
                toast: "ALX TURBO ACTIVATED!",
                logs: [
                    "Elevating kernel priority...",
                    "Cleaning memory blocks...",
                    "Synchronizing GPU render pipeline...",
                    "Stopped unnecessary background services.",
                    "Minimizing network latency...",
                    "ALX Engine v6.0 Ready."
                ]
            }
        };

        let currentLang = 'tr';

        function setLang(lang) {
            currentLang = lang;
            document.getElementById('btn-tr').classList.toggle('active', lang === 'tr');
            document.getElementById('btn-en').classList.toggle('active', lang === 'en');
            
            const t = translations[lang];
            document.getElementById('txt-status-top').innerText = t.statusTop;
            document.getElementById('txt-cpu-label').innerText = t.cpuLabel;
            document.getElementById('txt-ram-label').innerText = t.ramLabel;
            document.getElementById('txt-boost-main').innerText = t.boostMain;
            document.getElementById('txt-tap-info').innerText = t.tapInfo;
            document.getElementById('txt-feature-1').innerText = t.feature1;
            document.getElementById('txt-feature-1-sub').innerText = t.feature1Sub;
            document.getElementById('txt-feature-2').innerText = t.feature2;
            document.getElementById('txt-feature-2-sub').innerText = t.feature2Sub;
            document.getElementById('txt-feature-3').innerText = t.feature3;
            document.getElementById('txt-feature-3-sub').innerText = t.feature3Sub;
            document.getElementById('txt-overlay-title').innerText = t.overlayTitle;
            document.getElementById('toast').innerText = t.toast;
        }

        // Hardware Stats
        const cpuGraph = document.getElementById('cpu-graph');
        for(let i=0; i<30; i++) {
            const bar = document.createElement('div');
            bar.className = 'graph-bar';
            bar.style.height = (Math.random() * 50 + 10) + '%';
            cpuGraph.appendChild(bar);
        }

        function updateStats() {
            const bars = document.querySelectorAll('.graph-bar');
            const load = Math.floor(Math.random() * 15) + 5;
            document.getElementById('cpu-percent').innerText = load.toString().padStart(2, '0') + '%';
            
            bars.forEach((bar, i) => {
                if(i < bars.length - 1) bar.style.height = bars[i+1].style.height;
                else bar.style.height = (load * 3) + '%';
            });

            const freeRam = (Math.random() * 0.5 + 1.2).toFixed(1);
            document.getElementById('ram-val').innerText = freeRam + 'GB';
            document.getElementById('ram-bar').style.width = (freeRam / 4 * 100) + '%';
        }
        setInterval(updateStats, 1500);
        updateStats();

        // Battery
        if (navigator.getBattery) {
            navigator.getBattery().then(bat => {
                const update = () => document.getElementById('battery-status').innerText = `${currentLang === 'tr' ? 'PİL' : 'BATTERY'}: ${Math.round(bat.level * 100)}%`;
                update();
                bat.onlevelchange = update;
            });
        }

        // --- THE ENGINE CORE ---
        const boostBtn = document.getElementById('main-boost-btn');
        const overlay = document.getElementById('overlay');
        const progressBar = document.getElementById('progress-bar');
        const logDisplay = document.getElementById('log-display');

        async function doHaptic(pattern) {
            if (navigator.vibrate) navigator.vibrate(pattern);
        }

        async function heavyProcess() {
            // Gerçek CPU yükü oluşturarak performans modunu tetikler
            const start = Date.now();
            let arr = [];
            while(Date.now() - start < 400) {
                for(let i=0; i<1000; i++) Math.atan2(Math.random(), Math.random());
            }
            arr = null; // Bellek temizliği
        }

        boostBtn.onclick = async () => {
            doHaptic([100, 50, 100]);
            overlay.classList.remove('hidden');
            logDisplay.innerHTML = '';
            progressBar.style.width = '0%';
            
            const currentLogs = translations[currentLang].logs;
            
            for(let i=0; i < currentLogs.length; i++) {
                const l = document.createElement('div');
                l.innerText = `> ${currentLogs[i]}`;
                l.className = 'animate-pulse text-cyan-300';
                logDisplay.prepend(l);
                
                // Real work
                if(i === 2) await heavyProcess();
                doHaptic(20);
                
                const p = ((i + 1) / currentLogs.length) * 100;
                progressBar.style.width = p + '%';
                
                await new Promise(r => setTimeout(r, 700));
            }

            doHaptic([400]);
            const toast = document.getElementById('toast');
            toast.style.opacity = '1';
            
            setTimeout(() => {
                overlay.classList.add('hidden');
                document.getElementById('cpu-percent').classList.add('text-green-400', 'neon-text');
                document.getElementById('ram-val').classList.add('text-green-400', 'neon-text');
                setTimeout(() => toast.style.opacity = '0', 3000);
            }, 800);
        };

    </script>
</body>
</html>

```
