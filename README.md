<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Quảng cáo Phúc Khang Adv - Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng | phuckhangadv.com</title>
    <meta name="description" content="Quảng cáo Phúc Khang Adv (phuckhangadv.com) - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, Hộp đèn, LED ma trận, Neon Sign, Mặt dựng Alu tại 113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng. Hotline: 0931.961.899.">

    <!-- Ảnh thumbnail khi chia sẻ link trang web (Open Graph & Twitter Card dùng logo chính thức) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://phuckhangadv.com/">
    <meta property="og:title" content="Quảng cáo Phúc Khang Adv - Thiết Kế & Thi Công Bảng Hiệu Đà Nẵng">
    <meta property="og:description" content="Thi công bảng hiệu chữ nổi Mica, Inox, Hộp đèn LED, Mặt dựng Alu chuyên nghiệp tại Đà Nẵng. Hotline/Zalo: 0931.961.899.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq=w1200">
    <meta property="og:image:alt" content="Logo Quảng cáo Phúc Khang Adv">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quảng cáo Phúc Khang Adv - phuckhangadv.com">
    <meta name="twitter:description" content="Thiết kế, thi công bảng hiệu quảng cáo uy tín tại Đà Nẵng - Hotline: 0931.961.899">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq=w192">

    <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        /* Bảng màu đồng bộ theo thương hiệu Quảng cáo Phúc Khang Adv */
                        brand: {
                            DEFAULT: '#b91c1c', /* Đỏ thương hiệu đậm sang trọng */
                            dark: '#991b1b',
                            light: '#dc2626',
                            soft: '#fef2f2',
                            gold: '#d97706',    /* Vàng kim nhấn nổi bật */
                            amber: '#f59e0b',
                            navy: '#1e293b'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền và đảm bảo không lệch sang phải trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #f8fafc;
            color: #1f2937;
        }

        /* Khung chiều ngang 98% kích thước màn hình máy tính */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 14px;
                padding-right: 14px;
            }
        }

        /* Kích thước chuẩn của khung Banner: Điện thoại 300x250, Máy tính 1920x1000 */
        .hero-slider-box {
            position: relative;
            width: 100%;
            max-width: 300px;
            height: 250px;
            margin-left: auto;
            margin-right: auto;
            overflow: hidden;
            border-radius: 10px;
        }
        @media (min-width: 420px) and (max-width: 767px) {
            /* Giữ đúng tỉ lệ 300x250 trên điện thoại màn hình rộng */
            .hero-slider-box {
                max-width: 100%;
                height: auto;
                aspect-ratio: 300 / 250;
            }
        }
        @media (min-width: 768px) {
            /* Tỉ lệ chuẩn 1920 x 1000 px trên máy tính */
            .hero-slider-box {
                max-width: 100%;
                height: auto;
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Hiệu ứng trượt mượt 2 banner */
        .hero-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .hero-slide {
            min-width: 100%;
            width: 100%;
            height: 100%;
            position: relative;
            flex-shrink: 0;
        }

        /* Chuẩn Flatsome: Tiêu đề Section kẻ ngang 2 bên */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 18px;
        }
        .flatsome-section-title::before,
        .flatsome-section-title::after {
            content: "";
            flex: 1;
            height: 2px;
            background: #e2e8f0;
        }

        /* Dropdown menu trên máy tính */
        .nav-item-dropdown {
            position: relative;
        }
        .nav-dropdown-panel {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-item-dropdown:hover .nav-dropdown-panel,
        .nav-item-dropdown:focus-within .nav-dropdown-panel {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Hiệu ứng nút liên hệ nổi bật */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(185, 28, 28, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Thẻ sản phẩm Flatsome hover nhẹ */
        .product-card-img {
            transition: transform 0.4s ease;
        }
        .product-card:hover .product-card-img {
            transform: scale(1.04);
        }

        /* Thanh cuộn gọn */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 999px;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased">

    <!-- ==================== HEADER 2 HÀNG CHUẨN FLATSOME ==================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay để tránh tràn viền) -->
        <div class="site-container py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút menu mobile -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-brand-soft hover:text-brand shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img src="https://lh3.googleusercontent.com/d/19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq=w400"
                         alt="Logo Quảng cáo Phúc Khang Adv"
                         onerror="handleImgError(this, '19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq', 'PHUC KHANG ADV')"
                         class="h-8 sm:h-10 w-auto max-w-[120px] sm:max-w-[155px] object-contain rounded">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs sm:text-sm font-extrabold text-brand tracking-tight uppercase">PHÚC KHANG ADV</span>
                        <span class="text-[10px] text-slate-500 font-medium">phuckhangadv.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm ở giữa -->
                <div class="flex-1 max-w-2xl relative min-w-0">
                    <form id="headerSearchForm" class="flex items-center w-full">
                        <input id="searchInput" type="text" autocomplete="off"
                               placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
                               class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-brand transition">
                        <button type="submit" aria-label="Tìm kiếm"
                                class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center rounded-md bg-brand text-white hover:bg-brand-dark transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                    <!-- Hộp gợi ý kết quả tìm kiếm -->
                    <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-slate-200 rounded-lg shadow-xl max-h-72 overflow-y-auto z-50"></div>
                </div>

                <!-- Nút Giỏ hàng -->
                <button id="openCartBtn" type="button"
                        class="relative flex items-center gap-1.5 h-9 sm:h-10 px-2.5 sm:px-3.5 rounded-lg bg-brand-soft border border-red-200 text-brand hover:bg-brand hover:text-white transition shrink-0">
                    <i class="fa-solid fa-cart-shopping text-sm"></i>
                    <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
                    <span id="cartCountBadge"
                          class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold rounded-full bg-brand text-white border border-white">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh danh mục máy tính (Chữ nhỏ gọn, viết liền không xuống dòng từng tên danh mục) -->
        <nav class="hidden lg:block bg-brand text-white border-t border-red-800/40 w-full">
            <div class="site-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0.5 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">TRANG CHỦ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">GIỚI THIỆU</a>
                    </li>

                    <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
                    <li class="nav-item-dropdown shrink-0">
                        <a href="#dich-vu-bang-hieu" class="flex items-center gap-1 px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <div class="nav-dropdown-panel absolute left-1/2 -translate-x-1/2 top-full w-[680px] max-w-[92vw] bg-white text-slate-800 rounded-b-xl shadow-2xl border border-slate-200 p-4 z-50 normal-case">
                            <div class="grid grid-cols-3 gap-4 text-xs">
                                <div>
                                    <a href="#cat-chu-noi" class="block font-bold text-brand mb-1.5 hover:underline">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1 text-[11px] text-slate-600">
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Inox (vàng gương, trắng xước...)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand block">• Chữ nổi Alu</a></li>
                                    </ul>
                                    <a href="#cat-hop-den" class="block font-bold text-brand mt-3 mb-1.5 hover:underline">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1 text-[11px] text-slate-600">
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn Mica hút nổi</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand block">• Hộp đèn LED vẫy</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-den-led" class="block font-bold text-brand mb-1.5 hover:underline">Bảng hiệu đèn LED & Điện tử</a>
                                    <ul class="space-y-1 text-[11px] text-slate-600">
                                        <li><a href="#cat-den-led" class="hover:text-brand block">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#cat-den-led" class="hover:text-brand block">• Đèn LED Neon Sign nghệ thuật</a></li>
                                        <li><a href="#cat-den-led" class="hover:text-brand block">• Màn hình LED quảng cáo</a></li>
                                    </ul>
                                    <a href="#cat-mat-dung" class="block font-bold text-brand mt-3 mb-1.5 hover:underline">Mặt dựng & Nội ngoại thất</a>
                                    <ul class="space-y-1 text-[11px] text-slate-600">
                                        <li><a href="#cat-mat-dung" class="hover:text-brand block">• Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand block">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand block">• Tranh dán tường, decal kính</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-nganh-nghe" class="block font-bold text-brand mb-1.5 hover:underline">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1 text-[11px] text-slate-600">
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Quán Cafe / Trà sữa</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand block">• Bảng hiệu Công ty / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown Dự án đã làm -->
                    <li class="nav-item-dropdown shrink-0">
                        <a href="#du-an-da-lam" class="flex items-center gap-1 px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <div class="nav-dropdown-panel absolute left-0 top-full w-64 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50 normal-case text-xs">
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Hộp đèn / LED vẫy</a>
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#bang-gia" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">BẢNG GIÁ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">TIN TỨC</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- ==================== MENU MOBILE DRAWER ==================== -->
    <div id="mobileMenuOverlay" class="hidden fixed inset-0 bg-slate-900/60 z-50 transition-opacity">
        <div class="w-[84%] max-w-[320px] h-full bg-white shadow-2xl flex flex-col overflow-hidden">
            <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
                <span class="font-bold text-sm uppercase tracking-wide">Danh mục trang web</span>
                <button id="closeMobileMenuBtn" type="button" class="w-8 h-8 flex items-center justify-center rounded-md hover:bg-white/15">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm font-medium">
                <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-semibold">TRANG CHỦ</a>
                <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-semibold">GIỚI THIỆU</a>

                <!-- Accordion Dịch vụ -->
                <div class="border border-slate-100 rounded-lg overflow-hidden">
                    <button type="button" onclick="toggleMobileSub('subDichVu', this)"
                            class="w-full flex items-center justify-between px-3 py-2.5 bg-slate-50 font-semibold text-brand">
                        <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                        <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                    </button>
                    <div id="subDichVu" class="px-3 py-2 space-y-1.5 text-xs bg-white">
                        <a href="#cat-chu-noi" class="mobile-nav-link block py-1.5 text-slate-700 hover:text-brand">• Bảng hiệu chữ nổi</a>
                        <a href="#cat-hop-den" class="mobile-nav-link block py-1.5 text-slate-700 hover:text-brand">• Bảng hiệu hộp đèn</a>
                        <a href="#cat-den-led" class="mobile-nav-link block py-1.5 text-slate-700 hover:text-brand">• Bảng hiệu đèn LED & Điện tử</a>
                        <a href="#cat-mat-dung" class="mobile-nav-link block py-1.5 text-slate-700 hover:text-brand">• Mặt dựng & Trang trí nội ngoại thất</a>
                        <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1.5 text-slate-700 hover:text-brand">• Dịch vụ theo ngành nghề</a>
                    </div>
                </div>

                <a href="#du-an-da-lam" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-semibold">DỰ ÁN ĐÃ LÀM</a>
                <a href="#bang-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-semibold">BẢNG GIÁ</a>
                <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-semibold">TIN TỨC</a>
                <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-semibold">LIÊN HỆ</a>
            </div>
            <div class="p-3 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
                <div class="font-bold text-brand">Quảng cáo Phúc Khang Adv</div>
                <div><i class="fa-solid fa-phone mr-1 text-brand"></i> 0931.961.899</div>
                <div><i class="fa-solid fa-location-dot mr-1 text-brand"></i> 113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</div>
            </div>
        </div>
    </div>

    <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
    <main id="trang-chu" class="site-container py-3 sm:py-4 space-y-8 sm:space-y-10">

        <!-- 1. SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY (Desktop 1920x1000, Mobile 300x250, chữ nổi bật cách xa viền) -->
        <section aria-label="Banner Quảng cáo Phúc Khang Adv" class="w-full">
            <div class="hero-slider-box shadow-lg bg-slate-900">
                <div id="heroTrack" class="hero-track">

                    <!-- BANNER 1 -->
                    <div class="hero-slide">
                        <img src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1600"
                             alt="Thi công bảng hiệu chữ nổi Mica Inox Phúc Khang Adv"
                             onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'PHUC KHANG ADV')"
                             class="w-full h-full object-cover object-center">
                        <!-- Lớp phủ gradient giúp chữ nổi bật sắc nét trên nền ảnh -->
                        <div class="absolute inset-0 bg-gradient-to-r from-slate-950/85 via-red-950/65 to-slate-900/55"></div>
                        <!-- Nội dung chữ đặt sâu bên trong, cách xa viền 4 phía trên cả điện thoại (300x250) và máy tính (1920x1000) -->
                        <div class="absolute inset-0 flex items-center justify-center text-center px-7 py-6 sm:px-14 sm:py-10 md:px-24 md:py-14 lg:px-32 lg:py-20">
                            <div class="max-w-4xl w-full flex flex-col items-center justify-center space-y-2 sm:space-y-4 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-base lg:text-lg font-bold tracking-widest uppercase text-amber-300 drop-shadow">
                                    QUẢNG CÁO PHÚC KHANG ADV • ĐÀ NẴNG
                                </p>
                                <h1 class="text-[15px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white drop-shadow-md">
                                    THI CÔNG BẢNG HIỆU CHỮ NỔI &amp; MẶT DỰNG ALU CHUYÊN NGHIỆP
                                </h1>
                                <p class="text-[10px] leading-snug sm:text-sm md:text-base lg:text-xl text-slate-100 max-w-2xl drop-shadow">
                                    Chữ nổi Mica, Inox 304, Tôn sơn tĩnh điện — Sản xuất trực tiếp tại xưởng, thiết kế ấn tượng, bền đẹp theo thời gian.
                                </p>
                                <div class="pt-1 sm:pt-2 flex items-center justify-center gap-2 sm:gap-3">
                                    <a href="#form-bao-gia"
                                       class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-2.5 md:px-8 md:py-3 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-[10px] sm:text-xs md:text-base shadow-lg transition">
                                        NHẬN BÁO GIÁ NGAY
                                    </a>
                                    <a href="#dich-vu-bang-hieu"
                                       class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/50 font-semibold text-[10px] sm:text-xs md:text-base backdrop-blur-sm transition">
                                        XEM MẪU ĐẸP
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hero-slide">
                        <img src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w1600"
                             alt="Thi công hộp đèn LED Neon Sign và màn hình LED Đà Nẵng"
                             onerror="handleImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'HOP DEN LED NEON')"
                             class="w-full h-full object-cover object-center">
                        <!-- Lớp phủ gradient sang trọng -->
                        <div class="absolute inset-0 bg-gradient-to-r from-red-950/85 via-slate-950/70 to-slate-900/55"></div>
                        <!-- Nội dung chữ cách xa viền banner ở mọi màn hình -->
                        <div class="absolute inset-0 flex items-center justify-center text-center px-7 py-6 sm:px-14 sm:py-10 md:px-24 md:py-14 lg:px-32 lg:py-20">
                            <div class="max-w-4xl w-full flex flex-col items-center justify-center space-y-2 sm:space-y-4 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-base lg:text-lg font-bold tracking-widest uppercase text-amber-300 drop-shadow">
                                    GIẢI PHÁP ÁNH SÁNG NỔI BẬT NGÀY &amp; ĐÊM
                                </p>
                                <h2 class="text-[15px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white drop-shadow-md">
                                    HỘP ĐÈN LED VẪY, NEON SIGN &amp; MÀN HÌNH LED QUẢNG CÁO
                                </h2>
                                <p class="text-[10px] leading-snug sm:text-sm md:text-base lg:text-xl text-slate-100 max-w-2xl drop-shadow">
                                    Trọn gói bảng hiệu Spa, Quán Cafe, Shop Thời Trang, Văn Phòng — Bảo hành dài hạn, lắp đặt nhanh tại Đà Nẵng.
                                </p>
                                <div class="pt-1 sm:pt-2 flex items-center justify-center gap-2 sm:gap-3">
                                    <a href="#bang-gia"
                                       class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-6 sm:py-2.5 md:px-8 md:py-3 rounded-lg bg-brand hover:bg-brand-light text-white font-bold text-[10px] sm:text-xs md:text-base shadow-lg border border-amber-400/60 transition">
                                        XEM BẢNG GIÁ
                                    </a>
                                    <a href="#du-an-da-lam"
                                       class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/50 font-semibold text-[10px] sm:text-xs md:text-base backdrop-blur-sm transition">
                                        DỰ ÁN THỰC TẾ
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút chuyển slide trái/phải gọn sát mép không đè chữ -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước"
                        class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 w-6 h-6 sm:w-9 sm:h-9 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition z-10">
                    <i class="fa-solid fa-chevron-left text-[10px] sm:text-sm"></i>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner kế tiếp"
                        class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 w-6 h-6 sm:w-9 sm:h-9 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition z-10">
                    <i class="fa-solid fa-chevron-right text-[10px] sm:text-sm"></i>
                </button>

                <!-- Chấm phân trang dưới banner -->
                <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
                    <button type="button" onclick="goToSlide(0)" aria-label="Banner 1" class="hero-dot w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-amber-400 transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" aria-label="Banner 2" class="hero-dot w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/60 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- 2. THANH CHỌN NHANH DANH MỤC TRANG CHỦ (Chữ nhỏ gọn, dễ thao tác) -->
        <section id="dich-vu-bang-hieu" class="bg-white rounded-xl border border-slate-200 p-3 sm:p-4 shadow-sm">
            <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2">
                <a href="#cat-chu-noi" class="px-2.5 py-1.5 rounded-lg bg-brand text-white text-[11px] sm:text-xs font-semibold hover:bg-brand-dark transition">Bảng hiệu chữ nổi</a>
                <a href="#cat-hop-den" class="px-2.5 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-brand hover:text-white text-[11px] sm:text-xs font-semibold transition">Bảng hiệu hộp đèn</a>
                <a href="#cat-den-led" class="px-2.5 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-brand hover:text-white text-[11px] sm:text-xs font-semibold transition">Đèn LED &amp; Điện tử</a>
                <a href="#cat-mat-dung" class="px-2.5 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-brand hover:text-white text-[11px] sm:text-xs font-semibold transition">Mặt dựng &amp; Nội ngoại thất</a>
                <a href="#cat-nganh-nghe" class="px-2.5 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-brand hover:text-white text-[11px] sm:text-xs font-semibold transition">Dịch vụ theo ngành nghề</a>
                <a href="#du-an-da-lam" class="px-2.5 py-1.5 rounded-lg bg-slate-100 text-slate-700 hover:bg-brand hover:text-white text-[11px] sm:text-xs font-semibold transition">Dự án đã làm</a>
            </div>
        </section>

        <!-- 3. CÁC KHỐI SẢN PHẨM / DỊCH VỤ BẢNG HIỆU (Render tự động chuẩn Flatsome: 2 cột mobile, 4 cột desktop) -->
        <div id="serviceSectionsContainer" class="space-y-8 sm:space-y-10"></div>

        <!-- 4. DỰ ÁN ĐÃ LÀM -->
        <section id="du-an-da-lam" class="bg-white rounded-xl border border-slate-200 p-3 sm:p-5 shadow-sm">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-lg font-extrabold uppercase text-brand tracking-wide text-center">DỰ ÁN ĐÃ LÀM</h2>
            </div>
            <div id="projectsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 5. BẢNG GIÁ THAM KHẢO -->
        <section id="bang-gia" class="bg-white rounded-xl border border-slate-200 p-3 sm:p-6 shadow-sm">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-lg font-extrabold uppercase text-brand tracking-wide text-center">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
            </div>
            <p class="text-center text-xs sm:text-sm text-slate-500 mb-4 max-w-2xl mx-auto">
                Báo giá trực tiếp tại xưởng Quảng cáo Phúc Khang Adv — khảo sát và lên bản vẽ phối cảnh hoàn toàn miễn phí tại Đà Nẵng.
            </p>
            <div class="overflow-x-auto rounded-lg border border-slate-200">
                <table class="w-full text-left border-collapse text-xs sm:text-sm">
                    <thead>
                        <tr class="bg-brand text-white">
                            <th class="py-2.5 px-3 font-semibold">Hạng mục thi công</th>
                            <th class="py-2.5 px-3 font-semibold">Quy cách vật liệu</th>
                            <th class="py-2.5 px-3 font-semibold whitespace-nowrap">Đơn giá tham khảo</th>
                            <th class="py-2.5 px-3 font-semibold text-center whitespace-nowrap">Liên hệ</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-200 bg-white">
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 font-semibold text-slate-800">Chữ nổi Mica / Viền Inox</td>
                            <td class="py-2.5 px-3 text-slate-600">Mica Đài Loan 2-3mm, hông Inox/Formex, có LED hoặc không LED</td>
                            <td class="py-2.5 px-3 font-bold text-brand whitespace-nowrap">850.000đ – 1.850.000đ / m²</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Chữ nổi Mica / Viền Inox')" class="inline-block px-2.5 py-1 rounded bg-brand-soft text-brand font-semibold hover:bg-brand hover:text-white transition text-xs">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 font-semibold text-slate-800">Chữ nổi Inox 304 / Tôn sơn</td>
                            <td class="py-2.5 px-3 text-slate-600">Inox 304 vàng gương / trắng xước, tôn mạ kẽm sơn tĩnh điện</td>
                            <td class="py-2.5 px-3 font-bold text-brand whitespace-nowrap">1.600.000đ – 3.500.000đ / m²</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Chữ nổi Inox 304 / Tôn sơn')" class="inline-block px-2.5 py-1 rounded bg-brand-soft text-brand font-semibold hover:bg-brand hover:text-white transition text-xs">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 font-semibold text-slate-800">Ốp mặt dựng Alu (Aluminium)</td>
                            <td class="py-2.5 px-3 text-slate-600">Khung sắt hộp mạ kẽm chống rỉ, tấm Alu Alcorest / Triều Chen</td>
                            <td class="py-2.5 px-3 font-bold text-brand whitespace-nowrap">520.000đ – 780.000đ / m²</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Ốp mặt dựng Alu')" class="inline-block px-2.5 py-1 rounded bg-brand-soft text-brand font-semibold hover:bg-brand hover:text-white transition text-xs">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 font-semibold text-slate-800">Hộp đèn Hiflex / Hút nổi / LED vẫy</td>
                            <td class="py-2.5 px-3 text-slate-600">Bạt Hiflex 3M, Mica hút nổi 40x60cm, nguồn LED chống nước IP68</td>
                            <td class="py-2.5 px-3 font-bold text-brand whitespace-nowrap">550.000đ – 1.450.000đ / cái</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('Hộp đèn / LED vẫy')" class="inline-block px-2.5 py-1 rounded bg-brand-soft text-brand font-semibold hover:bg-brand hover:text-white transition text-xs">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 font-semibold text-slate-800">Biển LED ma trận / Neon Sign</td>
                            <td class="py-2.5 px-3 text-slate-600">Module LED P10 / Full màu, dây LED Neon Silicon uốn theo thiết kế</td>
                            <td class="py-2.5 px-3 font-bold text-brand whitespace-nowrap">1.200.000đ – 4.500.000đ / m²</td>
                            <td class="py-2.5 px-3 text-center"><a href="#form-bao-gia" onclick="prefillQuote('LED ma trận / Neon Sign')" class="inline-block px-2.5 py-1 rounded bg-brand-soft text-brand font-semibold hover:bg-brand hover:text-white transition text-xs">Báo giá</a></td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- 6. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
        <section id="form-bao-gia" class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-lg font-extrabold uppercase text-brand tracking-wide text-center">YÊU CẦU TƯ VẤN &amp; BÁO GIÁ NHANH</h2>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                <!-- Cột thông tin cam kết -->
                <div class="lg:col-span-5 bg-gradient-to-br from-brand to-red-900 text-white rounded-xl p-5 flex flex-col justify-between space-y-4">
                    <div>
                        <h3 class="text-base sm:text-lg font-bold mb-2">Nhận báo giá gốc trực tiếp tại xưởng</h3>
                        <p class="text-xs sm:text-sm text-red-100 leading-relaxed">
                            Gửi yêu cầu kích thước hoặc mẫu bảng hiệu bạn mong muốn, đội ngũ kỹ thuật Quảng cáo Phúc Khang Adv sẽ liên hệ tư vấn vật liệu phù hợp ngân sách trong vòng 15 phút.
                        </p>
                    </div>
                    <ul class="space-y-2.5 text-xs sm:text-sm">
                        <li class="flex items-start gap-2.5"><i class="fa-solid fa-circle-check text-amber-300 mt-0.5"></i><span>Khảo sát đo đạc thực tế &amp; tư vấn tận nơi tại Đà Nẵng</span></li>
                        <li class="flex items-start gap-2.5"><i class="fa-solid fa-circle-check text-amber-300 mt-0.5"></i><span>Gia công máy CNC, Laser hiện đại — đường nét sắc sảo</span></li>
                        <li class="flex items-start gap-2.5"><i class="fa-solid fa-circle-check text-amber-300 mt-0.5"></i><span>Lắp đặt đúng tiến độ, bảo hành dài hạn 12 – 24 tháng</span></li>
                    </ul>
                    <div class="pt-3 border-t border-white/20 text-xs space-y-1">
                        <div><i class="fa-solid fa-phone text-amber-300 mr-1.5"></i> Hotline / Zalo: <strong class="text-sm">0931.961.899</strong></div>
                        <div><i class="fa-solid fa-location-dot text-amber-300 mr-1.5"></i> 113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</div>
                    </div>
                </div>

                <!-- Cột Form nhập liệu -->
                <div class="lg:col-span-7">
                    <form id="quoteForm" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <div>
                            <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                            <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                   class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand">
                        </div>
                        <div>
                            <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                            <input id="qPhone" type="tel" required placeholder="VD: 0931.961.899"
                                   class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand">
                        </div>
                        <div class="sm:col-span-2">
                            <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ quan tâm</label>
                            <select id="qService"
                                    class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand">
                                <option value="Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)">Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</option>
                                <option value="Bảng hiệu hộp đèn (Hiflex, Hút nổi, Siêu mỏng, LED vẫy)">Bảng hiệu hộp đèn (Hiflex, Hút nổi, Siêu mỏng, LED vẫy)</option>
                                <option value="Bảng hiệu đèn LED & Điện tử (LED ma trận, Neon Sign, Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử (LED ma trận, Neon Sign, Màn hình LED)</option>
                                <option value="Mặt dựng Alu & Trang trí nội ngoại thất (CNC, Tranh 3D)">Mặt dựng Alu &amp; Trang trí nội ngoại thất (CNC, Tranh 3D)</option>
                                <option value="Trọn gói bảng hiệu Spa / Cafe / Shop / Công ty">Trọn gói bảng hiệu Spa / Cafe / Shop / Công ty</option>
                            </select>
                        </div>
                        <div class="sm:col-span-2">
                            <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến / Ghi chú thêm</label>
                            <textarea id="qNote" rows="3" placeholder="VD: Mặt tiền ngang 4m cao 1.2m, cần lắp đặt tại Liên Chiểu, Đà Nẵng..."
                                      class="w-full px-3 py-2.5 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand"></textarea>
                        </div>
                        <div class="sm:col-span-2 flex flex-wrap items-center justify-between gap-3 pt-1">
                            <button type="submit"
                                    class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm shadow transition">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i> GỬI YÊU CẦU BÁO GIÁ
                            </button>
                            <span class="text-[11px] text-slate-500">Hoặc gọi trực tiếp: <a href="tel:0931961899" class="font-bold text-brand hover:underline">0931.961.899</a></span>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- 7. DANH MỤC CÁC BÀI VIẾT (TIN TỨC TRANG CHỦ) -->
        <section id="tin-tuc" class="bg-white rounded-xl border border-slate-200 p-3 sm:p-5 shadow-sm">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-lg font-extrabold uppercase text-brand tracking-wide text-center">TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
            </div>
            <div id="newsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 8. GIỚI THIỆU + FANPAGE FACEBOOK + GOOGLE MAP RA NGOÀI TRANG CHỦ -->
        <section id="gioi-thieu" class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-lg font-extrabold uppercase text-brand tracking-wide text-center">GIỚI THIỆU, FANPAGE &amp; BẢN ĐỒ CHỈ ĐƯỜNG</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Giới thiệu Quảng cáo Phúc Khang Adv -->
                <div class="lg:col-span-4 flex flex-col justify-between bg-slate-50 rounded-xl p-4 border border-slate-200">
                    <div>
                        <div class="flex items-center gap-2.5 mb-3">
                            <img src="https://lh3.googleusercontent.com/d/19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq=w300"
                                 alt="Logo Quảng cáo Phúc Khang Adv"
                                 onerror="handleImgError(this, '19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq', 'PHUC KHANG')"
                                 class="h-10 w-auto object-contain rounded">
                            <div>
                                <h3 class="text-sm font-extrabold text-brand uppercase">Quảng cáo Phúc Khang Adv</h3>
                                <p class="text-[11px] text-slate-500">Website: phuckhangadv.com</p>
                            </div>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-3">
                            <strong>Quảng cáo Phúc Khang Adv</strong> là đơn vị chuyên thiết kế, gia công và thi công trọn gói các loại bảng hiệu quảng cáo tại Đà Nẵng: chữ nổi Mica, Inox 304, Tôn sơn tĩnh điện, hộp đèn hút nổi, LED ma trận, đèn Neon Sign nghệ thuật, ốp mặt dựng Alu và vách ngăn CNC.
                        </p>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Với đội ngũ thợ lành nghề và xưởng sản xuất trực tiếp tại <strong>113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</strong>, chúng tôi cam kết mang lại sản phẩm chuẩn thẩm mỹ, bền đẹp và mức giá tối ưu nhất cho mọi cửa hàng, doanh nghiệp.
                        </p>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-200 space-y-1.5 text-xs text-slate-700">
                        <div><i class="fa-solid fa-location-dot text-brand w-4"></i> 113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</div>
                        <div><i class="fa-solid fa-phone text-brand w-4"></i> Hotline / Zalo: <a href="tel:0931961899" class="font-bold text-brand">0931.961.899</a></div>
                        <div><i class="fa-solid fa-globe text-brand w-4"></i> Website: <strong>phuckhangadv.com</strong></div>
                    </div>
                </div>

                <!-- Fanpage Facebook hiển thị ngay ngoài trang chủ -->
                <div class="lg:col-span-4 flex flex-col bg-slate-50 rounded-xl p-4 border border-slate-200">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-xs sm:text-sm font-bold text-slate-800 uppercase flex items-center gap-1.5">
                            <i class="fa-brands fa-facebook text-blue-600 text-base"></i> Fanpage Facebook
                        </h3>
                        <a href="https://www.facebook.com/haophongphotography/" target="_blank" rel="noopener noreferrer"
                           class="text-[11px] font-semibold text-blue-600 hover:underline">Mở trang <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i></a>
                    </div>

                    <!-- Nhúng Facebook Page Plugin trực tiếp -->
                    <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-white mb-3">
                        <iframe title="Fanpage Quảng cáo Phúc Khang Adv"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fhaophongphotography%2F&tabs=timeline&width=340&height=260&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[260px] border-0"
                                scrolling="no" frameborder="0" allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                        </iframe>
                    </div>

                    <!-- Thẻ truy cập nhanh Fanpage luôn hiển thị rõ ràng -->
                    <div class="flex items-center justify-between gap-2 bg-white p-2.5 rounded-lg border border-slate-200 mt-auto">
                        <div class="flex items-center gap-2 min-w-0">
                            <img src="https://lh3.googleusercontent.com/d/19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq=w160"
                                 alt="Fanpage Avatar"
                                 onerror="handleImgError(this, '19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq', 'FB')"
                                 class="w-9 h-9 rounded-full object-cover border border-slate-200 shrink-0">
                            <div class="min-w-0">
                                <div class="text-xs font-bold text-slate-800 truncate">Quảng cáo Phúc Khang Adv</div>
                                <div class="text-[11px] text-slate-500 truncate">facebook.com/haophongphotography</div>
                            </div>
                        </div>
                        <a href="https://www.facebook.com/haophongphotography/" target="_blank" rel="noopener noreferrer"
                           class="px-3 py-1.5 rounded-md bg-blue-600 hover:bg-blue-700 text-white text-[11px] font-semibold shrink-0 transition">
                            Theo dõi
                        </a>
                    </div>
                </div>

                <!-- Bản đồ Google Map hiển thị ngay ngoài trang chủ -->
                <div id="lien-he" class="lg:col-span-4 flex flex-col bg-slate-50 rounded-xl p-4 border border-slate-200">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-xs sm:text-sm font-bold text-slate-800 uppercase flex items-center gap-1.5">
                            <i class="fa-solid fa-map-location-dot text-brand text-base"></i> Bản đồ Google Maps
                        </h3>
                        <a href="https://www.google.com/maps/search/?api=1&query=113%2F1+Ho%C3%A0ng+V%C4%83n+Th%C3%A1i%2C+H%C3%B2a+Kh%C3%A1nh%2C+%C4%90%C3%A0+N%E1%BA%B5ng"
                           target="_blank" rel="noopener noreferrer"
                           class="text-[11px] font-semibold text-brand hover:underline">Chỉ đường <i class="fa-solid fa-diamond-turn-right"></i></a>
                    </div>

                    <div class="w-full h-[260px] rounded-lg overflow-hidden border border-slate-200 bg-white mb-3">
                        <iframe title="Bản đồ Quảng cáo Phúc Khang Adv - 113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng"
                                src="https://maps.google.com/maps?q=113%2F1%20Ho%C3%A0ng%20V%C4%83n%20Th%C3%A1i%2C%20H%C3%B2a%20Kh%C3%A1nh%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0" loading="lazy" referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>

                    <div class="flex items-center justify-between gap-2 bg-white p-2.5 rounded-lg border border-slate-200 mt-auto text-xs">
                        <div class="text-slate-700 leading-snug">
                            <strong>Địa chỉ xưởng:</strong> 113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=113%2F1+Ho%C3%A0ng+V%C4%83n+Th%C3%A1i%2C+H%C3%B2a+Kh%C3%A1nh%2C+%C4%90%C3%A0+N%E1%BA%B5ng"
                           target="_blank" rel="noopener noreferrer"
                           class="px-3 py-1.5 rounded-md bg-brand hover:bg-brand-dark text-white text-[11px] font-semibold shrink-0 transition">
                            Xem Map
                        </a>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer class="bg-slate-900 text-slate-300 mt-8 border-t-4 border-brand">
        <div class="site-container py-8">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">
                <div>
                    <div class="flex items-center gap-2 mb-3">
                        <img src="https://lh3.googleusercontent.com/d/19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq=w300"
                             alt="Logo Phúc Khang Adv"
                             onerror="handleImgError(this, '19b7dxcEr0GVoEMXN1BHKK3XE6wYZXBSq', 'PHUC KHANG')"
                             class="h-9 w-auto object-contain bg-white rounded p-0.5">
                        <span class="font-extrabold text-white text-sm uppercase">PHÚC KHANG ADV</span>
                    </div>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Chuyên thiết kế &amp; thi công bảng hiệu quảng cáo, chữ nổi Mica, Inox, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu chuyên nghiệp tại Đà Nẵng.
                    </p>
                </div>

                <div>
                    <h4 class="text-white font-bold uppercase text-xs mb-3 border-b border-slate-700 pb-1.5">Danh mục dịch vụ</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition">• Bảng hiệu chữ nổi</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-amber-400 transition">• Bảng hiệu hộp đèn</a></li>
                        <li><a href="#cat-den-led" class="hover:text-amber-400 transition">• Bảng hiệu đèn LED &amp; Điện tử</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition">• Mặt dựng Alu &amp; Nội ngoại thất</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition">• Bảng hiệu theo ngành nghề</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-white font-bold uppercase text-xs mb-3 border-b border-slate-700 pb-1.5">Thông tin hữu ích</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">• Giới thiệu Phúc Khang Adv</a></li>
                        <li><a href="#du-an-da-lam" class="hover:text-amber-400 transition">• Dự án đã thi công</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-400 transition">• Bảng giá tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-400 transition">• Tin tức &amp; Kinh nghiệm</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-400 transition">• Yêu cầu báo giá nhanh</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-white font-bold uppercase text-xs mb-3 border-b border-slate-700 pb-1.5">Liên hệ trực tiếp</h4>
                    <ul class="space-y-2 text-xs">
                        <li class="flex items-start gap-2"><i class="fa-solid fa-location-dot text-amber-400 mt-0.5"></i><span>113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</span></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-phone text-amber-400"></i><a href="tel:0931961899" class="font-bold text-white hover:text-amber-400">0931.961.899</a></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-globe text-amber-400"></i><span>phuckhangadv.com</span></li>
                        <li class="flex items-center gap-2"><i class="fa-brands fa-facebook text-amber-400"></i><a href="https://www.facebook.com/haophongphotography/" target="_blank" rel="noopener noreferrer" class="hover:text-amber-400">Fanpage Quảng cáo Phúc Khang Adv</a></li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="bg-slate-950 py-3 text-center text-[11px] text-slate-400 border-t border-slate-800">
            © 2026 Quảng cáo Phúc Khang Adv (phuckhangadv.com) — 113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng. Hotline: 0931.961.899.
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0931961899" target="_blank" rel="noopener noreferrer" aria-label="Nhắn tin Zalo 0931.961.899"
           class="group flex items-center gap-2 bg-blue-500 hover:bg-blue-600 text-white rounded-full shadow-lg px-3 py-2 sm:px-3.5 sm:py-2.5 transition">
            <span class="w-6 h-6 rounded-full bg-white text-blue-600 font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/haophongphotography/" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Phúc Khang Adv"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg px-3 py-2 sm:px-3.5 sm:py-2.5 transition">
            <i class="fa-brands fa-facebook-f w-6 h-6 rounded-full bg-white text-[#1877F2] text-xs flex items-center justify-center shrink-0"></i>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0931961899" aria-label="Gọi Hotline 0931.961.899"
           class="hotline-pulse flex items-center gap-2 bg-brand hover:bg-brand-dark text-white rounded-full shadow-xl px-3.5 py-2.5 transition">
            <i class="fa-solid fa-phone-volume w-6 h-6 rounded-full bg-amber-400 text-slate-950 text-xs flex items-center justify-center shrink-0"></i>
            <span class="text-xs font-extrabold tracking-wide pr-0.5">0931.961.899</span>
        </a>
    </div>

    <!-- ==================== GIỎ HÀNG DRAWER (CHUẨN FLATSOME) ==================== -->
    <div id="cartDrawerOverlay" class="hidden fixed inset-0 bg-slate-900/60 z-50 flex justify-end">
        <div class="w-full max-w-md bg-white h-full shadow-2xl flex flex-col">
            <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
                <div class="flex items-center gap-2 font-bold text-sm uppercase">
                    <i class="fa-solid fa-cart-shopping"></i>
                    <span>Giỏ hàng báo giá</span>
                </div>
                <button id="closeCartBtn" type="button" class="w-8 h-8 flex items-center justify-center rounded-md hover:bg-white/15">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>

            <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

            <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
                <div class="flex items-center justify-between text-sm font-bold">
                    <span class="text-slate-700">Tạm tính:</span>
                    <span id="cartTotalText" class="text-brand text-base">0₫</span>
                </div>
                <button id="checkoutCartBtn" type="button"
                        class="w-full py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm uppercase transition">
                    Gửi danh sách nhận báo giá chi tiết
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL CHI TIẾT SẢN PHẨM / BÀI VIẾT ==================== -->
    <div id="detailModalOverlay" class="hidden fixed inset-0 bg-slate-900/65 z-50 flex items-center justify-center p-3">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200 relative">
            <button id="closeDetailModalBtn" type="button" aria-label="Đóng"
                    class="sticky top-2 float-right mr-2 mt-2 w-8 h-8 rounded-full bg-slate-100 hover:bg-brand hover:text-white flex items-center justify-center transition z-10">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toastBox" class="hidden fixed top-20 left-1/2 -translate-x-1/2 z-50 bg-slate-900 text-white px-4 py-2.5 rounded-xl shadow-2xl text-xs sm:text-sm font-medium flex items-center gap-2 max-w-[92vw]">
        <i class="fa-solid fa-circle-check text-amber-400"></i>
        <span id="toastMessage"></span>
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm hỗ trợ tạo đường dẫn ảnh Google Drive ổn định nhất
         */
        function driveImg(id, size = 800) {
            return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
        }

        /**
         * Fallback ảnh tự động nếu Google Drive gặp giới hạn tải
         */
        function handleImgError(img, id, label) {
            const step = parseInt(img.dataset.errStep || '0', 10);
            if (step === 0) {
                img.dataset.errStep = '1';
                img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
            } else if (step === 1) {
                img.dataset.errStep = '2';
                img.src = `https://placehold.co/600x600/b91c1c/ffffff?text=${encodeURIComponent(label || 'Phuc Khang Adv')}`;
            }
        }

        /**
         * Định dạng tiền tệ chuẩn Việt Nam / Flatsome
         */
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        /**
         * Dữ liệu toàn bộ 5 danh mục dịch vụ & 18 sản phẩm thực tế theo đúng yêu cầu
         */
        const SERVICE_CATEGORIES = [
            {
                id: 'cat-chu-noi',
                title: 'Bảng hiệu chữ nổi',
                items: [
                    {
                        id: 'cn-1',
                        subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                        name: 'Chữ nổi mica vàng, viền inox vàng gương',
                        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                        oldPrice: 1450000,
                        salePrice: 1190000,
                        unit: 'm²',
                        desc: 'Mặt chữ sử dụng Mica Đài Loan cao cấp xuyên sáng đẹp, kết hợp viền Inox vàng gương 304 sang trọng, có thể gắn đèn LED hắt sáng mặt hoặc sáng chân cực nổi bật.'
                    },
                    {
                        id: 'cn-2',
                        subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                        name: 'Chữ nổi inox vàng đồng 304',
                        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                        oldPrice: 2800000,
                        salePrice: 2350000,
                        unit: 'm²',
                        desc: 'Gia công từ tấm Inox 304 chống gỉ sét tuyệt đối, bề mặt vàng đồng sáng bóng cao cấp, cắt Laser sắc nét, phù hợp mặt tiền công ty, showroom, khách sạn.'
                    },
                    {
                        id: 'cn-3',
                        subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                        name: 'Chữ Tôn Sơn Tĩnh Điện',
                        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                        oldPrice: 1750000,
                        salePrice: 1450000,
                        unit: 'm²',
                        desc: 'Chữ nổi Tôn mạ kẽm dày dặn sơn tĩnh điện chống thời tiết khắc nghiệt, chịu gió bão tốt, đặc biệt phù hợp làm bộ chữ khổ lớn trên mái nhà xưởng, tòa nhà.'
                    },
                    {
                        id: 'cn-4',
                        subCategory: 'Chữ nổi Alu',
                        name: 'Chữ nổi Alu',
                        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                        oldPrice: 1100000,
                        salePrice: 890000,
                        unit: 'm²',
                        desc: 'Chữ nổi Aluminium nhẹ, bền màu ngoài trời, màu sắc đa dạng (vàng gương, bạc xước, đỏ, đen...), chi phí tiết kiệm và thời gian thi công nhanh chóng.'
                    }
                ]
            },
            {
                id: 'cat-hop-den',
                title: 'Bảng hiệu hộp đèn',
                items: [
                    {
                        id: 'hd-1',
                        subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                        name: 'Hộp đèn in bạt Hiflex',
                        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                        oldPrice: 750000,
                        salePrice: 590000,
                        unit: 'm²',
                        desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex hoặc bạt 3M xuyên sáng in UV sắc nét, tích hợp đèn LED thanh siêu sáng tiết kiệm điện.'
                    },
                    {
                        id: 'hd-2',
                        subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                        oldPrice: 1150000,
                        salePrice: 890000,
                        unit: 'cái',
                        desc: 'Hộp đèn hút nổi 2 mặt bằng Mica Đài Loan viền nhôm định hình sơn tĩnh điện, in UV hoặc dán decal 2 mặt, ánh sáng LED đều đẹp thu hút khách đi đường.'
                    },
                    {
                        id: 'hd-3',
                        subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                        name: 'Hộp đèn siêu mỏng',
                        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                        oldPrice: 1350000,
                        salePrice: 1090000,
                        unit: 'cái',
                        desc: 'Tranh điện siêu mỏng nắp bật hoặc hít nam châm chỉ dày 1.5 – 2.5cm, dễ dàng thay đổi nội dung hình ảnh menu, poster cho quán trà sữa, spa, trung tâm thương mại.'
                    },
                    {
                        id: 'hd-4',
                        subCategory: 'Hộp đèn LED vẫy',
                        name: 'Hộp Đèn LED Vẫy',
                        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                        oldPrice: 1850000,
                        salePrice: 1490000,
                        unit: 'cái',
                        desc: 'Hộp đèn LED vẫy 2 mặt với bóng LED ruồi siêu sáng chống nước, lập trình hiệu ứng nhấp nháy bắt mắt giúp tăng khả năng nhận diện cửa hàng từ xa.'
                    }
                ]
            },
            {
                id: 'cat-den-led',
                title: 'Bảng hiệu đèn LED & Điện tử',
                items: [
                    {
                        id: 'led-1',
                        subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                        name: 'Biển LED ma trận',
                        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                        oldPrice: 3200000,
                        salePrice: 2650000,
                        unit: 'm²',
                        desc: 'Module LED P10 đơn sắc, 3 màu hoặc Full Color ngoài trời siêu sáng, thay đổi nội dung chữ chạy linh hoạt qua điện thoại/Wifi cực kỳ tiện lợi.'
                    },
                    {
                        id: 'led-2',
                        subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                        name: 'Thi công đèn Neon Sign LED',
                        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                        oldPrice: 1650000,
                        salePrice: 1290000,
                        unit: 'bộ',
                        desc: 'Dây LED Neon Silicon 12V uốn chữ nghệ thuật trên nền Mica trong suốt CNC, an toàn không nóng, không vỡ, tạo điểm nhấn check-in cực chất cho quán cafe, bar, shop.'
                    },
                    {
                        id: 'led-3',
                        subCategory: 'Màn hình LED quảng cáo',
                        name: 'Màn hình LED quảng cáo',
                        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                        oldPrice: 12500000,
                        salePrice: 10800000,
                        unit: 'm²',
                        desc: 'Cung cấp và lắp đặt màn hình LED P3, P4, P5 trong nhà và ngoài trời trình chiếu video sắc nét, độ sáng cao, hỗ trợ vận hành và bảo trì trọn gói tại Đà Nẵng.'
                    }
                ]
            },
            {
                id: 'cat-mat-dung',
                title: 'Mặt dựng & Trang trí nội ngoại thất',
                items: [
                    {
                        id: 'md-1',
                        subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                        name: 'Thi công tấm Alu',
                        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                        oldPrice: 680000,
                        salePrice: 550000,
                        unit: 'm²',
                        desc: 'Thi công ốp mặt dựng Aluminium ngoài trời và trong nhà chuẩn kỹ thuật phay rãnh gấp góc, khung sắt hộp mạ kẽm bền bỉ, tạo diện mạo mặt tiền hiện đại.'
                    },
                    {
                        id: 'md-2',
                        subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                        name: 'Vách ngăn CNC',
                        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                        oldPrice: 1250000,
                        salePrice: 980000,
                        unit: 'm²',
                        desc: 'Cắt khắc CNC hoa văn tinh xảo trên chất liệu gỗ MDF, nhựa PVC Foam, Mica, Alu làm vách ngăn phòng khách, văn phòng, spa và trang trí nội thất.'
                    },
                    {
                        id: 'md-3',
                        subCategory: 'Tranh dán tường, decal kính văn phòng',
                        name: 'Tranh Dán Tường 3D',
                        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                        oldPrice: 380000,
                        salePrice: 290000,
                        unit: 'm²',
                        desc: 'In tranh dán tường 3D vải lụa cao cấp và thi công decal mờ, decal cắt logo kính văn phòng sắc nét, chống ẩm mốc, thi công gọn gàng sạch sẽ.'
                    }
                ]
            },
            {
                id: 'cat-nganh-nghe',
                title: 'Dịch vụ theo ngành nghề',
                items: [
                    {
                        id: 'nn-1',
                        subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                        name: 'Bảng Quảng Cáo Spa',
                        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                        oldPrice: 4800000,
                        salePrice: 3950000,
                        unit: 'gói',
                        desc: 'Thiết kế bảng hiệu Spa, Thẩm mỹ viện tinh tế với chữ nổi Inox vàng gương, nền Alu hoặc thanh lam sóng sang trọng, ánh sáng dịu nhẹ đẳng cấp.'
                    },
                    {
                        id: 'nn-2',
                        subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                        name: 'Bảng hiệu Quán Cafe',
                        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                        oldPrice: 3900000,
                        salePrice: 3250000,
                        unit: 'gói',
                        desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng kết hợp chữ nổi sáng đèn, hộp đèn hút nổi và Neon Sign tạo không gian nổi bật ngày lẫn đêm.'
                    },
                    {
                        id: 'nn-3',
                        subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                        name: 'Bảng hiệu Shop thời trang',
                        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                        oldPrice: 4500000,
                        salePrice: 3750000,
                        unit: 'gói',
                        desc: 'Giải pháp mặt tiền shop thời trang, showroom chuyên nghiệp giúp tôn lên phong cách thương hiệu, thu hút khách hàng ghé thăm ngay từ ánh nhìn đầu tiên.'
                    },
                    {
                        id: 'nn-4',
                        subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                        name: 'Bảng hiệu Công ty',
                        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                        oldPrice: 2900000,
                        salePrice: 2450000,
                        unit: 'gói',
                        desc: 'Làm bảng hiệu mặt tiền công ty, biển tên công ty Inox ăn mòn, backdrop quầy lễ tân và bộ chữ nổi nhà xưởng chuẩn nhận diện doanh nghiệp.'
                    }
                ]
            }
        ];

        /**
         * Dữ liệu 4 dự án đã thực hiện
         */
        const PROJECTS = [
            {
                id: 'pr-1',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                desc: 'Thi công trọn gói mặt dựng Alu kết hợp chữ nổi Mica phát sáng rực rỡ và hệ thống đèn chiếu sáng mặt tiền cho Quán sữa chua cô Tây.'
            },
            {
                id: 'pr-2',
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                desc: 'Thiết kế và lắp đặt hệ thống bảng hiệu hộp đèn, LED vẫy chuẩn nhận diện thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc tại Đà Nẵng.'
            },
            {
                id: 'pr-3',
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                desc: 'Gia công vách ốp và bộ chữ nổi gắn LED hắt sáng chân cho Backdrop Quầy Lễ Tân văn phòng sang trọng, chuyên nghiệp.'
            },
            {
                id: 'pr-4',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                desc: 'Thi công bộ chữ nổi nghệ thuật uốn lượn tinh tế kết hợp ánh sáng LED nổi bật cho không gian thương hiệu.'
            }
        ];

        /**
         * Dữ liệu 4 bài viết tin tức trang chủ
         */
        const NEWS_POSTS = [
            {
                id: 'news-1',
                date: '20/12/2026',
                title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica hay Inox bền đẹp tại Đà Nẵng',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh độ bền, thẩm mỹ và chi phí giữa chữ nổi Mica viền Inox và chữ Inox 304 nguyên khối trong điều kiện khí hậu biển miền Trung.',
                content: 'Đà Nẵng có khí hậu ven biển nắng gió và độ ẩm cao, do đó việc chọn vật liệu làm bảng hiệu cực kỳ quan trọng. Chữ nổi Inox 304 vàng gương hoặc trắng xước có khả năng chống gỉ sét vượt trội lên đến 10 năm. Trong khi đó, chữ nổi mặt Mica Đài Loan kết hợp viền Inox lại mang đến hiệu ứng phát sáng ban đêm rực rỡ với mức chi phí hợp lý hơn. Tại Quảng cáo Phúc Khang Adv, chúng tôi tư vấn phối hợp vật liệu tối ưu nhất theo từng mặt bằng kinh doanh.'
            },
            {
                id: 'news-2',
                date: '15/12/2026',
                title: 'Xu hướng hộp đèn Mica hút nổi & LED vẫy thu hút khách cho quán Cafe, Spa',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Tại sao hầu hết quán Cafe, trà sữa và Spa hiện đại đều kết hợp thêm hộp đèn hút nổi treo vuông góc vỉa hè?',
                content: 'Người đi đường thường di chuyển nhanh và khó quan sát trực diện mặt tiền cửa hàng. Hộp đèn hút nổi Mica kích thước 40x60cm hoặc 60x60cm treo vuông góc giúp khách hàng nhìn thấy logo của bạn từ khoảng cách hàng chục mét theo cả hai chiều lưu thông. Kết hợp thêm đèn Neon Sign bên trong không gian sẽ tăng tỷ lệ khách ghé quán rõ rệt.'
            },
            {
                id: 'news-3',
                date: '10/12/2026',
                title: 'Quy trình thi công ốp mặt dựng Alu chuẩn kỹ thuật chống thấm dột',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Tìm hiểu kỹ thuật dựng khung sắt hộp mạ kẽm, phay rãnh gấp tấm Alu và đi keo silicone giúp mặt tiền phẳng đẹp lâu năm.',
                content: 'Một mặt dựng Alu đẹp không chỉ nằm ở màu sắc tấm Aluminium mà phụ thuộc rất lớn vào kết cấu khung xương sắt hộp mạ kẽm bên trong và kỹ thuật phay rãnh gấp góc. Quảng cáo Phúc Khang Adv sử dụng keo dán chuyên dụng kết hợp bắn silicone chống thấm kín các đường ron, đảm bảo bề mặt phẳng lì, không bong tróc trong mùa mưa bão Đà Nẵng.'
            },
            {
                id: 'news-4',
                date: '05/12/2026',
                title: 'Bảng giá làm bảng hiệu quảng cáo Hòa Khánh, Liên Chiểu mới nhất',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                excerpt: 'Tổng hợp mức giá tham khảo cho các hạng mục chữ nổi, hộp đèn, đèn LED ma trận và những yếu tố ảnh hưởng đến báo giá.',
                content: 'Chi phí làm bảng hiệu quảng cáo phụ thuộc vào kích thước thực tế, chất liệu sử dụng (Mica Đài Loan, Inox 304, Alu ngoài trời, loại nguồn LED), độ cao lắp đặt và mức độ chi tiết của logo. Khi đặt thi công trực tiếp tại xưởng Quảng cáo Phúc Khang Adv (113/1 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng), khách hàng tiết kiệm 15% - 25% chi phí trung gian cùng chế độ bảo hành nhanh chóng.'
            }
        ];

        // Gom toàn bộ sản phẩm thành mảng phẳng để tìm kiếm và giỏ hàng
        const ALL_PRODUCTS = SERVICE_CATEGORIES.flatMap(cat =>
            cat.items.map(item => ({ ...item, categoryTitle: cat.title }))
        );

        let cart = [];

        /**
         * Hiển thị thông báo Toast gọn đẹp (thay thế hoàn toàn alert)
         */
        let toastTimer = null;
        function showToast(message) {
            const box = document.getElementById('toastBox');
            const text = document.getElementById('toastMessage');
            text.textContent = message;
            box.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 3000);
        }

        /**
         * Render các khối Danh mục Dịch vụ / Loại bảng hiệu chuẩn Flatsome
         */
        function renderServiceSections() {
            const container = document.getElementById('serviceSectionsContainer');
            container.innerHTML = SERVICE_CATEGORIES.map(cat => {
                const cardsHtml = cat.items.map(item => {
                    const discountPct = Math.round(((item.oldPrice - item.salePrice) / item.oldPrice) * 100);
                    return `
                        <article class="product-card bg-white rounded-lg border border-slate-200 overflow-hidden flex flex-col hover:shadow-md transition">
                            <!-- Khung ảnh sản phẩm + Vòng tròn % giảm giá góc trái bên trên chuẩn Flatsome -->
                            <div class="relative w-full aspect-square bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductDetail('${item.id}')">
                                <img src="${driveImg(item.driveId, 700)}"
                                     alt="${item.name}"
                                     loading="lazy"
                                     onerror="handleImgError(this, '${item.driveId}', '${item.name}')"
                                     class="product-card-img w-full h-full object-cover">
                                <span class="absolute top-2 left-2 w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand text-white text-[10px] sm:text-[11px] font-extrabold flex items-center justify-center shadow">
                                    -${discountPct}%
                                </span>
                            </div>

                            <!-- Thông tin sản phẩm chuẩn Flatsome: chữ nhỏ gọn, hiển thị ĐẦY ĐỦ tên không bị cắt hay tràn -->
                            <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between text-center">
                                <div>
                                    <p class="text-[10px] text-slate-400 uppercase tracking-tight mb-1 leading-tight break-words">${item.subCategory}</p>
                                    <h3 onclick="openProductDetail('${item.id}')"
                                        class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug cursor-pointer break-words">
                                        ${item.name}
                                    </h3>
                                </div>

                                <div class="mt-2 pt-2 border-t border-slate-100">
                                    <div class="flex flex-wrap items-baseline justify-center gap-x-1.5 gap-y-0.5 mb-2">
                                        <span class="text-[10px] sm:text-[11px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                                        <span class="text-[12px] sm:text-[14px] font-extrabold text-brand">${formatVND(item.salePrice)}</span>
                                        <span class="text-[10px] text-slate-500">/${item.unit}</span>
                                    </div>
                                    <div class="flex items-center gap-1.5">
                                        <button type="button" onclick="addToCart('${item.id}')"
                                                class="flex-1 py-1.5 px-2 rounded-md bg-brand hover:bg-brand-dark text-white text-[11px] font-semibold transition">
                                            <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                        </button>
                                        <button type="button" onclick="openProductDetail('${item.id}')"
                                                class="py-1.5 px-2 rounded-md bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-semibold transition"
                                                aria-label="Xem chi tiết">
                                            <i class="fa-regular fa-eye"></i>
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </article>
                    `;
                }).join('');

                return `
                    <section id="${cat.id}" class="bg-white rounded-xl border border-slate-200 p-3 sm:p-5 shadow-sm">
                        <div class="flatsome-section-title">
                            <h2 class="text-sm sm:text-lg font-extrabold uppercase text-brand tracking-wide text-center">${cat.title}</h2>
                        </div>
                        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                            ${cardsHtml}
                        </div>
                    </section>
                `;
            }).join('');
        }

        /**
         * Render 4 Dự án đã làm
         */
        function renderProjects() {
            const grid = document.getElementById('projectsGrid');
            grid.innerHTML = PROJECTS.map(pr => `
                <article onclick="openProjectDetail('${pr.id}')"
                         class="product-card bg-white rounded-lg border border-slate-200 overflow-hidden flex flex-col cursor-pointer hover:shadow-md transition">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img src="${driveImg(pr.driveId, 700)}"
                             alt="${pr.name}"
                             loading="lazy"
                             onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')"
                             class="product-card-img w-full h-full object-cover">
                    </div>
                    <div class="p-2.5 sm:p-3 text-center flex-1 flex flex-col justify-center">
                        <p class="text-[10px] text-brand font-semibold uppercase leading-tight mb-1 break-words">${pr.category}</p>
                        <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 leading-snug break-words">${pr.name}</h3>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Render 4 bài viết Tin tức trang chủ
         */
        function renderNews() {
            const grid = document.getElementById('newsGrid');
            grid.innerHTML = NEWS_POSTS.map(post => `
                <article onclick="openNewsDetail('${post.id}')"
                         class="product-card bg-white rounded-lg border border-slate-200 overflow-hidden flex flex-col cursor-pointer hover:shadow-md transition">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img src="${driveImg(post.driveId, 600)}"
                             alt="${post.title}"
                             loading="lazy"
                             onerror="handleImgError(this, '${post.driveId}', 'Tin tuc')"
                             class="product-card-img w-full h-full object-cover">
                    </div>
                    <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="text-[10px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
                            <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 hover:text-brand leading-snug break-words mb-1.5">${post.title}</h3>
                            <p class="hidden sm:block text-[11px] text-slate-500 leading-relaxed">${post.excerpt}</p>
                        </div>
                        <span class="mt-2 inline-block text-[11px] font-semibold text-brand">Đọc tiếp →</span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Mở Modal Chi tiết sản phẩm
         */
        function openProductDetail(productId) {
            const item = ALL_PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            const discountPct = Math.round(((item.oldPrice - item.salePrice) / item.oldPrice) * 100);
            const content = document.getElementById('detailModalContent');
            content.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-square">
                        <img src="${driveImg(item.driveId, 900)}" alt="${item.name}"
                             onerror="handleImgError(this, '${item.driveId}', '${item.name}')"
                             class="w-full h-full object-cover">
                        <span class="absolute top-2.5 left-2.5 w-10 h-10 rounded-full bg-brand text-white text-xs font-extrabold flex items-center justify-center shadow">-${discountPct}%</span>
                    </div>
                    <div class="space-y-3">
                        <div class="text-[11px] font-semibold uppercase text-brand">${item.categoryTitle} • ${item.subCategory}</div>
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-900 leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                            <span class="text-xl font-extrabold text-brand">${formatVND(item.salePrice)}</span>
                            <span class="text-xs text-slate-500">/ ${item.unit}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
                        <div class="bg-slate-50 rounded-lg p-3 border border-slate-200 text-xs space-y-1 text-slate-600">
                            <div><i class="fa-solid fa-check text-brand mr-1.5"></i>Khảo sát &amp; thiết kế demo miễn phí tại Đà Nẵng</div>
                            <div><i class="fa-solid fa-check text-brand mr-1.5"></i>Thi công trọn gói, bảo hành dài hạn</div>
                            <div><i class="fa-solid fa-phone text-brand mr-1.5"></i>Hotline/Zalo: <strong class="text-slate-900">0931.961.899</strong></div>
                        </div>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                                    class="flex-1 py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ hàng
                            </button>
                            <a href="#form-bao-gia" onclick="prefillQuote('${item.name.replace(/'/g, "\\'")}'); closeDetailModal();"
                               class="py-2.5 px-4 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-xs sm:text-sm transition">
                                Báo giá ngay
                            </a>
                        </div>
                    </div>
                </div>
            `;
            document.getElementById('detailModalOverlay').classList.remove('hidden');
        }

        /**
         * Mở Modal Chi tiết dự án
         */
        function openProjectDetail(projectId) {
            const pr = PROJECTS.find(p => p.id === projectId);
            if (!pr) return;
            document.getElementById('detailModalContent').innerHTML = `
                <div class="space-y-4">
                    <div class="rounded-lg overflow-hidden border border-slate-200 bg-slate-100 max-h-[380px]">
                        <img src="${driveImg(pr.driveId, 1000)}" alt="${pr.name}"
                             onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')"
                             class="w-full h-full object-cover">
                    </div>
                    <div>
                        <div class="text-xs font-bold uppercase text-brand mb-1">${pr.category}</div>
                        <h3 class="text-lg font-extrabold text-slate-900 mb-2">${pr.name}</h3>
                        <p class="text-sm text-slate-600 leading-relaxed mb-4">${pr.desc}</p>
                        <a href="#form-bao-gia" onclick="prefillQuote('Làm mẫu giống dự án: ${pr.name.replace(/'/g, "\\'")}'); closeDetailModal();"
                           class="inline-flex items-center px-5 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
                            Nhận báo giá mẫu tương tự
                        </a>
                    </div>
                </div>
            `;
            document.getElementById('detailModalOverlay').classList.remove('hidden');
        }

        /**
         * Mở Modal đọc bài viết Tin tức
         */
        function openNewsDetail(newsId) {
            const post = NEWS_POSTS.find(n => n.id === newsId);
            if (!post) return;
            document.getElementById('detailModalContent').innerHTML = `
                <div class="space-y-3.5">
                    <div class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Quảng cáo Phúc Khang Adv</div>
                    <h3 class="text-lg font-extrabold text-slate-900 leading-snug">${post.title}</h3>
                    <div class="rounded-lg overflow-hidden border border-slate-200 max-h-[320px]">
                        <img src="${driveImg(post.driveId, 900)}" alt="${post.title}"
                             onerror="handleImgError(this, '${post.driveId}', 'Tin tuc')"
                             class="w-full h-full object-cover">
                    </div>
                    <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    <div class="pt-3 border-t border-slate-200 flex items-center justify-between flex-wrap gap-2">
                        <span class="text-xs text-slate-500">Cần tư vấn miễn phí? Gọi <strong>0931.961.899</strong></span>
                        <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold hover:bg-brand-dark transition">Đăng ký báo giá</a>
                    </div>
                </div>
            `;
            document.getElementById('detailModalOverlay').classList.remove('hidden');
        }

        function closeDetailModal() {
            document.getElementById('detailModalOverlay').classList.add('hidden');
        }

        /**
         * Chức năng Giỏ hàng
         */
        function addToCart(productId) {
            const product = ALL_PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(c => c.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) cart.splice(idx, 1);
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalText');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalMoney = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 text-slate-400 space-y-2">
                        <i class="fa-solid fa-cart-shopping text-3xl"></i>
                        <p class="text-sm">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${driveImg(item.driveId, 200)}" alt="${item.name}"
                         onerror="handleImgError(this, '${item.driveId}', 'SP')"
                         class="w-14 h-14 rounded-md object-cover border border-slate-100 shrink-0">
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-bold text-slate-800 leading-snug break-words">${item.name}</h4>
                        <div class="text-xs font-extrabold text-brand mt-0.5">${formatVND(item.salePrice)} / ${item.unit}</div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">+</button>
                        </div>
                    </div>
                    <button type="button" onclick="changeCartQty('${item.id}', -999)" class="text-slate-400 hover:text-brand p-1" aria-label="Xóa">
                        <i class="fa-solid fa-trash-can text-xs"></i>
                    </button>
                </div>
            `).join('');
        }

        /**
         * Điền nhanh thông tin vào Form báo giá trang chủ
         */
        function prefillQuote(text) {
            const noteEl = document.getElementById('qNote');
            noteEl.value = `Tôi muốn nhận báo giá cho: ${text}`;
            noteEl.focus();
        }

        /**
         * Slider 2 Banner tự trượt mỗi 3 giây (3000ms)
         */
        let currentSlide = 0;
        const totalSlides = 2;
        let slideInterval = null;

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroTrack');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            const dots = document.querySelectorAll('.hero-dot');
            dots.forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('bg-white/60', 'w-2', 'sm:w-2.5');
                    dot.classList.add('bg-amber-400', 'w-5', 'sm:w-7');
                } else {
                    dot.classList.remove('bg-amber-400', 'w-5', 'sm:w-7');
                    dot.classList.add('bg-white/60', 'w-2', 'sm:w-2.5');
                }
            });
        }

        function startAutoSlide() {
            clearInterval(slideInterval);
            slideInterval = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000);
        }

        /**
         * Bật/tắt menu con trên điện thoại
         */
        function toggleMobileSub(id, btn) {
            const el = document.getElementById(id);
            el.classList.toggle('hidden');
            const icon = btn.querySelector('i');
            if (icon) icon.classList.toggle('rotate-180');
        }

        /**
         * Khởi tạo toàn bộ sự kiện khi trang tải xong
         */
        window.addEventListener('DOMContentLoaded', () => {
            renderServiceSections();
            renderProjects();
            renderNews();
            updateCartUI();
            startAutoSlide();

            // Nút điều hướng Banner
            document.getElementById('prevSlideBtn').addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startAutoSlide();
            });
            document.getElementById('nextSlideBtn').addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startAutoSlide();
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
            let touchStartX = 0;
            const sliderEl = document.querySelector('.hero-slider-box');
            sliderEl.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', e => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                    startAutoSlide();
                }
            }, { passive: true });

            // Đóng/mở Menu Mobile
            const mobileOverlay = document.getElementById('mobileMenuOverlay');
            document.getElementById('mobileMenuBtn').addEventListener('click', () => mobileOverlay.classList.remove('hidden'));
            document.getElementById('closeMobileMenuBtn').addEventListener('click', () => mobileOverlay.classList.add('hidden'));
            mobileOverlay.addEventListener('click', e => {
                if (e.target === mobileOverlay) mobileOverlay.classList.add('hidden');
            });
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', () => mobileOverlay.classList.add('hidden'));
            });

            // Đóng/mở Giỏ hàng
            const cartOverlay = document.getElementById('cartDrawerOverlay');
            document.getElementById('openCartBtn').addEventListener('click', () => cartOverlay.classList.remove('hidden'));
            document.getElementById('closeCartBtn').addEventListener('click', () => cartOverlay.classList.add('hidden'));
            cartOverlay.addEventListener('click', e => {
                if (e.target === cartOverlay) cartOverlay.classList.add('hidden');
            });

            // Chuyển danh sách giỏ hàng sang Form báo giá
            document.getElementById('checkoutCartBtn').addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi yêu cầu.');
                    return;
                }
                const summary = cart.map(c => `${c.name} (SL: ${c.qty})`).join(', ');
                cartOverlay.classList.add('hidden');
                prefillQuote(summary);
                document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
                showToast('Đã điền danh sách giỏ hàng vào mục báo giá!');
            });

            // Đóng Modal chi tiết
            const detailOverlay = document.getElementById('detailModalOverlay');
            document.getElementById('closeDetailModalBtn').addEventListener('click', closeDetailModal);
            detailOverlay.addEventListener('click', e => {
                if (e.target === detailOverlay) closeDetailModal();
            });

            // Tìm kiếm sản phẩm trực tiếp trên Header
            const searchInput = document.getElementById('searchInput');
            const searchDropdown = document.getElementById('searchDropdown');

            function performSearch(keyword) {
                const q = keyword.trim().toLowerCase();
                if (!q) {
                    searchDropdown.classList.add('hidden');
                    return;
                }
                const matches = ALL_PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(q) ||
                    p.subCategory.toLowerCase().includes(q) ||
                    p.categoryTitle.toLowerCase().includes(q)
                );

                if (matches.length === 0) {
                    searchDropdown.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy sản phẩm phù hợp với "${keyword}".</div>`;
                } else {
                    searchDropdown.innerHTML = matches.slice(0, 8).map(item => `
                        <div onclick="openProductDetail('${item.id}'); document.getElementById('searchDropdown').classList.add('hidden');"
                             class="flex items-center gap-2.5 p-2.5 hover:bg-brand-soft cursor-pointer border-b border-slate-100 last:border-0">
                            <img src="${driveImg(item.driveId, 160)}" alt="${item.name}"
                                 onerror="handleImgError(this, '${item.driveId}', 'SP')"
                                 class="w-10 h-10 rounded object-cover shrink-0">
                            <div class="min-w-0 flex-1">
                                <div class="text-xs font-semibold text-slate-800 leading-snug">${item.name}</div>
                                <div class="text-[11px] font-bold text-brand">${formatVND(item.salePrice)} / ${item.unit}</div>
                            </div>
                        </div>
                    `).join('');
                }
                searchDropdown.classList.remove('hidden');
            }

            searchInput.addEventListener('input', e => performSearch(e.target.value));
            document.getElementById('headerSearchForm').addEventListener('submit', e => {
                e.preventDefault();
                performSearch(searchInput.value);
            });
            document.addEventListener('click', e => {
                if (!e.target.closest('#headerSearchForm') && !e.target.closest('#searchDropdown')) {
                    searchDropdown.classList.add('hidden');
                }
            });

            // Xử lý gửi Form yêu cầu & báo giá
            document.getElementById('quoteForm').addEventListener('submit', e => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                if (!name || !phone) {
                    showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
                    return;
                }
                showToast(`Cảm ơn ${name}! Phúc Khang Adv sẽ gọi báo giá qua số ${phone} ngay.`);
                e.target.reset();
            });
        });
    </script>
</body>
</html>
