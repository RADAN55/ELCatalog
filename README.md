<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Every Teacher Is a Language Teacher &middot; EL PD Module</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{--navy:#1E2761;--gold:#C9A227;--ink:#0E1330;--paper:#F1F3F8;--slate:#5B6486;--line:#D6DBE8;--correct:#1F6F5C;--incorrect:#A8412F;--owed:#B5761C;--display:'Fraunces',Georgia,serif;--body:'Inter',system-ui,-apple-system,sans-serif}
*{box-sizing:border-box}html,body{margin:0;padding:0}
body{background:var(--paper);color:var(--ink);font-family:var(--body);font-size:16px;line-height:1.6;-webkit-font-smoothing:antialiased}
.wrap{max-width:880px;margin:0 auto;padding:0 20px 80px}
.mast{background:var(--navy);color:#fff}.mh{max-width:880px;margin:0 auto;padding:24px 20px}
.bl{display:flex;align-items:center;gap:10px;font-size:11px;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);font-weight:600}
.bl .r{flex:1;height:1px;background:rgba(201,162,39,.4)}
h1{font-family:var(--display);font-weight:600;font-size:clamp(26px,5vw,40px);line-height:1.08;margin:12px 0 6px}
.sub{color:#B9C0DC;font-size:15px;margin:0;max-width:66ch}
.aud{display:flex;gap:8px;margin-top:14px;flex-wrap:wrap}
.aud span{font-size:11.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;border:1px solid rgba(255,255,255,.3);padding:4px 12px;border-radius:20px;color:#DDE1F2}
.progress{background:#fff;border:1px solid var(--line);margin-top:-24px;position:relative;z-index:2;box-shadow:0 2px 14px rgba(30,39,97,.07);padding:16px 20px}
.ph2{display:flex;justify-content:space-between;align-items:baseline;flex-wrap:wrap;gap:10px}
.pt{font-size:11px;letter-spacing:.15em;text-transform:uppercase;color:var(--slate);font-weight:700}
.pn{font-size:12.5px;color:var(--slate);font-variant-numeric:tabular-nums}
.steps{display:flex;gap:6px;margin-top:12px;flex-wrap:wrap}
.step{flex:1;min-width:100px;border:1px solid var(--line);padding:9px 11px;font-size:12px;font-weight:600;color:var(--slate);background:#FAFBFD;cursor:pointer;text-align:left;font-family:var(--body);border-radius:2px;transition:.15s}
.step:hover:not(:disabled){border-color:var(--navy);color:var(--navy)}
.step:disabled{opacity:.45;cursor:not-allowed}
.step.on{background:var(--navy);border-color:var(--navy);color:#fff}
.step.done{border-color:var(--gold);color:var(--ink)}
.step .n2{display:block;font-size:10px;letter-spacing:.1em;text-transform:uppercase;opacity:.7}
.step.done .n2::after{content:" \2713";color:var(--gold);font-weight:900}
.card{background:#fff;border:1px solid var(--line);padding:28px;margin-top:22px}
.eyebrow{font-size:11px;letter-spacing:.15em;text-transform:uppercase;color:var(--gold);font-weight:700;margin-bottom:8px}
h2{font-family:var(--display);font-size:clamp(22px,4vw,30px);font-weight:600;margin:0 0 14px;line-height:1.15}
h3{font-family:var(--display);font-size:19px;font-weight:600;margin:26px 0 8px}
p{margin:0 0 14px;font-size:15.5px}
p.lead{font-size:17px;line-height:1.65}
.callout{border-left:3px solid var(--gold);background:#FBF6E6;padding:14px 18px;margin:18px 0;font-size:14.5px}
.callout b{display:block;font-size:11px;letter-spacing:.13em;text-transform:uppercase;color:#8A6E12;margin-bottom:5px}
.law{border:1px solid var(--line);margin:16px 0;background:#FAFBFD;padding:15px 18px}
.law b{font-family:var(--display);font-size:16px;color:var(--navy)}
.law span{display:block;font-size:14px;color:var(--slate);margin-top:4px}
.btn{font-family:var(--body);font-size:14.5px;font-weight:600;padding:10px 20px;border:1px solid var(--navy);background:var(--navy);color:#fff;cursor:pointer;border-radius:2px;transition:.15s}
.btn:hover:not(:disabled){background:#161d4c}
.btn:disabled{opacity:.38;cursor:not-allowed}
.btn.g{background:transparent;color:var(--navy)}.btn.g:hover:not(:disabled){background:#EBEEF7}
.btn.y{background:var(--gold);border-color:var(--gold);color:#1A1B10}.btn.y:hover:not(:disabled){background:#b8931f}
.opts{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:9px}
.opt{display:flex;gap:12px;align-items:flex-start;width:100%;text-align:left;background:#fff;border:1px solid var(--line);padding:13px 15px;font-family:var(--body);font-size:15px;color:var(--ink);cursor:pointer;border-radius:2px}
.opt:hover:not(:disabled){border-color:var(--navy);background:#F6F7FC}
.opt:disabled{cursor:default}
.opt .mk{flex:none;width:23px;height:23px;border:1px solid var(--slate);border-radius:50%;display:grid;place-items:center;font-size:12px;font-weight:700;color:var(--slate)}
.opt.ri{border-color:var(--correct);background:#F1F8F5}.opt.ri .mk{background:var(--correct);border-color:var(--correct);color:#fff}
.opt.wr{border-color:var(--incorrect);background:#FDF4F2}.opt.wr .mk{background:var(--incorrect);border-color:var(--incorrect);color:#fff}
.fb{margin-top:14px;padding:13px 16px;border:1px solid var(--line);background:#F7F8FC;font-size:14.5px}
.fb b{font-size:11px;letter-spacing:.12em;text-transform:uppercase;font-weight:700;display:block;margin-bottom:5px}
.fb.ok{border-color:#BEDDD0;background:#F1F8F5}.fb.ok b{color:var(--correct)}
.fb.no{border-color:#E8C4BB;background:#FDF4F2}.fb.no b{color:var(--incorrect)}
.sort2{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin:16px 0}
@media(max-width:560px){.sort2{grid-template-columns:1fr}}
.bin{border:2px dashed var(--line);border-radius:3px;min-height:90px;padding:10px 12px;background:#FAFBFD}
.bin h4{margin:0 0 8px;font-size:11px;letter-spacing:.13em;text-transform:uppercase;color:var(--navy);font-weight:700}
.pool{display:flex;flex-wrap:wrap;gap:8px;margin:14px 0;padding:0;list-style:none}
.tag2{font-family:var(--body);font-size:13.5px;font-weight:600;padding:9px 14px;border:1px solid var(--line);background:#fff;border-radius:3px;cursor:pointer;color:var(--ink);text-align:left}
.tag2:hover:not(:disabled){border-color:var(--navy);background:#F0F3FB}
.tag2.ri{border-color:var(--correct);background:#F1F8F5;cursor:default}
.tag2.wr{border-color:var(--incorrect);background:#FDF4F2}
.bin .tag2{display:block;width:100%;margin-bottom:7px}
.scen{background:#F7F8FC;border-left:3px solid var(--navy);padding:16px 18px;margin:0 0 16px;font-size:15px;line-height:1.65}
.scen .who{font-weight:700;color:var(--navy)}
.score{display:flex;gap:1px;background:var(--line);border:1px solid var(--line);margin:18px 0}
.sc{background:#fff;padding:12px 14px;flex:1;text-align:center}
.sc b{display:block;font-family:var(--display);font-size:24px;font-weight:600;color:var(--navy)}
.sc span{font-size:10.5px;letter-spacing:.1em;text-transform:uppercase;color:var(--slate);font-weight:600}
.pg{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:24px;padding-top:18px;border-top:1px solid var(--line);flex-wrap:wrap}
.pg .st{font-size:12.5px;color:var(--slate)}.pg .st b{color:var(--owed)}
.gatemsg{font-size:13px;color:var(--owed);font-weight:600}
input[type=text]{font-family:var(--body);font-size:16px;padding:11px 14px;border:1px solid var(--line);border-radius:2px;width:100%;max-width:380px}
input[type=text]:focus{outline:2px solid var(--navy)}
.cert{border:3px double var(--gold);padding:40px 34px;text-align:center;background:#fff;margin:20px 0}
.cert .ce{font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--gold);font-weight:700}
.cert h2{font-size:32px;margin:12px 0 4px}
.cert .nm{font-family:var(--display);font-size:27px;font-weight:600;color:var(--navy);border-bottom:2px solid var(--line);display:inline-block;padding:0 26px 6px;margin:16px 0 10px;min-width:280px}
.cert p{font-size:14px;color:var(--slate);max-width:56ch;margin:0 auto 8px}
.cert .brand{margin-top:20px;font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);font-weight:700}
.figure{margin:0 0 18px;border:1px solid var(--line);background:#fff}
.figure svg{display:block;width:100%;height:auto}
.hidden{display:none!important}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}
@media print{.mast,.progress,.pg,.btn,.steps{display:none!important}.card{border:none;padding:0}body{background:#fff}}
</style></head><body>
<header class="mast"><div class="mh">
<div class="bl"><span>Many Voices &middot; One Storm</span><span class="r"></span><span>EL Publishing &middot; Professional Development</span></div>
<h1>Every Teacher Is a Language Teacher</h1>
<p class="sub">An interactive PD module on serving English learners in the general education and special education classroom. Six sections, about 45&ndash;60 minutes. Each section unlocks the next.</p>
<div class="aud"><span>General Education</span><span>Special Education</span><span>Interventionists</span><span>Administrators welcome</span></div>
</div></header>
<div class="wrap">
<section class="progress"><div class="ph2"><span class="pt">Your progress</span><span class="pn" id="pn"></span></div>
<div class="steps" id="steps"></div></section>
<main id="stage"></main>
</div>
<script>
var SECTIONS=[
{id:0,short:"Section 1",title:"Who Is Sitting in Your Room"},
{id:1,short:"Section 2",title:"The Law Is Not Optional"},
{id:2,short:"Section 3",title:"The LSP on Your Desk"},
{id:3,short:"Section 4",title:"Making Yourself Understood"},
{id:4,short:"Section 5",title:"Difference or Disability"},
{id:5,short:"Section 6",title:"The Gauntlet + Certificate"}];
var unlocked=1, done=[false,false,false,false,false,false], cur=0;
var totalQ=0,totalRight=0;
function $(i){return document.getElementById(i);}

/* small scene: classroom */
function classroomSVG(){return '<svg viewBox="0 0 700 240" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A classroom viewed from the front. Five students of different backgrounds sit at desks. One raises a hand. A teacher stands beside a whiteboard that has both words and a small diagram on it."><rect width="700" height="240" fill="#EFF2F9"/><rect y="176" width="700" height="64" fill="#DCE1EE"/><rect x="40" y="26" width="240" height="120" fill="#fff" stroke="#C3CAD9" stroke-width="3"/><g stroke="#5B6486" stroke-width="3" stroke-linecap="round"><line x1="58" y1="52" x2="180" y2="52"/><line x1="58" y1="72" x2="150" y2="72"/></g><circle cx="220" cy="100" r="22" fill="none" stroke="#C9A227" stroke-width="3"/><line x1="220" y1="78" x2="220" y2="122" stroke="#C9A227" stroke-width="3"/><g>'+[[360,"#2E7D8F",0,0],[450,"#C0673F",1,1],[540,"#6B8E6B",2,0],[630,"#5B6486",3,0],[405,"#C9A227",4,0]].map(function(s,i){var y=i===4?150:118;
var fig='<rect x="'+(s[0]-30)+'" y="'+(y+52)+'" width="60" height="9" rx="2" fill="#8E734A"/><rect x="'+(s[0]-26)+'" y="'+(y+61)+'" width="7" height="24" fill="#6B5537"/><rect x="'+(s[0]+19)+'" y="'+(y+61)+'" width="7" height="24" fill="#6B5537"/>';
fig+='<rect x="'+(s[0]-14)+'" y="'+(y+14)+'" width="28" height="34" rx="8" fill="'+s[1]+'"/>';
if(s[3])fig+='<rect x="'+(s[0]+12)+'" y="'+(y-16)+'" width="7" height="30" rx="3" fill="'+s[1]+'"/>';
fig+='<circle cx="'+s[0]+'" cy="'+y+'" r="11" fill="'+["#C68642","#8D5524","#E0AC69","#7A4A21","#F0C297"][s[2]]+'"/><path d="M'+(s[0]-11)+' '+(y-2)+' a11 11 0 0 1 22 0 z" fill="#241F2B"/>';
return fig;}).join("")+'</g><g><rect x="118" y="168" width="8" height="26" rx="2" fill="#39406B"/><rect x="132" y="168" width="8" height="26" rx="2" fill="#39406B"/><rect x="112" y="132" width="34" height="40" rx="9" fill="#1E2761"/><rect x="140" y="136" width="8" height="20" rx="4" fill="#1E2761"/><circle cx="129" cy="120" r="12" fill="#8D5524"/><path d="M117 118 a12 12 0 0 1 24 0 z" fill="#241F2B"/></g></svg>';}

/* ---------- generic MC ---------- */
function mc(list,idPrefix){
  return list.map(function(q,qi){
    return '<div class="qblock" data-q="'+idPrefix+qi+'"><h3>'+q.q+'</h3><ul class="opts">'
      +q.o.map(function(o,oi){return '<li><button class="opt" data-qp="'+idPrefix+qi+'" data-o="'+oi+'"><span class="mk">'+"ABCD"[oi]+'</span><span>'+o+'</span></button></li>';}).join("")
      +'</ul><div class="fb hidden" id="fb'+idPrefix+qi+'"></div></div>';
  }).join("");
}
function wireMC(list,idPrefix,onAll){
  var got={};
  list.forEach(function(q,qi){
    Array.prototype.slice.call(document.querySelectorAll('[data-qp="'+idPrefix+qi+'"]')).forEach(function(b){
      b.onclick=function(){
        if(got[qi]!==undefined)return;
        var pick=+b.getAttribute("data-o"),ok=pick===q.a;
        got[qi]=ok; totalQ++; if(ok)totalRight++;
        Array.prototype.slice.call(document.querySelectorAll('[data-qp="'+idPrefix+qi+'"]')).forEach(function(o){
          o.disabled=true;var oi=+o.getAttribute("data-o");
          if(oi===q.a)o.classList.add("ri"); else if(oi===pick)o.classList.add("wr");});
        var fb=$("fb"+idPrefix+qi);fb.classList.remove("hidden");
        fb.className="fb "+(ok?"ok":"no");
        fb.innerHTML="<b>"+(ok?"Right":"Not quite")+"</b>"+q.w;
        if(Object.keys(got).length===list.length)onAll(Object.keys(got).filter(function(k){return got[k];}).length,list.length);
      };
    });
  });
}
/* ---------- generic two-bin sort ---------- */
function sortHTML(items,binA,binB){
  return '<div class="sort2"><div class="bin" id="binA"><h4>'+binA+'</h4></div><div class="bin" id="binB"><h4>'+binB+'</h4></div></div>'
   +'<p style="font-size:13.5px;color:var(--slate)">Tap a card, then tap the bin it belongs in. Wrong placements bounce back.</p>'
   +'<ul class="pool" id="pool">'+items.map(function(it,i){return '<li><button class="tag2" data-i="'+i+'">'+it.t+'</button></li>';}).join("")+'</ul>'
   +'<div class="fb hidden" id="sortfb"></div>';
}
function wireSort(items,onDone){
  var sel=null,placed=0,wrong=0;
  function arm(){
    Array.prototype.slice.call(document.querySelectorAll('#pool .tag2')).forEach(function(b){
      b.onclick=function(){
        Array.prototype.slice.call(document.querySelectorAll('#pool .tag2')).forEach(function(o){o.style.outline="";});
        sel=+b.getAttribute("data-i"); b.style.outline="2px solid var(--gold)";
      };});
    [["binA","A"],["binB","B"]].forEach(function(pair){
      $(pair[0]).onclick=function(){
        if(sel===null)return;
        var it=items[sel], right=it.bin===pair[1];
        var btn=document.querySelector('#pool .tag2[data-i="'+sel+'"]');
        totalQ++;
        if(right){totalRight++;placed++;
          btn.parentNode.removeChild(btn);
          var c=document.createElement("button");c.className="tag2 ri";c.disabled=true;c.innerHTML=it.t+" \u2713";
          $(pair[0]).appendChild(c);
          if(placed===items.length){var fb=$("sortfb");fb.classList.remove("hidden");
            fb.className="fb ok";fb.innerHTML="<b>All sorted</b>"+ (wrong? wrong+" bounced back before landing \u2014 worth rereading those." : "Every card landed on the first try.");
            onDone(items.length-wrong,items.length);}
        }else{wrong++;btn.classList.add("wr");
          setTimeout(function(){btn.classList.remove("wr");},700);
          var fb=$("sortfb");fb.classList.remove("hidden");fb.className="fb no";
          fb.innerHTML="<b>Bounce</b>"+it.why;}
        sel=null;
        Array.prototype.slice.call(document.querySelectorAll('#pool .tag2')).forEach(function(o){o.style.outline="";});
      };});
  }
  arm();
}
/* ---------- section chrome ---------- */
function chrome(){
  $("pn").textContent=done.filter(Boolean).length+" of 6 sections complete";
  var s=$("steps");s.innerHTML="";
  SECTIONS.forEach(function(sec,i){
    var b=document.createElement("button");b.className="step"+(i===cur?" on":"")+(done[i]?" done":"");
    b.disabled=i>=unlocked;
    b.innerHTML='<span class="n2">'+sec.short+'</span>'+sec.title;
    b.onclick=function(){cur=i;render();window.scrollTo(0,0);};
    s.appendChild(b);
  });
}
function gate(secIdx,earned,possible,need){
  var ok=earned>=need;
  if(ok&&!done[secIdx]){done[secIdx]=true;if(unlocked<secIdx+2)unlocked=secIdx+2;}
  var pgst=document.querySelector(".pg .st");
  var nb=$("nextbtn");
  if(nb){nb.disabled=!ok;
    var rb=$("retrybtn");
    if(pgst)pgst.innerHTML=ok?("Section complete \u2014 "+earned+" of "+possible+".")
      :('<span class="gatemsg">'+earned+' of '+possible+' \u2014 you need '+need+'. Reread the section, then try again.</span>');
    if(rb){rb.classList.toggle("hidden",ok);
      rb.onclick=function(){render();window.scrollTo(0,0);};}}
  chrome();
}
function pgHTML(secIdx,label){
  return '<div class="pg"><span class="st">Answer the checks to unlock the next section.</span>'
   +'<span><button class="btn g hidden" id="retrybtn" style="margin-right:8px">Try this section again</button>'
   +'<button class="btn" id="nextbtn" disabled>'+(label||"Next section \u2192")+'</button></span></div>';
}
function wireNext(secIdx){
  $("nextbtn").onclick=function(){cur=secIdx+1;render();window.scrollTo(0,0);};
}
function paint(h){$("stage").innerHTML='<div class="card">'+h+'</div>';}

/* =============== SECTION 1 =============== */
function s0(){
  var quiz=[
   {q:"An EL student is silent for most of class in September. The most likely explanation is \u2014",
    o:["A processing disorder that needs referral","The silent period \u2014 a normal receptive stage of second-language acquisition","Defiance or disengagement","Lack of prior schooling"],a:1,
    w:"A silent period of weeks to months is a documented, normal stage. New language learners understand far more than they produce. Referral talk in September, based on silence alone, is premature by definition."},
   {q:"A student speaks fluent playground English with friends but struggles with the textbook. This is \u2014",
    o:["Evidence the student is lazy","Evidence the EL label is wrong","The BICS/CALP gap: social language arrives in 1\u20133 years, academic language takes 5\u20137","A hearing issue"],a:2,
    w:"Conversational fluency (BICS) and academic language proficiency (CALP) develop on different clocks. Hallway fluency tells you almost nothing about whether the student can parse a science textbook. This single misunderstanding causes more bad referrals and bad grades than any other."},
   {q:"A student uses Spanish with a partner to work out a math problem, then answers in English. You should \u2014",
    o:["Redirect them to English only","Recognize it as translanguaging \u2014 using their full language system to reach the content","Separate the partners","Report it to the EL teacher as avoidance"],a:1,
    w:"The first language is a tool, not an obstacle. Students who process new content through their strongest language and produce in English are doing exactly what research says works. English-only mandates in group work slow content learning without speeding English."}];
  paint('<div class="eyebrow">Section 1 of 6</div><h2>Who Is Sitting in Your Room</h2>'
   +'<figure class="figure">'+classroomSVG()+'</figure>'
   +'<p class="lead">An English learner is not a type of student. It is a phase of a student\u2019s education \u2014 and the students inside that phase differ from each other more than they differ from the rest of your roster.</p>'
   +'<p>Some were reading above grade level in another language last year. Some have interrupted schooling and are learning to hold a pencil and the past tense in the same semester. Some were born here and have never lived anywhere else. What they share is exactly one thing: an assessment said they are still acquiring English. Everything else is individual.</p>'
   +'<div class="callout"><b>The number that matters</b>Research consistently finds academic English takes <strong>5 to 7 years</strong> to reach grade-level peers \u2014 and conversational English arrives in 1 to 3. That gap between how a student <em>sounds</em> and what a textbook <em>demands</em> is where most misjudgments happen, in both directions: gen ed teachers who think fluent hallway English means the student no longer needs support, and referrals to special education for what is actually normal acquisition.</p></div>'
   +'<h3>Check yourself</h3>'+mc(quiz,"s0q")
   +pgHTML(0));
  wireMC(quiz,"s0q",function(right,total){gate(0,right,total,2);});
  wireNext(0);
}
/* =============== SECTION 2 =============== */
function s1(){
  var cases=[
   {t:"A district gives ELs the same materials, same teachers, same everything \u2014 and calls it equal.",bin:"A",
    why:"This is exactly what Lau v. Nichols struck down. Identical treatment of students who cannot yet access the language of instruction is not equal treatment."},
   {t:"A school requires proof of immigration status to enroll a child.",bin:"B",
    why:"Plyler v. Doe: every child has the right to K\u201312 public education regardless of immigration status. Schools may not ask, require, or chill enrollment."},
   {t:"A district has an EL program on paper but never checks whether students actually exit it.",bin:"A",
    why:"Casta\u00f1eda prong three: a program must be evaluated and must actually work. A binder is not a program."},
   {t:"A teacher refuses to provide LSP accommodations because \u201cit isn\u2019t fair to the other kids.\u201d",bin:"A",
    why:"Accommodations on a Language Service Plan are a legal obligation under Title VI and the EEOA, not a favor. Fairness means each student gets what they need to access instruction \u2014 not that everyone gets the same thing."},
   {t:"A school sends IEP meeting notices to a Spanish-speaking family in English only.",bin:"B",
    why:"Federal law requires communication with families in a language they understand \u2014 for enrollment, discipline, special education, everything consequential."},
   {t:"An EL is excluded from an honors class solely because of English proficiency level.",bin:"A",
    why:"EL status limits which supports a student receives \u2014 never which content they may access. Blanket exclusion from advanced coursework is a civil-rights problem."}];
  paint('<div class="eyebrow">Section 2 of 6</div><h2>The Law Is Not Optional</h2>'
   +'<p class="lead">You do not need to be a lawyer. You need to know four names and one idea: serving ELs is a civil-rights obligation on <em>the school</em> \u2014 which means on every teacher in it, not just the one with ESL in her title.</p>'
   +'<div class="law"><b>Lau v. Nichols (1974)</b><span>Same books and same seats are not equal education for a child who cannot yet understand the language of instruction. Schools must take affirmative steps.</span></div>'
   +'<div class="law"><b>Equal Educational Opportunity Act (1974)</b><span>Codified Lau into statute: districts must act to overcome language barriers that impede participation.</span></div>'
   +'<div class="law"><b>Casta\u00f1eda v. Pickard (1981)</b><span>The three-prong test every EL program must pass: (1) based on sound theory, (2) actually resourced and implemented, (3) evaluated and working. Paper compliance fails prong two and three.</span></div>'
   +'<div class="law"><b>Plyler v. Doe (1982)</b><span>Every child gets K\u201312 public education regardless of immigration status. No status questions at enrollment, ever.</span></div>'
   +'<div class="callout"><b>Why this lands on you</b>When an EL sits in your fourth period, the district\u2019s legal obligation walks in with them. The accommodations on their plan are how the district complies with federal law <em>inside your room</em>. A teacher who quietly skips them isn\u2019t exercising professional judgment \u2014 they are creating district liability and, more to the point, denying a kid access to the lesson.</div>'
   +'<h3>Sort the situations</h3>'
   +'<p>Which principle does each situation violate?</p>'
   +sortHTML(cases,"Lau / Casta\u00f1eda / EEOA \u2014 program & access","Plyler / family rights \u2014 enrollment & communication")
   +pgHTML(1));
  wireSort(cases,function(right,total){gate(1,right,total,4);});
  wireNext(1);
}
/* =============== SECTION 3 =============== */
function s2(){
  var quiz=[
   {q:"Marisol\u2019s LSP lists \u201cextended time\u201d and \u201cbilingual glossary\u201d for assessments. Your unit test is Friday. What does the plan require?",
    o:["Offer the supports if she asks for them","Provide both, on Friday, without her having to ask","Provide them only on state tests","Check with her parents first"],a:1,
    w:"An LSP accommodation is not on-request. The adult provides it; the student should never have to negotiate for access in front of peers. If she declines it, note that \u2014 but the offer must be automatic."},
   {q:"A colleague says: \u201cI don\u2019t simplify my tests. College won\u2019t simplify for them.\u201d The best response is \u2014",
    o:["He has a point \u2014 rigor matters","Accommodations lower the language barrier, not the content bar. A word bank on a biology test measures more biology, not less","He should take it up with the EL teacher","ELs should be in a different class"],a:1,
    w:"This is the central confusion. Simplifying the <em>language load</em> \u2014 sentence frames, glossaries, extended time \u2014 lets the test measure what it claims to measure: the content. A biology test that is really a reading test in disguise produces a grade that means nothing."},
   {q:"You gave the accommodation and Diego still failed. What is the honest reading?",
    o:["The accommodation doesn\u2019t work; stop it","Accommodations are access, not a guarantee \u2014 now look at instruction, the assessment itself, and what he does know","He needs a special education referral","He is not trying"],a:1,
    w:"Accommodations remove a barrier; they don\u2019t install knowledge. A failure <em>with</em> supports in place tells you something real \u2014 and the next questions are about your instruction and his actual content gaps, not about abandoning the plan."},
   {q:"Where should a gen ed teacher\u2019s copy of each EL student\u2019s accommodations live?",
    o:["In the EL teacher\u2019s files, available on request","Wherever your lesson plans live \u2014 visible at the moment you build the test, not discovered after you grade it","In the cumulative folder in the office","Memorized"],a:1,
    w:"Compliance fails at the moment of design, not the moment of grading. If the accommodations aren\u2019t in front of you when you write Friday\u2019s test, they won\u2019t be in the test. Keep the list where the planning happens."}];
  paint('<div class="eyebrow">Section 3 of 6</div><h2>The LSP on Your Desk</h2>'
   +'<p class="lead">Every identified EL has a plan \u2014 in Mississippi, a Language Service Plan. It is short. It names the student\u2019s proficiency level by domain and lists the accommodations they receive in <em>your</em> class. It is the single most ignored document in most buildings.</p>'
   +'<h3>What accommodations actually are</h3>'
   +'<p>They fall into a few families: <strong>time</strong> (extended time, chunked deadlines), <strong>language load</strong> (bilingual glossary, simplified directions, word banks, sentence frames), <strong>presentation</strong> (read-aloud of directions, visuals paired with text, notes provided), and <strong>response</strong> (oral answers accepted, reduced writing volume with the same content demand). None of them touch the content standard. All of them touch the language wrapped around it.</p>'
   +'<div class="callout"><b>The one-sentence version</b>Accommodations change how a student <em>reaches</em> the bar and how they <em>show</em> they cleared it \u2014 never where the bar is.</div>'
   +'<h3>Check yourself</h3>'+mc(quiz,"s2q")
   +pgHTML(2));
  wireMC(quiz,"s2q",function(r,t){gate(2,r,t,3);});
  wireNext(2);
}
/* =============== SECTION 4 =============== */
function s3(){
  var items=[
   {t:"Speak louder when they don\u2019t understand",bin:"B",why:"Volume is not the barrier; the language is. Rephrase with simpler sentence structure instead \u2014 same content, shorter clauses."},
   {t:"Pair every key term with a visual, gesture, or object",bin:"A",why:""},
   {t:"Give directions orally only, once",bin:"B",why:"Oral-only directions vanish instantly for a learner processing in a second language. Say them, show them, and leave them posted."},
   {t:"Sentence frames for discussion: \u201cI disagree because\u2026\u201d",bin:"A",why:""},
   {t:"Wait 5+ seconds after asking a question",bin:"A",why:""},
   {t:"Round-robin cold-call reading aloud",bin:"B",why:"Public cold-call reading is high threat and low value for a language learner. Let students rehearse with a partner first, or give the passage in advance."},
   {t:"Preview 3\u20135 essential words before the lesson, not 20",bin:"A",why:""},
   {t:"Grade written work heavily on grammar in a science class",bin:"B",why:"In a content class, grade the content. Mark language errors that obscure meaning; let the rest inform instruction, not the grade."},
   {t:"Let a student process with a partner in L1, produce in English",bin:"A",why:""},
   {t:"Assume no questions means understanding",bin:"B",why:"Language learners are the least likely students in the room to announce confusion. Check comprehension with a task \u2014 point, sort, sketch, thumbs \u2014 not with \u201cany questions?\u201d"}];
  var quiz=[
   {q:"The single highest-leverage change on this list for a teacher who changes only one thing \u2014",
    o:["Louder, slower speech","Pairing key terms with visuals and gestures, every lesson","Grading grammar less","Cold calling more"],a:1,
    w:"Comprehensible input is the engine of both content learning and language growth. Visuals and gestures attached to key terms cost nothing, help every student in the room, and are the backbone of every sheltered-instruction model in use."}];
  paint('<div class="eyebrow">Section 4 of 6</div><h2>Making Yourself Understood</h2>'
   +'<p class="lead">Nothing in this section requires new materials, new prep periods, or a second adult. It requires deciding that being understood is part of the job \u2014 which it is, for every student you have.</p>'
   +'<p>The principle behind all of it: students acquire language from input they can <em>mostly</em> understand. Your job in a content class is not to teach English grammar. It is to make your content comprehensible while holding the standard still \u2014 and the same moves that help your ELs help your students with IEPs, your struggling readers, and honestly everyone else.</p>'
   +'<h3>Sort the moves</h3>'
   +sortHTML(items,"Do this","Stop doing this")
   +'<h3>One more</h3>'+mc(quiz,"s3q")
   +pgHTML(3));
  var sortScore={r:0,t:items.length};
  wireSort(items,function(r,t){sortScore.r=r;maybe();});
  var mcScore={r:-1};
  wireMC(quiz,"s3q",function(r,t){mcScore.r=r;maybe();});
  function maybe(){
    if(mcScore.r<0||!document.querySelector('#sortfb.ok'))return;
    gate(3,sortScore.r+mcScore.r,sortScore.t+1,8);
  }
  wireNext(3);
}
/* =============== SECTION 5 =============== */
function s4(){
  var quiz=[
   {q:"Hawa, in the country 8 months, struggles with reading in English. Her records show she read at grade level in Somali. The most defensible next step is \u2014",
    o:["Refer for a special education evaluation now","Continue EL services and monitor \u2014 grade-level L1 literacy is strong evidence this is acquisition, not disability","Retain her a year","Move her to a lower reading group permanently"],a:1,
    w:"A disability shows up in every language a student has. Grade-level literacy in the first language is close to dispositive: the skill exists; it hasn\u2019t transferred to English yet. Eight months is nothing on a 5\u20137 year clock."},
   {q:"Yousef struggles with reading in English AND his family confirms he struggled in Arabic before arriving. Now \u2014",
    o:["It must still be the language barrier; wait 5\u20137 years","This is exactly when a referral conversation is appropriate \u2014 difficulty across both languages is the signature of a possible disability","ELs can\u2019t be evaluated until they exit EL status","Give him the same interventions and hope"],a:1,
    w:"The mirror image of Hawa. Difficulty in <em>both</em> languages, confirmed by family and history, is the pattern that warrants evaluation. And no law requires waiting for English proficiency before evaluating \u2014 delaying a needed evaluation is its own violation."},
   {q:"A dual-identified student (EL + IEP) is entitled to \u2014",
    o:["IEP services instead of EL services","EL services instead of IEP services","Both, coordinated \u2014 neither label cancels the other","Whichever the parent picks"],a:2,
    w:"Both plans run at once, and the teams are supposed to talk to each other. The IEP team must include someone who understands second-language acquisition; the LSP must reflect the disability. A student who gets only one is being shortchanged on the other."},
   {q:"An evaluation of an EL for a suspected disability must be \u2014",
    o:["In English, since school is in English","In the student\u2019s strongest language and reviewed by someone who can separate language difference from disability","Delayed until Level 4 proficiency","Based mainly on classroom teacher reports"],a:1,
    w:"IDEA requires assessment in the language most likely to yield accurate information. Testing a Level 2 student in English-only and calling the result a disability is how ELs end up massively over-identified \u2014 and testing nobody is how they end up under-identified. Both errors are common; both are preventable."},
   {q:"The referral question that separates difference from disability, in one sentence \u2014",
    o:["\u201cIs he below grade level in English?\u201d","\u201cDoes the difficulty appear in the strongest language too, and does it look different from true peers \u2014 other ELs with similar background and time in country?\u201d","\u201cHas he been here more than a year?\u201d","\u201cDoes he misbehave?\u201d"],a:1,
    w:"Two comparisons do the work: across the student\u2019s languages, and against true peers \u2014 not against native English speakers. If other newcomers with similar schooling are progressing and this student is not, in both languages, that divergence is your signal."}];
  paint('<div class="eyebrow">Section 5 of 6</div><h2>Difference or Disability</h2>'
   +'<p class="lead">This is the section written for the SpEd side of the room \u2014 and for every gen ed teacher who has ever said \u201cI think he might need to be tested.\u201d Both mistakes are real: ELs referred for what is normal acquisition, and ELs with genuine disabilities left waiting years because \u201cit\u2019s probably just the language.\u201d</p>'
   +'<div class="callout"><b>The rule that decides most cases</b>A disability lives in the student, so it appears in <strong>every language they have</strong>. Language acquisition lives in the timeline, so it appears in English while the first language stays intact. That single distinction \u2014 checked with family, records, and L1 data \u2014 sorts most referrals correctly before a single test is given.</div>'
   +'<h3>Work the cases</h3>'+mc(quiz,"s4q")
   +pgHTML(4));
  wireMC(quiz,"s4q",function(r,t){gate(4,r,t,4);});
  wireNext(4);
}
/* =============== SECTION 6 =============== */
function s5(){
  var quiz=[
   {q:"Day 3 of the semester. Your roster shows two ELs you have not met yet. Your first move \u2014",
    o:["Wait for the EL teacher to reach out","Pull their LSPs, note proficiency levels by domain and listed accommodations, before you build anything","Seat them together in the back so they can help each other","Email home in English introducing yourself"],a:1,
    w:"The plan comes first because everything else is built on it. And seating ELs together in the back as a default is isolation dressed as kindness."},
   {q:"Your test is Friday. Amina\u2019s LSP lists a bilingual glossary and extended time. Wednesday is the honest deadline for \u2014",
    o:["Telling her a test is coming","Checking that your test works with the glossary and that Friday\u2019s schedule actually contains the extra time","Asking the EL teacher to test her separately","Nothing; Friday is fine"],a:1,
    w:"Accommodations fail on logistics more than on will. Extended time that collides with the bell schedule is extended time that doesn\u2019t exist. Two days out is when it is still fixable."},
   {q:"A colleague in the lounge: \u201cI just give my ELs a worksheet and a B. Everyone\u2019s happier.\u201d The professional response \u2014",
    o:["Stay out of it; her classroom, her call","Recognize it as the soft bigotry of low expectations \u2014 the student is being excluded from instruction with a smile \u2014 and say so, or raise it with the EL specialist","Adopt it; it does reduce conflict","Report her to the state"],a:1,
    w:"Grade inflation plus zero instruction is denial of access with better PR than refusing accommodations \u2014 and it does more damage, because nothing in the data flags it. The kind version and the hostile version fail the same student."},
   {q:"Parent conference for Diego. The family speaks Spanish; you don\u2019t. The right setup \u2014",
    o:["Use Diego to interpret","Ask the school for a qualified interpreter, and have work samples ready that show what he CAN do alongside the concern","Cancel and send a translated letter instead","Hold it in English slowly"],a:1,
    w:"A child should never interpret his own academic conference \u2014 it inverts the family and censors the content. Interpretation is the school\u2019s obligation. And leading with strengths isn\u2019t a nicety; it\u2019s accuracy."},
   {q:"May. Marisol, who barely spoke in August, argues with you about a grade \u2014 in fluent, indignant English. The right internal response \u2014",
    o:["Note the disrespect","Recognize what you\u2019re looking at: an entire year of language growth, standing in front of you, advocating for herself","Wonder if she was ever really an EL","Refer her for exit from EL services yourself"],a:1,
    w:"A student who could not order lunch in August and can now contest a rubric in May has done one of the hardest intellectual feats in the building. Exit decisions run through assessment, not vibes \u2014 but noticing the growth, and telling her you noticed, costs nothing and matters more than most interventions."}];
  paint('<div class="eyebrow">Section 6 of 6</div><h2>The Gauntlet</h2>'
   +'<p class="lead">Five situations, start of the year to the end. No new content \u2014 just the module, applied.</p>'
   +mc(quiz,"s5q")
   +'<div id="certzone" class="hidden">'
   +'<h3>Your certificate</h3><p>Type your name as you want it to appear, then print. In most districts this page plus your sign-in counts toward PD documentation \u2014 check locally.</p>'
   +'<p><input type="text" id="cname" placeholder="Your name" aria-label="Name for certificate"> <button class="btn y" id="mkcert">Generate certificate</button></p>'
   +'<div id="cert"></div></div>'
   +'<div class="pg"><span class="st">Score at least 4 of 5 to earn the certificate.</span><button class="btn g" id="restart">Restart module</button></div>');
  wireMC(quiz,"s5q",function(r,t){
    totalQ&&null;
    if(r>=4){done[5]=true;chrome();
      $("certzone").classList.remove("hidden");
      var pct=totalQ?Math.round(totalRight/totalQ*100):0;
      $("certzone").insertAdjacentHTML("afterbegin",
        '<div class="score"><div class="sc"><b>'+r+'/5</b><span>gauntlet</span></div><div class="sc"><b>'+totalRight+'/'+totalQ+'</b><span>all checks</span></div><div class="sc"><b>'+pct+'%</b><span>overall</span></div></div>');
    } else {
      document.querySelector(".pg .st").innerHTML='<span class="gatemsg">'+r+' of 5 \u2014 the certificate needs 4. Restart the module to try again; the scenarios will read differently the second time.</span>';
    }
  });
  $("restart").onclick=function(){
    if(typeof confirm==="function"&&!confirm("Restart from Section 1? Progress and scores reset."))return;
    unlocked=1;done=[false,false,false,false,false,false];cur=0;totalQ=0;totalRight=0;render();window.scrollTo(0,0);};
  document.addEventListener("click",function(e){
    if(e.target&&e.target.id==="mkcert"){
      var nm=($("cname").value||"").trim()||"________________";
      var today=new Date().toLocaleDateString("en-US",{year:"numeric",month:"long",day:"numeric"});
      $("cert").innerHTML='<div class="cert"><div class="ce">Certificate of Completion</div>'
       +'<h2>Every Teacher Is a Language Teacher</h2>'
       +'<p>Professional development on serving English learners in the general and special education classroom: second-language acquisition, legal foundations, Language Service Plan implementation, comprehensible-input instruction, and the difference/disability decision.</p>'
       +'<div class="nm">'+nm.replace(/</g,"&lt;")+'</div>'
       +'<p>Completed '+today+' \u00b7 Six sections \u00b7 Mastery-gated checks throughout</p>'
       +'<p style="margin-top:14px">Facilitator: Richard A. Daniel, M.Ed. \u00b7 ENL/EL Specialist</p>'
       +'<div class="brand">Many Voices \u00b7 One Storm \u00b7 EL Publishing</div></div>'
       +'<p><button class="btn" onclick="window.print()">Print certificate</button></p>';
    }
  });
}
var RENDER=[s0,s1,s2,s3,s4,s5];
function render(){chrome();RENDER[cur]();}
render();
</script></body></html>
