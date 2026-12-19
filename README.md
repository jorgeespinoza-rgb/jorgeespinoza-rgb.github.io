<div align="center">

<a href="https://jorgeespinoza-rgb.github.io/">
  <img src="https://placehold.co/640x320/16101d/ffd25a?text=Jorge+Espinoza+%C2%B7+Editor&font=montserrat" alt="Portada genérica de Jorge Espinoza" width="640" />
</a>

### [Entra para ver mis redes](https://jorgeespinoza-rgb.github.io/)

</div>

<details>
<summary>Ver código HTML del portafolio</summary>

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Jorge Espinoza · Editor de video</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="[https://fonts.googleapis.com](https://fonts.googleapis.com)">
<link rel="stylesheet" href="[https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,700;12..96,800&display=swap](https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,700;12..96,800&display=swap)">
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
.avatar-box{background:var(--gold);border:3px solid var(--ink);border-radius:20px;overflow:hidden;
  box-shadow:8px 8px 0 var(--purple);aspect-ratio:9/16;max-height:420px;justify-self:center;width:100%}
.avatar-box img{width:100%;height:100%;object-fit:cover;display:block}
.timeline{margin-top:44px;background:var(--panel);border:2px solid var(--line);border-radius:12px;padding:14px;overflow:hidden}
.track{display:flex;gap:4px;margin-bottom:6px;height:26px}
.track i{display:block;border-radius:4px;background:var(--gold)}
.track.b i{background:var(--purple)}
.track.c i{background:var(--cyan)}
.ruler{display:flex;justify-content:space-between;color:var(--muted);font-size:.75rem;margin-top:8px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(155px,1fr));gap:14px}
.clip{position:relative;aspect-ratio:9/16;border-radius:12px;overflow:hidden;text-decoration:none;
  display:flex;flex-direction:column;justify-content:flex-end;padding:12px;border:2px solid var(--ink)}
.clip:nth-child(3n+1){background:linear-gradient(165deg,var(--gold),var(--purple) 62%,var(--ink))}
.clip:nth-child(3n+2){background:linear-gradient(165deg,var(--cyan),#2a1847 65%,var(--ink))}
.clip:nth-child(3n){background:linear-gradient(165deg,var(--purple),#1b1228 70%,var(--ink))}
.services{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:14px}
.svc{background:var(--panel);border:2px solid var(--line);border-radius:12px;padding:20px}
.contact{text-align:center;border-top:2px solid var(--line)}
footer{padding:24px 0 40px;text-align:center;color:var(--muted);font-size:.85rem}
</style>
</head>
<body>
<header class="hero"><div class="wrap">
  <div class="hero-grid">
    <div>
      <p class="role">Editor de video · @espinozaaaeditor</p>
      <h1>Jorge Espinoza</h1>
      <p class="lead">Edito videos cortos con buen ritmo, cortes limpios y subtítulos que se leen.</p>
      <div class="btns">
        <a class="btn main" href="#trabajos">Ver mis videos</a>
        <a class="btn cyan" href="[https://www.paypal.com/paypalme/my/settings?flow=cmV0dXJuVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmUmY2FuY2VsVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmU=](https://www.paypal.com/paypalme/my/settings?flow=cmV0dXJuVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmUmY2FuY2VsVXJsPWh0dHBzOi8vd3d3LnBheXBhbC5jb20vbXlhY2NvdW50L3RyYW5zZmVyL2hvbWVwYWdlL21vcmU=)" target="_blank" rel="noopener">PayPal</a>
        <a class="btn" href="#contacto">Redes</a>
      </div>
    </div>
    <div class="avatar-box"><img src="avatar.png" alt="Ilustración de Jorge Espinoza"></div>
  </div>
</div></header>
<main>
<section id="trabajos"><div class="wrap"><h2>Mis videos</h2><div class="grid">
  <a class="clip" href="[https://www.tiktok.com/@espinozaaaeditor](https://www.tiktok.com/@espinozaaaeditor)" target="_blank" rel="noopener"><b>Video 1</b><span>TikTok</span></a>
</div></div></section>
<section id="contacto" class="contact"><div class="wrap"><h2>Redes</h2><div class="btns">
  <a class="btn main" href="[https://www.tiktok.com/@espinozaaaeditor](https://www.tiktok.com/@espinozaaaeditor)" target="_blank" rel="noopener">TikTok</a>
  <a class="btn" href="[https://www.instagram.com/espinozaaa_edita/](https://www.instagram.com/espinozaaa_edita/)" target="_blank" rel="noopener">Instagram</a>
  <a class="btn" href="[https://www.facebook.com/profile.php?id=61596525447038](https://www.facebook.com/profile.php?id=61596525447038)" target="_blank" rel="noopener">Facebook</a>
</div></div></section>
</main>
<footer><div class="wrap">© Jorge Espinoza</div></footer>
</body>
</html>
