<!DOCTYPE html>
<html lang="ar" dir="rtl">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta name="description" content="القرار - موقع تسجيلات شبه الطبي">

    <meta name="keywords"
          content="شبه الطبي, تسجيل شبه الطبي, مسابقة شبه الطبي, وزارة الصحة, القرار">

    <title>القرار | موقع تسجيلات شبه الطبي</title>

    <link rel="icon" href="img/favicon.ico">


    <!-- =========================================================
         GOOGLE FONTS
         ========================================================= -->

    <link rel="preconnect" href="https://fonts.googleapis.com">

    <link rel="preconnect"
          href="https://fonts.gstatic.com"
          crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Noto+Naskh+Arabic:wght@400;500;600;700&display=swap"
          rel="stylesheet">


    <!-- =========================================================
         BOOTSTRAP
         ========================================================= -->

    <link rel="stylesheet"
          href="administration/assets/css/bootstrap-rtl.css">

    <link href="css/bootstrap.min.css"
          rel="stylesheet">


    <!-- =========================================================
         CHARTE GRAPHIQUE
         ========================================================= -->

    <style>

        :root {

            --charte-primary: #00566C;
            --charte-secondary: #00AEB1;

            --charte-light: #EAF3F2;
            --charte-dark: #192B2A;

            --charte-white: #FFFFFF;

            --charte-border: #D7E6E4;

            --charte-placeholder: #607875;

            --charte-green: #276749;
            --charte-green-hover: #1F5138;

            --charte-danger: #C0392B;
        }


        /* =====================================================
           RESET
           ===================================================== */

        * {
            box-sizing: border-box;
        }


        html {

            scroll-behavior: smooth;

        }


        body {

            margin: 0;
            padding: 0;

            min-height: 100vh;

            background:
                var(--charte-light);

            color:
                var(--charte-dark);

            font-family:
                "DM Sans",
                "Noto Naskh Arabic",
                sans-serif;

            line-height: 1.7;

            overflow-x: hidden;
        }


        a {

            text-decoration: none;

        }


        /* =====================================================
           TYPOGRAPHIE ARABE
           ===================================================== */

        .brand-name,
        .nav-link-custom,
        .nav-login,
        .hero-label,
        .hero-title,
        .section-label,
        .section-title,
        .section-description,
        .decision-description,
        .decision-title,
        .decision-button,
        .footer-text,
        .footer-brand {

            font-family:
                "Noto Naskh Arabic",
                "DM Sans",
                sans-serif;
        }


        /* =====================================================
           NAVBAR
           IDENTIQUE À INDEX.HTML
           ===================================================== */

        .main-navbar {

            width: 100%;

            background:
                var(--charte-white);

            border-bottom:
                1px solid var(--charte-border);

            box-shadow:
                0 4px 18px
                rgba(0, 86, 108, 0.08);

            position: relative;

            z-index: 1000;
        }


        .navbar-inner {

            min-height: 90px;

            display: flex;

            align-items: center;

            justify-content: space-between;

            gap: 25px;
        }


        /* =====================================================
           BRAND
           ===================================================== */

        .brand {

            display: flex;

            align-items: center;

            gap: 13px;

            flex-shrink: 0;
        }


        .brand-logo {

            width: 68px;

            height: 68px;

            object-fit: contain;
        }


        .brand-name {

            margin: 0;

            color:
                var(--charte-primary);

            font-size: 25px;

            font-weight: 700;

            line-height: 1.3;
        }


        /* =====================================================
           NAVIGATION
           ===================================================== */

        .main-navigation {

            display: flex;

            align-items: center;

            justify-content: flex-start;

            gap: 4px;

            flex-wrap: wrap;
        }


        .nav-link-custom {

            position: relative;

            display: inline-flex;

            align-items: center;

            justify-content: center;

            padding: 10px 15px;

            color:
                var(--charte-primary);

            font-size: 17px;

            font-weight: 600;

            border-radius: 7px;

            transition:
                color .25s ease,
                background-color .25s ease;
        }


        .nav-link-custom:hover {

            color:
                var(--charte-secondary);

            background:
                rgba(0, 174, 177, 0.07);
        }


        /* القرار = الصفحة الحالية */

        .nav-link-custom.active {

            color:
                var(--charte-secondary);
        }


        .nav-link-custom.active::after {

            content: "";

            position: absolute;

            right: 15px;

            left: 15px;

            bottom: 2px;

            height: 2px;

            border-radius: 3px;

            background:
                var(--charte-secondary);
        }


        /* =====================================================
           LOGIN NAV BUTTON
           ===================================================== */

        .nav-login {

            display: inline-flex;

            align-items: center;

            justify-content: center;

            padding: 10px 22px;

            margin-right: 5px;

            border-radius: 7px;

            background:
                var(--charte-primary);

            border:
                1px solid var(--charte-primary);

            color:
                var(--charte-white) !important;

            font-size: 17px;

            font-weight: 600;

            transition:
                all .3s ease;
        }


        .nav-login:hover {

            background:
                var(--charte-secondary);

            border-color:
                var(--charte-secondary);

            color:
                var(--charte-white) !important;

            transform:
                translateY(-2px);
        }


        /* =====================================================
           HERO
           ===================================================== */

        .decision-hero {

            position: relative;

            min-height: 330px;

            display: flex;

            align-items: center;

            justify-content: center;

            overflow: hidden;

            background:

                linear-gradient(
                    135deg,
                    rgba(0, 86, 108, 0.97),
                    rgba(0, 174, 177, 0.88)
                ),

                url("img/carousel-1.jpg");

            background-size: cover;

            background-position: center;
        }


        /* Décoration */

        .decision-hero::before {

            content: "";

            position: absolute;

            width: 500px;

            height: 500px;

            border-radius: 50%;

            background:
                rgba(255,255,255,0.07);

            top: -250px;

            left: -150px;
        }


        .decision-hero::after {

            content: "";

            position: absolute;

            width: 380px;

            height: 380px;

            border-radius: 50%;

            background:
                rgba(255,255,255,0.06);

            bottom: -230px;

            right: -120px;
        }


        .hero-content {

            position: relative;

            z-index: 2;

            text-align: center;

            padding:
                65px 20px;
        }


        .hero-label {

            display: inline-flex;

            align-items: center;

            justify-content: center;

            padding:
                7px 22px;

            margin-bottom: 18px;

            border-radius: 30px;

            background:
                rgba(255,255,255,0.13);

            border:
                1px solid
                rgba(255,255,255,0.30);

            color:
                var(--charte-white);

            font-size: 18px;

            font-weight: 600;
        }


        .hero-title {

            margin: 0;

            color:
                var(--charte-white);

            font-size:
                clamp(42px, 6vw, 64px);

            font-weight: 700;

            line-height: 1.4;

            text-shadow:
                0 3px 15px
                rgba(0,86,108,.45);
        }


        /* =====================================================
           INFORMATION SECTION
           ===================================================== */

        .decision-section {

            padding:
                75px 0 90px;

            background:
                var(--charte-light);
        }


        .section-header {

            max-width: 850px;

            margin:
                0 auto 45px;

            text-align: center;
        }


        .section-label {

            display: block;

            margin-bottom: 8px;

            color:
                var(--charte-secondary);

            font-size: 18px;

            font-weight: 700;
        }


        .section-title {

            margin:
                0 0 15px;

            color:
                var(--charte-primary);

            font-size:
                clamp(27px, 4vw, 38px);

            font-weight: 700;

            line-height: 1.6;
        }


        .section-description {

            margin: 0;

            color:
                var(--charte-placeholder);

            font-size: 18px;

            line-height: 1.9;
        }


        /* =====================================================
           DECISION CARD
           ===================================================== */

        .decision-card {

            max-width: 850px;

            margin: auto;

            background:
                var(--charte-white);

            border:
                1px solid var(--charte-border);

            border-radius: 16px;

            overflow: hidden;

            box-shadow:
                0 12px 35px
                rgba(0,86,108,.10);

            transition:
                transform .3s ease,
                box-shadow .3s ease;
        }


        .decision-card:hover {

            transform:
                translateY(-5px);

            box-shadow:
                0 18px 45px
                rgba(0,86,108,.15);
        }


        /* =====================================================
           IMAGE
           ===================================================== */

        .decision-image-wrapper {

            position: relative;

            overflow: hidden;

            height: 300px;

            background:
                var(--charte-light);
        }


        .decision-image {

            width: 100%;

            height: 100%;

            object-fit: cover;

            display: block;

            transition:
                transform .5s ease;
        }


        .decision-card:hover .decision-image {

            transform:
                scale(1.03);
        }


        /* =====================================================
           CARD CONTENT
           ===================================================== */

        .decision-content {

            padding:
                38px 40px 42px;

            text-align: center;
        }


        .decision-icon {

            width: 72px;

            height: 72px;

            margin:
                -72px auto 20px;

            position: relative;

            z-index: 5;

            display: flex;

            align-items: center;

            justify-content: center;

            border-radius: 50%;

            background:
                var(--charte-white);

            border:
                5px solid var(--charte-white);

            box-shadow:
                0 5px 20px
                rgba(0,86,108,.15);

            color:
                var(--charte-danger);

            font-size: 31px;
        }


        .decision-title {

            margin:
                0 0 20px;

            color:
                var(--charte-primary);

            font-size:
                clamp(24px, 3vw, 31px);

            font-weight: 700;

            line-height: 1.6;
        }


        .decision-description {

            max-width: 720px;

            margin:
                0 auto 12px;

            color:
                var(--charte-dark);

            font-size: 19px;

            font-weight: 500;

            line-height: 2;
        }


        .decision-subtitle {

            margin:
                0 auto 30px;

            color:
                var(--charte-placeholder);

            font-family:
                "Noto Naskh Arabic",
                sans-serif;

            font-size: 18px;

            line-height: 1.9;
        }


        /* =====================================================
           PDF BUTTON
           ===================================================== */

        .decision-button {

            display: inline-flex;

            align-items: center;

            justify-content: center;

            gap: 10px;

            min-width: 210px;

            padding:
                13px 28px;

            border-radius: 7px;

            background:
                var(--charte-green);

            border:
                1px solid var(--charte-green);

            color:
                var(--charte-white) !important;

            font-size: 19px;

            font-weight: 600;

            box-shadow:
                0 8px 20px
                rgba(39,103,73,.20);

            transition:
                all .3s ease;
        }


        .decision-button:hover {

            background:
                var(--charte-green-hover);

            border-color:
                var(--charte-green-hover);

            color:
                var(--charte-white) !important;

            transform:
                translateY(-3px);

            box-shadow:
                0 12px 25px
                rgba(39,103,73,.28);
        }


        .decision-button i {

            font-size: 21px;

            color:
                var(--charte-white);
        }


        /* =====================================================
           FOOTER
           ===================================================== */

        .footer {

            padding:
                28px 0;

            background:
                var(--charte-primary);

            color:
                var(--charte-white);
        }


        .footer-inner {

            display: flex;

            align-items: center;

            justify-content: space-between;

            gap: 20px;
        }


        .footer-text {

            margin: 0;

            color:
                var(--charte-white);

            font-size: 16px;

            font-weight: 500;
        }


        .footer-brand {

            color:
                rgba(255,255,255,.80);

            font-family:
                "DM Sans",
                sans-serif;

            font-size: 14px;

            font-weight: 500;
        }


        /* =====================================================
           BACK TO TOP
           ===================================================== */

        .back-top {

            position: fixed;

            right: 25px;

            bottom: 25px;

            width: 45px;

            height: 45px;

            display: flex;

            align-items: center;

            justify-content: center;

            border-radius: 7px;

            background:
                var(--charte-secondary);

            border:
                1px solid var(--charte-secondary);

            color:
                var(--charte-white);

            font-size: 21px;

            box-shadow:
                0 6px 18px
                rgba(0,86,108,.25);

            z-index: 999;

            opacity: 0;

            visibility: hidden;

            transition:
                all .3s ease;
        }


        .back-top.show {

            opacity: 1;

            visibility: visible;
        }


        .back-top:hover {

            background:
                var(--charte-primary);

            border-color:
                var(--charte-primary);

            color:
                var(--charte-white);

            transform:
                translateY(-3px);
        }


        /* =====================================================
           RESPONSIVE
           ===================================================== */

        @media (max-width: 991.98px) {

            .navbar-inner {

                min-height: 82px;

                padding:
                    10px 15px;
            }


            .main-navigation {

                justify-content: center;

                width: 100%;

                padding-bottom: 10px;
            }


            .brand {

                margin: auto;
            }


            .nav-login {

                margin-right: 0;
            }


            .decision-section {

                padding:
                    60px 15px 70px;
            }
        }


        @media (max-width: 767.98px) {

            .navbar-inner {

                flex-direction: column;

                gap: 7px;
            }


            .main-navigation {

                flex-direction: column;

                width: 100%;

                gap: 2px;
            }


            .nav-link-custom,
            .nav-login {

                width: 100%;

                text-align: center;
            }


            .nav-link-custom.active::after {

                display: none;
            }


            .decision-hero {

                min-height: 280px;
            }


            .hero-content {

                padding:
                    50px 18px;
            }


            .hero-title {

                font-size: 38px;
            }


            .decision-image-wrapper {

                height: 230px;
            }


            .decision-content {

                padding:
                    35px 23px 38px;
            }


            .decision-description {

                font-size: 17px;
            }


            .footer-inner {

                flex-direction: column;

                text-align: center;
            }
        }


        @media (max-width: 575.98px) {

            .brand-logo {

                width: 58px;

                height: 58px;
            }


            .brand-name {

                font-size: 21px;
            }


            .decision-hero {

                min-height: 250px;
            }


            .hero-title {

                font-size: 33px;
            }


            .hero-label {

                font-size: 16px;

                padding:
                    6px 16px;
            }


            .decision-image-wrapper {

                height: 200px;
            }


            .decision-content {

                padding:
                    30px 18px 35px;
            }


            .decision-title {

                font-size: 24px;
            }


            .decision-description {

                font-size: 16px;

                line-height: 1.9;
            }


            .decision-subtitle {

                font-size: 16px;
            }


            .decision-button {

                width: 100%;

                min-width: 0;
            }


            .back-top {

                right: 15px;

                bottom: 15px;
            }
        }

    </style>

</head>


<body>


<!-- =========================================================
     NAVBAR
     EXACTEMENT COMME INDEX.HTML
     ========================================================= -->

<header class="main-navbar">

    <div class="container">

        <div class="navbar-inner">


            <!-- Logo -->

            <a href="index.html"
               class="brand"
               aria-label="وزارة الصحة">

                <img src="img/logo.png"
                     alt="وزارة الصحة"
                     class="brand-logo">

                <span class="brand-name">
                    وزارة الصحة
                </span>

            </a>


            <!-- Navigation -->

            <nav class="main-navigation"
                 aria-label="القائمة الرئيسية">


                <!-- Accueil -->

                <a href="index.html"
                   class="nav-link-custom">

                    الصفحة الرئيسية

                </a>


                <!-- Formulaire -->

                <a href="docs/formulaire.pdf"
                   target="_blank"
                   rel="noopener noreferrer"
                   class="nav-link-custom">

                    تحميل استمارة المعلومات

                </a>


                <!-- القرار : PAGE ACTIVE -->

                <a href="arrete.html"
                   class="nav-link-custom active">

                    القرار

                </a>


                <!-- Login -->

                <a href="login.html"
                   class="nav-login">

                    دخول إلى الحساب

                </a>


            </nav>

        </div>

    </div>

</header>



<!-- =========================================================
     HERO
     ========================================================= -->

<section class="decision-hero">

    <div class="hero-content">

        <div class="hero-label">

            وزارة الصحة

        </div>


        <h1 class="hero-title">

            القرار

        </h1>

    </div>

</section>



<!-- =========================================================
     DECISION SECTION
     ========================================================= -->

<section class="decision-section">

    <div class="container">


        <!-- INTRODUCTION -->

        <div class="section-header">

            <span class="section-label">

                المعلومات الرسمية

            </span>


            <h2 class="section-title">

                القرار المتعلق بمسابقة التكوين المتخصص

            </h2>


            <p class="section-description">

                يمكنكم الاطلاع على القرار الرسمي المتعلق بفتح
                مسابقة على أساس الاختبارات للالتحاق بالتكوين
                المتخصص لسلك مساعدي التمريض للصحة العمومية.

            </p>

        </div>



        <!-- =================================================
             DECISION CARD
             ================================================= -->

        <div class="decision-card">


            <!-- Image -->

            <div class="decision-image-wrapper">

                <img src="img/service-1.jpg"
                     alt="مساعد تمريض للصحة العمومية"
                     class="decision-image">

            </div>



            <!-- Content -->

            <div class="decision-content">


                <!-- PDF ICON -->

                <div class="decision-icon">

                    <i class="fas fa-file-pdf"></i>

                </div>



                <h3 class="decision-title">

                    مساعد تمريض للصحة العمومية

                </h3>



                <p class="decision-description">

                    يتضمن فتح مسابقة على أساس الاختبارات
                    للالتحاق بالتكوين المتخصص لسلك مساعدي
                    التمريض للصحة العمومية.

                </p>


                <p class="decision-subtitle">

                    رتبة مساعد التمريض للصحة العمومية.

                </p>



                <!-- PDF BUTTON -->

                <a href="docs/3_Aides_Soigants.pdf"
                   target="_blank"
                   rel="noopener noreferrer"
                   class="decision-button">

                    <i class="fas fa-file-pdf"></i>

                    إقرأ القرار

                </a>

            </div>

        </div>

    </div>

</section>



<!-- =========================================================
     FOOTER
     ========================================================= -->

<footer class="footer">

    <div class="container">

        <div class="footer-inner">


            <p class="footer-text">

                موقع تسجيلات شبه الطبي

            </p>


            <div class="footer-brand">

                MS - DSII © 2024

            </div>


        </div>

    </div>

</footer>



<!-- =========================================================
     BACK TO TOP
     ========================================================= -->

<a href="#"
   class="back-top"
   id="backTop"
   aria-label="العودة إلى الأعلى">

    ↑

</a>



<!-- =========================================================
     JAVASCRIPT
     ========================================================= -->

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0/dist/js/bootstrap.bundle.min.js"></script>


<!-- Font Awesome pour l'icône PDF -->

<script src="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/js/all.min.js"></script>


<script>

    document.addEventListener(
        "DOMContentLoaded",
        function () {

            const backTop =
                document.getElementById("backTop");


            window.addEventListener(
                "scroll",
                function () {

                    if (window.scrollY > 300) {

                        backTop.classList.add("show");

                    } else {

                        backTop.classList.remove("show");

                    }

                }
            );


            backTop.addEventListener(
                "click",
                function (event) {

                    event.preventDefault();

                    window.scrollTo({

                        top: 0,

                        behavior: "smooth"

                    });

                }
            );

        }
    );

</script>


</body>

</html>