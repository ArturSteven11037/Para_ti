<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Para ti</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;800&display=swap">
<style>
:root{
  --bg:#FFFDFB; --ink:#22222A; --soft:#6B6A78; --star:#E9A294; --star2:#F3C6BE; --blue:#7F90BA;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){--bg:#151722; --ink:#F7EFF0; --soft:#B3B1C2; --star:#F0AFA1; --star2:#8A6F7C; --blue:#9DB0DC;}
}
:root[data-theme="dark"]{--bg:#151722; --ink:#F7EFF0; --soft:#B3B1C2; --star:#F0AFA1; --star2:#8A6F7C; --blue:#9DB0DC;}
*{box-sizing:border-box}
html{height:100%;scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;min-height:100%;background:var(--bg);color:var(--ink);font-family:"Nunito",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;overflow-x:hidden;-webkit-tap-highlight-color:transparent}
main{max-width:34rem;margin:0 auto;padding:12vh 2rem 14vh;position:relative}
.stanza{margin:0 0 26vh;position:relative}
.stanza:last-of-type{margin-bottom:10vh}
p{margin:0;font-size:clamp(1.9rem,8.2vw,2.7rem);line-height:1.22;font-weight:600;letter-spacing:-.01em}
.small{font-size:clamp(1.05rem,4.4vw,1.25rem);font-weight:400;color:var(--soft);line-height:1.6;margin-top:1.4rem;max-width:22rem}
.big{font-weight:800}
.s{position:absolute;color:var(--star);width:1.4rem;height:1.4rem;animation:tw 3.6s ease-in-out infinite}
.s svg{width:100%;height:100%;display:block;fill:currentColor}
.s.b{color:var(--blue)}
.s.l{color:var(--star2)}
@keyframes tw{0%,100%{opacity:.35;transform:scale(.8) rotate(0)}50%{opacity:1;transform:scale(1.1) rotate(12deg)}}
.hint{color:var(--soft);font-size:.95rem;text-align:center;margin-top:6vh}
.pop{position:fixed;width:1.3rem;height:1.3rem;color:var(--star);pointer-events:none;animation:pop 1.4s ease-out forwards;z-index:5}
.pop svg{width:100%;height:100%;fill:currentColor}
@keyframes pop{0%{opacity:0;transform:translateY(0) scale(.3)}20%{opacity:1}100%{opacity:0;transform:translateY(-70px) scale(1.2) rotate(40deg)}}
.hero p{animation:rise 1.4s ease-out both}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
@media (prefers-reduced-motion:reduce){.s,.pop,.hero p{animation:none}.s{opacity:.8}.pop{display:none}}
:focus-visible{outline:2px solid var(--blue);outline-offset:3px}
</style>
</head>
<body>
<main id="m">
  <section class="stanza hero">
    <span class="s" style="top:-1.5rem;right:.5rem"><svg viewBox="0 0 24 24"><path d="M12 0c.8 6.5 4.5 10.2 12 12-7.5 1.8-11.2 5.5-12 12-.8-6.500-4.500-10.200-12-12C7.500 10.200 11.200 6.500 12 0z"/></svg></span>
    <span class="s l" style="top:5rem;right:-.2rem;width:.9rem;height:.9rem;animation-delay:1.2s"><svg viewBox="0 0 24 24"><path d="M12 0c.8 6.5 4.5 10.2 12 12-7.5 1.8-11.2 5.5-12 12-.8-6.500-4.500-10.200-12-12C7.500 10.200 11.200 6.500 12 0z"/></svg></span>
    <p>Para esa persona<br>que ilumina<br>sin darse cuenta.</p>
    <p class="small">Esto es para ti. Quédate un momento.</p>
  </section>

  <section class="stanza">
    <span class="s b" style="top:-2rem;left:-.4rem;width:1rem;height:1rem;animation-delay:.6s"><svg viewBox="0 0 24 24"><path d="M12 0c.8 6.5 4.5 10.2 12 12-7.5 1.8-11.2 5.5-12 12-.8-6.500-4.500-10.200-12-12C7.500 10.200 11.200 6.500 12 0z"/></svg></span>
    <p>Si todo está hecho<br>de polvo de estrellas,<br><span class="big">tú eres de las que<br>brillan más.</span></p>
  </section>

  <section class="stanza">
    <span class="s" style="bottom:-2.4rem;right:1rem;animation-delay:2s"><svg viewBox="0 0 24 24"><path d="M12 0c.8 6.5 4.5 10.2 12 12-7.5 1.8-11.2 5.5-12 12-.8-6.500-4.500-10.200-12-12C7.500 10.200 11.200 6.500 12 0z"/></svg></span>
    <p>Gracias por hacer<br>los días más suaves,<br>por tu risa,<br>por tu forma de estar.</p>
  </section>

  <section class="stanza">
    <p>Ojalá nunca olvides<br>lo mucho que vales.</p>
    <p class="small">Y que, pase lo que pase, siempre hay alguien que se alegra de que existas.</p>
    <p class="hint">toca la pantalla ✦</p>
  </section>
</main>
<script>
(function(){
  var svg='<svg viewBox="0 0 24 24"><path d="M12 0c.8 6.5 4.5 10.2 12 12-7.5 1.8-11.2 5.5-12 12-.8-6.5-4.5-10.2-12-12C7.5 10.2 11.2 6.5 12 0z"/></svg>';
  function pop(x,y){
    var e=document.createElement('span');
    e.className='pop';
    e.style.left=(x-10)+'px';e.style.top=(y-10)+'px';
    e.innerHTML=svg;
    document.body.appendChild(e);
    setTimeout(function(){e.remove()},1500);
  }
  document.addEventListener('pointerdown',function(ev){
    for(var i=0;i<3;i++){pop(ev.clientX+(Math.random()*50-25),ev.clientY+(Math.random()*30-15));}
  });
})();
</script>
</body>
</html>
