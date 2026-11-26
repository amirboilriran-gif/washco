
نکات تکمیلی را در کد اعمال کردم. موارد زیر را فقط با اطلاعات واقعی خودت می‌شود کامل کرد و حدس نزدم:

عکس‌ها: عکس واقعی ندارم، پس مسیرها همان images/... ماندند.
دامنه: دامنه واقعی را نمی‌دانم، پس در canonical یک نمونه گذاشتم.
CE، ISO و قیمت: مدرک و قیمت نداده بودی. جای آن‌ها را آماده کردم و کامنت گذاشتم تا بعداً پر شود.

فقط بخش‌های تغییر کرده را بگذار جای بخش‌های قبلی:
۱. نام انگلیسی برند در Schema (داخل <head>)
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "واش صنعت",
  "alternateName": "Wash Sanat",
  "telephone": "+989195642520",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "صفادشت",
    "addressCountry": "IR"
  }
}
</script>

۲. لوگو در هدر
<div class="logo">واش صنعت <small style="font-size:.6em;opacity:.8;font-weight:normal">Wash Sanat</small></div>

۳. بخش مدارک و استانداردها (بعد از بخش features)
<!-- فقط در صورت داشتن مدرک معتبر، توضیح‌های داخل کامنت را فعال کن -->
<section id="standards" class="seo-text">
  <div class="container">
    <h2 class="title">کیفیت و استاندارد دستگاه‌های قالیشویی</h2>
    <p>دستگاه‌های قالیشویی واش صنعت با مصالح مقاوم و کنترل کیفیت در صفادشت تولید می‌شوند.</p>
    <!-- <p>دارای گواهی CE / ISO 9001 (شماره و تصویر مدرک را اضافه کن)</p> -->
  </div>
</section>

۴. بخش قیمت (قبل از بخش faq)
<!-- قیمت‌ها را وارد کن، سپس کامنت را بردار -->
<!--
<section id="price">
  <div class="container">
    <h2 class="title">قیمت دستگاه قالیشویی</h2>
    <table>
      <tr><th>محصول</th><th>ظرفیت</th><th>قیمت</th></tr>
      <tr><td>قالیشویی میزی</td><td>...</td><td>...</td></tr>
      <tr><td>قالیشویی ریلی</td><td>...</td><td>...</td></tr>
      <tr><td>آبگیر فرش</td><td>...</td><td>...</td></tr>
    </table>
  </div>
</section>
-->
<p style="text-align:center">برای قیمت روز دستگاه قالیشویی با <a href="tel:09195642520"><strong>09195642520</strong></a> تماس بگیرید.</p>

۵. فوتر
<footer>
  <p>© تمامی حقوق برای واش صنعت (Wash Sanat) محفوظ است</p>
  <p>آدرس: صفادشت | تلفن: <a href="tel:09195642520">09195642520</a></p>
</footer>

۶. canonical
<link rel="canonical" href="https://YOUR-DOMAIN.ir/">
