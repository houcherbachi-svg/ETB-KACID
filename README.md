
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#101827">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>ETB KACID</title>
<style>
:root{--bg:#f3f5f8;--card:#fff;--ink:#172033;--muted:#667085;--line:#e5e9f0;--blue:#2563eb;--green:#16834a;--red:#d92d20}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px -apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{background:#101827;color:white;padding:18px max(16px,env(safe-area-inset-left));position:sticky;top:0;z-index:3}
header h1{margin:0;font-size:21px}
header small{color:#c5ccda}
main{max-width:1000px;margin:auto;padding:16px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:15px;margin:12px 0;box-shadow:0 2px 8px #10182808}
h2{font-size:17px;margin:0 0 12px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:10px}
label{display:block;color:var(--muted);font-size:13px;margin:8px 0 4px}
input,select,textarea{width:100%;padding:11px;border:1px solid var(--line);border-radius:9px;background:white;color:var(--ink);font:inherit}
button{border:0;border-radius:9px;padding:11px 14px;background:#e8efff;color:#1746a2;font:600 14px inherit;cursor:pointer;margin:4px 3px 4px 0;min-height:40px}
button.primary{background:var(--blue);color:white}
button.danger{background:#fee4e2;color:var(--red)}
button:disabled{opacity:.45}
nav{display:flex;gap:6px;overflow:auto;margin:10px 0}
nav button{white-space:nowrap}
nav button.active{background:#101827;color:white}
.hidden{display:none!important}
.muted{color:var(--muted)}
.status{padding:10px;border-radius:9px;background:#eef4ff;margin:10px 0;white-space:pre-wrap}
table{border-collapse:collapse;width:100%;font-size:13px;min-width:520px}
th,td{padding:9px;border-bottom:1px solid var(--line);text-align:left}
th{color:var(--muted);font-weight:600}
.tablewrap{overflow:auto}
.pill{display:inline-block;padding:4px 8px;border-radius:20px;background:#edf2f7;font-size:12px}
.day{min-width:34px;padding:7px 4px;margin:1px;font-size:12px}
.p{background:#d1fadf;color:#05603a}
.h{background:#fef0c7;color:#93370d}
.a{background:#fee4e2;color:#b42318}
.actions{display:flex;flex-wrap:wrap;gap:4px}
.right{float:right}
@media(prefers-color-scheme:dark){
:root{--bg:#101318;--card:#1b2029;--ink:#f1f4f9;--muted:#a0a9b8;--line:#333b48}
input,select,textarea{background:#111722;color:#fff}
header{background:#090d14}
}
.modal{position:fixed;inset:0;background:#0008;display:flex;align-items:center;justify-content:center;padding:16px;z-index:20}
.modal .box{background:var(--card);color:var(--ink);border-radius:14px;padding:18px;max-width:420px;width:100%;box-shadow:0 10px 30px #0006}
.modal .box p{margin:12px 0;font-weight:600}
</style>
</head>
<body>
<header>
<h1>ETB KACID</h1>
<small id="who">Gestion du personnel et des paiements</small>
</header>
<main>
<section id="login" class="card">
<h2>Connexion</h2>
<div class="grid">
<div><label>Adresse e-mail</label><input id="email" type="email" autocomplete="username"></div>
<div><label>Mot de passe</label><input id="password" type="password" autocomplete="current-password"></div>
</div>
<button class="primary" id="loginBtn">Se connecter</button>
<div id="loginMsg" class="status">Configurez Firebase avant la première connexion.</div>
</section>

<section id="app" class="hidden">
<div class="card">
<span id="role" class="pill"></span>
<button id="logout" class="right">Déconnexion</button>
<div id="notice" class="muted"></div>
</div>

<nav id="tabs">
<button data-tab="workers" class="active">Ouvriers</button>
<button data-tab="calendar">Calendrier</button>
<button data-tab="advances">Avances</button>
<button data-tab="summary">Résumé</button>
<button data-tab="admin" id="adminTab" class="hidden">Administration</button>
</nav>

<section id="workers" class="tab card">
<h2>Ouvriers</h2>
<div id="workerForm" class="grid">
<div><label>Nom complet</label><input id="wname"></div>
<div><label>Salaire journalier</label><input id="wrate" type="number" min="0" step="0.01"></div>
</div>
<button class="primary" id="addWorker">Ajouter un ouvrier</button>
<button class="danger" id="delWorkerBtn">Supprimer un employé</button>
<div class="tablewrap">
<table>
<thead><tr><th>Nom</th><th>Salaire / jour</th><th>Action</th></tr></thead>
<tbody id="workerRows"></tbody>
</table>
</div>
</section>

<section id="calendar" class="tab card hidden">
<h2>Calendrier mensuel</h2>
<div class="grid">
<div><label>Mois</label><input type="month" id="month"></div>
<div><label>Ouvrier</label><select id="calWorker"></select></div>
</div>
<p class="muted">Touchez chaque jour pour faire défiler : Présent → Demi-journée → Absent → Non défini.</p>
<div class="tablewrap">
<table>
<thead><tr id="calHead"></tr></thead>
<tbody id="calBody"></tbody>
</table>
</div>
</section>

<section id="advances" class="tab card hidden">
<h2>Avances / sommes reçues</h2>
<div class="grid">
<div><label>Ouvrier</label><select id="advWorker"></select></div>
<div><label>Montant</label><input id="advAmount" type="number" min="0" step=".01"></div>
<div><label>Date</label><input id="advDate" type="date"></div>
<div><label>Note</label><input id="advNote"></div>
</div>
<button class="primary" id="addAdvance">Enregistrer l'avance</button>
<div class="tablewrap">
<table>
<thead><tr><th>Date</th><th>Ouvrier</th><th>Montant</th><th>Note</th><th></th></tr></thead>
<tbody id="advanceRows"></tbody>
</table>
</div>
</section>

<section id="summary" class="tab card hidden">
<h2>Résumé mensuel</h2>
<label>Mois</label>
<input id="sumMonth" type="month">
<div class="tablewrap">
<table>
<thead><tr><th>Ouvrier</th><th>Jours</th><th>Gagné</th><th>Avances</th><th>Reste</th></tr></thead>
<tbody id="sumRows"></tbody>
</table>
</div>
</section>

<section id="admin" class="tab card hidden">
<h2>Administration des comptes</h2>
<p>Le compte administrateur principal est identifié par son UID dans les règles Firestore. Pour créer un compte, ajoutez d'abord l'utilisateur dans Firebase Authentication, puis renseignez son UID et son rôle ici.</p>
<div class="grid">
<div><label>UID utilisateur</label><input id="newUid"></div>
<div><label>Adresse e-mail</label><input id="newUserEmail" type="email"></div>
<div>
<label>Rôle</label>
<select id="newRole">
<option value="responsable">Responsable</option>
<option value="consultation">Consultation</option>
</select>
</div>
</div>
<button class="primary" id="saveUser">Enregistrer / modifier le rôle</button>
<div class="tablewrap">
<table>
<thead><tr><th>E-mail</th><th>UID</th><th>Rôle</th></tr></thead>
<tbody id="userRows"></tbody>
</table>
</div>
<p class="muted">Limites prévues : 5 Responsables et 10 comptes au total. La création des comptes Auth et l'application stricte des quotas doivent être contrôlées côté serveur (Cloud Functions ou procédure administrateur), pas par un simple formulaire HTML.</p>
</section>
</section>
</main>

<div id="delModal" class="modal hidden">
<div class="box">
<label>Employé</label>
<select id="delSelect"></select>
<p>Êtes-vous sûr de vouloir supprimer cet employé ?</p>
<div class="actions">
<button class="danger" id="delConfirm">Supprimer</button>
<button id="delCancel">Annuler</button>
</div>
</div>
</div>

<script>
const FB_CONFIG = {
 apiKey: "AIzaSyB86JSv3ZLrdGwDhNT9H5OLA5aGo6VX1w8",
 authDomain: "etb-kacid.firebaseapp.com",
 projectId: "etb-kacid",
 storageBucket: "etb-kacid.firebasestorage.app",
 messagingSenderId: "248057933566",
 appId: "1:248057933566:web:7467b0cd1c3b72d5027faf",
 measurementId: "G-Y4LTEMQNK0"
};

const ADMIN_UID="YuPk8okVWHbxeQxPp7fDpaY0Bgv1";
const $=s=>document.querySelector(s);
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

let auth=null,db=null,user=null,role="consultation",workers=[],days=[],advances=[],users=[],busy=false;

const monthNow=()=>new Date().toISOString().slice(0,7);
$("#month").value=monthNow();
$("#sumMonth").value=monthNow();
$("#advDate").value=new Date().toISOString().slice(0,10);

function msg(t){$("#loginMsg").textContent=t}
function canEdit(){return role==="admin"||role==="responsable"}
function checkConfig(){return FB_CONFIG.apiKey&&!FB_CONFIG.apiKey.includes("PASTE")&&FB_CONFIG.appId&&!FB_CONFIG.appId.includes("PASTE")}

function loadSdk(){
return new Promise((resolve,reject)=>{
let s=document.createElement("script");
s.src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js";
s.onload=()=>{
let a=document.createElement("script");
a.src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js";
a.onload=()=>{
let b=document.createElement("script");
b.src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js";
b.onload=resolve;
b.onerror=reject;
document.head.append(b)
};
a.onerror=reject;
document.head.append(a)
};
s.onerror=reject;
document.head.append(s)
})
}

async function init(){
if(!checkConfig()){msg("Configuration Firebase manquante.");return}
try{
await loadSdk();
firebase.initializeApp(FB_CONFIG);
auth=firebase.auth();
db=firebase.firestore();
auth.onAuthStateChanged(async u=>{
if(!u){
user=null;
$("#login").classList.remove("hidden");
$("#app").classList.add("hidden");
return
}
user=u;
await loadData()
})
}catch(e){msg("Erreur Firebase : "+e.message)}
}

async function loadData(){
try{
const p=await db.collection("users").doc(user.uid).get();
if(user.uid===ADMIN_UID)role="admin";
else if(p.exists&&p.data().active!==false)role=p.data().role||"consultation";
else throw new Error("Compte non autorisé ou désactivé.");

$("#login").classList.add("hidden");
$("#app").classList.remove("hidden");
$("#role").textContent=role==="admin"?"Administrateur":role==="responsable"?"Responsable":"Consultation";
$("#who").textContent=user.email||"";
$("#notice").textContent="Données partagées • "+user.email;
$("#adminTab").classList.toggle("hidden",role!=="admin");
$("#workerForm").classList.toggle("hidden",!canEdit());
$("#addWorker").classList.toggle("hidden",!canEdit());
$("#delWorkerBtn").classList.toggle("hidden",!canEdit());
await refresh()
}catch(e){
await auth.signOut();
msg(e.message)
}
}

async function refresh(){
const [w,d,a]=await Promise.all(["workers","attendance","advances"].map(c=>db.collection(c).get()));
workers=w.docs.map(x=>({id:x.id,...x.data()}));
days=d.docs.map(x=>({id:x.id,...x.data()}));
advances=a.docs.map(x=>({id:x.id,...x.data()}));
render()
}

function render(){
let wr=$("#workerRows");
wr.innerHTML=workers.map(w=>`<tr><td>${esc(w.name)}</td><td>${Number(w.rate||0).toFixed(2)}</td><td>${canEdit()?`<button class="danger" data-rmw="${esc(w.id)}">Supprimer</button>`:"—"}</td></tr>`).join("");

for(let id of ["calWorker","advWorker"]){
let el=$("#"+id),v=el.value;
el.innerHTML=workers.map(w=>`<option value="${esc(w.id)}">${esc(w.name)}</option>`).join("");
if(workers.some(w=>w.id===v))el.value=v
}

$("#advanceRows").innerHTML=advances.slice().sort((a,b)=>(b.date||"").localeCompare(a.date||"")).map(a=>{
let w=workers.find(x=>x.id===a.wid);
return `<tr><td>${esc(a.date)}</td><td>${esc(w?.name||"—")}</td><td>${Number(a.amount||0).toFixed(2)}</td><td>${esc(a.note||"")}</td><td>${canEdit()?`<button class="danger" data-rma="${esc(a.id)}">Supprimer</button>`:""}</td></tr>`
}).join("");

renderCalendar();
renderSummary();
loadUsers()
}

function daysInMonth(m){
let [y,mo]=m.split("-").map(Number);
return new Date(y,mo,0).getDate()
}

function dayDoc(wid,date){return days.find(x=>x.wid===wid&&x.date===date)}

function renderCalendar(){
let m=$("#month").value;
if(!m)return;
let n=daysInMonth(m);
$("#calHead").innerHTML="<th>Ouvrier</th>"+Array.from({length:n},(_,i)=>`<th>${i+1}</th>`).join("");
let wid=$("#calWorker").value;
let list=wid?workers.filter(w=>w.id===wid):workers;

$("#calBody").innerHTML=list.map(w=>"<tr><td>"+esc(w.name)+"</td>"+Array.from({length:n},(_,i)=>{
let date=m+"-"+String(i+1).padStart(2,"0");
let v=dayDoc(w.id,date)?.value||"";
let cl=v==="p"?"p":v==="h"?"h":v==="a"?"a":"";
return `<td><button class="day ${cl}" data-day="${esc(w.id)}|${date}">${v||"·"}</button></td>`
}).join("")+"</tr>").join("")
}

function renderSummary(){
let m=$("#sumMonth").value;
if(!m)return;
let start=m+"-01";
let end=m+"-"+String(daysInMonth(m)).padStart(2,"0");

$("#sumRows").innerHTML=workers.map(w=>{
let ds=days.filter(d=>d.wid===w.id&&d.date>=start&&d.date<=end);
let units=ds.reduce((s,d)=>s+(d.value==="p"?1:d.value==="h"?.5:0),0);
let earned=units*Number(w.rate||0);
let adv=advances.filter(a=>a.wid===w.id&&a.date>=start&&a.date<=end).reduce((s,a)=>s+Number(a.amount||0),0);
return `<tr><td>${esc(w.name)}</td><td>${units}</td><td>${earned.toFixed(2)}</td><td>${adv.toFixed(2)}</td><td>${(earned-adv).toFixed(2)}</td></tr>`
}).join("")
}

async function loadUsers(){
if(role!=="admin")return;
let s=await db.collection("users").get();
users=s.docs.map(d=>({uid:d.id,...d.data()}));
$("#userRows").innerHTML=users.map(u=>`<tr><td>${esc(u.email||"")}</td><td>${esc(u.uid)}</td><td>${esc(u.role||"")}</td></tr>`).join("")
}

$("#loginBtn").onclick=async()=>{
try{
msg("Connexion…");
if(!auth){await init();if(!auth)return}
await auth.signInWithEmailAndPassword($("#email").value.trim(),$("#password").value)
}catch(e){msg(e.message)}
};

$("#logout").onclick=()=>auth.signOut();

$("#addWorker").onclick=async()=>{
if(!canEdit())return;
let name=$("#wname").value.trim(),rate=Number($("#wrate").value);
if(!name||rate<0||!Number.isFinite(rate))return alert("Vérifiez le nom et le salaire.");
await db.collection("workers").add({name,rate,createdAt:firebase.firestore.FieldValue.serverTimestamp()});
$("#wname").value="";
$("#wrate").value="";
await refresh()
};

$("#addAdvance").onclick=async()=>{
if(!canEdit())return;
let wid=$("#advWorker").value,amount=Number($("#advAmount").value),date=$("#advDate").value;
if(!wid||amount<=0||!date)return alert("Complétez les champs.");
await db.collection("advances").add({wid,amount,date,note:$("#advNote").value.trim(),createdAt:firebase.firestore.FieldValue.serverTimestamp()});
$("#advAmount").value="";
$("#advNote").value="";
await refresh()
};

document.addEventListener("click",async e=>{
let b=e.target.closest("button");
if(!b)return;

if(b.dataset.tab){
document.querySelectorAll("nav button").forEach(x=>x.classList.toggle("active",x===b));
document.querySelectorAll(".tab").forEach(x=>x.classList.toggle("hidden",x.id!==b.dataset.tab))
}

if(b.dataset.day&&canEdit()){
let [wid,date]=b.dataset.day.split("|");
let old=dayDoc(wid,date);
let seq=["","p","h","a"];
let v=seq[(seq.indexOf(old?.value||"")+1)%4];
if(old)await db.collection("attendance").doc(old.id).delete();
if(v)await db.collection("attendance").add({wid,date,value:v,updatedBy:user.uid,updatedAt:firebase.firestore.FieldValue.serverTimestamp()});
await refresh()
}

if(b.dataset.rmw&&canEdit()&&confirm("Supprimer cet ouvrier et ses données associées ?")){
let wid=b.dataset.rmw;
let batch=db.batch();
for(let c of ["attendance","advances"]){
let q=await db.collection(c).where("wid","==",wid).get();
q.docs.forEach(d=>batch.delete(d.ref))
}
batch.delete(db.collection("workers").doc(wid));
await batch.commit();
await refresh()
}

if(b.dataset.rma&&canEdit()&&confirm("Supprimer cette avance ?")){
await db.collection("advances").doc(b.dataset.rma).delete();
await refresh()
}
});

$("#month").onchange=renderCalendar;
$("#calWorker").onchange=renderCalendar;
$("#sumMonth").onchange=renderSummary;

$("#saveUser").onclick=async()=>{
if(role!=="admin")return;
let uid=$("#newUid").value.trim(),email=$("#newUserEmail").value.trim(),r=$("#newRole").value;
if(!uid||!email)return alert("UID et e-mail obligatoires.");
let s=await db.collection("users").get();
let responsables=s.docs.filter(d=>d.id!==uid&&d.data().role==="responsable"&&d.data().active!==false).length;
if(r==="responsable"&&responsables>=5)return alert("Limite de 5 Responsables atteinte.");
if(s.size>=10&&!s.docs.some(d=>d.id===uid))return alert("Limite de 10 utilisateurs atteinte.");
await db.collection("users").doc(uid).set({email,role:r,active:true,updatedAt:firebase.firestore.FieldValue.serverTimestamp()},{merge:true});
$("#newUid").value="";
$("#newUserEmail").value="";
await loadUsers();
alert("Rôle enregistré. Le compte doit déjà exister dans Firebase Authentication.")
};

init();

$("#delWorkerBtn").onclick=()=>{
if(!canEdit()||!workers.length)return;
$("#delSelect").innerHTML=workers.map(w=>`<option value="${esc(w.id)}">${esc(w.name)}</option>`).join("");
$("#delModal").classList.remove("hidden")
};

$("#delCancel").onclick=()=>$("#delModal").classList.add("hidden");

$("#delConfirm").onclick=async()=>{
if(!canEdit())return;
let wid=$("#delSelect").value;
if(!wid||!workers.some(w=>w.id===wid))return;
let b=$("#delConfirm");
b.disabled=true;
try{
let batch=db.batch();
for(let c of ["attendance","advances"]){
let q=await db.collection(c).where("wid","==",wid).get();
q.docs.forEach(d=>batch.delete(d.ref))
}
batch.delete(db.collection("workers").doc(wid));
await batch.commit();
$("#delModal").classList.add("hidden");
await refresh()
}catch(e){alert("Erreur : "+e.message)}
finally{b.disabled=false}
};
</script>
</body>
</html>
