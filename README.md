<html lang="vi" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Xe Đà Nẵng Đi Hội An - Thuê Xe Tự Lái & Có Tài Giá Rẻ | xedanangdihoian.com</title>
  <meta name="description" content="Dịch vụ cho thuê xe tự lái Đà Nẵng - Hội An (4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast), thuê xe có tài xế, đưa đón sân bay Đà Nẵng, tour Bà Nà, Huế. Hotline/Zalo: 0901.179.555." />

  <!-- Open Graph / Thumbnail chia sẻ link trang web tự động lấy ảnh Logo -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Xe Đà Nẵng Đi Hội An" />
  <meta property="og:url" content="https://xedanangdihoian.com/" />
  <meta property="og:title" content="Xe Đà Nẵng Đi Hội An - xedanangdihoian.com" />
  <meta property="og:description" content="Thuê xe tự lái & có tài xế đời mới tại Đà Nẵng - Hội An. Giao xe tận nơi, giá ưu đãi. Hotline: 0901.179.555." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/11h4oUrEkCYgzntBGxXPOz49lNdXidYCS=w1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/11h4oUrEkCYgzntBGxXPOz49lNdXidYCS=w1000" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/11h4oUrEkCYgzntBGxXPOz49lNdXidYCS=w256" />

  <!-- Google Font: Inter chuẩn tiếng Việt & phong cách Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0F4C5C',    /* Xanh ngọc đậm sang trọng hài hòa logo */
              dark: '#093440',
              accent: '#D97706',     /* Vàng hổ phách Hội An nổi bật giá & % giảm */
              accentHover: '#B45309',
              light: '#F8FAFC',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Đảm bảo chống tràn viền ngang tuyệt đối trên mọi thiết bị */
    html, body {
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      background-color: #ffffff;
      color: #1e293b;
      font-family: 'Inter', sans-serif;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình máy tính */
    .ux-container {
      width: 100%;
      padding-left: 10px;
      padding-right: 10px;
      margin-left: auto;
      margin-right: auto;
    }

    @media (min-width: 1024px) {
      .ux-container {
        width: 98%;
        max-width: 98vw;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Tỷ lệ khung hình Banner chuẩn yêu cầu: 300x250 trên điện thoại, 1920x1000 trên máy tính */
    .hero-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }

    @media (min-width: 768px) {
      .hero-banner-frame {
        aspect-ratio: 1920 / 1000;
        max-height: 680px;
      }
    }

    /* Flatsome Section Title Underline Style */
    .ux-section-heading {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e2e8f0;
      padding-bottom: 10px;
      margin-bottom: 18px;
    }

    .ux-section-heading h2 {
      position: relative;
      display: inline-block;
    }

    .ux-section-heading h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -12px;
      width: 100%;
      height: 2px;
      background-color: #D97706;
    }

    /* Dropdown Menu Flatsome mượt mà */
    .ux-nav-item:hover .ux-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .ux-dropdown {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Ẩn thanh cuộn ngang cho thanh danh mục trượt nhanh trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng rung nhẹ cho nút liên hệ nổi */
    @keyframes softPulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.06); }
    }
    .floating-btn-pulse {
      animation: softPulse 2.4s infinite ease-in-out;
    }
  </style>
</head>
<body class="antialiased selection:bg-brand-accent selection:text-white">

  <!-- =====================================================================
       UX BUILDER SECTION: HEADER (2 HÀNG CHUẨN FLATSOME)
       Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền)
       Hàng 2: Danh mục trang web 1 hàng ngang gọn đẹp trên máy tính
  ====================================================================== -->
  <header id="masthead" class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200">
    <!-- HEADER TOP / MAIN ROW -->
    <div class="ux-container py-2 lg:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          type="button"
          onclick="toggleMobileMenu(true)"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-primary hover:bg-slate-50 shrink-0"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo gọn nhỏ lại -->
        <a href="#top" onclick="resetFilter()" class="flex items-center gap-2 shrink-0 group">
          <img
            src="https://lh3.googleusercontent.com/d/11h4oUrEkCYgzntBGxXPOz49lNdXidYCS=w400"
            data-drive-id="11h4oUrEkCYgzntBGxXPOz49lNdXidYCS"
            data-label="XE ĐÀ NẴNG HỘI AN"
            onerror="handleDriveImgError(this)"
            alt="Logo Xe Đà Nẵng Đi Hội An"
            class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
          />
          <div class="hidden sm:block leading-tight">
            <span class="block text-xs sm:text-sm font-extrabold text-brand-primary tracking-tight uppercase">Xe Đà Nẵng Hội An</span>
            <span class="block text-[10px] text-slate-500 font-medium">xedanangdihoian.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm ở hàng trên -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-4">
          <form onsubmit="handleSearchSubmit(event)" class="relative flex items-center w-full">
            <input
              id="global-search-input"
              type="text"
              oninput="handleLiveSearch(this.value)"
              placeholder="Tìm xe Vios, Cerato, Carnival, VinFast, sân bay..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-accent focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-accent transition"
            >
              <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
            </button>
          </form>
        </div>

        <!-- Nút Giỏ hàng / Đặt xe ở hàng trên (Gọn gàng, không tràn viền) -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            type="button"
            onclick="toggleCartDrawer(true)"
            class="relative flex items-center gap-1.5 h-9 sm:h-10 px-2.5 sm:px-3.5 rounded-full bg-brand-light border border-slate-200 hover:border-brand-accent text-brand-primary font-semibold text-xs sm:text-sm transition"
          >
            <svg class="w-4 h-4 sm:w-5 sm:h-5 text-brand-accent" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-1.5 6h13M9 21a1 1 0 100-2 1 1 0 000 2zm8 0a1 1 0 100-2 1 1 0 000 2z" />
            </svg>
            <span class="hidden md:inline">Giỏ đặt xe</span>
            <span id="cart-badge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-brand-accent rounded-full">0</span>
          </button>
        </div>
      </div>
    </div>

    <!-- HEADER BOTTOM ROW: DANH MỤC TRANG WEB (1 HÀNG NGANG GỌN ĐẸP TRÊN MÁY TÍNH) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-primary text-white border-t border-white/10">
      <div class="ux-container">
        <ul class="flex items-center justify-between xl:justify-start xl:gap-1 py-0.5">
          <li>
            <a href="#top" onclick="resetFilter()" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown: Thuê xe tự lái -->
          <li class="relative ux-nav-item">
            <a href="#section-tu-lai" onclick="filterCatalog('tu-lai')" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              <span>Thuê xe tự lái</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="ux-dropdown absolute left-0 top-full w-64 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <a href="#section-tu-lai" onclick="filterCatalog('4-cho-tu-lai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe 4 chỗ tự lái</a>
              <a href="#section-tu-lai" onclick="filterCatalog('5-cho-tu-lai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe 5 chỗ tự lái</a>
              <a href="#section-tu-lai" onclick="filterCatalog('7-cho-tu-lai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe 7 chỗ tự lái</a>
              <a href="#section-tu-lai" onclick="filterCatalog('xe-dien')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
              <a href="#section-tu-lai" onclick="filterCatalog('so-san-tu-dong')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>

          <!-- Dropdown: Thuê xe có tài xế -->
          <li class="relative ux-nav-item">
            <a href="#section-co-tai" onclick="filterCatalog('co-tai')" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              <span>Thuê xe có tài xế</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="ux-dropdown absolute left-0 top-full w-60 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <a href="#section-co-tai" onclick="filterCatalog('co-tai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe 4 chỗ có tài</a>
              <a href="#section-co-tai" onclick="filterCatalog('co-tai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe 7 chỗ có tài</a>
              <a href="#section-co-tai" onclick="filterCatalog('co-tai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe 16 chỗ</a>
              <a href="#section-co-tai" onclick="filterCatalog('co-tai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe 29 chỗ</a>
              <a href="#section-co-tai" onclick="filterCatalog('co-tai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent">Thuê xe Limousine cao cấp</a>
            </div>
          </li>

          <!-- Dropdown: Dịch vụ & Tuyến điểm -->
          <li class="relative ux-nav-item">
            <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              <span>Dịch vụ &amp; Tuyến điểm</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="ux-dropdown absolute left-0 top-full w-64 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Đưa đón sân bay Đà Nẵng</a>
              <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent border-b border-slate-100">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="block px-4 py-2 text-[13px] font-medium hover:bg-amber-50 hover:text-brand-accent">Thuê xe theo tháng</a>
            </div>
          </li>

          <li>
            <a href="#bang-gia" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he-bao-gia" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12.5px] xl:text-[13px] font-semibold whitespace-nowrap hover:bg-brand-accent transition rounded">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- =====================================================================
       MOBILE OFF-CANVAS MENU DRAWER
  ====================================================================== -->
  <div id="mobile-menu-overlay" onclick="toggleMobileMenu(false)" class="fixed inset-0 bg-slate-900/50 z-50 hidden backdrop-blur-xs"></div>
  <aside id="mobile-menu-drawer" class="fixed top-0 left-0 bottom-0 w-[285px] max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl overflow-y-auto">
    <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-primary text-white">
      <span class="font-bold text-sm uppercase tracking-wide">Danh Mục Xe &amp; Dịch Vụ</span>
      <button type="button" onclick="toggleMobileMenu(false)" class="p-1.5 rounded-lg hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>
    <div class="p-3 space-y-1 text-sm">
      <a href="#top" onclick="resetFilter(); toggleMobileMenu(false)" class="block px-3 py-2.5 font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Trang chủ</a>
      <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Giới thiệu</a>

      <!-- Accordion 1: Thuê xe tự lái -->
      <div class="border-t border-slate-100 pt-1">
        <button type="button" onclick="toggleSubMenu('mob-sub-1')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-brand-primary rounded-lg hover:bg-slate-100">
          <span>Thuê xe tự lái</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-1" class="pl-4 pr-2 py-1 space-y-1 text-xs text-slate-600">
          <a href="#section-tu-lai" onclick="filterCatalog('4-cho-tu-lai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe 4 chỗ tự lái</a>
          <a href="#section-tu-lai" onclick="filterCatalog('5-cho-tu-lai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe 5 chỗ tự lái</a>
          <a href="#section-tu-lai" onclick="filterCatalog('7-cho-tu-lai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe 7 chỗ tự lái</a>
          <a href="#section-tu-lai" onclick="filterCatalog('xe-dien'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
          <a href="#section-tu-lai" onclick="filterCatalog('so-san-tu-dong'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion 2: Thuê xe có tài xế -->
      <div class="border-t border-slate-100 pt-1">
        <button type="button" onclick="toggleSubMenu('mob-sub-2')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-brand-primary rounded-lg hover:bg-slate-100">
          <span>Thuê xe có tài xế</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-2" class="pl-4 pr-2 py-1 space-y-1 text-xs text-slate-600">
          <a href="#section-co-tai" onclick="filterCatalog('co-tai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe 4 chỗ có tài</a>
          <a href="#section-co-tai" onclick="filterCatalog('co-tai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe 7 chỗ có tài</a>
          <a href="#section-co-tai" onclick="filterCatalog('co-tai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe 16 chỗ</a>
          <a href="#section-co-tai" onclick="filterCatalog('co-tai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe 29 chỗ</a>
          <a href="#section-co-tai" onclick="filterCatalog('co-tai'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion 3: Dịch vụ & Tuyến điểm -->
      <div class="border-t border-slate-100 pt-1">
        <button type="button" onclick="toggleSubMenu('mob-sub-3')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-brand-primary rounded-lg hover:bg-slate-100">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-3" class="pl-4 pr-2 py-1 space-y-1 text-xs text-slate-600">
          <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Đưa đón sân bay Đà Nẵng</a>
          <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe đi Huế – Lăng Cô</a>
          <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem'); toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-accent">+ Thuê xe theo tháng</a>
        </div>
      </div>

      <div class="border-t border-slate-100 pt-1 space-y-1">
        <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Bảng giá</a>
        <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Tin tức</a>
        <a href="#lien-he-bao-gia" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Liên hệ</a>
      </div>
    </div>
  </aside>

  <!-- =====================================================================
       MAIN CONTENT (UX BUILDER SECTIONS)
  ====================================================================== -->
  <main id="top" class="ux-container pt-2.5 sm:pt-3.5 pb-12 space-y-8 sm:space-y-11">

    <!-- ===================================================================
         UX SECTION 1: HERO SLIDER (2 BANNER TỰ TRƯỢT 3 GIÂY)
         - Máy tính: tỷ lệ chuẩn 1920 x 1000 px
         - Điện thoại: tỷ lệ chuẩn 300 x 250 px
         - Hình ảnh & chữ nằm gọn bên trong, cách xa viền ảnh, không bị mất chữ
    ==================================================================== -->
    <section aria-label="Banner khuyến mãi" class="w-full">
      <div class="hero-banner-frame rounded-xl shadow-md bg-brand-primary select-none">
        <!-- SLIDE 1 -->
        <div id="hero-slide-0" class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-100 z-10">
          <!-- Nền ảnh xe & cảnh Hội An -->
          <img
            src="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1920"
            data-drive-id="1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
            data-label="XE ĐÀ NẴNG ĐI HỘI AN"
            onerror="handleDriveImgError(this)"
            alt="Thuê xe Đà Nẵng đi Hội An đời mới"
            class="w-full h-full object-cover object-center opacity-45"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#072B36]/95 via-[#0F4C5C]/80 to-[#0F4C5C]/45"></div>

          <!-- Nội dung chữ cách xa viền banner an toàn trên cả 300x250 lẫn 1920x1000 -->
          <div class="absolute inset-0 flex items-center px-7 py-5 sm:px-14 sm:py-10 lg:px-20 lg:py-14">
            <div class="max-w-2xl text-white space-y-2 sm:space-y-4">
              <p class="text-[11px] sm:text-xs lg:text-sm font-semibold uppercase tracking-widest text-amber-300">
                xedanangdihoian.com • Phục vụ 24/7
              </p>
              <h1 class="text-lg sm:text-3xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                XE ĐÀ NẴNG ĐI HỘI AN
                <span class="block text-amber-400 mt-0.5 sm:mt-1">TỰ LÁI &amp; CÓ TÀI XẾ ĐỜI MỚI</span>
              </h1>
              <p class="text-[11.5px] sm:text-sm lg:text-base text-slate-100 leading-relaxed max-w-xl">
                Đưa đón sân bay Đà Nẵng, Hội An, Bà Nà Hills, Huế. Xe 4 - 7 - 16 - 29 chỗ &amp; VinFast đời mới, giao xe tận nơi miễn phí.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#lien-he-bao-gia" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm shadow transition">
                  Nhận Báo Giá Nhanh
                </a>
                <a href="#section-tu-lai" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-xs sm:text-sm transition">
                  Xem Bảng Xe
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- SLIDE 2 -->
        <div id="hero-slide-1" class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-0 z-0 pointer-events-none">
          <img
            src="https://lh3.googleusercontent.com/d/1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo=w1920"
            data-drive-id="1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo"
            data-label="TOUR HỘI AN - ĐÀ NẴNG"
            onerror="handleDriveImgError(this)"
            alt="Thuê xe tự lái và tour Hội An Cù Lao Chàm"
            class="w-full h-full object-cover object-center opacity-45"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#093440]/95 via-[#0F4C5C]/80 to-[#B45309]/40"></div>

          <!-- Nội dung chữ cách xa viền banner an toàn -->
          <div class="absolute inset-0 flex items-center px-7 py-5 sm:px-14 sm:py-10 lg:px-20 lg:py-14">
            <div class="max-w-2xl text-white space-y-2 sm:space-y-4">
              <p class="text-[11px] sm:text-xs lg:text-sm font-semibold uppercase tracking-widest text-amber-300">
                Ưu Đãi Đặt Xe Trực Tuyến • Giảm Đến 15%
              </p>
              <h2 class="text-lg sm:text-3xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                THUÊ XE TỰ LÁI ĐÀ NẴNG
                <span class="block text-amber-400 mt-0.5 sm:mt-1">THỦ TỤC NHANH – KHÔNG PHÍ ẨN</span>
              </h2>
              <p class="text-[11.5px] sm:text-sm lg:text-base text-slate-100 leading-relaxed max-w-xl">
                Đa dạng dòng xe Vios, Cerato, Mazda 3, CX-5, Xpander, Carnival, VinFast VF5 - VF7. Hỗ trợ 24/7 tại 13 Trần Quang Khải, Hội An Đông.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm shadow transition">
                  Xem Bảng Giá Ưu Đãi
                </a>
                <a href="#section-tuyen-diem" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-xs sm:text-sm transition">
                  Tuyến Điểm Du Lịch
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng Prev / Next gọn nhẹ -->
        <button
          type="button"
          onclick="prevBannerSlide()"
          aria-label="Banner trước"
          class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/30 hover:bg-brand-accent text-white flex items-center justify-center transition"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
        </button>
        <button
          type="button"
          onclick="nextBannerSlide()"
          aria-label="Banner tiếp theo"
          class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/30 hover:bg-brand-accent text-white flex items-center justify-center transition"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
        </button>

        <!-- Chấm chỉ báo slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToBannerSlide(0)" id="banner-dot-0" aria-label="Slide 1" class="w-6 h-1.5 rounded-full bg-brand-accent transition-all"></button>
          <button type="button" onclick="goToBannerSlide(1)" id="banner-dot-1" aria-label="Slide 2" class="w-2.5 h-1.5 rounded-full bg-white/60 transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         UX SECTION 2: THANH DANH MỤC GỌN NHẸ TRANG CHỦ (TỐI ƯU MOBILE & DESKTOP)
    ==================================================================== -->
    <section aria-label="Danh mục nhanh" class="bg-slate-50 border border-slate-200/80 rounded-xl p-2.5 sm:p-3.5">
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5">
        <button type="button" data-cat-btn="all" onclick="filterCatalog('all')" class="cat-pill active shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-primary text-white transition">
          Tất cả xe &amp; tuyến (26)
        </button>
        <button type="button" data-cat-btn="4-cho-tu-lai" onclick="filterCatalog('4-cho-tu-lai')" class="cat-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-accent transition">
          Xe 4 chỗ tự lái
        </button>
        <button type="button" data-cat-btn="5-cho-tu-lai" onclick="filterCatalog('5-cho-tu-lai')" class="cat-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-accent transition">
          Xe 5 chỗ tự lái
        </button>
        <button type="button" data-cat-btn="7-cho-tu-lai" onclick="filterCatalog('7-cho-tu-lai')" class="cat-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-accent transition">
          Xe 7 chỗ tự lái
        </button>
        <button type="button" data-cat-btn="xe-dien" onclick="filterCatalog('xe-dien')" class="cat-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-accent transition">
          Xe điện VinFast
        </button>
        <button type="button" data-cat-btn="so-san-tu-dong" onclick="filterCatalog('so-san-tu-dong')" class="cat-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-accent transition">
          Số sàn / Tự động
        </button>
        <button type="button" data-cat-btn="co-tai" onclick="filterCatalog('co-tai')" class="cat-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-accent transition">
          Thuê xe có tài xế
        </button>
        <button type="button" data-cat-btn="tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="cat-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-accent transition">
          Dịch vụ &amp; Tuyến điểm
        </button>
      </div>
    </section>

    <!-- Thông báo kết quả lọc / tìm kiếm khi người dùng chọn danh mục con hoặc gõ tìm kiếm -->
    <div id="filter-status-bar" class="hidden items-center justify-between bg-amber-50 border border-amber-200 rounded-lg px-4 py-2.5 text-xs sm:text-sm">
      <span id="filter-status-text" class="font-medium text-slate-800">Đang hiển thị danh mục...</span>
      <button type="button" onclick="resetFilter()" class="font-bold text-brand-accent hover:underline ml-3 shrink-0">Xem tất cả</button>
    </div>

    <!-- ===================================================================
         UX SECTION 3: THUÊ XE TỰ LÁI (4 CHỖ, 5 CHỖ, 7 CHỖ, XE ĐIỆN VINFAST)
         - Chia thành 2 cột trên giao diện điện thoại (grid-cols-2)
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền / thiếu chữ
         - Giá & giảm giá chuẩn Flatsome, % giảm giá ở góc trái bên trên
    ==================================================================== -->
    <section id="section-tu-lai" class="catalog-section space-y-5">
      <div class="ux-section-heading">
        <h2 class="text-base sm:text-lg lg:text-xl font-extrabold text-brand-primary uppercase tracking-tight">
          Thuê Xe Tự Lái Đà Nẵng – Hội An
        </h2>
        <div class="hidden sm:flex items-center gap-2 text-xs">
          <button type="button" onclick="filterCatalog('4-cho-tu-lai')" class="px-2.5 py-1 rounded bg-slate-100 hover:bg-brand-accent hover:text-white font-medium transition">4 chỗ</button>
          <button type="button" onclick="filterCatalog('5-cho-tu-lai')" class="px-2.5 py-1 rounded bg-slate-100 hover:bg-brand-accent hover:text-white font-medium transition">5 chỗ</button>
          <button type="button" onclick="filterCatalog('7-cho-tu-lai')" class="px-2.5 py-1 rounded bg-slate-100 hover:bg-brand-accent hover:text-white font-medium transition">7 chỗ</button>
          <button type="button" onclick="filterCatalog('xe-dien')" class="px-2.5 py-1 rounded bg-slate-100 hover:bg-brand-accent hover:text-white font-medium transition">Xe điện VinFast</button>
        </div>
      </div>

      <!-- Lưới sản phẩm 2 cột trên mobile, 3 cột tablet, 4 cột desktop -->
      <div id="grid-tu-lai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5"></div>
    </section>

    <!-- ===================================================================
         UX SECTION 4: THUÊ XE CÓ TÀI XẾ (4 CHỖ, 7 CHỖ, 16 CHỖ, 29 CHỖ, LIMOUSINE)
    ==================================================================== -->
    <section id="section-co-tai" class="catalog-section space-y-5">
      <div class="ux-section-heading">
        <h2 class="text-base sm:text-lg lg:text-xl font-extrabold text-brand-primary uppercase tracking-tight">
          Thuê Xe Có Tài Xế Chuyên Nghiệp
        </h2>
        <span class="text-xs text-slate-500 hidden sm:inline">Tài xế bản địa rành đường – Đón tận nơi</span>
      </div>

      <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5"></div>
    </section>

    <!-- ===================================================================
         UX SECTION 5: DỊCH VỤ & TUYẾN ĐIỂM DU LỊCH
    ==================================================================== -->
    <section id="section-tuyen-diem" class="catalog-section space-y-5">
      <div class="ux-section-heading">
        <h2 class="text-base sm:text-lg lg:text-xl font-extrabold text-brand-primary uppercase tracking-tight">
          Dịch Vụ &amp; Tuyến Điểm Du Lịch
        </h2>
        <span class="text-xs text-slate-500 hidden sm:inline">Trọn gói cầu đường bến bãi – Không phát sinh</span>
      </div>

      <div id="grid-tuyen-diem" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5"></div>
    </section>

    <!-- ===================================================================
         UX SECTION 6: GIỚI THIỆU NGẮN & BẢNG GIÁ THAM KHẢO NHANH
    ==================================================================== -->
    <section id="gioi-thieu" class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
      <!-- Giới thiệu thương hiệu -->
      <div class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-xl p-5 sm:p-6 flex flex-col justify-between space-y-4">
        <div class="space-y-3">
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider text-brand-accent">Về chúng tôi • xedanangdihoian.com</span>
          <h2 class="text-lg sm:text-xl font-extrabold text-brand-primary leading-snug">
            Dịch Vụ Xe Đà Nẵng Đi Hội An Uy Tín – Tận Tâm
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            Tọa lạc tại <strong>13 Trần Quang Khải, Hội An Đông, Đà Nẵng</strong>, chúng tôi chuyên cung cấp dịch vụ cho thuê xe tự lái đời mới (4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast) và xe du lịch có tài xế (4 – 29 chỗ, Limousine VIP) phục vụ tuyến Đà Nẵng – Hội An – Bà Nà Hills – Huế.
          </p>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-700 pt-1">
            <li class="flex items-start gap-2">
              <span class="text-brand-accent font-bold">✓</span>
              <span>100% xe đời mới sạch sẽ, bảo dưỡng định kỳ, đầy đủ bảo hiểm.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-brand-accent font-bold">✓</span>
              <span>Giao nhận xe tận nơi tại Sân bay Đà Nẵng, khách sạn, phố cổ Hội An.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-brand-accent font-bold">✓</span>
              <span>Giá niêm yết minh bạch, hợp đồng rõ ràng, hỗ trợ kỹ thuật 24/7.</span>
            </li>
          </ul>
        </div>

        <div class="pt-2 border-t border-slate-200 flex items-center justify-between text-xs">
          <div>
            <span class="text-slate-500 block">Tổng đài đặt xe 24/7:</span>
            <a href="tel:0901179555" class="text-base font-extrabold text-brand-accent hover:underline">0901.179.555</a>
          </div>
          <a href="#lien-he-bao-gia" class="px-4 py-2 rounded-lg bg-brand-primary text-white font-semibold hover:bg-brand-dark transition">
            Đặt xe ngay
          </a>
        </div>
      </div>

      <!-- Bảng giá tham khảo nhanh -->
      <div id="bang-gia" class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-5 sm:p-6">
        <div class="ux-section-heading">
          <h2 class="text-base sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
            Bảng Giá Tuyến Đà Nẵng – Hội An &amp; Tham Quan
          </h2>
          <span class="text-[11px] font-semibold text-brand-accent">Trọn gói 1 chiều</span>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-brand-primary text-white">
                <th class="py-2.5 px-3 rounded-tl-lg font-semibold">Tuyến Điểm / Dịch Vụ</th>
                <th class="py-2.5 px-3 font-semibold text-right">Xe 4 Chỗ</th>
                <th class="py-2.5 px-3 font-semibold text-right">Xe 7 Chỗ</th>
                <th class="py-2.5 px-3 rounded-tr-lg font-semibold text-right">Xe 16 Chỗ</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 font-medium text-slate-800">Sân bay / TP Đà Nẵng ⇄ Hội An</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">250.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">300.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">450.000₫</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 font-medium text-slate-800">Đà Nẵng / Hội An ⇄ Bà Nà Hills</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">400.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">500.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">750.000₫</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 font-medium text-slate-800">Đà Nẵng / Hội An ⇄ Núi Thần Tài</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">450.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">550.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">800.000₫</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 font-medium text-slate-800">Đà Nẵng / Hội An ⇄ Cảng Cửa Đại (Cù Lao Chàm)</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">220.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">280.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">420.000₫</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 font-medium text-slate-800">Đà Nẵng / Hội An ⇄ Huế – Lăng Cô</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">950.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">1.150.000₫</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-accent">1.650.000₫</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3 font-medium text-slate-800">Thuê xe tự lái theo ngày (Vios / Cerato / Xpander)</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-primary">600.000₫/ngày</td>
                <td class="py-2.5 px-3 text-right font-bold text-brand-primary">800.000₫/ngày</td>
                <td class="py-2.5 px-3 text-right font-medium text-slate-500">Có tài xế</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         UX SECTION 7: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK
         (Đưa trực tiếp ra ngoài trang chủ theo yêu cầu)
    ==================================================================== -->
    <section id="lien-he-bao-gia" class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
      <!-- Cột 1 (5 cột): Form yêu cầu và báo giá trang chủ -->
      <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-5 sm:p-6 shadow-xs">
        <div class="ux-section-heading">
          <h2 class="text-base sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
            Yêu Cầu &amp; Báo Giá Nhanh
          </h2>
        </div>

        <form id="quote-request-form" onsubmit="submitQuoteForm(event)" class="space-y-3 text-xs sm:text-sm">
          <div>
            <label for="q-name" class="block font-semibold text-slate-700 mb-1">Họ và tên quý khách *</label>
            <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn..." class="w-full h-10 px-3 rounded-lg border border-slate-300 focus:outline-none focus:border-brand-accent" />
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="q-phone" class="block font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
              <input id="q-phone" type="tel" required placeholder="VD: 0901.179.555" class="w-full h-10 px-3 rounded-lg border border-slate-300 focus:outline-none focus:border-brand-accent" />
            </div>
            <div>
              <label for="q-date" class="block font-semibold text-slate-700 mb-1">Ngày nhận xe *</label>
              <input id="q-date" type="date" required class="w-full h-10 px-3 rounded-lg border border-slate-300 focus:outline-none focus:border-brand-accent" />
            </div>
          </div>

          <div>
            <label for="q-service" class="block font-semibold text-slate-700 mb-1">Dòng xe hoặc tuyến điểm cần báo giá *</label>
            <select id="q-service" class="w-full h-10 px-3 rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-accent">
              <option value="Thuê xe 4 chỗ tự lái (Vios / Cerato / Mazda 3 / Elantra)">Thuê xe 4 chỗ tự lái (Vios / Cerato / Mazda 3 / Elantra)</option>
              <option value="Thuê xe 5 chỗ tự lái (Peugeot 3008 / CX-5 / CX-3 / Sonet)">Thuê xe 5 chỗ tự lái (Peugeot 3008 / CX-5 / CX-3 / Sonet)</option>
              <option value="Thuê xe 7 chỗ tự lái (Sedona / Xpander / Carnival / Sorento)">Thuê xe 7 chỗ tự lái (Sedona / Xpander / Carnival / Sorento)</option>
              <option value="Thuê xe điện VinFast (VF5 / VF6 / VF7)">Thuê xe điện VinFast (VF5 / VF6 / VF7)</option>
              <option value="Thuê xe có tài xế (4 / 7 / 16 / 29 chỗ / Limousine)">Thuê xe có tài xế (4 / 7 / 16 / 29 chỗ / Limousine)</option>
              <option value="Đưa đón sân bay Đà Nẵng - Hội An">Đưa đón sân bay Đà Nẵng - Hội An</option>
              <option value="Tour Bà Nà Hills / Núi Thần Tài / Huế - Lăng Cô">Tour Bà Nà Hills / Núi Thần Tài / Huế - Lăng Cô</option>
              <option value="Thuê xe cưới hỏi / Sự kiện / Thuê theo tháng">Thuê xe cưới hỏi / Sự kiện / Thuê theo tháng</option>
            </select>
          </div>

          <div>
            <label for="q-pickup" class="block font-semibold text-slate-700 mb-1">Điểm đón &amp; Ghi chú lịch trình</label>
            <textarea id="q-pickup" rows="2" placeholder="VD: Đón tại Sân bay Đà Nẵng lúc 14h đi 13 Trần Quang Khải, Hội An..." class="w-full p-3 rounded-lg border border-slate-300 focus:outline-none focus:border-brand-accent"></textarea>
          </div>

          <button type="submit" class="w-full h-11 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-sm shadow transition">
            Gửi Yêu Cầu Báo Giá Ngay
          </button>

          <!-- Hộp phản hồi sau khi gửi form -->
          <div id="quote-form-feedback" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs leading-relaxed"></div>
        </form>
      </div>

      <!-- Cột 2 (4 cột): Google Map trực tiếp ra ngoài trang chủ -->
      <div class="lg:col-span-4 bg-white border border-slate-200 rounded-xl p-5 sm:p-6 shadow-xs space-y-3">
        <div class="ux-section-heading">
          <h2 class="text-base sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
            Bản Đồ Văn Phòng
          </h2>
        </div>

        <p class="text-xs text-slate-600 leading-relaxed">
          <strong>Địa chỉ:</strong> 13 Trần Quang Khải, Hội An Đông, Đà Nẵng<br />
          <strong>Hotline / Zalo:</strong> <a href="tel:0901179555" class="font-bold text-brand-accent">0901.179.555</a>
        </p>

        <!-- Bản đồ Google Map nhúng trực tiếp -->
        <div class="w-full h-64 sm:h-72 rounded-lg overflow-hidden border border-slate-200 bg-slate-100 relative">
          <iframe
            title="Bản đồ 13 Trần Quang Khải, Hội An Đông, Đà Nẵng"
            src="https://maps.google.com/maps?q=13%20Tr%E1%BA%A7n%20Quang%20Kh%E1%BA%A3i,%20H%E1%BB%99i%20An,%20Qu%E1%BA%A3ng%20Nam&t=&z=15&ie=UTF8&iwloc=&output=embed"
            class="w-full h-full border-0"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>

        <a
          href="https://www.google.com/maps/search/?api=1&query=13+Tr%E1%BA%A7n+Quang+Kh%E1%BA%A3i,+H%E1%BB%99i+An,+%C4%90%C3%A0+N%E1%BA%B5ng"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center w-full py-2 px-3 rounded-lg bg-slate-100 hover:bg-brand-primary hover:text-white text-brand-primary font-semibold text-xs transition"
        >
          Mở chỉ đường trên Google Maps →
        </a>
      </div>

      <!-- Cột 3 (3 cột): Fanpage Facebook trực tiếp ra ngoài trang chủ -->
      <div class="lg:col-span-3 bg-white border border-slate-200 rounded-xl p-5 sm:p-6 shadow-xs space-y-3">
        <div class="ux-section-heading">
          <h2 class="text-base sm:text-lg font-extrabold text-brand-primary uppercase tracking-tight">
            Fanpage Facebook
          </h2>
        </div>

        <!-- Facebook Page Plugin chính thức -->
        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50">
          <iframe
            title="Fanpage Xe Đà Nẵng Đi Hội An"
            src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fnhatbao09&tabs=timeline&width=340&height=230&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
            width="100%"
            height="230"
            style="border:none;overflow:hidden"
            scrolling="no"
            frameborder="0"
            allowfullscreen="true"
            allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
          ></iframe>
        </div>

        <!-- Thẻ liên kết trực tiếp Fanpage facebook.com/nhatbao09 -->
        <div class="p-3 rounded-lg bg-blue-50/70 border border-blue-100 flex items-center justify-between gap-2">
          <div class="min-w-0">
            <p class="text-xs font-bold text-slate-800 truncate">Xe Đà Nẵng Đi Hội An</p>
            <p class="text-[11px] text-slate-500 truncate">facebook.com/nhatbao09</p>
          </div>
          <a
            href="https://www.facebook.com/nhatbao09"
            target="_blank"
            rel="noopener noreferrer"
            class="shrink-0 px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white font-semibold text-xs transition"
          >
            Nhắn Fanpage
          </a>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         UX SECTION 8: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM)
    ==================================================================== -->
    <section id="tin-tuc" class="space-y-5">
      <div class="ux-section-heading">
        <h2 class="text-base sm:text-lg lg:text-xl font-extrabold text-brand-primary uppercase tracking-tight">
          Tin Tức &amp; Kinh Nghiệm Thuê Xe
        </h2>
        <span class="text-xs text-slate-500 hidden sm:inline">Cẩm nang du lịch Đà Nẵng – Hội An – Huế</span>
      </div>

      <div id="blog-posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5"></div>
    </section>

  </main>

  <!-- =====================================================================
       UX BUILDER FOOTER
  ====================================================================== -->
  <footer class="bg-brand-dark text-slate-200 border-t border-white/10">
    <div class="ux-container py-9 sm:py-11">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 text-xs sm:text-sm">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5 bg-white/95 p-2 rounded-lg w-fit">
            <img
              src="https://lh3.googleusercontent.com/d/11h4oUrEkCYgzntBGxXPOz49lNdXidYCS=w300"
              data-drive-id="11h4oUrEkCYgzntBGxXPOz49lNdXidYCS"
              data-label="XE ĐÀ NẴNG HỘI AN"
              onerror="handleDriveImgError(this)"
              alt="Logo xedanangdihoian.com"
              class="h-9 w-auto max-w-[140px] object-contain"
            />
          </div>
          <p class="font-bold text-white text-sm">XE ĐÀ NẴNG ĐI HỘI AN</p>
          <p class="text-slate-300 text-xs leading-relaxed">
            Chuyên cho thuê xe tự lái Đà Nẵng - Hội An, thuê xe có tài xế 4 - 29 chỗ, Limousine, đưa đón sân bay và tour du lịch miền Trung trọn gói.
          </p>
        </div>

        <!-- Cột 2: Thông tin liên hệ -->
        <div class="space-y-2.5">
          <h3 class="text-white font-bold uppercase text-xs tracking-wider border-b border-white/15 pb-2">Thông Tin Liên Hệ</h3>
          <p class="text-xs text-slate-300 leading-relaxed">
            <strong class="text-white">Website:</strong> xedanangdihoian.com
          </p>
          <p class="text-xs text-slate-300 leading-relaxed">
            <strong class="text-white">Địa chỉ:</strong> 13 Trần Quang Khải, Hội An Đông, Đà Nẵng
          </p>
          <p class="text-xs text-slate-300">
            <strong class="text-white">Hotline / Zalo:</strong>
            <a href="tel:0901179555" class="text-amber-400 font-bold hover:underline">0901.179.555</a>
          </p>
          <p class="text-xs text-slate-300">
            <strong class="text-white">Fanpage:</strong>
            <a href="https://www.facebook.com/nhatbao09" target="_blank" rel="noopener noreferrer" class="text-amber-400 hover:underline">facebook.com/nhatbao09</a>
          </p>
        </div>

        <!-- Cột 3: Danh mục xe tự lái -->
        <div class="space-y-2">
          <h3 class="text-white font-bold uppercase text-xs tracking-wider border-b border-white/15 pb-2">Danh Mục Thuê Xe</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#section-tu-lai" onclick="filterCatalog('4-cho-tu-lai')" class="hover:text-amber-400 transition">• Thuê xe 4 chỗ tự lái Đà Nẵng</a></li>
            <li><a href="#section-tu-lai" onclick="filterCatalog('5-cho-tu-lai')" class="hover:text-amber-400 transition">• Thuê xe 5 chỗ tự lái gầm cao</a></li>
            <li><a href="#section-tu-lai" onclick="filterCatalog('7-cho-tu-lai')" class="hover:text-amber-400 transition">• Thuê xe 7 chỗ tự lái gia đình</a></li>
            <li><a href="#section-tu-lai" onclick="filterCatalog('xe-dien')" class="hover:text-amber-400 transition">• Thuê xe điện VinFast VF5, VF6, VF7</a></li>
            <li><a href="#section-co-tai" onclick="filterCatalog('co-tai')" class="hover:text-amber-400 transition">• Thuê xe có tài xế 4 - 29 chỗ &amp; Limousine</a></li>
          </ul>
        </div>

        <!-- Cột 4: Tuyến điểm phổ biến -->
        <div class="space-y-2">
          <h3 class="text-white font-bold uppercase text-xs tracking-wider border-b border-white/15 pb-2">Tuyến Điểm Phổ Biến</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="hover:text-amber-400 transition">• Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="hover:text-amber-400 transition">• Thuê xe đi Hội An – Cù Lao Chàm</a></li>
            <li><a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="hover:text-amber-400 transition">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
            <li><a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="hover:text-amber-400 transition">• Thuê xe đi Huế – Lăng Cô</a></li>
            <li><a href="#section-tuyen-diem" onclick="filterCatalog('tuyen-diem')" class="hover:text-amber-400 transition">• Thuê xe cưới hỏi / Sự kiện / Theo tháng</a></li>
          </ul>
        </div>
      </div>

      <div class="mt-8 pt-5 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-slate-400">
        <p>© 2026 xedanangdihoian.com – Dịch vụ Xe Đà Nẵng Đi Hội An. All rights reserved.</p>
        <p>13 Trần Quang Khải, Hội An Đông, Đà Nẵng • Hotline: 0901.179.555</p>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       (Tương thích mượt mà trên cả máy tính và điện thoại)
  ====================================================================== -->
  <div aria-label="Liên hệ nhanh" class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0901179555"
      target="_blank"
      rel="noopener noreferrer"
      title="Chat Zalo: 0901.179.555"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold pr-1">Zalo 0901.179.555</span>
    </a>

    <!-- Nút Facebook Fanpage -->
    <a
      href="https://www.facebook.com/nhatbao09"
      target="_blank"
      rel="noopener noreferrer"
      title="Fanpage Facebook Xe Đà Nẵng Đi Hội An"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <svg class="w-6 h-6 shrink-0" fill="currentColor" viewBox="0 0 24 24">
        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
      </svg>
      <span class="hidden sm:inline text-xs font-bold pr-1">Fanpage</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0901179555"
      title="Gọi Hotline: 0901.179.555"
      class="floating-btn-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
      </svg>
      <span class="hidden sm:inline text-xs font-bold pr-1">0901.179.555</span>
    </a>
  </div>

  <!-- =====================================================================
       MODAL XEM NHANH CHI TIẾT XE / TUYẾN ĐIỂM (FLATSOME QUICK VIEW)
  ====================================================================== -->
  <div id="quick-view-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-slate-900/60 backdrop-blur-xs">
    <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl border border-slate-200 animate-fadeIn">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-slate-50">
        <span class="text-xs font-bold uppercase tracking-wider text-brand-primary">Chi Tiết Xe &amp; Dịch Vụ</span>
        <button type="button" onclick="closeQuickView()" class="p-1 rounded-lg hover:bg-slate-200 text-slate-600">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="quick-view-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL ĐỌC BÀI VIẾT TIN TỨC
  ====================================================================== -->
  <div id="article-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-slate-900/60 backdrop-blur-xs">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] flex flex-col overflow-hidden shadow-2xl border border-slate-200">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-slate-50 shrink-0">
        <span class="text-xs font-bold uppercase tracking-wider text-brand-primary">Cẩm Nang Du Lịch &amp; Thuê Xe</span>
        <button type="button" onclick="closeArticleModal()" class="p-1 rounded-lg hover:bg-slate-200 text-slate-600">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="article-modal-body" class="p-4 sm:p-6 overflow-y-auto space-y-3 text-sm text-slate-700 leading-relaxed"></div>
    </div>
  </div>

  <!-- =====================================================================
       SLIDE-OVER GIỎ ĐẶT XE (CART DRAWER CHUẨN FLATSOME)
  ====================================================================== -->
  <div id="cart-overlay" onclick="toggleCartDrawer(false)" class="fixed inset-0 bg-slate-900/50 z-50 hidden backdrop-blur-xs"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[330px] max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
    <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-primary text-white shrink-0">
      <span class="font-bold text-sm uppercase tracking-wide">Danh Sách Xe Đã Chọn</span>
      <button type="button" onclick="toggleCartDrawer(false)" class="p-1.5 rounded-lg hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3 shrink-0">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-600">Tạm tính:</span>
        <span id="cart-total-price" class="font-extrabold text-base text-brand-accent">0₫</span>
      </div>
      <button type="button" onclick="proceedCartToQuote()" class="w-full py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition">
        Xác Nhận Gửi Yêu Cầu Đặt Xe
      </button>
    </div>
  </aside>

  <!-- Toast thông báo gọn nhẹ -->
  <div id="toast-box" class="fixed bottom-4 left-4 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-xl border border-white/10"></div>

  <!-- =====================================================================
       JAVASCRIPT: DỮ LIỆU XE, RENDER FLATSOME GRID, BANNER 3S, GIỎ HÀNG & LỌC
  ====================================================================== -->
  <script>
    /**
     * Hàm chuyển đổi Google Drive File ID sang URL ảnh trực tiếp + fallback đa tầng
     * Đảm bảo ảnh thực tế từ Google Drive luôn hiển thị sắc nét, không bị lỗi link /view
     */
    function getDriveImgUrl(driveId, width = 800) {
      return `https://lh3.googleusercontent.com/d/${driveId}=w${width}`;
    }

    function handleDriveImgError(imgEl) {
      const id = imgEl.getAttribute('data-drive-id');
      const label = imgEl.getAttribute('data-label') || 'XE ĐÀ NẴNG HỘI AN';
      const step = parseInt(imgEl.getAttribute('data-err-step') || '0', 10);

      if (step === 0 && id) {
        imgEl.setAttribute('data-err-step', '1');
        imgEl.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
        return;
      }
      if (step === 1 && id) {
        imgEl.setAttribute('data-err-step', '2');
        imgEl.src = `https://drive.google.com/uc?export=view&id=${id}`;
        return;
      }
      // Fallback cuối cùng bằng SVG vector sắc nét nếu Drive chặn quyền xem
      imgEl.onerror = null;
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="600" height="380" viewBox="0 0 600 380">
        <rect width="600" height="380" fill="#0F4C5C"/>
        <circle cx="300" cy="165" r="56" fill="#D97706" opacity="0.22"/>
        <path d="M180 210 L215 160 L385 160 L420 210 L440 215 L440 245 L160 245 L160 215 Z" fill="#ffffff" opacity="0.92"/>
        <circle cx="220" cy="248" r="24" fill="#1e293b" stroke="#D97706" stroke-width="5"/>
        <circle cx="380" cy="248" r="24" fill="#1e293b" stroke="#D97706" stroke-width="5"/>
        <text x="300" y="305" font-family="Arial, sans-serif" font-size="18" font-weight="bold" fill="#ffffff" text-anchor="middle">${label.replace(/[<>&'"]/g, '')}</text>
        <text x="300" y="330" font-family="Arial, sans-serif" font-size="13" fill="#FCD34D" text-anchor="middle">xedanangdihoian.com • 0901.179.555</text>
      </svg>`;
      imgEl.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
    }

    /**
     * Dữ liệu đầy đủ tất cả các dòng xe tự lái, xe có tài xế và tuyến điểm theo đúng danh mục & ảnh Drive
     */
    const CATALOG_ITEMS = [
      // ================= 1. THUÊ XE 4 CHỖ TỰ LÁI =================
      {
        id: 'vios-2021',
        name: 'XE VIOS 2021 AT',
        section: 'tu-lai',
        categories: ['tu-lai', '4-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        originalPrice: 750000,
        salePrice: 650000,
        unit: '/ngày',
        discountPercent: 13,
        transmission: 'Số tự động (AT) / Có bản số sàn',
        seats: '4 chỗ ngồi',
        fuel: 'Xăng • Tiết kiệm nhiên liệu',
        desc: 'Toyota Vios 2021 số tự động đời mới, điều hòa mát sâu, cốp rộng, vận hành bền bỉ cực kỳ phù hợp chạy Đà Nẵng – Hội An.'
      },
      {
        id: 'cerato-2020',
        name: 'XE KIA CERATO 2020 AT',
        section: 'tu-lai',
        categories: ['tu-lai', '4-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        originalPrice: 850000,
        salePrice: 750000,
        unit: '/ngày',
        discountPercent: 12,
        transmission: 'Số tự động (AT)',
        seats: '4 - 5 chỗ ngồi',
        fuel: 'Xăng',
        desc: 'Kia Cerato 2020 kiểu dáng thể thao trẻ trung, nội thất da sang trọng, cửa sổ trời, màn hình giải trí Apple CarPlay.'
      },
      {
        id: 'mazda3-2019',
        name: 'XE MAZDA 3 2019',
        section: 'tu-lai',
        categories: ['tu-lai', '4-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        originalPrice: 850000,
        salePrice: 750000,
        unit: '/ngày',
        discountPercent: 12,
        transmission: 'Số tự động (AT)',
        seats: '4 - 5 chỗ ngồi',
        fuel: 'Xăng SkyActiv',
        desc: 'Mazda 3 2019 thiết kế KODO lịch lãm, cảm giác lái đầm chắc, cách âm tốt, giao xe tận nơi miễn phí tại Đà Nẵng & Hội An.'
      },
      {
        id: 'elantra-2020',
        name: 'XE ELANTRA 2020 AT',
        section: 'tu-lai',
        categories: ['tu-lai', '4-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        originalPrice: 850000,
        salePrice: 750000,
        unit: '/ngày',
        discountPercent: 12,
        transmission: 'Số tự động (AT)',
        seats: '4 - 5 chỗ ngồi',
        fuel: 'Xăng',
        desc: 'Hyundai Elantra 2020 số tự động rộng rãi, trang bị cảm biến quanh xe, camera lùi sắc nét, phù hợp gia đình nhỏ du lịch.'
      },

      // ================= 2. THUÊ XE 5 CHỖ TỰ LÁI =================
      {
        id: 'peugeot-3008-2020',
        name: 'XE PEUGEOT 3008 2020',
        section: 'tu-lai',
        categories: ['tu-lai', '5-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        originalPrice: 1250000,
        salePrice: 1050000,
        unit: '/ngày',
        discountPercent: 16,
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ SUV châu Âu',
        fuel: 'Xăng Turbo',
        desc: 'Peugeot 3008 2020 SUV phong cách Pháp sang trọng, khoang lái i-Cockpit hiện đại, gầm cao thoáng đãng chinh phục mọi cung đường.'
      },
      {
        id: 'cx5-2021',
        name: 'XE CX5 2021',
        section: 'tu-lai',
        categories: ['tu-lai', '5-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        originalPrice: 1150000,
        salePrice: 990000,
        unit: '/ngày',
        discountPercent: 14,
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ CUV',
        fuel: 'Xăng',
        desc: 'Mazda CX-5 2021 gầm cao 5 chỗ rộng rãi, loa Bose cao cấp, cốp điện thông minh, rất được ưa chuộng khi đi Bà Nà & Huế.'
      },
      {
        id: 'mazda-cx3-2023',
        name: 'XE MAZDA CX-3 2023',
        section: 'tu-lai',
        categories: ['tu-lai', '5-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        originalPrice: 980000,
        salePrice: 850000,
        unit: '/ngày',
        discountPercent: 13,
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ gầm cao',
        fuel: 'Xăng',
        desc: 'Mazda CX-3 đời 2023 xe mới keng, gầm cao linh hoạt trong phố cổ Hội An lẫn đường trường Đà Nẵng, tiết kiệm nhiên liệu.'
      },
      {
        id: 'kia-sonet-2023',
        name: 'XE KIA SONET 2023',
        section: 'tu-lai',
        categories: ['tu-lai', '5-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        originalPrice: 920000,
        salePrice: 800000,
        unit: '/ngày',
        discountPercent: 13,
        transmission: 'Số tự động (AT)',
        seats: '5 chỗ SUV đô thị',
        fuel: 'Xăng',
        desc: 'Kia Sonet 2023 gầm cao gọn gàng, dễ dàng xoay trở, trang bị đề nổ từ xa, màn hình giải trí lớn, nội thất mới sạch sẽ.'
      },

      // ================= 3. THUÊ XE 7 CHỖ TỰ LÁI =================
      {
        id: 'sedona-2019',
        name: 'XE SEDONA 2019',
        section: 'tu-lai',
        categories: ['tu-lai', '7-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        originalPrice: 1500000,
        salePrice: 1300000,
        unit: '/ngày',
        discountPercent: 13,
        transmission: 'Số tự động (AT)',
        seats: '7 chỗ MPV cỡ lớn',
        fuel: 'Dầu Diesel cực tiết kiệm',
        desc: 'Kia Sedona 2019 cửa lùa điện tự động, khoang hành khách thương gia rộng rãi, chứa được nhiều vali cho cả gia đình.'
      },
      {
        id: 'xpander-2022',
        name: 'XE XPANDER 2022 AT',
        section: 'tu-lai',
        categories: ['tu-lai', '7-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        originalPrice: 950000,
        salePrice: 800000,
        unit: '/ngày',
        discountPercent: 16,
        transmission: 'Số tự động (AT) / Có bản số sàn',
        seats: '7 chỗ gia đình',
        fuel: 'Xăng',
        desc: 'Mitsubishi Xpander 2022 AT mẫu xe 7 chỗ quốc dân, gầm cao, điều hòa 2 giàn lạnh mát sâu, chi phí thuê cực kỳ hợp lý.'
      },
      {
        id: 'carnival-2022',
        name: 'XE CARNIVAL 2022',
        section: 'tu-lai',
        categories: ['tu-lai', '7-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        originalPrice: 2200000,
        salePrice: 1850000,
        unit: '/ngày',
        discountPercent: 16,
        transmission: 'Số tự động (AT)',
        seats: '7 chỗ VIP hạng sang',
        fuel: 'Dầu Smartstream',
        desc: 'Kia Carnival 2022 đẳng cấp SUV đô thị cỡ lớn, ghế VIP êm ái, cửa lùa điện, camera 360 độ, trải nghiệm sang trọng bậc nhất.'
      },
      {
        id: 'sorento-2021',
        name: 'XE KIA SORENTO 2021',
        section: 'tu-lai',
        categories: ['tu-lai', '7-cho-tu-lai', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        originalPrice: 1350000,
        salePrice: 1150000,
        unit: '/ngày',
        discountPercent: 15,
        transmission: 'Số tự động (AT)',
        seats: '7 chỗ SUV',
        fuel: 'Dầu / Xăng',
        desc: 'Kia Sorento 2021 thế hệ mới mạnh mẽ, an toàn vượt trội, nội thất cao cấp, phù hợp hành trình dài Đà Nẵng – Hội An – Huế.'
      },

      // ================= 4. THUÊ XE ĐIỆN (VINFAST VF5, VF6, VF7...) =================
      {
        id: 'vinfast-vf5',
        name: 'Vinfast VF5',
        section: 'tu-lai',
        categories: ['tu-lai', 'xe-dien', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        originalPrice: 750000,
        salePrice: 650000,
        unit: '/ngày',
        discountPercent: 13,
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ SUV cỡ A',
        fuel: 'Thuần điện • Miễn phí sạc trạm V-Green',
        desc: 'VinFast VF5 Plus vận hành êm ái không mùi xăng, tăng tốc mượt mà, tiết kiệm tối đa chi phí nhiên liệu khi khám phá Đà Nẵng – Hội An.'
      },
      {
        id: 'vinfast-vf6',
        name: 'Vinfast VF6',
        section: 'tu-lai',
        categories: ['tu-lai', 'xe-dien', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        originalPrice: 950000,
        salePrice: 820000,
        unit: '/ngày',
        discountPercent: 14,
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ B-SUV',
        fuel: 'Thuần điện • Quãng đường ~400km',
        desc: 'VinFast VF6 thiết kế hiện đại, màn hình giải trí 12.9 inch, trợ lý ảo thông minh, không gian nội thất rộng rãi cho gia đình.'
      },
      {
        id: 'vinfast-vf7',
        name: 'Vinfast VF7',
        section: 'tu-lai',
        categories: ['tu-lai', 'xe-dien', 'so-san-tu-dong'],
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        originalPrice: 1200000,
        salePrice: 1020000,
        unit: '/ngày',
        discountPercent: 15,
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ C-SUV thể thao',
        fuel: 'Thuần điện • Hiệu suất cao',
        desc: 'VinFast VF7 ngoại hình cá tính sang trọng, công nghệ hỗ trợ lái ADAS tiên tiến, vận hành đầm chắc và êm ái trên mọi cung đường.'
      },

      // ================= 5. THUÊ XE CÓ TÀI XẾ =================
      {
        id: 'xe-4-cho-co-tai',
        name: 'Thuê xe 4 chỗ có tài',
        section: 'co-tai',
        categories: ['co-tai'],
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        originalPrice: 300000,
        salePrice: 250000,
        unit: '/lượt',
        discountPercent: 17,
        transmission: 'Tài xế riêng phục vụ',
        seats: 'Tối đa 3 - 4 khách',
        fuel: 'Đã bao gồm xăng xe & phí cầu đường',
        desc: 'Dịch vụ xe 4 chỗ đời mới (Vios, Accent, Mazda 3, Cerato) kèm tài xế lịch sự, đúng giờ, đón tận nơi sân bay & khách sạn.'
      },
      {
        id: 'xe-7-cho-co-tai',
        name: 'Thuê xe 7 chỗ có tài',
        section: 'co-tai',
        categories: ['co-tai'],
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        originalPrice: 360000,
        salePrice: 300000,
        unit: '/lượt',
        discountPercent: 17,
        transmission: 'Tài xế riêng phục vụ',
        seats: 'Tối đa 6 - 7 khách',
        fuel: 'Đã bao gồm xăng xe & phí cầu đường',
        desc: 'Xe 7 chỗ rộng rãi (Xpander, Innova, Fortuner, Carnival) kèm tài xế bản địa nhiệt tình, hỗ trợ hành lý chu đáo.'
      },
      {
        id: 'xe-16-cho',
        name: 'Thuê xe 16 chỗ',
        section: 'co-tai',
        categories: ['co-tai'],
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        originalPrice: 550000,
        salePrice: 450000,
        unit: '/lượt',
        discountPercent: 18,
        transmission: 'Tài xế chuyên tuyến du lịch',
        seats: 'Ford Transit / Hyundai Solati 16 chỗ',
        fuel: 'Đã bao gồm nhiên liệu & bến bãi',
        desc: 'Xe 16 chỗ Ford Transit & Hyundai Solati đời mới trần cao thoáng mát, ghế ngả êm ái cho đoàn gia đình, công ty.'
      },
      {
        id: 'xe-29-cho',
        name: 'Thuê xe 29 chỗ',
        section: 'co-tai',
        categories: ['co-tai'],
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        originalPrice: 1400000,
        salePrice: 1200000,
        unit: '/chuyến',
        discountPercent: 14,
        transmission: 'Lái xe du lịch kinh nghiệm',
        seats: 'Thaco Town / Hyundai Universe 29 chỗ',
        fuel: 'Trọn gói nhiên liệu, cầu đường',
        desc: 'Xe 29 chỗ bầu hơi êm ái, hầm chứa hành lý cực rộng, âm thanh karaoke giải trí, chuyên phục vụ đoàn tour & sự kiện.'
      },
      {
        id: 'xe-limousine-cao-cap',
        name: 'Thuê xe Limousine cao cấp',
        section: 'co-tai',
        categories: ['co-tai'],
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        originalPrice: 1100000,
        salePrice: 950000,
        unit: '/chuyến',
        discountPercent: 14,
        transmission: 'Tài xế VIP chuẩn 5 sao',
        seats: 'DCar Limousine 9 - 11 ghế massage',
        fuel: 'Trọn gói nước suối, wifi, khăn lạnh',
        desc: 'Dòng xe DCar Limousine VIP ghế thương gia bọc da cao cấp, tích hợp massage, cổng sạc USB, wifi tốc độ cao.'
      },

      // ================= 6. DỊCH VỤ & TUYẾN ĐIỂM =================
      {
        id: 'dua-don-san-bay',
        name: 'Đưa đón sân bay Đà Nẵng',
        section: 'tuyen-diem',
        categories: ['tuyen-diem'],
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        originalPrice: 300000,
        salePrice: 250000,
        unit: '/lượt',
        discountPercent: 17,
        transmission: 'Đón đúng giờ tại sảnh ga đến',
        seats: 'Xe 4 - 7 - 16 chỗ theo yêu cầu',
        fuel: 'Miễn phí chờ sân bay nếu trễ chuyến',
        desc: 'Tài xế cầm bảng tên đón tận sảnh Sân bay Quốc tế Đà Nẵng đi Hội An hoặc trung tâm thành phố, không lo trễ chuyến.'
      },
      {
        id: 'hoi-an-cu-lao-cham',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        section: 'tuyen-diem',
        categories: ['tuyen-diem'],
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        originalPrice: 320000,
        salePrice: 270000,
        unit: '/lượt',
        discountPercent: 16,
        transmission: '1 chiều hoặc 2 chiều linh hoạt',
        seats: 'Đa dạng 4 - 29 chỗ',
        fuel: 'Trọn gói phí cầu đường',
        desc: 'Đưa đón tận nơi từ Đà Nẵng đi Phố cổ Hội An, Rừng Dừa Bảy Mẫu và Cảng Cửa Đại đi đảo Cù Lao Chàm giá ưu đãi.'
      },
      {
        id: 'ba-na-nui-than-tai',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        section: 'tuyen-diem',
        categories: ['tuyen-diem'],
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        originalPrice: 500000,
        salePrice: 400000,
        unit: '/lượt',
        discountPercent: 20,
        transmission: 'Phục vụ 1 chiều hoặc khứ hồi trong ngày',
        seats: 'Xe riêng đời mới điều hòa mát lạnh',
        fuel: 'Trọn gói không phát sinh phụ phí',
        desc: 'Xe riêng đưa đón tận khách sạn Đà Nẵng / Hội An đi Khu du lịch Bà Nà Hills và Suối khoáng nóng Núi Thần Tài.'
      },
      {
        id: 'hue-lang-co',
        name: 'Thuê xe đi Huế – Lăng Cô',
        section: 'tuyen-diem',
        categories: ['tuyen-diem'],
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        originalPrice: 1150000,
        salePrice: 950000,
        unit: '/chuyến',
        discountPercent: 17,
        transmission: 'Hỗ trợ dừng chụp ảnh đèo Hải Vân',
        seats: 'Xe 4 - 7 - 16 chỗ đời mới',
        fuel: 'Đã bao gồm phí hầm Hải Vân / đèo',
        desc: 'Hành trình Đà Nẵng / Hội An đi Vịnh Lăng Cô, Đầm Lập An, Đại Nội Huế, kết hợp tham quan đèo Hải Vân hùng vĩ.'
      },
      {
        id: 'xe-cuoi-hoi-su-kien',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        section: 'tuyen-diem',
        categories: ['tuyen-diem'],
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        originalPrice: 1500000,
        salePrice: 1250000,
        unit: '/gói',
        discountPercent: 17,
        transmission: 'Xe hoa sang trọng + xe đưa họ',
        seats: 'Mazda 3, Camry, Mercedes, 16-29 chỗ',
        fuel: 'Hỗ trợ trang trí hoa cưới theo yêu cầu',
        desc: 'Cho thuê xe rước dâu, xe đưa đón họ hàng, xe phục vụ hội nghị sự kiện tại Đà Nẵng – Hội An đúng giờ, sang trọng.'
      },
      {
        id: 'thue-xe-theo-thang',
        name: 'Thuê xe theo tháng',
        section: 'tuyen-diem',
        categories: ['tuyen-diem'],
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        originalPrice: 16500000,
        salePrice: 14500000,
        unit: '/tháng',
        discountPercent: 12,
        transmission: 'Tự lái hoặc kèm tài xế dài hạn',
        seats: '4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast',
        fuel: 'Xuất hóa đơn VAT đầy đủ cho doanh nghiệp',
        desc: 'Hợp đồng cho thuê xe theo tháng dài hạn dành cho chuyên gia, doanh nghiệp, dự án tại Đà Nẵng & Quảng Nam với mức giá chiết khấu cao.'
      }
    ];

    /**
     * Dữ liệu bài viết tin tức trang chủ
     */
    const BLOG_POSTS = [
      {
        id: 'post-1',
        title: 'Kinh Nghiệm Thuê Xe Tự Lái Đà Nẵng Đi Hội An Tiết Kiệm & An Toàn Nhất',
        date: '12/12/2026',
        category: 'Kinh nghiệm thuê xe',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        excerpt: 'Tổng hợp thủ tục cần chuẩn bị, cách kiểm tra xe khi nhận và bảng giá thuê xe tự lái 4 - 7 chỗ mới nhất tại Đà Nẵng – Hội An.',
        content: `
          <p>Khoảng cách từ trung tâm Đà Nẵng hoặc Sân bay Quốc tế Đà Nẵng vào Phố cổ Hội An chỉ khoảng 28 - 30km, đường ven biển Võ Nguyên Giáp – Trường Sa – Lạc Long Quân cực kỳ đẹp và dễ lái.</p>
          <p><strong>1. Thủ tục thuê xe tự lái đơn giản:</strong> Quý khách chỉ cần chuẩn bị CCCD gắn chip (hoặc Passport) và Giấy phép lái xe hạng B1/B2 hợp lệ. Tại <strong>xedanangdihoian.com</strong>, chúng tôi hỗ trợ giao xe tận nơi miễn phí tại sân bay hoặc khách sạn.</p>
          <p><strong>2. Kiểm tra xe trước khi khởi hành:</strong> Nên quay video 1 vòng quanh thân xe, kiểm tra lốp, mức nhiên liệu và hệ thống điều hòa để yên tâm suốt hành trình.</p>
          <p>Liên hệ ngay Hotline/Zalo <strong>0901.179.555</strong> để được giữ dòng xe đời mới nhất với giá ưu đãi.</p>
        `
      },
      {
        id: 'post-2',
        title: 'Bảng Giá Thuê Xe Có Tài Xế Đưa Đón Sân Bay Đà Nẵng Đi Hội An Trọn Gói',
        date: '08/12/2026',
        category: 'Bảng giá tuyến điểm',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        excerpt: 'Cập nhật giá cước xe riêng 4 chỗ, 7 chỗ, 16 chỗ và Limousine đưa đón tận nơi từ sân bay Đà Nẵng về khách sạn Hội An chỉ từ 250.000đ.',
        content: `
          <p>Nếu bạn đi cùng gia đình có trẻ nhỏ hoặc mang theo nhiều hành lý, lựa chọn thuê xe riêng có tài xế đón tại Sân bay Đà Nẵng về Hội An là giải pháp thoải mái và tiết kiệm nhất.</p>
          <p><strong>Ưu điểm vượt trội tại xedanangdihoian.com:</strong></p>
          <ul class="list-disc pl-5 space-y-1">
            <li>Giá trọn gói chỉ từ <strong>250.000₫/xe 4 chỗ</strong> và <strong>300.000₫/xe 7 chỗ</strong>.</li>
            <li>Tài xế theo dõi chuyến bay thực tế, miễn phí thời gian chờ nếu máy bay delay.</li>
            <li>Đưa đón tận cửa khách sạn, homestay hoặc resort tại Hội An Đông, Cửa Đại, An Bàng.</li>
          </ul>
        `
      },
      {
        id: 'post-3',
        title: 'Trải Nghiệm Thuê Xe Điện VinFast VF5, VF6, VF7 Vi Vu Đà Nẵng – Hội An – Huế',
        date: '02/12/2026',
        category: 'Xe điện VinFast',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Xu hướng thuê xe điện tự lái VinFast giúp tiết kiệm đến 500.000đ chi phí nhiên liệu mỗi ngày, vận hành êm ái và thân thiện môi trường.',
        content: `
          <p>Hệ thống trạm sạc nhanh VinFast phủ sóng dày đặc dọc tuyến biển Đà Nẵng – Hội An – Lăng Cô – Huế giúp việc thuê xe điện tự lái trở nên vô cùng thuận tiện.</p>
          <p>Các dòng xe <strong>VinFast VF5, VF6, VF7</strong> tại <strong>13 Trần Quang Khải, Hội An Đông</strong> luôn được sạc đầy pin trước khi bàn giao, khoang nội thất không mùi xăng, tích hợp trợ lý ảo tiếng Việt thông minh giúp chuyến du lịch của gia đình thêm trọn vẹn.</p>
        `
      }
    ];

    let activeCategory = 'all';
    let searchKeyword = '';
    let cart = [];
    let currentBannerIndex = 0;
    let bannerTimer = null;

    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + '₫';
    }

    /**
     * Render thẻ sản phẩm chuẩn phong cách Flatsome (.product-small)
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome
     * - Giá gốc gạch ngang + giá khuyến mãi nổi bật
     * - Badge % giảm giá ở góc trái bên trên
     */
    function createProductCardHTML(item) {
      const imgUrl = getDriveImgUrl(item.driveId, 600);
      return `
        <article class="product-small group bg-white border border-slate-200/90 rounded-lg overflow-hidden shadow-2xs hover:shadow-md hover:border-brand-accent/60 transition flex flex-col justify-between">
          <div>
            <!-- Khung ảnh sản phẩm + Badge % giảm giá góc trái bên trên -->
            <div class="relative aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openQuickView('${item.id}')">
              <span class="absolute top-0 left-0 z-10 bg-brand-accent text-white text-[10.5px] sm:text-[11px] font-bold px-2 py-0.5 rounded-br-lg shadow-xs">
                -${item.discountPercent}%
              </span>
              <img
                src="${imgUrl}"
                data-drive-id="${item.driveId}"
                data-label="${item.name}"
                onerror="handleDriveImgError(this)"
                alt="${item.name}"
                loading="lazy"
                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-300"
              />
            </div>

            <!-- Thông tin tên sản phẩm chữ nhỏ chuẩn Flatsome & giá -->
            <div class="p-2.5 sm:p-3 space-y-1">
              <p class="text-[10px] uppercase tracking-wider text-slate-400 truncate">${item.categoryLabel}</p>
              <h3
                onclick="openQuickView('${item.id}')"
                title="${item.name}"
                class="text-[12.5px] sm:text-[13.5px] font-semibold text-slate-800 hover:text-brand-accent leading-snug line-clamp-2 min-h-[2.45em] cursor-pointer transition"
              >
                ${item.name}
              </h3>

              <!-- Giá & giảm giá chuẩn Flatsome -->
              <div class="pt-0.5 flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <span class="text-[11px] text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
                <span class="text-[13px] sm:text-[14.5px] font-extrabold text-brand-accent">
                  ${formatVND(item.salePrice)}<span class="text-[10.5px] font-medium text-slate-500">${item.unit}</span>
                </span>
              </div>
            </div>
          </div>

          <!-- Nút hành động gọn đẹp trên 2 cột mobile -->
          <div class="px-2.5 pb-2.5 sm:px-3 sm:pb-3 pt-1 flex items-center gap-1.5">
            <button
              type="button"
              onclick="addToCart('${item.id}')"
              class="flex-1 py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-accent text-white font-semibold text-[11px] sm:text-xs transition text-center"
            >
              Đặt xe
            </button>
            <button
              type="button"
              onclick="openQuickView('${item.id}')"
              class="py-1.5 px-2 rounded bg-slate-100 hover:bg-slate-200 text-slate-700 font-medium text-[11px] sm:text-xs transition"
            >
              Chi tiết
            </button>
          </div>
        </article>
      `;
    }

    /**
     * Render toàn bộ danh sách sản phẩm theo bộ lọc danh mục & từ khóa tìm kiếm
     */
    function renderCatalog() {
      const gridTuLai = document.getElementById('grid-tu-lai');
      const gridCoTai = document.getElementById('grid-co-tai');
      const gridTuyenDiem = document.getElementById('grid-tuyen-diem');

      const secTuLai = document.getElementById('section-tu-lai');
      const secCoTai = document.getElementById('section-co-tai');
      const secTuyenDiem = document.getElementById('section-tuyen-diem');

      const kw = searchKeyword.trim().toLowerCase();

      const filtered = CATALOG_ITEMS.filter(item => {
        const matchCat = activeCategory === 'all' || item.categories.includes(activeCategory);
        const matchSearch =
          !kw ||
          item.name.toLowerCase().includes(kw) ||
          item.categoryLabel.toLowerCase().includes(kw) ||
          item.desc.toLowerCase().includes(kw);
        return matchCat && matchSearch;
      });

      const tuLaiItems = filtered.filter(i => i.section === 'tu-lai');
      const coTaiItems = filtered.filter(i => i.section === 'co-tai');
      const tuyenDiemItems = filtered.filter(i => i.section === 'tuyen-diem');

      gridTuLai.innerHTML = tuLaiItems.map(createProductCardHTML).join('');
      gridCoTai.innerHTML = coTaiItems.map(createProductCardHTML).join('');
      gridTuyenDiem.innerHTML = tuyenDiemItems.map(createProductCardHTML).join('');

      secTuLai.style.display = tuLaiItems.length ? 'block' : 'none';
      secCoTai.style.display = coTaiItems.length ? 'block' : 'none';
      secTuyenDiem.style.display = tuyenDiemItems.length ? 'block' : 'none';

      // Thanh trạng thái lọc
      const statusBar = document.getElementById('filter-status-bar');
      const statusText = document.getElementById('filter-status-text');
      if (activeCategory !== 'all' || kw) {
        statusBar.classList.remove('hidden');
        statusBar.classList.add('flex');
        const catNames = {
          'all': 'Tất cả',
          'tu-lai': 'Thuê xe tự lái',
          '4-cho-tu-lai': 'Thuê xe 4 chỗ tự lái',
          '5-cho-tu-lai': 'Thuê xe 5 chỗ tự lái',
          '7-cho-tu-lai': 'Thuê xe 7 chỗ tự lái',
          'xe-dien': 'Thuê xe điện VinFast',
          'so-san-tu-dong': 'Thuê xe số sàn / Số tự động',
          'co-tai': 'Thuê xe có tài xế',
          'tuyen-diem': 'Dịch vụ & Tuyến điểm'
        };
        statusText.textContent = `Đang hiển thị ${filtered.length} kết quả (${catNames[activeCategory] || 'Tất cả'}${kw ? ` • Từ khóa: "${searchKeyword}"` : ''})`;
      } else {
        statusBar.classList.add('hidden');
        statusBar.classList.remove('flex');
      }

      // Cập nhật trạng thái active cho các nút pill danh mục
      document.querySelectorAll('.cat-pill').forEach(btn => {
        const isMatch = btn.getAttribute('data-cat-btn') === activeCategory;
        if (isMatch) {
          btn.classList.add('bg-brand-primary', 'text-white');
          btn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
        } else {
          btn.classList.remove('bg-brand-primary', 'text-white');
          btn.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
        }
      });
    }

    function filterCatalog(cat) {
      activeCategory = cat;
      renderCatalog();
    }

    function resetFilter() {
      activeCategory = 'all';
      searchKeyword = '';
      const searchInput = document.getElementById('global-search-input');
      if (searchInput) searchInput.value = '';
      renderCatalog();
    }

    function handleLiveSearch(val) {
      searchKeyword = val;
      renderCatalog();
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      renderCatalog();
      const firstVisible = document.querySelector('.catalog-section[style*="block"]');
      if (firstVisible) {
        firstVisible.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    /**
     * Render danh mục bài viết tin tức trang chủ
     */
    function renderBlogPosts() {
      const container = document.getElementById('blog-posts-grid');
      container.innerHTML = BLOG_POSTS.map(post => `
        <article class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-2xs hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div onclick="openArticleModal('${post.id}')" class="aspect-[16/9] bg-slate-100 overflow-hidden cursor-pointer">
              <img
                src="${getDriveImgUrl(post.driveId, 700)}"
                data-drive-id="${post.driveId}"
                data-label="${post.category}"
                onerror="handleDriveImgError(this)"
                alt="${post.title}"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-4 space-y-2">
              <div class="flex items-center justify-between text-[11px] text-slate-400">
                <span class="font-semibold text-brand-accent">${post.category}</span>
                <span>${post.date}</span>
              </div>
              <h3 onclick="openArticleModal('${post.id}')" class="text-sm font-bold text-slate-800 hover:text-brand-primary leading-snug line-clamp-2 cursor-pointer">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed line-clamp-3">
                ${post.excerpt}
              </p>
            </div>
          </div>
          <div class="px-4 pb-4">
            <button type="button" onclick="openArticleModal('${post.id}')" class="text-xs font-bold text-brand-primary hover:text-brand-accent transition">
              Đọc chi tiết →
            </button>
          </div>
        </article>
      `).join('');
    }

    /**
     * Banner tự trượt 3 giây (3000ms)
     */
    function goToBannerSlide(index) {
      const slides = [
        document.getElementById('hero-slide-0'),
        document.getElementById('hero-slide-1')
      ];
      const dots = [
        document.getElementById('banner-dot-0'),
        document.getElementById('banner-dot-1')
      ];
      currentBannerIndex = (index + slides.length) % slides.length;

      slides.forEach((slide, i) => {
        if (i === currentBannerIndex) {
          slide.classList.remove('opacity-0', 'z-0', 'pointer-events-none');
          slide.classList.add('opacity-100', 'z-10');
        } else {
          slide.classList.remove('opacity-100', 'z-10');
          slide.classList.add('opacity-0', 'z-0', 'pointer-events-none');
        }
      });

      dots.forEach((dot, i) => {
        if (i === currentBannerIndex) {
          dot.classList.remove('w-2.5', 'bg-white/60');
          dot.classList.add('w-6', 'bg-brand-accent');
        } else {
          dot.classList.remove('w-6', 'bg-brand-accent');
          dot.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function nextBannerSlide() {
      goToBannerSlide(currentBannerIndex + 1);
      restartBannerAutoplay();
    }

    function prevBannerSlide() {
      goToBannerSlide(currentBannerIndex - 1);
      restartBannerAutoplay();
    }

    function restartBannerAutoplay() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        goToBannerSlide(currentBannerIndex + 1);
      }, 3000);
    }

    /**
     * Quick View Modal chi tiết xe
     */
    function openQuickView(itemId) {
      const item = CATALOG_ITEMS.find(x => x.id === itemId);
      if (!item) return;

      const body = document.getElementById('quick-view-body');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-6 items-center">
          <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[16/11]">
            <span class="absolute top-0 left-0 z-10 bg-brand-accent text-white text-xs font-bold px-2.5 py-0.5 rounded-br-lg">-${item.discountPercent}%</span>
            <img
              src="${getDriveImgUrl(item.driveId, 800)}"
              data-drive-id="${item.driveId}"
              data-label="${item.name}"
              onerror="handleDriveImgError(this)"
              alt="${item.name}"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="space-y-2.5">
            <span class="text-[11px] font-bold uppercase tracking-wider text-brand-accent">${item.categoryLabel}</span>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-xs text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
              <span class="text-lg font-extrabold text-brand-accent">${formatVND(item.salePrice)}<span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
            </div>
            <p class="text-xs text-slate-600 leading-relaxed">${item.desc}</p>
            <ul class="text-xs text-slate-700 space-y-1 bg-slate-50 p-2.5 rounded-lg border border-slate-200">
              <li><strong>Hộp số / Hình thức:</strong> ${item.transmission}</li>
              <li><strong>Sức chứa:</strong> ${item.seats}</li>
              <li><strong>Nhiên liệu / Gói:</strong> ${item.fuel}</li>
            </ul>
            <div class="pt-2 flex flex-wrap gap-2">
              <button type="button" onclick="addToCart('${item.id}'); closeQuickView();" class="flex-1 py-2.5 px-3 rounded-lg bg-brand-primary hover:bg-brand-accent text-white font-bold text-xs transition">
                Thêm Vào Giỏ Đặt Xe
              </button>
              <a href="https://zalo.me/0901179555" target="_blank" rel="noopener noreferrer" class="py-2.5 px-3 rounded-lg bg-[#0068FF] hover:bg-blue-600 text-white font-bold text-xs transition">
                Chat Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('quick-view-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeQuickView() {
      const modal = document.getElementById('quick-view-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * Modal đọc tin tức
     */
    function openArticleModal(postId) {
      const post = BLOG_POSTS.find(p => p.id === postId);
      if (!post) return;
      const body = document.getElementById('article-modal-body');
      body.innerHTML = `
        <span class="inline-block text-xs font-bold text-brand-accent">${post.category} • ${post.date}</span>
        <h3 class="text-lg font-extrabold text-brand-primary leading-snug">${post.title}</h3>
        <img
          src="${getDriveImgUrl(post.driveId, 900)}"
          data-drive-id="${post.driveId}"
          data-label="${post.category}"
          onerror="handleDriveImgError(this)"
          alt="${post.title}"
          class="w-full max-h-60 object-cover rounded-lg border border-slate-200"
        />
        <div class="space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</div>
      `;
      const modal = document.getElementById('article-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('article-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * Giỏ đặt xe (Cart Drawer)
     */
    function addToCart(itemId) {
      const item = CATALOG_ITEMS.find(x => x.id === itemId);
      if (!item) return;

      const existing = cart.find(c => c.id === itemId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${item.name}" vào giỏ đặt xe!`);
    }

    function removeFromCart(itemId) {
      cart = cart.filter(c => c.id !== itemId);
      updateCartUI();
    }

    function updateCartQty(itemId, delta) {
      const target = cart.find(c => c.id === itemId);
      if (!target) return;
      target.qty += delta;
      if (target.qty <= 0) {
        removeFromCart(itemId);
      } else {
        updateCartUI();
      }
    }

    function updateCartUI() {
      const badge = document.getElementById('cart-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 space-y-2 text-slate-500">
            <p class="text-sm font-semibold">Chưa có xe nào trong giỏ</p>
            <p class="text-xs">Chọn "Đặt xe" trên bất kỳ dòng xe hoặc tuyến điểm nào để nhận báo giá nhanh.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="${getDriveImgUrl(item.driveId, 200)}"
            data-drive-id="${item.driveId}"
            data-label="${item.name}"
            onerror="handleDriveImgError(this)"
            alt="${item.name}"
            class="w-16 h-12 rounded object-cover shrink-0 bg-slate-100"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-bold text-slate-800 truncate">${item.name}</p>
            <p class="text-xs font-semibold text-brand-accent">${formatVND(item.salePrice)} <span class="text-[10px] text-slate-400">${item.unit}</span></p>
            <div class="flex items-center gap-2 mt-1">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-5 h-5 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-5 h-5 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">+</button>
            </div>
          </div>
          <button type="button" onclick="removeFromCart('${item.id}')" aria-label="Xóa" class="text-slate-400 hover:text-red-500 p-1">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cart-drawer');
      const overlay = document.getElementById('cart-overlay');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function proceedCartToQuote() {
      toggleCartDrawer(false);
      const quoteSection = document.getElementById('lien-he-bao-gia');
      const pickupField = document.getElementById('q-pickup');
      if (cart.length > 0 && pickupField) {
        const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
        pickupField.value = `Đặt xe từ giỏ: ${summary}`;
      }
      if (quoteSection) {
        quoteSection.scrollIntoView({ behavior: 'smooth' });
      }
    }

    /**
     * Mobile Menu Toggle
     */
    function toggleMobileMenu(open) {
      const drawer = document.getElementById('mobile-menu-drawer');
      const overlay = document.getElementById('mobile-menu-overlay');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function toggleSubMenu(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    /**
     * Xử lý gửi form báo giá trên trang chủ
     */
    function submitQuoteForm(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const date = document.getElementById('q-date').value;
      const service = document.getElementById('q-service').value;
      const pickup = document.getElementById('q-pickup').value.trim();

      const feedback = document.getElementById('quote-form-feedback');
      feedback.classList.remove('hidden');
      feedback.innerHTML = `
        <strong>Cảm ơn ${name}!</strong> Yêu cầu báo giá dịch vụ <strong>${service}</strong> (Ngày: ${date}) đã được ghi nhận.<br/>
        Điều hành viên sẽ gọi lại số <strong>${phone}</strong> trong ít phút, hoặc quý khách có thể nhắn trực tiếp qua <a href="https://zalo.me/0901179555" target="_blank" rel="noopener noreferrer" class="underline font-bold text-brand-primary">Zalo 0901.179.555</a> để được xác nhận ngay.
      `;
      showToast('Đã gửi yêu cầu báo giá thành công!');
    }

    function showToast(msg) {
      const toast = document.getElementById('toast-box');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 3000);
    }

    // Khởi tạo khi trang tải xong
    window.addEventListener('DOMContentLoaded', () => {
      // Đặt ngày mặc định cho form báo giá là ngày mai
      const dateInput = document.getElementById('q-date');
      if (dateInput) {
        const tomorrow = new Date();
        tomorrow.setDate(tomorrow.getDate() + 1);
        dateInput.value = tomorrow.toISOString().split('T')[0];
      }

      renderCatalog();
      renderBlogPosts();
      updateCartUI();
      restartBannerAutoplay();
    });
  </script>
</body>
</html>
