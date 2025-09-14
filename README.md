<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>میکس پلی - دنیایی از برنامه‌ها</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --accent: #f72585;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #4cc9f0;
            --warning: #f9c74f;
            --danger: #f94144;
        }
        
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: var(--light);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
        }
        
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            background: rgba(0, 0, 0, 0.2);
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo h1 {
            font-size: 24px;
            font-weight: 700;
        }
        
        .logo i {
            color: var(--accent);
            font-size: 28px;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 20px;
        }
        
        nav a {
            color: var(--light);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            padding: 8px 15px;
            border-radius: 50px;
        }
        
        nav a:hover {
            color: var(--accent);
            background: rgba(255, 255, 255, 0.1);
        }
        
        .hero {
            text-align: center;
            padding: 60px 20px;
        }
        
        .typing-container {
            min-height: 80px;
            margin-bottom: 30px;
        }
        
        #typing-text {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 20px;
            color: var(--accent);
        }
        
        .buttons {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 30px;
        }
        
        .btn {
            padding: 12px 30px;
            border-radius: 50px;
            border: none;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .btn-primary {
            background: var(--primary);
            color: white;
        }
        
        .btn-primary:hover {
            background: var(--secondary);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .btn-outline {
            background: transparent;
            color: white;
            border: 2px solid white;
        }
        
        .btn-outline:hover {
            background: white;
            color: var(--primary);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .apps-section {
            padding: 40px 20px;
        }
        
        .section-title {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 40px;
            color: var(--light);
        }
        
        .apps-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 25px;
        }
        
        .app-card {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            overflow: hidden;
            transition: transform 0.3s;
        }
        
        .app-card:hover {
            transform: translateY(-10px);
        }
        
        .app-image {
            height: 180px;
            background: linear-gradient(to right, #4facfe 0%, #00f2fe 100%);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .app-image i {
            font-size: 64px;
            color: white;
        }
        
        .app-info {
            padding: 20px;
        }
        
        .app-info h3 {
            margin-bottom: 10px;
            font-size: 18px;
        }
        
        .app-info p {
            color: #ddd;
            font-size: 14px;
            margin-bottom: 15px;
        }
        
        .download-btn {
            display: block;
            width: 100%;
            padding: 10px;
            background: var(--primary);
            color: white;
            text-align: center;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            transition: background 0.3s;
        }
        
        .download-btn:hover {
            background: var(--secondary);
        }
        
        .form-section {
            padding: 40px;
            background: rgba(255, 255, 255, 0.05);
            margin: 40px 20px;
            border-radius: 15px;
        }
        
        .form-title {
            text-align: center;
            margin-bottom: 30px;
            font-size: 1.8rem;
        }
        
        .app-form {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }
        
        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 12px 15px;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .form-group textarea {
            min-height: 120px;
            resize: vertical;
        }
        
        .full-width {
            grid-column: 1 / -1;
        }
        
        .submit-btn {
            grid-column: 1 / -1;
            padding: 15px;
            background: var(--accent);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .submit-btn:hover {
            background: #d81159;
        }
        
        .admin-panel {
            padding: 40px;
        }
        
        .admin-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
        }
        
        .admin-title {
            font-size: 1.8rem;
        }
        
        .apps-table {
            width: 100%;
            border-collapse: collapse;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
            overflow: hidden;
        }
        
        .apps-table th,
        .apps-table td {
            padding: 15px;
            text-align: right;
        }
        
        .apps-table th {
            background: rgba(0, 0, 0, 0.2);
            font-weight: 600;
        }
        
        .apps-table tr:nth-child(even) {
            background: rgba(255, 255, 255, 0.03);
        }
        
        .action-btn {
            padding: 8px 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: 500;
        }
        
        .approve-btn {
            background: var(--success);
            color: white;
        }
        
        .reject-btn {
            background: var(--danger);
            color: white;
            margin-right: 10px;
        }
        
        footer {
            text-align: center;
            padding: 30px;
            background: rgba(0, 0, 0, 0.2);
            margin-top: 40px;
        }
        
        .login-form {
            max-width: 400px;
            margin: 0 auto;
            padding: 40px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
        }
        
        .hidden {
            display: none;
        }
        
        @media (max-width: 768px) {
            .app-form {
                grid-template-columns: 1fr;
            }
            
            nav ul {
                gap: 10px;
            }
            
            nav a {
                padding: 6px 10px;
                font-size: 14px;
            }
            
            #typing-text {
                font-size: 1.8rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo">
                <i class="fas fa-mobile-alt"></i>
                <h1>میکس پلی</h1>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">خانه</a></li>
                    <li><a href="#apps">برنامه‌ها</a></li>
                    <li><a href="#submit">ثبت برنامه</a></li>
                    <li><a href="#admin">پنل مدیریت</a></li>
                </ul>
            </nav>
        </header>

        <section id="home" class="hero">
            <div class="typing-container">
                <h2 id="typing-text"></h2>
            </div>
            <p>میکس پلی، پلتفرمی برای کشف، دانلود و به اشتراک‌گذاری برنامه‌های موبایل</p>
            <div class="buttons">
                <button class="btn btn-primary" onclick="showLoginForm()">ورود</button>
                <button class="btn btn-outline" onclick="showRegisterForm()">ثبت‌نام</button>
            </div>
        </section>

        <section id="apps" class="apps-section">
            <h2 class="section-title">برنامه‌های منتشر شده</h2>
            <div class="apps-grid">
                <div class="app-card">
                    <div class="app-image">
                        <i class="fas fa-gamepad"></i>
                    </div>
                    <div class="app-info">
                        <h3>بازی جذاب</h3>
                        <p>یک بازی سرگرم‌کننده برای گذراندن اوقات فراغت</p>
                        <a href="#" class="download-btn">دانلود</a>
                    </div>
                </div>
                
                <div class="app-card">
                    <div class="app-image">
                        <i class="fas fa-music"></i>
                    </div>
                    <div class="app-info">
                        <h3>پخش کننده موسیقی</h3>
                        <p>پخش موسیقی با کیفیت بالا و رابط کاربری زیبا</p>
                        <a href="#" class="download-btn">دانلود</a>
                    </div>
                </div>
                
                <div class="app-card">
                    <div class="app-image">
                        <i class="fas fa-camera"></i>
                    </div>
                    <div class="app-info">
                        <h3>ویرایشگر عکس</h3>
                        <p>ابزارهای حرفه‌ای برای ویرایش و بهبود عکس‌ها</p>
                        <a href="#" class="download-btn">دانلود</a>
                    </div>
                </div>
                
                <div class="app-card">
                    <div class="app-image">
                        <i class="fas fa-book"></i>
                    </div>
                    <div class="app-info">
                        <h3>کتابخانه دیجیتال</h3>
                        <p>دسترسی به هزاران کتاب الکترونیکی در موضوعات مختلف</p>
                        <a href="#" class="download-btn">دانلود</a>
                    </div>
                </div>
            </div>
        </section>

        <section id="submit" class="form-section">
            <h2 class="form-title">ثبت برنامه جدید</h2>
            <form class="app-form">
                <div class="form-group">
                    <label for="app-name">نام برنامه</label>
                    <input type="text" id="app-name" placeholder="نام برنامه را وارد کنید">
                </div>
                
                <div class="form-group">
                    <label for="app-version">نسخه برنامه</label>
                    <input type="text" id="app-version" placeholder="نسخه برنامه را وارد کنید">
                </div>
                
                <div class="form-group">
                    <label for="app-category">دسته‌بندی</label>
                    <select id="app-category">
                        <option value="">دسته‌بندی را انتخاب کنید</option>
                        <option value="game">بازی</option>
                        <option value="education">آموزشی</option>
                        <option value="entertainment">سرگرمی</option>
                        <option value="tool">ابزار</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="app-size">حجم برنامه (مگابایت)</label>
                    <input type="number" id="app-size" placeholder="حجم برنامه را وارد کنید">
                </div>
                
                <div class="form-group full-width">
                    <label for="app-description">توضیحات برنامه</label>
                    <textarea id="app-description" placeholder="توضیحات کامل درباره برنامه"></textarea>
                </div>
                
                <div class="form-group">
                    <label for="app-icon">آیکون برنامه</label>
                    <input type="file" id="app-icon">
                </div>
                
                <div class="form-group">
                    <label for="app-file">فایل برنامه (APK)</label>
                    <input type="file" id="app-file">
                </div>
                
                <button type="submit" class="submit-btn">ارسال برای بررسی</button>
            </form>
        </section>

        <section id="admin" class="admin-panel hidden">
            <div class="admin-header">
                <h2 class="admin-title">پنل مدیریت</h2>
                <button class="btn btn-outline" onclick="logout()">خروج</button>
            </div>
            
            <table class="apps-table">
                <thead>
                    <tr>
                        <th>نام برنامه</th>
                        <th>توسعه‌دهنده</th>
                        <th>تاریخ ثبت</th>
                        <th>وضعیت</th>
                        <th>عملیات</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>بازی ماجراجویی</td>
                        <td>علی محمدی</td>
                        <td>1402/05/12</td>
                        <td>در انتظار بررسی</td>
                        <td>
                            <button class="action-btn reject-btn">رد</button>
                            <button class="action-btn approve-btn">تایید</button>
                        </td>
                    </tr>
                    <tr>
                        <td>پخش‌کننده ویدیو</td>
                        <td>مریم رضایی</td>
                        <td>1402/05/10</td>
                        <td>در انتظار بررسی</td>
                        <td>
                            <button class="action-btn reject-btn">رد</button>
                            <button class="action-btn approve-btn">تایید</button>
                        </td>
                    </tr>
                    <tr>
                        <td>برنامه ورزشی</td>
                        <td>رضا حسینی</td>
                        <td>1402/05/08</td>
                        <td>تایید شده</td>
                        <td>
                            <button class="action-btn reject-btn">غیرفعال</button>
                        </td>
                    </tr>
                </tbody>
            </table>
        </section>

        <div id="login-form" class="form-section hidden">
            <h2 class="form-title">ورود به حساب کاربری</h2>
            <form class="app-form">
                <div class="form-group full-width">
                    <label for="login-email">ایمیل</label>
                    <input type="email" id="login-email" placeholder="ایمیل خود را وارد کنید">
                </div>
                
                <div class="form-group full-width">
                    <label for="login-password">رمز عبور</label>
                    <input type="password" id="login-password" placeholder="رمز عبور خود را وارد کنید">
                </div>
                
                <button type="button" class="submit-btn" onclick="login()">ورود</button>
            </form>
        </div>

        <footer>
            <p>© 2023 میکس پلی - دنیایی از برنامه‌ها. تمام حقوق محفوظ است.</p>
        </footer>
    </div>

    <script>
        // تایپ انیمیشن برای متن اصلی
        const typingText = document.getElementById('typing-text');
        const text = "میکس پلی دنیایی از برنامه ها";
        let index = 0;
        
        function typeWriter() {
            if (index < text.length) {
                typingText.innerHTML += text.charAt(index);
                index++;
                setTimeout(typeWriter, 100);
            }
        }
        
        // نمایش فرم لاگین
        function showLoginForm() {
            document.getElementById('login-form').classList.remove('hidden');
            document.getElementById('admin').classList.add('hidden');
        }
        
        // نمایش فرم ثبت‌نام
        function showRegisterForm() {
            alert('فرم ثبت‌نام به زودی اضافه خواهد شد.');
        }
        
        // لاگین به پنل ادمین
        function login() {
            document.getElementById('login-form').classList.add('hidden');
            document.getElementById('admin').classList.remove('hidden');
        }
        
        // خروج از پنل ادمین
        function logout() {
            document.getElementById('admin').classList.add('hidden');
        }
        
        // شروع انیمیشن تایپ هنگام لود صفحه
        window.onload = function() {
            typeWriter();
            
            // مدیریت اسکرول نرم برای لینک‌های منو
            document.querySelectorAll('nav a').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    const targetElement = document.querySelector(targetId);
                    
                    window.scrollTo({
                        top: targetElement.offsetTop - 20,
                        behavior: 'smooth'
                    });
                });
            });
        };
    </script>
</body>
</html>
