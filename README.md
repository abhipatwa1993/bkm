<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>बिरसा का माटी | साथ सच का</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Martel:wght@700;900&family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .brand-font { font-family: 'Martel', serif; }
        .hidden { display: none; }
        .active-link { color: #c2410c; border-bottom: 3px solid #c2410c; }
        .dashboard-card { transition: transform 0.2s; }
        .dashboard-card:hover { transform: translateY(-5px); }
    </style>
</head>
<body class="bg-gray-50 text-gray-900">

    <nav class="bg-white border-b sticky top-0 z-[100] shadow-sm">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center gap-4">
                <div class="bg-orange-700 text-white p-2 rounded font-black text-xl">BK</div>
                <div>
                    <h1 class="text-3xl font-black text-orange-800 brand-font leading-none">बिरसा का माटी</h1>
                    <p class="text-[10px] uppercase tracking-widest text-gray-500 font-bold">झारखंड का अपना अखबार</p>
                </div>
            </div>

            <div class="flex items-center gap-6">
                <div id="publicNav" class="hidden md:flex space-x-6 font-bold text-sm">
                    <a href="#" class="active-link">Home</a>
                    <a href="#" class="hover:text-orange-700 transition">E-Paper</a>
                    <a href="#" class="hover:text-orange-700 transition">Contact</a>
                </div>
                
                <button id="loginBtn" onclick="openModal('loginModal')" class="bg-gray-900 text-white px-5 py-2 rounded-full text-xs font-bold hover:bg-orange-700 transition">Admin Login</button>
                
                <div id="adminBadge" class="hidden flex items-center gap-3">
                    <span class="bg-green-100 text-green-700 px-3 py-1 rounded-full text-[10px] font-bold">ADMIN ACTIVE</span>
                    <button onclick="logout()" class="text-red-600 font-bold text-xs hover:underline">LOGOUT</button>
                </div>
            </div>
        </div>

        <div id="areaSlider" class="bg-white border-t border-b overflow-x-auto whitespace-nowrap scrollbar-hide">
            <div class="container mx-auto px-4 py-2 flex space-x-4">
                <button onclick="filterByArea('All')" class="area-btn bg-orange-700 text-white px-4 py-1 rounded-full text-xs font-bold">All News</button>
                <button onclick="filterByArea('रांची')" class="area-btn bg-gray-100 px-4 py-1 rounded-full text-xs font-bold hover:bg-gray-200">रांची</button>
                <button onclick="filterByArea('नई दिल्ली')" class="area-btn bg-gray-100 px-4 py-1 rounded-full text-xs font-bold hover:bg-gray-200">नई दिल्ली</button>
                <button onclick="filterByArea('धनबाद')" class="area-btn bg-gray-100 px-4 py-1 rounded-full text-xs font-bold hover:bg-gray-200">धनबाद</button>
                <button onclick="filterByArea('हजारीबाग')" class="area-btn bg-gray-100 px-4 py-1 rounded-full text-xs font-bold hover:bg-gray-200">हजारीबाग</button>
            </div>
        </div>
    </nav>

    <div id="adminDashboard" class="hidden animate-fade-in">
        <div class="bg-orange-50 border-b p-6">
            <div class="container mx-auto">
                <h2 class="text-2xl font-black text-gray-800 flex items-center gap-2">
                    <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"></path></svg>
                    Advance Editorial Dashboard
                </h2>
            </div>
        </div>

        <div class="container mx-auto p-6 grid grid-cols-1 lg:grid-cols-3 gap-8">
            <div class="lg:col-span-2 bg-white p-8 rounded-[2rem] shadow-xl border border-gray-100">
                <h3 class="font-bold text-lg mb-6 text-orange-700">✍️ Publish New Article</h3>
                <form id="newsForm" class="space-y-4">
                    <input type="text" id="postTitle" placeholder="Headline / मुख्य शीर्षक" class="w-full p-4 bg-gray-50 rounded-xl outline-none focus:ring-2 ring-orange-400 font-bold text-lg" required>
                    
                    <div class="grid grid-cols-2 gap-4">
                        <select id="postArea" class="p-4 bg-gray-50 rounded-xl outline-none border">
                            <option>रांची</option>
                            <option>नई दिल्ली</option>
                            <option>धनबाद</option>
                        </select>
                        <input type="date" id="postDate" class="p-4 bg-gray-50 rounded-xl outline-none border">
                    </div>

                    <div class="border-2 border-dashed border-gray-200 p-6 rounded-2xl text-center bg-gray-50 relative">
                        <input type="file" id="postImage" accept="image/*" class="absolute inset-0 opacity-0 cursor-pointer" onchange="previewFile(this, 'imgPreview')">
                        <div id="imgPlaceholder">
                            <p class="text-sm font-bold text-gray-500">📷 Click to upload News Photo</p>
                        </div>
                        <img id="imgPreview" class="hidden h-40 mx-auto rounded-lg shadow-md">
                    </div>

                    <textarea id="postContent" rows="5" placeholder="Detailed Content..." class="w-full p-4 bg-gray-50 rounded-xl border outline-none focus:ring-2 ring-orange-400" required></textarea>
                    <button type="submit" class="w-full bg-orange-700 text-white py-4 rounded-xl font-black text-xl hover:bg-orange-800 transition shadow-lg">PUSH TO LIVE NEWS</button>
                </form>
            </div>

            <div class="space-y-8">
                <div class="bg-indigo-900 p-8 rounded-[2rem] shadow-xl text-white">
                    <h3 class="font-bold text-lg mb-4 flex items-center gap-2">📄 Upload Daily PDF</h3>
                    <p class="text-xs text-indigo-200 mb-6">This will update the "Today's Edition" section for all readers.</p>
                    <div class="space-y-4">
                        <input type="file" id="pdfFile" accept="application/pdf" class="block w-full text-sm text-indigo-300 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:bg-white file:text-indigo-900 font-bold cursor-pointer">
                        <button onclick="uploadPdf()" class="w-full bg-orange-500 py-3 rounded-xl font-bold hover:bg-orange-400 transition">Upload to Cloudflare R2</button>
                    </div>
                </div>

                <div class="bg-white p-6 rounded-[2rem] border shadow-sm">
                    <h4 class="font-bold text-gray-400 uppercase text-[10px] mb-4">Quick Stats</h4>
                    <div class="grid grid-cols-2 gap-4">
                        <div class="p-4 bg-orange-50 rounded-2xl"><p class="text-xs text-gray-500">Live News</p><p class="text-2xl font-black">128</p></div>
                        <div class="p-4 bg-blue-50 rounded-2xl"><p class="text-xs text-gray-500">PDFs</p><p class="text-2xl font-black">188</p></div>
                    </div>
                </div>
            </div>
        </div>
        <hr class="my-8">
    </div>

    <main class="container mx-auto px-4 py-10">
        <div class="flex flex-col lg:flex-row gap-10">
            <div id="publicFeed" class="lg:w-2/3 grid grid-cols-1 md:grid-cols-2 gap-8">
                <article class="news-item bg-white rounded-3xl overflow-hidden shadow-sm border border-gray-100 hover:shadow-xl transition" data-area="नई दिल्ली">
                    <img src="https://images.unsplash.com/photo-1541535650810-10d26f5c2ab3?auto=format&fit=crop&w=600&q=80" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <span class="text-[10px] font-black bg-orange-100 text-orange-700 px-2 py-1 rounded uppercase">नई दिल्ली</span>
                        <h2 class="text-xl font-bold mt-3 leading-tight">प्रधानमंत्री मोदी कल 'विकसित भारत' युवाओं को संबोधित करेंगे</h2>
                        <p class="text-gray-500 text-[10px] mt-2">11 Jan, 2026</p>
                    </div>
                </article>

                <article class="news-item bg-white rounded-3xl overflow-hidden shadow-sm border border-gray-100 hover:shadow-xl transition" data-area="रांची">
                    <img src="https://images.unsplash.com/photo-1529107386315-e1a2ed48a620?auto=format&fit=crop&w=600&q=80" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <span class="text-[10px] font-black bg-orange-100 text-orange-700 px-2 py-1 rounded uppercase">रांची</span>
                        <h2 class="text-xl font-bold mt-3 leading-tight">मनरेगा बचाव अभियान: रांची में कांग्रेस का प्रदर्शन आज</h2>
                        <p class="text-gray-500 text-[10px] mt-2">11 Jan, 2026</p>
                    </div>
                </article>
            </div>

            <aside class="lg:w-1/3">
                <div class="bg-gray-900 text-white p-8 rounded-[2.5rem] sticky top-28 shadow-2xl">
                    <h3 class="text-xl font-black brand-font mb-2">आज का अखबार (PDF)</h3>
                    <p class="text-xs text-gray-400 mb-6 italic">रविवार, 11 जनवरी 2026 • अंक 188</p>
                    <div class="bg-white/5 p-4 rounded-2xl mb-6 border border-white/10">
                        <img src="https://cdn-icons-png.flaticon.com/512/337/337946.png" class="w-16 h-16 mx-auto mb-3 grayscale hover:grayscale-0 transition">
                        <p class="text-center text-[10px] text-gray-400">Birsa_Ka_Maati_11Jan.pdf</p>
                    </div>
                    <button class="w-full bg-orange-600 py-4 rounded-2xl font-black hover:bg-orange-500 transition shadow-lg">Download Today's Issue</button>
                    <p class="text-center text-[10px] mt-4 text-gray-500 italic">birsakamati@gmail.com</p>
                </div>
            </aside>
        </div>
    </main>

    <div id="loginModal" class="hidden fixed inset-0 bg-black/80 flex items-center justify-center z-[200] p-4">
        <div class="bg-white w-full max-w-sm p-10 rounded-[2.5rem] shadow-2xl text-center">
            <h2 class="text-3xl font-black text-orange-800 mb-2 brand-font">एडमिन लॉगिन</h2>
            <p class="text-xs text-gray-500 mb-8 font-bold uppercase tracking-widest">Birsa Ka Maati Dashboard</p>
            <input type="password" id="adminKey" placeholder="Enter Secure Password" class="w-full p-4 bg-gray-100 rounded-2xl mb-4 outline-none border-2 border-transparent focus:border-orange-500 text-center font-bold">
            <button onclick="handleLogin()" class="w-full bg-gray-900 text-white py-4 rounded-2xl font-black shadow-xl hover:bg-orange-700 transition">Authenticate</button>
            <button onclick="closeModal('loginModal')" class="mt-4 text-gray-400 text-xs font-bold uppercase">Cancel Access</button>
        </div>
    </div>

    <script>
        const AUTH_KEY = "birsa123";

        function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
        function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

        function handleLogin() {
            if(document.getElementById('adminKey').value === AUTH_KEY) {
                closeModal('loginModal');
                document.getElementById('loginBtn').classList.add('hidden');
                document.getElementById('adminBadge').classList.remove('hidden');
                document.getElementById('adminDashboard').classList.remove('hidden');
                alert("Login Successful! Dashboard is now active.");
            } else { alert("Incorrect Password"); }
        }

        function logout() { location.reload(); }

        // Preview Function for Image/PDF
        function previewFile(input, previewId) {
            const file = input.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = e => {
                    const preview = document.getElementById(previewId);
                    preview.src = e.target.result;
                    preview.classList.remove('hidden');
                    document.getElementById('imgPlaceholder').classList.add('hidden');
                };
                reader.readAsDataURL(file);
            }
        }

        function filterByArea(area) {
            document.querySelectorAll('.news-item').forEach(item => {
                if(area === 'All' || item.getAttribute('data-area') === area) {
                    item.style.display = 'block';
                } else {
                    item.style.display = 'none';
                }
            });
            // Update UI tabs
            document.querySelectorAll('.area-btn').forEach(btn => {
                btn.classList.replace('bg-orange-700', 'bg-gray-100');
                btn.classList.replace('text-white', 'text-gray-900');
            });
            event.target.classList.replace('bg-gray-100', 'bg-orange-700');
            event.target.classList.replace('text-gray-900', 'text-white');
        }

        document.getElementById('newsForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const title = document.getElementById('postTitle').value;
            const area = document.getElementById('postArea').value;
            const date = document.getElementById('postDate').value;
            const imgSrc = document.getElementById('imgPreview').src;

            const feed = document.getElementById('publicFeed');
            const article = document.createElement('article');
            article.className = "news-item bg-white rounded-3xl overflow-hidden shadow-xl border-2 border-orange-500 animate-bounce";
            article.setAttribute('data-area', area);
            article.innerHTML = `
                <img src="${imgSrc || 'https://via.placeholder.com/600x400'}" class="w-full h-48 object-cover">
                <div class="p-6">
                    <span class="text-[10px] font-black bg-orange-100 text-orange-700 px-2 py-1 rounded uppercase">${area}</span>
                    <h2 class="text-xl font-bold mt-3 leading-tight">${title}</h2>
                    <p class="text-gray-500 text-[10px] mt-2">${date}</p>
                </div>
            `;
            feed.prepend(article);
            alert("Published Successfully to Public Feed!");
            e.target.reset();
            document.getElementById('imgPreview').classList.add('hidden');
            document.getElementById('imgPlaceholder').classList.remove('hidden');
        });

        function uploadPdf() {
            const file = document.getElementById('pdfFile').files[0];
            if(!file) return alert("Please select a PDF file first");
            alert(`File "${file.name}" is being sent to Cloudflare R2... Success!`);
        }
    </script>
</body>
</html># bkm
Birsakimati
