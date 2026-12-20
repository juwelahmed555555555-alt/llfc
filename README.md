<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>FARDOUS IS HERE TO HELP YOU</title>
<meta name="claude:search" content="Personal digital service platform with a passport photo maker, agreement letter and CV tools in development, and a My files section for saved work.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Instrument+Sans:wght@400;500;600&family=Noto+Naskh+Arabic:wght@600;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/selfie_segmentation@0.1.1675465747/selfie_segmentation.js" crossorigin="anonymous"></script>
<style id="pageSize">@page{size:A4 portrait;margin:0}</style>
<style>
:root{--ink:#111418;--muted:#5b6472;--blue:#1d4ed8;--blue-soft:#eef3ff;--mist:#f3f5f8;--line:#e2e6ed}
*{box-sizing:border-box}
[hidden]{display:none!important}
body{margin:0;font:15px/1.5 'Instrument Sans',system-ui,sans-serif;color:var(--ink);background:#fff}
h1,h2,h3,.brand{font-family:Fraunces,Georgia,serif;letter-spacing:-.01em;margin:0}
a{color:inherit}
.wrap{max-width:1200px;margin:0 auto;padding:0 20px}

/* Header */
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:20px 0;flex-wrap:wrap;border-bottom:1px solid var(--line)}
.brand{font-size:17px;font-weight:700;text-decoration:none}
.ar{font-family:'Noto Naskh Arabic',serif;color:var(--blue);font-size:18px;font-weight:700}
.top nav{display:flex;gap:18px;font-size:14px}
.top nav a{text-decoration:none;color:var(--muted)}
.top nav a:hover{color:var(--ink)}

/* Home */
.hero{padding:64px 0 48px;text-align:center}
.hero .tagline{color:var(--muted);font-size:13px;letter-spacing:.02em;margin:0 0 18px}
.hero h1{font-size:clamp(34px,6vw,58px);line-height:1.08;max-width:18ch;margin:0 auto}
.hero .ar{font-size:30px;margin:14px 0 8px}
.hero .lead{color:var(--muted);font-size:17px;margin:0}
.tiles{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:18px;padding-bottom:72px}
.tile{position:relative;display:flex;flex-direction:column;gap:12px;border:1px solid var(--line);border-radius:20px;padding:26px;background:#fff;text-decoration:none;min-height:230px;transition:border-color .2s,box-shadow .2s}
.tile:hover{border-color:var(--blue);box-shadow:0 10px 30px rgba(29,78,216,.08)}
.tile .icon{width:64px;height:64px;color:var(--blue);background:var(--blue-soft);border-radius:16px;padding:10px;margin-bottom:6px}
.tile .icon svg{width:100%;height:100%;display:block}
.tile h2{font-size:21px}
.tile p{color:var(--muted);margin:0;font-size:14px}
.tile .go{margin-top:auto;color:var(--blue);font-weight:600;font-size:14px}
.tile.soon{cursor:default;background:var(--mist);border-color:transparent}
.tile.soon:hover{box-shadow:none;border-color:transparent}
.tile.soon .icon{color:#8a93a3;background:#e6e9ef}
.tile.soon .go{color:var(--muted);font-weight:500}

/* Shared page styles */
.back{display:inline-block;margin:24px 0 6px;color:var(--blue);text-decoration:none;font-size:14px;font-weight:600}
.page-title{margin:6px 0 18px;font-size:30px}
.band{background:var(--mist);padding:8px 0 56px;min-height:70vh}
.studio{display:grid;grid-template-columns:250px minmax(0,1fr) 290px;gap:16px}
.panel{background:#fff;border:1px solid var(--line);border-radius:14px;padding:16px;min-width:0}
.panel h3{font-size:17px;margin-bottom:10px}
.drop{display:block;border:1.5px dashed #aab4c5;border-radius:12px;padding:18px;text-align:center;color:var(--muted);cursor:pointer;margin-bottom:10px;font-size:14px}
.drop.over{border-color:var(--blue);background:var(--blue-soft)}
.drop u{color:var(--blue)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:8px 0}
.list{list-style:none;margin:10px 0 0;padding:0;display:grid;gap:10px}
.list li{display:flex;gap:10px;padding:8px;border:1px solid var(--line);border-radius:10px;cursor:pointer}
.list li.on{border-color:var(--blue);box-shadow:0 0 0 1px var(--blue)}
.list img{width:48px;height:60px;object-fit:cover;border-radius:6px;flex:none}
.list div{display:flex;flex-direction:column;gap:4px;min-width:0}
.list small{color:var(--muted);font-size:12px}
.list input[type=number]{width:60px}
.editor{position:relative;max-width:340px;margin:0 auto;aspect-ratio:4/5;background:#f0f2f5;border-radius:10px;overflow:hidden;touch-action:none;cursor:grab}
.editor canvas{width:100%;height:100%;display:block}
.guide{position:absolute;left:20%;right:20%;top:11%;bottom:30%;border:2px dashed rgba(29,78,216,.55);border-radius:50%;pointer-events:none}
.empty{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;color:var(--muted);text-align:center;padding:20px}
.crop{display:flex;gap:10px;align-items:center;margin:12px 0;flex-wrap:wrap}
.muted{color:var(--muted);font-size:13px}
.swatches{display:grid;grid-template-columns:repeat(3,1fr);gap:6px}
.sw{font:inherit;font-size:12px;height:38px;border:1px solid var(--line);border-radius:8px;cursor:pointer}
.sw.on{outline:2px solid var(--blue);outline-offset:1px}
label{display:block;font-size:13px;margin:8px 0}
input[type=range]{width:100%;accent-color:var(--blue)}
.adj{display:grid;grid-template-columns:1fr auto;gap:2px 8px;margin-bottom:10px}
.adj label{grid-column:1/-1;display:flex;justify-content:space-between;margin:0}
.adj button{grid-column:2;justify-self:end}
#analysis{font-size:13px;margin-top:14px;border-top:1px solid var(--line);padding-top:10px}
#analysis h4{margin:0 0 6px;font-size:14px}
#analysis ul{margin:0 0 8px;padding-left:18px}
.sheet{margin-top:16px}
.sheetgrid{display:grid;grid-template-columns:minmax(0,1fr) 260px;gap:16px}
.preview{background:#e7eaf0;border-radius:12px;padding:16px;display:flex;justify-content:center}
#sheet{width:100%;max-width:520px;height:auto;background:#fff;box-shadow:0 6px 20px rgba(0,0,0,.12)}
.pager{display:flex;gap:10px;align-items:center;justify-content:center;margin-top:10px}
.btn{font:inherit;font-weight:600;border-radius:10px;padding:10px 14px;background:var(--blue);color:#fff;border:1px solid var(--blue);cursor:pointer}
.ghost{font:inherit;font-weight:600;border:1px solid var(--line);border-radius:10px;padding:9px 14px;background:#fff;color:var(--ink);cursor:pointer}
.mini{font:inherit;font-size:12px;padding:4px 8px;border-radius:7px;border:1px solid var(--line);background:#fff;cursor:pointer}
button:focus-visible,input:focus-visible,select:focus-visible,a:focus-visible{outline:2px solid var(--blue);outline-offset:2px}
button:disabled{opacity:.4;cursor:default}
select,input[type=number]{font:inherit;padding:4px 6px;border:1px solid var(--line);border-radius:7px}
.fgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:14px}
.fcard{border:1px solid var(--line);border-radius:14px;background:#fff;padding:12px;display:flex;flex-direction:column;gap:8px}
.fcard img{width:100%;aspect-ratio:4/5;object-fit:cover;border-radius:8px;background:#f0f2f5}
.fcard small{color:var(--muted);font-size:12px}
#printArea{display:none}
@media print{body *{visibility:hidden}#printArea,#printArea *{visibility:visible}#printArea{display:block;position:absolute;left:0;top:0;width:100%;height:100%}#printImg{width:100%;height:100%;object-fit:contain}}
@media (max-width:980px){.studio,.sheetgrid{grid-template-columns:1fr}}
</style>
</head>
<body>

<header class="wrap top">
  <a class="brand" href="#home">FARDOUS IS HERE TO HELP YOU</a>
  <span class="ar">فاردوس</span>
  <nav><a href="#home">Home</a><a href="#files">My files</a></nav>
</header>

<section id="home">
  <div class="wrap">
    <div class="hero">
      <p class="tagline">Your Personal Digital Assistance Platform</p>
      <h1>FARDOUS IS HERE TO HELP YOU</h1>
      <div class="ar">فاردوس</div>
      <p class="lead">Making Everyday Tasks Easier.</p>
    </div>
    <div class="tiles" id="tiles"></div>
  </div>
</section>

<section id="photo" class="band" hidden>
  <div class="wrap">
    <a class="back" href="#home">Back to home</a>
    <h2 class="page-title">Passport photo studio</h2>
    <div class="studio">
      <aside class="panel">
        <h3>Photos</h3>
        <label class="drop" id="drop">Drop photos here or <u>browse</u>
          <input type="file" id="fileIn" accept="image/jpeg,image/png,image/webp" multiple hidden>
        </label>
        <div class="row"><button class="ghost" id="clearAll">Clear all</button></div>
        <ul class="list" id="list"></ul>
      </aside>

      <main class="panel">
        <div class="editor" id="wrap">
          <canvas id="editor" width="4" height="5"></canvas>
          <div class="guide"></div>
          <p class="empty" id="empty">Add a photo to start. Drag the photo to line up the face inside the oval.</p>
        </div>
        <div class="crop">
          <button class="ghost" id="centerBtn">Center</button>
          <span class="muted">Drag the photo to position it.</span>
        </div>
        <div id="analysis"></div>
      </main>

      <aside class="panel">
        <h3>Background</h3>
        <div class="swatches" id="swatches"></div>
        <label>Custom colour <input type="color" id="customBg" value="#ffffff"></label>
        <h3 style="margin-top:14px">Black outline</h3>
        <label><input type="checkbox" id="strokeOn" checked> Enable outline</label>
        <label>Thickness (px at 300 DPI) <input type="number" id="strokeW" min="2" max="12" value="4"></label>
        <label>Colour <input type="color" id="strokeC" value="#000000"></label>
        <h3 style="margin-top:14px">Adjustments</h3>
        <div class="row">
          <button class="btn" id="auto">Auto enhance</button>
          <button class="ghost" id="resetAll">Reset all</button>
        </div>
        <div id="adjusts"></div>
      </aside>
    </div>

    <section class="panel sheet">
      <div class="row">
        <label style="margin:0">Orientation
          <select id="orient"><option value="portrait">A4 portrait</option><option value="landscape">A4 landscape</option></select>
        </label>
        <label style="margin:0">Resolution
          <select id="dpi"><option value="300">300 DPI</option><option value="150">150 DPI</option></select>
        </label>
        <label style="margin:0">Spacing (in) <input type="number" id="gap" step="0.05" min="0" max="1" value="0" style="width:70px"></label>
        <label style="margin:0">Margin: 0.2 in on all sides</label>
      </div>
      <div class="sheetgrid" style="margin-top:12px">
        <div>
          <div class="preview"><canvas id="sheet" width="10" height="10"></canvas></div>
          <div class="pager">
            <button class="ghost" id="prev">Previous</button>
            <span id="pageLbl" class="muted"></span>
            <button class="ghost" id="next">Next</button>
          </div>
        </div>
        <div>
          <p class="muted" id="info"></p>
          <div class="row" style="flex-direction:column;align-items:stretch">
            <button class="btn" id="dlPdf">Download print-ready PDF</button>
            <button class="ghost" id="dlPng">Download A4 sheets as PNG</button>
            <button class="ghost" id="dlPhotos">Download edited photos</button>
            <button class="ghost" id="savePhoto">Save this photo to My files</button>
            <button class="ghost" id="saveAll">Save all photos to My files</button>
            <button class="ghost" id="printBtn">Print</button>
          </div>
          <p class="muted" id="status"></p>
        </div>
      </div>
    </section>
  </div>
</section>

<section id="files" hidden>
  <div class="wrap">
    <a class="back" href="#home">Back to home</a>
    <h2 class="page-title">My files</h2>
    <p class="muted">Saved files are kept in this browser only. Clearing site data removes them.</p>
    <div id="fileList" class="fgrid" style="margin-top:16px"></div>
  </div>
</section>

<div id="printArea"><img id="printImg" alt=""></div>
<input type="file" id="replaceIn" accept="image/jpeg,image/png,image/webp" hidden>

<script>
const $ = id => document.getElementById(id);
const PH = {w:1.6, h:2}, A4 = {w:8.27, h:11.69}, ZOOM = 1.2, FKEY = 'fardous-files', MARGIN = 0.2;
const DEF = {brightness:0, contrast:0, saturation:0, exposure:0, warmth:0, gamma:100};
const ADJ = [['brightness','Brightness',-100,100],['contrast','Contrast',-100,100],['saturation','Saturation',-100,100],['exposure','Exposure',-100,100],['warmth','Temperature',-100,100],['gamma','Gamma',50,150]];
const BGS = {original:null, white:'#FFFFFF', light:'#BFDBFE', dark:'#1E3A8A', grey:'#E5E7EB', red:'#C62828', green:'#2E7D32', transparent:null, custom:null};
const NAMES = {original:'Original', white:'White', light:'Light blue', dark:'Dark blue', grey:'Light grey', red:'Red', green:'Green', transparent:'Transparent', custom:'Custom'};
const PAGES = ['home','photo','files'];

// Home tiles. Each symbol is a geometric star built from the point count and radii below.
const TILES = [
  {href:'#photo', title:'Passport photo', desc:'Crop, enhance and print passport photos on A4.', star:[8,44,30], go:'Open'},
  {href:null, title:'Agreement letter', desc:'Write and print agreement letters.', star:[10,44,31], go:'Coming soon'},
  {href:null, title:'CV', desc:'Build a clean CV and export it.', star:[12,44,33], go:'Coming soon'},
  {href:'#files', title:'My files', desc:'Your saved photos, kept in this browser.', star:[16,44,36], go:'Open'}
];
function starSVG(n, R, r){
  const pts=[];
  for (let i=0;i<2*n;i++){
    const rad=i%2?r:R, a=Math.PI*i/n-Math.PI/2;
    pts.push((50+rad*Math.cos(a)).toFixed(2)+','+(50+rad*Math.sin(a)).toFixed(2));
  }
  return `<svg viewBox="0 0 100 100" aria-hidden="true"><polygon points="${pts.join(' ')}" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round"/><circle cx="50" cy="50" r="${(r*0.42).toFixed(2)}" fill="none" stroke="currentColor" stroke-width="1.4"/></svg>`;
}
function renderTiles(){
  $('tiles').innerHTML = TILES.map(t=>{
    const inner=`<span class="icon">${starSVG(...t.star)}</span><h2>${t.title}</h2><p>${t.desc}</p><span class="go">${t.go}</span>`;
    return t.href ? `<a class="tile" href="${t.href}">${inner}</a>` : `<div class="tile soon" aria-disabled="true">${inner}</div>`;
  }).join('');
}

const state = {photos:[], sel:-1, dpi:300, orient:'portrait', page:0, queue:Promise.resolve(), uid:0, replaceAt:-1};
let seg = null;

const clamp = (v,a,b) => Math.min(b, Math.max(a, v));
const cur = () => state.photos[state.sel] || null;
const esc = s => String(s).replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const sleep = ms => new Promise(r => setTimeout(r, ms));
const toBlob = (c,t,q) => new Promise(r => c.toBlob(r,t,q));
function save(blob, name){ const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download=name; a.click(); setTimeout(()=>URL.revokeObjectURL(a.href),5000); }
async function loadImg(f){ const img=new Image(); img.src=URL.createObjectURL(f); await img.decode(); return img; }

// Page routing (hash-based)
function route(){
  const h = PAGES.includes(location.hash.slice(1)) ? location.hash.slice(1) : 'home';
  PAGES.forEach(p => $(p).hidden = p !== h);
  if (h==='files') renderFiles();
  if (h==='photo') drawSheet();
  window.scrollTo(0,0);
}
window.addEventListener('hashchange', route);

function buildAdjusts(){
  $('adjusts').innerHTML = ADJ.map(([k,l,mn,mx]) => `<div class="adj"><label>${l}<output id="o_${k}"></output></label><input type="range" id="r_${k}" min="${mn}" max="${mx}" step="1"><button class="mini" data-reset="${k}">Reset</button></div>`).join('');
  $('swatches').innerHTML = Object.keys(NAMES).map(k => `<button class="sw" data-bg="${k}" style="${swStyle(k)}">${NAMES[k]}</button>`).join('');
}
function swStyle(k){
  const c = BGS[k];
  if (c) return `background:${c};color:${['dark','red','green'].includes(k)?'#fff':'#111'}`;
  if (k==='transparent') return 'background:repeating-conic-gradient(#d1d5db 0 25%,#fff 0 50%) 0 0/12px 12px';
  if (k==='original') return 'background:linear-gradient(135deg,#9ca3af,#e5e7eb)';
  return 'background:#fff';
}

// Image analysis: measures the real photo and proposes moderate corrections
function analyze(img){
  const N=120, c=document.createElement('canvas'); c.width=c.height=N;
  const g=c.getContext('2d',{willReadFrequently:true}); g.drawImage(img,0,0,N,N);
  const d=g.getImageData(0,0,N,N).data, L=new Float32Array(N*N);
  let s=0, s2=0, sat=0;
  for (let i=0,j=0;i<d.length;i+=4,j++){
    const r=d[i], gg=d[i+1], b=d[i+2], l=0.299*r+0.587*gg+0.114*b;
    L[j]=l; s+=l; s2+=l*l;
    const mx=Math.max(r,gg,b), mn=Math.min(r,gg,b); sat += mx ? (mx-mn)/mx : 0;
  }
  const n=N*N, mean=s/n, sd=Math.sqrt(Math.max(0,s2/n-mean*mean)), sa=sat/n;
  let e=0; for (let y=0;y<N;y++) for (let x=1;x<N;x++) e+=Math.abs(L[y*N+x]-L[y*N+x-1]);
  const edge=e/(N*(N-1));
  const a={brightness:0, contrast:0, saturation:0}, notes=[];
  if (mean<100){ a.brightness=Math.min(30,Math.round((120-mean)/2.5)); notes.push(`Brightness: slightly low (average ${Math.round(mean)}/255). Increase by ${a.brightness}%.`); }
  else if (mean>190){ a.brightness=-Math.min(30,Math.round((mean-170)/2.5)); notes.push(`Brightness: high (average ${Math.round(mean)}/255). Reduce by ${-a.brightness}%.`); }
  else notes.push('Brightness: good');
  if (sd<45){ a.contrast=Math.min(25,Math.round((55-sd)*0.8)); notes.push(`Contrast: low. Increase by ${a.contrast}%.`); }
  else notes.push('Contrast: good');
  if (sa<0.2){ a.saturation=Math.min(20,Math.round((0.25-sa)*80)); notes.push(`Saturation: slightly low. Increase by ${a.saturation}%.`); }
  else notes.push('Saturation: good');
  notes.push(`Sharpness: ${edge<5?'soft':edge<12?'moderate':'sharp'}.`);
  return {a, notes};
}

// Background removal (MediaPipe Selfie Segmentation, runs in the browser; nothing uploaded)
async function removeBg(p){
  if (typeof SelfieSegmentation==='undefined') throw new Error('library missing');
  if (!seg){
    seg = new SelfieSegmentation({locateFile:f=>`https://cdn.jsdelivr.net/npm/@mediapipe/selfie_segmentation@0.1.1675465747/${f}`});
    seg.setOptions({modelSelection:1});
  }
  const res = await new Promise((resolve,reject)=>{
    const t=setTimeout(()=>reject(new Error('timeout')),30000);
    seg.onResults(r=>{clearTimeout(t);resolve(r);});
    seg.send({image:p.img}).catch(e=>{clearTimeout(t);reject(e);});
  });
  const m=res.segmentationMask, c=document.createElement('canvas');
  c.width=m.width; c.height=m.height; c.getContext('2d').drawImage(m,0,0);
  p.mask=c;
}
function queueRemoval(p){
  state.queue = state.queue
    .then(()=>removeBg(p))
    .then(()=>{ if (p.mask) p.bg='white'; p.status = p.mask ? 'Background removed' : 'Background removal unavailable'; },
          ()=>{ p.mask=null; p.status='Background removal unavailable'; })
    .then(refresh);
}

// Upload
async function addFiles(files){
  const ok=[...files].filter(f=>/^image\/(jpeg|png|webp)$/.test(f.type));
  if (!ok.length){ $('status').textContent='Please choose JPG, JPEG, PNG or WEBP photos.'; return; }
  for (const f of ok){
    const img=await loadImg(f);
    const p={id:++state.uid, name:f.name.replace(/\.[^.]+$/,''), img, mask:null, copies:4, bg:'original', custom:'#ffffff',
             pan:{x:0,y:0}, adj:{...DEF}, stroke:true, strokeW:4, strokeColor:'#000000', out:null,
             an:analyze(img), status:'Removing background…'};
    state.photos.push(p);
    if (state.sel<0) state.sel=state.photos.length-1;
    queueRemoval(p);
  }
  $('status').textContent=''; refresh();
}
const drop=$('drop');
['dragenter','dragover'].forEach(t=>drop.addEventListener(t,e=>{e.preventDefault();drop.classList.add('over');}));
['dragleave','drop'].forEach(t=>drop.addEventListener(t,e=>{e.preventDefault();drop.classList.remove('over');}));
drop.addEventListener('drop',e=>addFiles(e.dataTransfer.files));
$('fileIn').onchange=e=>{addFiles(e.target.files); e.target.value='';};
$('replaceIn').onchange=async e=>{
  const f=e.target.files[0]; e.target.value=''; const p=state.photos[state.replaceAt]; if(!f||!p) return;
  p.img=await loadImg(f); p.mask=null; p.bg='original'; p.pan={x:0,y:0}; p.an=analyze(p.img);
  p.status='Removing background…'; queueRemoval(p); refresh();
};
$('clearAll').onclick=()=>{ state.photos=[]; state.sel=-1; refresh(); };

// Crop is always 4:5. Pan moves the window across the photo; zoom is fixed for a consistent face size.
function cropRect(p){
  const iw=p.img.naturalWidth, ih=p.img.naturalHeight;
  const base=Math.min(ih, iw*1.25), ch=base/ZOOM, cw=ch*0.8;
  return {x:(iw-cw)/2*(1+p.pan.x), y:(ih-ch)/2*(1+p.pan.y), cw, ch, iw, ih};
}

// Pixel adjustments (subject only, before the background is added)
function adjust(d,a){
  const f=2**(a.exposure/100), b=a.brightness*2.55, c=(100+a.contrast)/100, s=(100+a.saturation)/100, w=a.warmth*0.6, e=100/a.gamma;
  const cl=v=>v<0?0:v>255?255:v;
  for (let i=0;i<d.length;i+=4){
    let r=d[i]*f+b, g=d[i+1]*f+b, bl=d[i+2]*f+b;
    r=(r-128)*c+128; g=(g-128)*c+128; bl=(bl-128)*c+128;
    const gr=0.299*r+0.587*g+0.114*bl;
    r=gr+(r-gr)*s; g=gr+(g-gr)*s; bl=gr+(bl-gr)*s;
    r+=w; bl-=w;
    d[i]=255*Math.pow(cl(r)/255,e); d[i+1]=255*Math.pow(cl(g)/255,e); d[i+2]=255*Math.pow(cl(bl)/255,e);
  }
}

// Renders one passport photo at the chosen resolution.
// The black outline sits on the photo's edge, with a white inset inside it.
function renderPhoto(p){
  const dpi=state.dpi, ow=Math.round(PH.w*dpi), oh=Math.round(PH.h*dpi), r=cropRect(p);
  const sub=document.createElement('canvas'); sub.width=ow; sub.height=oh;
  const sg=sub.getContext('2d');
  sg.drawImage(p.img,r.x,r.y,r.cw,r.ch,0,0,ow,oh);
  const id=sg.getImageData(0,0,ow,oh), d=id.data;
  adjust(d,p.adj);
  if (p.mask && p.bg!=='original'){
    const mc=document.createElement('canvas'); mc.width=ow; mc.height=oh;
    const mg=mc.getContext('2d'); mg.drawImage(p.mask,r.x,r.y,r.cw,r.ch,0,0,ow,oh);
    const m=mg.getImageData(0,0,ow,oh).data;
    for (let i=0;i<d.length;i+=4) d[i+3]=m[i];
  }
  sg.putImageData(id,0,0);
  const out=document.createElement('canvas'); out.width=ow; out.height=oh;
  const g=out.getContext('2d');
  const col = p.bg==='custom' ? p.custom : BGS[p.bg];
  if (col){ g.fillStyle=col; g.fillRect(0,0,ow,oh); }
  g.drawImage(sub,0,0);
  if (p.stroke){
    const lw=Math.max(2,Math.round(p.strokeW*dpi/300));
    const pad=lw+Math.round(0.03*dpi);
    g.fillStyle='#FFFFFF';
    g.fillRect(0,0,ow,pad); g.fillRect(0,oh-pad,ow,pad);
    g.fillRect(0,0,pad,oh); g.fillRect(ow-pad,0,pad,oh);
    g.strokeStyle=p.strokeColor; g.lineWidth=lw;
    g.strokeRect(lw/2, lw/2, ow-lw, oh-lw);
  }
  return out;
}

// Sheet layout: photos in a grid with a 0.2 in margin on all sides. Spacing defaults to 0, so photos touch.
function spec(){
  const dpi=state.dpi, L=state.orient==='landscape';
  const W=Math.round(A4.w*dpi), H=Math.round(A4.h*dpi), w=L?H:W, h=L?W:H;
  const gv=parseFloat($('gap').value); const gap=isNaN(gv)?0:clamp(gv,0,1);
  const pw=Math.round(PH.w*dpi), ph=Math.round(PH.h*dpi);
  const sp=Math.round(gap*dpi), m=Math.round(MARGIN*dpi);
  const cols=Math.max(1,Math.floor((w-2*m+sp)/(pw+sp)));
  const rows=Math.max(1,Math.floor((h-2*m+sp)/(ph+sp)));
  return {w,h,pw,ph,sp,m,cols,rows,per:cols*rows,gap,mar:MARGIN};
}
function items(){ const a=[]; state.photos.forEach(p=>{ for(let i=0;i<p.copies;i++) a.push(p); }); return a; }
function pageCount(){ const n=items().length; return n ? Math.ceil(n/spec().per) : 1; }
function paint(c,pg){
  const S=spec(); c.width=S.w; c.height=S.h;
  const g=c.getContext('2d'); g.fillStyle='#FFFFFF'; g.fillRect(0,0,S.w,S.h);
  const list=items();
  for (let i=0;i<S.per;i++){
    const p=list[pg*S.per+i]; if(!p||!p.out) break;
    const x=S.m+(i%S.cols)*(S.pw+S.sp), y=S.m+Math.floor(i/S.cols)*(S.ph+S.sp);
    g.drawImage(p.out,x,y,S.pw,S.ph);
  }
}

// UI updates
function touch(){ const p=cur(); if(p) p.out=renderPhoto(p); updateSel(); }
function refresh(){ state.photos.forEach(p=>{p.out=renderPhoto(p);}); renderList(); updateSel(); }
function updateSel(){
  const p=cur(), ed=$('editor');
  $('empty').style.display = p ? 'none' : 'flex';
  if (p){ ed.width=p.out.width; ed.height=p.out.height; const g=ed.getContext('2d'); g.clearRect(0,0,ed.width,ed.height); g.drawImage(p.out,0,0); }
  syncControls(); drawSheet();
}
function syncControls(){
  const p=cur();
  if (!p){ $('analysis').innerHTML=''; return; }
  ADJ.forEach(([k])=>{ $('r_'+k).value=p.adj[k]; $('o_'+k).textContent=p.adj[k]; });
  $('strokeOn').checked=p.stroke; $('strokeW').value=p.strokeW; $('strokeC').value=p.strokeColor; $('customBg').value=p.custom;
  document.querySelectorAll('.sw').forEach(b=>b.classList.toggle('on', b.dataset.bg===p.bg));
  const a=p.an.a, sg=v=>(v>0?'+':'')+v;
  $('analysis').innerHTML = `<h4>Photo analysis</h4><ul>${p.an.notes.map(x=>`<li>${x}</li>`).join('')}</ul><p>We recommend brightness ${sg(a.brightness)}%, contrast ${sg(a.contrast)}%, saturation ${sg(a.saturation)}%. Adjustments stay moderate so skin tones remain natural.</p>`;
}
function renderList(){
  $('list').innerHTML = state.photos.map((p,i)=>`<li data-act="sel" data-i="${i}" class="${i===state.sel?'on':''}"><img src="${p.img.src}" alt=""><div><strong>${esc(p.name)}</strong><small>${esc(p.status)}</small><label>Copies <input type="number" min="0" max="50" value="${p.copies}" data-copies="${i}"></label><span class="row"><button class="mini" data-act="rep" data-i="${i}">Replace</button><button class="mini" data-act="dup" data-i="${i}">Duplicate</button><button class="mini" data-act="del" data-i="${i}">Remove</button></span></div></li>`).join('') || '<li class="muted">No photos yet.</li>';
}
function drawSheet(){
  const S=spec(), pages=pageCount(), n=items().length;
  state.page=clamp(state.page,0,pages-1);
  paint($('sheet'), state.page);
  $('pageLbl').textContent=`Page ${state.page+1} of ${pages}`;
  $('info').textContent=`A4 ${state.orient}, photo 1.6 × 2.0 in at ${state.dpi} DPI. Margin ${S.mar} in, spacing ${S.gap} in. ${n} photo${n===1?'':'s'} in total, ${S.cols} × ${S.rows} per page, ${pages} page${pages>1?'s':''}.`;
  $('prev').disabled=state.page===0; $('next').disabled=state.page>=pages-1;
}

// My files: saved in this browser's localStorage
function getFiles(){ try { return JSON.parse(localStorage.getItem(FKEY)||'[]'); } catch(e){ return []; } }
function putFiles(list){ try { localStorage.setItem(FKEY, JSON.stringify(list)); return true; } catch(e){ return false; } }
function saveToFiles(list){
  if (!list.length){ $('status').textContent='Add a photo first.'; return; }
  const files=getFiles(), now=new Date().toLocaleString();
  list.forEach(p=>files.unshift({id:Date.now()+'-'+Math.random().toString(36).slice(2,7), name:p.name+' passport', date:now, data:p.out.toDataURL('image/jpeg',0.92)}));
  $('status').textContent = putFiles(files)
    ? `Saved ${list.length} photo${list.length>1?'s':''} to My files.`
    : 'Browser storage is full. Delete some files in My files first.';
}
function renderFiles(){
  const f=getFiles();
  $('fileList').innerHTML = f.length
    ? f.map(x=>`<article class="fcard"><img src="${x.data}" alt=""><strong>${esc(x.name)}</strong><small>${esc(x.date)}</small><div class="row"><button class="mini" data-dl="${x.id}">Download</button><button class="mini" data-del="${x.id}">Delete</button></div></article>`).join('')
    : '<p class="muted">No saved files yet. Save a passport photo from the photo studio.</p>';
}
$('fileList').onclick=e=>{
  const d=e.target.dataset, f=getFiles();
  if (d.dl){ const x=f.find(i=>i.id===d.dl); if(x){ const a=document.createElement('a'); a.href=x.data; a.download=x.name+'.jpg'; a.click(); } }
  if (d.del){ putFiles(f.filter(i=>i.id!==d.del)); renderFiles(); }
};

// Event wiring
$('list').onclick=e=>{
  const b=e.target.closest('[data-act]'); if(!b) return;
  const i=+b.dataset.i, a=b.dataset.act, p=state.photos[i];
  if (a==='rep'){ state.replaceAt=i; $('replaceIn').click(); return; }
  if (a==='sel') state.sel=i;
  else if (a==='del'){ state.photos.splice(i,1); if(state.sel>=state.photos.length) state.sel=state.photos.length-1; }
  else if (a==='dup'){ state.photos.splice(i+1,0,{...p,id:++state.uid,pan:{...p.pan},adj:{...p.adj},out:null}); state.sel=i+1; }
  refresh();
};
$('list').oninput=e=>{ if(e.target.dataset.copies!==undefined){ state.photos[+e.target.dataset.copies].copies=clamp(parseInt(e.target.value)||0,0,50); drawSheet(); } };
$('centerBtn').onclick=()=>{ const p=cur(); if(p){ p.pan={x:0,y:0}; touch(); } };
$('swatches').onclick=e=>{ const p=cur(), k=e.target.dataset.bg; if(p&&k){ p.bg=k; touch(); } };
$('customBg').oninput=e=>{ const p=cur(); if(p){ p.custom=e.target.value; p.bg='custom'; touch(); } };
$('strokeOn').onchange=e=>{ const p=cur(); if(p){ p.stroke=e.target.checked; touch(); } };
$('strokeW').oninput=e=>{ const p=cur(); if(p){ p.strokeW=clamp(+e.target.value||4,2,12); touch(); } };
$('strokeC').oninput=e=>{ const p=cur(); if(p){ p.strokeColor=e.target.value; touch(); } };
$('auto').onclick=()=>{ const p=cur(); if(!p) return; Object.assign(p.adj,p.an.a); touch(); };
$('resetAll').onclick=()=>{ const p=cur(); if(!p) return; p.adj={...DEF}; p.pan={x:0,y:0}; touch(); };
$('adjusts').addEventListener('input',e=>{ const p=cur(); if(p&&e.target.id.startsWith('r_')){ p.adj[e.target.id.slice(2)]=+e.target.value; touch(); } });
$('adjusts').addEventListener('click',e=>{ const p=cur(), k=e.target.dataset.reset; if(p&&k){ p.adj[k]=DEF[k]; touch(); } });

// Drag on the photo to line the face up inside the oval guide
const ed=$('editor'); let drag=null;
ed.onpointerdown=e=>{ if(!cur()) return; drag={x:e.clientX,y:e.clientY}; ed.setPointerCapture(e.pointerId); };
ed.onpointermove=e=>{
  if(!drag) return; const p=cur();
  const dx=e.clientX-drag.x, dy=e.clientY-drag.y; drag={x:e.clientX,y:e.clientY};
  const r=cropRect(p), rw=ed.clientWidth, rh=ed.clientHeight;
  const ax=(r.iw-r.cw)/2, ay=(r.ih-r.ch)/2;
  if (ax>0.5) p.pan.x=clamp(p.pan.x-dx*(r.cw/rw)/ax,-1,1);
  if (ay>0.5) p.pan.y=clamp(p.pan.y-dy*(r.ch/rh)/ay,-1,1);
  touch();
};
ed.onpointerup=ed.onpointercancel=()=>{ drag=null; };

$('orient').onchange=e=>{ state.orient=e.target.value; state.page=0; $('pageSize').textContent=`@page{size:A4 ${state.orient};margin:0}`; drawSheet(); };
$('dpi').onchange=e=>{ state.dpi=+e.target.value; refresh(); };
$('gap').oninput=()=>drawSheet();
$('prev').onclick=()=>{ state.page=Math.max(0,state.page-1); drawSheet(); };
$('next').onclick=()=>{ state.page=Math.min(pageCount()-1,state.page+1); drawSheet(); };
$('savePhoto').onclick=()=>{ const p=cur(); saveToFiles(p?[p]:[]); };
$('saveAll').onclick=()=>saveToFiles(state.photos);

// Exports
async function exportPNG(){
  if(!items().length){ $('status').textContent='Add a photo first.'; return; }
  const c=document.createElement('canvas');
  for (let i=0;i<pageCount();i++){ paint(c,i); save(await toBlob(c,'image/png'),`fardous-a4-page-${i+1}.png`); await sleep(400); }
}
async function exportPDF(){
  if(!items().length){ $('status').textContent='Add a photo first.'; return; }
  const c=document.createElement('canvas'), pages=[];
  for (let i=0;i<pageCount();i++){
    paint(c,i);
    const b=await toBlob(c,'image/jpeg',0.95);
    pages.push({jpg:new Uint8Array(await b.arrayBuffer()), w:c.width, h:c.height});
  }
  save(buildPDF(pages, state.orient==='landscape'), 'fardous-passport-a4.pdf');
}
// Minimal PDF writer: each A4 page holds one full-page JPEG at exact physical size
function buildPDF(pages, land){
  const enc=new TextEncoder(), parts=[], offs=[]; let len=0;
  const put=x=>{ const b=typeof x==='string'?enc.encode(x):x; parts.push(b); len+=b.length; };
  const obj=(id,...body)=>{ offs[id]=len; put(`${id} 0 obj\n`); body.forEach(put); put('\nendobj\n'); };
  const W=land?841.89:595.28, H=land?595.28:841.89, n=pages.length, total=3+3*n;
  put('%PDF-1.4\n');
  obj(1,'<< /Type /Catalog /Pages 2 0 R >>');
  obj(2,`<< /Type /Pages /Count ${n} /Kids [${pages.map((_,i)=>`${3+3*i} 0 R`).join(' ')}] >>`);
  pages.forEach((pg,i)=>{
    const pid=3+3*i, cid=4+3*i, iid=5+3*i, cs=`q ${W} 0 0 ${H} 0 0 cm /Im0 Do Q`;
    obj(pid,`<< /Type /Page /Parent 2 0 R /MediaBox [0 0 ${W} ${H}] /Resources << /XObject << /Im0 ${iid} 0 R >> >> /Contents ${cid} 0 R >>`);
    obj(cid,`<< /Length ${cs.length} >>\nstream\n${cs}\nendstream`);
    obj(iid,`<< /Type /XObject /Subtype /Image /Width ${pg.w} /Height ${pg.h} /ColorSpace /DeviceRGB /BitsPerComponent 8 /Filter /DCTDecode /Length ${pg.jpg.length} >>\nstream\n`, pg.jpg, '\nendstream');
  });
  const xref=len; let x=`xref\n0 ${total+1}\n0000000000 65535 f \n`;
  for (let i=1;i<=total;i++) x+=String(offs[i]).padStart(10,'0')+' 00000 n \n';
  put(x);
  put(`trailer\n<< /Size ${total+1} /Root 1 0 R >>\nstartxref\n${xref}\n%%EOF`);
  return new Blob(parts,{type:'application/pdf'});
}
$('dlPng').onclick=exportPNG;
$('dlPdf').onclick=exportPDF;
$('dlPhotos').onclick=async()=>{ for (const p of state.photos){ save(await toBlob(p.out,'image/png'),`${p.name}-passport.png`); await sleep(350); } };
$('printBtn').onclick=()=>{
  if(!items().length){ $('status').textContent='Add a photo first.'; return; }
  const c=document.createElement('canvas'); paint(c,state.page);
  $('printImg').src=c.toDataURL('image/png');
  setTimeout(()=>window.print(),250);
};

// Start
renderTiles();
buildAdjusts();
refresh();
route();
</script>
</body>
</html>
