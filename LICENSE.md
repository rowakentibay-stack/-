<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أطباق من حول العالم</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #fff8f0;
            color: #333;
        }
        header {
            background-color: #ff6f61;
            color: white;
            text-align: center;
            padding: 20px 0;
        }
        header h1 {
            margin: 0;
            font-size: 2.5em;
        }
        nav {
            background-color: #ff9f80;
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 10px 0;
        }
        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }
        .container {
            padding: 20px;
            max-width: 1200px;
            margin: auto;
        }
        .recipe {
            background-color: #fff3e6;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 2px 2px 8px rgba(0,0,0,0.1);
        }
        .recipe h2 {
            margin-top: 0;
        }
        .recipe img {
            width: 100%;
            max-width: 400px;
            border-radius: 10px;
        }
        footer {
            text-align: center;
            background-color: #ff6f61;
            color: white;
            padding: 15px 0;
            margin-top: 30px;
        }
    </style>
</head>
<body>
    <header>
        <h1>أطباق من حول العالم</h1>
        <p>للمحبي وصفات الطعام المتنوعة</p>
    </header>

    <nav>
        <a href="#egypt">مصر</a>
        <a href="#syria">سوريا</a>
        <a href="#morocco">المغرب</a>
    </nav>

    <div class="container">
        <!-- مصر -->
        <section id="egypt" class="recipe">
            <h2>شاورما مصرية</h2>
            <img src="https://upload.wikimedia.org/wikipedia/commons/0/0b/Chicken_Shawarma.jpg" alt="شاورما مصرية">
            <p>شاورما الدجاج المصرية اللذيذة مع الخبز الطازج، الطحينة، والخضار.</p>
        </section>

        <section class="recipe">
            <h2>مغلوخية مصرية</h2>
            <img src="https://upload.wikimedia.org/wikipedia/commons/3/32/Molokhia_served_in_Bowl.jpg" alt="مغلوخية مصرية">
            <p>مغلوخية مغذية مع مرق الدجاج أو اللحم، تقدم مع الأرز الأبيض.</p>
        </section>

        <!-- سوريا -->
        <section id="syria" class="recipe">
            <h2>كبة سورية</h2>
            <img src="https://upload.wikimedia.org/wikipedia/commons/4/42/Kibbeh.jpg" alt="كبة سورية">
            <p>الكبة السورية المحشوة باللحم المفروم والصنوبر، مقرمشة ولذيذة.</p>
        </section>

        <section class="recipe">
            <h2>فتوش سوري</h2>
            <img src="https://upload.wikimedia.org/wikipedia/commons/1/1a/Fattoush_Salad.jpg" alt="فتوش سوري">
            <p>سلطة فتوش منعشة مع خبز محمص وخضار متنوعة وصوص الليمون والزيت.</p>
        </section>

        <!-- المغرب -->
        <section id="morocco" class="recipe">
            <h2>كسكسي مغربي</h2>
            <img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Couscous_with_vegetables.jpg" alt="كسكسي مغربي">
            <p>الكسكسي المغربي مع الخضار المطهوة على البخار، متبل بالبهارات المغربية التقليدية.</p>
        </section>

        <section class="recipe">
            <h2>طاجين مغربي بالدجاج والزيتون</h2>
            <img src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Moroccan_Chicken_Tagine.jpg" alt="طاجين مغربي">
            <p>طبق طاجين بالدجاج والزيتون والطماطم، مطهو ببطء مع التوابل المغربية.</p>
        </section>
    </div>

    <footer>
        جميع الحقوق محفوظة © 2025
    </footer>
</body>
</html>
