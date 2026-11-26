
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>واش صعنت تولید کننده ماشین الات قالیشویی</title>
  <meta name="description" content="دستگاه قالیشویی">
  <link href="https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Vazirmatn, Tahoma, sans-serif; line-height: 1.8; color: #333; background: #f7f9fc; }
    a { text-decoration: none; color: inherit; }
    .container { width: 90%; max-width: 1100px; margin: auto; }

    /* هدر */
    header { background: #0b3d91; color: #fff; position: sticky; top: 0; z-index: 10; box-shadow: 0 2px 8px rgba(0,0,0,.2); }
    header .container { display: flex; justify-content: space-between; align-items: center; padding: 15px 0; flex-wrap: wrap; gap: 10px; }
    .logo { font-size: 1.5rem; font-weight: bold; }
    nav a { margin: 0 12px; transition: .3s; }
    nav a:hover { color: #ffc107; }

    /* بخش اصلي */
    .hero { background: linear-gradient(135deg, #0b3d91, #1e88e5); color: #fff; text-align: center; padding: 100px 20px; }
    .hero h1 { font-size: 2.3rem; margin-bottom: 15px; }
    .hero p { font-size: 1.1rem; margin-bottom: 30px; opacity: .9; }
    .btn { display: inline-block; background: #ffc107; color: #222; padding: 12px 30px; border-radius: 30px; font-weight: bold; transition: .3s; }
    .btn:hover { background: #fff; transform: translateY(-3px); }

    /* بخش‌ها */
    section { padding: 70px 0; }
    .title { text-align: center; font-size: 1.8rem; color: #0b3d91; margin-bottom: 40px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 25px; }
    .card { background: #fff; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,.08); transition: .3s; }
    .card:hover { transform: translateY(-8px); }
    .card img { width: 100%; height: 200px; object-fit: cover; background: #dde5f0; }
    .card-body { padding: 20px; }
    .card h3 { color: #0b3d91; margin-bottom: 8px; }

    /* ويژگي‌ها */
    .features { background: #fff; }
    .feature { text-align: center; padding: 20px; }
    .feature .icon { font-size: 2.8rem; margin-bottom: 10px; }

    /* تماس */
    .contact-box { background: #fff; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,.08); }
    .contact-box p { margin-bottom: 12px; font-size: 1.05rem; }

    footer { background: #08285e; color: #ccc; text-align: center; padding: 20px; }

    /* دکمه شناور تماس */
    .float-call { position: fixed; bottom: 20px; left: 20px; background: #25d366; color: #fff; width: 60px; height: 60px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 1.7rem; box-shadow: 0 4px 12px rgba(0,0,0,.3); }

    @media (max-width: 600px) {
      .hero h1 { font-size: 1.6rem; }
      header .container { justify-content: center; }
      nav a { margin: 0 6px; font-size: .9rem; }
    }
  </style>
</head>
<body>

  <header>
    <div class="container">
      <div class="logo">??واش صعنت</div>
      <nav>
        <a href="#products">محصولات</a>
        <a href="#about">درباره ما</a>
        <a href="#contact">تماس</a>
      </nav>
    </div>
  </header>

  <div class="hero">
    <h1>توليدکننده تجهيزات صنعتي</h1>
    <p>کيفيت بالا، قيمت مناسب، خدمات پس از فروش</p>
    <a href="#contact" class="btn">مشاوره رايگان</a>
  </div>

  <section id="products">
    <div class="container">
      <h2 class="title">محصولات ما</h2>
      <div class="grid">
        <div class="card">
          <img src="product1.jpg" alt="محصول ?">
          <div class="card-body">
            <h3>محصول اول</h3>
            <p>توضيح کوتاه درباره محصول و کاربرد آن.</p>
          </div>
        </div>
        <div class="card">
          <img src="product2.jpg" alt="محصول ?">
          <div class="card-body">
            <h3>محصول دوم</h3>
            <p>توضيح کوتاه درباره محصول و کاربرد آن.</p>
          </div>
        </div>
        <div class="card">
          <img src="product3.jpg" alt="محصول ?">
          <div class="card-body">
            <h3>محصول سوم</h3>
            <p>توضيح کوتاه درباره محصول و کاربرد آن.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="features" id="about">
    <div class="container">
      <h2 class="title">چرا ما؟</h2>
      <div class="grid">
        <div class="feature"><div class="icon">??</div><h3>کيفيت ساخت</h3><p>استفاده از بهترين مواد اوليه</p></div>
        <div class="feature"><div class="icon">??</div><h3>ارسال به سراسر کشور</h3><p>تحويل سريع و مطمئن</p></div>
        <div class="feature"><div class="icon">???</div><h3>خدمات پس از فروش</h3><p>پشتيباني و تأمين قطعات</p></div>
        <div class="feature"><div class="icon">??</div><h3>گارانتي</h3><p>ضمانت کيفيت محصولات</p></div>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="container">
      <h2 class="title">تماس با ما</h2>
      <div class="contact-box">
        <p>?? تلفن: <a href="tel:02100000000">???-????????</a></p>
        <p>?? موبايل: <a href="tel:09120000000">????-???-????</a></p>
        <p>?? آدرس: شهر، خيابان، پلاک</p>
        <p>?? ساعت کاري: شنبه تا پنجشنبه ? تا ??</p>
      </div>
    </div>
  </section>

  <footer>
    <p>© ???? تمامي حقوق براي نام شرکت محفوظ است.</p>
  </footer>

  <a href="tel:09120000000" class="float-call" title="تماس">??</a>

</body>
</html>
