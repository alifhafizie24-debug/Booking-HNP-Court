<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CYBERCOURT | Badminton Booking System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Syncopate:wght@400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --neon-blue: #00f2ff;
            --neon-purple: #bc13fe;
            --bg-dark: #050b18;
        }
        body {
            background-color: var(--bg-dark);
            color: white;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }
        .font-cyber { font-family: 'Orbitron', sans-serif; }
        
        .glass {
            background: rgba(15, 23, 42, 0.6);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(0, 242, 255, 0.2);
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.8);
        }

        .neon-text { text-shadow: 0 0 10px var(--neon-blue); }
        .neon-border-btn:hover {
            box-shadow: 0 0 20px var(--neon-blue);
            border-color: var(--neon-blue);
        }

        .calendar-day { transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
        .booked { background: #450a0a; color: #f87171; cursor: not-allowed; border: 1px solid #7f1d1d; }
        .available { background: rgba(20, 83, 45, 0.3); color: #4ade80; border: 1px solid #14532d; }
        .available:hover { background: #166534; transform: translateY(-3px); }
        .selected-day { background: var(--neon-blue) !important; color: black !important; box-shadow: 0 0 20px var(--neon-blue); }

        .page-transition { display: none; }
        .active-page { display: block; }

        /* Loader Animation */
        .loader {
            width: 50px; height: 50px;
            border: 5px solid #1e293b;
            border-top: 5px solid var(--neon-blue);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body class="p-4 md:p-10">

    <div class="fixed top-0 left-0 w-full h-full -z-10 opacity-30">
        <div class="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] bg-cyan-900 rounded-full blur-[120px]"></div>
        <div class="absolute bottom-[-10%] right-[-10%] w-[40%] h-[40%] bg-purple-900 rounded-full blur-[120px]"></div>
    </div>

    <div class="max-w-6xl mx-auto">
        
        <section id="page-booking" class="page-transition active-page">
            <div class="flex flex-col md:flex-row justify-between items-end mb-10 gap-4">
                <div>
                    <h1 class="text-4xl font-bold font-cyber neon-text tracking-tighter">HNP COURT <span class="text-white">ENTERPRISE</span></h1>
                    <p class="text-gray-400 mt-2 italic text-sm">Gelanggang Badminton Premium Pilihan Anda!</p>
                </div>
                <button onclick="showAdminLogin()" class="px-6 py-2 glass rounded-full text-xs font-cyber hover:bg-cyan-500/20 transition">ADMIN DASHBOARD</button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <div class="lg:col-span-2 glass p-8 rounded-3xl">
                    <h3 class="font-cyber text-lg mb-6 flex items-center"><span class="w-2 h-2 bg-cyan-400 mr-3 animate-pulse"></span> PILIH TARIKH TEMPAHAN (JANUARI 2026)</h3>
                    <div id="calendar" class="grid grid-cols-7 gap-3 text-center">
                        </div>

                    <h3 class="font-cyber text-lg mt-10 mb-6">PILIH SLOT MASA (2 JAM/SLOT)</h3>
                    <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                        <label class="time-slot relative flex items-center p-4 glass rounded-xl cursor-pointer hover:border-cyan-400 transition">
                            <input type="checkbox" name="slot" value="08:00 - 10:00" class="hidden peer">
                            <div class="w-full text-center peer-checked:text-cyan-400 font-bold">08:00 AM</div>
                            <div class="absolute inset-0 rounded-xl peer-checked:border-2 peer-checked:border-cyan-500 pointer-events-none"></div>
                        </label>
                        <label class="time-slot relative flex items-center p-4 glass rounded-xl cursor-pointer hover:border-cyan-400 transition">
                            <input type="checkbox" name="slot" value="10:00 - 12:00" class="hidden peer">
                            <div class="w-full text-center peer-checked:text-cyan-400 font-bold">10:00 AM</div>
                            <div class="absolute inset-0 rounded-xl peer-checked:border-2 peer-checked:border-cyan-500 pointer-events-none"></div>
                        </label>
                        <label class="time-slot relative flex items-center p-4 glass rounded-xl cursor-pointer hover:border-cyan-400 transition">
                            <input type="checkbox" name="slot" value="20:00 - 22:00" class="hidden peer">
                            <div class="w-full text-center peer-checked:text-cyan-400 font-bold">08:00 PM</div>
                            <div class="absolute inset-0 rounded-xl peer-checked:border-2 peer-checked:border-cyan-500 pointer-events-none"></div>
                        </label>
                        <label class="time-slot relative flex items-center p-4 glass rounded-xl cursor-pointer hover:border-cyan-400 transition">
                            <input type="checkbox" name="slot" value="22:00 - 00:00" class="hidden peer">
                            <div class="w-full text-center peer-checked:text-cyan-400 font-bold">10:00 PM</div>
                            <div class="absolute inset-0 rounded-xl peer-checked:border-2 peer-checked:border-cyan-500 pointer-events-none"></div>
                        </label>
                    </div>
                </div>

                <div class="glass p-8 rounded-3xl border-l-4 border-cyan-500">
                    <h3 class="font-cyber text-lg mb-6">MAKLUMAT PELANGGAN</h3>
                    <div class="space-y-4">
                        <input id="c-name" type="text" placeholder="NAMA PENUH" class="w-full bg-slate-900/50 p-4 rounded-xl border border-slate-700 outline-none focus:border-cyan-500">
                        <input id="c-phone" type="tel" placeholder="NO. TELEFON" class="w-full bg-slate-900/50 p-4 rounded-xl border border-slate-700 outline-none focus:border-cyan-500">
                        
                        <label class="block text-xs text-gray-400">PILIH PAKEJ</label>
                        <select id="c-package" onchange="calculatePrice()" class="w-full bg-slate-900/50 p-4 rounded-xl border border-slate-700 outline-none focus:border-cyan-500">
                            <option value="45" data-name="Normal">NORMAL (Court) - RM45</option>
                            <option value="60" data-name="Pro">PRO (Court + Shuttle) - RM60</option>
                            <option value="80" data-name="Premium">PREMIUM (All-In) - RM80</option>
                        </select>

                        <div class="mt-8 p-4 bg-cyan-950/30 rounded-2xl border border-cyan-900">
                            <div class="flex justify-between text-sm mb-2"><span>Harga Pakej:</span><span id="display-price">RM0.00</span></div>
                            <div class="flex justify-between text-sm mb-4"><span>Bil. Slot:</span><span id="display-slots">0</span></div>
                            <div class="flex justify-between text-xl font-bold font-cyber text-cyan-400"><span>TOTAL:</span><span id="display-total">RM0.00</span></div>
                        </div>

                        <button onclick="goToPayment()" class="w-full py-5 bg-gradient-to-r from-cyan-600 to-blue-700 rounded-2xl font-cyber text-lg tracking-widest neon-border-btn transition-all">BAYAR SEKARANG</button>
                    </div>
                </div>
            </div>
        </section>

        <section id="page-payment" class="page-transition">
            <div class="max-w-2xl mx-auto glass p-10 rounded-3xl text-center">
                <img src="https://cdn-icons-png.flaticon.com/512/1011/1011400.png" class="w-24 mx-auto mb-6 grayscale invert" alt="Secure">
                <h2 class="text-3xl font-cyber mb-8">GERBANG PEMBAYARAN</h2>
                
                <div class="grid grid-cols-1 gap-4 mb-10">
                    <button onclick="finalizing('QR')" class="p-6 glass rounded-2xl flex items-center justify-between hover:bg-white/10 group">
                        <div class="flex items-center"><span class="text-2xl mr-4">📱</span> <div class="text-left"><p class="font-bold">QR PAY / DUITNOW</p><p class="text-xs text-gray-400">Imbas & Bayar Serta-merta</p></div></div>
                        <span class="text-cyan-400 group-hover:translate-x-2 transition">➔</span>
                    </button>
                    <button onclick="finalizing('E-Wallet')" class="p-6 glass rounded-2xl flex items-center justify-between hover:bg-white/10 group">
                        <div class="flex items-center"><span class="text-2xl mr-4">💳</span> <div class="text-left"><p class="font-bold">E-WALLET (TnG/Grab)</p><p class="text-xs text-gray-400">Pembayaran Digital Pantas</p></div></div>
                        <span class="text-cyan-400 group-hover:translate-x-2 transition">➔</span>
                    </button>
                    <button onclick="finalizing('Cash')" class="p-6 glass rounded-2xl flex items-center justify-between hover:bg-white/10 group">
                        <div class="flex items-center"><span class="text-2xl mr-4">💵</span> <div class="text-left"><p class="font-bold">CASH AT COUNTER</p><p class="text-xs text-gray-400">Bayar sebelum mula main</p></div></div>
                        <span class="text-cyan-400 group-hover:translate-x-2 transition">➔</span>
                    </button>
                </div>
                <button onclick="backToBooking()" class="text-gray-500 hover:text-white transition underline">Batal & Kembali</button>
            </div>
        </section>

        <section id="page-success" class="page-transition text-center">
            <div class="max-w-2xl mx-auto glass p-10 rounded-3xl border-t-8 border-green-500">
                <div class="w-full h-48 bg-slate-800 rounded-2xl mb-8 flex items-center justify-center overflow-hidden">
                    <img src="https://i.makeagif.com/media/1-13-2022/xEuhIl.gif" class="w-full h-full object-cover" alt="Success GIF">
                </div>
                <h2 class="text-4xl font-cyber text-green-400 mb-4 uppercase">Tempahan Selesai!</h2>
                <p class="text-xl mb-6">Pembayaran anda telah berjaya disahkan.</p>
                
                <div id="receipt-details" class="bg-black/40 p-6 rounded-xl text-left mb-8 font-mono text-sm border border-white/10 leading-relaxed">
                    </div>

                <div class="bg-yellow-900/30 border border-yellow-600/50 p-4 rounded-xl mb-8 flex items-start text-left">
                    <span class="mr-3 mt-1">⚠️</span>
                    <p class="text-yellow-200 text-sm font-bold uppercase tracking-tight">TAKE NOTE: Sila hadir 15 minit awal sebelum waktu tempahan untuk pendaftaran masuk.</p>
                </div>

                <img src="https://image2url.com/r2/default/images/1768808805710-6c40f965-1a65-4f9c-9c0c-e73ea88a4544.blob" class="w-32 mx-auto mb-8 opacity-50 grayscale" alt="Terima Kasih">
                <button onclick="location.reload()" class="w-full py-4 bg-white text-black font-bold rounded-xl hover:bg-cyan-400 transition">KEMBALI KE UTAMA</button>
            </div>
        </section>

        <section id="page-admin-login" class="page-transition">
            <div class="max-w-md mx-auto glass p-10 rounded-3xl text-center">
                <img src="https://cdn-icons-png.flaticon.com/512/6195/6195696.png" class="w-20 mx-auto mb-6 invert" alt="Admin">
                <h2 class="text-2xl font-cyber mb-6">STAFF ACCESS ONLY</h2>
                <div class="space-y-4">
                    <input id="adm-id" type="text" placeholder="ADMIN ID" class="w-full bg-slate-900/50 p-4 rounded-xl border border-slate-700 outline-none">
                    <input id="adm-pass" type="password" placeholder="PASSWORD" class="w-full bg-slate-900/50 p-4 rounded-xl border border-slate-700 outline-none">
                    <button onclick="doAdminLogin()" class="w-full py-4 bg-cyan-600 rounded-xl font-bold font-cyber">AUTHENTICATE</button>
                </div>
            </div>
        </section>

        <section id="page-admin-dash" class="page-transition">
            <div class="flex justify-between items-center mb-8">
                <h2 class="text-2xl font-cyber text-cyan-400">MANAGEMENT TERMINAL</h2>
                <button onclick="location.reload()" class="px-4 py-2 bg-red-900/30 border border-red-500 text-red-500 rounded text-xs font-bold">DISCONNECT</button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-10">
                <div class="glass p-6 rounded-2xl border-b-4 border-cyan-500">
                    <p class="text-gray-400 text-xs font-cyber">TOTAL PENDAPATAN</p>
                    <h4 class="text-3xl font-bold mt-2" id="stat-revenue">RM 0.00</h4>
                </div>
                <div class="glass p-6 rounded-2xl border-b-4 border-purple-500">
                    <p class="text-gray-400 text-xs font-cyber">JUMLAH TEMPAHAN</p>
                    <h4 class="text-3xl font-bold mt-2" id="stat-count">0</h4>
                </div>
                <div class="glass p-6 rounded-2xl border-b-4 border-green-500">
                    <p class="text-gray-400 text-xs font-cyber">SLOT TERLARIS</p>
                    <h4 class="text-3xl font-bold mt-2">08:00 PM</h4>
                </div>
            </div>

            <div class="glass rounded-3xl overflow-hidden">
                <table class="w-full text-left">
                    <thead class="bg-cyan-900/30 text-cyan-400 font-cyber text-sm">
                        <tr>
                            <th class="p-5">CLIENT</th>
                            <th class="p-5">DATE & TIME</th>
                            <th class="p-5">PACKAGE</th>
                            <th class="p-5 text-right">AMOUNT</th>
                        </tr>
                    </thead>
                    <tbody id="admin-list" class="text-sm">
                        </tbody>
                </table>
            </div>
        </section>

    </div>

    <div id="loader-overlay" class="fixed inset-0 bg-black z-[100] flex items-center justify-center hidden">
        <div class="loader"></div>
    </div>

    <script>
        // DATA STATE
        let bookings = [];
        let selectedDay = null;
        let totalToPay = 0;
        const bookedDays = [3, 10, 15, 22, 28]; // Pre-booked dates

        // INIT CALENDAR
        const cal = document.getElementById('calendar');
        const days = ['AHAD', 'ISN', 'SEL', 'RAB', 'KHA', 'JUM', 'SAB'];
        days.forEach(d => cal.innerHTML += `<div class="text-[10px] text-gray-500 font-bold">${d}</div>`);
        
        for (let i = 1; i <= 31; i++) {
            const btn = document.createElement('div');
            btn.innerText = i;
            btn.className = `p-4 rounded-xl font-bold calendar-day cursor-pointer text-sm `;
            if (bookedDays.includes(i)) {
                btn.classList.add('booked');
            } else {
                btn.classList.add('available');
                btn.onclick = () => {
                    document.querySelectorAll('.calendar-day').forEach(d => d.classList.remove('selected-day'));
                    btn.classList.add('selected-day');
                    selectedDay = i;
                }
            }
            cal.appendChild(btn);
        }

        // CALCULATION LOGIC
        function calculatePrice() {
            const pkgPrice = parseInt(document.getElementById('c-package').value);
            const slotsCount = document.querySelectorAll('input[name="slot"]:checked').length;
            const total = pkgPrice * slotsCount;
            
            totalToPay = total;
            document.getElementById('display-price').innerText = `RM${pkgPrice}.00`;
            document.getElementById('display-slots').innerText = slotsCount;
            document.getElementById('display-total').innerText = `RM${total}.00`;
        }

        // Monitoring checkbox changes
        document.querySelectorAll('input[name="slot"]').forEach(input => {
            input.addEventListener('change', calculatePrice);
        });

        // PAGE NAVIGATION WITH GSAP
        function navigate(pageId) {
            document.getElementById('loader-overlay').classList.remove('hidden');
            setTimeout(() => {
                document.querySelectorAll('.page-transition').forEach(p => p.classList.remove('active-page'));
                document.getElementById(pageId).classList.add('active-page');
                document.getElementById('loader-overlay').classList.add('hidden');
                
                gsap.from(`#${pageId}`, { y: 20, opacity: 0, duration: 0.5 });
            }, 800);
        }

        function goToPayment() {
            const name = document.getElementById('c-name').value;
            const slots = document.querySelectorAll('input[name="slot"]:checked').length;
            if (!selectedDay || !name || slots === 0) {
                alert("🔴 SILA LENGKAPKAN TARIKH, MASA DAN NAMA!");
                return;
            }
            navigate('page-payment');
        }

        function finalizedBooking(method) {
            const name = document.getElementById('c-name').value;
            const phone = document.getElementById('c-phone').value;
            const pkgElement = document.getElementById('c-package');
            const pkgName = pkgElement.options[pkgElement.selectedIndex].getAttribute('data-name');
            const slots = Array.from(document.querySelectorAll('input[name="slot"]:checked')).map(s => s.value);

            const newBooking = {
                id: 'B-' + Math.floor(Math.random() * 9000),
                name, phone, date: `${selectedDay} Jan 2026`, slots: slots.join(', '), pkgName, amount: totalToPay, method
            };

            bookings.push(newBooking);
            
            document.getElementById('receipt-details').innerHTML = `
                ID TEMPAHAN: ${newBooking.id}<br>
                PELANGGAN: ${newBooking.name}<br>
                TARIKH: ${newBooking.date}<br>
                MASA: ${newBooking.slots}<br>
                PAKEJ: ${newBooking.pkgName}<br>
                KAEDAH BAYARAN: ${newBooking.method}<br>
                -----------------------------<br>
                JUMLAH DIBAYAR: RM${newBooking.amount}.00
            `;
            navigate('page-success');
        }

        function finalizing(method) { finalizedBooking(method); }

        // ADMIN LOGIC
        function showAdminLogin() { navigate('page-admin-login'); }
        
        function doAdminLogin() {
            const id = document.getElementById('adm-id').value;
            const pass = document.getElementById('adm-pass').value;
            if (id === 'admin' && pass === 'admin123***') {
                updateAdminDashboard();
                navigate('page-admin-dash');
            } else { alert("INI BUKAN ADMIN!"); }
        }

        function updateAdminDashboard() {
            const list = document.getElementById('admin-list');
            const rev = bookings.reduce((sum, b) => sum + b.amount, 0);
            
            document.getElementById('stat-revenue').innerText = `RM ${rev}.00`;
            document.getElementById('stat-count').innerText = bookings.length;

            list.innerHTML = bookings.map(b => `
                <tr class="border-b border-white/5 hover:bg-cyan-400/5 transition">
                    <td class="p-5 font-bold">${b.name}<br><span class="text-xs text-gray-500">${b.phone}</span></td>
                    <td class="p-5">${b.date}<br><span class="text-cyan-400 text-xs">${b.slots}</span></td>
                    <td class="p-5 italic text-gray-400">${b.pkgName}</td>
                    <td class="p-5 text-right font-cyber text-cyan-400">RM${b.amount}</td>
                </tr>
            `).join('');
        }
        
        function backToBooking() { navigate('page-booking'); }
    </script>
</body>
</html>
