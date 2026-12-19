<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Jorge Espinoza · Editor de video</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,700;12..96,800&display=swap">
<style>
:root{
  --bg:#16101d; --panel:#22182e; --line:#3b2b4f; --text:#fffdf7; --muted:#d9cde8;
  --gold:#ffd25a; --purple:#6c169c; --cyan:#2be4ea; --ink:#120d16;
  color-scheme:dark; box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--text);font-family:"Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",sans-serif;line-height:1.55}
a{color:inherit}
.wrap{max-width:1040px;margin:0 auto;padding:0 20px}
section{padding:64px 0}
h2{font-size:clamp(1.6rem,4vw,2.2rem);margin:0 0 8px;letter-spacing:-.02em}
.sub{color:var(--muted);margin:0 0 28px;max-width:58ch}
:focus-visible{outline:3px solid var(--cyan);outline-offset:3px}

/* Hero */
.hero{padding-top:64px}
.hero-grid{display:grid;grid-template-columns:minmax(0,1.35fr) minmax(240px,.65fr);gap:28px;align-items:center}
@media (max-width:800px){.hero-grid{grid-template-columns:1fr}}
.role{display:inline-block;background:var(--gold);color:var(--ink);font-weight:800;font-size:.9rem;
  padding:4px 12px;border-radius:999px;border:2px solid var(--ink);margin:0 0 14px}
h1{font-size:clamp(2.8rem,9.5vw,6.2rem);line-height:.94;margin:0;font-weight:800;letter-spacing:-.04em;
  text-shadow:-.035em 0 var(--cyan),.04em 0 var(--gold)}
.lead{font-size:1.12rem;max-width:48ch;margin:20px 0 24px;color:var(--text)}
.btns{display:flex;gap:12px;flex-wrap:wrap}
.btn{display:inline-flex;align-items:center;gap:8px;padding:12px 20px;border-radius:999px;
  font-weight:800;text-decoration:none;border:2px solid var(--gold);background:transparent;color:var(--text)}
.btn.main{background:var(--gold);border-color:var(--ink);color:var(--ink);box-shadow:4px 4px 0 var(--purple)}
.btn.cyan{background:var(--cyan);border-color:var(--ink);color:var(--ink);box-shadow:4px 4px 0 var(--purple)}
.btn:hover{transform:translate(-1px,-1px);filter:brightness(1.05)}

/* Avatar */
.avatar-box{background:var(--gold);border:3px solid var(--ink);border-radius:20px;overflow:hidden;
  box-shadow:8px 8px 0 var(--purple);aspect-ratio:9/16;max-height:420px;justify-self:center;width:100%}
.avatar-box img{width:100%;height:100%;object-fit:cover;display:block}

/* Línea de tiempo */
.timeline{margin-top:44px;background:var(--panel);border:2px solid var(--line);border-radius:12px;padding:14px;overflow:hidden}
.track{display:flex;gap:4px;margin-bottom:6px;height:26px}
.track i{display:block;border-radius:4px;background:var(--gold)}
.track.b i{background:var(--purple)}
.track.c i{background:var(--cyan)}
.ruler{display:flex;justify-content:space-between;color:var(--muted);font-size:.75rem;margin-top:8px}

/* Trabajos */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(155px,1fr));gap:14px}
.clip{position:relative;aspect-ratio:9/16;border-radius:12px;overflow:hidden;text-decoration:none;
  display:flex;flex-direction:column;justify-content:flex-end;padding:12px;border:2px solid var(--ink);
  box-shadow:4px 4px 0 rgba(0,0,0,.45)}
.clip:nth-child(3n+1){background:linear-gradient(165deg,var(--gold),var(--purple) 62%,var(--ink))}
.clip:nth-child(3n+2){background:linear-gradient(165deg,var(--cyan),#2a1847 65%,var(--ink))}
.clip:nth-child(3n){background:linear-gradient(165deg,var(--purple),#1b1228 70%,var(--ink))}
.clip::before{content:"";position:absolute;top:50%;left:50%;width:0;height:0;margin:-16px 0 0 -10px;
  border-left:26px solid rgba(255,253,247,.9);border-top:16px solid transparent;border-bottom:16px solid transparent}
.clip b{position:relative;color:#fff;text-shadow:0 2px 8px rgba(0,0,0,.75)}
.clip span{position:relative;font-size:.82rem;color:var(--gold);text-shadow:0 2px 8px rgba(0,0,0,.75)}
.clip:hover{border-color:var(--gold);transform:translateY(-2px)}

/* Servicios */
.services{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:14px}
.svc{background:var(--panel);border:2px solid var(--line);border-radius:12px;padding:20px}
.svc h3{margin:0 0 6px;font-size:1.15rem;color:var(--gold)}
.svc p{margin:0;color:var(--muted)}

/* Contacto & redes */
.contact{text-align:center;border-top:2px solid var(--line);background:linear-gradient(180deg,transparent,rgba(108,22,156,.22))}
.contact h2{font-size:clamp(2rem,6vw,3.2rem)}
.contact .sub{margin-inline:auto}
.contact .btns{justify-content:center}
footer{padding:24px 0 40px;text-align:center;color:var(--muted);font-size:.85rem}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>

<header class="hero"><div class="wrap">
  <div class="hero-grid">
    <div>
      <p class="role">Editor de video · @espinozaaaeditor</p>
      <h1>Jorge Espinoza</h1>
      <p class="lead">Edito videos cortos con buen ritmo, cortes limpios y subtítulos que se leen, para que la gente no pase de largo.</p>
      <div class="btns">
        <a class="btn main" href="#trabajos">Ver mis videos</a>
        <a class="btn cyan" href="https://www.paypal.com/paypalme/my/settings?flow=cmV0dXJuVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmUmY2FuY2VsVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmU=" target="_blank" rel="noopener">PayPal / Propina</a>
        <a class="btn" href="#contacto">Redes y contacto</a>
      </div>
    </div>
    <div class="avatar-box">
      <!-- Sube tu imagen como avatar.png en la raíz del repo para que se vea aquí -->
      <img src="avatar.png" alt="Ilustración de Jorge Espinoza">
    </div>
  </div>

  <div class="timeline" aria-hidden="true">
    <div class="track"><i style="flex:3"></i><i style="flex:1"></i><i style="flex:4"></i><i style="flex:2"></i><i style="flex:3"></i></div>
    <div class="track b"><i style="flex:2"></i><i style="flex:5"></i><i style="flex:1"></i><i style="flex:4"></i></div>
    <div class="track c"><i style="flex:6"></i><i style="flex:2"></i><i style="flex:4"></i></div>
    <div class="ruler"><span>0:00</span><span>0:15</span><span>0:30</span><span>0:45</span><span>1:00</span></div>
  </div>
</div></header>

<main>
<section id="trabajos"><div class="wrap">
  <h2>Mis videos</h2>
  <p class="sub">Una muestra de lo que he editado. Toca cualquiera para ir a mi TikTok.</p>
  <div class="grid">
    <a class="clip" href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener"><b>Video 1</b><span>Título del proyecto</span></a>
    <a class="clip" href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener"><b>Video 2</b><span>Título del proyecto</span></a>
    <a class="clip" href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener"><b>Video 3</b><span>Título del proyecto</span></a>
    <a class="clip" href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener"><b>Video 4</b><span>Título del proyecto</span></a>
    <a class="clip" href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener"><b>Video 5</b><span>Título del proyecto</span></a>
    <a class="clip" href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener"><b>Video 6</b><span>Título del proyecto</span></a>
  </div>
  <p class="sub" style="margin-top:24px">Más ediciones en <a href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener">@espinozaaaeditor</a>.</p>
</div></section>

<section id="servicios"><div class="wrap">
  <h2>Qué puedo editar por ti</h2>
  <p class="sub">Me mandas el material en bruto y te devuelvo el video listo para publicar.</p>
  <div class="services">
    <div class="svc"><h3>Videos cortos</h3><p>Cortes, ritmo, transiciones y música para TikTok, Reels y Shorts.</p></div>
    <div class="svc"><h3>Subtítulos</h3><p>Texto animado y sincronizado, fácil de leer en el celular.</p></div>
    <div class="svc"><h3>Videos largos</h3><p>Edición para YouTube, podcasts y entrevistas, con recortes para redes.</p></div>
  </div>
</div></section>

<section id="contacto" class="contact"><div class="wrap">
  <h2>¿Editamos tu próximo video?</h2>
  <p class="sub">Escríbeme por cualquiera de mis redes o apóyame directo por PayPal.</p>
  <div class="btns">
    <a class="btn main" href="https://www.tiktok.com/@espinozaaaeditor" target="_blank" rel="noopener">TikTok</a>
    <a class="btn" href="https://www.instagram.com/espinozaaa_edita/" target="_blank" rel="noopener">Instagram</a>
    <a class="btn" href="https://www.facebook.com/profile.php?id=61596525447038" target="_blank" rel="noopener">Facebook</a>
    <a class="btn cyan" href="https://www.paypal.com/paypalme/my/settings?flow=cmV0dXJuVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmUmY2FuY2VsVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmU=" target="_blank" rel="noopener">PayPal</a>
  </div>
</div></section>
</main>

<footer><div class="wrap">© Jorge Espinoza · @espinozaaaeditor</div></footer>
</body>
</html>
