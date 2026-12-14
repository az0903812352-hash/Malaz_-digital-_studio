<!-- قسم مشاريعي -->
<section id="projects" class="projects-section">

    <h2>مشاريعي وأعمالي</h2>
    <p class="section-description">
        نماذج من أعمالي ومشاريعي في مجال علوم الحاسوب وتصميم الأنظمة.
    </p>

    <div class="projects-container">

        <!-- مشروع مقارنة النتائج -->
        <div class="project-card">

            <img
                src="images/result-project.jpg"
                alt="مشروع مقارنة نتائج الطلاب"
            >

            <div class="project-info">

                <h3>نظام مقارنة نتائج الطلاب</h3>

                <p>
                    مشروع إلكتروني يساعد في إدخال بيانات الطلاب
                    والدرجات وحساب المجموع والنسبة المئوية،
                    مع عرض الإحصائيات ومقارنة النتائج.
                </p>

                <div class="project-tags">
                    <span>HTML</span>
                    <span>CSS</span>
                    <span>JavaScript</span>
                </div>

                <a
                    href="https://az0903812352-hash.github.io/Result--Compare/Result.html"
                    target="_blank"
                    class="project-button"
                >
                    مشاهدة المشروع
                </a>

            </div>
        </div>

        <!-- مشروع PowerPoint -->
        <div class="project-card">

            <img
                src="images/powerpoint-project.jpg"
                alt="مشروع PowerPoint"
            >

            <div class="project-info">

                <h3>مشروع Microsoft PowerPoint</h3>

                <p>
                    تصميم عروض تقديمية منظمة واحترافية،
                    باستخدام تنسيق الشرائح والنصوص والصور
                    وتقديم المعلومات بطريقة واضحة وجذابة.
                </p>

                <div class="project-tags">
                    <span>PowerPoint</span>
                    <span>Presentation Design</span>
                </div>

                <a
                    href="https://wa.me/249903812352"
                    target="_blank"
                    class="project-button"
                >
                    اطلب عرضاً تقديمياً
                </a>

            </div>
        </div>

    </div>
</section>

<style>
.projects-section {
    padding: 60px 20px;
    text-align: center;
    background: #fffaf4;
}

.projects-section h2 {
    color: #70451f;
    font-size: 30px;
    margin-bottom: 10px;
}

.section-description {
    color: #777;
    margin-bottom: 35px;
}

.projects-container {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(260px, 1fr));
    gap: 25px;
    max-width: 1000px;
    margin: auto;
}

.project-card {
    background: white;
    border-radius: 18px;
    overflow: hidden;
    box-shadow: 0 5px 20px #00000012;
    text-align: right;
}

.project-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
}

.project-info {
    padding: 22px;
}

.project-info h3 {
    color: #70451f;
    margin-bottom: 12px;
}

.project-info p {
    color: #555;
    line-height: 1.9;
}

.project-tags {
    margin: 18px 0;
}

.project-tags span {
    display: inline-block;
    background: #f2e5d5;
    color: #70451f;
    padding: 7px 12px;
    border-radius: 20px;
    margin: 3px;
    font-size: 12px;
}

.project-button {
    display: inline-block;
    background: #70451f;
    color: white;
    text-decoration: none;
    padding: 11px 20px;
    border-radius: 9px;
}

.project-button:hover {
    background: #a87945;
}
</style>
