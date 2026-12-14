<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Malaz Digital Studio</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #fbf8f1;
    color: #172033;
}

header {
    background: linear-gradient(135deg,#101827,#26354b);
    color: white;
    text-align: center;
    padding: 65px 20px;
    border-bottom: 5px solid #d8b879;
}

header h1 {
    color: #e6c98e;
    font-size: 38px;
}

header p {
    font-size: 18px;
    line-height: 2;
}

nav {
    background: #172033;
    padding: 18px;
    text-align: center;
}

nav a {
    color: #e6c98e;
    text-decoration: none;
    margin: 12px;
    font-weight: bold;
}

section {
    padding: 45px 7%;
}

h2 {
    text-align: center;
    color: #94713b;
    margin-bottom: 30px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 15px;
    border: 1px solid #e3d4b7;
    box-shadow: 0 5px 15px #00000010;
    text-align: center;
}

.card h3 {
    color: #172033;
}

.card p {
    line-height: 1.9;
    color: #666;
}

img {
    max-width: 100%;
    border-radius: 10px;
}

button, .btn {
    display: inline-block;
    background: #c9a45e;
    color: #172033;
    border: none;
    padding: 13px 22px;
    border-radius: 8px;
    font-weight: bold;
    text-decoration: none;
    cursor: pointer;
}

button:hover, .btn:hover {
    background: #e6c98e;
}

input, select, textarea {
    width: 100%;
    padding: 13px;
    margin: 10px 0;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-size: 15px;
}

form {
    max-width: 650px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 15px;
}

.contact {
    background: #172033;
    color: white;
    text-align: center;
    padding: 35px;
    border-radius: 15px;
    line-height: 2.3;
}

.contact strong {
    color: #e6c98e;
}

footer {
    background: #101827;
    color: #e6c98e;
    text-align: center;
    padding: 25px;
}
</style>
</head>

<body>

<header>
    <h1>Malaz Digital Studio</h1>
    <h3>Malaz Sulieman Hassan</h3>

    <p>
        أناقة في التفاصيل<br>
        جودة واحترافية في الخدمات الرقمية
    </p>

    <a href="#services" class="btn">اكتشفي خدماتنا</a>
</header>

<nav>
    <a href="#services">الخدمات</a>
    <a href="#certificates">الشهادات</a>
    <a href="#portfolio">أعمالي</a>
    <a href="#order">الطلبات</a>
    <a href="#contact">التواصل</a>
</nav>

<section id="services">
    <h2>خدماتنا الرقمية</h2>

    <div class="cards">

        <div class="card">
            <h3>تصميم CV</h3>
            <p>تصميم سيرة ذاتية احترافية للتقديم للوظائف.</p>
        </div>

        <div class="card">
            <h3>Microsoft Office</h3>
            <p>كتابة وتنسيق ملفات Word وExcel.</p>
        </div>

        <div class="card">
            <h3>PowerPoint</h3>
            <p>تصميم عروض تقديمية احترافية.</p>
        </div>

        <div class="card">
            <h3>Data Entry</h3>
            <p>إدخال البيانات وتنظيم الجداول.</p>
        </div>

        <div class="card">
            <h3>تصميم المواقع</h3>
            <p>إنشاء صفحات ومواقع إلكترونية بسيطة.</p>
        </div>

        <div class="card">
            <h3>كتابة النصوص</h3>
            <p>تفريغ التسجيلات وتنسيق المستندات.</p>
        </div>

    </div>
</section>

<section id="certificates">
    <h2>شهاداتي ودوراتي التدريبية</h2>

    <div class="cards">

        <div class="card">
            <img src="office.jpg" alt="Microsoft Office">
            <h3>Microsoft Office</h3>
            <p>تدريب على برامج الأوفيس لمدة 12 ساعة.</p>
        </div>

        <div class="card">
            <img src="data-entry.jpg" alt="Data Entry">
            <h3>Data Entry</h3>
            <p>دورة تدريبية في إدخال البيانات.</p>
        </div>

        <div class="card">
            <img src="ai.jpg" alt="AI">
            <h3>AI & Machine Learning</h3>
            <p>التعرف على الذكاء الاصطناعي وتعلم الآلة.</p>
        </div>

        <div class="card">
            <img src="cyber1.jpg" alt="Cyber Security">
            <h3>Cyber Security</h3>
            <p>تدريب في الأمن السيبراني لمدة 25 ساعة.</p>
        </div>

        <div class="card">
            <img src="cyber2.jpg" alt="Cyber Security">
            <h3>Cyber Security</h3>
            <p>تدريب لمدة 20 ساعة بتقدير ممتاز.</p>
        </div>

    </div>
</section>

<section id="portfolio">
    <h2>نماذج من أعمالي على Excel</h2>

    <div class="cards">

        <div class="card">
            <img src="excel1.png" alt="بيانات الموظفين">
            <h3>بيانات الموظفين</h3>
            <p>تنظيم بيانات الموظفين والتواريخ والتقييمات.</p>
        </div>

        <div class="card">
            <img src="excel2.png" alt="مصروفات التسويق">
            <h3>مصروفات التسويق</h3>
            <p>متابعة المصروفات الشهرية والنسب والإجماليات.</p>
        </div>

        <div class="card">
            <img src="excel3.png" alt="الرواتب">
            <h3>الرواتب والبدلات</h3>
            <p>تنظيم الرواتب والحوافز والاستقطاعات.</p>
        </div>

    </div>
</section>

<section id="order">
    <h2>اطلبي خدمتك</h2>

    <form id="orderForm">

        <input type="text" id="name"
        placeholder="اسمك" required>

        <input type="tel" id="phone"
        placeholder="رقم واتسابك" required>

        <select id="service">
            <option>تصميم CV</option>
            <option>إدخال بيانات</option>
            <option>Excel</option>
            <option>PowerPoint</option>
            <option>تصميم موقع</option>
            <option>كتابة وتنسيق ملفات</option>
            <option>خدمة أخرى</option>
        </select>

        <textarea id="details"
        placeholder="اكتبي تفاصيل طلبك" required></textarea>

        <button type="submit">إرسال الطلب عبر واتساب</button>

    </form>
</section>

<section id="contact">
    <h2>تواصلي معي</h2>

    <div class="contact">

        <h2>Malaz Sulieman Hassan</h2>

        <p>واتساب: 0903812352</p>

        <p>تلغرام: Malaz Sulieman</p>

        <p>حساب أووكاش:</p>

        <strong>24177304100001</strong>

        <br><br>

        <a class="btn"
        href="https://wa.me/249903812352">
        تواصلي عبر واتساب
        </a>

        <br><br>

        <a class="btn"
        href="https://t.me/+249903812352">
        تواصلي عبر تلغرام
        </a>

    </div>
</section>

<footer>
    <p>© 2026 Malaz Digital Studio</p>
    <p>جميع الحقوق محفوظة</p>
</footer>

<script>

document.getElementById("orderForm")
.addEventListener("submit", function(e) {

    e.preventDefault();

    let name = document.getElementById("name").value;
    let phone = document.getElementById("phone").value;
    let service = document.getElementById("service").value;
    let details = document.getElementById("details").value;

    let message =
    "طلب جديد من الموقع\n" +
    "الاسم: " + name + "\n" +
    "رقم التواصل: " + phone + "\n" +
    "الخدمة: " + service + "\n" +
    "التفاصيل: " + details;

    let url =
    "https://wa.me/249903812352?text=" +
    encodeURIComponent(message);

    window.open(url, "_blank");

});

</script>

</body>
</html>