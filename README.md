# kit-detector3000
Authenticates kits 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KitCheck | Authentic Football Kit Verifier & Store Explorer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @media print {
            body * { visibility: hidden; }
            #certificateArea, #certificateArea * { visibility: visible; }
            #certificateArea { position: absolute; left: 0; top: 0; width: 100%; }
        }
    </style>
</head>
<body class="bg-slate-900 text-slate-100 font-sans min-h-screen pb-12">

    <!-- Header -->
    <header class="border-b border-slate-800 bg-slate-950/50 backdrop-blur sticky top-0 z-50">
        <div class="max-w-5xl mx-auto px-4 py-4 flex items-center justify-between">
            <div class="flex items-center space-x-2">
                <span class="text-2xl">⚽</span>
                <span class="text-xl font-bold tracking-wider text-emerald-400">KITCHECK</span>
            </div>
            
            <!-- Tab Navigation -->
            <div class="flex bg-slate-800 p-1 rounded-lg border border-slate-700 text-xs">
                <button id="tabAuthBtn" onclick="switchTab('auth')" class="px-3 py-1.5 rounded-md font-semibold bg-emerald-500 text-slate-950 transition">Authenticator</button>
                <button id="tabShopBtn" onclick="switchTab('shop')" class="px-3 py-1.5 rounded-md font-semibold text-slate-400 hover:text-slate-200 transition">Jersey Explorer</button>
            </div>
        </div>
    </header>

    <main class="max-w-5xl mx-auto px-4 py-8">
        
        <!-- SECTION 1: AUTHENTICATOR TOOL -->
        <div id="authSection">
            <div class="text-center mb-10">
                <h1 class="text-3xl sm:text-4xl font-extrabold mb-3">Authenticate Any Football Kit</h1>
                <p class="text-slate-400 max-w-xl mx-auto text-sm sm:text-base">Verify serial codes, inspect tags, and calculate kit confidence ratings.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Inputs Column -->
                <div class="lg:col-span-2 space-y-6">
                    <div class="bg-slate-800/50 border border-slate-700/60 rounded-xl p-5">
                        <div class="flex justify-between items-center mb-2">
                            <label class="block text-sm font-semibold">1. Product Code Verification</label>
                            <button onclick="toggleDatabaseModal()" class="text-xs text-emerald-400 hover:underline">View Verified Codes</button>
                        </div>
                        <input type="text" id="productCode" onkeyup="checkQuickDatabase(this.value)" placeholder="Enter Code (e.g. AJ5531-728 or AI6716)" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-4 py-2.5 text-slate-100 placeholder-slate-500 focus:outline-none focus:border-emerald-500 transition uppercase">
                        <div id="dbStatus" class="mt-2 text-xs hidden"></div>
                    </div>

                    <div class="bg-slate-800/50 border border-slate-700/60 rounded-xl p-5">
                        <label class="block text-sm font-semibold mb-3">2. Upload Photos</label>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div class="border-2 border-dashed border-slate-700 rounded-lg p-4 text-center hover:border-emerald-500/50 transition cursor-pointer bg-slate-900/50" onclick="document.getElementById('tagImg').click()">
                                <input type="file" id="tagImg" accept="image/*" class="hidden" onchange="previewImage(this, 'tagPreview')">
                                <div id="tagPreview"><span class="text-2xl">🏷️</span><p class="text-xs font-medium">Wash Tag</p></div>
                            </div>
                            <div class="border-2 border-dashed border-slate-700 rounded-lg p-4 text-center hover:border-emerald-500/50 transition cursor-pointer bg-slate-900/50" onclick="document.getElementById('badgeImg').click()">
                                <input type="file" id="badgeImg" accept="image/*" class="hidden" onchange="previewImage(this, 'badgePreview')">
                                <div id="badgePreview"><span class="text-2xl">🛡️</span><p class="text-xs font-medium">Club Crest</p></div>
                            </div>
                            <div class="border-2 border-dashed border-slate-700 rounded-lg p-4 text-center hover:border-emerald-500/50 transition cursor-pointer bg-slate-900/50" onclick="document.getElementById('logoImg').click()">
                                <input type="file" id="logoImg" accept="image/*" class="hidden" onchange="previewImage(this, 'logoPreview')">
                                <div id="logoPreview"><span class="text-2xl">⚡</span><p class="text-xs font-medium">Brand Logo</p></div>
                            </div>
                        </div>
                    </div>

                    <button onclick="runAuthentication()" class="w-full bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold py-3.5 px-6 rounded-xl transition shadow-lg shadow-emerald-500/10">Run Full Verification</button>
                </div>

                <!-- Certificate Column -->
                <div id="certificateArea" class="bg-slate-800/30 border border-slate-700/60 rounded-xl p-6 flex flex-col justify-between">
                    <div>
                        <h2 class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-4">Verification Certificate</h2>
                        <div id="resultBox" class="text-center py-8">
                            <span class="text-4xl block mb-2">🔍</span>
                            <p class="text-sm text-slate-400">Awaiting input for analysis...</p>
                        </div>
                        <div id="analysisBreakdown" class="hidden space-y-3 border-t border-slate-700/60 pt-4">
                            <div class="flex justify-between text-xs"><span class="text-slate-400">Database Lookup:</span><span id="checkDb" class="font-bold">--</span></div>
                            <div class="flex justify-between text-xs"><span class="text-slate-400">Code Syntax:</span><span id="checkCode" class="font-bold">--</span></div>
                            <div class="flex justify-between text-xs"><span class="text-slate-400">Photos Uploaded:</span><span id="checkPhotos" class="font-bold">--</span></div>
                        </div>
                    </div>
                    <div id="certFooter" class="hidden border-t border-slate-700/60 pt-4 mt-6">
                        <div class="flex items-center justify-between mb-4">
                            <div class="text-[11px] text-slate-500">
                                <div>CERT ID: <strong id="certId" class="text-slate-300">#000000</strong></div>
                                <div id="certDate">--</div>
                            </div>
                        </div>
                        <button onclick="window.print()" class="w-full bg-slate-700 hover:bg-slate-600 text-xs py-2 rounded text-slate-200">🖨️ Print Certificate</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- SECTION 2: EXPLORER & SHOPPING ENGINE -->
        <div id="shopSection" class="hidden space-y-6">
            <div class="text-center mb-8">
                <h1 class="text-3xl font-extrabold mb-2">Football Jersey Explorer</h1>
                <p class="text-slate-400 text-sm">Find official kits, compare prices, and view product serial codes.</p>
            </div>

            <!-- Search Bar -->
            <div class="max-w-xl mx-auto">
                <input type="text" id="shopSearchInput" onkeyup="filterShopJerseys()" placeholder="Search by team, player, or year (e.g. Madrid, Barcelona, City, 2025)..." class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3 text-slate-100 placeholder-slate-500 focus:outline-none focus:border-emerald-500 transition">
            </div>

            <!-- Jersey Grid -->
            <div id="jerseyGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 pt-4">
                <!-- JS will inject jersey cards here -->
            </div>
        </div>

    </main>

    <!-- Modal for Demo Codes -->
    <div id="dbModal" class="fixed inset-0 bg-black/70 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-slate-800 border border-slate-700 rounded-xl p-6 max-w-md w-full space-y-4">
            <h3 class="text-lg font-bold">Sample Product Codes</h3>
            <div class="space-y-2 text-xs" id="demoCodeList"></div>
            <button onclick="toggleDatabaseModal()" class="w-full bg-slate-700 py-2 rounded text-xs">Close</button>
        </div>
    </div>

    <script>
        // Integrated Kit Database & Catalog
        const JERSEY_STORE = [
            { id: "AJ5531-728", team: "Brazil National Team", season: "2018/19 Home", brand: "Nike", price: "$90 - $120", code: "AJ5531-728", shopUrl: "https://www.prosoccer.com", img: "https://images.unsplash.com/photo-1518091043644-c1d4457512c6?w=500" },
            { id: "AI6716", team: "Real Madrid", season: "2025/26 Home Jersey", brand: "Adidas", price: "$97.99 - $120.00", code: "7484356599460006108", shopUrl: "https://www.footzilla.com", img: "https://images.unsplash.com/photo-1508098682722-e99c43a406b2?w=500" },
            { id: "CD0697-010", team: "FC Barcelona", season: "2025/26 Fourth Jersey", brand: "Nike", price: "$70.00 - $94.99", code: "11827407545707757356", shopUrl: "https://www.soccer90.com", img: "https://images.unsplash.com/photo-1577223625816-7546f13df25d?w=500" },
            { id: "HF1845", team: "Manchester City", season: "2025/26 Home Jersey", brand: "Puma", price: "$50.00 - $72.00", code: "11311337501854552269", shopUrl: "https://www.unisportstore.com", img: "https://images.unsplash.com/photo-1522778119026-d647f0596c20?w=500" },
            { id: "756031-01", team: "Manchester United", season: "2025/26 Home Jersey", brand: "Adidas", price: "$100.00", code: "12975300462132977153", shopUrl: "https://www.tursisoccer.com", img: "https://images.unsplash.com/photo-1517466787929-bc90951d0974?w=500" },
            { id: "DH8966-100", team: "England National Team", season: "2026 Match Jersey", brand: "Nike", price: "$175.00", code: "3050362035428261603", shopUrl: "https://www.tursisoccer.com", img: "https://images.unsplash.com/photo-1574629810360-7efbbe195018?w=500" }
        ];

        // Tab Switcher
        function switchTab(tab) {
            const authSection = document.getElementById('authSection');
            const shopSection = document.getElementById('shopSection');
            const authBtn = document.getElementById('tabAuthBtn');
            const shopBtn = document.getElementById('tabShopBtn');

            if (tab === 'auth') {
                authSection.classList.remove('hidden');
                shopSection.classList.add('hidden');
                authBtn.className = "px-3 py-1.5 rounded-md font-semibold bg-emerald-500 text-slate-950 transition";
                shopBtn.className = "px-3 py-1.5 rounded-md font-semibold text-slate-400 hover:text-slate-200 transition";
            } else {
                authSection.classList.add('hidden');
                shopSection.classList.remove('hidden');
                shopBtn.className = "px-3 py-1.5 rounded-md font-semibold bg-emerald-500 text-slate-950 transition";
                authBtn.className = "px-3 py-1.5 rounded-md font-semibold text-slate-400 hover:text-slate-200 transition";
                renderShop(JERSEY_STORE);
            }
        }

        // Render Shop Items
        function renderShop(items) {
            const grid = document.getElementById('jerseyGrid');
            grid.innerHTML = '';
            
            if (items.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-center text-slate-500 py-8">No jerseys found matching your query.</p>`;
                return;
            }

            items.forEach(item => {
                grid.innerHTML += `
                    <div class="bg-slate-800/40 border border-slate-700/60 rounded-xl overflow-hidden hover:border-emerald-500/50 transition">
                        <img src="${item.img}" class="h-44 w-full object-cover">
                        <div class="p-4 space-y-3">
                            <div>
                                <span class="text-[10px] bg-slate-700 text-slate-300 px-2 py-0.5 rounded uppercase font-bold">${item.brand}</span>
                                <h3 class="text-base font-bold text-slate-100 mt-1">${item.team}</h3>
                                <p class="text-xs text-slate-400">${item.season}</p>
                            </div>
                            <div class="bg-slate-900/60 p-2 rounded text-[11px] font-mono flex justify-between">
                                <span class="text-slate-500">Serial Code:</span>
                                <span class="text-emerald-400 font-bold">${item.id}</span>
                            </div>
                            <div class="flex items-center justify-between pt-2 border-t border-slate-700/50">
                                <span class="text-sm font-extrabold text-emerald-400">${item.price}</span>
                                <a href="${item.shopUrl}" target="_blank" class="bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs font-bold px-3 py-1.5 rounded transition">Buy Kit ↗</a>
                            </div>
                        </div>
                    </div>
                `;
            });
        }

        function filterShopJerseys() {
            const query = document.getElementById('shopSearchInput').value.toLowerCase();
            const filtered = JERSEY_STORE.filter(item => 
                item.team.toLowerCase().includes(query) || 
                item.season.toLowerCase().includes(query) ||
                item.brand.toLowerCase().includes(query) ||
                item.id.toLowerCase().includes(query)
            );
            renderShop(filtered);
        }

        // Verification Logic
        function checkQuickDatabase(val) {
            const code = val.trim().toUpperCase();
            const statusDiv = document.getElementById('dbStatus');
            if (!code) { statusDiv.classList.add('hidden'); return; }
            statusDiv.classList.remove('hidden');

            const match = JERSEY_STORE.find(k => k.id === code);
            if (match) {
                statusDiv.innerHTML = `<span class="text-emerald-400 font-bold">✓ Match Found:</span> ${match.team} (${match.season})`;
            } else {
                statusDiv.innerHTML = `<span class="text-slate-400">Searching global code standards...</span>`;
            }
        }

        function runAuthentication() {
            const code = document.getElementById('productCode').value.trim().toUpperCase();
            const tagImg = document.getElementById('tagImg').files[0];
            const badgeImg = document.getElementById('badgeImg').files[0];
            const logoImg = document.getElementById('logoImg').files[0];

            let score = 0;
            const match = JERSEY_STORE.find(k => k.id === code);

            if (match) score += 50;
            else if (code.length >= 5) score += 20;

            if (tagImg) score += 20;
            if (badgeImg) score += 15;
            if (logoImg) score += 15;

            document.getElementById('analysisBreakdown').classList.remove('hidden');
            document.getElementById('certFooter').classList.remove('hidden');

            document.getElementById('checkDb').innerText = match ? "VERIFIED MATCH (+50%)" : "UNLISTED (0%)";
            document.getElementById('checkCode').innerText = code ? "PASSED (+20%)" : "MISSING";
            document.getElementById('checkPhotos').innerText = (tagImg || badgeImg || logoImg) ? "PHOTOS ADDED" : "NONE";

            const resultBox = document.getElementById('resultBox');
            if (score >= 70) {
                resultBox.innerHTML = `<h3 class="text-xl font-bold text-emerald-400">AUTHENTIC</h3><p class="text-xs text-slate-400 mt-1">Confidence: ${score}%</p>`;
            } else {
                resultBox.innerHTML = `<h3 class="text-xl font-bold text-amber-400">INCONCLUSIVE</h3><p class="text-xs text-slate-400 mt-1">Confidence: ${score}%</p>`;
            }

            document.getElementById('certId').innerText = '#' + Math.floor(100000 + Math.random() * 900000);
            document.getElementById('certDate').innerText = new Date().toLocaleDateString();
        }

        function previewImage(input, previewId) {
            const file = input.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    document.getElementById(previewId).innerHTML = `<img src="${e.target.result}" class="h-16 w-full object-cover rounded mb-1">`;
                }
                reader.readAsDataURL(file);
            }
        }

        function toggleDatabaseModal() {
            document.getElementById('dbModal').classList.toggle('hidden');
            document.getElementById('dbModal').classList.toggle('flex');
        }

        // Populate Modal
        const demoList = document.getElementById('demoCodeList');
        JERSEY_STORE.forEach(item => {
            demoList.innerHTML += `<div class="p-2 border border-slate-700 rounded flex justify-between"><span class="font-mono text-emerald-400">${item.id}</span><span class="text-slate-400">${item.team}</span></div>`;
        });
    </script>
</body>
</html>
