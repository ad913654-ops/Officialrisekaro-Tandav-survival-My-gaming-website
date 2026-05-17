# 🎮 Tandav Survival - My Gaming Website

**एक शानदार PUBG स्टाइल गेमिंग वेबसाइट!**

## ⭐ विशेषताएं (Features):
- 🎨 आधुनिक डिजाइन (Modern Gaming Design)
- 📱 Mobile Responsive
- ⚡ Fast & Smooth Animation
- 🏃 User Friendly Interface
- 🏆 Professional Gaming Vibes

## 📂 फाइल्स:
- `index.html` - मुख्य वेबसाइट फाइल
- `README.md` - यह फाइल

## 🚀 शुरुआत करें:
1. Repository को Clone करें
2. `index.html` को किसी भी Browser में खोलें
3. अपनी गेमिंग वेबसाइट का आनंद लें!

## 🌐 Live Demo:
**GitHub Pages पर Live:** [यहाँ देखें](https://ad913654-ops.github.io/Officialrisekaro-Tandav-survival-My-gaming-website/)

## 📝 बनाया गया:
By: **Officialrisekaro**
Date: 2026

## 💡 सुझाव:
अगर आप और Features जोड़ना चाहते हैं, तो Pull Request करें! 🎉

---
**Happy Gaming! 🎮**<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Modern Website</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#0f172a;
      color:white;
      overflow-x:hidden;
    }

    html{
      scroll-behavior:smooth;
    }

    /* Navbar */
    nav{
      width:100%;
      padding:20px 8%;
      display:flex;
      justify-content:space-between;
      align-items:center;
      position:fixed;
      top:0;
      z-index:1000;
      backdrop-filter: blur(10px);
      background:rgba(255,255,255,0.05);
      border-bottom:1px solid rgba(255,255,255,0.1);
    }

    nav h1{
      font-size:28px;
      color:#38bdf8;
    }

    nav ul{
      display:flex;
      list-style:none;
      gap:30px;
    }

    nav ul li a{
      text-decoration:none;
      color:white;
      transition:0.3s;
    }

    nav ul li a:hover{
      color:#38bdf8;
    }

    /* Hero Section */
    .hero{
      height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      padding:0 10%;
      background:linear-gradient(to right,#0f172a,#1e293b);
    }

    .hero-content{
      max-width:700px;
    }

    .hero h2{
      font-size:60px;
      margin-bottom:20px;
    }

    .hero p{
      font-size:18px;
      line-height:1.7;
      color:#cbd5e1;
    }

    .btn{
      display:inline-block;
      margin-top:30px;
      padding:14px 35px;
      background:#38bdf8;
      color:white;
      text-decoration:none;
      border-radius:40px;
      transition:0.3s;
      font-weight:bold;
    }

    .btn:hover{
      transform:scale(1.05);
      background:#0ea5e9;
    }

    /* Sections */
    section{
      padding:100px 8%;
    }

    .title{
      text-align:center;
      margin-bottom:60px;
      font-size:40px;
      color:#38bdf8;
    }

    /* Services */
    .services{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:30px;
    }

    .card{
      background:rgba(255,255,255,0.05);
      border:1px solid rgba(255,255,255,0.1);
      padding:30px;
      border-radius:20px;
      backdrop-filter:blur(10px);
      transition:0.4s;
    }

    .card:hover{
      transform:translateY(-10px);
      box-shadow:0 10px 30px rgba(0,0,0,0.4);
    }

    .card h3{
      margin-bottom:15px;
      color:#38bdf8;
    }

    .card p{
      color:#cbd5e1;
      line-height:1.6;
    }

    /* About */
    .about{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:50px;
      align-items:center;
    }

    .about img{
      width:100%;
      border-radius:20px;
    }

    .about-text p{
      line-height:1.8;
      color:#cbd5e1;
    }

    /* Gallery */
    .gallery{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:20px;
    }

    .gallery img{
      width:100%;
      border-radius:20px;
      transition:0.4s;
    }

    .gallery img:hover{
      transform:scale(1.05);
    }

    /* Testimonials */
    .testimonials{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
      gap:30px;
    }

    .testimonial{
      background:rgba(255,255,255,0.05);
      padding:30px;
      border-radius:20px;
    }

    .testimonial h4{
      margin-top:15px;
      color:#38bdf8;
    }

    /* Contact */
    form{
      max-width:600px;
      margin:auto;
      display:flex;
      flex-direction:column;
      gap:20px;
    }

    input, textarea{
      padding:15px;
      border:none;
      border-radius:10px;
      outline:none;
      background:rgba(255,255,255,0.08);
      color:white;
    }

    textarea{
      height:150px;
      resize:none;
    }

    button{
      padding:15px;
      border:none;
      border-radius:10px;
      background:#38bdf8;
      color:white;
      font-size:18px;
      cursor:pointer;
      transition:0.3s;
    }

    button:hover{
      background:#0ea5e9;
    }

    /* Footer */
    footer{
      text-align:center;
      padding:30px;
      background:#020617;
      color:#94a3b8;
    }

    /* Responsive */
    @media(max-width:768px){

      nav ul{
        gap:15px;
      }

      .hero h2{
        font-size:40px;
      }

      .title{
        font-size:32px;
      }

    }

  </style>
</head>

<body>

  <!-- Navbar -->
  <nav>
    <h1>MyWebsite</h1>

    <ul>
      <li><a href="#">Home</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- Hero -->
  <section class="hero">

    <div class="hero-content">
      <h2>Modern Future Website</h2>

      <p>
        Clean, professional और responsive website design
        जो modern UI/UX और smooth animations के साथ
        premium experience देती है।
      </p>

      <a href="#services" class="btn">Explore More</a>
    </div>

  </section>

  <!-- Services -->
  <section id="services">

    <h2 class="title">Our Services</h2>

    <div class="services">

      <div class="card">
        <h3>Web Design</h3>
        <p>
          Modern responsive websites with premium UI/UX.
        </p>
      </div>

      <div class="card">
        <h3>Development</h3>
        <p>
          Fast and secure HTML CSS JavaScript websites.
        </p>
      </div>

      <div class="card">
        <h3>SEO Marketing</h3>
        <p>
          Grow your business with smart online strategies.
        </p>
      </div>

    </div>

  </section>

  <!-- About -->
  <section id="about">

    <h2 class="title">About Us</h2>

    <div class="about">

      <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085" alt="About">

      <div class="about-text">

        <p>
          हम modern और futuristic websites बनाते हैं
          जो professional look और smooth experience देती हैं।
          हमारा focus clean design, fast performance और
          mobile responsiveness पर रहता है।
        </p>

      </div>

    </div>

  </section>

  <!-- Gallery -->
  <section id="gallery">

    <h2 class="title">Gallery</h2>

    <div class="gallery">

      <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085">

      <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f">

      <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c">

      <img src="https://images.unsplash.com/photo-1518770660439-4636190af475">

    </div>

  </section>

  <!-- Testimonials -->
  <section>

    <h2 class="title">Testimonials</h2>

    <div class="testimonials">

      <div class="testimonial">
        <p>
          “Amazing modern design and very smooth website.”
        </p>
        <h4>- Aman</h4>
      </div>

      <div class="testimonial">
        <p>
          “Professional UI and mobile friendly layout.”
        </p>
        <h4>- Rahul</h4>
      </div>

      <div class="testimonial">
        <p>
          “Best futuristic website experience.”
        </p>
        <h4>- Vikas</h4>
      </div>

    </div>

  </section>

  <!-- Contact -->
  <section id="contact">

    <h2 class="title">Contact Us</h2>

    <form>

      <input type="text" placeholder="Your Name">

      <input type="email" placeholder="Your Email">

      <textarea placeholder="Your Message"></textarea>

      <button type="submit">Send Message</button>

    </form>

  </section>

  <!-- Footer -->
  <footer>
    © 2026 Modern Website | All Rights Reserved
  </footer>

</body>
</html>