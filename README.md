<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Cho Thuê Xe Du Lịch Đà Nẵng - chothuexedulich.com | Hotline 0905.420.421</title>
    <meta name="description" content="chothuexedulich.com - Dịch vụ cho thuê xe du lịch Đà Nẵng tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay, đi Hội An, Bà Nà Hills, Huế. Hotline: 0905.420.421.">

    <!-- Ảnh thumbnail (Open Graph / Social Share) sử dụng logo trang web -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="chothuexedulich.com">
    <meta property="og:title" content="Cho Thuê Xe Du Lịch Đà Nẵng - chothuexedulich.com">
    <meta property="og:description" content="Thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ, Limousine & tuyến điểm miền Trung giá tốt. Gọi ngay 0905.420.421.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw=w1200">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw=w1200">
    <meta property="og:image:alt" content="Logo chothuexedulich.com - Cho thuê xe du lịch Đà Nẵng">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Cho Thuê Xe Du Lịch Đà Nẵng - chothuexedulich.com">
    <meta name="twitter:description" content="Dịch vụ cho thuê xe tự lái, xe có tài xế, đưa đón sân bay Đà Nẵng uy tín. Hotline 0905.420.421.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw=w256">

    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc chuẩn thương hiệu (tự động đồng bộ theo màu logo) -->
    <style>
        :root {
            --brand-primary: #0b4f8a;
            --brand-dark: #073763;
            --brand-light: #e8f2fb;
            --brand-accent: #e06d1b;
            --badge-sale: #d26e4b;
        }

        * {
            box-sizing: border-box;
        }

        html, body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            background-color: #f8fafc;
            color: #1e293b;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình, không tràn viền */
        .site-wrap {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .site-wrap {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Màu chủ đạo theo biến thương hiệu */
        .bg-brand { background-color: var(--brand-primary); }
        .bg-brand-dark { background-color: var(--brand-dark); }
        .bg-brand-light { background-color: var(--brand-light); }
        .bg-accent { background-color: var(--brand-accent); }
        .text-brand { color: var(--brand-primary); }
        .text-accent { color: var(--brand-accent); }
        .border-brand { border-color: var(--brand-primary); }

        /* Banner chuẩn tỷ lệ: 300x250 trên điện thoại, 1920x1000 trên máy tính */
        .hero-slider-viewport {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: var(--brand-dark);
        }

        @media (min-width: 768px) {
            .hero-slider-viewport {
                aspect-ratio: 1920 / 1000;
            }
        }

        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hero-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        /* Dropdown menu chuẩn Flatsome trên máy tính */
        .nav-item-has-children {
            position: relative;
        }

        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }

        .nav-item-has-children:hover .nav-dropdown,
        .nav-item-has-children:focus-within .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Tiêu đề danh mục chuẩn Flatsome UX Builder */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 8px;
            margin-bottom: 16px;
        }

        .flatsome-section-title h2 {
            position: relative;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--brand-primary);
            margin: 0;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid var(--brand-primary);
        }

        /* Thẻ sản phẩm chuẩn Flatsome */
        .flatsome-card {
            background: #ffffff;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }

        .flatsome-card:hover {
            box-shadow: 0 10px 24px -6px rgba(11, 79, 138, 0.16);
            transform: translateY(-2px);
        }

        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: var(--badge-sale);
            color: #ffffff;
            font-weight: 700;
            font-size: 11px;
            line-height: 1;
            width: 36px;
            height: 36px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.22);
        }

        /* Hiệu ứng nhịp nút liên hệ nổi */
        @keyframes softPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.06); }
        }

        .contact-pulse {
            animation: softPulse 2.2s infinite ease-in-out;
        }
    </style>
</head>
<body id="trang-chu" class="antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG: TRÊN LOGO + TÌM KIẾM + GIỎ HÀNG; DƯỚI DANH MỤC) ==================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- Hàng trên: Logo (nhỏ gọn) + Ô tìm kiếm + Giỏ hàng (không đặt nút gọi ngay để tránh tràn viền) -->
        <div class="site-wrap py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-6">
                <!-- Nút mở menu điện thoại -->
                <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo trang web chỉnh gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img id="site-logo"
                         src="https://lh3.googleusercontent.com/d/1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw=w400"
                         data-drive-id="1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw"
                         alt="chothuexedulich.com Logo"
                         crossorigin="anonymous"
                         class="h-8 sm:h-9 md:h-10 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
                         onerror="handleDriveImageError(this, 'CHOTHUEXEDULICH')">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs md:text-sm font-extrabold text-brand tracking-tight">chothuexedulich.com</span>
                        <span class="text-[10px] text-slate-500 font-medium">Xe Du Lịch Đà Nẵng</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm -->
                <form id="header-search-form" class="flex-1 max-w-xl mx-1 md:mx-4">
                    <div class="relative flex items-center w-full">
                        <input id="header-search-input"
                               type="text"
                               placeholder="Tìm xe Vios, Cerato, VinFast, 16 chỗ..."
                               class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand text-white flex items-center justify-center hover:opacity-90 transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng / Xe đã chọn -->
                <button id="cart-open-btn" type="button" class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full bg-brand-light text-brand hover:bg-brand hover:text-white transition shrink-0 font-semibold text-xs sm:text-sm">
                    <i class="fa-solid fa-cart-shopping text-sm"></i>
                    <span class="hidden md:inline whitespace-nowrap">Giỏ xe</span>
                    <span id="cart-count-badge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold rounded-full bg-accent text-white">0</span>
                </button>
            </div>
        </div>

        <!-- Hàng dưới: Thanh Danh Mục trên Máy Tính (chữ nhỏ gọn, viết liền trên 1 hàng, tuyệt đối không xuống dòng tên danh mục) -->
        <nav class="hidden lg:block bg-brand text-white border-t border-white/10 w-full" aria-label="Danh mục chính">
            <div class="site-wrap">
                <ul class="flex flex-wrap items-center justify-center gap-x-3 xl:gap-x-6 py-0.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">Trang chủ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="block py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">Giới thiệu</a>
                    </li>

                    <!-- Dropdown: Thuê xe tự lái -->
                    <li class="nav-item-has-children shrink-0">
                        <a href="#thue-xe-tu-lai" class="flex items-center gap-1 py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>Thuê xe tự lái</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown absolute left-0 top-full w-64 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#xe-4-cho-tu-lai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe 4 chỗ tự lái</a></li>
                            <li><a href="#xe-5-cho-tu-lai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe 5 chỗ tự lái</a></li>
                            <li><a href="#xe-7-cho-tu-lai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe 7 chỗ tự lái</a></li>
                            <li><a href="#xe-dien-vinfast" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a></li>
                            <li><a href="#xe-so-san-tu-dong" onclick="filterTransmission('all')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe số sàn / Số tự động</a></li>
                        </ul>
                    </li>

                    <!-- Dropdown: Thuê xe có tài xế -->
                    <li class="nav-item-has-children shrink-0">
                        <a href="#thue-xe-co-tai" class="flex items-center gap-1 py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>Thuê xe có tài xế</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown absolute left-0 top-full w-60 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe 4 chỗ có tài</a></li>
                            <li><a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe 7 chỗ có tài</a></li>
                            <li><a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe 16 chỗ</a></li>
                            <li><a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe 29 chỗ</a></li>
                            <li><a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe Limousine cao cấp</a></li>
                        </ul>
                    </li>

                    <!-- Dropdown: Dịch vụ & Tuyến điểm -->
                    <li class="nav-item-has-children shrink-0">
                        <a href="#dich-vu-tuyen-diem" class="flex items-center gap-1 py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>Dịch vụ &amp; Tuyến điểm</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown absolute left-0 top-full w-72 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Đưa đón sân bay Đà Nẵng</a></li>
                            <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
                            <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
                            <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe đi Huế – Lăng Cô</a></li>
                            <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe cưới hỏi / Sự kiện</a></li>
                            <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Thuê xe theo tháng</a></li>
                        </ul>
                    </li>

                    <li class="shrink-0">
                        <a href="#bang-gia" class="block py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">Bảng giá</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">Tin tức</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block py-2.5 px-1.5 whitespace-nowrap hover:text-amber-300 transition">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh trượt nhanh danh mục trên điện thoại (nhỏ gọn, đẹp mắt, dễ chạm) -->
        <div class="lg:hidden bg-brand text-white border-t border-white/10 w-full overflow-x-auto">
            <div class="flex items-center gap-1 px-2 py-1.5 text-[11px] font-semibold uppercase whitespace-nowrap">
                <a href="#trang-chu" class="px-2.5 py-1 rounded-full bg-white/15 shrink-0">Trang chủ</a>
                <a href="#thue-xe-tu-lai" class="px-2.5 py-1 rounded-full hover:bg-white/15 shrink-0">Xe tự lái</a>
                <a href="#xe-dien-vinfast" class="px-2.5 py-1 rounded-full hover:bg-white/15 shrink-0">Xe điện VinFast</a>
                <a href="#thue-xe-co-tai" class="px-2.5 py-1 rounded-full hover:bg-white/15 shrink-0">Xe có tài</a>
                <a href="#dich-vu-tuyen-diem" class="px-2.5 py-1 rounded-full hover:bg-white/15 shrink-0">Tuyến điểm</a>
                <a href="#bang-gia" class="px-2.5 py-1 rounded-full hover:bg-white/15 shrink-0">Bảng giá</a>
                <a href="#tin-tuc" class="px-2.5 py-1 rounded-full hover:bg-white/15 shrink-0">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 rounded-full hover:bg-white/15 shrink-0">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== DRAWER MENU ĐIỆN THOẠI ==================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
            <span class="font-bold text-sm tracking-tight">DANH MỤC XE DU LỊCH</span>
            <button id="mobile-menu-close" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Trang chủ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Giới thiệu</a>

            <!-- Accordion Thuê xe tự lái -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-tu-lai')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
                    <span>Thuê xe tự lái</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
                </button>
                <div id="sub-tu-lai" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1 text-xs text-slate-700">
                    <a href="#xe-4-cho-tu-lai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe 4 chỗ tự lái</a>
                    <a href="#xe-5-cho-tu-lai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe 5 chỗ tự lái</a>
                    <a href="#xe-7-cho-tu-lai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe 7 chỗ tự lái</a>
                    <a href="#xe-dien-vinfast" onclick="closeMobileMenu()" class="block py-2">• Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
                    <a href="#xe-so-san-tu-dong" onclick="closeMobileMenu()" class="block py-2">• Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Accordion Thuê xe có tài xế -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-co-tai')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
                    <span>Thuê xe có tài xế</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
                </button>
                <div id="sub-co-tai" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1 text-xs text-slate-700">
                    <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe 4 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe 7 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe 16 chỗ</a>
                    <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe 29 chỗ</a>
                    <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2">• Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Accordion Dịch vụ & Tuyến điểm -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-dich-vu')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
                    <span>Dịch vụ &amp; Tuyến điểm</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
                </button>
                <div id="sub-dich-vu" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1 text-xs text-slate-700">
                    <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2">• Đưa đón sân bay Đà Nẵng</a>
                    <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2">• Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2">• Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2">• Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2">• Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Bảng giá</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Liên hệ</a>
        </div>
        <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand">chothuexedulich.com</p>
            <p><i class="fa-solid fa-location-dot mr-1.5 text-accent"></i>Đà Nẵng, Việt Nam</p>
            <p><i class="fa-solid fa-phone mr-1.5 text-accent"></i>Hotline: 0905.420.421</p>
        </div>
    </aside>

    <!-- ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY (1920x1000 DESKTOP / 300x250 MOBILE) ==================== -->
    <section class="w-full bg-slate-900 overflow-hidden">
        <div class="site-wrap py-2 md:py-3">
            <div id="hero-slider" class="hero-slider-viewport rounded-xl shadow-md">
                <div id="hero-slides-track" class="hero-slides-track">
                    <!-- BANNER 1: Thuê xe tự lái & Xe điện VinFast Đà Nẵng -->
                    <div class="hero-slide">
                        <!-- Ảnh nền xe thực tế nằm gọn bên trong banner -->
                        <img src="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1600"
                             data-drive-id="1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
                             alt="Cho thuê xe tự lái Đà Nẵng đời mới"
                             class="absolute inset-0 w-full h-full object-cover object-center"
                             onerror="handleDriveImageError(this, 'THUE XE DA NANG')">
                        <!-- Lớp phủ giúp chữ cực kỳ nổi bật -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#072647]/92 via-[#0b4f8a]/75 to-[#072647]/45"></div>

                        <!-- Nội dung nằm trọn trong vùng an toàn, cách xa viền banner trên cả điện thoại và máy tính -->
                        <div class="relative z-10 w-full h-full flex items-center px-9 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28 md:py-16">
                            <div class="max-w-2xl text-white space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-widest text-amber-300 drop-shadow">
                                    CHOTHUEXEDULICH.COM • ĐÀ NẴNG
                                </p>
                                <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                                    CHO THUÊ XE DU LỊCH &amp; TỰ LÁI ĐÀ NẴNG ĐỜI MỚI
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-snug max-w-xl drop-shadow">
                                    Đa dạng xe 4 – 5 – 7 chỗ, xe điện VinFast VF5, VF6, VF7. Giao xe tận nơi sân bay, thủ tục nhanh gọn.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1">
                                    <a href="#bao-gia-nhanh" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-accent hover:bg-amber-600 text-white font-bold text-[11px] sm:text-sm md:text-base shadow-lg transition">
                                        <span>Nhận báo giá ngay</span>
                                        <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                    </a>
                                    <a href="tel:0905420421" class="inline-flex items-center gap-1.5 px-3 py-1.5 sm:px-4 sm:py-2.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-bold text-[11px] sm:text-sm md:text-base backdrop-blur-sm transition">
                                        <i class="fa-solid fa-phone text-[10px] sm:text-xs"></i>
                                        <span>0905.420.421</span>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2: Xe có tài xế 4-29 chỗ, Limousine & Tuyến điểm Miền Trung -->
                    <div class="hero-slide">
                        <img src="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG=w1600"
                             data-drive-id="1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
                             alt="Thuê xe có tài xế Limousine Đà Nẵng Hội An Bà Nà Huế"
                             class="absolute inset-0 w-full h-full object-cover object-center"
                             onerror="handleDriveImageError(this, 'XE DU LICH MIEN TRUNG')">
                        <div class="absolute inset-0 bg-gradient-to-r from-[#072647]/92 via-[#073763]/78 to-[#072647]/45"></div>

                        <div class="relative z-10 w-full h-full flex items-center px-9 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28 md:py-16">
                            <div class="max-w-2xl text-white space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-widest text-amber-300 drop-shadow">
                                    XE CÓ TÀI XẾ 4 – 29 CHỖ &amp; LIMOUSINE
                                </p>
                                <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                                    ĐƯA ĐÓN SÂN BAY • HỘI AN • BÀ NÀ • HUẾ TRỌN GÓI
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-snug max-w-xl drop-shadow">
                                    Tài xế bản địa tận tâm, xe sạch sẽ máy lạnh mát sâu, giá minh bạch không phát sinh chi phí.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1">
                                    <a href="#dich-vu-tuyen-diem" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-accent hover:bg-amber-600 text-white font-bold text-[11px] sm:text-sm md:text-base shadow-lg transition">
                                        <span>Xem tuyến điểm</span>
                                        <i class="fa-solid fa-route text-[10px] sm:text-xs"></i>
                                    </a>
                                    <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3 py-1.5 sm:px-4 sm:py-2.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-bold text-[11px] sm:text-sm md:text-base backdrop-blur-sm transition">
                                        <span>Xem bảng giá</span>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng banner -->
                <button id="banner-prev" type="button" aria-label="Banner trước" class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                </button>
                <button id="banner-next" type="button" aria-label="Banner sau" class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                </button>

                <!-- Chấm chỉ báo slide -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" class="banner-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-white transition-all" aria-label="Slide 1"></button>
                    <button type="button" onclick="goToSlide(1)" class="banner-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/50 transition-all" aria-label="Slide 2"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) ==================== -->
    <section id="search-results-section" class="hidden site-wrap py-6">
        <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base md:text-lg">Kết quả tìm kiếm: <span id="search-keyword-label" class="text-accent"></span></h2>
            <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-slate-500 hover:text-brand">Xóa tìm kiếm ×</button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ (CẤU TRÚC ĐƠN GIẢN CHUẨN UX BUILDER FLATSOME) ==================== -->
    <main class="site-wrap py-5 md:py-8 space-y-10 md:space-y-12">

        <!-- 1. THUÊ XE TỰ LÁI -->
        <div id="thue-xe-tu-lai" class="space-y-8">
            <!-- 1A. Thuê xe 4 chỗ tự lái -->
            <section id="xe-4-cho-tu-lai">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Thuê xe 4 chỗ tự lái</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe ngay ›</a>
                </div>
                <div id="grid-tu-lai-4" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 1B. Thuê xe 5 chỗ tự lái -->
            <section id="xe-5-cho-tu-lai">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Thuê xe 5 chỗ tự lái</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe ngay ›</a>
                </div>
                <div id="grid-tu-lai-5" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 1C. Thuê xe 7 chỗ tự lái -->
            <section id="xe-7-cho-tu-lai">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Thuê xe 7 chỗ tự lái</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe ngay ›</a>
                </div>
                <div id="grid-tu-lai-7" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 1D. Thuê xe điện (VinFast VF5, VF6, VF7, VF8...) -->
            <section id="xe-dien-vinfast">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe ngay ›</a>
                </div>
                <div id="grid-xe-dien" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 1E. Bộ lọc nhanh Thuê xe số sàn / Số tự động -->
            <section id="xe-so-san-tu-dong" class="bg-white border border-slate-200 rounded-xl p-4 md:p-5">
                <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-4">
                    <div>
                        <h3 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand">Thuê xe số sàn / Số tự động</h3>
                        <p class="text-xs text-slate-500 mt-0.5">Chọn nhanh loại hộp số phù hợp nhu cầu di chuyển tại Đà Nẵng</p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" onclick="filterTransmission('all')" data-trans-btn="all" class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand text-white transition">Tất cả</button>
                        <button type="button" onclick="filterTransmission('AT')" data-trans-btn="AT" class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">Số tự động (AT)</button>
                        <button type="button" onclick="filterTransmission('MT')" data-trans-btn="MT" class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">Số sàn (MT)</button>
                        <button type="button" onclick="filterTransmission('EV')" data-trans-btn="EV" class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">Xe điện (EV)</button>
                    </div>
                </div>
                <div id="grid-transmission" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>
        </div>

        <!-- 2. THUÊ XE CÓ TÀI XẾ -->
        <section id="thue-xe-co-tai">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Thuê xe có tài xế</h2>
                <a href="#bao-gia-nhanh" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Tư vấn lịch trình ›</a>
            </div>
            <div id="grid-co-tai" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 3. DỊCH VỤ & TUYẾN ĐIỂM -->
        <section id="dich-vu-tuyen-diem">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Dịch vụ &amp; Tuyến điểm</h2>
                <a href="#bao-gia-nhanh" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt lịch đưa đón ›</a>
            </div>
            <div id="grid-dich-vu" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 4. BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME -->
        <section id="bang-gia">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Bảng giá cho thuê xe du lịch Đà Nẵng</h2>
                <span class="text-[11px] text-slate-500 hidden sm:inline">Giá ưu đãi - Không phát sinh</span>
            </div>
            <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand text-white">
                                <th class="py-3 px-3 sm:px-4 font-semibold">Dòng xe / Tuyến dịch vụ</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold">Hình thức</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold text-right">Giá niêm yết</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold text-right">Giá ưu đãi</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-100">
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium">Xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Theo ngày</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right text-slate-400 line-through">700.000₫ - 850.000₫</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand">595.000₫ - 720.000₫</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium">Xe 5 chỗ gầm cao tự lái (Sonet, CX-3, CX-5, Peugeot 3008)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Theo ngày</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right text-slate-400 line-through">850.000₫ - 1.200.000₫</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand">720.000₫ - 1.020.000₫</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium">Xe 7 chỗ tự lái (Xpander, Sorento, Sedona, Carnival)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Theo ngày</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right text-slate-400 line-through">950.000₫ - 1.800.000₫</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand">800.000₫ - 1.530.000₫</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium">Xe điện VinFast (VF5, VF6, VF7)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Theo ngày</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right text-slate-400 line-through">750.000₫ - 1.150.000₫</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand">650.000₫ - 980.000₫</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium">Đưa đón sân bay Đà Nẵng (4 – 7 chỗ)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-slate-600">1 chiều</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right text-slate-400 line-through">250.000₫</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand">200.000₫</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium">Đà Nẵng ⇄ Hội An / Bà Nà Hills / Huế – Lăng Cô</td>
                                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Có tài xế</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right text-slate-400 line-through">450.000₫ - 1.500.000₫</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand">380.000₫ - 1.280.000₫</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium">Xe du lịch 16 chỗ – 29 chỗ – Limousine cao cấp</td>
                                <td class="py-2.5 px-3 sm:px-4 text-slate-600">Theo tour / ngày</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right text-slate-400 line-through">1.800.000₫ - 3.200.000₫</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand">1.530.000₫ - 2.720.000₫</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- 5. GIỚI THIỆU NGẮN GỌN VỀ CHOTHUEXEDULICH.COM -->
        <section id="gioi-thieu" class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Giới thiệu chothuexedulich.com</h2>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 items-center">
                <div class="lg:col-span-2 space-y-3 text-xs sm:text-sm text-slate-600 leading-relaxed">
                    <p>
                        <strong class="text-brand">chothuexedulich.com</strong> là đơn vị chuyên cung cấp dịch vụ <strong>cho thuê xe du lịch Đà Nẵng</strong> uy tín, đáp ứng đầy đủ nhu cầu từ xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast đời mới đến xe có tài xế 4 – 29 chỗ và Limousine cao cấp.
                    </p>
                    <p>
                        Toàn bộ dàn xe được bảo dưỡng định kỳ, vệ sinh sạch sẽ trước mỗi chuyến đi, hỗ trợ giao nhận xe tận nơi tại sân bay Đà Nẵng, khách sạn hoặc trung tâm thành phố.
                    </p>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                        <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                            <i class="fa-solid fa-car-side text-brand text-lg mb-1"></i>
                            <p class="font-bold text-slate-800 text-xs">100% Xe đời mới</p>
                        </div>
                        <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                            <i class="fa-solid fa-file-signature text-brand text-lg mb-1"></i>
                            <p class="font-bold text-slate-800 text-xs">Thủ tục nhanh</p>
                        </div>
                        <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                            <i class="fa-solid fa-hand-holding-dollar text-brand text-lg mb-1"></i>
                            <p class="font-bold text-slate-800 text-xs">Giá minh bạch</p>
                        </div>
                        <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                            <i class="fa-solid fa-headset text-brand text-lg mb-1"></i>
                            <p class="font-bold text-slate-800 text-xs">Hỗ trợ 24/7</p>
                        </div>
                    </div>
                </div>
                <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
                    <img src="https://lh3.googleusercontent.com/d/1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs=w900"
                         data-drive-id="1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs"
                         alt="Dịch vụ cho thuê xe du lịch Đà Nẵng"
                         class="w-full h-full object-cover"
                         onerror="handleDriveImageError(this, 'CHOTHUEXEDULICH.COM')">
                </div>
            </div>
        </section>

        <!-- 6. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Tin tức &amp; Cẩm nang du lịch Đà Nẵng</h2>
                <span class="text-[11px] text-slate-500">Kinh nghiệm thuê xe hữu ích</span>
            </div>
            <div id="grid-blog-posts" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
        </section>

        <!-- 7. FORM YÊU CẦU & BÁO GIÁ + GOOGLE MAP + FANPAGE NGAY TẠI TRANG CHỦ -->
        <section id="lien-he" class="space-y-6">
            <div id="bao-gia-nhanh" class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base">Yêu cầu báo giá &amp; Liên hệ Đà Nẵng</h2>
                <span class="text-xs font-bold text-accent">Hotline: 0905.420.421</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                <!-- Cột 1: Form yêu cầu và báo giá trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col justify-between">
                    <div>
                        <h3 class="text-sm sm:text-base font-bold text-brand uppercase mb-1">Gửi yêu cầu báo giá nhanh</h3>
                        <p class="text-xs text-slate-500 mb-4">Để lại thông tin lịch trình, nhân viên điều hành sẽ liên hệ báo giá tốt nhất sau 3 phút.</p>

                        <form id="quote-form" class="space-y-3 text-xs sm:text-sm">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block font-medium text-slate-700 mb-1">Họ và tên *</label>
                                    <input type="text" id="q-name" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label class="block font-medium text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input type="tel" id="q-phone" required placeholder="VD: 0905.420.421" class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:outline-none focus:border-brand">
                                </div>
                            </div>
                            <div>
                                <label class="block font-medium text-slate-700 mb-1">Dòng xe / Dịch vụ quan tâm</label>
                                <select id="q-service" class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand">
                                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</option>
                                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái (Peugeot 3008, CX5, CX-3, Sonet)</option>
                                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái (Sedona, Xpander, Carnival, Sorento)</option>
                                    <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7)</option>
                                    <option value="Thuê xe có tài xế 4-29 chỗ / Limousine">Thuê xe có tài xế (4, 7, 16, 29 chỗ, Limousine)</option>
                                    <option value="Đưa đón sân bay / Hội An / Bà Nà / Huế">Đưa đón sân bay / Đi Hội An – Bà Nà – Huế</option>
                                    <option value="Thuê xe cưới hỏi / Thuê theo tháng">Thuê xe cưới hỏi / Thuê xe theo tháng</option>
                                </select>
                            </div>
                            <div class="grid grid-cols-2 gap-3">
                                <div>
                                    <label class="block font-medium text-slate-700 mb-1">Ngày nhận xe</label>
                                    <input type="date" id="q-start" class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label class="block font-medium text-slate-700 mb-1">Ngày trả xe</label>
                                    <input type="date" id="q-end" class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:outline-none focus:border-brand">
                                </div>
                            </div>
                            <div>
                                <label class="block font-medium text-slate-700 mb-1">Ghi chú lịch trình / Điểm đón</label>
                                <textarea id="q-note" rows="2" placeholder="VD: Đón tại sân bay Đà Nẵng lúc 9h00, đi Hội An..." class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:outline-none focus:border-brand"></textarea>
                            </div>
                            <button type="submit" class="w-full py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition shadow-sm">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i>GỬI YÊU CẦU BÁO GIÁ
                            </button>
                        </form>
                    </div>
                </div>

                <!-- Cột 2: Bản đồ Google Map Đà Nẵng ngoài trang chủ -->
                <div class="lg:col-span-4 bg-white rounded-xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm sm:text-base font-bold text-brand uppercase">Bản đồ Google Map</h3>
                        <a href="https://maps.google.com/?q=Da+Nang,+Vietnam" target="_blank" rel="noopener" class="text-[11px] font-semibold text-accent hover:underline">Mở chỉ đường ›</a>
                    </div>
                    <div class="flex-1 min-h-[260px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
                        <iframe
                            title="Bản đồ Cho Thuê Xe Du Lịch Đà Nẵng"
                            src="https://www.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&output=embed"
                            width="100%"
                            height="100%"
                            style="border:0; min-height: 260px;"
                            allowfullscreen=""
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                    <p class="text-xs text-slate-600 mt-3">
                        <i class="fa-solid fa-location-dot text-accent mr-1.5"></i><strong>Địa chỉ:</strong> TP. Đà Nẵng (Giao nhận xe tận nơi toàn thành phố &amp; Sân bay)
                    </p>
                </div>

                <!-- Cột 3: Fanpage Facebook ngoài trang chủ -->
                <div class="lg:col-span-3 bg-white rounded-xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col">
                    <h3 class="text-sm sm:text-base font-bold text-brand uppercase mb-3">Fanpage Facebook</h3>
                    <!-- Khung nhúng Fanpage Facebook chính thức -->
                    <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-slate-50 mb-3">
                        <iframe
                            title="Fanpage Cho Thuê Xe Du Lịch Đà Nẵng"
                            src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fnguyen.dollas.2024%2F&tabs=timeline&width=340&height=230&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                            width="100%"
                            height="230"
                            style="border:none; overflow:hidden; display:block;"
                            scrolling="no"
                            frameborder="0"
                            allowfullscreen="true"
                            allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                        </iframe>
                    </div>
                    <!-- Thẻ liên kết trực tiếp Fanpage (luôn hiển thị rõ ràng kể cả khi trình duyệt chặn iframe Facebook) -->
                    <div class="mt-auto p-3 rounded-lg bg-brand-light/70 border border-slate-200 flex items-center gap-3">
                        <img src="https://lh3.googleusercontent.com/d/1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw=w200"
                             data-drive-id="1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw"
                             alt="Fanpage chothuexedulich.com"
                             class="w-11 h-11 rounded-full object-contain bg-white p-1 border border-slate-200 shrink-0"
                             onerror="handleDriveImageError(this, 'FB')">
                        <div class="min-w-0 flex-1">
                            <p class="text-xs font-bold text-slate-800 leading-tight">Cho Thuê Xe Du Lịch Đà Nẵng</p>
                            <p class="text-[11px] text-slate-500 mt-0.5">Cập nhật xe mới &amp; ưu đãi mỗi ngày</p>
                            <a href="https://www.facebook.com/nguyen.dollas.2024/" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 mt-1.5 px-2.5 py-1 rounded bg-[#1877F2] hover:bg-blue-700 text-white text-[11px] font-semibold transition">
                                <i class="fa-brands fa-facebook"></i>
                                <span>Xem Fanpage</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-slate-200 mt-8 border-t-4 border-amber-500 w-full">
        <div class="site-wrap py-8 md:py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">
                <!-- Cột 1 -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://lh3.googleusercontent.com/d/1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw=w300"
                             data-drive-id="1bc3YhZKsCsxi5f5sO-opnr1WD2qUiMFw"
                             alt="Logo chothuexedulich.com"
                             class="h-10 w-auto bg-white p-1 rounded object-contain"
                             onerror="handleDriveImageError(this, 'LOGO')">
                        <div>
                            <p class="font-bold text-white text-sm">chothuexedulich.com</p>
                            <p class="text-[11px] text-slate-300">Cho Thuê Xe Du Lịch Đà Nẵng</p>
                        </div>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Chuyên cho thuê xe tự lái 4 – 5 – 7 chỗ, xe điện VinFast, xe có tài xế 4 – 29 chỗ, Limousine đưa đón sân bay và tham quan du lịch Miền Trung.
                    </p>
                </div>

                <!-- Cột 2 -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Danh mục dịch vụ</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#xe-4-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái Đà Nẵng</a></li>
                        <li><a href="#xe-5-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái Đà Nẵng</a></li>
                        <li><a href="#xe-7-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái Đà Nẵng</a></li>
                        <li><a href="#xe-dien-vinfast" class="hover:text-amber-300 transition">Thuê xe điện VinFast VF5, VF6, VF7</a></li>
                        <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe có tài xế 4 – 29 chỗ &amp; Limousine</a></li>
                    </ul>
                </div>

                <!-- Cột 3 -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Tuyến điểm nổi bật</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Huế – Lăng Cô</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe cưới hỏi / Thuê theo tháng</a></li>
                    </ul>
                </div>

                <!-- Cột 4 -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs text-slate-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-globe text-amber-400 mt-0.5"></i>
                            <span>Website: <strong>chothuexedulich.com</strong></span>
                        </li>
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-amber-400 mt-0.5"></i>
                            <span>Địa chỉ: Đà Nẵng, Việt Nam</span>
                        </li>
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-phone text-amber-400 mt-0.5"></i>
                            <span>Hotline / Zalo: <a href="tel:0905420421" class="font-bold text-amber-300 hover:underline">0905.420.421</a></span>
                        </li>
                        <li class="flex items-start gap-2">
                            <i class="fa-brands fa-facebook text-amber-400 mt-0.5"></i>
                            <a href="https://www.facebook.com/nguyen.dollas.2024/" target="_blank" rel="noopener" class="hover:text-amber-300 underline">Fanpage Cho Thuê Xe Du Lịch Đà Nẵng</a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="bg-black/25 py-3 text-center text-[11px] sm:text-xs text-slate-300 px-3">
            © 2026 chothuexedulich.com – Cho Thuê Xe Du Lịch Đà Nẵng. Hotline đặt xe 24/7: 0905.420.421.
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI) ==================== -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905420421" target="_blank" rel="noopener" aria-label="Chat Zalo 0905.420.421"
           class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition">
            <span class="w-7 h-7 sm:w-6 sm:h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/nguyen.dollas.2024/" target="_blank" rel="noopener" aria-label="Facebook Fanpage"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition">
            <span class="w-7 h-7 sm:w-6 sm:h-6 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline nổi bật -->
        <a href="tel:0905420421" aria-label="Gọi Hotline 0905.420.421"
           class="contact-pulse flex items-center gap-2 bg-[#dc2626] hover:bg-red-700 text-white rounded-full shadow-xl px-3 py-2.5 sm:px-4 sm:py-2.5 transition">
            <span class="w-7 h-7 sm:w-6 sm:h-6 rounded-full bg-white text-[#dc2626] flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-xs"></i>
            </span>
            <span class="text-xs font-extrabold whitespace-nowrap">0905.420.421</span>
        </a>
    </div>

    <!-- ==================== DRAWER GIỎ XE ĐÃ CHỌN ==================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
            <h3 class="font-bold text-sm uppercase">Giỏ xe đặt lịch</h3>
            <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span class="text-slate-700">Tạm tính:</span>
                <span id="cart-total-price" class="text-brand text-base">0₫</span>
            </div>
            <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 rounded-lg bg-accent hover:bg-amber-600 text-white font-bold text-sm transition">
                ĐẶT XE &amp; NHẬN BÁO GIÁ
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL CHI TIẾT XE / BÀI VIẾT / THÔNG BÁO ==================== -->
    <div id="custom-modal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-xl max-w-lg w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="custom-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU, BANNER 3S, GIỎ HÀNG & MÀU LOGO ==================== -->
    <script>
        // Hàm tạo URL ảnh trực tiếp từ Google Drive File ID
        function getDriveImgUrl(id) {
            return `https://lh3.googleusercontent.com/d/${id}=w800`;
        }

        // Cơ chế dự phòng đa tầng nếu ảnh Drive bị lỗi tải
        function handleDriveImageError(img, fallbackLabel) {
            const driveId = img.getAttribute('data-drive-id');
            const stage = img.getAttribute('data-fallback-stage') || '0';
            if (driveId && stage === '0') {
                img.setAttribute('data-fallback-stage', '1');
                img.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w800`;
            } else {
                img.onerror = null;
                const text = encodeURIComponent(fallbackLabel || 'chothuexedulich.com');
                img.src = `https://placehold.co/600x400/0b4f8a/ffffff?text=${text}`;
            }
        }

        // Tự động đồng bộ màu chủ đạo theo màu sắc nổi bật từ Logo (nếu trình duyệt cho phép đọc pixel)
        function syncThemeColorFromLogo() {
            try {
                const logoImg = document.getElementById('site-logo');
                if (!logoImg || !logoImg.complete || logoImg.naturalWidth === 0) return;

                const canvas = document.createElement('canvas');
                const ctx = canvas.getContext('2d');
                canvas.width = 48;
                canvas.height = 48;
                ctx.drawImage(logoImg, 0, 0, 48, 48);
                const data = ctx.getImageData(0, 0, 48, 48).data;

                let rSum = 0, gSum = 0, bSum = 0, count = 0;
                for (let i = 0; i < data.length; i += 4) {
                    const r = data[i], g = data[i + 1], b = data[i + 2], a = data[i + 3];
                    if (a < 180) continue;
                    // Bỏ qua pixel quá trắng hoặc quá đen để lấy màu thương hiệu thật sự
                    const max = Math.max(r, g, b);
                    const min = Math.min(r, g, b);
                    if (max - min < 32) continue;
                    if (max > 245 && min > 210) continue;
                    if (max < 35) continue;
                    rSum += r; gSum += g; bSum += b; count++;
                }

                if (count > 20) {
                    let r = Math.round(rSum / count);
                    let g = Math.round(gSum / count);
                    let b = Math.round(bSum / count);
                    // Đảm bảo độ tương phản tốt khi làm nền chữ trắng
                    const luminance = 0.299 * r + 0.587 * g + 0.114 * b;
                    if (luminance > 155) {
                        r = Math.round(r * 0.65);
                        g = Math.round(g * 0.65);
                        b = Math.round(b * 0.65);
                    }
                    const primaryHex = `rgb(${r}, ${g}, ${b})`;
                    const darkHex = `rgb(${Math.max(0, Math.round(r * 0.72))}, ${Math.max(0, Math.round(g * 0.72))}, ${Math.max(0, Math.round(b * 0.72))})`;
                    document.documentElement.style.setProperty('--brand-primary', primaryHex);
                    document.documentElement.style.setProperty('--brand-dark', darkHex);
                }
            } catch (err) {
                // Giữ nguyên bộ màu chuẩn doanh nghiệp #0b4f8a nếu CORS chặn đọc canvas
            }
        }

        // Danh sách toàn bộ sản phẩm đúng danh mục, đúng tên và đúng ảnh Google Drive
        const PRODUCTS = [
            // --- Thuê xe 4 chỗ tự lái ---
            {
                id: 'vios-2021',
                name: 'XE VIOS 2021 AT',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                oldPrice: 700000,
                price: 595000,
                unit: '/ngày',
                desc: 'Toyota Vios 2021 số tự động, vận hành êm ái, tiết kiệm nhiên liệu, phù hợp gia đình nhỏ và công tác tại Đà Nẵng.'
            },
            {
                id: 'cerato-2020',
                name: 'XE KIA CERATO 2020 AT',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                oldPrice: 800000,
                price: 680000,
                unit: '/ngày',
                desc: 'Kia Cerato 2020 số tự động kiểu dáng thể thao, khoang nội thất rộng rãi, điều hòa 2 vùng mát sâu.'
            },
            {
                id: 'mazda3-2019',
                name: 'XE MAZDA 3 2019',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                oldPrice: 850000,
                price: 720000,
                unit: '/ngày',
                desc: 'Mazda 3 2019 thiết kế sang trọng, lái đầm chắc, đầy đủ camera lùi, cảm biến an toàn.'
            },
            {
                id: 'elantra-2020',
                name: 'XE ELANTRA 2020 AT',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'AT',
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                oldPrice: 800000,
                price: 680000,
                unit: '/ngày',
                desc: 'Hyundai Elantra 2020 số tự động hiện đại, cách âm tốt, cốp rộng rãi cho hành lý du lịch.'
            },

            // --- Thuê xe 5 chỗ tự lái ---
            {
                id: 'peugeot-3008',
                name: 'XE PEUGEOT 3008 2020',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                oldPrice: 1200000,
                price: 1020000,
                unit: '/ngày',
                desc: 'SUV Châu Âu Peugeot 3008 2020 đẳng cấp, cửa sổ trời toàn cảnh, nội thất i-Cockpit sang trọng.'
            },
            {
                id: 'cx5-2021',
                name: 'XE CX5 2021',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                oldPrice: 1100000,
                price: 935000,
                unit: '/ngày',
                desc: 'Mazda CX-5 2021 gầm cao 5 chỗ mạnh mẽ, phù hợp chinh phục cung đường đèo Hải Vân, Sơn Trà, Bà Nà.'
            },
            {
                id: 'cx3-2023',
                name: 'XE MAZDA CX-3 2023',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                oldPrice: 950000,
                price: 800000,
                unit: '/ngày',
                desc: 'Mazda CX-3 đời 2023 nhỏ gọn linh hoạt trong phố, gầm cao thoáng, tiết kiệm xăng.'
            },
            {
                id: 'sonet-2023',
                name: 'XE KIA SONET 2023',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'AT',
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                oldPrice: 850000,
                price: 720000,
                unit: '/ngày',
                desc: 'Kia Sonet 2023 trẻ trung, dễ lái, trang bị màn hình giải trí Apple CarPlay/Android Auto.'
            },

            // --- Thuê xe 7 chỗ tự lái ---
            {
                id: 'sedona-2019',
                name: 'XE SEDONA 2019',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'AT',
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                oldPrice: 1400000,
                price: 1190000,
                unit: '/ngày',
                desc: 'Kia Sedona 2019 MPV cỡ lớn cực kỳ rộng rãi, cửa lùa điện tiện nghi cho gia đình đông người.'
            },
            {
                id: 'xpander-2022',
                name: 'XE XPANDER 2022 AT',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'MT',
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                oldPrice: 950000,
                price: 800000,
                unit: '/ngày',
                desc: 'Mitsubishi Xpander 2022 rộng rãi, tiết kiệm nhiên liệu (hỗ trợ cả bản số tự động AT và số sàn MT theo yêu cầu).'
            },
            {
                id: 'carnival-2022',
                name: 'XE CARNIVAL 2022',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'AT',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                oldPrice: 1800000,
                price: 1530000,
                unit: '/ngày',
                desc: 'Kia Carnival 2022 hạng thương gia, ghế ngồi êm ái, khoang hành lý rộng nhất phân khúc.'
            },
            {
                id: 'sorento-2021',
                name: 'XE KIA SORENTO 2021',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'AT',
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                oldPrice: 1350000,
                price: 1150000,
                unit: '/ngày',
                desc: 'Kia Sorento 2021 7 chỗ gầm cao hiện đại, vận hành mạnh mẽ, an toàn vượt trội trên đường dài.'
            },

            // --- Thuê xe điện VinFast ---
            {
                id: 'vinfast-vf5',
                name: 'Vinfast VF5',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                transmission: 'EV',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                oldPrice: 750000,
                price: 650000,
                unit: '/ngày',
                desc: 'Xe điện VinFast VF5 vận hành êm ái không tiếng ồn, miễn phí sạc trạm công cộng, siêu tiết kiệm.'
            },
            {
                id: 'vinfast-vf6',
                name: 'Vinfast VF6',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                transmission: 'EV',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                oldPrice: 950000,
                price: 820000,
                unit: '/ngày',
                desc: 'VinFast VF6 SUV điện hạng B thiết kế tinh tế, tăng tốc mượt mà, nhiều công nghệ hỗ trợ lái.'
            },
            {
                id: 'vinfast-vf7',
                name: 'Vinfast VF7',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                transmission: 'EV',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                oldPrice: 1150000,
                price: 980000,
                unit: '/ngày',
                desc: 'VinFast VF7 thiết kế tương lai đầy ấn tượng, khoang lái rộng rãi, trải nghiệm du lịch xanh tại Đà Nẵng.'
            },

            // --- Thuê xe có tài xế ---
            {
                id: 'co-tai-4',
                name: 'Thuê xe 4 chỗ có tài',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                oldPrice: 1000000,
                price: 850000,
                unit: '/ngày',
                desc: 'Xe 4 chỗ đời mới kèm tài xế lịch sự, rành đường du lịch, đón trả tận nơi đúng giờ.'
            },
            {
                id: 'co-tai-7',
                name: 'Thuê xe 7 chỗ có tài',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                oldPrice: 1200000,
                price: 1020000,
                unit: '/ngày',
                desc: 'Xe 7 chỗ máy lạnh mát sâu cùng tài xế kinh nghiệm, lý tưởng cho nhóm bạn và gia đình.'
            },
            {
                id: 'co-tai-16',
                name: 'Thuê xe 16 chỗ',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                oldPrice: 1800000,
                price: 1530000,
                unit: '/ngày',
                desc: 'Ford Transit / Hyundai Solati 16 chỗ đời mới rộng rãi, phù hợp đoàn khách công ty, đại gia đình.'
            },
            {
                id: 'co-tai-29',
                name: 'Thuê xe 29 chỗ',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                oldPrice: 3200000,
                price: 2720000,
                unit: '/ngày',
                desc: 'Xe du lịch 29 chỗ ghế ngả êm ái, hầm hành lý lớn, âm thanh micro phục vụ đoàn tour.'
            },
            {
                id: 'limousine-vip',
                name: 'Thuê xe Limousine cao cấp',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                oldPrice: 2800000,
                price: 2380000,
                unit: '/ngày',
                desc: 'Dcar Limousine ghế massage hạng thương gia, wifi tốc độ cao, phục vụ VIP & đối tác.'
            },

            // --- Dịch vụ & Tuyến điểm ---
            {
                id: 'dv-san-bay',
                name: 'Đưa đón sân bay Đà Nẵng',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                oldPrice: 250000,
                price: 200000,
                unit: '/lượt',
                desc: 'Đón tiễn sân bay Quốc tế Đà Nẵng về khách sạn trung tâm, biển Mỹ Khê, hỗ trợ bảng tên đón đoàn.'
            },
            {
                id: 'dv-hoi-an',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                oldPrice: 450000,
                price: 380000,
                unit: '/lượt',
                desc: 'Xe riêng đưa đón Đà Nẵng – Phố cổ Hội An – Cảng Cửa Đại đi Cù Lao Chàm linh hoạt thời gian.'
            },
            {
                id: 'dv-ba-na',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                oldPrice: 700000,
                price: 595000,
                unit: '/chuyến',
                desc: 'Khứ hồi trong ngày Đà Nẵng – Sun World Bà Nà Hills hoặc Công viên Suối Khoáng Nóng Núi Thần Tài.'
            },
            {
                id: 'dv-hue',
                name: 'Thuê xe đi Huế – Lăng Cô',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                oldPrice: 1500000,
                price: 1280000,
                unit: '/chuyến',
                desc: 'Tham quan Cố đô Huế, Vịnh Lăng Cô, Đầm Lập An, đèo Hải Vân với xe riêng có tài xế chuyên tuyến.'
            },
            {
                id: 'dv-cuoi-hoi',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                oldPrice: 1600000,
                price: 1350000,
                unit: '/ca',
                desc: 'Cung cấp xe hoa sang trọng, xe rước dâu 4 – 29 chỗ đồng bộ, trang trí hoa cưới theo yêu cầu.'
            },
            {
                id: 'dv-theo-thang',
                name: 'Thuê xe theo tháng',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                oldPrice: 18000000,
                price: 15500000,
                unit: '/tháng',
                desc: 'Hợp đồng thuê xe dài hạn cho doanh nghiệp, chuyên gia công tác tại Đà Nẵng, xuất hóa đơn VAT đầy đủ.'
            }
        ];

        // Danh sách bài viết Tin tức / Cẩm nang du lịch trang chủ
        const BLOG_POSTS = [
            {
                id: 'post-1',
                title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng thủ tục nhanh, không lo phát sinh',
                date: '15/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                excerpt: 'Tổng hợp giấy tờ cần chuẩn bị, cách kiểm tra xe khi nhận và mẹo chọn dòng xe tiết kiệm cho lịch trình du lịch.',
                content: 'Khi thuê xe tự lái tại Đà Nẵng qua chothuexedulich.com, bạn chỉ cần chuẩn bị CCCD gắn chip và Bằng lái xe B1/B2 còn hạn. Trước khi nhận xe, hãy quay video ngoại thất, kiểm tra vạch nhiên liệu và thống nhất điểm giao nhận tận nơi tại sân bay hoặc khách sạn để chuyến đi thật chủ động.'
            },
            {
                id: 'post-2',
                title: 'Lịch trình du lịch Đà Nẵng – Hội An – Bà Nà Hills 3 ngày 2 đêm bằng xe riêng',
                date: '10/12/2026',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                excerpt: 'Gợi ý cung đường tối ưu thời gian tham quan Cầu Vàng, Phố cổ Hội An và bán đảo Sơn Trà trọn vẹn nhất.',
                content: 'Ngày 1: Đón sân bay Đà Nẵng, tham quan Ngũ Hành Sơn và dạo phố cổ Hội An buổi tối. Ngày 2: Khởi hành sớm đi Bà Nà Hills check-in Cầu Vàng, tối ngắm Cầu Rồng phun lửa. Ngày 3: Tham quan Chùa Linh Ứng Sơn Trà, mua đặc sản và ra sân bay.'
            },
            {
                id: 'post-3',
                title: 'Vì sao thuê xe điện VinFast VF5, VF6, VF7 đang được yêu thích tại Đà Nẵng?',
                date: '05/12/2026',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                excerpt: 'Vận hành êm ái, hệ thống trạm sạc phủ khắp Đà Nẵng – Hội An – Huế và tiết kiệm đáng kể chi phí nhiên liệu.',
                content: 'Dòng xe điện VinFast VF5, VF6, VF7 mang lại cảm giác lái mượt mà, khoang xe không mùi xăng dầu rất phù hợp với gia đình có trẻ nhỏ. Hệ thống trạm sạc tại Đà Nẵng phủ rộng giúp bạn an tâm di chuyển đến Hội An hay Lăng Cô.'
            },
            {
                id: 'post-4',
                title: 'Cẩm nang thuê xe 16 – 29 chỗ và Limousine cho đoàn công ty đi Huế – Lăng Cô',
                date: '01/12/2026',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                excerpt: 'Cách chọn kích cỡ xe phù hợp số lượng thành viên, đảm bảo hành lý gọn gàng và lịch trình đúng giờ.',
                content: 'Với đoàn từ 8 – 15 người, xe 16 chỗ hoặc Limousine là lựa chọn lý tưởng. Đoàn từ 16 – 26 người nên chọn xe 29 chỗ có khoang hành lý lớn để mọi thành viên thoải mái trong suốt hành trình vượt đèo Hải Vân ra cố đô Huế.'
            }
        ];

        // Định dạng tiền VND chuẩn Flatsome
        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        // Tạo HTML cho 1 thẻ sản phẩm chuẩn Flatsome (tên chữ nhỏ gọn không tràn/thiếu chữ, % giảm giá góc trái trên)
        function createProductCardHTML(p) {
            const discountPercent = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
            return `
                <article class="flatsome-card group">
                    <div class="relative aspect-[4/3] w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductDetail('${p.id}')">
                        <span class="flatsome-sale-badge">-${discountPercent}%</span>
                        <img src="${getDriveImgUrl(p.driveId)}"
                             data-drive-id="${p.driveId}"
                             alt="${p.name}"
                             loading="lazy"
                             class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                             onerror="handleDriveImageError(this, '${p.name.replace(/'/g, '')}')">
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] text-slate-400 uppercase tracking-wide mb-0.5 leading-tight">${p.categoryLabel}</p>
                            <h3 onclick="openProductDetail('${p.id}')" class="cursor-pointer text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug break-words">
                                ${p.name}
                            </h3>
                        </div>
                        <div class="mt-2 pt-2 border-t border-slate-100">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                                <del class="text-[10px] sm:text-[11px] text-slate-400 font-normal">${formatVND(p.oldPrice)}</del>
                                <span class="text-xs sm:text-[13px] font-bold text-brand">${formatVND(p.price)}<span class="text-[10px] font-normal text-slate-500">${p.unit}</span></span>
                            </div>
                            <div class="mt-2 flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')" class="flex-1 py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold transition">
                                    Đặt xe
                                </button>
                                <button type="button" onclick="openProductDetail('${p.id}')" aria-label="Xem chi tiết ${p.name}" class="py-1.5 px-2 rounded bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] sm:text-xs font-medium transition">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        // Render các danh mục sản phẩm ra trang chủ
        function renderAllSections() {
            const mapGrids = [
                { cat: 'tu-lai-4', el: 'grid-tu-lai-4' },
                { cat: 'tu-lai-5', el: 'grid-tu-lai-5' },
                { cat: 'tu-lai-7', el: 'grid-tu-lai-7' },
                { cat: 'xe-dien', el: 'grid-xe-dien' },
                { cat: 'co-tai', el: 'grid-co-tai' },
                { cat: 'dich-vu', el: 'grid-dich-vu' }
            ];

            mapGrids.forEach(item => {
                const container = document.getElementById(item.el);
                if (!container) return;
                const filtered = PRODUCTS.filter(p => p.category === item.cat);
                container.innerHTML = filtered.map(createProductCardHTML).join('');
            });

            filterTransmission('all');
            renderBlogPosts();
        }

        // Lọc Thuê xe số sàn / Số tự động / Xe điện
        function filterTransmission(type) {
            const container = document.getElementById('grid-transmission');
            if (!container) return;

            // Cập nhật trạng thái nút lọc
            document.querySelectorAll('.trans-btn').forEach(btn => {
                const active = btn.getAttribute('data-trans-btn') === type;
                btn.className = active
                    ? 'trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand text-white transition'
                    : 'trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition';
            });

            const selfDrive = PRODUCTS.filter(p => ['tu-lai-4', 'tu-lai-5', 'tu-lai-7', 'xe-dien'].includes(p.category));
            let list = selfDrive;
            if (type === 'AT') list = selfDrive.filter(p => p.transmission === 'AT');
            else if (type === 'MT') list = selfDrive.filter(p => p.transmission === 'MT' || p.id === 'vios-2021');
            else if (type === 'EV') list = selfDrive.filter(p => p.transmission === 'EV');

            container.innerHTML = list.slice(0, 4).map(createProductCardHTML).join('');
        }

        // Render danh mục bài viết trang chủ
        function renderBlogPosts() {
            const container = document.getElementById('grid-blog-posts');
            if (!container) return;
            container.innerHTML = BLOG_POSTS.map(post => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openBlogModal('${post.id}')">
                        <img src="${getDriveImgUrl(post.driveId)}"
                             data-drive-id="${post.driveId}"
                             alt="${post.title}"
                             loading="lazy"
                             class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                             onerror="handleDriveImageError(this, 'TIN TUC')">
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[11px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</p>
                            <h3 onclick="openBlogModal('${post.id}')" class="cursor-pointer text-xs sm:text-[13px] font-bold text-slate-800 hover:text-brand leading-snug">
                                ${post.title}
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-500 mt-1.5 leading-relaxed">${post.excerpt}</p>
                        </div>
                        <button type="button" onclick="openBlogModal('${post.id}')" class="mt-3 text-left text-xs font-semibold text-brand hover:underline">
                            Đọc tiếp ›
                        </button>
                    </div>
                </article>
            `).join('');
        }

        // ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY ====================
        let currentSlide = 0;
        const totalSlides = 2;
        let bannerTimer = null;

        function updateBannerPosition() {
            const track = document.getElementById('hero-slides-track');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2', 'md:w-2.5', 'bg-white/50');
                    dot.classList.add('w-5', 'md:w-7', 'bg-white');
                } else {
                    dot.classList.remove('w-5', 'md:w-7', 'bg-white');
                    dot.classList.add('w-2', 'md:w-2.5', 'bg-white/50');
                }
            });
        }

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            updateBannerPosition();
            resetBannerTimer();
        }

        function resetBannerTimer() {
            if (bannerTimer) clearInterval(bannerTimer);
            bannerTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateBannerPosition();
            }, 3000); // Tự trượt đúng 3 giây
        }

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
        function initBannerSwipe() {
            const slider = document.getElementById('hero-slider');
            if (!slider) return;
            let startX = 0;
            slider.addEventListener('touchstart', e => {
                startX = e.touches[0].clientX;
            }, { passive: true });
            slider.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].clientX - startX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
            }, { passive: true });
        }

        // ==================== GIỎ XE & ĐẶT LỊCH ====================
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            renderCart();
            openCart();
        }

        function updateCartQty(productId, delta) {
            const item = cart.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== productId);
            }
            renderCart();
        }

        function renderCart() {
            const countBadge = document.getElementById('cart-count-badge');
            const container = document.getElementById('cart-items-container');
            const totalEl = document.getElementById('cart-total-price');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
            countBadge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400 text-xs sm:text-sm space-y-2">
                        <i class="fa-solid fa-car-rear text-3xl text-slate-300"></i>
                        <p>Chưa có xe nào trong giỏ đặt lịch.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveImgUrl(item.driveId)}" data-drive-id="${item.driveId}" alt="${item.name}" class="w-16 h-14 rounded object-cover shrink-0" onerror="handleDriveImageError(this, 'XE')">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-slate-800 leading-tight">${item.name}</p>
                        <p class="text-xs text-brand font-semibold mt-0.5">${formatVND(item.price)}${item.unit}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCart() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        function checkoutFromCart() {
            closeCart();
            if (cart.length > 0) {
                const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
                const noteField = document.getElementById('q-note');
                if (noteField) noteField.value = `Đặt lịch các xe: ${summary}`;
            }
            const formSection = document.getElementById('bao-gia-nhanh');
            if (formSection) formSection.scrollIntoView({ behavior: 'smooth' });
        }

        // ==================== MODAL CHI TIẾT XE / BÀI VIẾT / THÔNG BÁO ====================
        function showModal(htmlContent) {
            const modal = document.getElementById('custom-modal');
            document.getElementById('custom-modal-body').innerHTML = htmlContent;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('custom-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductDetail(productId) {
            const p = PRODUCTS.find(x => x.id === productId);
            if (!p) return;
            const discountPercent = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
            showModal(`
                <div class="space-y-4">
                    <div class="relative aspect-[16/10] rounded-lg overflow-hidden bg-slate-100">
                        <span class="flatsome-sale-badge">-${discountPercent}%</span>
                        <img src="${getDriveImgUrl(p.driveId)}" data-drive-id="${p.driveId}" alt="${p.name}" class="w-full h-full object-cover" onerror="handleDriveImageError(this, '${p.name.replace(/'/g, '')}')">
                    </div>
                    <div>
                        <p class="text-xs text-slate-500 uppercase font-medium">${p.categoryLabel}</p>
                        <h3 class="text-lg font-bold text-slate-900 mt-0.5">${p.name}</h3>
                        <div class="flex items-baseline gap-2 mt-2">
                            <del class="text-sm text-slate-400">${formatVND(p.oldPrice)}</del>
                            <span class="text-xl font-extrabold text-brand">${formatVND(p.price)}<span class="text-xs font-normal text-slate-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 mt-3 leading-relaxed">${p.desc}</p>
                        <ul class="mt-3 space-y-1 text-xs text-slate-600 bg-slate-50 p-3 rounded-lg">
                            <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Giao nhận xe tận nơi tại Đà Nẵng &amp; Sân bay</li>
                            <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Xe đời mới, bảo dưỡng định kỳ sạch sẽ</li>
                            <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Hỗ trợ đặt nhanh qua Hotline/Zalo: <strong>0905.420.421</strong></li>
                        </ul>
                    </div>
                    <div class="grid grid-cols-2 gap-2.5 pt-2">
                        <button type="button" onclick="closeModal(); addToCart('${p.id}')" class="py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition">
                            Thêm vào giỏ xe
                        </button>
                        <a href="tel:0905420421" class="py-2.5 rounded-lg bg-accent hover:bg-amber-600 text-white font-bold text-xs sm:text-sm text-center transition">
                            Gọi 0905.420.421
                        </a>
                    </div>
                </div>
            `);
        }

        function openBlogModal(postId) {
            const post = BLOG_POSTS.find(b => b.id === postId);
            if (!post) return;
            showModal(`
                <div class="space-y-3">
                    <div class="aspect-[16/9] rounded-lg overflow-hidden bg-slate-100">
                        <img src="${getDriveImgUrl(post.driveId)}" data-drive-id="${post.driveId}" alt="${post.title}" class="w-full h-full object-cover" onerror="handleDriveImageError(this, 'TIN TUC')">
                    </div>
                    <p class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • chothuexedulich.com</p>
                    <h3 class="text-base sm:text-lg font-bold text-brand leading-snug">${post.title}</h3>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    <div class="pt-3 border-t border-slate-100 flex justify-end">
                        <a href="#bao-gia-nhanh" onclick="closeModal()" class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold">Nhận tư vấn đặt xe</a>
                    </div>
                </div>
            `);
        }

        // ==================== TÌM KIẾM SẢN PHẨM ====================
        function performSearch(keyword) {
            const clean = keyword.trim().toLowerCase();
            const section = document.getElementById('search-results-section');
            const grid = document.getElementById('search-results-grid');
            const label = document.getElementById('search-keyword-label');

            if (!clean) {
                section.classList.add('hidden');
                return;
            }

            const matches = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(clean) ||
                p.categoryLabel.toLowerCase().includes(clean) ||
                p.desc.toLowerCase().includes(clean)
            );

            label.textContent = `"${keyword.trim()}" (${matches.length})`;
            section.classList.remove('hidden');

            if (matches.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-sm text-slate-500 py-4">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0905.420.421</strong> để được hỗ trợ ngay.</p>`;
            } else {
                grid.innerHTML = matches.map(createProductCardHTML).join('');
            }
            section.scrollIntoView({ behavior: 'smooth' });
        }

        function clearSearch() {
            document.getElementById('header-search-input').value = '';
            document.getElementById('search-results-section').classList.add('hidden');
        }

        // ==================== MENU ĐIỆN THOẠI ====================
        function openMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }

        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        // ==================== KHỞI TẠO KHI TẢI TRANG ====================
        document.addEventListener('DOMContentLoaded', () => {
            renderAllSections();
            renderCart();
            resetBannerTimer();
            initBannerSwipe();

            // Đồng bộ màu logo sau khi logo tải xong
            const logoImg = document.getElementById('site-logo');
            if (logoImg) {
                if (logoImg.complete) syncThemeColorFromLogo();
                else logoImg.addEventListener('load', syncThemeColorFromLogo);
            }

            // Sự kiện Banner
            document.getElementById('banner-prev').addEventListener('click', () => goToSlide(currentSlide - 1));
            document.getElementById('banner-next').addEventListener('click', () => goToSlide(currentSlide + 1));

            // Sự kiện Menu Mobile
            document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
            document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
            document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

            // Sự kiện Giỏ hàng
            document.getElementById('cart-open-btn').addEventListener('click', openCart);
            document.getElementById('cart-close-btn').addEventListener('click', closeCart);
            document.getElementById('cart-overlay').addEventListener('click', closeCart);

            // Đóng Modal khi bấm ra ngoài
            document.getElementById('custom-modal').addEventListener('click', (e) => {
                if (e.target.id === 'custom-modal') closeModal();
            });

            // Sự kiện Form tìm kiếm
            document.getElementById('header-search-form').addEventListener('submit', (e) => {
                e.preventDefault();
                performSearch(document.getElementById('header-search-input').value);
            });

            // Sự kiện Form Yêu cầu & Báo giá
            document.getElementById('quote-form').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('q-name').value.trim();
                const phone = document.getElementById('q-phone').value.trim();
                const service = document.getElementById('q-service').value;

                showModal(`
                    <div class="text-center space-y-3 py-2">
                        <div class="w-14 h-14 rounded-full bg-green-100 text-green-600 mx-auto flex items-center justify-center text-2xl">
                            <i class="fa-solid fa-circle-check"></i>
                        </div>
                        <h3 class="text-base sm:text-lg font-bold text-slate-900">Đã nhận yêu cầu báo giá!</h3>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Cảm ơn <strong>${name}</strong>. Đội ngũ điều hành <strong>chothuexedulich.com</strong> sẽ liên hệ qua số <strong>${phone}</strong> để báo giá chi tiết dịch vụ <em>${service}</em> trong ít phút.
                        </p>
                        <div class="flex justify-center gap-2 pt-2">
                            <a href="https://zalo.me/0905420421" target="_blank" rel="noopener" class="px-4 py-2 rounded-lg bg-[#0068FF] text-white text-xs font-bold">Nhắn Zalo ngay</a>
                            <button type="button" onclick="closeModal()" class="px-4 py-2 rounded-lg bg-slate-200 text-slate-800 text-xs font-bold">Đóng</button>
                        </div>
                    </div>
                `);
                e.target.reset();
            });
        });
    </script>
</body>
</html>
