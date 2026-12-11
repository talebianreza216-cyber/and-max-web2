[AND_MAX_Pink_Browser_1_1.html](https://github.com/user-attachments/files/36227209/AND_MAX_Pink_Browser_1_1.html)

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#1b0714">
<title>AND MAX OS</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Tahoma,Arial,sans-serif;
 background:#10050d;
 color:white;
 overflow:hidden;
 user-select:none;
}
button{font-family:inherit;color:white;border:0;cursor:pointer}
#boot{
 position:fixed;inset:0;z-index:100;
 background:radial-gradient(circle,#5a1740,#160711 70%);
 display:flex;align-items:center;justify-content:center;
 flex-direction:column;
 perspective:700px;
 transition:opacity .8s;
}
.logo3d{
 font-size:48px;font-weight:900;letter-spacing:3px;
 color:#fff;
 text-shadow:0 0 12px #ff4fa3,0 0 35px #ff238d;
 animation:logo 2s infinite alternate;
 transform-style:preserve-3d;
}
@keyframes logo{
 from{transform:rotateY(-18deg) rotateX(10deg) scale(.9)}
 to{transform:rotateY(18deg) rotateX(-10deg) scale(1.08)}
}
.bootline{
 width:180px;height:4px;background:#4a1835;
 margin-top:35px;border-radius:20px;overflow:hidden
}
.bootline span{
 display:block;width:0;height:100%;
 background:#ff75b8;animation:load 3s forwards;
 box-shadow:0 0 15px #ff4fa3
}
@keyframes load{to{width:100%}}
#boot small{color:#ffc1df;margin-top:18px}
#home{
 position:relative;height:100dvh;width:100%;
 background:
 radial-gradient(ellipse at 50% 30%,#6b1d4b 0%,transparent 55%),
 linear-gradient(150deg,#2b0d20,#10050d 75%);
 overflow:hidden;
}
#home:before{
 content:"";position:absolute;width:270px;height:270px;
 border:1px solid #ff6eae33;border-radius:50%;
 top:20%;left:-100px;box-shadow:0 0 80px #ff4fa318;
}
.status{
 height:38px;padding:12px 20px 0;
 display:flex;justify-content:space-between;
 font-size:12px;color:#ffe0ef;position:relative;z-index:2
}
.header{
 padding:28px 25px 10px;
 display:flex;justify-content:space-between;align-items:center;
 position:relative;z-index:2
}
.brand{font-size:23px;font-weight:900;letter-spacing:1px}
.brand span{color:#2daaff}
.subtitle{font-size:10px;color:#e6a7c7;margin-top:5px}
.circle-btn{
 width:42px;height:42px;border-radius:15px;
 background:#54203f99;border:1px solid #ff75b855;
 font-size:19px;
}
.clock{
 text-align:center;margin-top:35px;position:relative;z-index:1
}
.time{
 font-size:65px;font-weight:200;letter-spacing:2px;
 text-shadow:0 0 30px #ff4fa366
}
.date{font-size:13px;color:#f3c5dc;margin-top:8px}
.welcome{
 margin:27px 22px 15px;padding:17px;
 border:1px solid #ff75b855;border-radius:22px;
 background:linear-gradient(130deg,#7a285688,#351026aa);
 box-shadow:0 10px 35px #0005;
 position:relative;z-index:2
}
.welcome strong{font-size:15px}
.welcome p{font-size:11px;color:#f7c5dc;margin-bottom:0}
.section{
 display:flex;justify-content:space-between;
 margin:22px 25px 12px;font-size:13px;
 position:relative;z-index:2
}
.section span{color:#ff9bc9;font-size:11px}
.apps{
 display:grid;grid-template-columns:repeat(4,1fr);
 gap:20px 5px;padding:5px 15px;
 position:relative;z-index:2
}
.app{
 display:flex;flex-direction:column;align-items:center;
 gap:8px;background:none;font-size:11px;
}
.appicon{
 width:54px;height:54px;border-radius:18px;
 display:flex;align-items:center;justify-content:center;
 font-size:25px;
 background:linear-gradient(145deg,#8c3266,#351026);
 border:1px solid #ff91c655;
 box-shadow:0 8px 20px #0006, inset 0 1px #ffffff22;
 transition:.2s
}
.app:active .appicon{transform:scale(.88)}
.dock{
 position:absolute;bottom:30px;left:15px;right:15px;
 padding:13px 10px;
 display:flex;justify-content:space-around;
 border-radius:24px;
 background:#16335a99;
 border:1px solid #ff91c655;
 backdrop-filter:blur(20px);
 z-index:3
}
.dock button{background:none;font-size:24px}
.navbar{
 position:absolute;bottom:8px;left:40%;width:20%;
 height:4px;background:#ffe0ef;border-radius:10px;
 z-index:4
}
.panel{
 position:fixed;inset:0;z-index:20;
 background:#050d1c;
 padding:45px 20px 20px;
 display:none;overflow-y:auto
}
.panel.active{display:block;animation:appear .25s}
@keyframes appear{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:none}}
.back{
 background:#682449;padding:12px 18px;
 border-radius:12px;margin-bottom:25px
}
.panel h2{font-size:22px}
.panel p{color:#e9b5cf;font-size:12px}
.card{
 background:linear-gradient(135deg,#4b1a36,#260d1c);
 border:1px solid #9b3b70;
 border-radius:18px;padding:17px;margin:12px 0
}
.setting{
 display:flex;justify-content:space-between;
 align-items:center;padding:15px 0;
 border-bottom:1px solid #ffffff12;font-size:13px
}
.switch{
 background:#70415a;width:43px;height:24px;
 border-radius:20px;padding:3px;text-align:right
}
.switch.on{background:#ec3d91;text-align:left}
.switch i{
 display:inline-block;width:18px;height:18px;
 border-radius:50%;background:white
}
.bigbtn{
 background:linear-gradient(120deg,#ec3d91,#194e9c);
 padding:14px;border-radius:13px;width:100%;
 margin-top:12px
}
.search{
 width:100%;padding:14px;border-radius:14px;
 border:1px solid #a34a78;background:#2b1222;color:white;
 margin:10px 0 20px;font-size:14px
}
.calc{
 display:grid;grid-template-columns:repeat(4,1fr);gap:10px;
 margin-top:20px
}
.calc button{
 padding:17px 5px;border-radius:14px;
 background:#652448;font-size:19px
}
#result{
 background:#321329;padding:20px;
 border-radius:15px;text-align:left;font-size:28px;
 min-height:70px;overflow:hidden
}
.quickgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.quick{
 padding:22px 10px;border-radius:18px;
 background:#70264f;border:1px solid #ad4c7e;
 text-align:center;font-size:13px
}
.quick.active{background:#e83b91}
.info{font-size:12px;color:#9bb9dc;line-height:2}
</style>
</head>

<body>

<div id="boot">
 <div class="logo3d">AND MAX</div>
 <div style="font-size:12px;color:#ff9bc9;margin-top:12px">
  A NEW DIGITAL WORLD
 </div>
 <div class="bootline"><span></span></div>
 <small>در حال راه‌اندازی...</small>
</div>

<div id="home">
 <div class="status">
  <span>AND MAX OS</span>
  <span id="battery">🔋 100%　● 4G</span>
 </div>

 <div class="header">
  <div>
   <div class="brand">AND <span>MAX</span></div>
   <div class="subtitle">YOUR WORLD · YOUR SYSTEM</div>
  </div>
  <button class="circle-btn" onclick="openPanel('quick')">☷</button>
 </div>

 <div class="clock">
  <div class="time" id="time">00:00</div>
  <div class="date" id="date"></div>
 </div>

 <div class="welcome">
  <strong>خوش آمدی به AND MAX 👋</strong>
  <p>نسخه 1.1 Pink | آینده از اینجا شروع می‌شود.</p>
 </div>

 <div class="section">
  <b>برنامه‌های من</b>
  <span onclick="openPanel('drawer')">همه برنامه‌ها ←</span>
 </div>

 <div class="apps">
  <button class="app" onclick="openPanel('calculator')">
   <div class="appicon">🧮</div>ماشین‌حساب
  </button>
  <button class="app" onclick="openPanel('settings')">
   <div class="appicon">⚙️</div>تنظیمات
  </button>
  <button class="app" onclick="openPanel('files')">
   <div class="appicon">📁</div>فایل‌ها
  </button>
  <button class="app" onclick="openPanel('about')">
   <div class="appicon">💠</div>درباره ما
  </button>
 </div>

 <div class="dock">
  <button onclick="openPanel('drawer')">▦</button>
  <button onclick="openPanel('quick')">◉</button>
  <button onclick="openPanel('settings')">⚙️</button>
  <button onclick="openPanel('about')">💎</button>
 </div>
 <div class="navbar"></div>
</div>

<!-- APP DRAWER -->
<div class="panel" id="drawer">
 <button class="back" onclick="closePanels()">← بازگشت</button>
 <h2>همه برنامه‌ها</h2>
 <input class="search" placeholder="جستجوی برنامه..." oninput="filterApps(this.value)">
 <div class="apps" id="allapps">
  <button class="app" onclick="openPanel('calculator')"><div class="appicon">🧮</div>ماشین‌حساب</button>
  <button class="app" onclick="openPanel('settings')"><div class="appicon">⚙️</div>تنظیمات</button>
  <button class="app" onclick="openPanel('files')"><div class="appicon">📁</div>فایل‌ها</button>
  <button class="app" onclick="openPanel('about')"><div class="appicon">💠</div>درباره ما</button>
  <button class="app" onclick="openPanel('quick')"><div class="appicon">☷</div>پنل سریع</button>
 </div>
</div>

<!-- SETTINGS -->
<div class="panel" id="settings">
 <button class="back" onclick="closePanels()">← بازگشت</button>
 <h2>⚙️ تنظیمات</h2>
 <p>شخصی‌سازی سیستم‌عامل AND MAX</p>
 <div class="card">
  <div class="setting"><span>تم تاریک</span><button class="switch on" onclick="toggle(this,'dark')"><i></i></button></div>
  <div class="setting"><span>افکت‌های بصری</span><button class="switch on" onclick="toggle(this)"><i></i></button></div>
  <div class="setting"><span>صدای سیستم</span><button class="switch" onclick="toggle(this)"><i></i></button></div>
  <div class="setting"><span>حالت ذخیره انرژی</span><button class="switch" onclick="toggle(this)"><i></i></button></div>
 </div>
 <div class="card">
  <b>روشنایی ظاهری</b>
  <input type="range" min="50" max="120" value="100" style="width:100%;margin-top:15px" oninput="document.getElementById('home').style.filter='brightness('+this.value+'%)'">
 </div>
 <div class="card">
  <b>اطلاعات دستگاه</b>
  <p>نام: AND MAX</p>
  <p>نسخه: 1.1 Pink Prototype</p>
  <p>رنگ: آبی و مشکی</p>
 </div>
</div>

<!-- QUICK SETTINGS -->
<div class="panel" id="quick">
 <button class="back" onclick="closePanels()">← بازگشت</button>
 <h2>پنل کنترل سریع</h2>
 <p>تنظیمات سریع دستگاه</p>
 <div class="quickgrid">
  <button class="quick active" onclick="this.classList.toggle('active')">📶<br>شبکه</button>
  <button class="quick active" onclick="this.classList.toggle('active')">📡<br>اینترنت</button>
  <button class="quick" onclick="this.classList.toggle('active')">🔵<br>بلوتوث</button>
  <button class="quick" onclick="this.classList.toggle('active')">✈️<br>حالت پرواز</button>
  <button class="quick" onclick="this.classList.toggle('active')">🌙<br>حالت شب</button>
  <button class="quick" onclick="this.classList.toggle('active')">🔋<br>ذخیره باتری</button>
 </div>
 <div class="card">
  <b>روشنایی</b>
  <input type="range" min="50" max="120" value="100" style="width:100%" oninput="document.getElementById('home').style.filter='brightness('+this.value+'%)'">
 </div>
 <p class="info">این کلیدها در نسخه فعلی نمایشی هستند و سخت‌افزار واقعی گوشی را کنترل نمی‌کنند.</p>
</div>

<!-- CALCULATOR -->
<div class="panel" id="calculator">
 <button class="back" onclick="closePanels()">← بازگشت</button>
 <h2>🧮 ماشین‌حساب</h2>
 <div id="result">0</div>
 <div class="calc">
  <button onclick="calcClear()">C</button>
  <button onclick="calcAdd('(')">(</button>
  <button onclick="calcAdd(')')">)</button>
  <button onclick="calcAdd('/')">÷</button>
  <button onclick="calcAdd('7')">7</button>
  <button onclick="calcAdd('8')">8</button>
  <button onclick="calcAdd('9')">9</button>
  <button onclick="calcAdd('*')">×</button>
  <button onclick="calcAdd('4')">4</button>
  <button onclick="calcAdd('5')">5</button>
  <button onclick="calcAdd('6')">6</button>
  <button onclick="calcAdd('-')">−</button>
  <button onclick="calcAdd('1')">1</button>
  <button onclick="calcAdd('2')">2</button>
  <button onclick="calcAdd('3')">3</button>
  <button onclick="calcAdd('+')">+</button>
  <button onclick="calcAdd('0')">0</button>
  <button onclick="calcAdd('.')">.</button>
  <button onclick="calcBack()">⌫</button>
  <button onclick="calcResult()">=</button>
 </div>
</div>

<!-- FILES -->
<div class="panel" id="files">
 <button class="back" onclick="closePanels()">← بازگشت</button>
 <h2>📁 مدیریت فایل‌ها</h2>
 <div class="card">
  <p>فایل‌های گوشی در این نسخه هنوز به سیستم فایل واقعی دسترسی ندارند.</p>
  <button class="bigbtn" onclick="document.getElementById('fileinput').click()">انتخاب فایل از گوشی</button>
  <input id="fileinput" type="file" multiple hidden onchange="showFiles(this)">
  <div id="filelist" class="info"></div>
 </div>
</div>

<!-- BROWSER -->
<div class="panel" id="browser">
 <button class="back" onclick="closePanels()">← بازگشت</button>
 <h2>🌐 مرورگر AND MAX</h2>
 <p>آدرس سایت را وارد کن و بازش کن.</p>
 <div class="card">
  <input id="browserUrl" class="search" type="url" placeholder="مثلاً https://example.com" dir="ltr">
  <button class="bigbtn" onclick="browseSite()">باز کردن سایت</button>
  <button class="bigbtn" style="background:linear-gradient(120deg,#a82d70,#6b1d4b)" onclick="openSiteNewTab()">باز کردن در زبانه جدید</button>
  <p class="info">بعضی سایت‌ها اجازه نمایش داخل مرورگرهای داخلی را نمی‌دهند؛ در این حالت از دکمه «زبانه جدید» استفاده کن.</p>
 </div>
 <iframe id="browserFrame" title="مرورگر AND MAX" style="width:100%;height:48vh;border:1px solid #a34a78;border-radius:16px;background:white"></iframe>
</div>

<!-- ABOUT -->
<div class="panel" id="about">
 <button class="back" onclick="closePanels()">← بازگشت</button>
 <div style="text-align:center;padding:35px 0">
  <div class="logo3d" style="font-size:38px">AND MAX</div>
  <h2>سیستم‌عامل آینده</h2>
  <p>نسخه آزمایشی 1.0</p>
 </div>
 <div class="card">
  <b>درباره پروژه</b>
  <p class="info">
   AND MAX یک پروژه مستقل برای طراحی و توسعه یک سیستم‌عامل جدید است.
   این نسخه اولین نمونه رابط کاربری آن است.
  </p>
 </div>
 <div class="card">
  <b>سازنده</b>
  <p>محمدرضا ❤️</p>
 </div>
</div>

<script>
const $=id=>document.getElementById(id);

function updateClock(){
 const now=new Date();
 $('time').textContent=now.toLocaleTimeString('fa-IR',{
  hour:'2-digit',minute:'2-digit'
 });
 $('date').textContent=now.toLocaleDateString('fa-IR',{
  weekday:'long',year:'numeric',month:'long',day:'numeric'
 });
}
updateClock();
setInterval(updateClock,1000);

setTimeout(()=>{
 $('boot').style.opacity='0';
 setTimeout(()=>$('boot').style.display='none',850);
},3300);

function openPanel(id){
 document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
 $(id).classList.add('active');
}
function closePanels(){
 document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
}
function toggle(el){
 el.classList.toggle('on');
}
function filterApps(q){
 document.querySelectorAll('#allapps .app').forEach(app=>{
  app.style.display=app.textContent.includes(q)?'flex':'none';
 });
}

let expression='';
function calcAdd(v){
 if(expression.length>35)return;
 expression+=v;
 $('result').textContent=expression;
}
function calcClear(){
 expression='';
 $('result').textContent='0';
}
function calcBack(){
 expression=expression.slice(0,-1);
 $('result').textContent=expression||'0';
}
function calcResult(){
 try{
  if(!/^[0-9+\-*/(). ]+$/.test(expression))throw Error();
  const result=Function('"use strict";return ('+expression+')')();
  if(!Number.isFinite(result))throw Error();
  expression=String(Number(result.toFixed(8)));
  $('result').textContent=expression;
 }catch(e){
  $('result').textContent='خطا';
  expression='';
 }
}
function showFiles(input){
 $('filelist').innerHTML='';
 Array.from(input.files).forEach(f=>{
  const p=document.createElement('p');
  p.textContent='📄 '+f.name+' ('+Math.round(f.size/1024)+' KB)';
  $('filelist').appendChild(p);
 });
}

function normalizedBrowserUrl(){
 let value=$('browserUrl').value.trim();
 if(!value)return '';
 if(!/^https?:\\/\\//i.test(value)) value='https://'+value;
 try{
  const parsed=new URL(value);
  if(!['http:','https:'].includes(parsed.protocol)) return '';
  return parsed.href;
 }catch(e){return '';}
}
function browseSite(){
 const url=normalizedBrowserUrl();
 if(!url){alert('لطفاً یک آدرس معتبر وارد کن.');return;}
 $('browserFrame').src=url;
}
function openSiteNewTab(){
 const url=normalizedBrowserUrl();
 if(!url){alert('لطفاً یک آدرس معتبر وارد کن.');return;}
 window.open(url,'_blank','noopener');
}

document.addEventListener('keydown',e=>{
 if(e.key==='Escape')closePanels();
});
</script>

</body>
</html>
