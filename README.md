<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Piñataland: piñatas artesanales y personalizadas para cumpleaños, posadas y eventos especiales en Monterrey.">
<meta name="keywords" content="piñatas artesanales, piñatas personalizadas, piñatas para fiestas, Monterrey">
<title>Piñataland | Piñatas artesanales y personalizadas</title>
<style>
:root{--pink:#e91e63;--yellow:#ffb300;--teal:#00acc1;--ink:#212121;--cream:#fffaf6;--white:#fff;--muted:#6f6870;--shadow:0 12px 35px rgba(63,35,48,.10)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Inter,"Segoe UI",Arial,sans-serif;background:var(--cream);color:var(--ink);line-height:1.6}
a{color:inherit;text-decoration:none}.wrap{width:min(1120px,92%);margin:auto}
header{position:sticky;top:0;z-index:20;background:rgba(255,250,246,.94);backdrop-filter:blur(12px);border-bottom:1px solid #f3e6e8}
.nav{min-height:76px;display:flex;align-items:center;justify-content:space-between;gap:20px}
.brand{display:flex;align-items:center;gap:10px;font-weight:900;font-size:1.45rem;color:var(--pink);letter-spacing:-.7px}
.brand-mark{width:43px;height:43px;border-radius:14px;background:linear-gradient(135deg,var(--pink),#ff7b9d 55%,var(--yellow));display:grid;place-items:center;color:white;font-size:25px;box-shadow:0 6px 16px #e91e6330}
nav{display:flex;align-items:center;gap:22px;font-size:.93rem;font-weight:700}nav a:hover{color:var(--pink)}
.btn{display:inline-flex;align-items:center;justify-content:center;border:0;border-radius:999px;padding:12px 21px;background:var(--pink);color:white;font-weight:800;cursor:pointer;box-shadow:0 7px 18px #e91e6330;transition:.2s}
.btn:hover{transform:translateY(-2px);filter:brightness(.97)}.btn.yellow{background:var(--yellow);color:#382700;box-shadow:0 7px 18px #ffb30030}.btn.outline{background:white;color:var(--pink);border:1px solid #f4b4c9;box-shadow:none}
.menu-btn{display:none;border:0;background:white;border-radius:10px;padding:9px 12px;font-size:1.3rem}
.hero{padding:76px 0 65px;overflow:hidden;background:radial-gradient(circle at 82% 25%,#ffe3ed 0 13%,transparent 13.3%),radial-gradient(circle at 8% 85%,#fff0c9 0 10%,transparent 10.3%),linear-gradient(135deg,#fffaf6,#fff1f5)}
.hero-grid{display:grid;grid-template-columns:1.1fr .9fr;align-items:center;gap:45px}
.eyebrow{display:inline-block;color:#b5154b;background:#ffe0eb;padding:6px 13px;border-radius:999px;font-size:.82rem;font-weight:800;letter-spacing:.3px}
h1{font-size:clamp(2.6rem,6vw,4.7rem);line-height:1.04;letter-spacing:-2px;margin:18px 0;color:var(--ink)}
h1 span{color:var(--pink)}.hero p{font-size:1.12rem;color:var(--muted);max-width:540px;margin:0 0 25px}
.hero-art{min-height:350px;display:grid;place-items:center;position:relative}
.pinata{width:245px;height:275px;position:relative;filter:drop-shadow(0 22px 18px #9c47632b);transform:rotate(-5deg)}
.pinata .body{position:absolute;inset:35px 28px 25px;border-radius:48% 48% 42% 42%;background:repeating-linear-gradient(0deg,#f9d34a 0 18px,#f9a0bd 18px 36px,#55c6d1 36px 54px,#a98be8 54px 72px);border:5px solid white}
.pinata:before{content:"";position:absolute;left:112px;top:0;width:4px;height:42px;background:#a68a67}
.pinata .eye{position:absolute;top:118px;left:85px;width:13px;height:17px;border-radius:50%;background:#29212b;z-index:2;box-shadow:55px 0 #29212b}
.pinata .smile{position:absolute;z-index:2;left:108px;top:148px;width:34px;height:17px;border-bottom:4px solid #29212b;border-radius:0 0 50% 50%}
.pinata .leg{position:absolute;bottom:0;width:20px;height:45px;background:repeating-linear-gradient(0deg,var(--yellow) 0 9px,var(--pink) 9px 18px);border-radius:0 0 8px 8px}.pinata .leg.one{left:70px}.pinata .leg.two{right:70px}
.spark{position:absolute;color:var(--yellow);font-size:34px}.s1{top:35px;left:35px}.s2{right:35px;top:90px;color:var(--teal)}.s3{bottom:35px;right:50px;color:var(--pink)}
.section{padding:75px 0}.section.white{background:white}.section-head{text-align:center;max-width:680px;margin:0 auto 35px}.section-head h2{font-size:clamp(2rem,4vw,2.8rem);line-height:1.15;margin:10px 0}.section-head p{color:var(--muted);margin:0}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}.card{background:white;border:1px solid #f2e7e9;border-radius:22px;overflow:hidden;box-shadow:var(--shadow);transition:.2s}.card:hover{transform:translateY(-5px)}
.card-art{height:190px;display:grid;place-items:center;font-size:86px;background:linear-gradient(135deg,#ffe5ee,#fff2c9)}.card:nth-child(2) .card-art{background:linear-gradient(135deg,#dff8fa,#f1eaff)}.card:nth-child(3) .card-art{background:linear-gradient(135deg,#fff0d0,#ffe1e9)}
.card-content{padding:20px}.card h3{margin:0 0 7px;font-size:1.15rem}.card p{margin:0 0 15px;color:var(--muted);font-size:.94rem}.tag{display:inline-block;font-size:.76rem;font-weight:800;color:#a91448;background:#ffe6ee;padding:5px 10px;border-radius:30px}
.steps{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}.step{padding:25px;background:var(--cream);border:1px solid #f3e5e8;border-radius:20px}.num{width:40px;height:40px;display:grid;place-items:center;border-radius:13px;background:var(--yellow);font-weight:900}.step h3{margin:14px 0 5px}.step p{margin:0;color:var(--muted);font-size:.94rem}
.about{display:grid;grid-template-columns:.9fr 1.1fr;gap:45px;align-items:center}.about-art{min-height:280px;border-radius:28px;background:linear-gradient(135deg,#ffe1ec,#fff0c8);display:grid;place-items:center;font-size:120px}.about p{color:var(--muted)}
.contact-grid{display:grid;grid-template-columns:.8fr 1.2fr;gap:30px}.contact-panel{background:#fff0f5;border-radius:24px;padding:28px}.contact-panel h3{margin-top:0}.contact-panel p{color:var(--muted)}.contact-form{background:white;border:1px solid #f2e7e9;border-radius:24px;padding:28px;box-shadow:var(--shadow)}
label{display:block;font-weight:750;font-size:.9rem;margin:12px 0 6px}input,select,textarea{width:100%;padding:13px 14px;border:1px solid #e8dce0;border-radius:12px;font:inherit;background:#fffdfd}textarea{min-height:110px;resize:vertical}input:focus,select:focus,textarea:focus{outline:2px solid #f7b4cb;border-color:var(--pink)}
footer{background:#29232a;color:white;padding:35px 0;text-align:center}footer p{margin:5px;color:#ddd;font-size:.9rem}
.note{font-size:.82rem;color:var(--muted);margin-top:12px}
@media(max-width:800px){.hero-grid,.about,.contact-grid{grid-template-columns:1fr}.hero{padding:55px 0}.hero-art{min-height:280px}.cards{grid-template-columns:1fr 1fr}.steps{grid-template-columns:1fr}}
@media(max-width:620px){.menu-btn{display:block}nav{display:none;position:absolute;top:75px;left:0;right:0;background:var(--cream);padding:18px 5%;border-bottom:1px solid #f3e6e8;flex-direction:column;align-items:stretch;gap:14px}nav.open{display:flex}nav .btn{text-align:center}.cards{grid-template-columns:1fr}h1{letter-spacing:-1px}.section{padding:58px 0}}
</style>
</head>
<body>
<header><div class="wrap nav">
<a class="brand" href="#inicio"><span class="brand-mark">✦</span>Piñataland</a>
<button class="menu-btn" aria-label="Abrir menú" onclick="document.querySelector('nav').classList.toggle('open')">☰</button>
<nav>
<a href="#inicio" onclick="closeMenu()">Inicio</a><a href="#catalogo" onclick="closeMenu()">Catálogo</a><a href="#personaliza" onclick="closeMenu()">Personaliza tu piñata</a><a href="#nosotros" onclick="closeMenu()">Sobre nosotros</a><a href="#contacto" onclick="closeMenu()">Contacto</a>
<a class="btn" href="#contacto" onclick="closeMenu()">Cotizar</a>
</nav></div></header>
<main>
<section class="hero" id="inicio"><div class="wrap hero-grid">
<div><span class="eyebrow">HECHAS A MANO EN MONTERREY</span><h1>¡Dale color y alegría <span>a tu fiesta!</span></h1><p>Piñatas artesanales y personalizadas para cumpleaños, posadas y momentos especiales. ¡Hagamos realidad tu idea!</p><a class="btn" href="#catalogo">Ver catálogo</a> <a class="btn yellow" href="#personaliza">Crear mi piñata</a></div>
<div class="hero-art" aria-label="Ilustración decorativa de una piñata colorida"><span class="spark s1">✦</span><span class="spark s2">✧</span><span class="spark s3">✦</span><div class="pinata"><div class="body"></div><div class="eye"></div><div class="smile"></div><div class="leg one"></div><div class="leg two"></div></div></div>
</div></section>
<section class="section white" id="catalogo"><div class="wrap">
<div class="section-head"><span class="eyebrow">NUESTROS DISEÑOS</span><h2>Encuentra tu piñata ideal</h2><p>Conoce algunas ideas para tu celebración. Podemos adaptar el diseño a tu temática.</p></div>
<div class="cards">
<article class="card"><div class="card-art" role="img" aria-label="Piñata de personaje">🦄</div><div class="card-content"><span class="tag">Infantiles</span><h3>Personajes y fantasía</h3><p>Diseños llenos de color inspirados en personajes y temas favoritos.</p><a class="btn outline" href="#contacto">Cotizar diseño</a></div></article>
<article class="card"><div class="card-art" role="img" aria-label="Piñata tradicional de estrella">⭐</div><div class="card-content"><span class="tag">Tradicionales</span><h3>Estrellas y clásicos</h3><p>Piñatas tradicionales para posadas, reuniones y celebraciones.</p><a class="btn outline" href="#contacto">Cotizar diseño</a></div></article>
<article class="card"><div class="card-art" role="img" aria-label="Piñata personalizada para evento">🎂</div><div class="card-content"><span class="tag">Personalizadas</span><h3>Tu idea, hecha piñata</h3><p>Colores, formas y detalles especiales para que combine con tu evento.</p><a class="btn outline" href="#personaliza">Crear diseño</a></div></article>
</div><p class="note">Los diseños e ilustraciones de esta versión son ejemplos visuales. Agreguen fotografías reales y precios cuando los tengan disponibles.</p>
</div></section>
<section class="section" id="personaliza"><div class="wrap">
<div class="section-head"><span class="eyebrow">A TU MANERA</span><h2>Personaliza tu piñata</h2><p>Cuéntanos cómo imaginas tu piñata y te ayudaremos a convertir tu idea en un diseño especial.</p></div>
<div class="steps">
<div class="step"><span class="num">1</span><h3>Elige tu tema</h3><p>Comparte el personaje, la forma o la temática de tu celebración.</p></div>
<div class="step"><span class="num">2</span><h3>Cuéntanos los detalles</h3><p>Indica colores, tamaño aproximado y fecha de tu evento.</p></div>
<div class="step"><span class="num">3</span><h3>Solicita tu cotización</h3><p>Te contactaremos para revisar los detalles y confirmar tu pedido.</p></div>
</div><div style="text-align:center;margin-top:28px"><a class="btn" href="#contacto">Solicitar mi piñata</a></div>
</div></section>
<section class="section white" id="nosotros"><div class="wrap about">
<div class="about-art" aria-label="Decoración de fiesta">🎉</div>
<div><span class="eyebrow">CONÓCENOS</span><h2>Somos Piñataland</h2><p>Somos un emprendimiento dedicado a crear piñatas artesanales para darle un toque especial a cada celebración. Nos gusta transformar ideas en diseños llenos de color, cuidando los detalles y ofreciendo opciones personalizadas para cada ocasión.</p><p>Nuestro objetivo es que encuentres una piñata que haga tu fiesta todavía más memorable.</p><a class="btn outline" href="#contacto">Hablemos de tu evento</a></div>
</div></section>
<section class="section" id="contacto"><div class="wrap">
<div class="section-head"><span class="eyebrow">¡ESTAMOS PARA AYUDARTE!</span><h2>Hagamos tu pedido</h2><p>Déjanos los detalles de tu idea para preparar una cotización.</p></div>
<div class="contact-grid">
<div class="contact-panel"><h3>Contacta a Piñataland</h3><p>Atendemos pedidos para cumpleaños, posadas y eventos especiales en Monterrey y área metropolitana.</p><p><strong>WhatsApp:</strong> agrega aquí el número del negocio.</p><p><strong>Instagram:</strong> agrega aquí el usuario de Piñataland.</p><p class="note">Recuerda solicitar tu piñata con anticipación. El tiempo de elaboración se confirma al cotizar.</p></div>
<form class="contact-form" id="quoteForm">
<label for="name">Tu nombre</label><input id="name" name="name" required placeholder="¿Cómo te llamas?">
<label for="event">Tipo de evento</label><select id="event" name="event"><option>Cumpleaños</option><option>Posada</option><option>Evento especial</option><option>Otro</option></select>
<label for="design">¿Qué diseño tienes en mente?</label><input id="design" name="design" required placeholder="Ej. estrella, personaje, temática...">
<label for="date">Fecha de tu evento</label><input id="date" name="date" type="date">
<label for="details">Detalles adicionales</label><textarea id="details" name="details" placeholder="Tamaño aproximado, colores, cantidad de invitados..."></textarea>
<button class="btn" type="submit" style="margin-top:18px;width:100%">Preparar solicitud</button>
<p class="note">El formulario preparará un mensaje para WhatsApp. Para activarlo, primero hay que configurar el número real del negocio en el archivo.</p>
</form>
</div></div></section>
</main>
<footer><div class="wrap"><div class="brand" style="justify-content:center;color:#ff8eb4"><span class="brand-mark">✦</span>Piñataland</div><p>Piñatas artesanales y personalizadas para celebrar a lo grande.</p><p>Monterrey y área metropolitana · © 2026 Piñataland</p></div></footer>
<script>
function closeMenu(){document.querySelector('nav').classList.remove('open')}
document.getElementById('quoteForm').addEventListener('submit',function(e){
 e.preventDefault();
 const f=new FormData(this);
 const msg=`¡Hola, Piñataland! Quiero solicitar una cotización.%0A Nombre: ${encodeURIComponent(f.get('name'))}%0A Evento: ${encodeURIComponent(f.get('event'))}%0A Diseño: ${encodeURIComponent(f.get('design'))}%0A Fecha: ${encodeURIComponent(f.get('date')||'Por definir')}%0A Detalles: ${encodeURIComponent(f.get('details')||'Sin detalles adicionales')}`;
 const phone='5210000000000'; // REEMPLAZAR por el número real: código de país + número, sin signos ni espacios.
 if(phone==='5210000000000'){alert('¡Gracias! El formulario está listo. Para enviar solicitudes, el equipo debe reemplazar el número de ejemplo por el WhatsApp real de Piñataland.');return;}
 window.open(`https://wa.me/${phone}?text=${msg}`,'_blank');
});
</script>
</body></html>
