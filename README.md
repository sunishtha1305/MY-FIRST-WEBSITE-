
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Taranishta Digital Studio - Creative digital solutions">
<title>Taranishta Digital Studio</title>
<style>
:root {
  --green: #123b2b;
  --wine: #741c32;
  --gold: #c69a42;
  --cream: #fff8ef;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: var(--cream);
  color: #211b19;
  line-height: 1.6;
}
header {
  background: white;
  padding: 12px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
}
.logo {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--green);
  font-weight: bold;
}
.logo img {
  width: 65px;
  height: 65px;
  object-fit: contain;
}
nav a {
  margin: 10px;
  text-decoration: none;
  color: var(--green);
  font-weight: bold;
}
.hero {
  padding: 75px 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 35px;
  flex-wrap: wrap;
}
.hero-content { flex: 1; min-width: 270px; }
.hero h1 {
  color: var(--green);
  font-size: clamp(38px, 6vw, 65px);
  line-height: 1.1;
}
.hero h1 span { color: var(--wine); }
.hero img {
  width: min(390px, 100%);
  border-radius: 50%;
}
.btn {
  display: inline-block;
  background: var(--green);
  color: white;
  padding: 13px 24px;
  border-radius: 30px;
  text-decoration: none;
}
section { padding: 65px 7%; }
.heading { text-align: center; color: var(--green); }
.services {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 20px;
}
.card {
  background: white;
  border: 1px solid #eadbc7;
  border-radius: 15px;
  padding: 25px;
  transition: .3s;
}
.card:hover { transform: translateY(-5px); }
.card h3 { color: var(--green); }
.about {
  background: #f4eadc;
  text-align: center;
}
.process {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
  gap: 20px;
}
footer {
  background: #101f19;
  color: white;
  text-align: center;
  padding: 40px 15px;
}
.socials a {
  display: inline-block;
  margin: 8px;
  padding: 12px;
  color: white;
  border: 1px solid var(--gold);
  border-radius: 50%;
  text-decoration: none;
}
@media(max-width:650px) {
  header { flex-wrap: wrap; }
  nav { margin-top: 12px; }
  nav a { margin: 5px; font-size: 13px; }
  .hero { text-align: center; justify-content: center; }
}
</style>
</head>
<body>

<header>
  <div class="logo">
    <img src="assets/taranishta-logo.webp" alt="Taranishta Logo">
    <span>Taranishta<br>Digital Studio</span>
  </div>
  <nav>
    <a href="#home">Home</a>
    <a href="#services">Services</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<main>
<section class="hero" id="home">
  <div class="hero-content">
    <h1>Make Your Brand Stand Out <span>Beautifully.</span></h1>
    <p>Creative ideas and professional digital solutions for your business dreams.</p>
    <a class="btn" href="#services">Explore Services</a>
  </div>
  <img src="assets/taranishta-logo.webp" alt="Taranishta Digital Studio">
</section>

<section id="services">
  <h2 class="heading">Our Services</h2>
  <div class="services">
    <div class="card">
      <h3>Website Design</h3>
      <p>Build your dream website with modern and responsive designs.</p>
    </div>
    <div class="card">
      <h3>Social Media Design</h3>
      <p>Creative social media graphics to make your brand stand out.</p>
    </div>
    <div class="card">
      <h3>Excel & Data Services</h3>
      <p>Organise, analyse and present your business data.</p>
    </div>
    <div class="card">
      <h3>Digital Products</h3>
      <p>Create, sell and inspire with useful digital products.</p>
    </div>
  </div>
</section>

<section class="about" id="about">
  <h2 class="heading">About Our Studio</h2>
  <p>Welcome to Taranishta Digital Studio. We provide creative digital solutions with attention to quality, design and detail.</p>
</section>

<section id="process">
  <h2 class="heading">How To Order?</h2>
  <div class="process">
    <div class="card"><h3>01. Contact Us</h3><p>Share your requirements.</p></div>
    <div class="card"><h3>02. Get a Quote</h3><p>Discuss your project and pricing.</p></div>
    <div class="card"><h3>03. Confirm</h3><p>Approve your project plan.</p></div>
    <div class="card"><h3>04. Delivery</h3><p>Receive your completed project.</p></div>
  </div>
</section>

<section id="contact">
  <h2 class="heading">Let's Work Together!</h2>
  <p style="text-align:center">Let's turn your ideas into something amazing.</p>
</section>
</main>

<footer>
  <h2>Taranishta Digital Studio</h2>
  <p>Creative Solutions for Your Digital Dreams</p>
  <div class="socials">
    <a href="YOUR_FACEBOOK_LINK">Facebook</a>
    <a href="YOUR_INSTAGRAM_LINK">Instagram</a>
    <a href="YOUR_PINTEREST_LINK">Pinterest</a>
    <a href="YOUR_YOUTUBE_LINK">YouTube</a>
  </div>
  <p>© 2026 Taranishta Digital Studio</p>
</footer>

</body>
</html>
