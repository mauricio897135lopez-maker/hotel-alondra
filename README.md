<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ALONDRA ESMERALDA RIVIERA Boutique & Spa | Boutique & Spa Ultra Lujo</title>
  <meta name="description" content="ALONDRA ESMERALDA RIVIERA Boutique & Spa: hotel de ultra lujo en Riviera Maya con suites exclusivas, wellness, gastronomía de autor y reserva personalizada." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
  <style>
    :root{
      --emerald:#0c2b22;
      --emerald-2:#11382d;
      --gold:#c7a45a;
      --gold-2:#a98a49;
      --sand:#f7f2e9;
      --cream:#fcfaf6;
      --text:#26322d;
      --muted:#6d776f;
      --line:rgba(12,43,34,.12);
      --white:#fff;
      --shadow:0 18px 50px rgba(0,0,0,.08);
      --shadow-2:0 22px 60px rgba(12,43,34,.14);
      --radius:24px;
      --radius-sm:18px;
      --max:1200px;
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family:'Inter',sans-serif;
      color:var(--text);
      background:
        radial-gradient(circle at top left, rgba(199,164,90,.08), transparent 26%),
        radial-gradient(circle at right 20%, rgba(12,43,34,.06), transparent 30%),
        var(--sand);
      overflow-x:hidden;
    }
    img{max-width:100%; display:block}
    a{text-decoration:none; color:inherit}
    h1,h2,h3,h4{font-family:'Playfair Display',serif; margin:0; line-height:1.05}
    p{line-height:1.75; margin:0}
    .container{width:min(calc(100% - 40px), var(--max)); margin:0 auto}
    .eyebrow{
      text-transform:uppercase;
      letter-spacing:.28em;
      color:var(--gold);
      font-weight:700;
      font-size:.75rem;
    }
    .section{
      padding:96px 0;
    }
    .section h2{
      font-size:clamp(2rem, 4vw, 3.3rem);
      color:var(--emerald);
      text-align:center;
      margin-top:10px;
    }
    .section .lead{
      max-width:860px;
      margin:18px auto 0;
      text-align:center;
      color:var(--muted);
      font-size:1.05rem;
    }

    /* NAV */
    .nav{
      position:fixed;
      inset:0 0 auto 0;
      z-index:1000;
      backdrop-filter:blur(16px);
      background:rgba(8,24,19,.82);
      border-bottom:1px solid rgba(199,164,90,.18);
    }
    .nav-inner{
      min-height:82px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:20px;
    }
    .brand{
      display:flex;
      flex-direction:column;
      gap:2px;
      color:var(--cream);
    }
    .brand strong{
      font-family:'Playfair Display',serif;
      font-size:1.2rem;
      letter-spacing:.08em;
      text-transform:uppercase;
    }
    .brand span{
      font-size:.75rem;
      letter-spacing:.24em;
      text-transform:uppercase;
      color:rgba(255,255,255,.7)
    }
    .nav-links{
      display:flex;
      flex-wrap:wrap;
      justify-content:flex-end;
      gap:18px;
    }
    .nav-links a{
      color:rgba(255,255,255,.86);
      font-size:.8rem;
      letter-spacing:.16em;
      text-transform:uppercase;
      padding:10px 0;
      position:relative;
    }
    .nav-links a::after{
      content:"";
      position:absolute;
      left:0; bottom:4px;
      width:0; height:1px;
      background:var(--gold);
      transition:.25s ease;
    }
    .nav-links a:hover{color:#fff}
    .nav-links a:hover::after{width:100%}
    .nav-cta{
      display:flex; gap:10px; align-items:center;
    }
    .btn{
      display:inline-flex; align-items:center; justify-content:center; gap:10px;
      border:none; cursor:pointer; border-radius:999px;
      padding:14px 20px; font-weight:700; transition:.25s ease;
      font-size:.92rem;
    }
    .btn-primary{background:var(--gold); color:#fff; box-shadow:0 10px 24px rgba(199,164,90,.34)}
    .btn-primary:hover{transform:translateY(-2px); background:var(--gold-2)}
    .btn-ghost{background:rgba(255,255,255,.08); color:#fff; border:1px solid rgba(255,255,255,.12)}
    .btn-ghost:hover{background:rgba(255,255,255,.12)}
    .menu-btn{display:none}

    /* HERO */
    .hero{
      min-height:100vh;
      position:relative;
      display:grid;
      align-items:end;
      padding-top:82px;
      background:
        linear-gradient(180deg, rgba(7,18,15,.28), rgba(7,18,15,.72)),
        url('https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat;
    }
    .hero::before{
      content:"";
      position:absolute; inset:0;
      background:linear-gradient(90deg, rgba(12,43,34,.42), rgba(12,43,34,.08) 55%, rgba(12,43,34,.42));
      pointer-events:none;
    }
    .hero-content{
      position:relative;
      z-index:1;
      padding:92px 0 54px;
      color:#fff;
      display:grid;
      gap:28px;
      max-width:900px;
    }
    .hero-kicker{
      display:inline-flex;
      width:fit-content;
      padding:10px 16px;
      border-radius:999px;
      background:rgba(255,255,255,.12);
      border:1px solid rgba(255,255,255,.16);
      font-size:.76rem;
      letter-spacing:.22em;
      text-transform:uppercase;
      backdrop-filter:blur(8px);
    }
    .hero h1{
      font-size:clamp(3rem, 8vw, 6.2rem);
      letter-spacing:.04em;
      max-width:10ch;
      text-shadow:0 10px 28px rgba(0,0,0,.24);
    }
    .hero p{
      font-size:1.05rem;
      max-width:700px;
      color:rgba(255,255,255,.9);
    }
    .hero-actions{display:flex; flex-wrap:wrap; gap:12px; margin-top:8px}
    .hero-stats{
      display:grid;
      grid-template-columns:repeat(4, minmax(0,1fr));
      gap:14px;
      margin-top:12px;
    }
    .stat{
      background:rgba(255,255,255,.1);
      border:1px solid rgba(255,255,255,.12);
      backdrop-filter:blur(12px);
      padding:18px;
      border-radius:18px;
    }
    .stat strong{display:block; font-size:1.15rem; margin-bottom:6px}
    .stat span{font-size:.82rem; color:rgba(255,255,255,.8)}

    /* BOOKING BAR */
    .booking-shell{
      position:relative;
      margin-top:-48px;
      z-index:2;
    }
    .booking-card{
      background:rgba(255,255,255,.95);
      border:1px solid rgba(255,255,255,.6);
      box-shadow:var(--shadow-2);
      border-radius:28px;
      padding:22px;
      display:grid;
      grid-template-columns:1.1fr 1fr 1fr 1fr auto;
      gap:14px;
      align-items:end;
    }
    .field label{display:block; margin-bottom:8px; font-size:.74rem; text-transform:uppercase; letter-spacing:.16em; color:var(--muted); font-weight:700}
    .field input,.field select,.field textarea{
      width:100%;
      border:1px solid rgba(12,43,34,.12);
      background:#fff;
      border-radius:16px;
      padding:14px 14px;
      font:inherit;
      color:var(--text);
      outline:none;
    }
    .field input:focus,.field select:focus,.field textarea:focus{border-color:rgba(199,164,90,.7); box-shadow:0 0 0 4px rgba(199,164,90,.14)}
    .booking-card .btn{height:52px; width:100%}
    .booking-note{
      margin-top:12px;
      font-size:.85rem;
      color:var(--muted);
      text-align:center;
    }

    /* ABOUT */
    .about-grid{
      display:grid;
      grid-template-columns:1.1fr .9fr;
      gap:28px;
      align-items:stretch;
      margin-top:42px;
    }
    .card{
      background:rgba(255,255,255,.88);
      border:1px solid var(--line);
      box-shadow:var(--shadow);
      border-radius:var(--radius);
      overflow:hidden;
    }
    .about-copy{padding:34px}
    .about-copy h3{font-size:2rem; color:var(--emerald); margin-bottom:12px}
    .about-copy p{color:var(--muted)}
    .feature-list{margin:24px 0 0; display:grid; gap:14px; padding:0; list-style:none}
    .feature-list li{
      display:flex; gap:12px; align-items:flex-start;
      padding:14px 16px; border-radius:18px;
      background:linear-gradient(180deg, rgba(12,43,34,.035), rgba(12,43,34,.01));
      border:1px solid rgba(12,43,34,.08);
    }
    .feature-list i{color:var(--gold); margin-top:4px}
    .about-visual{
      min-height:100%;
      background:
        linear-gradient(180deg, rgba(12,43,34,.08), rgba(12,43,34,.18)),
        url('https://images.unsplash.com/photo-1540541338287-41700207dee6?auto=format&fit=crop&w=1200&q=80') center/cover no-repeat;
      position:relative;
    }
    .about-visual .overlay{
      position:absolute; inset:auto 20px 20px 20px;
      background:rgba(12,43,34,.75);
      color:#fff;
      padding:22px;
      border-radius:20px;
      border:1px solid rgba(255,255,255,.12);
      backdrop-filter:blur(10px);
    }
    .overlay strong{display:block; font-size:1.1rem; margin-bottom:8px}
    .overlay span{font-size:.92rem; color:rgba(255,255,255,.85)}

    /* MISSION VISION VALUES */
    .mvv-grid{
      display:grid;
      grid-template-columns:repeat(3, minmax(0,1fr));
      gap:18px;
      margin-top:38px;
    }
    .info-card{
      padding:28px;
      border-radius:24px;
      background:rgba(255,255,255,.9);
      border:1px solid var(--line);
      box-shadow:var(--shadow);
      height:100%;
    }
    .info-card .icon{
      width:52px; height:52px; display:grid; place-items:center;
      border-radius:16px;
      background:linear-gradient(180deg, rgba(199,164,90,.18), rgba(199,164,90,.08));
      color:var(--gold);
      font-size:1.1rem;
      margin-bottom:18px;
    }
    .info-card h3{font-size:1.55rem; color:var(--emerald); margin-bottom:10px}
    .info-card p{color:var(--muted)}
    .value-tags{display:flex; flex-wrap:wrap; gap:10px; margin-top:16px}
    .tag{
      padding:10px 12px;
      border-radius:999px;
      background:rgba(12,43,34,.06);
      border:1px solid rgba(12,43,34,.08);
      font-size:.88rem;
      color:var(--emerald);
      font-weight:600;
    }

    /* FACTS */
    .facts-grid{display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:16px; margin-top:36px}
    .fact{
      padding:24px;
      border-radius:22px;
      background:linear-gradient(180deg, rgba(255,255,255,.96), rgba(255,255,255,.82));
      border:1px solid var(--line);
      box-shadow:var(--shadow);
      text-align:center;
    }
    .fact strong{display:block; font-size:2rem; color:var(--emerald); margin-bottom:6px}
    .fact span{color:var(--muted); font-size:.92rem}

    /* ROOMS */
    .rooms-grid{
      display:grid;
      grid-template-columns:repeat(4,minmax(0,1fr));
      gap:18px;
      margin-top:38px;
    }
    .room{
      overflow:hidden;
      border-radius:24px;
      background:#fff;
      border:1px solid var(--line);
      box-shadow:var(--shadow);
      display:flex;
      flex-direction:column;
    }
    .room .img{height:240px; background-size:cover; background-position:center}
    .room .content{padding:22px}
    .room h3{font-size:1.35rem; color:var(--emerald); margin-bottom:8px}
    .room .meta{font-size:.76rem; letter-spacing:.18em; text-transform:uppercase; color:var(--gold); font-weight:800; margin-bottom:12px}
    .room p{color:var(--muted); font-size:.95rem}
    .room ul{margin:16px 0 0; padding:0 0 0 18px; color:var(--text)}
    .room li{margin-bottom:8px}
    .price{
      margin-top:auto;
      padding:18px 22px 22px;
      color:var(--emerald);
      font-weight:800;
      font-size:1.1rem;
      border-top:1px solid rgba(12,43,34,.08);
      background:linear-gradient(180deg, rgba(199,164,90,.05), rgba(255,255,255,0));
    }

    /* EXPERIENCES */
    .split{
      display:grid;
      grid-template-columns:1fr 1fr;
      border-radius:30px;
      overflow:hidden;
      box-shadow:var(--shadow-2);
      border:1px solid var(--line);
      margin-top:38px;
      background:#fff;
    }
    .split .visual{
      min-height:520px;
      background-size:cover;
      background-position:center;
    }
    .split .text{
      padding:42px;
      background:linear-gradient(180deg, var(--emerald), var(--emerald-2));
      color:#fff;
      display:flex;
      flex-direction:column;
      justify-content:center;
    }
    .split .text h3{font-size:2rem; color:var(--gold); margin-bottom:16px}
    .split .text p{color:rgba(255,255,255,.88)}
    .split .pill-row{display:flex; flex-wrap:wrap; gap:10px; margin-top:22px}
    .pill{
      padding:10px 12px;
      border-radius:999px;
      background:rgba(255,255,255,.08);
      border:1px solid rgba(255,255,255,.12);
      color:#fff;
      font-size:.88rem;
    }

    /* ORG CHART */
    .org-wrap{
      margin-top:36px;
      display:grid;
      gap:18px;
    }
    .org-level{
      display:grid;
      grid-template-columns:repeat(auto-fit, minmax(220px, 1fr));
      gap:16px;
    }
    .org-card{
      padding:22px;
      background:#fff;
      border-radius:22px;
      border:1px solid var(--line);
      box-shadow:var(--shadow);
      position:relative;
    }
    .org-card::before{
      content:"";
      position:absolute;
      top:0; left:0; right:0;
      height:4px;
      background:linear-gradient(90deg, var(--gold), #e4c57e);
      border-radius:22px 22px 0 0;
    }
    .org-card h4{font-size:1.15rem; color:var(--emerald); margin-bottom:6px}
    .org-card span{display:block; font-size:.75rem; letter-spacing:.18em; text-transform:uppercase; color:var(--gold); margin-bottom:10px; font-weight:800}
    .org-card p{color:var(--muted); font-size:.94rem}
    .org-tree{
      display:grid;
      gap:16px;
    }
    .org-step{
      background:#fff;
      border:1px solid var(--line);
      border-radius:22px;
      padding:20px 22px;
      box-shadow:var(--shadow);
    }
    .org-step strong{color:var(--emerald); display:block; margin-bottom:6px}
    .org-step ul{margin:0; padding-left:18px; color:var(--muted)}
    .org-step li{margin:8px 0}

    /* SWOT */
    .swot-grid{display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:16px; margin-top:38px}
    .swot-card{padding:24px; border-radius:24px; background:#fff; box-shadow:var(--shadow); border:1px solid var(--line)}
    .swot-card h3{font-size:1.25rem; margin-bottom:12px}
    .swot-card ul{margin:0; padding-left:18px; color:var(--muted)}
    .swot-card li{margin:10px 0}
    .swot-card.f{border-top:4px solid #86c28c}
    .swot-card.o{border-top:4px solid #78a9ff}
    .swot-card.d{border-top:4px solid #f0bc58}
    .swot-card.a{border-top:4px solid #ef7d7d}

    /* RESERVATION SECTION */
    .reserve-grid{
      display:grid;
      grid-template-columns:1.1fr .9fr;
      gap:18px;
      margin-top:38px;
      align-items:start;
    }
    .reserve-panel{padding:30px}
    .reserve-panel h3{font-size:2rem; color:var(--emerald); margin-bottom:10px}
    .reserve-panel p{color:var(--muted)}
    .reserve-form{display:grid; gap:14px; margin-top:22px}
    .reserve-row{display:grid; grid-template-columns:repeat(2,1fr); gap:14px}
    .booking-summary{
      padding:30px;
      background:linear-gradient(180deg, rgba(12,43,34,.98), rgba(12,43,34,.92));
      color:#fff;
      border-radius:var(--radius);
      box-shadow:var(--shadow-2);
    }
    .booking-summary h3{font-size:1.8rem; color:var(--gold); margin-bottom:10px}
    .booking-summary ul{padding-left:18px; margin:18px 0 0; color:rgba(255,255,255,.9)}
    .booking-summary li{margin:10px 0}
    .booking-summary .mini{
      margin-top:18px;
      padding:16px;
      border-radius:18px;
      background:rgba(255,255,255,.08);
      border:1px solid rgba(255,255,255,.12);
    }

    /* FOOTER */
    footer{
      margin-top:90px;
      padding:64px 0 36px;
      background:#071611;
      color:rgba(255,255,255,.8);
      border-top:1px solid rgba(199,164,90,.18);
    }
    .footer-top{display:grid; grid-template-columns:1fr auto; gap:20px; align-items:start}
    .footer-brand strong{display:block; font-family:'Playfair Display',serif; color:var(--gold); font-size:1.8rem; margin-bottom:10px}
    .footer-links{display:flex; flex-wrap:wrap; gap:14px; justify-content:flex-end}
    .footer-links a{color:rgba(255,255,255,.75); font-size:.9rem}
    .footer-links a:hover{color:#fff}
    .social{display:flex; gap:10px; margin-top:18px}
    .social a{
      width:42px; height:42px; border-radius:999px;
      display:grid; place-items:center;
      background:rgba(255,255,255,.08);
      border:1px solid rgba(255,255,255,.08);
      color:var(--gold);
    }
    .social a:hover{background:rgba(255,255,255,.12)}
    .copy{
      margin-top:34px;
      padding-top:18px;
      border-top:1px solid rgba(255,255,255,.08);
      font-size:.82rem;
      letter-spacing:.12em;
      text-transform:uppercase;
      color:rgba(255,255,255,.55);
      text-align:center;
    }

    /* FLOATING WHATSAPP */
    .floating-wa{
      position:fixed;
      right:18px;
      bottom:18px;
      z-index:999;
      width:58px;
      height:58px;
      border-radius:50%;
      display:grid;
      place-items:center;
      background:#25d366;
      color:#fff;
      box-shadow:0 18px 40px rgba(37,211,102,.34);
      font-size:1.55rem;
    }

    /* RESPONSIVE */
    @media (max-width:1100px){
      .booking-card{grid-template-columns:repeat(2,1fr);}
      .booking-card .btn{grid-column:1/-1}
      .hero-stats,.facts-grid,.rooms-grid,.swot-grid,.mvv-grid{grid-template-columns:repeat(2, minmax(0,1fr));}
      .about-grid,.split,.reserve-grid{grid-template-columns:1fr}
      .split .visual{min-height:360px}
    }
    @media (max-width:780px){
      .nav-inner{min-height:74px}
      .nav-links,.nav-cta .btn-ghost{display:none}
      .menu-btn{display:inline-flex}
      .hero{min-height:auto}
      .hero-content{padding:84px 0 34px}
      .hero h1{max-width:12ch}
      .hero-stats,.facts-grid,.rooms-grid,.swot-grid,.mvv-grid,.reserve-row{grid-template-columns:1fr}
      .booking-shell{margin-top:0; padding:0 0 12px}
      .booking-card{grid-template-columns:1fr; border-radius:22px}
      .section{padding:72px 0}
      .about-copy,.split .text,.reserve-panel,.booking-summary{padding:24px}
      .footer-top{grid-template-columns:1fr}
      .footer-links{justify-content:flex-start}
    }
  </style>
</head>
<body>
  <header class="nav">
    <div class="container nav-inner">
      <a class="brand" href="#inicio">
        <strong>ALONDRA ESMERALDA RIVIERA Boutique & Spa</strong>
        <span>Boutique & Spa Ultra Lujo</span>
      </a>
      <nav class="nav-links" aria-label="Secciones principales">
        <a href="#resort">El Resort</a>
        <a href="#habitaciones">Suites</a>
        <a href="#bienestar">Bienestar</a>
        <a href="#filosofia">Filosofía</a>
        <a href="#organigrama">Organigrama</a>
        <a href="#reserva">Reserva</a>
      </nav>
      <div class="nav-cta">
        <a class="btn btn-ghost" href="#reserva">Consultar disponibilidad</a>
        <button class="btn btn-primary menu-btn" onclick="document.getElementById('reserva').scrollIntoView({behavior:'smooth'})"><i class="fa-solid fa-calendar-check"></i> Reservar</button>
      </div>
    </div>
  </header>

  <main id="inicio">
    <section class="hero">
      <div class="container hero-content">
        <div class="hero-kicker">Riviera Maya · AAA 5 Diamantes · Solo Adultos</div>
        <h1>Un refugio de lujo consciente</h1>
        <p>Inspirado en la selva maya, diseñado para parejas y viajeros que buscan privacidad absoluta, bienestar integral y un servicio personalizado que convierta cada estancia en una experiencia inolvidable.</p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#reserva"><i class="fa-solid fa-bookmark"></i> Reservar ahora</a>
          <a class="btn btn-ghost" href="#habitaciones"><i class="fa-solid fa-bed"></i> Ver suites</a>
        </div>
        <div class="hero-stats">
          <div class="stat"><strong>25</strong><span>habitaciones exclusivas</span></div>
          <div class="stat"><strong>4</strong><span>categorías de suite</span></div>
          <div class="stat"><strong>100%</strong><span>enfoque boutique</span></div>
          <div class="stat"><strong>24/7</strong><span>concierge y atención</span></div>
        </div>
      </div>
    </section>

    <div class="container booking-shell">
      <form class="booking-card" onsubmit="event.preventDefault(); document.getElementById('reserva').scrollIntoView({behavior:'smooth'});">
        <div class="field">
          <label for="checkin">Llegada</label>
          <input id="checkin" type="date" />
        </div>
        <div class="field">
          <label for="checkout">Salida</label>
          <input id="checkout" type="date" />
        </div>
        <div class="field">
          <label for="guests">Huéspedes</label>
          <select id="guests">
            <option>2 Adultos</option>
            <option>3 Adultos</option>
            <option>4 Adultos</option>
          </select>
        </div>
        <div class="field">
          <label for="room">Categoría</label>
          <select id="room">
            <option>Deluxe Garden Suite</option>
            <option>Junior Garden View Suite</option>
            <option>Master Presidential Suite</option>
            <option>Signature Presidential Suite</option>
          </select>
        </div>
        <button class="btn btn-primary" type="submit"><i class="fa-solid fa-paper-plane"></i> Ver reserva</button>
      </form>
      <div class="booking-note">Reservación personalizada para parejas, celebraciones especiales y viajes de bienestar.</div>
    </div>

    <section class="section" id="resort">
      <div class="container">
        <span class="eyebrow" style="display:block; text-align:center;">El Resort</span>
        <h2>Una propuesta de hospitalidad íntima y transformadora</h2>
        <p class="lead">ALONDRA ESMERALDA RIVIERA Boutique & Spa nace como un hotel boutique de lujo en la Riviera Maya, con una narrativa estética que une selva, elegancia contemporánea y bienestar consciente.</p>

        <div class="about-grid">
          <div class="card about-copy">
            <h3>Concepto del hotel</h3>
            <p>El proyecto se posiciona en el segmento de ultra lujo con una operación de baja densidad, diseñada para ofrecer privacidad visual y acústica, experiencias a la medida y una relación más cercana con cada huésped.</p>
            <ul class="feature-list">
              <li><i class="fa-solid fa-leaf"></i><div><strong>Arquitectura sensorial</strong><br><span style="color:var(--muted)">Materiales naturales, iluminación cálida y conexión con el entorno.</span></div></li>
              <li><i class="fa-solid fa-spa"></i><div><strong>Bienestar integral</strong><br><span style="color:var(--muted)">Spa, temazcal, hidroterapia y experiencias de renovación personal.</span></div></li>
              <li><i class="fa-solid fa-heart"></i><div><strong>Experiencia emocional</strong><br><span style="color:var(--muted)">Cada estancia se diseña para crear recuerdos significativos.</span></div></li>
            </ul>
          </div>
          <div class="card about-visual">
            <div class="overlay">
              <strong>Riviera Maya, México</strong>
              <span>Entre Tulum y Playa del Carmen, en una zona exclusiva que integra selva tropical y cercanía a playa privilegiada.</span>
            </div>
          </div>
        </div>

        <div class="facts-grid">
          <div class="fact"><strong>AAA 5</strong><span>Diamantes</span></div>
          <div class="fact"><strong>25</strong><span>habitaciones totales</span></div>
          <div class="fact"><strong>2</strong><span>máximo por muchas suites</span></div>
          <div class="fact"><strong>Ultralujo</strong><span>segmento boutique wellness</span></div>
        </div>
      </div>
    </section>

    <section class="section" id="filosofia">
      <div class="container">
        <span class="eyebrow" style="display:block; text-align:center;">Filosofía organizacional</span>
        <h2>Misión, visión y valores</h2>
        <p class="lead">La identidad del hotel se construye a partir de una filosofía enfocada en excelencia, privacidad, naturaleza y bienestar.</p>

        <div class="mvv-grid">
          <article class="info-card">
            <div class="icon"><i class="fa-solid fa-bullseye"></i></div>
            <h3>Misión</h3>
            <p>Brindar experiencias de hospedaje de ultra lujo que integren bienestar, privacidad y conexión con la naturaleza, a través de un servicio altamente personalizado y atención excepcional que supere las expectativas de cada huésped.</p>
          </article>
          <article class="info-card">
            <div class="icon"><i class="fa-solid fa-mountain-sun"></i></div>
            <h3>Visión</h3>
            <p>Ser reconocido como uno de los hoteles boutique wellness más exclusivos de la Riviera Maya, destacando por su excelencia en el servicio, innovación en experiencias y compromiso con la sustentabilidad.</p>
          </article>
          <article class="info-card">
            <div class="icon"><i class="fa-solid fa-gem"></i></div>
            <h3>Valores</h3>
            <p>Los valores del hotel forman el sistema G-R-A-N-D B-A-H-Í-A, y sostienen una cultura de servicio de lujo silencioso, calidez y coherencia.</p>
            <div class="value-tags">
              <span class="tag">Garantía de excelencia</span>
              <span class="tag">Respeto</span>
              <span class="tag">Autenticidad</span>
              <span class="tag">Naturaleza</span>
              <span class="tag">Discreción</span>
              <span class="tag">Bienestar integral</span>
              <span class="tag">Atención personalizada</span>
              <span class="tag">Hospitalidad de lujo</span>
              <span class="tag">Innovación</span>
              <span class="tag">Armonía</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="habitaciones" style="padding-top:0;">
      <div class="container">
        <span class="eyebrow" style="display:block; text-align:center;">Suites</span>
        <h2>La colección de habitaciones</h2>
        <p class="lead">Cuatro tipologías pensadas para distintos niveles de amplitud, privacidad y experiencia, manteniendo siempre el enfoque boutique y el lujo consciente.</p>

        <div class="rooms-grid">
          <article class="room">
            <div class="img" style="background-image:url('https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?auto=format&fit=crop&w=1200&q=80')"></div>
            <div class="content">
              <div class="meta">10 habitaciones · 130 m²</div>
              <h3>Deluxe Garden Suite</h3>
              <p>Vista al jardín tropical interior, ideal para quienes buscan desconexión, confort premium y contacto con la naturaleza.</p>
              <ul>
                <li>Cama King Size</li>
                <li>Tina / ducha tipo lluvia</li>
                <li>Terraza privada</li>
                <li>Amenities orgánicas</li>
              </ul>
            </div>
            <div class="price">Desde $4,800 USD / noche</div>
          </article>

          <article class="room">
            <div class="img" style="background-image:url('https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=1200&q=80')"></div>
            <div class="content">
              <div class="meta">8 habitaciones · 180 m²</div>
              <h3>Junior Garden View Suite</h3>
              <p>Más amplitud, jacuzzi exterior climatizado, aromaterapia y ambiente íntimo para estancias románticas.</p>
              <ul>
                <li>Jacuzzi en terraza</li>
                <li>Sala lounge interior</li>
                <li>Pantalla 65”</li>
                <li>Kit romántico</li>
              </ul>
            </div>
            <div class="price">Desde $6,500 USD / noche</div>
          </article>

          <article class="room">
            <div class="img" style="background-image:url('https://images.unsplash.com/photo-1611892440504-42a792e24d32?auto=format&fit=crop&w=1200&q=80')"></div>
            <div class="content">
              <div class="meta">5 habitaciones · 260 m²</div>
              <h3>Master Presidential Suite</h3>
              <p>Refugio inmerso en la naturaleza con plunge pool privada, concierge 24 horas y experiencia cultural integrada.</p>
              <ul>
                <li>Piscina privada climatizada</li>
                <li>Sala independiente</li>
                <li>Masaje incluido</li>
                <li>Desayuno en terraza</li>
              </ul>
            </div>
            <div class="price">Desde $8,800 USD / noche</div>
          </article>

          <article class="room">
            <div class="img" style="background-image:url('https://images.unsplash.com/photo-1566665797739-1674de7a421a?auto=format&fit=crop&w=1200&q=80')"></div>
            <div class="content">
              <div class="meta">2 habitaciones · 360 m²</div>
              <h3>Signature Presidential Suite</h3>
              <p>La categoría más alta del hotel: rooftop, piscina privada, mayordomo y experiencia de lujo transformacional.</p>
              <ul>
                <li>Mayordomo privado</li>
                <li>Chef privado</li>
                <li>Rooftop lounge</li>
                <li>Traslado en SUV de lujo</li>
              </ul>
            </div>
            <div class="price">Tarifa premium bajo reserva</div>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="bienestar">
      <div class="container">
        <span class="eyebrow" style="display:block; text-align:center;">Bienestar</span>
        <h2>Spa, gastronomía y experiencias</h2>
        <p class="lead">El bienestar no es un servicio adicional: es el eje que une descanso, sensorialidad, gastronomía y conexión con la cultura local.</p>

        <div class="split">
          <div class="visual" style="background-image:url('https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1400&q=80')"></div>
          <div class="text">
            <h3>Bienestar integral & Spa</h3>
            <p>El área wellness integra circuito de hidroterapia, temazcal ceremonial, tratamientos orgánicos y sesiones de yoga y meditación para renovar cuerpo y mente en un entorno de calma y lujo silencioso.</p>
            <div class="pill-row">
              <span class="pill">Hidroterapia</span>
              <span class="pill">Temazcal</span>
              <span class="pill">Yoga al amanecer</span>
              <span class="pill">Meditación guiada</span>
              <span class="pill">Tratamientos orgánicos</span>
            </div>
          </div>
        </div>

        <div class="split" style="margin-top:18px;">
          <div class="text" style="order:2; background:linear-gradient(180deg, #1a281f, #0a1913);">
            <h3>Gastronomía de autor</h3>
            <p>El restaurante gourmet ofrece desayuno a la carta, cenas privadas, mixología artesanal e ingredientes locales para convertir cada comida en una experiencia sensorial de alto nivel.</p>
            <div class="pill-row">
              <span class="pill">Desayuno a la carta</span>
              <span class="pill">Cenas privadas</span>
              <span class="pill">Room service 24 h</span>
              <span class="pill">Mixología artesanal</span>
              <span class="pill">Menú personalizado</span>
            </div>
          </div>
          <div class="visual" style="order:1; background-image:url('https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1400&q=80')"></div>
        </div>
      </div>
    </section>

    <section class="section" id="organigrama">
      <div class="container">
        <span class="eyebrow" style="display:block; text-align:center;">Estructura organizacional</span>
        <h2>Organigramas</h2>
        <p class="lead">Se integran tanto el organigrama del equipo del proyecto como la estructura funcional del hotel para mostrar una operación clara y profesional.</p>

        <div class="org-wrap">
          <div class="org-tree">
            <div class="org-step">
              <strong>Nivel 1 – Dirección General</strong>
              <ul>
                <li>Gerente General / Director de Propiedad</li>
                <li>Asistente de Dirección</li>
              </ul>
            </div>
            <div class="org-step">
              <strong>Nivel 2 – Gerencias</strong>
              <ul>
                <li>Administración y Finanzas</li>
                <li>Recursos Humanos</li>
                <li>División Cuartos</li>
                <li>Alimentos y Bebidas</li>
                <li>Ventas y Comercialización</li>
                <li>Spa & Bienestar</li>
                <li>Mantenimiento</li>
              </ul>
            </div>
            <div class="org-step">
              <strong>Nivel 3 – Mandos medios / Supervisión</strong>
              <ul>
                <li>Contador General, Compras y TI</li>
                <li>Recepción y Concierge, Ama de Llaves</li>
                <li>Revenue Manager, Ejecutivo de Ventas</li>
                <li>Coordinador de Eventos y Bodas</li>
                <li>Marketing Digital, Experiencias, Fitness y Gestión Ambiental</li>
              </ul>
            </div>
            <div class="org-step">
              <strong>Nivel 4 – Operativo</strong>
              <ul>
                <li>Recepcionistas / Guest Relations</li>
                <li>Mayordomos (Butlers)</li>
                <li>Botones / Valet Parking / Choferes</li>
                <li>Gobernanta, Supervisoras, Camaristas</li>
                <li>Cocineros / Sous Chef, Meseros / Bartenders</li>
                <li>Técnicos Electromecánicos, Plomero / Carpintero, Paisajismo</li>
              </ul>
            </div>
          </div>

          <div class="org-level">
            <article class="org-card">
              <span>Dirección General</span>
              <h4>Alondra Hernández Quevedo</h4>
              <p>Supervisa la operación completa, toma decisiones estratégicas y asegura los estándares de calidad y exclusividad.</p>
            </article>
            <article class="org-card">
              <span>Marketing y Ventas</span>
              <h4>Luis Mauricio López Santos</h4>
              <p>Dirige promoción, posicionamiento de marca, campañas digitales y alianzas comerciales.</p>
            </article>
            <article class="org-card">
              <span>Ventas VIP</span>
              <h4>Kassandra Isabel Velázquez Arguelles</h4>
              <p>Gestiona clientes VIP, convenios estratégicos y cierre de ventas de alto valor.</p>
            </article>
            <article class="org-card">
              <span>Operaciones</span>
              <h4>Recepción, A&B y Ama de Llaves</h4>
              <p>Coordinan servicio personalizado, limpieza boutique, gastronomía y experiencia del huésped.</p>
            </article>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="foda">
      <div class="container">
        <span class="eyebrow" style="display:block; text-align:center;">Análisis estratégico</span>
        <h2>FODA</h2>
        <p class="lead">Una síntesis clara de los factores internos y externos que respaldan el posicionamiento del hotel en el segmento de ultra lujo.</p>

        <div class="swot-grid">
          <article class="swot-card f">
            <h3>Fortalezas</h3>
            <ul>
              <li>Ubicación privilegiada entre selva y playa.</li>
              <li>Servicio altamente personalizado.</li>
              <li>Concepto wellness boutique y baja densidad.</li>
            </ul>
          </article>
          <article class="swot-card o">
            <h3>Oportunidades</h3>
            <ul>
              <li>Crecimiento del turismo internacional de lujo.</li>
              <li>Mayor demanda de experiencias sustentables.</li>
              <li>Alianzas con agencias especializadas y plataformas premium.</li>
            </ul>
          </article>
          <article class="swot-card d">
            <h3>Debilidades</h3>
            <ul>
              <li>Baja capacidad de habitaciones.</li>
              <li>Costos operativos elevados.</li>
              <li>Dependencia del ticket promedio por huésped.</li>
            </ul>
          </article>
          <article class="swot-card a">
            <h3>Amenazas</h3>
            <ul>
              <li>Competencia fuerte en el destino.</li>
              <li>Fenómenos naturales y sargazo.</li>
              <li>Fluctuaciones económicas y regulatorias.</li>
            </ul>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="reserva">
      <div class="container">
        <span class="eyebrow" style="display:block; text-align:center;">Reserva</span>
        <h2>Tu página de reserva</h2>
        <p class="lead">Diseñada para funcionar como un módulo elegante de reserva directa, con campos básicos y mensaje de contacto inmediato para concierge.</p>

        <div class="reserve-grid">
          <div class="card reserve-panel">
            <h3>Reservación personalizada</h3>
            <p>Completa los datos y nuestro concierge puede dar seguimiento a la solicitud. Este bloque puede conectarse más adelante a WhatsApp, correo o un motor real de reservaciones.</p>
            <form class="reserve-form" onsubmit="event.preventDefault(); alert('Solicitud enviada. Integra aquí tu motor real de reservas o WhatsApp.');">
              <div class="reserve-row">
                <div class="field">
                  <label for="name">Nombre</label>
                  <input id="name" type="text" placeholder="Tu nombre completo" />
                </div>
                <div class="field">
                  <label for="email">Correo</label>
                  <input id="email" type="email" placeholder="correo@ejemplo.com" />
                </div>
              </div>
              <div class="reserve-row">
                <div class="field">
                  <label for="arrival">Llegada</label>
                  <input id="arrival" type="date" />
                </div>
                <div class="field">
                  <label for="departure">Salida</label>
                  <input id="departure" type="date" />
                </div>
              </div>
              <div class="reserve-row">
                <div class="field">
                  <label for="suite">Suite</label>
                  <select id="suite">
                    <option>Deluxe Garden Suite</option>
                    <option>Junior Garden View Suite</option>
                    <option>Master Presidential Suite</option>
                    <option>Signature Presidential Suite</option>
                  </select>
                </div>
                <div class="field">
                  <label for="people">Huéspedes</label>
                  <select id="people">
                    <option>2 Adultos</option>
                    <option>3 Adultos</option>
                    <option>4 Adultos</option>
                  </select>
                </div>
              </div>
              <div class="field">
                <label for="notes">Comentarios</label>
                <textarea id="notes" rows="4" placeholder="Celebración especial, luna de miel, preferencias de spa, etc."></textarea>
              </div>
              <button class="btn btn-primary" type="submit"><i class="fa-solid fa-lock"></i> Enviar solicitud</button>
            </form>
          </div>

          <aside class="booking-summary">
            <span class="eyebrow" style="color:#e8d8ab;">Resumen</span>
            <h3>ALONDRA ESMERALDA RIVIERA Boutique & Spa</h3>
            <p style="color:rgba(255,255,255,.86)">Boutique & Spa ultra lujo en la Riviera Maya, con experiencias íntimas, spa holístico, gastronomía de autor y suites de categoría superior.</p>
            <div class="mini">
              <strong style="display:block; margin-bottom:8px; color:#fff;">Incluye</strong>
              <ul>
                <li>Concierge 24/7</li>
                <li>Servicio personalizado</li>
                <li>Ambiente solo adultos</li>
                <li>Experiencias wellness</li>
                <li>Atención para parejas y celebraciones</li>
              </ul>
            </div>
            <div class="mini">
              <strong style="display:block; margin-bottom:8px; color:#fff;">Canales sugeridos</strong>
              <p style="color:rgba(255,255,255,.84)">WhatsApp, correo, formulario web, Instagram y agencias de lujo.</p>
            </div>
          </aside>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <div class="footer-top">
        <div class="footer-brand">
          <strong>ALONDRA ESMERALDA RIVIERA Boutique & Spa</strong>
          <p>Carretera Federal Cancún-Tulum, Km 250, Riviera Maya, Quintana Roo, México.</p>
          <div class="social">
            <a href="https://wa.me/5219980000000" target="_blank" rel="noopener"><i class="fa-brands fa-whatsapp"></i></a>
            <a href="#"><i class="fa-brands fa-instagram"></i></a>
            <a href="#"><i class="fa-brands fa-facebook-f"></i></a>
          </div>
        </div>
        <div class="footer-links">
          <a href="#resort">Resort</a>
          <a href="#habitaciones">Suites</a>
          <a href="#bienestar">Bienestar</a>
          <a href="#filosofia">Filosofía</a>
          <a href="#organigrama">Organigrama</a>
          <a href="#reserva">Reserva</a>
        </div>
      </div>
      <div class="copy">© 2026 ALONDRA ESMERALDA RIVIERA Boutique & Spa. Todos los derechos reservados.</div>
    </div>
  </footer>

  <a class="floating-wa" href="https://wa.me/5219980000000" target="_blank" rel="noopener" aria-label="WhatsApp"><i class="fa-brands fa-whatsapp"></i></a>
</body>
</html>
