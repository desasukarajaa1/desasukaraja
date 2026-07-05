Page: Desa Sukaraja Official Portal

```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Resmi Desa Sukaraja | Kecamatan Gedong Tataan, Kabupaten Pesawaran</title>
    <meta name="description" content="Portal Resmi Desa Sukaraja, Kecamatan Gedong Tataan, Kabupaten Pesawaran, Provinsi Lampung. Informasi publik, layanan desa, data kependudukan, dan potensi UMKM.">
    <meta name="keywords" content="Desa Sukaraja, Gedong Tataan, Pesawaran, Lampung, Website Resmi Desa Sukaraja, Profil Desa Sukaraja, UMKM Desa Sukaraja">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://code.iconify.design/iconify-icon/1.0.7/iconify-icon.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');
        body { font-family: 'Poppins', sans-serif; transition: background-color 0.3s, color 0.3s; }
        .glass { background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.2); }
        .dark .glass { background: rgba(26, 26, 26, 0.8); border: 1px solid rgba(255, 255, 255, 0.05); }
        .hero-overlay { background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.7)); }
        .text-gold { color: #d4af37; }
        .bg-green-desa { background-color: #2d5016; }
        .border-gold { border-color: #d4af37; }
        .btn-gold { background-color: #d4af37; color: white; transition: all 0.3s; }
        .btn-gold:hover { background-color: #c49f27; transform: translateY(-2px); box-shadow: 0 4px 12px rgba(212, 175, 55, 0.3); }
        .hover-lift { transition: transform 0.3s, box-shadow 0.3s; }
        .hover-lift:hover { transform: translateY(-8px); box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1); }
        @keyframes countUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .animate-count { animation: countUp 1s ease-out forwards; }
        .mega-menu { display: none; }
        .group:hover .mega-menu { display: block; }
    </style>
</head>
<body>
    <div id="root" class="bg-[#f5f5f5] text-slate-800 dark:bg-[#121212] dark:text-gray-100 min-h-screen">
        
        <!-- Loading Spinner -->
        <div id="loader" class="fixed inset-0 z-[100] bg-white dark:bg-[#121212] flex items-center justify-center transition-opacity duration-500">
            <div class="flex flex-col items-center">
                <div class="w-12 h-12 border-4 border-green-700 border-t-gold rounded-full animate-spin"></div>
                <p class="mt-4 font-semibold text-green-700 dark:text-gold">Memuat Data Desa...</p>
            </div>
        </div>

        <!-- Header & Nav -->
        <header id="main-header" class="fixed top-0 w-full z-50 transition-all duration-300">
            <nav class="glass px-6 lg:px-12 py-3 flex items-center justify-between shadow-sm">
                <div class="flex items-center gap-3">
                    <img src="https://upload.wikimedia.org/wikipedia/commons/e/ea/Coat_of_arms_of_Pesawaran_Regency.png" alt="Logo Pesawaran" class="h-12 w-auto">
                    <div>
                        <h1 class="text-xl font-bold text-green-800 dark:text-green-500 leading-tight uppercase">Sukaraja</h1>
                        <p class="text-[10px] tracking-widest text-gray-500 dark:text-gray-400 uppercase">Kab. Pesawaran - Lampung</p>
                    </div>
                </div>

                <ul class="hidden lg:flex items-center gap-6 text-sm font-medium">
                    <li><a id="nav-home" href="#" class="text-green-800 dark:text-green-400 border-b-2 border-green-800">Beranda</a></li>
                    <li class="group relative">
                        <a id="nav-profil" href="#" class="hover:text-gold transition-colors flex items-center gap-1">Profil Desa <iconify-icon icon="lucide:chevron-down"></iconify-icon></a>
                        <div class="mega-menu absolute top-full -left-10 w-48 bg-white dark:bg-zinc-900 shadow-xl rounded-b-xl border-t-4 border-gold p-4 mt-2 space-y-2">
                            <a href="#" class="block px-2 py-1 hover:bg-gray-100 dark:hover:bg-zinc-800 rounded">Sejarah Desa</a>
                            <a href="#" class="block px-2 py-1 hover:bg-gray-100 dark:hover:bg-zinc-800 rounded">Visi & Misi</a>
                            <a href="#" class="block px-2 py-1 hover:bg-gray-100 dark:hover:bg-zinc-800 rounded">Wilayah</a>
                        </div>
                    </li>
                    <li><a id="nav-pem" href="#" class="hover:text-gold transition-colors">Pemerintahan</a></li>
                    <li><a id="nav-data" href="#" class="hover:text-gold transition-colors">Data Desa</a></li>
                    <li><a id="nav-umkm" href="#" class="hover:text-gold transition-colors">UMKM</a></li>
                    <li><a id="nav-layanan" href="#" class="hover:text-gold transition-colors">Pelayanan</a></li>
                    <li><a id="nav-berita" href="#" class="hover:text-gold transition-colors">Berita</a></li>
                    <li><a id="nav-agenda" href="#" class="hover:text-gold transition-colors">Agenda</a></li>
                </ul>

                <div class="flex items-center gap-4">
                    <div class="relative hidden md:block">
                        <input type="text" placeholder="Cari informasi..." class="bg-gray-100 dark:bg-zinc-800 rounded-full px-4 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-gold w-40">
                        <iconify-icon icon="lucide:search" class="absolute right-3 top-2 text-gray-400"></iconify-icon>
                    </div>
                    <button id="dark-mode-toggle" class="w-8 h-8 rounded-full flex items-center justify-center hover:bg-gray-200 dark:hover:bg-zinc-800">
                        <iconify-icon icon="lucide:moon" class="dark:hidden text-lg"></iconify-icon>
                        <iconify-icon icon="lucide:sun" class="hidden dark:block text-lg text-gold"></iconify-icon>
                    </button>
                    <button class="lg:hidden text-2xl"><iconify-icon icon="lucide:menu"></iconify-icon></button>
                </div>
            </nav>
        </header>

        <!-- Hero Section -->
        <section id="hero" class="relative h-screen min-h-[600px] flex items-center overflow-hidden">
            <img src="https://images.unsplash.com/photo-1570584885541-24707dc87930?q=80&w=2000" alt="Pedesaan Lampung" class="absolute inset-0 w-full h-full object-cover">
            <div class="absolute inset-0 hero-overlay"></div>
            <div class="relative z-10 container mx-auto px-6 lg:px-20 text-white">
                <nav class="mb-6 flex items-center gap-2 text-sm text-gray-300">
                    <a href="#">Beranda</a>
                    <iconify-icon icon="lucide:chevron-right"></iconify-icon>
                    <span class="text-gold">Halaman Utama</span>
                </nav>
                <div class="max-w-4xl">
                    <h2 class="text-lg md:text-xl font-medium text-gold mb-2 tracking-wide uppercase">Portal Resmi Pemerintah Desa</h2>
                    <h1 class="text-4xl md:text-7xl font-bold leading-tight mb-6">
                        Selamat Datang di <br/>
                        <span class="text-green-400">Website Resmi Desa Sukaraja</span>
                    </h1>
                    <p class="text-lg md:text-xl text-gray-200 mb-10 leading-relaxed max-w-3xl">
                        Desa Sukaraja merupakan desa mandiri di Kecamatan Gedong Tataan, Kabupaten Pesawaran, Provinsi Lampung yang terus berkembang menuju desa yang maju, sejahtera, dan berbasis pelayanan masyarakat prima.
                    </p>
                    <div class="flex flex-wrap gap-4">
                        <a id="cta-profil" href="#" class="btn-gold px-8 py-3.5 rounded-xl font-semibold inline-flex items-center gap-2">Profil Desa <iconify-icon icon="lucide:arrow-right"></iconify-icon></a>
                        <a id="cta-layanan" href="#" class="bg-white/10 backdrop-blur-md hover:bg-white/20 border border-white/30 px-8 py-3.5 rounded-xl font-semibold transition-all">Layanan Publik</a>
                        <a id="cta-umkm" href="#" class="bg-white/10 backdrop-blur-md hover:bg-white/20 border border-white/30 px-8 py-3.5 rounded-xl font-semibold transition-all">UMKM Desa</a>
                        <a id="cta-berita" href="#" class="bg-white/10 backdrop-blur-md hover:bg-white/20 border border-white/30 px-8 py-3.5 rounded-xl font-semibold transition-all">Berita Desa</a>
                    </div>
                </div>
            </div>
            <!-- Scroll Indicator -->
            <div class="absolute bottom-10 left-1/2 -translate-x-1/2 animate-bounce">
                <iconify-icon icon="lucide:chevron-down" class="text-white text-3xl"></iconify-icon>
            </div>
        </section>

        <!-- Quick Stats Dashboard -->
        <section class="relative -mt-16 z-20 container mx-auto px-6">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="bg-white dark:bg-zinc-900 rounded-2xl p-6 shadow-xl border-b-4 border-green-700 flex flex-col items-center text-center animate-count">
                    <div class="w-14 h-14 bg-green-100 dark:bg-green-900/30 rounded-full flex items-center justify-center text-green-700 mb-4">
                        <iconify-icon icon="lucide:users" class="text-2xl"></iconify-icon>
                    </div>
                    <span class="text-3xl font-bold text-slate-800 dark:text-white">9.382</span>
                    <p class="text-sm text-gray-500 font-medium uppercase mt-1">Total Penduduk</p>
                </div>
                <div class="bg-white dark:bg-zinc-900 rounded-2xl p-6 shadow-xl border-b-4 border-gold flex flex-col items-center text-center animate-count" style="animation-delay: 0.1s">
                    <div class="w-14 h-14 bg-amber-100 dark:bg-amber-900/30 rounded-full flex items-center justify-center text-amber-600 mb-4">
                        <iconify-icon icon="lucide:home" class="text-2xl"></iconify-icon>
                    </div>
                    <span class="text-3xl font-bold text-slate-800 dark:text-white">2.623</span>
                    <p class="text-sm text-gray-500 font-medium uppercase mt-1">Kepala Keluarga</p>
                </div>
                <div class="bg-white dark:bg-zinc-900 rounded-2xl p-6 shadow-xl border-b-4 border-green-700 flex flex-col items-center text-center animate-count" style="animation-delay: 0.2s">
                    <div class="w-14 h-14 bg-green-100 dark:bg-green-900/30 rounded-full flex items-center justify-center text-green-700 mb-4">
                        <iconify-icon icon="lucide:map-pin" class="text-2xl"></iconify-icon>
                    </div>
                    <span class="text-3xl font-bold text-slate-800 dark:text-white">8</span>
                    <p class="text-sm text-gray-500 font-medium uppercase mt-1">Jumlah Dusun</p>
                </div>
                <div class="bg-white dark:bg-zinc-900 rounded-2xl p-6 shadow-xl border-b-4 border-gold flex flex-col items-center text-center animate-count" style="animation-delay: 0.3s">
                    <div class="w-14 h-14 bg-amber-100 dark:bg-amber-900/30 rounded-full flex items-center justify-center text-amber-600 mb-4">
                        <iconify-icon icon="lucide:layers" class="text-2xl"></iconify-icon>
                    </div>
                    <span class="text-3xl font-bold text-slate-800 dark:text-white">28</span>
                    <p class="text-sm text-gray-500 font-medium uppercase mt-1">Jumlah RT</p>
                </div>
            </div>

            <!-- Demographics Mini Card -->
            <div class="mt-8 flex flex-wrap justify-center gap-4">
                <div class="glass px-6 py-3 rounded-full flex items-center gap-3">
                    <iconify-icon icon="lucide:man" class="text-blue-500 text-xl"></iconify-icon>
                    <span class="text-sm font-semibold">Laki-laki: <span class="text-blue-600">4.910 Jiwa</span></span>
                </div>
                <div class="glass px-6 py-3 rounded-full flex items-center gap-3">
                    <iconify-icon icon="lucide:woman" class="text-pink-500 text-xl"></iconify-icon>
                    <span class="text-sm font-semibold">Perempuan: <span class="text-pink-600">4.472 Jiwa</span></span>
                </div>
            </div>
        </section>

        <!-- Data Visualization Section -->
        <section class="py-20 bg-white dark:bg-[#1a1a1a] mt-10">
            <div class="container mx-auto px-6">
                <div class="text-center mb-16">
                    <h3 class="text-green-700 font-bold uppercase tracking-widest text-sm mb-2">Statistik Desa</h3>
                    <h2 class="text-3xl md:text-4xl font-bold dark:text-white">Dashboard Interaktif Desa Sukaraja</h2>
                    <div class="w-24 h-1.5 bg-gold mx-auto mt-4 rounded-full"></div>
                </div>

                <div class="grid lg:grid-cols-2 gap-12 items-start">
                    <!-- Land Use -->
                    <div class="bg-[#f9f9f9] dark:bg-zinc-900 p-8 rounded-3xl shadow-inner border border-gray-100 dark:border-zinc-800">
                        <h4 class="text-xl font-bold mb-8 flex items-center gap-2">
                            <iconify-icon icon="lucide:pie-chart" class="text-green-600"></iconify-icon>
                            Penggunaan Lahan (262 Hektare)
                        </h4>
                        <div class="relative h-[300px] flex items-center justify-center">
                            <canvas id="landUseChart"></canvas>
                        </div>
                    </div>

                    <!-- Infrastructure -->
                    <div class="bg-[#f9f9f9] dark:bg-zinc-900 p-8 rounded-3xl shadow-inner border border-gray-100 dark:border-zinc-800">
                        <h4 class="text-xl font-bold mb-8 flex items-center gap-2">
                            <iconify-icon icon="lucide:construction" class="text-amber-600"></iconify-icon>
                            Kondisi Infrastruktur Jalan
                        </h4>
                        <div class="space-y-8">
                            <div>
                                <div class="flex justify-between items-center mb-3">
                                    <span class="text-sm font-medium">Total Panjang Jalan</span>
                                    <span class="text-lg font-bold text-green-700">5.4 KM</span>
                                </div>
                                <div class="relative pt-1">
                                    <div class="flex mb-2 items-center justify-between">
                                        <div>
                                            <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-green-600 bg-green-200">
                                                Kondisi Baik (40%)
                                            </span>
                                        </div>
                                        <div class="text-right">
                                            <span class="text-xs font-semibold inline-block text-green-600">
                                                2.16 KM
                                            </span>
                                        </div>
                                    </div>
                                    <div class="overflow-hidden h-3 mb-4 text-xs flex rounded-full bg-gray-200">
                                        <div style="width:40%" class="shadow-none flex flex-col text-center whitespace-nowrap text-white justify-center bg-green-500"></div>
                                    </div>
                                </div>
                                <div class="relative pt-1">
                                    <div class="flex mb-2 items-center justify-between">
                                        <div>
                                            <span class="text-xs font-semibold inline-block py-1 px-2 uppercase rounded-full text-red-600 bg-red-200">
                                                Perlu Perbaikan (60%)
                                            </span>
                                        </div>
                                        <div class="text-right">
                                            <span class="text-xs font-semibold inline-block text-red-600">
                                                3.24 KM
                                            </span>
                                        </div>
                                    </div>
                                    <div class="overflow-hidden h-3 mb-4 text-xs flex rounded-full bg-gray-200">
                                        <div style="width:60%" class="shadow-none flex flex-col text-center whitespace-nowrap text-white justify-center bg-red-500"></div>
                                    </div>
                                </div>
                                <p class="text-xs text-gray-500 italic mt-4">*Data berdasarkan survey infrastruktur desa semester terakhir.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Village Facilities Grid -->
        <section class="py-20 bg-[#f5f5f5] dark:bg-[#121212]">
            <div class="container mx-auto px-6">
                <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
                    <div>
                        <h3 class="text-green-700 font-bold uppercase tracking-widest text-sm mb-2">Fasilitas Publik</h3>
                        <h2 class="text-3xl md:text-4xl font-bold dark:text-white">Sarana & Prasarana Desa</h2>
                    </div>
                    <a href="#" class="text-green-700 font-semibold hover:text-gold flex items-center gap-2 mt-4 md:mt-0">
                        Lihat Detail Peta Fasilitas <iconify-icon icon="lucide:arrow-right"></iconify-icon>
                    </a>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Card Education -->
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-sm hover-lift flex gap-5">
                        <div class="flex-shrink-0 w-12 h-12 bg-blue-50 dark:bg-blue-900/20 rounded-xl flex items-center justify-center text-blue-600">
                            <iconify-icon icon="lucide:graduation-cap" class="text-2xl"></iconify-icon>
                        </div>
                        <div>
                            <h5 class="text-lg font-bold mb-1">Pendidikan Anak</h5>
                            <p class="text-gray-500 text-sm">7 Unit TK/PAUD Tersebar</p>
                        </div>
                    </div>
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-sm hover-lift flex gap-5">
                        <div class="flex-shrink-0 w-12 h-12 bg-blue-50 dark:bg-blue-900/20 rounded-xl flex items-center justify-center text-blue-600">
                            <iconify-icon icon="lucide:school" class="text-2xl"></iconify-icon>
                        </div>
                        <div>
                            <h5 class="text-lg font-bold mb-1">Pendidikan Dasar</h5>
                            <p class="text-gray-500 text-sm">5 Unit Sekolah Dasar (SD)</p>
                        </div>
                    </div>
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-sm hover-lift flex gap-5">
                        <div class="flex-shrink-0 w-12 h-12 bg-blue-50 dark:bg-blue-900/20 rounded-xl flex items-center justify-center text-blue-600">
                            <iconify-icon icon="lucide:book-open" class="text-2xl"></iconify-icon>
                        </div>
                        <div>
                            <h5 class="text-lg font-bold mb-1">Pendidikan Menengah</h5>
                            <p class="text-gray-500 text-sm">2 SMP & 1 SMA</p>
                        </div>
                    </div>
                    <!-- Health -->
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-sm hover-lift flex gap-5">
                        <div class="flex-shrink-0 w-12 h-12 bg-red-50 dark:bg-red-900/20 rounded-xl flex items-center justify-center text-red-600">
                            <iconify-icon icon="lucide:heart-pulse" class="text-2xl"></iconify-icon>
                        </div>
                        <div>
                            <h5 class="text-lg font-bold mb-1">Kesehatan</h5>
                            <p class="text-gray-500 text-sm">1 Pustu & 6 Posyandu</p>
                        </div>
                    </div>
                    <!-- Social -->
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-sm hover-lift flex gap-5">
                        <div class="flex-shrink-0 w-12 h-12 bg-green-50 dark:bg-green-900/20 rounded-xl flex items-center justify-center text-green-600">
                            <iconify-icon icon="lucide:leaf" class="text-2xl"></iconify-icon>
                        </div>
                        <div>
                            <h5 class="text-lg font-bold mb-1">Pemberdayaan</h5>
                            <p class="text-gray-500 text-sm">2 Kelompok Wanita Tani (KWT)</p>
                        </div>
                    </div>
                    <!-- Religious -->
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-sm hover-lift flex gap-5">
                        <div class="flex-shrink-0 w-12 h-12 bg-amber-50 dark:bg-amber-900/20 rounded-xl flex items-center justify-center text-amber-600">
                            <iconify-icon icon="mdi:mosque" class="text-2xl"></iconify-icon>
                        </div>
                        <div>
                            <h5 class="text-lg font-bold mb-1">Sarana Ibadah</h5>
                            <p class="text-gray-500 text-sm">16 Masjid & 7 Musholla</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Complex Demographics Section -->
        <section class="py-20 bg-white dark:bg-[#1a1a1a]">
            <div class="container mx-auto px-6">
                <div class="text-center mb-16">
                    <h2 class="text-3xl font-bold dark:text-white">Kependudukan & Sosial</h2>
                    <p class="text-gray-500 mt-2">Gambaran demografis masyarakat Desa Sukaraja terkini</p>
                </div>

                <div class="grid md:grid-cols-2 gap-10">
                    <!-- Gender & Age -->
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-md border border-gray-100 dark:border-zinc-800">
                        <h5 class="font-bold mb-4 flex items-center gap-2"><iconify-icon icon="lucide:users-round"></iconify-icon> Proporsi Gender</h5>
                        <div class="h-[250px]"><canvas id="genderChart"></canvas></div>
                    </div>
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-md border border-gray-100 dark:border-zinc-800">
                        <h5 class="font-bold mb-4 flex items-center gap-2"><iconify-icon icon="lucide:calendar-clock"></iconify-icon> Kelompok Usia</h5>
                        <div class="h-[250px]"><canvas id="ageChart"></canvas></div>
                    </div>
                    <!-- Education & Job -->
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-md border border-gray-100 dark:border-zinc-800">
                        <h5 class="font-bold mb-4 flex items-center gap-2"><iconify-icon icon="lucide:graduation-cap"></iconify-icon> Tingkat Pendidikan Terakhir</h5>
                        <div class="h-[250px]"><canvas id="educationChart"></canvas></div>
                    </div>
                    <div class="bg-white dark:bg-zinc-900 p-6 rounded-2xl shadow-md border border-gray-100 dark:border-zinc-800">
                        <h5 class="font-bold mb-4 flex items-center gap-2"><iconify-icon icon="lucide:briefcase"></iconify-icon> Mata Pencaharian Utama</h5>
                        <div class="h-[250px]"><canvas id="jobChart"></canvas></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Visitor Counter Widget (Floating Bottom Left) -->
        <div class="fixed bottom-6 left-6 z-40">
            <div class="glass p-3 px-5 rounded-full shadow-lg flex items-center gap-3 animate-pulse">
                <div class="flex items-center gap-1.5">
                    <span class="w-2 h-2 rounded-full bg-green-500 animate-ping"></span>
                    <span class="text-[10px] font-bold uppercase tracking-tighter">Online</span>
                </div>
                <div class="h-4 w-[1px] bg-gray-300"></div>
                <div class="text-xs font-semibold">
                    Pengunjung: <span class="text-green-700">1,248</span>
                </div>
            </div>
        </div>

        <!-- Floating Actions -->
        <div class="fixed bottom-6 right-6 z-40 flex flex-col gap-3">
            <button id="back-to-top" class="hidden w-12 h-12 bg-white dark:bg-zinc-800 text-green-700 dark:text-gold rounded-full shadow-lg flex items-center justify-center hover:bg-gray-100 transition-all border border-gray-200 dark:border-zinc-700">
                <iconify-icon icon="lucide:chevron-up" class="text-2xl"></iconify-icon>
            </button>
            <a href="https://wa.me/628123456789" target="_blank" class="group relative">
                <div class="absolute right-full mr-3 top-1/2 -translate-y-1/2 bg-green-600 text-white text-[10px] font-bold py-1 px-3 rounded-lg opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap">
                    Chat Pelayanan Desa
                </div>
                <div class="w-14 h-14 bg-green-500 text-white rounded-full shadow-2xl flex items-center justify-center hover:scale-110 transition-transform cursor-pointer">
                    <iconify-icon icon="logos:whatsapp-icon" class="text-3xl"></iconify-icon>
                </div>
            </a>
        </div>

        <!-- Footer -->
        <footer class="bg-[#0a1a05] text-gray-300 pt-20 pb-10">
            <div class="container mx-auto px-6 lg:px-20">
                <div class="grid lg:grid-cols-4 gap-12 mb-16">
                    <!-- Brand -->
                    <div class="space-y-6">
                        <div class="flex items-center gap-3">
                            <img src="https://upload.wikimedia.org/wikipedia/commons/e/ea/Coat_of_arms_of_Pesawaran_Regency.png" alt="Logo" class="h-16">
                            <div class="text-white">
                                <h4 class="text-xl font-bold leading-none">DESA SUKARAJA</h4>
                                <p class="text-[10px] tracking-widest mt-1 uppercase text-gold">Kabupaten Pesawaran</p>
                            </div>
                        </div>
                        <p class="text-sm leading-relaxed">
                            Portal informasi dan pelayanan digital resmi Desa Sukaraja. Berkomitmen dalam transparansi tata kelola pemerintahan menuju desa yang mandiri dan sejahtera.
                        </p>
                        <div class="flex gap-4">
                            <a href="#" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-gold hover:text-white transition-all"><iconify-icon icon="lucide:facebook"></iconify-icon></a>
                            <a href="#" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-gold hover:text-white transition-all"><iconify-icon icon="lucide:instagram"></iconify-icon></a>
                            <a href="#" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-gold hover:text-white transition-all"><iconify-icon icon="lucide:youtube"></iconify-icon></a>
                        </div>
                    </div>

                    <!-- Quick Links -->
                    <div>
                        <h5 class="text-white font-bold mb-6 relative inline-block">
                            Tautan Cepat
                            <span class="absolute -bottom-2 left-0 w-12 h-1 bg-gold rounded-full"></span>
                        </h5>
                        <ul class="space-y-3 text-sm">
                            <li><a href="#" class="hover:text-gold flex items-center gap-2"><iconify-icon icon="lucide:chevron-right" class="text-[10px]"></iconify-icon> Profil Desa</a></li>
                            <li><a href="#" class="hover:text-gold flex items-center gap-2"><iconify-icon icon="lucide:chevron-right" class="text-[10px]"></iconify-icon> Pemerintahan</a></li>
                            <li><a href="#" class="hover:text-gold flex items-center gap-2"><iconify-icon icon="lucide:chevron-right" class="text-[10px]"></iconify-icon> Pelayanan Publik</a></li>
                            <li><a href="#" class="hover:text-gold flex items-center gap-2"><iconify-icon icon="lucide:chevron-right" class="text-[10px]"></iconify-icon> Katalog UMKM</a></li>
                            <li><a href="#" class="hover:text-gold flex items-center gap-2"><iconify-icon icon="lucide:chevron-right" class="text-[10px]"></iconify-icon> Berita Desa</a></li>
                        </ul>
                    </div>

                    <!-- Contact Info -->
                    <div>
                        <h5 class="text-white font-bold mb-6 relative inline-block">
                            Hubungi Kami
                            <span class="absolute -bottom-2 left-0 w-12 h-1 bg-gold rounded-full"></span>
                        </h5>
                        <ul class="space-y-4 text-sm">
                            <li class="flex gap-3">
                                <iconify-icon icon="lucide:map-pin" class="text-gold mt-1"></iconify-icon>
                                <span>Jl. Raya Desa Sukaraja, Kec. Gedong Tataan, Kab. Pesawaran, Lampung, 35366</span>
                            </li>
                            <li class="flex gap-3">
                                <iconify-icon icon="lucide:phone" class="text-gold mt-1"></iconify-icon>
                                <span>(0721) 1234567</span>
                            </li>
                            <li class="flex gap-3">
                                <iconify-icon icon="lucide:mail" class="text-gold mt-1"></iconify-icon>
                                <span>pemdes@sukaraja.desa.id</span>
                            </li>
                            <li class="flex gap-3">
                                <iconify-icon icon="lucide:clock" class="text-gold mt-1"></iconify-icon>
                                <span>Senin - Jumat: 08:00 - 15:30 WIB</span>
                            </li>
                        </ul>
                    </div>

                    <!-- Map -->
                    <div>
                        <h5 class="text-white font-bold mb-6 relative inline-block">
                            Lokasi Desa
                            <span class="absolute -bottom-2 left-0 w-12 h-1 bg-gold rounded-full"></span>
                        </h5>
                        <div class="rounded-xl overflow-hidden h-40 border border-white/10">
                            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3972.1121175654316!2d105.110594!3d-5.399923!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNcKwMjMnNTkuNyJTIDEwNcKwMDYnMzguMSJF!5e0!3m2!1sid!2sid!4v1700000000000!5m2!1sid!2sid" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
                        </div>
                    </div>
                </div>

                <hr class="border-white/10 mb-8">

                <div class="flex flex-col md:flex-row justify-between items-center text-xs text-gray-500 gap-4">
                    <p>© 2026 Pemerintah Desa Sukaraja. Seluruh Hak Cipta Dilindungi.</p>
                    <div class="flex gap-6">
                        <a href="#" class="hover:text-gold">Kebijakan Privasi</a>
                        <a href="#" class="hover:text-gold">Syarat & Ketentuan</a>
                        <a href="#" class="hover:text-gold">Peta Situs</a>
                    </div>
                </div>
            </div>
        </footer>

    </div>

    <script>
        // Page Loader
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.getElementById('loader').style.opacity = '0';
                setTimeout(() => document.getElementById('loader').style.display = 'none', 500);
            }, 800);
        });

        // Sticky Header Effect
        const header = document.getElementById('main-header');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                header.querySelector('nav').classList.add('py-2', 'shadow-md');
                header.querySelector('nav').classList.remove('py-3');
            } else {
                header.querySelector('nav').classList.remove('py-2', 'shadow-md');
                header.querySelector('nav').classList.add('py-3');
            }
            
            // Back to top button
            const btt = document.getElementById('back-to-top');
            if (window.scrollY > 500) {
                btt.classList.remove('hidden');
                btt.classList.add('flex');
            } else {
                btt.classList.add('hidden');
                btt.classList.remove('flex');
            }
        });

        document.getElementById('back-to-top').addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Dark Mode Toggle
        const toggleBtn = document.getElementById('dark-mode-toggle');
        toggleBtn.addEventListener('click', () => {
            document.documentElement.classList.toggle('dark');
            localStorage.setItem('theme', document.documentElement.classList.contains('dark') ? 'dark' : 'light');
        });

        // Charts Implementation
        const ctxLand = document.getElementById('landUseChart').getContext('2d');
        new Chart(ctxLand, {
            type: 'doughnut',
            data: {
                labels: ['Sawah', 'Ladang', 'Permukiman', 'Pekarangan', 'Perkebunan'],
                datasets: [{
                    data: [35, 20, 15, 10, 20],
                    backgroundColor: ['#2d5016', '#d4af37', '#64748b', '#94a3b8', '#166534'],
                    borderWidth: 0
                }]
            },
            options: {
                cutout: '70%',
                plugins: { legend: { position: 'bottom', labels: { usePointStyle: true, padding: 20 } } }
            }
        });

        const ctxGender = document.getElementById('genderChart').getContext('2d');
        new Chart(ctxGender, {
            type: 'bar',
            data: {
                labels: ['Laki-laki', 'Perempuan'],
                datasets: [{
                    label: 'Jumlah Penduduk',
                    data: [4910, 4472],
                    backgroundColor: ['#3b82f6', '#ec4899']
                }]
            },
            options: { responsive: true, maintainAspectRatio: false }
        });

        const ctxAge = document.getElementById('ageChart').getContext('2d');
        new Chart(ctxAge, {
            type: 'pie',
            data: {
                labels: ['0-14th', '15-64th', '65th+'],
                datasets: [{
                    data: [25, 65, 10],
                    backgroundColor: ['#d4af37', '#2d5016', '#64748b']
                }]
            },
            options: { responsive: true, maintainAspectRatio: false }
        });

        const ctxEdu = document.getElementById('educationChart').getContext('2d');
        new Chart(ctxEdu, {
            type: 'bar',
            data: {
                labels: ['SD', 'SMP', 'SMA', 'S1', 'Lainnya'],
                datasets: [{
                    label: 'Pendidikan',
                    data: [3000, 2500, 3200, 500, 182],
                    backgroundColor: '#d4af37'
                }]
            },
            options: { responsive: true, maintainAspectRatio: false }
        });

        const ctxJob = document.getElementById('jobChart').getContext('2d');
        new Chart(ctxJob, {
            type: 'polarArea',
            data: {
                labels: ['Petani', 'Pedagang', 'PNS', 'Lainnya'],
                datasets: [{
                    data: [45, 25, 10, 20],
                    backgroundColor: ['#2d5016', '#d4af37', '#3b82f6', '#64748b']
                }]
            },
            options: { responsive: true, maintainAspectRatio: false }
        });
    </script>
</body>
</html>
```

Please reference this design and implement it into our codebase; Try to understand the structure, which part of our codebase is relevant and implement
