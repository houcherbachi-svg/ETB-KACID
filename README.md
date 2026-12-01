<!DOCTYPE html>
<html lang="fr" dir="ltr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="ETB KACID">
<title>ETB KACID</title>
<style>
:root{--bg:#f5f5f7;--card:#fff;--tx:#1d1d1f;--mut:#6e6e73;--pri:#0a7a5a;--ok:#16a34a;--half:#f59e0b;--abs:#dc2626;--bd:#e5e5ea;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#111;--card:#1c1c1e;--tx:#f5f5f7;--mut:#9a9aa0;--bd:#2c2c2e;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#111;--card:#1c1c1e;--tx:#f5f5f7;--mut:#9a9aa0;--bd:#2c2c2e;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 -apple-system,"Segoe UI",Tahoma,"Noto Sans Tifinagh",sans-serif;padding:12px;max-width:520px;margin-inline:auto}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:12px;margin-bottom:12px}
h2{font-size:16px;margin:0 0 8px}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.sp{justify-content:space-between}
button,select{font:inherit;border:1px solid var(--bd);background:var(--card);color:var(--tx);border-radius:10px;padding:8px 12px}
button.p{background:var(--pri);color:#fff;border-color:var(--pri)}
button.r{background:var(--abs);color:#fff;border-color:var(--abs)}
input,textarea{font:inherit;border:1px solid var(--bd);background:var(--bg);color:var(--tx);border-radius:10px;padding:8px;min-width:0;flex:1}
.grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center}
.hd{color:var(--mut);font-size:13px}
.d{padding:10px 0;border-radius:8px;border:1px solid var(--bd);background:var(--bg)}
.d.p{background:var(--ok);color:#fff;border-color:var(--ok)}
.d.h{background:var(--half);color:#fff;border-color:var(--half)}
.d.a{background:var(--abs);color:#fff;border-color:var(--abs)}
.leg{font-size:13px;color:var(--mut);margin-top:8px}
.sum{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.sum div{background:var(--bg);border-radius:10px;padding:8px}
.sum b{display:block;font-size:18px}
.big{grid-column:1/3;background:var(--pri)!important;color:#fff}
.neg{color:var(--abs)}
.li{border-top:1px solid var(--bd);padding:8px 0}
.mut{color:var(--mut);font-size:13px}
table{border-collapse:collapse;width:100%;font-size:13px;text-align:center}th,td{padding:6px 4px;border-bottom:1px solid var(--bd);white-space:nowrap}th{color:var(--mut);font-weight:600}td:first-child,th:first-child{text-align:start}tr.tot td{font-weight:700;border-bottom:0}
td:nth-child(1){color:#e11d48}td:nth-child(2){color:#2563eb}td:nth-child(3){color:#d97706}td:nth-child(4){color:var(--tx)}td:nth-child(5){color:#16a34a}td:nth-child(6){color:#7c3aed}td:nth-child(7){color:#db2777}td:nth-child(8):not(.neg){color:#0891b2}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.45);display:flex;align-items:center;justify-content:center;padding:20px;z-index:9}
.ov .card{max-width:340px;width:100%;margin:0}
@media print{:root:not([data-theme="light"]){--bg:#fff;--card:#fff;--tx:#000;--mut:#555;--bd:#ccc;color-scheme:light}select,button,.noprint{display:none!important}body{max-width:none;padding:0}.card{break-inside:avoid}.d,.big{-webkit-print-color-adjust:exact;print-color-adjust:exact}}
</style>
</head>
<body>
<div id="app"></div>
<script>
/* ===== 1) CONFIG: paste your firebaseConfig values here ===== */
var FB_CONFIG={apiKey:'PASTE_API_KEY',authDomain:'etb-kacid.firebaseapp.com',projectId:'etb-kacid',storageBucket:'etb-kacid.appspot.com',messagingSenderId:'PASTE_SENDER_ID',appId:'PASTE_APP_ID'};
var ADMIN_UID='YuPk8okVWHbxeQxPp7fDpaY0Bgv1',MAX_USERS=10,MAX_MANAGERS=5;

/* ===== 2) TRANSLATIONS ===== */
var LANGS={fr:'Français',en:'English',ar:'العربية',zgh:'ⵜⴰⵎⴰⵣⵉⵖⵜ'};
var D={
fr:{ttl:'ETB KACID',wk:'Ouvriers',wt:'Tableau des ouvriers',addw:'+ Ouvrier',wn:'Nom de l’ouvrier',wg:'Salaire journalier',sv:'Enregistrer',none:'Ajoutez un ouvrier pour commencer.',sum:' — Résumé du mois',pr:'Présent',hf:'Demi-journée',ab:'Absent',dy:'Jours travaillés',du:'Salaire dû',ad:'Avances',rs:'Reste à payer',wl:'Salaire journalier :',up:'Mettre à jour',at:'Présence (touchez un jour pour changer)',adt:'Avances prises',aa:'+ Montant',am:'Montant',nt:'Note (facultatif)',na:'Aucune avance ce mois-ci.',dl:'Supprimer',tb:'Tableau du mois',hn:'Touchez un nom pour ouvrir sa fiche.',tt:'Total',wd:['L','M','M','J','V','S','D'],th:['Ouvrier','Prés.','½ j.','Abs.','Jours','Dû','Avances','Reste'],loc:'fr-FR',nl:'fr-FR',ex:'Exporter les données',em:'Email',pw:'Mot de passe',li:'Se connecter',su:'Créer un compte',lo:'Déconnexion',pd:'Votre demande est en attente d’approbation par l’administrateur.',rj:'Votre demande d’accès a été refusée.',rq2:'Envoyer la demande d’accès',ad2:'Administration',rq:'Demandes d’accès',ur:'Utilisateurs',rA:'Administrateur',rM:'Responsable',rV:'Consultation',rej:'Refuser',rmv:'Retirer l’accès',mx:'Limite atteinte (10 utilisateurs, 5 responsables).',dc:'Êtes-vous sûr de vouloir supprimer cet employé ?',cn:'Annuler',dwl:'Supprimer un employé',imp:'Importer des données',imh:'Collez ici le JSON exporté…',imd:'Import terminé.',imn:'Aucune donnée à importer.',nw:'Employés',pq:'Demandes en attente',cfg:'Renseignez firebaseConfig dans le fichier index.html.',cp:'Copier'},
en:{ttl:'ETB KACID',wk:'Workers',wt:'Workers table',addw:'+ Worker',wn:'Worker name',wg:'Daily wage',sv:'Save',none:'Add a worker to get started.',sum:' — Month summary',pr:'Present',hf:'Half day',ab:'Absent',dy:'Days worked',du:'Wage due',ad:'Advances',rs:'Remaining',wl:'Daily wage:',up:'Update',at:'Attendance (tap a day to change)',adt:'Advances taken',aa:'+ Amount',am:'Amount',nt:'Note (optional)',na:'No advances this month.',dl:'Delete',tb:'Monthly table',hn:'Tap a name to open its page.',tt:'Total',wd:['M','T','W','T','F','S','S'],th:['Worker','Pres.','½ d.','Abs.','Days','Due','Adv.','Left'],loc:'en-US',nl:'en-US',ex:'Export data',em:'Email',pw:'Password',li:'Log in',su:'Create account',lo:'Log out',pd:'Your request is waiting for the administrator’s approval.',rj:'Your access request was declined.',rq2:'Send access request',ad2:'Administration',rq:'Access requests',ur:'Users',rA:'Administrator',rM:'Manager',rV:'View only',rej:'Decline',rmv:'Remove access',mx:'Limit reached (10 users, 5 managers).',dc:'Are you sure you want to delete this worker?',cn:'Cancel',dwl:'Delete a worker',imp:'Import data',imh:'Paste the exported JSON here…',imd:'Import finished.',imn:'No data to import.',nw:'Workers',pq:'Pending requests',cfg:'Fill in firebaseConfig in index.html.',cp:'Copy'},
ar:{ttl:'ETB KACID',wk:'العمال',wt:'جدول العمال',addw:'+ عامل',wn:'اسم العامل',wg:'الأجر اليومي',sv:'حفظ',none:'أضف عاملاً للبدء.',sum:' — ملخص الشهر',pr:'حضور',hf:'نصف يوم',ab:'غياب',dy:'أيام العمل',du:'المستحق',ad:'المأخوذ',rs:'المتبقي',wl:'الأجر اليومي:',up:'تحديث',at:'الحضور (اضغط على اليوم للتبديل)',adt:'الأموال المأخوذة',aa:'+ مبلغ',am:'المبلغ',nt:'ملاحظة (اختياري)',na:'لا توجد مبالغ هذا الشهر.',dl:'حذف',tb:'جدول الشهر',hn:'اضغط على اسم العامل لفتح صفحته.',tt:'المجموع',wd:['ن','ث','ر','خ','ج','س','ح'],th:['العامل','حضور','½ يوم','غياب','الأيام','المستحق','المأخوذ','المتبقي'],loc:'ar-EG-u-nu-latn',nl:'en-US',ex:'تصدير البيانات',em:'البريد الإلكتروني',pw:'كلمة السر',li:'دخول',su:'إنشاء حساب',lo:'خروج',pd:'طلبك ينتظر موافقة مدير التطبيق.',rj:'تم رفض طلب الدخول.',rq2:'إرسال طلب الدخول',ad2:'الإدارة',rq:'طلبات الدخول',ur:'المستخدمون',rA:'مدير',rM:'مسؤول',rV:'اطلاع فقط',rej:'رفض',rmv:'سحب الصلاحية',mx:'تم بلوغ الحد (10 مستخدمين، 5 مسؤولين).',dc:'هل أنت متأكد أنك تريد حذف هذا العامل؟',cn:'إلغاء',dwl:'حذف عامل',imp:'استيراد البيانات',imh:'الصق هنا ملف JSON المُصدَّر…',imd:'تم الاستيراد.',imn:'لا توجد بيانات للاستيراد.',nw:'العمال',pq:'طلبات قيد الانتظار',cfg:'ضع إعدادات firebaseConfig في الملف index.html.',cp:'نسخ'},
/* Amazigh (Tifinagh): first draft; missing keys fall back to French */
zgh:{ttl:'ETB KACID',wk:'ⵉⵅⴷⴰⵎⵏ',wt:'ⵜⴰⴱⵍⴰⵡⵜ ⵏ ⵉⵅⴷⴰⵎⵏ',addw:'+ ⴰⵅⴷⴰⵎ',wn:'ⵉⵙⵎ ⵏ ⵡⴰⵅⴷⴰⵎ',wg:'ⴰⴷⵔⵉⵎ ⵏ ⵡⴰⵙⵙ',sv:'ⵃⴼⴹ',none:'ⵔⵏⵓ ⴰⵅⴷⴰⵎ ⴰⴷ ⵜⴱⴷⵓⴷ.',sum:' — ⴰⵢⵢⵓⵔ',pr:'ⵉⵍⵍⴰ',hf:'ⵏⵏⵚⴼ ⵏ ⵡⴰⵙⵙ',ab:'ⵓⵔ ⵉⵍⵍⵉ',dy:'ⵓⵙⵙⴰⵏ ⵏ ⵓⵅⴷⵉⵎ',du:'ⵉⵙⵜⵃⵇⵏ',ad:'ⴰⵙⵍⴼ',rs:'ⵉⵜⵜⵓⵏⵏⴰⵏ',wl:'ⴰⴷⵔⵉⵎ ⵏ ⵡⴰⵙⵙ:',up:'ⵙⵏⴼⵍ',at:'ⵉⵍⵍⴰ / ⵓⵔ ⵉⵍⵍⵉ',adt:'ⴰⵙⵍⴼ ⵏ ⵓⴷⵔⵉⵎ',aa:'+ ⴰⴷⵔⵉⵎ',am:'ⴰⴷⵔⵉⵎ',nt:'ⵏⵓⵜⴰ',na:'ⵓⵔ ⵉⵍⵍⵉ ⴰⵙⵍⴼ ⴳ ⵡⴰⵢⵢⵓⵔ ⴰ.',dl:'ⴽⴽⵙ',tb:'ⵜⴰⴱⵍⴰⵡⵜ ⵏ ⵡⴰⵢⵢⵓⵔ',hn:'ⵙⵜⵔ ⵅⴼ ⵉⵙⵎ ⵏ ⵡⴰⵅⴷⴰⵎ.',tt:'ⵜⵓⵜⴰⵍ',wd:['1','2','3','4','5','6','7'],th:['ⴰⵅⴷⴰⵎ','ⵉⵍⵍⴰ','½','ⵓⵔ ⵉⵍⵍⵉ','ⵓⵙⵙⴰⵏ','ⵉⵙⵜⵃⵇⵏ','ⴰⵙⵍⴼ','ⵉⵜⵜⵓⵏⵏⴰⵏ'],loc:'en-US',nl:'en-US'}
};
D.fr.pn='Imprimer';D.en.pn='Print';D.ar.pn='طباعة';D.fr.sh='Partager';D.en.sh='Share';D.ar.sh='مشاركة';D.fr.ph='Si l’impression ne démarre pas : Partager ▸ Imprimer (Safari).';D.en.ph='If printing does not start: Share ▸ Print (Safari).';D.ar.ph='إذا لم تبدأ الطباعة: مشاركة ◂ طباعة (في Safari).';
var lang='fr';
try{var sl=localStorage.getItem('wk_lang');if(sl&&D[sl])lang=sl}catch(e){}
function t(k){return D[lang][k]||D.fr[k]||k}
function setLang(v){lang=v;try{localStorage.setItem('wk_lang',v)}catch(e){}render()}
function applyDir(){var r=document.documentElement;r.lang=lang;r.dir=lang==='ar'?'rtl':'ltr';document.title=t('ttl')}

/* ===== 3) STATE ===== */
var S={workers:[],att:{},adv:[]},cur=null,d0=new Date(),mon=d0.getFullYear()+'-'+String(d0.getMonth()+1).padStart(2,'0');
var view='home',showAdd=false,showAdv=false,delMode=false,confirmId=null,msg='',loading=true,authMode='in';
var F=null,auth=null,db=null,me=null,role=null,reqStatus=null,reqs=[],users=[],pend=0,exportJson='',subW=[],subM=[];
function $(i){return document.getElementById(i)}
function canEdit(){return role==='admin'||role==='manager'}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function n(x){return (Math.round(x*100)/100).toLocaleString(t('nl'))}
function today(){var q=new Date();return q.getFullYear()+'-'+String(q.getMonth()+1).padStart(2,'0')+'-'+String(q.getDate()).padStart(2,'0')}
function fail(e){try{alert((e&&e.message)||String(e))}catch(x){}}
function rr(){var a=document.activeElement;if(a&&/INPUT|TEXTAREA|SELECT/.test(a.tagName))return;render()}
function mrange(){var p=mon.split('-'),dim=new Date(+p[0],+p[1],0).getDate();return[mon+'-01',mon+'-'+String(dim).padStart(2,'0')]}
function stats(q,dim){var c={p:0,h:0,a:0};for(var k=1;k<=dim;k++){var s=S.att[q.id+'|'+mon+'-'+String(k).padStart(2,'0')];if(s)c[s]++}
var days=c.p+c.h/2,earn=days*q.wage,tot=S.adv.filter(function(x){return x.w===q.id}).reduce(function(s,x){return s+x.amt},0);
return{p:c.p,h:c.h,a:c.a,days:days,earn:earn,tot:tot,rem:earn-tot}}

/* ===== 4) FIREBASE: boot, auth, live data ===== */
async function boot(){
try{
var V='10.12.2',B='https://www.gstatic.com/firebasejs/'+V+'/';
var A=await import(B+'firebase-app.js'),AU=await import(B+'firebase-auth.js'),FS=await import(B+'firebase-firestore.js');
F=Object.assign({},AU,FS);
var app=A.initializeApp(FB_CONFIG);auth=AU.getAuth(app);db=FS.getFirestore(app);
AU.onAuthStateChanged(auth,function(u){me=u;afterAuth()});
}catch(e){msg=e.message||String(e);loading=false;render()}}
function unsubAll(){subW.concat(subM).forEach(function(f){try{f()}catch(e){}});subW=[];subM=[]}
async function afterAuth(){unsubAll();role=null;reqStatus=null;msg='';
if(!me){S={workers:[],att:{},adv:[]};view='home';loading=false;render();return}
try{
if(me.uid===ADMIN_UID)role='admin';
else{var u=await F.getDoc(F.doc(db,'users',me.uid));
if(u.exists())role=u.data().role;
else{var q=await F.getDoc(F.doc(db,'accessRequests',me.uid));reqStatus=q.exists()?q.data().status:'none'}}
if(role)subscribe();
}catch(e){msg=e.message||String(e)}
loading=false;render()}
function subscribe(){
subW.push(F.onSnapshot(F.collection(db,'workers'),function(q){S.workers=q.docs.map(function(d){return{id:d.id,name:d.data().name,wage:+d.data().wage}}).sort(function(a,b){return a.name.localeCompare(b.name)});rr()},function(e){msg=e.message;rr()}));
if(role==='admin')subW.push(F.onSnapshot(F.query(F.collection(db,'accessRequests'),F.where('status','==','pending')),function(q){pend=q.size;rr()},function(){}));
subMonth()}
function subMonth(){subM.forEach(function(f){try{f()}catch(e){}});subM=[];var r=mrange();
subM.push(F.onSnapshot(F.query(F.collection(db,'attendance'),F.where('day','>=',r[0]),F.where('day','<=',r[1])),function(q){S.att={};q.docs.forEach(function(d){S.att[d.data().workerId+'|'+d.data().day]=d.data().status});rr()},function(e){msg=e.message;rr()}));
subM.push(F.onSnapshot(F.query(F.collection(db,'advances'),F.where('day','>=',r[0]),F.where('day','<=',r[1])),function(q){S.adv=q.docs.map(function(d){var x=d.data();return{id:d.id,w:x.workerId,date:x.day,amt:+x.amount,note:x.note||''}});rr()},function(e){msg=e.message;rr()}))}
async function doAuth(){var em=$('em').value.trim(),pw=$('pw').value;msg='';
try{if(authMode==='in')await F.signInWithEmailAndPassword(auth,em,pw);
else{var c=await F.createUserWithEmailAndPassword(auth,em,pw);
await F.setDoc(F.doc(db,'accessRequests',c.user.uid),{email:em,status:'pending',createdAt:F.serverTimestamp()});await afterAuth()}
}catch(e){msg=e.message||String(e);render()}}
async function sendReq(){try{await F.setDoc(F.doc(db,'accessRequests',me.uid),{email:me.email,status:'pending',createdAt:F.serverTimestamp()});await afterAuth()}catch(e){fail(e)}}
async function logout(){try{await F.signOut(auth)}catch(e){}}

/* ===== 5) DATA ACTIONS (only admin/manager) ===== */
function shift(k){var p=mon.split('-'),dt=new Date(+p[0],+p[1]-1+k,1);mon=dt.getFullYear()+'-'+String(dt.getMonth()+1).padStart(2,'0');S.att={};S.adv=[];render();subMonth()}
function pick(id){if(delMode){confirmId=id;render();return}cur=id;view='detail';window.scrollTo(0,0);render()}
async function addWorker(){if(!canEdit())return;var nm=$('wn').value.trim(),w=parseFloat($('ww').value);if(!nm||!(w>=0))return;
try{await F.addDoc(F.collection(db,'workers'),{name:nm,wage:w,createdAt:F.serverTimestamp()});showAdd=false;render()}catch(e){fail(e)}}
async function deleteWorker(){var id=confirmId;confirmId=null;delMode=false;if(!id||!canEdit()){render();return}
try{await F.deleteDoc(F.doc(db,'workers',id));
for(var c of['attendance','advances']){var q=await F.getDocs(F.query(F.collection(db,c),F.where('workerId','==',id)));await Promise.all(q.docs.map(function(d){return F.deleteDoc(d.ref)}))}
}catch(e){fail(e)}render()}
async function tap(day){if(!canEdit())return;var d=mon+'-'+String(day).padStart(2,'0'),k=cur+'|'+d,o={undefined:'p',p:'h',h:'a',a:null}[S.att[k]];
try{if(o){S.att[k]=o;render();await F.setDoc(F.doc(db,'attendance',cur+'_'+d),{workerId:cur,day:d,status:o})}
else{delete S.att[k];render();await F.deleteDoc(F.doc(db,'attendance',cur+'_'+d))}}catch(e){fail(e)}}
async function addAdv(){if(!canEdit())return;var a=parseFloat($('aa').value),dt=$('ad').value||today(),nt=$('an').value.trim();if(!(a>0))return;
try{await F.addDoc(F.collection(db,'advances'),{workerId:cur,day:dt,amount:a,note:nt,createdBy:me.uid});showAdv=false;render()}catch(e){fail(e)}}
async function delAdv(id){if(!canEdit())return;try{await F.deleteDoc(F.doc(db,'advances',id))}catch(e){fail(e)}}
async function setWage(){if(!canEdit())return;var w=parseFloat($('wg').value);if(!(w>=0))return;try{await F.updateDoc(F.doc(db,'workers',cur),{wage:w})}catch(e){fail(e)}}

/* ===== 6) EXPORT / IMPORT (non-destructive) ===== */
async function openExport(){try{var o={workers:[],att:{},adv:[]};
(await F.getDocs(F.collection(db,'workers'))).docs.forEach(function(d){o.workers.push({id:d.id,name:d.data().name,wage:d.data().wage})});
(await F.getDocs(F.collection(db,'attendance'))).docs.forEach(function(d){var x=d.data();o.att[x.workerId+'|'+x.day]=x.status});
(await F.getDocs(F.collection(db,'advances'))).docs.forEach(function(d){var x=d.data();o.adv.push({id:d.id,w:x.workerId,date:x.day,amt:x.amount,note:x.note||''})});
exportJson=JSON.stringify(o);view='export';render()}catch(e){fail(e)}}
async function putIfMissing(c,id,data){var r=F.doc(db,c,id),s=await F.getDoc(r);if(!s.exists())await F.setDoc(r,data)}
async function importData(){var raw=null,txt=$('imj').value.trim();
try{raw=JSON.parse(txt||localStorage.getItem('wk')||'null')}catch(e){fail(e);return}
if(!raw||!raw.workers||!raw.workers.length){alert(t('imn'));return}
try{var ex=await F.getDocs(F.collection(db,'workers')),byName={},map={};
ex.docs.forEach(function(d){byName[String(d.data().name).toLowerCase()]=d.id});
for(var w of raw.workers){var id=byName[String(w.name).toLowerCase()];
if(!id){var r=await F.addDoc(F.collection(db,'workers'),{name:w.name,wage:+w.wage,createdAt:F.serverTimestamp()});id=r.id;byName[String(w.name).toLowerCase()]=id}
map[w.id]=id}
for(var k of Object.keys(raw.att||{})){var i=k.indexOf('|'),lw=k.slice(0,i),dd=k.slice(i+1);if(map[lw])await putIfMissing('attendance',map[lw]+'_'+dd,{workerId:map[lw],day:dd,status:raw.att[k]})}
for(var v of raw.adv||[]){if(map[v.w])await putIfMissing('advances','imp_'+map[v.w]+'_'+v.id,{workerId:map[v.w],day:v.date,amount:+v.amt,note:v.note||'',createdBy:me.uid})}
alert(t('imd'));view='home';render()}catch(e){fail(e)}}

/* ===== 7) ADMIN: requests, users, roles ===== */
async function openAdmin(){try{
reqs=(await F.getDocs(F.collection(db,'accessRequests'))).docs.map(function(d){return Object.assign({id:d.id},d.data())}).filter(function(x){return x.status==='pending'});
users=(await F.getDocs(F.collection(db,'users'))).docs.map(function(d){return Object.assign({id:d.id},d.data())});
view='admin';render()}catch(e){fail(e)}}
function limitOk(r,isNew,uid){var others=users.filter(function(x){return x.id!==uid&&x.id!==ADMIN_UID});
if(isNew&&others.length>=MAX_USERS-1){alert(t('mx'));return false}
if(r==='manager'&&others.filter(function(x){return x.role==='manager'}).length>=MAX_MANAGERS){alert(t('mx'));return false}return true}
async function approve(uid,r){var q=reqs.filter(function(x){return x.id===uid})[0];if(!q||!limitOk(r,true,uid))return;
try{await F.setDoc(F.doc(db,'users',uid),{email:q.email,role:r,createdAt:F.serverTimestamp()});await F.updateDoc(F.doc(db,'accessRequests',uid),{status:'approved'});await openAdmin()}catch(e){fail(e)}}
async function rejectReq(uid){try{await F.updateDoc(F.doc(db,'accessRequests',uid),{status:'rejected'});await openAdmin()}catch(e){fail(e)}}
async function setRoleU(uid,r){if(!limitOk(r,false,uid))return;try{await F.updateDoc(F.doc(db,'users',uid),{role:r});await openAdmin()}catch(e){fail(e)}}
async function removeU(uid){try{await F.deleteDoc(F.doc(db,'users',uid));await F.setDoc(F.doc(db,'accessRequests',uid),{email:(users.filter(function(x){return x.id===uid})[0]||{}).email||'',status:'rejected',createdAt:F.serverTimestamp()});await openAdmin()}catch(e){fail(e)}}

/* ===== 8) UI ===== */
function shareSum(){var tx=window.PSH||'';if(navigator.share){navigator.share({text:tx}).catch(function(){})}else{try{navigator.clipboard.writeText(tx)}catch(e){}}}
function doPrint(){try{window.print()}catch(e){}}
function langSel(){var h='<select onchange="setLang(this.value)">';Object.keys(LANGS).forEach(function(k){h+='<option value="'+k+'"'+(k===lang?' selected':'')+'>'+LANGS[k]+'</option>'});return h+'</select>'}
function head(){return '<div class="card row sp"><b>'+t('ttl')+'</b>'+langSel()+'</div>'}
function show(h){$('app').innerHTML=h;return true}
function back(to){return '<button onclick="'+to+';render()">'+(lang==='ar'?'› ':'‹ ')+'</button>'}
function roleName(r){return t(r==='admin'?'rA':r==='manager'?'rM':'rV')}
function gate(){
var h=head(),er=msg?'<div class="card neg">'+esc(msg)+'</div>':'';
if(loading)return show(h+'<div class="card mut">…</div>');
if(!F)return show(h+'<div class="card neg">'+esc(msg||t('cfg'))+'</div>');
if(!me)return show(h+'<div class="card"><div class="row"><input id="em" type="email" placeholder="'+t('em')+'"><input id="pw" type="password" placeholder="'+t('pw')+'"></div><div class="row" style="margin-top:8px"><button class="p" onclick="doAuth()">'+(authMode==='in'?t('li'):t('su'))+'</button><button onclick="authMode=authMode===\'in\'?\'up\':\'in\';msg=\'\';render()">'+(authMode==='in'?t('su'):t('li'))+'</button></div></div>'+er);
if(!role)return show(h+'<div class="card">'+(reqStatus==='rejected'?t('rj'):t('pd'))+'<div class="row" style="margin-top:8px">'+(reqStatus==='none'?'<button class="p" onclick="sendReq()">'+t('rq2')+'</button>':'')+'<button onclick="afterAuth()">⟳</button><button onclick="logout()">'+t('lo')+'</button></div></div>'+er);
if(view==='admin'&&role==='admin'){var u='<div class="card row sp">'+back("view='home'")+'<b>'+t('ad2')+'</b></div><div class="card"><h2>'+t('rq')+' ('+reqs.length+')</h2>';
if(!reqs.length)u+='<div class="mut">—</div>';
reqs.forEach(function(x){u+='<div class="li"><div>'+esc(x.email)+'</div><div class="row" style="margin-top:6px"><button class="p" onclick="approve(\''+x.id+'\',\'manager\')">'+t('rM')+'</button><button onclick="approve(\''+x.id+'\',\'viewer\')">'+t('rV')+'</button><button onclick="rejectReq(\''+x.id+'\')">'+t('rej')+'</button></div></div>'});
u+='</div><div class="card"><h2>'+t('ur')+' ('+users.length+'/'+(MAX_USERS-1)+')</h2>';
users.forEach(function(x){if(x.id===ADMIN_UID)return;u+='<div class="li"><div>'+esc(x.email||x.id)+'</div><div class="mut">'+roleName(x.role)+'</div><div class="row" style="margin-top:6px"><button onclick="setRoleU(\''+x.id+'\',\''+(x.role==='manager'?'viewer':'manager')+'\')">'+roleName(x.role==='manager'?'viewer':'manager')+'</button><button onclick="removeU(\''+x.id+'\')" style="color:var(--abs)">'+t('rmv')+'</button></div></div>'});
return show(h+u+'</div>'+er)}
if(view==='export'){return show(h+'<div class="card">'+back("view='home'")+'</div><div class="card"><h2>'+t('ex')+'</h2><textarea id="ex" readonly rows="8" style="width:100%;font-size:12px">'+esc(exportJson)+'</textarea><button class="p" style="margin-top:8px;width:100%" onclick="var e=$(\'ex\');e.select();e.setSelectionRange(0,999999999);try{navigator.clipboard.writeText(e.value)}catch(x){document.execCommand(\'copy\')}">'+t('cp')+'</button></div>')}
if(view==='import'&&canEdit()){return show(h+'<div class="card">'+back("view='home'")+'</div><div class="card"><h2>'+t('imp')+'</h2><textarea id="imj" rows="8" style="width:100%;font-size:12px" placeholder="'+t('imh')+'"></textarea><button class="p" style="margin-top:8px;width:100%" onclick="importData()">'+t('imp')+'</button></div>')}
return false}
function homeBar(){return '<div class="card row sp"><span class="mut">'+esc(me.email||'')+' · '+roleName(role)+'</span><button onclick="logout()">'+t('lo')+'</button></div>'+(msg?'<div class="card neg">'+esc(msg)+'</div>':'')}

function render(){
applyDir();if(gate())return;
var rtl=lang==='ar',p=mon.split('-'),y=+p[0],m=+p[1],dim=new Date(y,m,0).getDate(),first=(new Date(y,m-1,1).getDay()+6)%7;
var title=lang==='zgh'?p[1]+' / '+p[0]:new Date(y,m-1,1).toLocaleDateString(t('loc'),{month:'long',year:'numeric'});
var h=head()+'<div class="card row sp"><button onclick="shift(-1)">'+(rtl?'›':'‹')+'</button><b>'+title+'</b><button onclick="shift(1)">'+(rtl?'‹':'›')+'</button></div>';
if(view==='home'){
h+='<div class="card"><button class="p" style="width:100%;padding:16px;font-size:18px" onclick="view=\'list\';render()">'+t('wt')+'</button><button style="width:100%;margin-top:8px" onclick="openExport()">'+t('ex')+'</button>'+(canEdit()?'<button style="width:100%;margin-top:8px" onclick="view=\'import\';render()">'+t('imp')+'</button>':'')+(role==='admin'?'<button style="width:100%;margin-top:8px" onclick="openAdmin()">'+t('ad2')+(pend?' ('+pend+')':'')+'</button>':'')+'</div>';
if(role==='admin'){var T={e:0,v:0};S.workers.forEach(function(q){var s=stats(q,dim);T.e+=s.earn;T.v+=s.tot});
h+='<div class="card"><div class="sum"><div>'+t('nw')+'<b>'+S.workers.length+'</b></div><div>'+t('pq')+'<b>'+pend+'</b></div><div>'+t('du')+'<b>'+n(T.e)+'</b></div><div>'+t('ad')+'<b>'+n(T.v)+'</b></div><div class="big">'+t('rs')+'<b>'+n(T.e-T.v)+'</b></div></div></div>'}
return show(h+homeBar())}
if(view==='list'){
h+='<div class="card row sp">'+back("view='home';delMode=false;showAdd=false")+'<h2 style="margin:0">'+t('wt')+'</h2>'+(canEdit()?'<span class="row"><button class="p" onclick="showAdd=!showAdd;delMode=false;render()">'+t('addw')+'</button><button onclick="delMode=!delMode;showAdd=false;render()"'+(delMode?' class="r"':'')+'>'+t('dwl')+'</button></span>':'')+'</div>';
if(showAdd&&canEdit())h+='<div class="card row"><input id="wn" placeholder="'+t('wn')+'"><input id="ww" type="number" inputmode="decimal" placeholder="'+t('wg')+'"><button class="p" onclick="addWorker()">'+t('sv')+'</button></div>';
if(!S.workers.length)return show(h+'<div class="card mut">'+t('none')+'</div>');
var T2={p:0,h:0,a:0,e:0,v:0};
h+='<div class="card"><h2>'+t('tb')+'</h2><div class="mut" style="margin-bottom:6px">'+t('hn')+'</div><div style="overflow-x:auto"><table><tr>';
t('th').forEach(function(x){h+='<th>'+x+'</th>'});h+='</tr>';
S.workers.forEach(function(q){var s=stats(q,dim);T2.p+=s.p;T2.h+=s.h;T2.a+=s.a;T2.e+=s.earn;T2.v+=s.tot;
h+='<tr style="cursor:pointer" onclick="pick(\''+q.id+'\')"><td><b>'+esc(q.name)+'</b></td><td>'+s.p+'</td><td>'+s.h+'</td><td>'+s.a+'</td><td>'+n(s.days)+'</td><td>'+n(s.earn)+'</td><td>'+n(s.tot)+'</td><td class="'+(s.rem<0?'neg':'')+'"><b>'+n(s.rem)+'</b></td></tr>'});
h+='<tr class="tot"><td>'+t('tt')+'</td><td>'+T2.p+'</td><td>'+T2.h+'</td><td>'+T2.a+'</td><td>'+n(T2.p+T2.h/2)+'</td><td>'+n(T2.e)+'</td><td>'+n(T2.v)+'</td><td>'+n(T2.e-T2.v)+'</td></tr></table></div></div>';
if(confirmId){var cw=S.workers.filter(function(x){return x.id===confirmId})[0];h+='<div class="ov"><div class="card"><div style="margin-bottom:10px">'+t('dc')+'</div>'+(cw?'<div class="mut" style="margin-bottom:10px"><b>'+esc(cw.name)+'</b></div>':'')+'<div class="row sp"><button class="r" onclick="deleteWorker()">'+t('dl')+'</button><button onclick="confirmId=null;render()">'+t('cn')+'</button></div></div></div>'}
return show(h)}
var w=S.workers.filter(function(x){return x.id===cur})[0];
if(!w){view='list';render();return}
if(view==='print'){var ps=stats(w,dim),av2=S.adv.filter(function(x){return x.w===w.id&&x.date.slice(0,7)===mon}).sort(function(a,b){return a.date<b.date?-1:1});
var cal='<table style="font-size:13px"><tr>';t('wd').forEach(function(x){cal+='<th>'+x+'</th>'});cal+='</tr><tr>';
for(var q=0;q<first;q++)cal+='<td></td>';
for(var j2=1;j2<=dim;j2++){if(j2>1&&(first+j2-1)%7===0)cal+='</tr><tr>';var s2=S.att[w.id+'|'+mon+'-'+String(j2).padStart(2,'0')]||'';cal+='<td class="d '+s2+'" style="text-align:center;color:'+(s2?'#fff':'var(--tx)')+'">'+j2+'</td>'}
cal+='</tr></table>';
window.PSH=w.name+' — '+title+'\n'+t('pr')+': '+ps.p+'\n'+t('hf')+': '+ps.h+'\n'+t('ab')+': '+ps.a+'\n'+t('dy')+': '+n(ps.days)+'\n'+t('du')+': '+n(ps.earn)+'\n'+t('ad')+': '+n(ps.tot)+'\n'+t('rs')+': '+n(ps.rem);
h+='<div class="card row sp noprint"><button onclick="view=\'detail\';render()">'+(rtl?'› ':'‹ ')+'</button><span class="row"><button class="p" onclick="doPrint()">🖨 '+t('pn')+'</button><button onclick="shareSum()">'+t('sh')+'</button></span></div><div class="mut noprint" style="margin-bottom:8px">'+t('ph')+'</div>';
h+='<div class="card"><h2>ETB KACID — '+title+'</h2><div style="font-size:18px"><b>'+esc(w.name)+'</b></div><div class="mut">'+t('wl')+' '+n(w.wage)+'</div></div>';
h+='<div class="card"><div class="sum"><div>'+t('pr')+'<b>'+ps.p+'</b></div><div>'+t('hf')+'<b>'+ps.h+'</b></div><div>'+t('ab')+'<b>'+ps.a+'</b></div><div>'+t('dy')+'<b>'+n(ps.days)+'</b></div><div>'+t('du')+'<b>'+n(ps.earn)+'</b></div><div>'+t('ad')+'<b>'+n(ps.tot)+'</b></div><div class="big">'+t('rs')+'<b>'+n(ps.rem)+'</b></div></div></div>';
h+='<div class="card">'+cal+'<div class="leg">🟩 '+t('pr')+' · 🟧 '+t('hf')+' · 🟥 '+t('ab')+'</div></div>';
h+='<div class="card"><h2>'+t('adt')+'</h2>'+(av2.length?av2.map(function(x){return '<div class="li row sp"><span><b>'+n(x.amt)+'</b> <span class="mut">'+x.date+(x.note?' · '+esc(x.note):'')+'</span></span></div>'}).join(''):'<div class="mut">'+t('na')+'</div>')+'</div>';
return show(h)}
var s=stats(w,dim),ce=canEdit();
h+='<div class="card row sp noprint">'+back("view='list'")+'<button class="p" onclick="view=\'print\';window.scrollTo(0,0);render()">🖨 '+t('pn')+'</button></div>';
h+='<div class="card"><h2>'+esc(w.name)+t('sum')+'</h2><div class="sum"><div>'+t('pr')+'<b>'+s.p+'</b></div><div>'+t('hf')+'<b>'+s.h+'</b></div><div>'+t('ab')+'<b>'+s.a+'</b></div><div>'+t('dy')+'<b>'+n(s.days)+'</b></div><div>'+t('du')+'<b>'+n(s.earn)+'</b></div><div>'+t('ad')+'<b>'+n(s.tot)+'</b></div><div class="big">'+t('rs')+'<b>'+n(s.rem)+'</b></div></div>';
h+=ce?'<div class="row" style="margin-top:8px"><span class="mut">'+t('wl')+'</span><input id="wg" type="number" inputmode="decimal" value="'+w.wage+'" style="max-width:110px"><button onclick="setWage()">'+t('up')+'</button></div></div>':'<div class="mut" style="margin-top:8px">'+t('wl')+' '+n(w.wage)+'</div></div>';
h+='<div class="card"><h2>'+t('at')+'</h2><div class="grid">';
t('wd').forEach(function(x){h+='<div class="hd">'+x+'</div>'});
for(var e=0;e<first;e++)h+='<div></div>';
for(var j=1;j<=dim;j++){var st=S.att[w.id+'|'+mon+'-'+String(j).padStart(2,'0')]||'';h+='<div class="d '+st+'"'+(ce?' onclick="tap('+j+')"':'')+'>'+j+'</div>'}
h+='</div><div class="leg">🟩 '+t('pr')+' · 🟧 '+t('hf')+' · 🟥 '+t('ab')+'</div></div>';
var advs=S.adv.filter(function(x){return x.w===w.id});
h+='<div class="card"><div class="row sp"><h2>'+t('adt')+'</h2>'+(ce?'<button class="p" onclick="showAdv=!showAdv;render()">'+t('aa')+'</button>':'')+'</div>';
if(showAdv&&ce)h+='<div class="row"><input id="aa" type="number" inputmode="decimal" placeholder="'+t('am')+'"><input id="ad" type="date" value="'+today()+'"><input id="an" placeholder="'+t('nt')+'"><button class="p" onclick="addAdv()">'+t('sv')+'</button></div>';
if(!advs.length)h+='<div class="mut">'+t('na')+'</div>';
advs.sort(function(a,b){return a.date<b.date?-1:1}).forEach(function(x){h+='<div class="li row sp"><span><b>'+n(x.amt)+'</b> <span class="mut">'+x.date+(x.note?' · '+esc(x.note):'')+'</span></span>'+(ce?'<button onclick="delAdv(\''+x.id+'\')">'+t('dl')+'</button>':'')+'</div>'});
h+='</div>';
show(h)}
boot();
</script>
</body>
</html>
