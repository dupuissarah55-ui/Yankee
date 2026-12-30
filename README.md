# Yankee
<!doctype html>
<html lang="fr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Yankee, mon assistant</title>
<meta name="claude:search" content="Prototype d’assistant compagnon de type Tamagotchi. Un chien cartoon roux change d’humeur, lit les messages à voix haute, suit des tâches et propose un brouillon de réponse à un mail fictif.">
<style>
:root{--bg:#fdf6ee;--card:#fff;--tx:#3b2416;--ac:#127a77;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1f1712;--card:#2d221b;--tx:#f7e9dc;--ac:#5cc9c4;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1f1712;--card:#2d221b;--tx:#f7e9dc;--ac:#5cc9c4;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,sans-serif}
main{max-width:420px;margin:auto;padding:16px}
svg{display:block;width:70%;margin:auto}
.c{background:var(--card);border-radius:18px;padding:14px;margin-top:12px}
button,input,textarea{font:inherit;color:var(--tx);background:var(--card);border:2px solid var(--ac);border-radius:12px;padding:8px 12px}
button{cursor:pointer;margin:4px 4px 0 0}
input,textarea{box-sizing:border-box;width:100%}
li{margin:6px 0}
#tail{transform-origin:395px 362px}.fete #tail{animation:w .25s infinite alternate}
@keyframes w{to{transform:rotate(-18deg)}}
.mail .ear{transform:translateY(-22px)}.ear{transition:.3s}
.dodo .o,#z{display:none}.dodo #z{display:block}
@media (prefers-reduced-motion:reduce){.fete #tail{animation:none}}
</style></head><body><main>
<svg id="dog" viewBox="150 20 380 390" role="img" aria-label="Yankee">
<path id="tail" d="M395 362Q455 370 462 318" fill="none" stroke="#c4753a" stroke-width="15" stroke-linecap="round"/>
<path d="M300 260C280 300 262 330 268 365C275 398 405 398 412 365C418 330 400 300 380 260Z" fill="#c4753a"/>
<ellipse cx="308" cy="385" rx="27" ry="15" fill="#d78f55"/><ellipse cx="372" cy="385" rx="27" ry="15" fill="#d78f55"/>
<path d="M286 274Q340 310 394 274L390 292Q340 328 290 292Z" fill="#1d9e9a"/><circle cx="340" cy="321" r="13" fill="#f2c14e"/>
<path d="M340 60C430 60 468 120 462 185C456 255 405 290 340 290C275 290 224 255 218 185C212 120 250 60 340 60Z" fill="#cd7d43"/>
<path class="ear" d="M250 94C180 100 152 215 180 272C200 310 245 290 250 240C255 190 258 135 270 100Z" fill="#a95a2c"/>
<path class="ear" d="M430 94C500 100 528 215 500 272C480 310 435 290 430 240C425 190 422 135 410 100Z" fill="#a95a2c"/>
<ellipse cx="340" cy="238" rx="58" ry="42" fill="#e3a46a"/>
<g class="o"><g fill="#3b1d0c"><ellipse cx="292" cy="180" rx="33" ry="37"/><ellipse cx="388" cy="180" rx="33" ry="37"/></g><g fill="#d18f24"><ellipse cx="292" cy="192" rx="24" ry="20"/><ellipse cx="388" cy="192" rx="24" ry="20"/></g><g fill="#1c0d05"><circle cx="292" cy="182" r="21"/><circle cx="388" cy="182" r="21"/></g><g fill="#fff"><circle cx="304" cy="166" r="12"/><circle cx="400" cy="166" r="12"/><circle cx="281" cy="196" r="6"/><circle cx="377" cy="196" r="6"/></g></g>
<path id="z" d="M262 185Q292 205 322 185M358 185Q388 205 418 185" fill="none" stroke="#3b1d0c" stroke-width="7" stroke-linecap="round"/>
<path d="M322 220Q340 209 358 220Q356 238 340 242Q324 238 322 220Z" fill="#a9584a"/>
<path id="crown" d="M300 78L295 35L322 58L340 25L358 58L385 35L380 78Z" fill="#f2c14e" display="none"/>
<path d="M340 242V250M322 250Q331 262 340 250Q349 262 358 250" fill="none" stroke="#7a3b25" stroke-width="3" stroke-linecap="round"/>
</svg>
<div class="c" id="say" aria-live="polite">Coucou ! Je suis prêt. (Prototype : données fictives uniquement.)</div>
<div><button id="mail">📬 Simuler un mail</button><button id="brief">☀️ Mon brief</button><button id="off">😴 Déconnexion</button><button id="rel">🔔 Relances</button><button id="pause">☕ Pause</button></div>
<div class="c"><label for="tpl">Trames</label> <select id="tpl" style="font:inherit;max-width:100%"><option value="">Choisir…</option><option value="Bonjour, je me permets de revenir vers vous au sujet de mon précédent message. Bien cordialement">Relance</option><option value="Bonjour, seriez-vous disponible pour un rendez-vous la semaine prochaine ? Bien cordialement">Demande de rendez-vous</option><option value="Compte rendu
- Objet :
- Décisions :
- À faire :">Compte rendu</option></select></div>
<div class="c" id="rep" hidden><textarea id="draft" rows="3" aria-label="Brouillon"></textarea><button id="send">J’envoie (simulation)</button></div>
<div class="c"><input id="task" placeholder="Nouvelle tâche, puis Entrée" aria-label="Nouvelle tâche"><ul id="list"></ul></div>
</main><script>
const $=i=>document.getElementById(i);
let T=[];try{T=JSON.parse(localStorage.getItem('yk'))||[]}catch(e){}
function mood(m,t){$('dog').setAttribute('class',m);$('say').textContent=t;try{speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(t);u.lang='fr-FR';speechSynthesis.speak(u)}catch(e){}}
function save(){try{localStorage.setItem('yk',JSON.stringify(T))}catch(e){}}
function draw(){$('list').textContent='';T.forEach((t,i)=>{const l=document.createElement('li'),b=document.createElement('button');b.textContent='✓';b.setAttribute('aria-label','Terminer');b.onclick=()=>{T.splice(i,1);save();draw();win('Bravo, une de moins !')};l.append(b,' '+t);$('list').append(l)})}
$('task').onkeydown=e=>{const v=e.target.value.trim();if(e.key==='Enter'&&v){T.push(v);e.target.value='';save();draw();mood('','C’est noté.')}};
let pts=0;try{pts=Number(localStorage.getItem('ykp'))||0}catch(e){}
function crown(){$('crown').setAttribute('display',pts>=3?'inline':'none')}
function win(t){pts++;try{localStorage.setItem('ykp',pts)}catch(e){}crown();mood('fete',pts===3?'Trois victoires : j’ai gagné ma couronne !':t)}
crown();
$('pause').onclick=()=>win('Belle idée de souffler un peu.');
$('rel').onclick=()=>{$('rep').hidden=false;$('draft').value='Bonjour Camille, je reviens vers vous au sujet de ma demande. Bien cordialement';mood('mail','Camille n’a pas répondu depuis 5 jours. Je prépare une relance ?')};
$('tpl').onchange=e=>{if(e.target.value){$('rep').hidden=false;$('draft').value=e.target.value;mood('','Voilà ta trame, à compléter.')}};
$('mail').onclick=()=>{if($('dog').classList.contains('dodo')){$('say').textContent='Chut, déconnexion. On verra ça demain.';return}$('rep').hidden=false;$('draft').value='Bonjour Paul, jeudi à 14 h me convient. Bonne journée !';mood('mail','Paul veut déplacer la réunion à jeudi 14 h. Je te propose cette réponse.')};
$('send').onclick=()=>{$('rep').hidden=true;mood('fete','C’est envoyé, pour de faux !')};
$('brief').onclick=()=>mood('',T.length?'Au programme : '+T.join(', ')+'.':'Rien à faire pour l’instant. Profite !');
$('off').onclick=()=>{$('rep').hidden=true;mood('dodo','Fin de journée. Je garde le reste pour demain.')};
draw();
</script></body></html>
