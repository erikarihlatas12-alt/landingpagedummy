# landingpagedummy
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BiteBalance - Healthy Rice Bowl & Meal Prep</title>
  <style>
    * { box-sizing: border-box; scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: #2f2f2f;
      background: #fffaf2;
      line-height: 1.6;
    }
    header {
      background: linear-gradient(135deg, #2f7d4c, #7dbb65);
      color: white;
      padding: 22px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 10;
      box-shadow: 0 2px 10px rgba(0,0,0,0.12);
    }
    header h2 { margin: 0; letter-spacing: 0.5px; }
    nav a {
      color: white;
      text-decoration: none;
      margin-left: 18px;
      font-weight: bold;
      font-size: 14px;
    }
    .hero {
      padding: 80px 8%;
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 40px;
      align-items: center;
      background: #fff4df;
    }
    .badge {
      display: inline-block;
      padding: 8px 14px;
      background: #e8ffe6;
      color: #2f7d4c;
      border-radius: 100px;
      font-weight: bold;
      font-size: 14px;
      margin-bottom: 18px;
    }
    h1 {
      font-size: 48px;
      line-height: 1.12;
      margin: 0 0 18px;
      color: #245f3c;
    }
    .hero p { font-size: 18px; margin-bottom: 28px; }
    .cta {
      display: inline-block;
      padding: 14px 24px;
      background: #ff8a3d;
      color: white;
      text-decoration: none;
      font-weight: bold;
      border-radius: 10px;
      margin-right: 12px;
      box-shadow: 0 5px 12px rgba(255,138,61,0.25);
    }
    .cta.secondary {
      background: white;
      color: #2f7d4c;
      border: 2px solid #2f7d4c;
      box-shadow: none;
    }
    .hero-card {
      background: white;
      border-radius: 26px;
      padding: 26px;
      box-shadow: 0 15px 35px rgba(0,0,0,0.12);
      text-align: center;
    }
    .bowl {
      width: 100%;
      min-height: 320px;
      border-radius: 22px;
      background:
        radial-gradient(circle at 25% 28%, #f6d15d 0 10%, transparent 11%),
        radial-gradient(circle at 70% 28%, #69a84f 0 12%, transparent 13%),
        radial-gradient(circle at 50% 50%, #f08c4b 0 18%, transparent 19%),
        radial-gradient(circle at 35% 68%, #ffffff 0 14%, transparent 15%),
        radial-gradient(circle at 68% 70%, #8e4f2d 0 13%, transparent 14%),
        #f3efe5;
      border: 14px solid #2f7d4c;
    }
    section { padding: 70px 8%; }
    .section-title {
      color: #245f3c;
      font-size: 32px;
      margin-bottom: 12px;
      text-align: center;
    }
    .section-subtitle {
      text-align: center;
      max-width: 760px;
      margin: 0 auto 36px;
      color: #555;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }
    .card {
      background: white;
      padding: 24px;
      border-radius: 18px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.08);
    }
    .card h3 { color: #2f7d4c; margin-top: 0; }
    .menu-price {
      font-weight: bold;
      color: #ff7a2c;
      font-size: 20px;
      margin-top: 10px;
    }
    .steps {
      max-width: 850px;
      margin: auto;
    }
    .step {
      display: flex;
      gap: 18px;
      margin-bottom: 22px;
      background: white;
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.07);
    }
    .number {
      min-width: 42px;
      height: 42px;
      background: #2f7d4c;
      color: white;
      border-radius: 50%;
      display: grid;
      place-items: center;
      font-weight: bold;
    }
    .testimonial {
      background: #e8ffe6;
      border-left: 6px solid #2f7d4c;
      padding: 24px;
      border-radius: 14px;
      max-width: 800px;
      margin: auto;
      font-size: 18px;
    }
    .faq {
      max-width: 850px;
      margin: auto;
    }
    details {
      background: white;
      margin-bottom: 14px;
      padding: 18px 22px;
      border-radius: 12px;
      box-shadow: 0 6px 16px rgba(0,0,0,0.06);
    }
    summary { font-weight: bold; color: #245f3c; cursor: pointer; }
    .final-cta {
      background: linear-gradient(135deg, #2f7d4c, #6fb15c);
      color: white;
      text-align: center;
    }
    .final-cta h2 { font-size: 36px; margin-top: 0; }
    footer {
      background: #1f3d2e;
      color: white;
      text-align: center;
      padding: 26px;
      font-size: 14px;
    }
    @media(max-width: 850px) {
      .hero { grid-template-columns: 1fr; padding-top: 50px; }
      .grid { grid-template-columns: 1fr; }
      h1 { font-size: 36px; }
      header { display: block; text-align: center; }
      nav { margin-top: 10px; }
      nav a { display: inline-block; margin: 4px 8px; }
    }
  </style>
</head>
<body>
  <header>
    <h2>BiteBalance</h2>
    <nav>
      <a href="#menu">Menu</a>
      <a href="#manfaat">Manfaat</a>
      <a href="#order">Cara Order</a>
      <a href="#faq">FAQ</a>
    </nav>
  </header>

  <!-- 1. Headline -->
  <section class="hero">
    <div>
      <span class="badge">Healthy Rice Bowl & Meal Prep</span>
      <h1>Makan sehat, tetap enak, tetap praktis.</h1>

      <!-- 2. Subheadline -->
      <p>BiteBalance hadir untuk kamu yang sibuk, tapi tetap ingin makan makanan bergizi seimbang tanpa repot masak setiap hari.</p>

      <!-- 3. CTA -->
      <a class="cta" href="https://wa.me/6281234567890?text=Halo%20BiteBalance,%20saya%20mau%20pesan%20menu%20sehat">Pesan Sekarang</a>
      <a class="cta secondary" href="#menu">Lihat Menu</a>
    </div>

    <!-- 4. Visual -->
    <div class="hero-card">
      <div class="bowl"></div>
      <h3>Fresh • Balanced • Ready to Eat</h3>
      <p>Menu sehat harian mulai dari rice bowl sampai paket meal prep mingguan.</p>
    </div>
  </section>

  <!-- 5. Problem -->
  <section>
    <h2 class="section-title">Sering sibuk sampai lupa makan sehat?</h2>
    <p class="section-subtitle">Banyak orang ingin menjaga pola makan, tapi tidak punya waktu untuk belanja, masak, dan menghitung porsi makan setiap hari. Akhirnya, makanan instan dan fast food jadi pilihan paling mudah.</p>
  </section>

  <!-- 6. Solution / Benefits -->
  <section id="manfaat" style="background:#ffffff;">
    <h2 class="section-title">BiteBalance jadi solusi makan sehat harian</h2>
    <p class="section-subtitle">Kami menyiapkan menu yang praktis, bergizi, dan tetap cocok untuk lidah anak muda maupun pekerja aktif.</p>
    <div class="grid">
      <div class="card">
        <h3>Praktis</h3>
        <p>Tinggal pesan online, makanan sehat langsung siap disantap tanpa harus memasak sendiri.</p>
      </div>
      <div class="card">
        <h3>Seimbang</h3>
        <p>Setiap menu berisi kombinasi karbohidrat, protein, dan sayuran dalam porsi yang pas.</p>
      </div>
      <div class="card">
        <h3>Tetap Enak</h3>
        <p>Makanan sehat tidak harus hambar. BiteBalance menghadirkan rasa yang familiar dan nikmat.</p>
      </div>
    </div>
  </section>

  <!-- 7. Product/Menu -->
  <section id="menu">
    <h2 class="section-title">Pilihan Menu BiteBalance</h2>
    <p class="section-subtitle">Pilih menu favoritmu untuk makan siang, makan malam, atau paket meal prep mingguan.</p>
    <div class="grid">
      <div class="card">
        <h3>Chicken Teriyaki Rice Bowl</h3>
        <p>Nasi, ayam teriyaki, sayuran rebus, dan telur. Cocok untuk menu sehat yang tetap mengenyangkan.</p>
        <div class="menu-price">Rp28.000</div>
      </div>
      <div class="card">
        <h3>Beef Blackpepper Rice Bowl</h3>
        <p>Nasi, daging sapi lada hitam, sayuran, dan saus rendah gula. Protein tinggi, rasa tetap kuat.</p>
        <div class="menu-price">Rp35.000</div>
      </div>
      <div class="card">
        <h3>Tofu Mushroom Rice Bowl</h3>
        <p>Nasi, tahu, jamur, dan sayuran. Pilihan lebih ringan untuk yang ingin mengurangi konsumsi daging.</p>
        <div class="menu-price">Rp25.000</div>
      </div>
    </div>
  </section>

  <!-- 8. Social Proof -->
  <section style="background:#ffffff;">
    <h2 class="section-title">Apa kata pelanggan?</h2>
    <div class="testimonial">
      “Menunya enak, porsinya pas, dan sangat membantu kalau lagi sibuk kerja. Jadi tetap bisa makan sehat tanpa ribet.”
      <br><br><strong>— Dinda, pelanggan BiteBalance</strong>
    </div>
  </section>

  <!-- 9. How to Order -->
  <section id="order">
    <h2 class="section-title">Cara Pesan</h2>
    <p class="section-subtitle">Mudah, cepat, dan bisa dilakukan dari mana saja.</p>
    <div class="steps">
      <div class="step">
        <div class="number">1</div>
        <div><strong>Pilih menu</strong><br>Lihat pilihan menu rice bowl atau paket meal prep mingguan.</div>
      </div>
      <div class="step">
        <div class="number">2</div>
        <div><strong>Pesan via WhatsApp</strong><br>Kirim pesanan, jumlah porsi, alamat, dan waktu pengiriman.</div>
      </div>
      <div class="step">
        <div class="number">3</div>
        <div><strong>Makanan dikirim</strong><br>Pesanan disiapkan fresh dan dikirim ke lokasi pelanggan.</div>
      </div>
    </div>
  </section>

  <!-- 10. FAQ -->
  <section id="faq" style="background:#ffffff;">
    <h2 class="section-title">Pertanyaan yang Sering Ditanyakan</h2>
    <div class="faq">
      <details>
        <summary>Apakah BiteBalance hanya untuk orang diet?</summary>
        <p>Tidak. BiteBalance cocok untuk siapa saja yang ingin makan lebih sehat, praktis, dan bergizi seimbang.</p>
      </details>
      <details>
        <summary>Apakah bisa pesan paket mingguan?</summary>
        <p>Bisa. Pelanggan dapat memilih Weekly Meal Prep Package untuk kebutuhan makan beberapa hari.</p>
      </details>
      <details>
        <summary>Bagaimana cara pemesanan?</summary>
        <p>Pemesanan dapat dilakukan melalui WhatsApp Business atau platform delivery yang tersedia.</p>
      </details>
    </div>
  </section>

  <!-- 11. Final CTA -->
  <section class="final-cta">
    <h2>Mulai makan sehat tanpa ribet hari ini</h2>
    <p>Pilih menu favoritmu dan rasakan cara makan sehat yang lebih praktis bersama BiteBalance.</p>
    <br>
    <a class="cta" href="https://wa.me/6281234567890?text=Halo%20BiteBalance,%20saya%20mau%20pesan">Pesan via WhatsApp</a>
  </section>

  <footer>
    © 2026 BiteBalance | Instagram: @bitebalance.id | WhatsApp: 0812-3456-7890
  </footer>
</body>
</html>
