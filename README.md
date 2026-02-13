<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>ملعبنا | نظام حجز المباريات المتقدم</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Tajawal', sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #f0f7fa 0%, #e6f3f7 100%);
            color: #1e3c42;
            padding: 10px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 900px;
            margin: 0 auto;
        }
        
        /* البطاقات والتصميم العام */
        .card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 30px;
            padding: 20px 18px;
            margin-bottom: 18px;
            box-shadow: 0 10px 30px rgba(0, 50, 60, 0.12);
            border: 1px solid rgba(10, 110, 121, 0.15);
            transition: transform 0.2s;
        }
        
        .card:hover {
            transform: translateY(-2px);
            box-shadow: 0 15px 35px rgba(0, 70, 80, 0.15);
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 18px;
            border-bottom: 2px solid #e1f0f3;
            padding-bottom: 12px;
        }
        
        h1, h2, h3 {
            font-weight: 800;
            color: #0a5b63;
        }
        
        h1 {
            font-size: 1.9rem;
            background: linear-gradient(135deg, #0a6e79, #0f8a96);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        h2 { font-size: 1.4rem; }
        h3 { font-size: 1.2rem; }
        
        /* الفورم والعناصر */
        .form-row {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 15px;
        }
        
        .form-group {
            flex: 1 1 200px;
        }
        
        label {
            display: block;
            font-size: 0.85rem;
            font-weight: 700;
            color: #0f6e78;
            margin-bottom: 5px;
            margin-right: 8px;
        }
        
        input, select {
            width: 100%;
            padding: 12px 18px;
            border: 2px solid #d3e9ee;
            border-radius: 50px;
            font-size: 1rem;
            background: white;
            color: #124f57;
            font-weight: 500;
            outline: none;
            transition: all 0.2s;
        }
        
        input:focus, select:focus {
            border-color: #0f8a96;
            box-shadow: 0 0 0 4px rgba(10, 110, 121, 0.15);
        }
        
        /* الأزرار */
        .btn {
            border: none;
            padding: 12px 24px;
            border-radius: 60px;
            font-weight: 800;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.15s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            width: 100%;
            color: white;
            background: linear-gradient(135deg, #0f8a96, #0a6e79);
            border-bottom: 4px solid #07565f;
            letter-spacing: 0.5px;
        }
        
        .btn:active {
            transform: translateY(4px);
            border-bottom-width: 2px;
        }
        
        .btn-sm {
            padding: 8px 18px;
            font-size: 0.9rem;
            width: auto;
        }
        
        .btn-success {
            background: linear-gradient(135deg, #1e8a7a, #14635a);
            border-bottom-color: #0e4a43;
        }
        
        .btn-warning {
            background: linear-gradient(135deg, #b85c45, #8a4534);
            border-bottom-color: #613021;
        }
        
        .btn-outline {
            background: transparent;
            color: #0a6e79;
            border: 2px solid #0a6e79;
            border-bottom-width: 4px;
        }
        
        .btn-danger {
            background: linear-gradient(135deg, #b33f3f, #7a2c2c);
            border-bottom-color: #531e1e;
        }
        
        /* الشارات والإحصائيات */
        .badge {
            background: #0a6e79;
            color: white;
            padding: 6px 16px;
            border-radius: 40px;
            font-size: 0.8rem;
            font-weight: 800;
            letter-spacing: 0.5px;
        }
        
        .stats-container {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            background: white;
            border-radius: 60px;
            padding: 12px 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }
        
        .stat-item {
            display: flex;
            align-items: center;
            gap: 8px;
            color: #0a5b63;
            font-weight: 700;
            font-size: 0.95rem;
            background: #e3f2f5;
            padding: 6px 16px;
            border-radius: 40px;
        }
        
        /* جدول المواعيد */
        .schedule-day {
            background: #f8fdfe;
            border-radius: 24px;
            padding: 16px;
            margin-bottom: 15px;
            border: 1px solid #c1e2e8;
            transition: 0.2s;
        }
        
        .schedule-day:hover {
            background: #eff9fc;
        }
        
        .day-title {
            font-weight: 800;
            color: #0a6e79;
            background: #dbf2f6;
            display: inline-block;
            padding: 6px 24px;
            border-radius: 40px;
            margin-bottom: 15px;
            font-size: 1.1rem;
            border: 1px solid #9ecfd6;
        }
        
        .hours-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }
        
        .hour-slot {
            background: #eef7f9;
            border-radius: 40px;
            padding: 8px 14px;
            font-size: 0.85rem;
            font-weight: 700;
            color: #0e5a63;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            border: 1px solid #b7dce0;
            cursor: pointer;
            transition: all 0.15s;
        }
        
        .hour-slot:hover {
            transform: scale(1.02);
            background: #dff3f6;
        }
        
        .hour-booked {
            background: #f0dbd4;
            color: #7b3f2e;
            border-color: #d9aa9c;
        }
        
        .hour-ready {
            background: #c2e9ee;
            color: #095a64;
            border-color: #6fb3bb;
            border-width: 2px;
        }
        
        .hour-suggested {
            background: #ffe69c;
            color: #5e4a1a;
            border-color: #f1c453;
            animation: gentlePulse 2s infinite;
        }
        
        @keyframes gentlePulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.02); background: #ffd966; }
        }
        
        .invite-badge {
            background: #0a6e79;
            color: white;
            padding: 3px 10px;
            border-radius: 30px;
            font-size: 0.65rem;
            font-weight: 800;
        }
        
        /* قوائم الانتظار */
        .category-grid {
            display: flex;
            flex-direction: column;
            gap: 18px;
        }
        
        .category-box {
            background: white;
            border-radius: 24px;
            padding: 16px;
            border: 1px solid #cde6eb;
        }
        
        .category-header {
            background: linear-gradient(135deg, #0a6e79, #0d7e8a);
            color: white;
            padding: 12px 20px;
            border-radius: 50px;
            font-weight: 800;
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            font-size: 1rem;
        }
        
        .player-list {
            max-height: 300px;
            overflow-y: auto;
            padding: 5px;
        }
        
        .player-item {
            background: #f5fbfc;
            border-radius: 50px;
            padding: 10px 16px;
            margin-bottom: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid #c0e0e6;
            color: #10555e;
            font-weight: 600;
            font-size: 0.9rem;
        }
        
        .player-count-badge {
            background: #0a6e79;
            color: white;
            padding: 4px 14px;
            border-radius: 40px;
            font-size: 0.75rem;
            font-weight: 700;
        }
        
        /* لوحة الإدارة */
        .admin-panel {
            background: white;
            border-radius: 30px;
            padding: 20px;
            margin-top: 20px;
            border: 3px solid #0a6e79;
        }
        
        .admin-table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            border-radius: 20px;
            overflow: hidden;
            font-size: 0.85rem;
        }
        
        .admin-table th {
            background: #0a6e79;
            color: white;
            padding: 12px 5px;
            font-weight: 700;
        }
        
        .admin-table td {
            padding: 10px 5px;
            border-bottom: 1px solid #d1e7ec;
            text-align: center;
        }
        
        .admin-table tr:hover {
            background: #e3f2f5;
        }
        
        /* نافذة الحذف */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(5px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 2000;
        }
        
        .modal-content {
            background: white;
            border-radius: 40px;
            padding: 28px;
            width: 90%;
            max-width: 400px;
            box-shadow: 0 30px 60px rgba(0,0,0,0.3);
            animation: modalPop 0.3s;
        }
        
        @keyframes modalPop {
            from { transform: scale(0.9) translateY(20px); opacity: 0; }
            to { transform: scale(1) translateY(0); opacity: 1; }
        }
        
        .modal-title {
            font-size: 1.4rem;
            font-weight: 800;
            color: #0a6e79;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        /* مربع البحث */
        .search-section {
            background: white;
            border-radius: 30px;
            padding: 18px;
            margin-bottom: 20px;
            border: 2px solid #0a6e79;
        }
        
        .search-input {
            width: 100%;
            padding: 14px 20px;
            border-radius: 60px;
            border: 2px solid #d3e9ee;
            font-size: 1rem;
            margin-bottom: 12px;
        }
        
        .search-result-card {
            background: #f0f9fc;
            border-radius: 30px;
            padding: 20px;
            margin-top: 15px;
            border: 2px solid #0a6e79;
        }
        
        /* الرسائل */
        .message-container {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 3000;
            width: 90%;
            max-width: 500px;
            pointer-events: none;
        }
        
        .message {
            background: #0a6e79;
            color: white;
            padding: 16px 24px;
            border-radius: 60px;
            text-align: center;
            font-weight: 700;
            font-size: 1rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            animation: slideDown 0.3s, fadeOut 0.3s 2.7s;
            margin-bottom: 10px;
            border-right: 8px solid #ffd966;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            backdrop-filter: blur(10px);
        }
        
        @keyframes slideDown {
            from { transform: translateY(-100px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        @keyframes fadeOut {
            to { opacity: 0; transform: translateY(-20px); }
        }
        
        .message.success { background: linear-gradient(135deg, #0f8a96, #0a6e79); border-right-color: #4caf50; }
        .message.error { background: linear-gradient(135deg, #b33f3f, #8b2e2e); border-right-color: #ffb74d; }
        .message.warning { background: linear-gradient(135deg, #f4b342, #e08d2b); color: #2c3e50; border-right-color: #f44336; }
        .message.info { background: linear-gradient(135deg, #4298a0, #2d6a70); border-right-color: #ffd700; }
        
        /* التجاوب مع الشاشات */
        @media (max-width: 700px) {
            .form-group { flex: 1 1 100%; }
            h1 { font-size: 1.6rem; }
            .stats-container { flex-direction: column; align-items: stretch; }
            .stat-item { justify-content: center; }
            .modal-content { width: 95%; padding: 20px; }
            .hour-slot { font-size: 0.75rem; padding: 6px 10px; }
        }
        
        @media (max-width: 400px) {
            .hour-slot { font-size: 0.7rem; padding: 5px 8px; }
            .day-title { font-size: 0.95rem; }
            .btn { font-size: 0.9rem; padding: 10px 16px; }
        }
        
        /* تلميحات وأدوات */
        .tooltip {
            position: relative;
            display: inline-block;
        }
        
        .delete-player-btn {
            background: #b85c45;
            color: white;
            border: none;
            padding: 8px 20px;
            border-radius: 40px;
            font-weight: 800;
            cursor: pointer;
            border-bottom: 3px solid #7a3f2e;
            font-size: 0.85rem;
            transition: all 0.1s;
        }
        
        .delete-player-btn:active {
            transform: translateY(3px);
            border-bottom-width: 0;
        }
        
        .code-input {
            background: white;
            border: 2px solid #0a6e79;
            border-radius: 40px;
            padding: 12px 20px;
            font-size: 1rem;
            text-align: center;
            letter-spacing: 3px;
            width: 100%;
            margin: 10px 0;
        }
        
        .delete-options {
            display: flex;
            gap: 10px;
            margin: 15px 0;
        }
        
        .delete-option {
            flex: 1;
            padding: 10px;
            border: 2px solid #0a6e79;
            background: white;
            color: #0a6e79;
            border-radius: 40px;
            font-weight: 700;
            cursor: pointer;
            transition: 0.1s;
        }
        
        .delete-option.active {
            background: #0a6e79;
            color: white;
        }
        
        .match-info-box {
            background: #e3f2f5;
            border-radius: 30px;
            padding: 15px;
            margin: 15px 0;
            text-align: center;
            font-weight: 700;
            color: #0a6e79;
            border: 2px solid #0a6e79;
        }
        
        /* تنسيق خاص لحقول الكود */
        .code-label {
            font-size: 0.95rem;
            font-weight: 700;
            color: #0f6e78;
            margin-bottom: 8px;
            display: block;
        }
        
        .code-label i {
            margin-left: 5px;
        }
    </style>
</head>
<body>
    <!-- حاوية الرسائل -->
    <div id="messageContainer" class="message-container"></div>

    <div class="container">
        <!-- الهيدر والإحصائيات -->
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; flex-wrap: wrap; gap: 15px;">
            <h1>
                <i class="fas fa-futbol" style="background: #0a6e79; color: white; padding: 12px; border-radius: 50%;"></i>
                ملعبنا
            </h1>
            <div class="stats-container">
                <span class="stat-item"><i class="fas fa-users"></i> <span id="totalPlayers">0</span> لاعب</span>
                <span class="stat-item"><i class="fas fa-calendar-check"></i> <span id="totalMatches">0</span> مباراة</span>
                <span class="stat-item"><i class="fas fa-clock"></i> <span id="readyMatches">0</span> جاهزة</span>
            </div>
        </div>

        <!-- قسم البحث -->
        <div class="search-section">
            <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 15px;">
                <i class="fas fa-search" style="color: #0a6e79; font-size: 1.3rem;"></i>
                <h3 style="margin: 0; color: #0a6e79;">البحث عن لاعب</h3>
            </div>
            <input type="text" id="searchPlayerName" class="search-input" placeholder="أدخل اسمك للبحث...">
            <button class="btn btn-success" id="searchPlayerBtn">
                <i class="fas fa-search"></i> بحث
            </button>
            <div id="searchResult"></div>
        </div>

        <!-- تسجيل لاعب جديد -->
        <div class="card">
            <div class="card-header">
                <h2><i class="fas fa-user-plus" style="color: #0a6e79;"></i> تسجيل لاعب جديد</h2>
                <span class="badge">المطلوب 12 لاعب</span>
            </div>
            
            <div class="form-row">
                <div class="form-group">
                    <label><i class="fas fa-user"></i> الاسم الكامل</label>
                    <input type="text" id="fullName" placeholder="أدخل الاسم الرباعي" autocomplete="off">
                </div>
                <div class="form-group">
                    <label><i class="fas fa-calendar-alt"></i> العمر</label>
                    <input type="number" id="age" placeholder="العمر" min="5" max="100">
                </div>
            </div>
            
            <div class="form-row">
                <div class="form-group">
                    <label><i class="fas fa-tag"></i> الفئة</label>
                    <select id="targetCategory">
                        <option value="12-15">12 - 15 سنة</option>
                        <option value="15-18">15 - 18 سنة</option>
                        <option value="18-24">18 - 24 سنة</option>
                        <option value="24-35">24 - 35 سنة</option>
                        <option value="35plus">35 فما فوق</option>
                    </select>
                </div>
                <div class="form-group">
                    <label><i class="fas fa-calendar-day"></i> اليوم</label>
                    <select id="matchDay">
                        <option value="الإثنين">الإثنين</option>
                        <option value="الثلاثاء">الثلاثاء</option>
                        <option value="الأربعاء">الأربعاء</option>
                        <option value="الخميس">الخميس</option>
                        <option value="الجمعة">الجمعة</option>
                        <option value="السبت">السبت</option>
                        <option value="الأحد">الأحد</option>
                    </select>
                </div>
                <div class="form-group">
                    <label><i class="fas fa-clock"></i> الساعة</label>
                    <select id="matchHour"></select>
                </div>
            </div>
            
            <button class="btn" id="registerPlayerBtn">
                <i class="fas fa-check-circle"></i> تسجيل في قائمة الانتظار
            </button>
        </div>

        <!-- حجز مباراة جاهزة -->
        <div class="card" style="background: linear-gradient(135deg, #f6fbfc, #ecf6f9);">
            <div class="card-header">
                <h3 style="color: #0a6e79;"><i class="fas fa-bolt"></i> مباراة جاهزة (12 لاعب)</h3>
                <span class="badge" style="background: #0f8a96;">كود 6 أرقام</span>
            </div>
            
            <div class="form-row">
                <div class="form-group">
                    <label><i class="fas fa-calendar-day"></i> اليوم</label>
                    <select id="readyDay">
                        <option value="الإثنين">الإثنين</option>
                        <option value="الثلاثاء">الثلاثاء</option>
                        <option value="الأربعاء">الأربعاء</option>
                        <option value="الخميس">الخميس</option>
                        <option value="الجمعة">الجمعة</option>
                        <option value="السبت">السبت</option>
                        <option value="الأحد">الأحد</option>
                    </select>
                </div>
                <div class="form-group">
                    <label><i class="fas fa-clock"></i> الساعة</label>
                    <select id="readyHour"></select>
                </div>
                <div class="form-group">
                    <label><i class="fas fa-key"></i> الكود</label>
                    <input type="number" id="readyCode" placeholder="أدخل الكود" min="100000" max="999999" oninput="this.value = this.value.slice(0,6)">
                </div>
            </div>
            
            <button class="btn btn-success" id="bookReadyMatchBtn">
                <i class="fas fa-calendar-plus"></i> حجز مباراة جاهزة
            </button>
        </div>

        <!-- جدول المباريات -->
        <div class="card">
            <h2 style="margin-bottom: 18px;"><i class="fas fa-table"></i> جدول الملاعب</h2>
            <div id="verticalScheduleContainer"></div>
            
            <!-- وسيلة الإيضاح -->
            <div style="display: flex; gap: 15px; margin-top: 20px; flex-wrap: wrap; justify-content: center; background: #e3f2f5; padding: 12px; border-radius: 60px;">
                <span><i class="fas fa-circle" style="color: #95cbd3;"></i> فارغ</span>
                <span><i class="fas fa-circle" style="color: #b5624b;"></i> مباراة عادية</span>
                <span><i class="fas fa-circle" style="color: #0f8a96;"></i> مباراة جاهزة</span>
                <span><i class="fas fa-star" style="color: #f1c40f;"></i> ساعة مقترحة</span>
                <span><i class="fas fa-check-circle" style="color: #27ae60;"></i> مكتملة</span>
            </div>
        </div>

        <!-- قوائم الانتظار -->
        <div class="card">
            <h2 style="margin-bottom: 18px;"><i class="fas fa-users-between-lines"></i> قوائم الانتظار</h2>
            <div id="categoriesContainer" class="category-grid"></div>
        </div>

        <!-- لوحة الإدارة -->
        <div class="admin-panel">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; flex-wrap: wrap; gap: 10px;">
                <h3 style="margin: 0; color: #0a6e79;"><i class="fas fa-cog"></i> لوحة التحكم</h3>
                <button id="toggleAdminBtn" class="btn-sm btn-outline">
                    <i class="fas fa-lock"></i> دخول الإدارة
                </button>
            </div>
            
            <div id="adminContent" class="hidden">
                <!-- قفل الإدارة -->
                <div style="background: #f8fbfc; border-radius: 30px; padding: 20px; margin-bottom: 20px;">
                    <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 15px;">
                        <i class="fas fa-key" style="color: #0a6e79; font-size: 1.4rem;"></i>
                        <h4 style="color: #0a6e79;">أدخل الكود</h4>
                    </div>
                    <input type="password" id="adminCode" class="code-input" placeholder="****" maxlength="4">
                    <button class="btn btn-success" id="unlockAdminBtn">
                        <i class="fas fa-unlock-alt"></i> فتح لوحة التحكم
                    </button>
                </div>
                
                <!-- إحصائيات الإدارة -->
                <div id="adminStats" class="hidden" style="background: #e3f2f5; border-radius: 30px; padding: 20px; margin-bottom: 20px;"></div>
                
                <!-- جدول المباريات للإدارة -->
                <div id="adminPanelContainer" class="hidden"></div>
                
                <!-- زر إعادة الضبط -->
                <div id="resetSection" class="hidden" style="margin-top: 25px;">
                    <button id="resetSystemBtn" class="btn btn-danger">
                        <i class="fas fa-exclamation-triangle"></i> إعادة ضبط النظام (مسح الكل)
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- نافذة حذف المباراة -->
    <div id="deleteModal" class="modal" style="display: none;">
        <div class="modal-content">
            <div class="modal-title">
                <i class="fas fa-trash-alt" style="color: #b5624b;"></i> حذف المباراة
            </div>
            
            <div id="modalMatchInfo" class="match-info-box"></div>
            
            <div class="delete-options" id="deleteOptions">
                <button class="delete-option active" id="adminCodeOption">كود الإدارة</button>
                <button class="delete-option" id="matchCodeOption">كود المباراة</button>
            </div>
            
            <div style="margin-bottom: 20px;">
                <label id="deleteCodeLabel" class="code-label"><i class="fas fa-key"></i> أدخل الكود</label>
                <input type="password" id="deleteCode" class="code-input" placeholder="الكود" maxlength="6">
            </div>
            
            <div style="display: flex; gap: 12px;">
                <button class="btn btn-warning" id="confirmDeleteBtn" style="flex: 1;">حذف</button>
                <button class="btn btn-outline" id="cancelDeleteBtn" style="flex: 1;">إلغاء</button>
            </div>
        </div>
    </div>

    <!-- نافذة إعادة الضبط -->
    <div id="resetModal" class="modal" style="display: none;">
        <div class="modal-content">
            <div class="modal-title">
                <i class="fas fa-exclamation-triangle" style="color: #b33f3f;"></i> تحذير شديد!
            </div>
            <p style="font-weight: 700; margin-bottom: 20px; font-size: 1.1rem; color: #b33f3f;">سيتم حذف جميع المباريات واللاعبين نهائياً</p>
            <div style="margin-bottom: 20px;">
                <label class="code-label"><i class="fas fa-key"></i> أدخل الكود</label>
                <input type="password" id="resetCode" class="code-input" placeholder="الكود">
            </div>
            <div style="display: flex; gap: 12px;">
                <button class="btn btn-danger" id="confirmResetBtn" style="flex: 1;">تأكيد الحذف</button>
                <button class="btn btn-outline" id="cancelResetBtn" style="flex: 1;">إلغاء</button>
            </div>
        </div>
    </div>

    <script>
        (function() {
            "use strict";

            // ==================== الإعدادات الأساسية ====================
            const STORAGE_URL = 'https://api.npoint.io/31952159e3d7777b176b';
            const ADMIN_CODE = '1001';
            
            // أوقات المباريات
            const HOURS_SIMPLE = [];
            for (let i = 8; i <= 22; i++) {
                HOURS_SIMPLE.push(i + ':00');
            }
            
            const HOURS_DISPLAY = [];
            for (let i = 8; i <= 22; i++) {
                if (i <= 11) HOURS_DISPLAY.push(i + ':00 ص');
                else if (i === 12) HOURS_DISPLAY.push(i + ':00 م');
                else HOURS_DISPLAY.push((i - 12) + ':00 م');
            }
            
            const DAYS = ['الإثنين', 'الثلاثاء', 'الأربعاء', 'الخميس', 'الجمعة', 'السبت', 'الأحد'];
            const AGE_CATEGORIES = ['12-15', '15-18', '18-24', '24-35', '35plus'];

            // ==================== البيانات ====================
            let players = [];
            let matches = [];
            let currentDeleteDay = null;
            let currentDeleteHour = null;
            let currentDeleteMethod = 'admin';
            let isAdminUnlocked = false;

            // ==================== دوال التخزين السحابي ====================
            async function loadData() {
                try {
                    const response = await fetch(STORAGE_URL);
                    const data = await response.json();
                    players = data.اللاعبون || [];
                    matches = data.المطابقات || [];
                    showMessage('✅ تم تحميل البيانات من السحابة', 'success');
                } catch(e) {
                    // استخدام التخزين المحلي
                    const savedPlayers = localStorage.getItem('playground_players');
                    const savedMatches = localStorage.getItem('playground_matches');
                    
                    if (savedPlayers) players = JSON.parse(savedPlayers);
                    if (savedMatches) matches = JSON.parse(savedMatches);
                    
                    if (!Array.isArray(players)) players = [];
                    if (!Array.isArray(matches)) matches = [];
                    
                    showMessage('📱 تم التحميل من الجهاز', 'info');
                }
                renderAll();
                updateStats();
            }

            async function saveData() {
                try {
                    // حفظ محلي
                    localStorage.setItem('playground_players', JSON.stringify(players));
                    localStorage.setItem('playground_matches', JSON.stringify(matches));
                    
                    // حفظ سحابي
                    await fetch(STORAGE_URL, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({ اللاعبون: players, المطابقات: matches })
                    });
                    
                    return true;
                } catch (e) {
                    return false;
                }
            }

            // ==================== دوال المساعدة ====================
            function getHourDisplay(hour) {
                const index = HOURS_SIMPLE.indexOf(hour);
                return index !== -1 ? HOURS_DISPLAY[index] : hour;
            }

            function isSlotAvailable(day, hour, excludeMatchId = null) {
                return !matches.some(m => {
                    if (excludeMatchId && m.id === excludeMatchId) return false;
                    return m.day === day && m.hour === hour;
                });
            }

            function isCodeExists(code) {
                return matches.some(m => m.type === 'ready' && m.code == code);
            }

            function isValidAge(age, cat) {
                if (!age) return false;
                age = parseInt(age);
                if (isNaN(age) || age < 1) return false;
                
                switch(cat) {
                    case '12-15': return age >= 12 && age <= 15;
                    case '15-18': return age >= 15 && age <= 18;
                    case '18-24': return age >= 18 && age <= 24;
                    case '24-35': return age >= 24 && age <= 35;
                    case '35plus': return age >= 35;
                    default: return false;
                }
            }

            function findNearestAvailableHour(day, targetHour) {
                const targetIndex = HOURS_SIMPLE.indexOf(targetHour);
                if (targetIndex === -1) return null;
                
                // بحث للأمام
                for (let i = targetIndex + 1; i < HOURS_SIMPLE.length; i++) {
                    if (isSlotAvailable(day, HOURS_SIMPLE[i])) {
                        return { hour: HOURS_SIMPLE[i], direction: 'forward', index: i };
                    }
                }
                
                // بحث للخلف
                for (let i = targetIndex - 1; i >= 0; i--) {
                    if (isSlotAvailable(day, HOURS_SIMPLE[i])) {
                        return { hour: HOURS_SIMPLE[i], direction: 'backward', index: i };
                    }
                }
                
                return null;
            }

            // ==================== دوال عرض الرسائل ====================
            function showMessage(text, type = 'success', duration = 3000) {
                const container = document.getElementById('messageContainer');
                if (!container) return;
                
                const messageDiv = document.createElement('div');
                messageDiv.className = `message ${type}`;
                
                // إضافة الأيقونة المناسبة
                let icon = '';
                switch(type) {
                    case 'success': icon = '<i class="fas fa-check-circle"></i>'; break;
                    case 'error': icon = '<i class="fas fa-times-circle"></i>'; break;
                    case 'warning': icon = '<i class="fas fa-exclamation-triangle"></i>'; break;
                    case 'info': icon = '<i class="fas fa-info-circle"></i>'; break;
                }
                
                messageDiv.innerHTML = `${icon} ${text}`;
                container.appendChild(messageDiv);
                
                // رسائل التحذير تبقى أطول
                const displayTime = type === 'warning' ? 8000 : duration;
                
                setTimeout(() => {
                    messageDiv.style.animation = 'fadeOut 0.3s';
                    setTimeout(() => messageDiv.remove(), 300);
                }, displayTime);
            }

            // ==================== دوال العمليات الرئيسية ====================
            function register() {
                try {
                    const name = document.getElementById('fullName').value.trim();
                    const age = document.getElementById('age').value.trim();
                    const cat = document.getElementById('targetCategory').value;
                    const day = document.getElementById('matchDay').value;
                    const hour = document.getElementById('matchHour').value;

                    // التحقق من المدخلات
                    if (!name || !age) {
                        showMessage('❌ أدخل الاسم والعمر', 'error');
                        return;
                    }
                    
                    if (name.length < 3) {
                        showMessage('❌ الاسم قصير جداً (3 أحرف على الأقل)', 'error');
                        return;
                    }
                    
                    const ageNum = parseInt(age);
                    if (isNaN(ageNum) || ageNum < 5 || ageNum > 100) {
                        showMessage('❌ العمر غير صحيح (يجب أن يكون بين 5 و 100)', 'error');
                        return;
                    }
                    
                    if (!isValidAge(ageNum, cat)) {
                        showMessage('❌ العمر لا يتناسب مع الفئة المختارة', 'error');
                        return;
                    }

                    // التحقق من التكرار
                    const existingPlayer = players.find(p => 
                        p.name.toLowerCase() === name.toLowerCase() && 
                        p.day === day && 
                        p.hour === hour
                    );
                    
                    if (existingPlayer) {
                        showMessage('❌ هذا اللاعب مسجل بالفعل في هذا اليوم والساعة', 'error');
                        return;
                    }

                    // إضافة اللاعب
                    const newPlayer = {
                        id: Date.now() + '-' + Math.random().toString(36).substr(2, 8),
                        name: name,
                        age: ageNum,
                        targetCategory: cat,
                        day: day,
                        hour: hour,
                        registeredAt: new Date().toISOString()
                    };
                    
                    players.push(newPlayer);
                    
                    // حفظ البيانات
                    saveData().then(() => {
                        // التحقق من اكتمال 12 لاعب
                        const candidates = players.filter(p => 
                            p.targetCategory === cat && 
                            p.day === day && 
                            p.hour === hour
                        );
                        
                        if (candidates.length >= 12) {
                            const playersToBook = candidates.slice(0, 12);
                            bookMatchForPlayers(cat, day, hour, playersToBook);
                        }
                        
                        renderAll();
                        
                        const hourDisplay = getHourDisplay(hour);
                        showMessage(`✅ تم تسجيل ${name} بنجاح في ${day} ${hourDisplay}`, 'success');
                        
                        // تفريغ الحقول
                        document.getElementById('fullName').value = '';
                        document.getElementById('age').value = '';
                    });
                    
                } catch (e) {
                    showMessage('❌ حدث خطأ أثناء تسجيل اللاعب', 'error');
                }
            }

            function bookMatchForPlayers(cat, day, originalHour, playersList) {
                if (!isSlotAvailable(day, originalHour)) {
                    // الساعة محجوزة - ابحث عن بديل
                    const nearestHour = findNearestAvailableHour(day, originalHour);
                    
                    if (nearestHour) {
                        const newMatch = {
                            id: 'M' + Date.now() + '-' + Math.random().toString(36).substr(2, 8),
                            day: day,
                            hour: nearestHour.hour,
                            type: 'normal',
                            category: cat,
                            players: playersList.map(p => p.name),
                            code: null,
                            bookedAt: new Date().toISOString(),
                            isSuggested: true,
                            originalHour: originalHour
                        };
                        
                        matches.push(newMatch);
                        
                        // حذف اللاعبين المسجلين
                        const idsToRemove = playersList.map(p => p.id);
                        players = players.filter(p => !idsToRemove.includes(p.id));
                        
                        saveData();
                        
                        const originalDisplay = getHourDisplay(originalHour);
                        const newDisplay = getHourDisplay(nearestHour.hour);
                        const direction = nearestHour.direction === 'forward' ? 'متأخرة' : 'مبكرة';
                        
                        showMessage(`⚠️ الساعة ${originalDisplay} محجوزة! تم حجز مباراة في ${newDisplay} (${direction}) - فئة ${cat}`, 'warning');
                        return true;
                    } else {
                        showMessage(`❌ لا توجد ساعات فارغة في يوم ${day}`, 'error');
                        return false;
                    }
                } else {
                    // الساعة متاحة - احجز مباشرة
                    const newMatch = {
                        id: 'M' + Date.now() + '-' + Math.random().toString(36).substr(2, 8),
                        day: day,
                        hour: originalHour,
                        type: 'normal',
                        category: cat,
                        players: playersList.map(p => p.name),
                        code: null,
                        bookedAt: new Date().toISOString()
                    };
                    
                    matches.push(newMatch);
                    
                    // حذف اللاعبين المسجلين
                    const idsToRemove = playersList.map(p => p.id);
                    players = players.filter(p => !idsToRemove.includes(p.id));
                    
                    saveData();
                    
                    const hourDisplay = getHourDisplay(originalHour);
                    showMessage(`🎉 اكتمل 12 لاعب! تم حجز مباراة: ${day} ${hourDisplay} - فئة ${cat}`, 'success');
                    return true;
                }
            }

            function bookReady() {
                try {
                    const day = document.getElementById('readyDay').value;
                    const hour = document.getElementById('readyHour').value;
                    const code = document.getElementById('readyCode').value.trim();

                    if (!code || code.length !== 6 || isNaN(code)) {
                        showMessage('❌ يرجى إدخال كود صحيح من 6 أرقام', 'error');
                        return;
                    }
                    
                    if (!isSlotAvailable(day, hour)) {
                        showMessage('❌ هذه الساعة محجوزة بالفعل لمباراة أخرى', 'error');
                        return;
                    }
                    
                    if (isCodeExists(code)) {
                        showMessage('❌ هذا الكود مستخدم مسبقاً، اختر كود آخر', 'error');
                        return;
                    }

                    const newMatch = {
                        id: 'R' + Date.now() + '-' + Math.random().toString(36).substr(2, 8),
                        day: day,
                        hour: hour,
                        type: 'ready',
                        category: 'جاهزة',
                        code: code,
                        players: ['مباراة جاهزة'],
                        bookedAt: new Date().toISOString()
                    };
                    
                    matches.push(newMatch);
                    
                    saveData().then(() => {
                        renderAll();
                        if (isAdminUnlocked) renderAdmin();
                        
                        const hourDisplay = getHourDisplay(hour);
                        showMessage(`✅ تم حجز مباراة جاهزة بكود ${code} في ${day} ${hourDisplay}`, 'success');
                        document.getElementById('readyCode').value = '';
                    });
                    
                } catch (e) {
                    showMessage('❌ حدث خطأ أثناء حجز المباراة', 'error');
                }
            }

            function deleteMatch(day, hour, inputCode, deleteMethod = 'admin') {
                const match = matches.find(m => m.day === day && m.hour === hour);
                if (!match) {
                    showMessage('❌ المباراة غير موجودة', 'error');
                    return false;
                }

                let isValidDelete = false;
                
                if (deleteMethod === 'admin') {
                    isValidDelete = (inputCode === ADMIN_CODE);
                    if (!isValidDelete) {
                        showMessage('❌ كود الإدارة غير صحيح', 'error');
                        return false;
                    }
                } else {
                    if (match.type === 'ready') {
                        isValidDelete = (match.code == inputCode);
                        if (!isValidDelete) {
                            showMessage('❌ كود المباراة غير صحيح', 'error');
                            return false;
                        }
                    } else {
                        showMessage('❌ المباريات العادية لا يمكن حذفها بكود المباراة', 'error');
                        return false;
                    }
                }

                matches = matches.filter(m => !(m.day === day && m.hour === hour));
                saveData();
                renderAll();
                if (isAdminUnlocked) renderAdmin();
                
                showMessage('✅ تم حذف المباراة بنجاح', 'success');
                return true;
            }

            function deletePlayer(playerId) {
                const player = players.find(p => p.id === playerId);
                players = players.filter(p => p.id !== playerId);
                
                saveData().then(() => {
                    renderAll();
                    showMessage(`✅ تم حذف ${player ? player.name : 'اللاعب'} من قائمة الانتظار`, 'success');
                    
                    // تحديث نتيجة البحث
                    const searchInput = document.getElementById('searchPlayerName');
                    if (searchInput && searchInput.value.trim()) {
                        searchPlayer();
                    }
                });
            }

            function searchPlayer() {
                const searchName = document.getElementById('searchPlayerName').value.trim().toLowerCase();
                const resultDiv = document.getElementById('searchResult');
                
                if (!searchName) {
                    resultDiv.innerHTML = '';
                    return;
                }

                // البحث في المباريات
                const inMatches = matches.filter(m => 
                    m.players && m.players.some(p => 
                        typeof p === 'string' && p.toLowerCase().includes(searchName)
                    )
                );

                // البحث في قائمة الانتظار
                const inWaiting = players.filter(p => 
                    p.name && p.name.toLowerCase().includes(searchName)
                );

                if (inMatches.length > 0) {
                    const match = inMatches[0];
                    const hourDisplay = getHourDisplay(match.hour);
                    
                    let html = `
                        <div class="search-result-card" style="background: #0a6e79; color: white;">
                            <i class="fas fa-trophy" style="font-size: 2rem; margin-bottom: 10px;"></i>
                            <h3 style="color: white; margin: 10px 0;">✅ أنت في مباراة!</h3>
                            <p style="font-size: 1.1rem;">📅 ${match.day} | ⏰ ${hourDisplay}</p>
                            <p>🏆 ${match.type === 'ready' ? 'مباراة جاهزة' : 'مباراة عادية'}</p>
                    `;
                    
                    if (match.isSuggested && match.originalHour) {
                        const originalDisplay = getHourDisplay(match.originalHour);
                        html += `<p style="margin-top: 10px; color: #ffd700;"><i class="fas fa-star"></i> تم تحويل المباراة من ${originalDisplay}</p>`;
                    }
                    
                    html += `<p style="margin-top: 15px; font-size: 0.9rem;"><i class="fas fa-info-circle"></i> لا يمكن حذف اسمك بعد اكتمال المباراة</p></div>`;
                    
                    resultDiv.innerHTML = html;
                }
                else if (inWaiting.length > 0) {
                    const player = inWaiting[0];
                    const needed = 12 - players.filter(p => 
                        p.targetCategory === player.targetCategory && 
                        p.day === player.day && 
                        p.hour === player.hour
                    ).length;
                    
                    const hourDisplay = getHourDisplay(player.hour);
                    
                    resultDiv.innerHTML = `
                        <div class="search-result-card" style="background: #e3f2f5;">
                            <i class="fas fa-clock" style="color: #0a6e79; font-size: 2rem;"></i>
                            <h3 style="color: #0a6e79; margin: 10px 0;">⏳ في قائمة الانتظار</h3>
                            <p style="font-size: 1.1rem;">📅 ${player.day} | ⏰ ${hourDisplay}</p>
                            <p>فئة: ${player.targetCategory}</p>
                            <p style="color: #b5624b; font-weight: 800; margin: 10px 0;">⚠️ تحتاج ${needed} لاعب لاكتمال المباراة</p>
                            <button class="delete-player-btn" onclick="window.deletePlayerFromSearch('${player.id}')">
                                <i class="fas fa-trash-alt"></i> حذف اسمي من الانتظار
                            </button>
                        </div>
                    `;
                }
                else {
                    resultDiv.innerHTML = `
                        <div class="search-result-card" style="background: #f5f5f5;">
                            <i class="fas fa-search" style="color: #666; font-size: 2rem;"></i>
                            <p style="margin-top: 15px; font-size: 1.1rem;">❌ لا يوجد لاعب بهذا الاسم</p>
                        </div>
                    `;
                }
            }

            function resetSystem(inputCode) {
                if (inputCode === ADMIN_CODE) {
                    players = [];
                    matches = [];
                    
                    localStorage.removeItem('playground_players');
                    localStorage.removeItem('playground_matches');
                    
                    saveData().then(() => {
                        renderAll();
                        showMessage('✅ تم إعادة ضبط النظام بنجاح', 'success');
                        
                        // إغلاق لوحة الإدارة
                        document.getElementById('adminContent').classList.add('hidden');
                        isAdminUnlocked = false;
                    });
                    
                    return true;
                } else {
                    showMessage('❌ كود الإدارة غير صحيح', 'error');
                    return false;
                }
            }

            function openDeleteModal(day, hour) {
                const match = matches.find(m => m.day === day && m.hour === hour);
                if (!match) {
                    showMessage('❌ لا يمكن حذف ساعة فارغة', 'error');
                    return;
                }
                
                currentDeleteDay = day;
                currentDeleteHour = hour;
                currentDeleteMethod = 'admin';
                
                const matchInfo = document.getElementById('modalMatchInfo');
                const matchType = match.type === 'ready' ? 'مباراة جاهزة' : 'مباراة عادية';
                matchInfo.innerHTML = `${matchType}<br>${day} ${getHourDisplay(hour)}`;
                
                // إظهار/إخفاء خيارات الحذف
                const deleteOptions = document.getElementById('deleteOptions');
                const adminOption = document.getElementById('adminCodeOption');
                const matchOption = document.getElementById('matchCodeOption');
                const codeLabel = document.getElementById('deleteCodeLabel');
                
                if (match.type === 'ready') {
                    deleteOptions.style.display = 'flex';
                    adminOption.classList.add('active');
                    matchOption.classList.remove('active');
                    codeLabel.innerHTML = '<i class="fas fa-key"></i> أدخل الكود';
                } else {
                    deleteOptions.style.display = 'none';
                    codeLabel.innerHTML = '<i class="fas fa-key"></i> أدخل الكود';
                }
                
                document.getElementById('deleteCode').value = '';
                document.getElementById('deleteModal').style.display = 'flex';
            }

            // ==================== دوال التحديث والعرض ====================
            function updateStats() {
                document.getElementById('totalPlayers').innerText = players.length;
                document.getElementById('totalMatches').innerText = matches.length;
                document.getElementById('readyMatches').innerText = matches.filter(m => m.type === 'ready').length;
            }

            function fillHours() {
                const matchHour = document.getElementById('matchHour');
                const readyHour = document.getElementById('readyHour');
                
                if (matchHour) {
                    matchHour.innerHTML = HOURS_SIMPLE.map((h, i) => 
                        `<option value="${h}">${HOURS_DISPLAY[i]}</option>`
                    ).join('');
                }
                
                if (readyHour) {
                    readyHour.innerHTML = HOURS_SIMPLE.map((h, i) => 
                        `<option value="${h}">${HOURS_DISPLAY[i]}</option>`
                    ).join('');
                }
            }

            function renderSchedule() {
                const container = document.getElementById('verticalScheduleContainer');
                if (!container) return;
                
                let html = '';
                
                DAYS.forEach(day => {
                    html += `<div class="schedule-day">`;
                    html += `<span class="day-title"><i class="fas fa-calendar-alt"></i> ${day}</span>`;
                    html += `<div class="hours-grid">`;
                    
                    HOURS_SIMPLE.forEach((hour, index) => {
                        const match = matches.find(m => m.day === day && m.hour === hour);
                        let cls = 'hour-slot';
                        let content = HOURS_DISPLAY[index];
                        
                        if (match) {
                            if (match.type === 'ready') {
                                cls += ' hour-ready';
                                content += ' 🔵 جاهزة';
                            } else {
                                cls += ' hour-booked';
                                content += ' 🔴 مباراة';
                                
                                if (match.isSuggested) {
                                    cls += ' hour-suggested';
                                    content += ' ⭐ مقترحة';
                                }
                                
                                content += ' <span class="invite-badge">مكتملة</span>';
                            }
                        } else {
                            content += ' ✔️';
                        }
                        
                        html += `<div class="${cls}" onclick="window.openDeleteModalFromHour('${day}', '${hour}')">${content}</div>`;
                    });
                    
                    html += `</div></div>`;
                });
                
                container.innerHTML = html;
            }

            function renderCategories() {
                const container = document.getElementById('categoriesContainer');
                if (!container) return;
                
                let html = '';
                
                AGE_CATEGORIES.forEach(cat => {
                    const catPlayers = players.filter(p => p.targetCategory === cat);
                    
                    html += `<div class="category-box">`;
                    html += `<div class="category-header">`;
                    html += `<span><i class="fas fa-flag"></i> فئة ${cat}</span>`;
                    html += `<span class="player-count-badge">${catPlayers.length} لاعب</span>`;
                    html += `</div>`;
                    
                    if (catPlayers.length === 0) {
                        html += `<p style="text-align: center; color: #0f6872; padding: 15px;">لا يوجد لاعبين في الانتظار</p>`;
                    } else {
                        html += `<div class="player-list">`;
                        
                        // تجميع اللاعبين حسب اليوم والساعة
                        const grouped = {};
                        catPlayers.forEach(p => {
                            const key = `${p.day}-${p.hour}`;
                            if (!grouped[key]) grouped[key] = [];
                            grouped[key].push(p);
                        });
                        
                        Object.keys(grouped).sort().forEach(key => {
                            const group = grouped[key];
                            const p = group[0];
                            const hourDisplay = getHourDisplay(p.hour);
                            const count = group.length;
                            
                            html += `<div class="player-item" style="background: #e3f2f5; font-weight: 800;">
                                        <span><i class="fas fa-users"></i> ${p.day} ${hourDisplay}</span>
                                        <span>${count}/12 لاعب</span>
                                    </div>`;
                            
                            group.forEach(player => {
                                html += `<div class="player-item" style="margin-right: 20px;">
                                            <span><i class="fas fa-user"></i> ${player.name} (${player.age})</span>
                                            <span></span>
                                        </div>`;
                            });
                        });
                        
                        html += `</div>`;
                    }
                    
                    html += `</div>`;
                });
                
                container.innerHTML = html;
            }

            function renderAdminStats() {
                const statsDiv = document.getElementById('adminStats');
                if (!statsDiv) return;
                
                statsDiv.classList.remove('hidden');
                
                const totalMatches = matches.length;
                const readyMatches = matches.filter(m => m.type === 'ready').length;
                const normalMatches = matches.filter(m => m.type === 'normal').length;
                const suggestedMatches = matches.filter(m => m.isSuggested).length;
                const waitingCount = players.length;
                
                // إحصائيات الأيام
                let dayStats = '';
                DAYS.forEach(day => {
                    const count = matches.filter(m => m.day === day).length;
                    if (count > 0) {
                        dayStats += `<span style="background: #0a6e79; color: white; padding: 5px 15px; border-radius: 30px; margin: 3px;">${day}: ${count}</span>`;
                    }
                });

                statsDiv.innerHTML = `
                    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px;">
                        <div>
                            <h4 style="color: #0a6e79; margin-bottom: 12px;"><i class="fas fa-chart-bar"></i> إحصائيات</h4>
                            <p><strong>إجمالي المباريات:</strong> ${totalMatches}</p>
                            <p><strong>مباريات جاهزة:</strong> ${readyMatches}</p>
                            <p><strong>مباريات عادية:</strong> ${normalMatches}</p>
                            <p><strong>مباريات مقترحة:</strong> ${suggestedMatches}</p>
                            <p><strong>لاعبين في الانتظار:</strong> ${waitingCount}</p>
                        </div>
                        <div>
                            <h4 style="color: #0a6e79; margin-bottom: 12px;"><i class="fas fa-calendar-alt"></i> توزيع المباريات</h4>
                            <div style="display: flex; flex-wrap: wrap; gap: 5px;">
                                ${dayStats || '<span>لا توجد مباريات</span>'}
                            </div>
                        </div>
                    </div>
                `;
            }

            function renderAdmin() {
                const container = document.getElementById('adminPanelContainer');
                if (!container) return;
                
                container.classList.remove('hidden');
                document.getElementById('resetSection').classList.remove('hidden');
                renderAdminStats();

                if (matches.length === 0) {
                    container.innerHTML = '<p style="text-align: center; padding: 20px; background: #eef7f9; border-radius: 40px;">🚫 لا توجد مباريات حالياً</p>';
                    return;
                }

                let html = '<div style="overflow-x: auto;"><table class="admin-table"><thead><tr><th>اليوم</th><th>الساعة</th><th>النوع</th><th>الكود</th><th>حذف</th></tr></thead><tbody>';
                
                matches.sort((a, b) => {
                    const dayOrder = DAYS.indexOf(a.day) - DAYS.indexOf(b.day);
                    if (dayOrder !== 0) return dayOrder;
                    return a.hour.localeCompare(b.hour);
                }).forEach(m => {
                    const hourDisplay = getHourDisplay(m.hour);
                    let typeDisplay = m.type === 'ready' ? '🔵 جاهزة' : '🔴 عادية';
                    if (m.isSuggested) typeDisplay += ' ⭐ مقترحة';
                    
                    html += `<tr>
                        <td>${m.day}</td>
                        <td>${hourDisplay}</td>
                        <td>${typeDisplay}</td>
                        <td style="direction: ltr;">${m.code || '--'}</td>`;
                    
                    if (m.type === 'ready') {
                        html += `<td><button class="btn-sm btn-warning" onclick="deleteReadyCodeFromAdmin('${m.code}', '${m.day}', '${m.hour}')"><i class="fas fa-trash"></i></button></td>`;
                    } else {
                        html += `<td><button class="btn-sm btn-warning" onclick="deleteNormalMatchFromAdmin('${m.day}', '${m.hour}')"><i class="fas fa-trash"></i></button></td>`;
                    }
                    html += `</tr>`;
                });
                
                html += '</tbody></table></div>';
                container.innerHTML = html;
            }

            function renderAll() {
                renderSchedule();
                renderCategories();
                updateStats();
            }

            // ==================== ربط الأحداث ====================
            function init() {
                fillHours();
                loadData();
                updateStats();

                // أزرار تسجيل وحجز
                document.getElementById('registerPlayerBtn').addEventListener('click', register);
                document.getElementById('bookReadyMatchBtn').addEventListener('click', bookReady);
                
                // البحث
                document.getElementById('searchPlayerBtn').addEventListener('click', searchPlayer);
                document.getElementById('searchPlayerName').addEventListener('keypress', (e) => {
                    if (e.key === 'Enter') searchPlayer();
                });

                // لوحة الإدارة
                document.getElementById('toggleAdminBtn').addEventListener('click', () => {
                    document.getElementById('adminContent').classList.toggle('hidden');
                });

                document.getElementById('unlockAdminBtn').addEventListener('click', () => {
                    const code = document.getElementById('adminCode');
                    if (code.value === ADMIN_CODE) {
                        isAdminUnlocked = true;
                        renderAdmin();
                        showMessage('🔓 تم فتح لوحة الإدارة بنجاح', 'success');
                    } else {
                        showMessage('❌ كود الإدارة غير صحيح', 'error');
                    }
                });

                // أزرار الحذف
                document.getElementById('confirmDeleteBtn').addEventListener('click', () => {
                    const deleteCode = document.getElementById('deleteCode');
                    if (currentDeleteDay && currentDeleteHour && deleteCode) {
                        deleteMatch(currentDeleteDay, currentDeleteHour, deleteCode.value, currentDeleteMethod);
                        document.getElementById('deleteModal').style.display = 'none';
                        deleteCode.value = '';
                    }
                });

                document.getElementById('cancelDeleteBtn').addEventListener('click', () => {
                    document.getElementById('deleteModal').style.display = 'none';
                });

                // خيارات الحذف
                document.getElementById('adminCodeOption').addEventListener('click', function() {
                    this.classList.add('active');
                    document.getElementById('matchCodeOption').classList.remove('active');
                    document.getElementById('deleteCodeLabel').innerHTML = '<i class="fas fa-key"></i> أدخل الكود';
                    currentDeleteMethod = 'admin';
                });

                document.getElementById('matchCodeOption').addEventListener('click', function() {
                    this.classList.add('active');
                    document.getElementById('adminCodeOption').classList.remove('active');
                    document.getElementById('deleteCodeLabel').innerHTML = '<i class="fas fa-key"></i> أدخل الكود';
                    currentDeleteMethod = 'match';
                });

                // إعادة الضبط
                document.getElementById('resetSystemBtn').addEventListener('click', () => {
                    document.getElementById('resetModal').style.display = 'flex';
                });

                document.getElementById('confirmResetBtn').addEventListener('click', () => {
                    const resetCode = document.getElementById('resetCode');
                    resetSystem(resetCode.value);
                    document.getElementById('resetModal').style.display = 'none';
                    resetCode.value = '';
                });

                document.getElementById('cancelResetBtn').addEventListener('click', () => {
                    document.getElementById('resetModal').style.display = 'none';
                });

                // إغلاق النوافذ عند النقر خارجها
                window.addEventListener('click', (e) => {
                    if (e.target.classList.contains('modal')) {
                        document.getElementById('deleteModal').style.display = 'none';
                        document.getElementById('resetModal').style.display = 'none';
                    }
                });

                // حفظ تلقائي كل 30 ثانية
                setInterval(() => {
                    saveData();
                }, 30000);
            }

            // ==================== دوال عامة للاستخدام من HTML ====================
            window.openDeleteModalFromHour = function(day, hour) {
                openDeleteModal(day, hour);
            };

            window.deletePlayerFromSearch = function(playerId) {
                deletePlayer(playerId);
                document.getElementById('searchPlayerName').value = '';
                document.getElementById('searchResult').innerHTML = '';
            };

            window.deleteReadyCodeFromAdmin = function(code, day, hour) {
                if (confirm('هل أنت متأكد من حذف المباراة الجاهزة؟')) {
                    matches = matches.filter(m => !(m.type === 'ready' && m.code == code && m.day === day && m.hour === hour));
                    saveData().then(() => {
                        renderAll();
                        if (isAdminUnlocked) renderAdmin();
                        showMessage('✅ تم حذف المباراة الجاهزة', 'success');
                    });
                }
            };

            window.deleteNormalMatchFromAdmin = function(day, hour) {
                if (confirm('هل أنت متأكد من حذف المباراة العادية؟')) {
                    matches = matches.filter(m => !(m.type === 'normal' && m.day === day && m.hour === hour));
                    saveData().then(() => {
                        renderAll();
                        if (isAdminUnlocked) renderAdmin();
                        showMessage('✅ تم حذف المباراة العادية', 'success');
                    });
                }
            };

            // بدء التطبيق
            init();
        })();
    </script>
</body>
</html>
