# Khademin
خادمین افتخاری هیئت صاحب الزمان
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سامانه جامع جذب و مدیریت خادمین هیئت صاحب‌الزمان (عج)</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Vazirmatn Font -->
    <link href="https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css" rel="stylesheet" type="text/css" />
    <!-- Chart.js for graphs -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- FontAwesome icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Vazirmatn', 'sans-serif'],
                    },
                    colors: {
                        primary: {
                            50: '#f0fdf4',
                            100: '#dcfce7',
                            500: '#22c55e',
                            600: '#16a34a',
                            700: '#15803d',
                            800: '#166534',
                            900: '#14532d',
                        },
                        gold: {
                            500: '#eab308',
                            600: '#ca8a04',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Vazirmatn', sans-serif;
            background-color: #f8fafc;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        ::-webkit-scrollbar-thumb {
            background: #15803d;
            border-radius: 4px;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col justify-between">

    <!-- Global Notification Modal / Toast -->
    <div id="toast" class="fixed top-5 left-1/2 transform -translate-x-1/2 z-50 transition-all duration-300 opacity-0 pointer-events-none">
        <div id="toast-content" class="bg-emerald-800 text-white px-6 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-sm font-medium">
            <i id="toast-icon" class="fa-solid fa-circle-check text-gold-500 text-lg"></i>
            <span id="toast-message">عملیات با موفقیت انجام شد</span>
        </div>
    </div>

    <!-- Header -->
    <header class="bg-gradient-to-r from-emerald-900 via-primary-900 to-emerald-950 text-white shadow-lg border-b-4 border-gold-500">
        <div class="max-w-7xl mx-auto px-4 py-4 flex flex-col md:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-gold-500 rounded-full flex items-center justify-center text-emerald-950 shadow-inner text-xl font-bold">
                    <i class="fa-solid fa-mosque"></i>
                </div>
                <div>
                    <h1 class="text-xl md:text-2xl font-black tracking-wide text-gold-500">هیئت صاحب‌الزمان (عج)</h1>
                    <p class="text-xs text-emerald-200">سامانه جامع جذب، سازماندهی و گزارش‌دهی خادمین</p>
                </div>
            </div>
            
            <div class="flex flex-wrap items-center gap-2">
                <button onclick="switchTab('home')" class="px-4 py-2 bg-emerald-800/80 hover:bg-emerald-700 text-white text-sm rounded-lg transition font-medium flex items-center gap-2">
                    <i class="fa-solid fa-house"></i> صفحه اصلی
                </button>
                <button onclick="switchTab('register')" class="px-4 py-2 bg-gold-500 hover:bg-gold-600 text-emerald-950 text-sm font-bold rounded-lg transition flex items-center gap-2 shadow">
                    <i class="fa-solid fa-user-plus"></i> ثبت‌نام خادم جدید
                </button>
                <button onclick="switchTab('reports-public')" class="px-4 py-2 bg-emerald-800/80 hover:bg-emerald-700 text-white text-sm rounded-lg transition font-medium flex items-center gap-2">
                    <i class="fa-solid fa-chart-line"></i> گزارشات هیئت
                </button>
                <button onclick="openLoginModal()" class="px-4 py-2 bg-emerald-950 border border-gold-500/50 hover:bg-emerald-900 text-gold-500 text-sm rounded-lg transition font-medium flex items-center gap-2">
                    <i class="fa-solid fa-lock"></i> ورود به پنل مدیریت
                </button>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 py-8">

        <!-- TAB 1: HOME (Dashboard Public View) -->
        <div id="tab-home" class="tab-content space-y-8">
            <!-- Hero Banner -->
            <div class="relative bg-gradient-to-r from-emerald-900 to-emerald-800 rounded-2xl shadow-xl overflow-hidden p-8 md:p-12 text-white border-r-8 border-gold-500">
                <div class="absolute -left-10 -bottom-10 opacity-10 text-9xl">
                    <i class="fa-solid fa-hands-praying"></i>
                </div>
                <div class="relative z-10 max-w-2xl space-y-4">
                    <span class="bg-gold-500/20 text-gold-500 text-xs px-3 py-1 rounded-full font-bold border border-gold-500/30">دعوت به خادمی آستان مقدس</span>
                    <h2 class="text-3xl md:text-4xl font-extrabold tracking-tight text-gold-500">به جمع خادمین هیئت صاحب‌الزمان (عج) بپیوندید</h2>
                    <p class="text-emerald-100 text-sm md:text-base leading-relaxed">
                        جهت سازماندهی بهتر فعالیت‌های فرهنگی، مذهبی و اجرایی هیئت، از تمامی عاشقان اهل بیت (ع) دعوت به عمل می‌آید فرم زیر را تکمیل نموده و در بخش‌های دلخواه افتخار خادمی داشته باشند.
                    </p>
                    <div class="pt-4 flex flex-wrap gap-4">
                        <button onclick="switchTab('register')" class="px-6 py-3 bg-gold-500 hover:bg-gold-600 text-emerald-950 font-bold rounded-xl shadow-lg transition flex items-center gap-2">
                            <i class="fa-solid fa-file-pen"></i> ثبت‌نام آنلاین خادم
                        </button>
                        <button onclick="switchTab('reports-public')" class="px-6 py-3 bg-emerald-800/80 hover:bg-emerald-700 text-white font-medium rounded-xl border border-emerald-600 transition flex items-center gap-2">
                            <i class="fa-solid fa-newspaper"></i> مشاهده گزارشات تایید شده
                        </button>
                    </div>
                </div>
            </div>

            <!-- Categories Overview -->
            <div>
                <h3 class="text-xl font-bold text-emerald-900 mb-6 border-r-4 border-gold-500 pr-3">دسته‌بندی‌های خدمت در هیئت</h3>
                <div id="categories-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-4">
                    <!-- Populated via JS -->
                </div>
            </div>

            <!-- Quick Stats -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
                    <div class="w-14 h-14 bg-emerald-100 text-emerald-700 rounded-xl flex items-center justify-center text-2xl">
                        <i class="fa-solid fa-users"></i>
                    </div>
                    <div>
                        <p class="text-xs text-slate-500 font-medium">کل خادمین ثبت‌نامی تایید شده</p>
                        <h4 id="stat-total-khadem" class="text-2xl font-black text-emerald-900 mt-1">۰</h4>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
                    <div class="w-14 h-14 bg-amber-100 text-amber-700 rounded-xl flex items-center justify-center text-2xl">
                        <i class="fa-solid fa-shield-halved"></i>
                    </div>
                    <div>
                        <p class="text-xs text-slate-500 font-medium">تعداد دسته‌بندی‌های فعال</p>
                        <h4 class="text-2xl font-black text-emerald-900 mt-1">۱۰ بخش</h4>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
                    <div class="w-14 h-14 bg-blue-100 text-blue-700 rounded-xl flex items-center justify-center text-2xl">
                        <i class="fa-solid fa-file-shield"></i>
                    </div>
                    <div>
                        <p class="text-xs text-slate-500 font-medium">گزارشات تایید شده هیئت</p>
                        <h4 id="stat-total-reports" class="text-2xl font-black text-emerald-900 mt-1">۰</h4>
                    </div>
                </div>
            </div>
        </div>

        <!-- TAB 2: REGISTER FORM -->
        <div id="tab-register" class="tab-content hidden max-w-3xl mx-auto bg-white rounded-2xl shadow-md border border-slate-200 p-6 md:p-8">
            <div class="text-center mb-8 border-b pb-4">
                <h2 class="text-2xl font-black text-emerald-900">فرم ثبت‌نام خادمین هیئت صاحب‌الزمان (عج)</h2>
                <p class="text-sm text-slate-500 mt-1">لطفاً اطلاعات خود را با دقت وارد نمایید. پس از ثبت، درخواست شما جهت بررسی اولیه به مسئول بخش مربوطه ارجاع داده می‌شود.</p>
            </div>

            <form id="khadem-form" onsubmit="handleRegisterSubmit(event)" class="space-y-6">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-2">نام و نام خانوادگی <span class="text-red-500">*</span></label>
                        <input type="text" id="reg-name" required placeholder="مثال: علی محمدی" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:outline-none text-sm">
                    </div>
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-2">کد ملی (۱۰ رقم) <span class="text-red-500">*</span></label>
                        <input type="text" id="reg-nationalid" maxlength="10" required placeholder="0012345678" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:outline-none text-sm">
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-2">شماره تماس (موبایل) <span class="text-red-500">*</span></label>
                        <input type="tel" id="reg-phone" maxlength="11" required placeholder="09123456789" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:outline-none text-sm">
                    </div>
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-2">انتخاب دسته‌بندی خدمت <span class="text-red-500">*</span></label>
                        <select id="reg-category" required class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:outline-none text-sm bg-white">
                            <option value="">انتخاب کنید...</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-2">آپلود عکس پرسنلی (۳ در ۴) <span class="text-red-500">*</span></label>
                    <div class="flex items-center gap-4">
                        <div id="image-preview-box" class="w-20 h-24 bg-slate-100 border border-dashed border-slate-300 rounded-lg flex items-center justify-center text-slate-400 overflow-hidden text-xs text-center p-1">
                            پیش‌نمایش عکس
                        </div>
                        <input type="file" id="reg-photo" accept="image/*" required onchange="previewImage(this)" class="block w-full text-sm text-slate-500 file:mr-4 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-sm file:font-semibold file:bg-emerald-50 file:text-emerald-700 hover:file:bg-emerald-100">
                    </div>
                </div>

                <div class="pt-4 border-t flex justify-end gap-3">
                    <button type="button" onclick="switchTab('home')" class="px-6 py-3 bg-slate-100 hover:bg-slate-200 text-slate-700 font-medium rounded-xl transition text-sm">انصراف</button>
                    <button type="submit" class="px-8 py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl shadow transition text-sm flex items-center gap-2">
                        <i class="fa-solid fa-check"></i> ثبت نام و ارسال درخواست
                    </button>
                </div>
            </form>
        </div>

        <!-- TAB 3: PUBLIC REPORTS -->
        <div id="tab-reports-public" class="tab-content hidden space-y-6">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4 bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                <div>
                    <h2 class="text-xl font-black text-emerald-900">گزارشات و مستندات فعالیت‌های هیئت</h2>
                    <p class="text-xs text-slate-500 mt-1">گزارشات رسمی متنی و تصویری که به تایید ادمین اصلی هیئت رسیده است.</p>
                </div>
                <div class="flex items-center gap-2 w-full md:w-auto">
                    <input type="text" id="public-report-search" oninput="renderPublicReports()" placeholder="جستجو در گزارشات..." class="px-4 py-2 text-sm border rounded-xl w-full md:w-64 focus:outline-none focus:ring-2 focus:ring-emerald-500">
                </div>
            </div>

            <div id="public-reports-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Populated via JS -->
            </div>
        </div>

        <!-- TAB 4: MAIN ADMIN PANEL -->
        <div id="tab-admin-main" class="tab-content hidden space-y-6">
            <div class="bg-gradient-to-r from-emerald-900 to-emerald-950 text-white p-6 rounded-2xl shadow-md flex flex-col md:flex-row justify-between items-center gap-4">
                <div>
                    <span class="bg-gold-500 text-emerald-950 font-bold text-xs px-3 py-1 rounded-full">پنل مدیریت کل</span>
                    <h2 class="text-2xl font-black text-gold-500 mt-2">پنل ادمین اصلی هیئت</h2>
                    <p class="text-xs text-emerald-200">مدیریت رمزها، تایید نهایی خادمین، گزارشات پیشرفته و حذف کاربران</p>
                </div>
                <button onclick="logout()" class="px-4 py-2 bg-red-600 hover:bg-red-700 text-white text-sm font-medium rounded-xl transition flex items-center gap-2">
                    <i class="fa-solid fa-right-from-bracket"></i> خروج از پنل
                </button>
            </div>

            <!-- Admin Sub-tabs navigation -->
            <div class="flex flex-wrap gap-2 border-b pb-4">
                <button onclick="switchAdminSubTab('pending-final')" id="btn-sub-pending" class="px-4 py-2 rounded-xl text-sm font-bold bg-emerald-700 text-white transition">تایید نهایی خادمین (<span id="count-pending-final">0</span>)</button>
                <button onclick="switchAdminSubTab('all-users')" id="btn-sub-users" class="px-4 py-2 rounded-xl text-sm font-medium bg-slate-200 text-slate-700 hover:bg-slate-300 transition">لیست خادمین تایید شده و حذف کاربران</button>
                <button onclick="switchAdminSubTab('passwords')" id="btn-sub-passwords" class="px-4 py-2 rounded-xl text-sm font-medium bg-slate-200 text-slate-700 hover:bg-slate-300 transition">مدیریت رمز عبور بخش‌ها</button>
                <button onclick="switchAdminSubTab('reports-admin')" id="btn-sub-reports" class="px-4 py-2 rounded-xl text-sm font-medium bg-slate-200 text-slate-700 hover:bg-slate-300 transition">تایید گزارشات و آمار نموداری</button>
            </div>

            <!-- SubTab 1: Final Approval -->
            <div id="admin-sub-pending-final" class="admin-sub-content space-y-4">
                <h3 class="font-bold text-emerald-900 text-lg">خادمین تایید شده توسط مسئولین زیرمجموعه (نیازمند تایید نهایی ادمین اصلی)</h3>
                <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-right text-sm">
                            <thead class="bg-slate-100 text-slate-700 border-b">
                                <tr>
                                    <th class="p-4">عکس</th>
                                    <th class="p-4">نام و نام خانوادگی</th>
                                    <th class="p-4">کد ملی</th>
                                    <th class="p-4">تلفن</th>
                                    <th class="p-4">دسته‌بندی</th>
                                    <th class="p-4">تایید کننده اولیه</th>
                                    <th class="p-4 text-center">عملیات</th>
                                </tr>
                            </thead>
                            <tbody id="table-pending-final-body">
                                <!-- Populated via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- SubTab 2: All Users & Delete -->
            <div id="admin-sub-all-users" class="admin-sub-content hidden space-y-4">
                <div class="flex justify-between items-center">
                    <h3 class="font-bold text-emerald-900 text-lg">مدیریت کاربران و خادمین ثبت‌نامی</h3>
                    <button onclick="exportWordReport()" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded-xl text-sm font-bold flex items-center gap-2 shadow">
                        <i class="fa-solid fa-file-word"></i> دانلود گزارش خادمین (Word)
                    </button>
                </div>
                <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-right text-sm">
                            <thead class="bg-slate-100 text-slate-700 border-b">
                                <tr>
                                    <th class="p-4">عکس</th>
                                    <th class="p-4">نام و نام خانوادگی</th>
                                    <th class="p-4">کد ملی</th>
                                    <th class="p-4">تلفن</th>
                                    <th class="p-4">دسته‌بندی</th>
                                    <th class="p-4">وضعیت</th>
                                    <th class="p-4 text-center">حذف کاربر</th>
                                </tr>
                            </thead>
                            <tbody id="table-all-users-body">
                                <!-- Populated via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- SubTab 3: Password Management -->
            <div id="admin-sub-passwords" class="admin-sub-content hidden space-y-4">
                <h3 class="font-bold text-emerald-900 text-lg">مدیریت رمزهای عبور زیرمجموعه‌ها و ادمین اصلی</h3>
                <p class="text-xs text-slate-500">رمز پیش‌فرض تمامی بخش‌ها عبارت <code class="bg-slate-200 px-1 py-0.5 rounded text-emerald-800 font-mono">1234</code> می‌باشد. می‌توانید رمز هر بخش را به دلخواه ویرایش کنید.</p>
                
                <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
                    <!-- Main Admin Password Change -->
                    <div class="mb-6 pb-6 border-b flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 bg-emerald-50/50 p-4 rounded-xl border border-emerald-200">
                        <div>
                            <h4 class="font-bold text-emerald-900 text-sm">رمز عبور ادمین اصلی</h4>
                            <p class="text-xs text-slate-500">رمز عبور کل سیستم</p>
                        </div>
                        <div class="flex items-center gap-2 w-full sm:w-auto">
                            <input type="text" id="input-main-admin-pass" class="px-3 py-2 border rounded-xl text-sm font-mono w-40" value="1234">
                            <button onclick="updateMainAdminPassword()" class="px-4 py-2 bg-emerald-700 hover:bg-emerald-800 text-white rounded-xl text-sm font-bold">ذخیره رمز</button>
                        </div>
                    </div>

                    <!-- Sub-Categories Passwords Table -->
                    <div class="overflow-x-auto">
                        <table class="w-full text-right text-sm">
                            <thead class="bg-slate-100 text-slate-700 border-b">
                                <tr>
                                    <th class="p-4">نام دسته‌بندی</th>
                                    <th class="p-4">نام کاربری (شناسه)</th>
                                    <th class="p-4">رمز عبور فعلی</th>
                                    <th class="p-4 text-center">ویرایش رمز جدید</th>
                                </tr>
                            </thead>
                            <tbody id="table-passwords-body">
                                <!-- Populated via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- SubTab 4: Reports & Analytics -->
            <div id="admin-sub-reports-admin" class="admin-sub-content hidden space-y-6">
                <!-- Pending Reports Approval -->
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 space-y-4">
                    <h3 class="font-bold text-emerald-900 text-lg">گزارشات ارسالی زیرمجموعه‌ها (نیازمند تایید نهایی جهت نمایش عمومی)</h3>
                    <div id="admin-pending-reports-list" class="space-y-4">
                        <!-- Populated via JS -->
                    </div>
                </div>

                <!-- Charts Section -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                        <h4 class="font-bold text-emerald-900 mb-4 text-sm">نمودار ستونی: تعداد خادمین هر دسته‌بندی</h4>
                        <div class="relative h-64">
                            <canvas id="barChart"></canvas>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                        <h4 class="font-bold text-emerald-900 mb-4 text-sm">نمودار دایره‌ای: ترکیب توزیع خادمین</h4>
                        <div class="relative h-64 flex justify-center">
                            <canvas id="pieChart"></canvas>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- TAB 5: SUB-ADMIN PANEL -->
        <div id="tab-sub-admin" class="tab-content hidden space-y-6">
            <div class="bg-gradient-to-r from-emerald-800 to-emerald-950 text-white p-6 rounded-2xl shadow-md flex flex-col md:flex-row justify-between items-center gap-4">
                <div>
                    <span id="sub-admin-badge" class="bg-gold-500 text-emerald-950 font-bold text-xs px-3 py-1 rounded-full">مسئول بخش</span>
                    <h2 id="sub-admin-title" class="text-2xl font-black text-gold-500 mt-2">پنل مدیریت بخش</h2>
                    <p class="text-xs text-emerald-200">تایید اولیه درخواست خادمین و ارسال گزارشات فعالیت</p>
                </div>
                <button onclick="logout()" class="px-4 py-2 bg-red-600 hover:bg-red-700 text-white text-sm font-medium rounded-xl transition flex items-center gap-2">
                    <i class="fa-solid fa-right-from-bracket"></i> خروج از پنل
                </button>
            </div>

            <!-- Sub Admin Actions Grid -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Left 2 Cols: Initial Approvals -->
                <div class="lg:col-span-2 bg-white p-6 rounded-2xl shadow-sm border border-slate-200 space-y-4">
                    <h3 class="font-bold text-emerald-900 text-base border-r-4 border-gold-500 pr-3">درخواست‌های ثبت‌نامی این بخش (نیازمند تایید اولیه شما)</h3>
                    <div class="overflow-x-auto">
                        <table class="w-full text-right text-sm">
                            <thead class="bg-slate-100 text-slate-700 border-b">
                                <tr>
                                    <th class="p-3">عکس</th>
                                    <th class="p-3">نام</th>
                                    <th class="p-3">کد ملی</th>
                                    <th class="p-3">تلفن</th>
                                    <th class="p-3 text-center">اقدام</th>
                                </tr>
                            </thead>
                            <tbody id="sub-table-registrations">
                                <!-- Populated via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Right Col: Submit New Report -->
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 space-y-4">
                    <h3 class="font-bold text-emerald-900 text-base border-r-4 border-gold-500 pr-3">ارسال گزارش فعالیت جدید</h3>
                    <form onsubmit="handleSubReportSubmit(event)" class="space-y-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">موضوع گزارش</label>
                            <input type="text" id="sub-rep-title" required placeholder="مثال: جلسه هماهنگی خادمین" class="w-full px-3 py-2 text-sm border rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500">
                        </div>
                        <div class="grid grid-cols-2 gap-2">
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">زمان / تاریخ</label>
                                <input type="text" id="sub-rep-time" required placeholder="۱۴۰۵/۰۹/۱۰ - ۱۸:۰۰" class="w-full px-3 py-2 text-sm border rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">تعداد افراد حاضر</label>
                                <input type="number" id="sub-rep-count" required placeholder="۲۵" class="w-full px-3 py-2 text-sm border rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500">
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">مکان برگزاری</label>
                            <input type="text" id="sub-rep-location" required placeholder="مسجد جامع هیئت" class="w-full px-3 py-2 text-sm border rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">تصویر گزارش (اختیاری)</label>
                            <input type="file" id="sub-rep-photo" accept="image/*" class="w-full text-xs text-slate-500 file:py-1 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-emerald-50 file:text-emerald-700">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-700 mb-1">شرح متنی گزارش</label>
                            <textarea id="sub-rep-desc" rows="3" required placeholder="جزئیات فعالیت انجام شده..." class="w-full px-3 py-2 text-sm border rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500"></textarea>
                        </div>
                        <button type="submit" class="w-full py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-sm transition shadow">
                            ارسال گزارش به ادمین اصلی
                        </button>
                    </form>
                </div>
            </div>
        </div>

    </main>

    <!-- Login Modal -->
    <div id="login-modal" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 md:p-8 shadow-2xl relative border-t-4 border-gold-500 animate-fade-in">
            <button onclick="closeLoginModal()" class="absolute left-4 top-4 text-slate-400 hover:text-slate-600 text-lg">
                <i class="fa-solid fa-xmark"></i>
            </button>
            
            <div class="text-center mb-6">
                <div class="w-14 h-14 bg-emerald-100 text-emerald-800 rounded-full flex items-center justify-center text-2xl mx-auto mb-3 shadow-inner">
                    <i class="fa-solid fa-lock"></i>
                </div>
                <h3 class="text-xl font-black text-emerald-900">ورود به پنل مدیریت</h3>
                <p class="text-xs text-slate-500 mt-1">لطفاً نوع کاربری و رمز عبور خود را وارد نمایید</p>
            </div>

            <form onsubmit="handleLoginSubmit(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">انتخاب بخش / سطح دسترسی</label>
                    <select id="login-role-select" required class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:outline-none text-sm bg-white">
                        <option value="main-admin">ادمین اصلی هیئت</option>
                        <!-- Populated with categories dynamically -->
                    </select>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">رمز عبور</label>
                    <input type="password" id="login-password-input" required placeholder="رمز عبور را وارد کنید" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-emerald-500 focus:outline-none text-sm">
                    <p class="text-[10px] text-slate-400 mt-1">رمز پیش‌فرض ادمین اصلی و بخش‌ها <span class="font-mono font-bold text-emerald-700">1234</span> است.</p>
                </div>

                <div class="pt-2">
                    <button type="submit" class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl transition text-sm shadow-md flex items-center justify-center gap-2">
                        <i class="fa-solid fa-right-to-bracket"></i> ورود به سامانه
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-emerald-950 text-emerald-200 text-center py-6 border-t border-emerald-900 mt-12 text-xs">
        <div class="max-w-7xl mx-auto px-4 space-y-2">
            <p>کلیه حقوق محفوظ است | سامانه جامع جذب خادمین هیئت صاحب‌الزمان (عج)</p>
            <p class="text-gold-500/80">طراحی شده با دقت و امنیت بالا برای خدمت‌گزاران آستان مقدس</p>
        </div>
    </footer>

    <!-- Application Script -->
    <script>
        // Categories definition
        const categories = [
            { id: 'media', name: 'رسانه و فضای مجازی', icon: 'fa-camera-retro' },
            { id: 'supplies', name: 'آماد و پشتیبانی', icon: 'fa-boxes-stacked' },
            { id: 'finance', name: 'امور مالی', icon: 'fa-hand-holding-dollar' },
            { id: 'hr', name: 'نیروی انسانی', icon: 'fa-users-gear' },
            { id: 'decor', name: 'تزیینات، فرهنگی و دکور', icon: 'fa-place-of-worship' },
            { id: 'servant', name: 'خادم', icon: 'fa-hands-praying' },
            { id: 'security', name: 'انتظامات', icon: 'fa-shield-heart' },
            { id: 'catering', name: 'تهیه غذا', icon: 'fa-utensils' },
            { id: 'cleaning', name: 'نظافت', icon: 'fa-broom' }
        ];

        // Initial Data Initialization in LocalStorage
        function initStorage() {
            if (!localStorage.getItem('hz_passwords')) {
                const defaultPasses = {
                    'main-admin': '1234'
                };
                categories.forEach(cat => {
                    defaultPasses[cat.id] = '1234';
                });
                localStorage.setItem('hz_passwords', JSON.stringify(defaultPasses));
            }

            if (!localStorage.getItem('hz_khademins')) {
                const sampleKhademins = [
                    { id: 1, name: 'حسین احمدی', nationalId: '0023456789', phone: '09121112233', category: 'media', photo: 'https://placehold.co/100x120/15803d/ffffff?text=عالی', status: 'approved_final', subApprover: 'رسانه' },
                    { id: 2, name: 'مهدی رضایی', nationalId: '0034567890', phone: '09123334455', category: 'catering', photo: 'https://placehold.co/100x120/15803d/ffffff?text=خادم', status: 'approved_sub', subApprover: 'تهیه غذا' },
                    { id: 3, name: 'رضا کریمی', nationalId: '0045678901', phone: '09125556677', category: 'security', photo: 'https://placehold.co/100x120/15803d/ffffff?text=خادم', status: 'pending_sub', subApprover: null }
                ];
                localStorage.setItem('hz_khademins', JSON.stringify(sampleKhademins));
            }

            if (!localStorage.getItem('hz_reports')) {
                const sampleReports = [
                    { 
                        id: 1, 
                        title: 'مراسم دعای ندبه و فضاسازی هفتگی', 
                        time: '۱۴۰۵/۰۹/۰۵ - ۰۷:۰۰', 
                        count: '۱۲۰ نفر', 
                        location: 'شبستان اصلی هیئت', 
                        desc: 'برگزاری باشکوه دعای ندبه با حضور خادمین بخش فرهنگی و پذیرایی.', 
                        photo: 'https://placehold.co/600x400/15803d/ffffff?text=مراسم+هیئت', 
                        category: 'decor', 
                        status: 'approved' 
                    }
                ];
                localStorage.setItem('hz_reports', JSON.stringify(sampleReports));
            }
        }

        initStorage();

        // Current Session state
        let currentSession = null; // { role: 'main-admin' or categoryId }
        let chartsInstance = { bar: null, pie: null };

        // Toast notification helper
        function showToast(message, isError = false) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-message');
            const toastIcon = document.getElementById('toast-icon');
            const content = document.getElementById('toast-content');

            toastMsg.innerText = message;
            if (isError) {
                content.className = "bg-red-700 text-white px-6 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-sm font-medium";
                toastIcon.className = "fa-solid fa-triangle-exclamation text-amber-300 text-lg";
            } else {
                content.className = "bg-emerald-800 text-white px-6 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-sm font-medium";
                toastIcon.className = "fa-solid fa-circle-check text-gold-500 text-lg";
            }

            toast.style.opacity = '1';
            toast.style.pointerEvents = 'auto';

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.pointerEvents = 'none';
            }, 3500);
        }

        // Tab Switching
        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById(`tab-${tabId}`).classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });

            if (tabId === 'home') {
                renderHomeData();
            } else if (tabId === 'reports-public') {
                renderPublicReports();
            } else if (tabId === 'register') {
                populateRegisterDropdown();
            }
        }

        // Populate Category dropdowns
        function populateRegisterDropdown() {
            const select = document.getElementById('reg-category');
            select.innerHTML = '<option value="">انتخاب کنید...</option>';
            categories.forEach(cat => {
                select.innerHTML += `<option value="${cat.id}">${cat.name}</option>`;
            });
        }

        // Preview uploaded image in base64
        let base64Photo = '';
        function previewImage(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    base64Photo = e.target.result;
                    document.getElementById('image-preview-box').innerHTML = `<img src="${base64Photo}" class="w-full h-full object-cover rounded">`;
                }
                reader.readAsDataURL(input.files[0]);
            }
        }

        // Handle Registration Submit
        function handleRegisterSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('reg-name').value.trim();
            const nationalId = document.getElementById('reg-nationalid').value.trim();
            const phone = document.getElementById('reg-phone').value.trim();
            const category = document.getElementById('reg-category').value;

            if (!base64Photo) {
                showToast('لطفاً عکس پرسنلی خود را آپلود کنید.', true);
                return;
            }

            if (nationalId.length !== 10) {
                showToast('کد ملی باید ۱۰ رقم باشد.', true);
                return;
            }

            const khademins = JSON.parse(localStorage.getItem('hz_khademins'));
            const newKhadem = {
                id: Date.now(),
                name,
                nationalId,
                phone,
                category,
                photo: base64Photo,
                status: 'pending_sub', // pending sub-admin approval
                subApprover: null
            };

            khademins.push(newKhadem);
            localStorage.setItem('hz_khademins', JSON.stringify(khademins));

            showToast('ثبت‌نام شما با موفقیت انجام شد و به مسئول بخش مربوطه ارجاع یافت.');
            document.getElementById('khadem-form').reset();
            document.getElementById('image-preview-box').innerHTML = 'پیش‌نمایش عکس';
            base64Photo = '';
            switchTab('home');
        }

        // Render Home page stats & categories
        function renderHomeData() {
            const khademins = JSON.parse(localStorage.getItem('hz_khademins'));
            const reports = JSON.parse(localStorage.getItem('hz_reports'));

            const approvedFinal = khademins.filter(k => k.status === 'approved_final').length;
            const approvedReports = reports.filter(r => r.status === 'approved').length;

            document.getElementById('stat-total-khadem').innerText = approvedFinal;
            document.getElementById('stat-total-reports').innerText = approvedReports;

            const grid = document.getElementById('categories-grid');
            grid.innerHTML = '';
            categories.forEach(cat => {
                const count = khademins.filter(k => k.category === cat.id && k.status === 'approved_final').length;
                grid.innerHTML += `
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200 text-center space-y-3 hover:shadow-md transition">
                        <div class="w-12 h-12 bg-emerald-50 text-emerald-700 rounded-xl flex items-center justify-center text-xl mx-auto">
                            <i class="fa-solid ${cat.icon}"></i>
                        </div>
                        <h4 class="font-bold text-slate-800 text-sm">${cat.name}</h4>
                        <span class="inline-block bg-emerald-100 text-emerald-800 text-xs px-2.5 py-1 rounded-full font-bold">${count} خادم فعال</span>
                    </div>
                `;
            });
        }

        // Render Public Reports
        function renderPublicReports() {
            const reports = JSON.parse(localStorage.getItem('hz_reports')).filter(r => r.status === 'approved');
            const search = document.getElementById('public-report-search').value.toLowerCase();
            const container = document.getElementById('public-reports-container');
            container.innerHTML = '';

            const filtered = reports.filter(r => r.title.toLowerCase().includes(search) || r.desc.toLowerCase().includes(search) || r.location.toLowerCase().includes(search));

            if (filtered.length === 0) {
                container.innerHTML = `<div class="col-span-full text-center py-12 text-slate-400">هیچ گزارشی یافت نشد.</div>`;
                return;
            }

            filtered.forEach(r => {
                const catObj = categories.find(c => c.id === r.category) || { name: 'عمومی' };
                container.innerHTML += `
                    <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden flex flex-col justify-between">
                        ${r.photo ? `<img src="${r.photo}" class="w-full h-48 object-cover" onerror="this.src='https://placehold.co/600x400/15803d/ffffff?text=هیئت'">` : ''}
                        <div class="p-5 space-y-3 flex-grow">
                            <div class="flex justify-between items-center text-xs">
                                <span class="bg-emerald-100 text-emerald-800 font-bold px-2.5 py-1 rounded-full">${catObj.name}</span>
                                <span class="text-slate-400"><i class="fa-regular fa-clock ml-1"></i>${r.time}</span>
                            </div>
                            <h3 class="font-bold text-slate-800 text-base">${r.title}</h3>
                            <p class="text-xs text-slate-600 line-clamp-3 leading-relaxed">${r.desc}</p>
                        </div>
                        <div class="p-4 bg-slate-50 border-t flex justify-between items-center text-xs text-slate-500 font-medium">
                            <span><i class="fa-solid fa-location-dot ml-1 text-red-500"></i> ${r.location}</span>
                            <span><i class="fa-solid fa-user-group ml-1 text-emerald-600"></i> ${r.count}</span>
                        </div>
                    </div>
                `;
            });
        }

        // Login Modal Controls
        function openLoginModal() {
            const select = document.getElementById('login-role-select');
            select.innerHTML = '<option value="main-admin">ادمین اصلی هیئت</option>';
            categories.forEach(cat => {
                select.innerHTML += `<option value="${cat.id}">مسئول بخش: ${cat.name}</option>`;
            });
            document.getElementById('login-password-input').value = '';
            document.getElementById('login-modal').classList.remove('hidden');
        }

        function closeLoginModal() {
            document.getElementById('login-modal').classList.add('hidden');
        }

        // Handle Login
        function handleLoginSubmit(e) {
            e.preventDefault();
            const role = document.getElementById('login-role-select').value;
            const password = document.getElementById('login-password-input').value;

            const passwords = JSON.parse(localStorage.getItem('hz_passwords'));

            if (passwords[role] === password) {
                currentSession = { role };
                closeLoginModal();
                showToast('با موفقیت وارد پنل شدید.');

                if (role === 'main-admin') {
                    switchTab('admin-main');
                    renderMainAdminPanel();
                } else {
                    switchTab('sub-admin');
                    renderSubAdminPanel(role);
                }
            } else {
                showToast('رمز عبور اشتباه است.', true);
            }
        }

        // Logout
        function logout() {
            currentSession = null;
            showToast('با موفقیت خارج شدید.');
            switchTab('home');
        }

        // ----------------- MAIN ADMIN PANEL LOGIC -----------------
        function switchAdminSubTab(subId) {
            document.querySelectorAll('.admin-sub-content').forEach(el => el.classList.add('hidden'));
            document.getElementById(`admin-sub-${subId}`).classList.remove('hidden');

            // Reset button classes
            ['pending', 'users', 'passwords', 'reports'].forEach(b => {
                const btn = document.getElementById(`btn-sub-${b}`);
                if (btn) {
                    btn.className = "px-4 py-2 rounded-xl text-sm font-medium bg-slate-200 text-slate-700 hover:bg-slate-300 transition";
                }
            });

            const activeBtn = document.getElementById(`btn-sub-${subId === 'pending-final' ? 'pending' : (subId === 'all-users' ? 'users' : (subId === 'passwords' ? 'passwords' : 'reports'))}`);
            if (activeBtn) {
                activeBtn.className = "px-4 py-2 rounded-xl text-sm font-bold bg-emerald-700 text-white transition";
            }

            if (subId === 'reports-admin') {
                initCharts();
            }
        }

        function renderMainAdminPanel() {
            const khademins = JSON.parse(localStorage.getItem('hz_khademins'));
            
            // 1. Pending Final Approval table (status === 'approved_sub')
            const pendingFinalList = khademins.filter(k => k.status === 'approved_sub');
            document.getElementById('count-pending-final').innerText = pendingFinalList.length;
            const pendingTable = document.getElementById('table-pending-final-body');
            pendingTable.innerHTML = '';

            if (pendingFinalList.length === 0) {
                pendingTable.innerHTML = `<tr><td colspan="7" class="text-center p-6 text-slate-400">هیچ درخواستی منتظر تایید نهایی نیست.</td></tr>`;
            } else {
                pendingFinalList.forEach(k => {
                    const catObj = categories.find(c => c.id === k.category) || { name: '-' };
                    pendingTable.innerHTML += `
                        <tr class="border-b hover:bg-slate-50">
                            <td class="p-4"><img src="${k.photo}" class="w-10 h-12 object-cover rounded shadow-sm"></td>
                            <td class="p-4 font-bold text-slate-800">${k.name}</td>
                            <td class="p-4 font-mono">${k.nationalId}</td>
                            <td class="p-4 font-mono">${k.phone}</td>
                            <td class="p-4"><span class="bg-emerald-100 text-emerald-800 px-2.5 py-1 rounded-full text-xs font-bold">${catObj.name}</span></td>
                            <td class="p-4 text-xs font-medium text-amber-700">${k.subApprover || 'مسئول بخش'}</td>
                            <td class="p-4 text-center space-x-2 space-x-reverse">
                                <button onclick="finalApproveKhadem(${k.id})" class="px-3 py-1.5 bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg text-xs font-bold">تایید نهایی</button>
                                <button onclick="rejectKhadem(${k.id})" class="px-3 py-1.5 bg-red-100 hover:bg-red-200 text-red-700 rounded-lg text-xs font-bold">رد درخواست</button>
                            </td>
                        </tr>
                    `;
                });
            }

            // 2. All Users Table
            const allUsersTable = document.getElementById('table-all-users-body');
            allUsersTable.innerHTML = '';
            khademins.forEach(k => {
                const catObj = categories.find(c => c.id === k.category) || { name: '-' };
                let badge = '<span class="bg-amber-100 text-amber-800 px-2 py-0.5 rounded text-xs">در انتظار تایید مسئول</span>';
                if (k.status === 'approved_sub') badge = '<span class="bg-blue-100 text-blue-800 px-2 py-0.5 rounded text-xs">تایید مسئول - در انتظار ادمین</span>';
                if (k.status === 'approved_final') badge = '<span class="bg-emerald-100 text-emerald-800 px-2 py-0.5 rounded text-xs font-bold">خادم تایید شده نهایی</span>';

                allUsersTable.innerHTML += `
                    <tr class="border-b hover:bg-slate-50">
                        <td class="p-4"><img src="${k.photo}" class="w-10 h-12 object-cover rounded shadow-sm"></td>
                        <td class="p-4 font-bold text-slate-800">${k.name}</td>
                        <td class="p-4 font-mono">${k.nationalId}</td>
                        <td class="p-4 font-mono">${k.phone}</td>
                        <td class="p-4">${catObj.name}</td>
                        <td class="p-4">${badge}</td>
                        <td class="p-4 text-center">
                            <button onclick="deleteKhadem(${k.id})" class="p-2 bg-red-50 hover:bg-red-100 text-red-600 rounded-lg text-xs transition" title="حذف کاربر"><i class="fa-solid fa-trash-can"></i></button>
                        </td>
                    </tr>
                `;
            });

            // 3. Passwords Table
            const passwords = JSON.parse(localStorage.getItem('hz_passwords'));
            document.getElementById('input-main-admin-pass').value = passwords['main-admin'] || '1234';
            const passTable = document.getElementById('table-passwords-body');
            passTable.innerHTML = '';
            categories.forEach(cat => {
                passTable.innerHTML += `
                    <tr class="border-b hover:bg-slate-50">
                        <td class="p-4 font-bold text-slate-800">${cat.name}</td>
                        <td class="p-4 font-mono text-xs text-slate-500">${cat.id}</td>
                        <td class="p-4 font-mono font-bold text-emerald-700">${passwords[cat.id] || '1234'}</td>
                        <td class="p-4 text-center flex items-center justify-center gap-2">
                            <input type="text" id="pass-input-${cat.id}" placeholder="رمز جدید" class="px-3 py-1.5 border rounded-xl text-xs font-mono w-32">
                            <button onclick="updateSubPassword('${cat.id}')" class="px-3 py-1.5 bg-emerald-700 hover:bg-emerald-800 text-white rounded-xl text-xs font-bold">ویرایش</button>
                        </td>
                    </tr>
                `;
            });

            // 4. Pending Reports Approval in Admin
            renderAdminPendingReports();
        }

        // Final Approve Khadem
        function finalApproveKhadem(id) {
            let khademins = JSON.parse(localStorage.getItem('hz_khademins'));
            khademins = khademins.map(k => {
                if (k.id === id) k.status = 'approved_final';
                return k;
            });
            localStorage.setItem('hz_khademins', JSON.stringify(khademins));
            showToast('خادم با موفقیت تایید نهایی شد.');
            renderMainAdminPanel();
        }

        // Reject Khadem
        function rejectKhadem(id) {
            let khademins = JSON.parse(localStorage.getItem('hz_khademins'));
            khademins = khademins.filter(k => k.id !== id);
            localStorage.setItem('hz_khademins', JSON.stringify(khademins));
            showToast('درخواست خادم رد و حذف شد.');
            renderMainAdminPanel();
        }

        // Delete Khadem
        function deleteKhadem(id) {
            if (confirm('آیا از حذف این کاربر اطمینان دارید؟')) {
                let khademins = JSON.parse(localStorage.getItem('hz_khademins'));
                khademins = khademins.filter(k => k.id !== id);
                localStorage.setItem('hz_khademins', JSON.stringify(khademins));
                showToast('کاربر مورد نظر حذف شد.');
                renderMainAdminPanel();
            }
        }

        // Update Main Admin Password
        function updateMainAdminPassword() {
            const newPass = document.getElementById('input-main-admin-pass').value.trim();
            if (!newPass) {
                showToast('رمز عبور نمی‌تواند خالی باشد.', true);
                return;
            }
            let passwords = JSON.parse(localStorage.getItem('hz_passwords'));
            passwords['main-admin'] = newPass;
            localStorage.setItem('hz_passwords', JSON.stringify(passwords));
            showToast('رمز عبور ادمین اصلی با موفقیت به‌روز شد.');
        }

        // Update Sub-Category Password
        function updateSubPassword(catId) {
            const newPass = document.getElementById(`pass-input-${catId}`).value.trim();
            if (!newPass) {
                showToast('لطفاً رمز جدید را وارد کنید.', true);
                return;
            }
            let passwords = JSON.parse(localStorage.getItem('hz_passwords'));
            passwords[catId] = newPass;
            localStorage.setItem('hz_passwords', JSON.stringify(passwords));
            showToast('رمز عبور بخش با موفقیت ویرایش شد.');
            renderMainAdminPanel();
        }

        // Render Admin Pending Reports
        function renderAdminPendingReports() {
            const reports = JSON.parse(localStorage.getItem('hz_reports'));
            const container = document.getElementById('admin-pending-reports-list');
            container.innerHTML = '';

            const pending = reports.filter(r => r.status === 'pending');
            if (pending.length === 0) {
                container.innerHTML = `<p class="text-slate-400 text-sm">هیچ گزارش جدیدی منتظر تایید نیست.</p>`;
                return;
            }

            pending.forEach(r => {
                const catObj = categories.find(c => c.id === r.category) || { name: 'عمومی' };
                container.innerHTML += `
                    <div class="bg-slate-50 p-4 rounded-xl border flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                        <div class="space-y-1">
                            <div class="flex items-center gap-2">
                                <span class="bg-emerald-100 text-emerald-800 text-xs px-2 py-0.5 rounded font-bold">${catObj.name}</span>
                                <h4 class="font-bold text-slate-800 text-sm">${r.title}</h4>
                            </div>
                            <p class="text-xs text-slate-600">${r.desc}</p>
                            <div class="text-[11px] text-slate-400 flex gap-4">
                                <span>زمان: ${r.time}</span>
                                <span>مکان: ${r.location}</span>
                                <span>تعداد: ${r.count}</span>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <button onclick="approveReport(${r.id})" class="px-3 py-2 bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg text-xs font-bold">تایید و انتشار</button>
                            <button onclick="deleteReport(${r.id})" class="px-3 py-2 bg-red-100 hover:bg-red-200 text-red-700 rounded-lg text-xs font-bold">رد</button>
                        </div>
                    </div>
                `;
            });
        }

        function approveReport(id) {
            let reports = JSON.parse(localStorage.getItem('hz_reports'));
            reports = reports.map(r => {
                if (r.id === id) r.status = 'approved';
                return r;
            });
            localStorage.setItem('hz_reports', JSON.stringify(reports));
            showToast('گزارش تایید شد و در بخش گزارشات عمومی نمایش داده می‌شود.');
            renderMainAdminPanel();
        }

        function deleteReport(id) {
            let reports = JSON.parse(localStorage.getItem('hz_reports'));
            reports = reports.filter(r => r.id !== id);
            localStorage.setItem('hz_reports', JSON.stringify(reports));
            showToast('گزارش حذف شد.');
            renderMainAdminPanel();
        }

        // Initialize Charts (Bar & Pie)
        function initCharts() {
            const khademins = JSON.parse(localStorage.getItem('hz_khademins')).filter(k => k.status === 'approved_final');
            
            const catCounts = categories.map(cat => {
                return khademins.filter(k => k.category === cat.id).length;
            });
            const catLabels = categories.map(cat => cat.name);

            // Bar Chart
            const barCtx = document.getElementById('barChart').getContext('2d');
            if (chartsInstance.bar) chartsInstance.bar.destroy();
            chartsInstance.bar = new Chart(barCtx, {
                type: 'bar',
                data: {
                    labels: catLabels,
                    datasets: [{
                        label: 'تعداد خادمین',
                        data: catCounts,
                        backgroundColor: '#15803d',
                        borderRadius: 8
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } }
                }
            });

            // Pie Chart
            const pieCtx = document.getElementById('pieChart').getContext('2d');
            if (chartsInstance.pie) chartsInstance.pie.destroy();
            chartsInstance.pie = new Chart(pieCtx, {
                type: 'doughnut',
                data: {
                    labels: catLabels,
                    datasets: [{
                        data: catCounts,
                        backgroundColor: [
                            '#15803d', '#22c55e', '#ca8a04', '#eab308', '#0284c7', 
                            '#0d9488', '#7c3aed', '#db2777', '#475569'
                        ]
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { position: 'bottom' }
                }
            });
        }

        // Export Word Document
        function exportWordReport() {
            const khademins = JSON.parse(localStorage.getItem('hz_khademins')).filter(k => k.status === 'approved_final');
            
            let htmlContent = `
                <html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:w="urn:schemas-microsoft-com:office:word" xmlns="http://www.w3.org/TR/REC-html40">
                <head><meta charset="utf-8"><title>گزارش خادمین هیئت</title>
                <style>body { font-family: 'Vazirmatn', Tahoma; direction: rtl; }</style>
                </head>
                <body>
                <h1 style="text-align: center; color: #15803d;">لیست خادمین تایید شده هیئت صاحب‌الزمان (عج)</h1>
                <table border="1" cellspacing="0" cellpadding="5" style="width: 100%; border-collapse: collapse; text-align: right;">
                    <tr style="background-color: #15803d; color: white;">
                        <th>ردیف</th>
                        <th>نام و نام خانوادگی</th>
                        <th>کد ملی</th>
                        <th>شماره تماس</th>
                        <th>دسته‌بندی خدمت</th>
                    </tr>
            `;

            khademins.forEach((k, index) => {
                const catObj = categories.find(c => c.id === k.category) || { name: '-' };
                htmlContent += `
                    <tr>
                        <td>${index + 1}</td>
                        <td>${k.name}</td>
                        <td>${k.nationalId}</td>
                        <td>${k.phone}</td>
                        <td>${catObj.name}</td>
                    </tr>
                `;
            });

            htmlContent += `</table></body></html>`;

            const blob = new Blob(['\ufeff' + htmlContent], {
                type: 'application/msword'
            });

            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Khademin_Report_Heiat.doc';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            showToast('فایل گزارش Word با موفقیت دانلود شد.');
        }

        // ----------------- SUB-ADMIN PANEL LOGIC -----------------
        let subReportPhotoBase64 = '';

        function renderSubAdminPanel(catId) {
            const catObj = categories.find(c => c.id === catId);
            document.getElementById('sub-admin-badge').innerText = `مسئول بخش: ${catObj.name}`;
            document.getElementById('sub-admin-title').innerText = `پنل مدیریت بخش ${catObj.name}`;

            const khademins = JSON.parse(localStorage.getItem('hz_khademins'));
            const subRegTable = document.getElementById('sub-table-registrations');
            subRegTable.innerHTML = '';

            // Registrations for this category with status === 'pending_sub'
            const pendingForCat = khademins.filter(k => k.category === catId && k.status === 'pending_sub');

            if (pendingForCat.length === 0) {
                subRegTable.innerHTML = `<tr><td colspan="5" class="text-center p-6 text-slate-400">درخواست جدیدی برای این بخش وجود ندارد.</td></tr>`;
            } else {
                pendingForCat.forEach(k => {
                    subRegTable.innerHTML += `
                        <tr class="border-b hover:bg-slate-50">
                            <td class="p-3"><img src="${k.photo}" class="w-8 h-10 object-cover rounded"></td>
                            <td class="p-3 font-bold text-slate-800">${k.name}</td>
                            <td class="p-3 font-mono text-xs">${k.nationalId}</td>
                            <td class="p-3 font-mono text-xs">${k.phone}</td>
                            <td class="p-3 text-center">
                                <button onclick="subApproveKhadem(${k.id}, '${catObj.name}')" class="px-3 py-1.5 bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg text-xs font-bold">تایید اولیه</button>
                            </td>
                        </tr>
                    `;
                });
            }
        }

        function subApproveKhadem(id, approverName) {
            let khademins = JSON.parse(localStorage.getItem('hz_khademins'));
            khademins = khademins.map(k => {
                if (k.id === id) {
                    k.status = 'approved_sub';
                    k.subApprover = approverName;
                }
                return k;
            });
            localStorage.setItem('hz_khademins', JSON.stringify(khademins));
            showToast('تایید اولیه انجام شد و به ادمین اصلی ارجاع یافت.');
            renderSubAdminPanel(currentSession.role);
        }

        // Sub-Admin report submit
        function handleSubReportSubmit(e) {
            e.preventDefault();
            const title = document.getElementById('sub-rep-title').value.trim();
            const time = document.getElementById('sub-rep-time').value.trim();
            const count = document.getElementById('sub-rep-count').value.trim() + ' نفر';
            const location = document.getElementById('sub-rep-location').value.trim();
            const desc = document.getElementById('sub-rep-desc').value.trim();
            const photoInput = document.getElementById('sub-rep-photo');

            const saveReport = (photoUrl) => {
                let reports = JSON.parse(localStorage.getItem('hz_reports'));
                const newRep = {
                    id: Date.now(),
                    title,
                    time,
                    count,
                    location,
                    desc,
                    photo: photoUrl || '',
                    category: currentSession.role,
                    status: 'pending' // pending main admin approval
                };
                reports.push(newRep);
                localStorage.setItem('hz_reports', JSON.stringify(reports));

                showToast('گزارش با موفقیت ارسال شد و پس از تایید ادمین اصلی در سایت نمایش داده می‌شود.');
                e.target.reset();
            };

            if (photoInput.files && photoInput.files[0]) {
                const reader = new FileReader();
                reader.onload = function(evt) {
                    saveReport(evt.target.result);
                };
                reader.readAsDataURL(photoInput.files[0]);
            } else {
                saveReport('');
            }
        }
    </script>
</body>
</html>
