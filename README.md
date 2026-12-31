[Gym Tracker.html](https://github.com/user-attachments/files/37041265/Gym.Tracker.html)
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Gym Tracker</title>
<style>
:root{--bg:#f6f5f2;--card:#fff;--tx:#1d1d1b;--mut:#77756e;--ac:#e4572e;--bd:#e3e1da;--ok:#2e9e5b;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#141413;--card:#1f1f1d;--tx:#f0eee8;--mut:#9a978e;--bd:#33322e;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#141413;--card:#1f1f1d;--tx:#f0eee8;--mut:#9a978e;--bd:#33322e;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.4 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
main{max-width:640px;margin:0 auto;padding:16px 14px 80px}
h1{font-size:22px;margin:4px 0 12px}
nav{display:flex;gap:6px;margin-bottom:14px}
nav button,.chip{flex:1;padding:10px 4px;border:1px solid var(--bd);background:var(--card);color:var(--tx);border-radius:10px;font:inherit;font-size:13px;cursor:pointer}
nav button.on,.chip.on{background:var(--ac);border-color:var(--ac);color:#fff}
.days{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px}
.chip{flex:1 1 40%}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:12px;margin-bottom:10px}
.card h3{margin:0 0 2px;font-size:16px}
.hint{color:var(--mut);font-size:13px;margin-bottom:8px}
.row{display:grid;grid-template-columns:28px 1fr 1fr;gap:8px;align-items:center;margin-bottom:6px}
.row span{color:var(--mut);font-size:13px}
input,select,textarea{width:100%;padding:9px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);border-radius:8px;font:inherit}
textarea{min-height:110px}
.btn{display:block;width:100%;padding:13px;border:0;border-radius:12px;background:var(--ac);color:#fff;font:inherit;font-weight:600;cursor:pointer;margin-top:8px}
.btn.sec{background:var(--card);color:var(--tx);border:1px solid var(--bd)}
.del{background:none;border:0;color:var(--mut);cursor:pointer;font-size:13px}
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--ok);color:#fff;padding:10px 18px;border-radius:20px;font-size:14px}
.pr{color:var(--ok);font-weight:600}
svg{width:100%;height:auto;display:block}
.stats{display:flex;gap:8px;margin-top:10px}.stats div{flex:1;text-align:center;border:1px solid var(--bd);border-radius:10px;padding:8px}
.stats b{display:block;font-size:18px}
.stats small{color:var(--mut)}
</style>
</head>
<body>
<main>
<h1>🏋️ Gym Tracker</h1>
<nav id="nav"></nav>
<div id="view"></div>
<div style="text-align:center;margin-top:24px;font-size:12px;color:var(--mut)">Phiên bản 6</div>
</main>
<script>
(function(){
var KEY='gymtrk_v1';
var DEF={days:[
{name:'Ngày 1',ex:['Barbell squat','Chest press','Lat pulldown','Plank']},
{name:'Ngày 2',ex:['Romanian deadlift','Incline press','Barbell row','Shoulder press máy']},
{name:'Ngày 3',ex:['Leg press','Seated cable row','Lateral raise máy','Triceps pushdown']},
{name:'Ngày 4',ex:['Leg curl','Chest press','Barbell row','Biceps curl cáp']}
],logs:[],bw:{}};
var S=load(),tab='log',day=0,sel='',toastT,curDate='';
function load(){try{var s=JSON.parse(localStorage.getItem(KEY));if(s&&s.days&&s.logs){s.bw=s.bw||{};return s}}catch(e){}return JSON.parse(JSON.stringify(DEF))}
function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}}
function esc(t){var d=document.createElement('div');d.textContent=t;return d.innerHTML}
function today(){var d=new Date();return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')}
function last(ex,d,n){for(var i=S.logs.length-1;i>=0;i--){if(S.logs[i].date===d&&S.logs[i].day===n)continue;var s=S.logs[i].sets[ex];if(s&&s.length)return s}return null}
function findLog(d,n){for(var i=0;i<S.logs.length;i++){if(S.logs[i].date===d&&S.logs[i].day===n)return S.logs[i]}return null}
function fmt(sets){return sets.map(function(x){return x.w+'×'+x.r}).join(', ')}
function toast(m){var t=document.createElement('div');t.className='toast';t.textContent=m;document.body.appendChild(t);clearTimeout(toastT);toastT=setTimeout(function(){t.remove()},1800)}
var TABS=[['log','Tập'],['prog','Tiến trình'],['cal','Lịch'],['hist','Lịch sử'],['set','Cài đặt']];
function nav(){var n=document.getElementById('nav');n.innerHTML='';TABS.forEach(function(t){var b=document.createElement('button');b.textContent=t[1];if(t[0]===tab)b.className='on';b.onclick=function(){tab=t[0];render()};n.appendChild(b)})}
function render(){nav();var v=document.getElementById('view');v.innerHTML='';({log:vLog,prog:vProg,cal:vCal,hist:vHist,set:vSet})[tab](v)}

var Q=[['Kỷ luật là cây cầu nối giữa mục tiêu và thành quả.','Jim Rohn'],['Tôi ghét từng phút tập luyện, nhưng tôi tự nhủ: đừng bỏ cuộc. Chịu khổ bây giờ để sống phần đời còn lại như một nhà vô địch.','Muhammad Ali'],['Ba bốn rep cuối cùng mới là thứ làm cơ bắp phát triển.','Arnold Schwarzenegger'],['Tôi đã trượt hơn 9.000 cú ném trong sự nghiệp. Tôi thất bại hết lần này đến lần khác, và đó là lý do tôi thành công.','Michael Jordan'],['Thiên tài là 1% cảm hứng và 99% mồ hôi.','Thomas Edison'],['Tôi không sợ người luyện 10.000 loại cú đá một lần, tôi sợ người luyện một cú đá 10.000 lần.','Bruce Lee'],['Đi chậm cũng không sao, miễn là đừng dừng lại.','Khổng Tử'],['Không gì trên đời thay thế được sự kiên trì.','Calvin Coolidge'],['Hành trình ngàn dặm bắt đầu từ một bước chân.','Lão Tử'],['Chỉ những người có kỷ luật mới thực sự tự do.','Eliud Kipchoge'],['Tài năng mà không chăm chỉ thì chẳng là gì.','Cristiano Ronaldo'],['Nhà vô địch không được định nghĩa bằng chiến thắng, mà bằng cách họ đứng dậy sau khi vấp ngã.','Serena Williams']];
function quote(){var d=today(),h=0;for(var i=0;i<d.length;i++)h=(h*31+d.charCodeAt(i))%1000003;return Q[h%Q.length]}
var MSG=['Quá đỉnh! Buổi tập hôm nay hoàn thành 💪','Kỷ luật thắng động lực. Làm tốt lắm!','Lại thêm một ngày không bỏ cuộc. Tự hào về mày!','Xong buổi tập! Cơ bắp đang cảm ơn mày đấy 🔥'];
function maxW(s){return Math.max.apply(null,s.map(function(x){return x.w}))}
function newPRs(d,n){var cur=findLog(d,n),out=[];if(!cur)return out;Object.keys(cur.sets).forEach(function(k){var m=maxW(cur.sets[k]),pm=-1;S.logs.forEach(function(l){if(l!==cur&&l.sets[k])pm=Math.max(pm,maxW(l.sets[k]))});if(pm>=0&&m>pm)out.push(k+' '+m+'kg')});return out}
function boom(ms){var c=document.createElement('canvas');c.style.cssText='position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:50';c.width=innerWidth;c.height=innerHeight;document.body.appendChild(c);var x=c.getContext('2d'),P=[],t0=Date.now(),lb=0,cols=['#ff595e','#ffca3a','#8ac926','#1982c4','#c77dff','#ff9f1c'];function burst(){var cx=c.width*(.15+Math.random()*.7),cy=c.height*(.12+Math.random()*.4),col=cols[Math.random()*cols.length|0];for(var i=0;i<60;i++){var a=Math.random()*6.283,s=2+Math.random()*5;P.push({x:cx,y:cy,vx:Math.cos(a)*s,vy:Math.sin(a)*s,l:1,c:col})}}(function f(){var n=Date.now()-t0;if(n<ms&&n-lb>350){burst();lb=n}x.clearRect(0,0,c.width,c.height);P=P.filter(function(p){return p.l>0});P.forEach(function(p){p.x+=p.vx;p.y+=p.vy;p.vy+=.06;p.vx*=.985;p.l-=.012;x.globalAlpha=Math.max(p.l,0);x.fillStyle=p.c;x.beginPath();x.arc(p.x,p.y,2.5,0,6.283);x.fill()});if(n<ms||P.length)requestAnimationFrame(f);else c.remove()})()}
function celebrate(pr,fin){boom(fin?3200:1800);var d=document.createElement('div');d.style.cssText='position:fixed;left:50%;top:40%;transform:translate(-50%,-50%);z-index:60;background:var(--card);color:var(--tx);border:2px solid var(--ac);border-radius:18px;padding:22px 20px;max-width:86%;text-align:center;font-size:18px;font-weight:600;box-shadow:0 8px 40px rgba(0,0,0,.35)';d.innerHTML='🎉<br>'+esc(fin?MSG[Math.random()*MSG.length|0]:'Phá kỷ lục mới rồi, đỉnh quá!')+(pr.length?'<div class="pr" style="margin-top:8px;font-size:15px">🏆 PR mới: '+esc(pr.join(', '))+'</div>':'');d.onclick=function(){d.remove()};document.body.appendChild(d);setTimeout(function(){d.remove()},4200)}
var cm=[new Date().getFullYear(),new Date().getMonth()];
function vCal(v){var y=cm[0],m=cm[1],first=(new Date(y,m,1).getDay()+6)%7,dim=new Date(y,m+1,0).getDate(),done={},pad=function(n){return String(n).padStart(2,'0')};S.logs.forEach(function(l){if(l.date.slice(0,7)===y+'-'+pad(m+1))done[+l.date.slice(8)]=1});var h='<div class="card"><div style="display:flex;justify-content:space-between;align-items:center"><button class="del" id="pm" style="font-size:24px">‹</button><b>Tháng '+(m+1)+'/'+y+'</b><button class="del" id="nm" style="font-size:24px">›</button></div><div class="stats"><div><b class="pr">'+Object.keys(done).length+'</b><small>ngày đã tập trong tháng</small></div></div><div style="display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin-top:12px;text-align:center;font-size:13px">';['T2','T3','T4','T5','T6','T7','CN'].forEach(function(t){h+='<span class="hint" style="margin:0">'+t+'</span>'});for(var i=0;i<first;i++)h+='<span></span>';for(var d=1;d<=dim;d++){var on=done[d],td=(y+'-'+pad(m+1)+'-'+pad(d))===today();h+='<span style="aspect-ratio:1;display:flex;align-items:center;justify-content:center;border-radius:50%;'+(on?'background:var(--ac);color:#fff;font-weight:600':'border:1px solid '+(td?'var(--ac)':'var(--bd)'))+'">'+d+'</span>'}h+='</div></div>';v.innerHTML=h;document.getElementById('pm').onclick=function(){cm=m?[y,m-1]:[y-1,11];render()};document.getElementById('nm').onclick=function(){cm=m<11?[y,m+1]:[y+1,0];render()}}
function vLog(v){
 var q=quote(),h='<div class="card" style="font-size:14px"><i>“'+esc(q[0])+'”</i><div class="hint" style="margin:4px 0 0">— '+esc(q[1])+'</div></div><div class="days">';
 S.days.forEach(function(d,i){h+='<button class="chip'+(i===day?' on':'')+'" data-d="'+i+'">'+esc(d.name)+'</button>'});
 h+='</div><input type="date" id="dt" value="'+(curDate||today())+'" style="margin-bottom:10px">';
 h+='<div class="card"><h3>⚖️ Cân nặng hôm nay (kg)</h3><input type="number" inputmode="decimal" step="0.1" min="0" id="bw" placeholder="0" value="'+(S.bw[curDate||today()]||'')+'"></div>';
 S.days[day].ex.forEach(function(ex,ei){
  var cd=curDate||today(),dn0=S.days[day].name,cur=findLog(cd,dn0),c=cur&&cur.sets[ex],l=last(ex,cd,dn0);
  h+='<div class="card"><h3>'+esc(ex)+'</h3><div class="hint">'+(l?'Lần trước: '+esc(fmt(l)):'Chưa có dữ liệu')+'</div>';
  for(var s=0;s<3;s++){
   var p=l&&l[s]?l[s]:{w:'',r:''};
   h+='<div class="row"><span>S'+(s+1)+'</span><input type="number" inputmode="decimal" step="0.5" min="0" placeholder="0" value="'+(c&&c[s]?c[s].w:'')+'" data-e="'+ei+'" data-s="'+s+'" data-k="w"><input type="number" inputmode="numeric" min="0" placeholder="0" value="'+(c&&c[s]?c[s].r:'')+'" data-e="'+ei+'" data-s="'+s+'" data-k="r"></div>';
  }
  h+='</div>';
 });
 h+='<button class="btn" id="sv">Lưu buổi tập</button><button class="btn" id="fin" style="display:none;background:var(--ok)">🏁 Kết thúc ngày tập</button>';
 v.innerHTML=h;
 v.querySelectorAll('.chip').forEach(function(b){b.onclick=function(){day=+b.dataset.d;render()}});
 document.getElementById('dt').onchange=function(e){curDate=e.target.value;render()};
 document.getElementById('bw').onchange=function(e){var k=curDate||today(),n=parseFloat(e.target.value);if(n>0){S.bw[k]=n}else{delete S.bw[k]}save();toast('Đã lưu cân nặng ✓')};
 function doSave(fin){
  var sets={},any=false;
  S.days[day].ex.forEach(function(ex,ei){
   var arr=[];
   for(var s=0;s<3;s++){
    var w=v.querySelector('[data-e="'+ei+'"][data-s="'+s+'"][data-k="w"]').value;
    var r=v.querySelector('[data-e="'+ei+'"][data-s="'+s+'"][data-k="r"]').value;
    if(w!==''&&r!=='')arr.push({w:+w,r:+r});
   }
   if(arr.length){sets[ex]=arr;any=true}
  });
  if(!any){toast('Nhập ít nhất 1 set nhé');return}
  var dd=document.getElementById('dt').value||today(),dn=S.days[day].name;S.logs=S.logs.filter(function(x){return !(x.date===dd&&x.day===dn)});S.logs.push({date:dd,day:dn,sets:sets});
  S.logs.sort(function(a,b){return a.date<b.date?-1:a.date>b.date?1:0});
  save();var pr=newPRs(dd,dn);render();
  if(fin||pr.length)celebrate(pr,fin);else toast('Đã lưu ✓');
 }
 document.getElementById('sv').onclick=function(){doSave(false)};
 document.getElementById('fin').onclick=function(){doSave(true)};
 function chk(){var all=v.querySelectorAll('[data-e]'),ok=all.length>0;all.forEach(function(i){if(i.value==='')ok=false});document.getElementById('fin').style.display=ok?'block':'none'}
 v.querySelectorAll('[data-e]').forEach(function(i){i.addEventListener('input',chk)});chk();
}

function allEx(){var m={};S.logs.forEach(function(l){Object.keys(l.sets).forEach(function(k){m[k]=1})});return Object.keys(m)}
function vProg(v){
 var ex=allEx();if(Object.keys(S.bw).length)ex.push('__bw');
 if(!ex.length){v.innerHTML='<div class="card hint">Chưa có buổi tập nào. Lưu vài buổi rồi quay lại xem biểu đồ.</div>';return}
 if(ex.indexOf(sel)<0)sel=ex[0];
 var h='<select id="ex" style="margin-bottom:10px">'+ex.map(function(e){return '<option value="'+esc(e)+'"'+(e===sel?' selected':'')+'>'+(e==='__bw'?'⚖️ Cân nặng cơ thể':esc(e))+'</option>'}).join('')+'</select>';
 var pts=[];
 if(sel==='__bw'){Object.keys(S.bw).sort().forEach(function(k){pts.push({d:k,w:S.bw[k]})})}else S.logs.forEach(function(l){var s=l.sets[sel];if(s){var mw=Math.max.apply(null,s.map(function(x){return x.w}));var vol=s.reduce(function(a,x){return a+x.w*x.r},0);pts.push({d:l.date,w:mw,vol:vol})}});
 var pr=Math.max.apply(null,pts.map(function(p){return p.w}));
 var first=pts[0].w,lastw=pts[pts.length-1].w;
 h+='<div class="card"><h3>'+(sel==='__bw'?'Cân nặng cơ thể (kg)':'Mức tạ nặng nhất mỗi buổi (kg)')+'</h3>'+chart(pts)+'<div class="stats"><div><b class="pr">'+pr+'</b><small>PR (kg)</small></div><div><b>'+(lastw-first>=0?'+':'')+(lastw-first)+'</b><small>so với buổi đầu</small></div><div><b>'+pts.length+'</b><small>buổi tập</small></div></div></div>';
 v.innerHTML=h;
 document.getElementById('ex').onchange=function(e){sel=e.target.value;render()};
}
function chart(pts){
 var W=600,H=220,P=34,mx=Math.max.apply(null,pts.map(function(p){return p.w})),mn=Math.min.apply(null,pts.map(function(p){return p.w}));
 if(mx===mn){mx+=5;mn=Math.max(0,mn-5)}
 var n=pts.length;
 function X(i){return n===1?W/2:P+i*(W-2*P)/(n-1)}
 function Y(w){return H-P-(w-mn)/(mx-mn)*(H-2*P)}
 var s='<svg viewBox="0 0 '+W+' '+H+'" role="img" aria-label="Biểu đồ tiến trình">';
 for(var g=0;g<4;g++){var yv=mn+(mx-mn)*g/3,y=Y(yv);s+='<line x1="'+P+'" x2="'+(W-P/2)+'" y1="'+y+'" y2="'+y+'" stroke="var(--bd)"/><text x="4" y="'+(y+4)+'" font-size="12" fill="var(--mut)">'+Math.round(yv*10)/10+'</text>'}
 s+='<polyline fill="none" stroke="var(--ac)" stroke-width="3" points="'+pts.map(function(p,i){return X(i)+','+Y(p.w)}).join(' ')+'"/>';
 pts.forEach(function(p,i){s+='<circle cx="'+X(i)+'" cy="'+Y(p.w)+'" r="5" fill="var(--ac)"/>';if(i===0||i===n-1||n<=6)s+='<text x="'+X(i)+'" y="'+(H-8)+'" font-size="11" text-anchor="middle" fill="var(--mut)">'+p.d.slice(5).split('-').reverse().join('/')+'</text>'});
 return s+'</svg>';
}

function vHist(v){
 if(!S.logs.length){v.innerHTML='<div class="card hint">Chưa có lịch sử.</div>';return}
 var h='';
 S.logs.slice().reverse().forEach(function(l,ri){
  var idx=S.logs.length-1-ri;
  h+='<div class="card"><h3>'+esc(l.date.split('-').reverse().join('/'))+' · '+esc(l.day)+'</h3>';
  Object.keys(l.sets).forEach(function(k){h+='<div class="hint" style="margin:2px 0"><b style="color:var(--tx)">'+esc(k)+'</b>: '+esc(fmt(l.sets[k]))+'</div>'});
  h+='<button class="del" data-i="'+idx+'">Xóa buổi này</button></div>';
 });
 v.innerHTML=h;
 v.querySelectorAll('.del').forEach(function(b){b.onclick=function(){if(b.dataset.ok){S.logs.splice(+b.dataset.i,1);save();toast('Đã xóa');render()}else{b.dataset.ok='1';b.textContent='Bấm lần nữa để xóa';b.style.color='var(--ac)'}}});
}

function vSet(v){
 var h='<div class="hint">Mỗi bài một dòng. Sửa tên ngày và danh sách bài cho khớp lịch của mày.</div>';
 S.days.forEach(function(d,i){h+='<div class="card"><input data-n="'+i+'" value="'+esc(d.name)+'" style="margin-bottom:6px;font-weight:600"><textarea data-t="'+i+'">'+esc(d.ex.join('\n'))+'</textarea></div>'});
 h+='<button class="btn" id="ss">Lưu lịch tập</button>';
 h+='<div class="card" style="margin-top:16px"><h3>Sao lưu dữ liệu</h3><div class="hint">Dữ liệu lưu trong trình duyệt của máy này. Copy đoạn dưới để backup, dán vào máy khác rồi bấm Khôi phục.</div><textarea id="bk"></textarea><button class="btn sec" id="ex2">Hiện dữ liệu để copy</button><button class="btn sec" id="im">Khôi phục từ ô trên</button></div>';
 v.innerHTML=h;
 v.querySelectorAll('[data-n],[data-t]').forEach(function(el){el.addEventListener('input',function(){apply(false)});el.addEventListener('change',function(){apply(false)})});
 document.getElementById('ss').onclick=function(){apply(true)};
 function apply(msg){
  S.days.forEach(function(d,i){
   d.name=v.querySelector('[data-n="'+i+'"]').value.trim()||('Ngày '+(i+1));
   d.ex=v.querySelector('[data-t="'+i+'"]').value.split('\n').map(function(x){return x.trim()}).filter(Boolean);
  });
  save();if(msg)toast('Đã lưu lịch ✓');
 }
 document.getElementById('ex2').onclick=function(){var b=document.getElementById('bk');b.value=JSON.stringify(S);b.select()};
 document.getElementById('im').onclick=function(){
  try{var o=JSON.parse(document.getElementById('bk').value);if(!o.days||!o.logs)throw 0;S=o;S.bw=S.bw||{};save();toast('Đã khôi phục ✓');render()}catch(e){toast('Dữ liệu không hợp lệ')}
 };
}
render();
})();
</script>
</body>
</html>
