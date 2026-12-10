# Audit report template

The HTML below is the template of the audit report. The `audit` skill copies it into the report file and
sets the `REPORT` constant; the schema is in the comment at the top.

~~~~html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Tenant audit report</title>
<!--
  Template of the audit report. Set the REPORT constant in the script below to the report as JSON, nothing else, with every "<" written as \u003c so that "</script>" in a value cannot close the script.
  {
    "generated": "2026-12-09",
    "tenants": [{
      "id": "tenant-id", "name": "Display name", "environment": "prod",
      "status": "active", "purpose": "production",
      "rulesets": ["general", "security"], "notApplicable": ["extensions-cegid-y2"],
      "results": [{"id": "SEC-1", "name": "…", "status": "PASS", "notes": ""}],
      "questions": [{"id": "SEC-3", "question": "…"}],
      "manual": [{"id": "SEC-4", "name": "…", "action": "…"}]
    }]
  }
  Several tenants make one comparison report. Statuses: PASS FAILED WARNING INFORMATIONAL BLOCKED SKIP.
-->
<style>
:root{--bg:#fafaf9;--fg:#1c1917;--mut:#78716c;--line:#e7e5e4;--card:#fff;--acc:#4f46e5;
--PASS:#15803d;--FAILED:#b91c1c;--WARNING:#b45309;--INFORMATIONAL:#0369a1;--BLOCKED:#7e22ce;--SKIP:#57534e}
@media(prefers-color-scheme:dark){:root{--bg:#1c1917;--fg:#f5f5f4;--mut:#a8a29e;--line:#3a3532;--card:#262220;--acc:#a5b4fc;
--PASS:#4ade80;--FAILED:#f87171;--WARNING:#fbbf24;--INFORMATIONAL:#38bdf8;--BLOCKED:#c084fc;--SKIP:#a8a29e}}
*{box-sizing:border-box}body{margin:0;font:15px/1.5 system-ui,-apple-system,Segoe UI,sans-serif;background:var(--bg);color:var(--fg)}
.wrap{max-width:1150px;margin:0 auto;padding:28px 20px 80px}
h1{font-size:26px;margin:0}h2{font-size:19px;margin:30px 0 10px}.sub{color:var(--mut);margin:4px 0 0}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:14px;margin-top:20px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:16px}
.card h3{margin:0;font-size:17px}.card .meta{color:var(--mut);font-size:13px;margin:2px 0 10px}
.verdict{display:inline-block;font-weight:700;padding:2px 10px;border-radius:99px;border:1px solid currentColor;font-size:13px}
.verdict.ok{color:var(--PASS)}.verdict.ko{color:var(--FAILED)}
.counts{display:flex;flex-wrap:wrap;gap:6px;margin-top:12px}
.cnt{font-size:12px;padding:2px 9px;border-radius:99px;border:1px solid var(--line)}.cnt b{color:var(--c)}
.bar{display:flex;height:8px;border-radius:99px;overflow:hidden;margin-top:12px;background:var(--line)}.bar i{display:block;background:var(--c)}
.tools{position:sticky;top:0;z-index:2;background:var(--bg);padding:10px 0;border-bottom:1px solid var(--line);display:flex;gap:8px;flex-wrap:wrap;align-items:center}
input[type=search]{flex:1;min-width:200px;padding:8px 12px;border:1px solid var(--line);border-radius:8px;background:var(--card);color:var(--fg);font:inherit}
.chip{padding:5px 12px;border:1px solid var(--line);border-radius:99px;background:var(--card);color:var(--fg);cursor:pointer;font:inherit;font-size:13px}
.chip[aria-pressed=true]{background:var(--acc);color:#fff;border-color:var(--acc)}
table{width:100%;border-collapse:collapse;background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
th,td{text-align:left;padding:8px 10px;border-bottom:1px solid var(--line);vertical-align:top;font-size:14px}
th{font-size:12px;text-transform:uppercase;letter-spacing:.04em;color:var(--mut);background:var(--bg)}
tr:last-child td{border-bottom:0}.id{font:600 12px ui-monospace,monospace;color:var(--acc);white-space:nowrap}
.st{display:inline-block;font-size:11px;font-weight:700;padding:1px 8px;border-radius:99px;color:var(--c);border:1px solid var(--c);white-space:nowrap}
.note{color:var(--mut);font-size:13px;margin-top:3px;white-space:pre-wrap;word-break:break-word}
.grp td{background:var(--bg);font-weight:700;font-size:13px;color:var(--mut)}
.cols td.c,.cols th.c{text-align:center;width:120px}
ul.q{margin:0;padding-left:20px}ul.q li{margin:4px 0}
.empty{color:var(--mut);padding:24px 0}
@media print{.tools{display:none}body{background:#fff}}
</style>
</head>
<body>
<div class="wrap">
<h1 id="title">Tenant audit report</h1>
<p class="sub" id="sub"></p>
<div class="cards" id="cards"></div>
<div class="tools">
  <input type="search" id="q" placeholder="Search rules (id, name, notes)…" aria-label="Search rules">
  <span id="chips"></span>
</div>
<div id="main"></div>
<h2 id="qh" hidden>To confirm with a human</h2><div id="questions"></div>
</div>
<script>
const REPORT = null;

const ORDER=["FAILED","WARNING","BLOCKED","INFORMATIONAL","PASS","SKIP"];
const esc=s=>String(s==null?"":s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const st=s=>'<span class="st" style="--c:var(--'+s+')">'+s+'</span>';
const D=REPORT||{generated:"",tenants:[]};
const T=D.tenants;
const multi=T.length>1;
let filter="ALL",text="";
const $=id=>document.getElementById(id);

function counts(t){const c={};ORDER.forEach(s=>c[s]=0);t.results.forEach(r=>{c[r.status]=(c[r.status]||0)+1});return c}
function verdict(t){const c=counts(t);return c.FAILED===0&&c.BLOCKED===0&&t.results.length>c.SKIP&&!(t.manual&&t.manual.length)}
$("title").textContent=multi?"Tenant audit report":"Audit: "+(T[0]?T[0].name||T[0].id:"");
$("sub").textContent=T.map(t=>(t.name||t.id)+" ("+t.environment+")").join(" · ")+(D.generated?" — "+D.generated:"");
document.title=$("title").textContent;

$("cards").innerHTML=T.map(t=>{const c=counts(t),n=t.results.length||1,ok=verdict(t);
 return '<div class="card"><h3>'+esc(t.name||t.id)+'</h3><div class="meta">'+esc(t.id)+' · '+esc(t.environment)+' · '+esc(t.status||"")+' · '+esc(t.purpose||"")+'</div>'+
 '<span class="verdict '+(ok?"ok":"ko")+'">'+(ok?"READY":"NOT READY")+'</span>'+
 '<div class="bar">'+ORDER.map(s=>c[s]?'<i style="--c:var(--'+s+');width:'+(100*c[s]/n)+'%" title="'+s+' '+c[s]+'"></i>':"").join("")+'</div>'+
 '<div class="counts">'+ORDER.filter(s=>c[s]).map(s=>'<span class="cnt" style="--c:var(--'+s+')"><b>'+c[s]+'</b> '+s.toLowerCase()+'</span>').join("")+'</div>'+
 (t.notApplicable&&t.notApplicable.length?'<div class="meta" style="margin-top:10px">Not applicable: '+esc(t.notApplicable.join(", "))+'</div>':"")+'</div>';}).join("");

const present=ORDER.filter(s=>T.some(t=>t.results.some(r=>r.status===s)));
$("chips").innerHTML=['ALL'].concat(present).map(s=>'<button class="chip" data-s="'+s+'" aria-pressed="'+(s===filter)+'">'+(s==="ALL"?"All":s.toLowerCase())+'</button>').join(" ");
$("chips").addEventListener("click",e=>{const b=e.target.closest(".chip");if(!b)return;filter=b.dataset.s;[...$("chips").children].forEach(x=>x.setAttribute("aria-pressed",x===b));render()});
$("q").addEventListener("input",e=>{text=e.target.value.trim().toLowerCase();render()});

function prefix(id){return id.replace(/-\d+$/,"")}
function render(){
 const rows=new Map();
 T.forEach((t,ti)=>t.results.forEach(r=>{if(!rows.has(r.id))rows.set(r.id,{id:r.id,name:r.name,by:[]});rows.get(r.id).by[ti]=r}));
 const worst=r=>Math.min(...r.by.filter(Boolean).map(x=>ORDER.indexOf(x.status)));
 let list=[...rows.values()].filter(r=>{
  const hit=r.by.filter(Boolean);
  if(filter!=="ALL"&&!hit.some(x=>x.status===filter))return false;
  if(text&&!(r.id+" "+r.name+" "+hit.map(x=>x.notes).join(" ")).toLowerCase().includes(text))return false;return true});
 list.sort((a,b)=>worst(a)-worst(b)||a.id.localeCompare(b.id,undefined,{numeric:true}));
 if(!list.length){$("main").innerHTML='<p class="empty">No rule matches.</p>';return}
 let h='<table class="'+(multi?"cols":"")+'"><thead><tr><th>Rule</th>'+(multi?T.map(t=>'<th class="c">'+esc(t.name||t.id)+'</th>').join(""):'<th>Status</th><th>Notes</th>')+'</tr></thead><tbody>';
 let last="";
 for(const r of list){
  if(!filter||filter==="ALL"){}
  const p=prefix(r.id);
  if(p!==last&&false){h+='<tr class="grp"><td colspan="9">'+esc(p)+'</td></tr>';last=p}
  if(multi){
   h+='<tr><td><span class="id">'+esc(r.id)+'</span> '+esc(r.name)+
    r.by.map((x,i)=>x&&x.notes?'<div class="note"><b>'+esc(T[i].name||T[i].id)+':</b> '+esc(x.notes)+'</div>':"").join("")+'</td>'+
    T.map((t,i)=>'<td class="c">'+(r.by[i]?st(r.by[i].status):'<span class="note">—</span>')+'</td>').join("")+'</tr>';
  }else{
   const x=r.by[0];h+='<tr><td><span class="id">'+esc(r.id)+'</span> '+esc(r.name)+'</td><td>'+st(x.status)+'</td><td><div class="note" style="margin:0">'+esc(x.notes)+'</div></td></tr>';
  }
 }
 $("main").innerHTML=h+'</tbody></table>';
}
render();

const qs=[];T.forEach(t=>{(t.questions||[]).forEach(q=>qs.push({t,id:q.id,text:q.question}));(t.manual||[]).forEach(m=>qs.push({t,id:m.id,text:m.name+" — "+m.action}))});
if(qs.length){$("qh").hidden=false;$("questions").innerHTML='<ul class="q">'+qs.map(q=>'<li>'+(multi?'<b>'+esc(q.t.name||q.t.id)+'</b> · ':"")+'<span class="id">'+esc(q.id)+'</span> '+esc(q.text)+'</li>').join("")+'</ul>'}
</script>
</body>
</html>

~~~~
