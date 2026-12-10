<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Asset Request Sandbox</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#fff;--fg:#1c1c1c;--mut:#666;--line:#ccc;--card:#f6f6f6;--acc:#1d6fd8;--warn:#b3261e;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#171717;--fg:#eee;--mut:#aaa;--line:#444;--card:#242424;--acc:#6aa7ff;--warn:#ff8a80}}
body{background:var(--bg);color:var(--fg);font:15px/1.4 system-ui,sans-serif;margin:0;padding:14px;max-width:720px}
h2,h3{margin:.4em 0}
.banner{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:8px 10px;color:var(--mut);font-size:13px;margin-bottom:12px}
label{display:block;margin:10px 0 3px;font-weight:600}
select,input{width:100%;padding:8px;border:1px solid var(--line);border-radius:6px;background:var(--bg);color:var(--fg);font-size:15px}
.row{display:flex;gap:8px}
button{padding:9px 14px;border:0;border-radius:6px;background:var(--acc);color:#fff;font-size:15px;cursor:pointer}
button.sec{background:var(--card);color:var(--fg);border:1px solid var(--line)}
button:disabled{opacity:.45;cursor:not-allowed}
@keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
button.bounce{animation:bounce .4s ease-in-out infinite}
.tw{overflow-x:auto}
table{border-collapse:collapse;width:100%}
th,td{border:1px solid var(--line);padding:6px;text-align:left}
a{color:var(--acc)}
#msg{min-height:1.4em;color:var(--warn)}
.acts{display:flex;gap:8px;margin-top:10px}
#preview{display:none;border:1px dashed var(--line);padding:12px;margin-top:14px;border-radius:8px}
#log{background:var(--card);border-radius:8px;padding:8px;font:12px/1.4 ui-monospace,monospace;white-space:pre-wrap;max-height:140px;overflow:auto}
.ref{position:relative}.dd{display:none;position:absolute;left:0;right:0;z-index:5;background:var(--bg);border:1px solid var(--line);border-radius:6px;max-height:200px;overflow:auto}.opt{padding:8px;cursor:pointer}.opt:hover{background:var(--card)}.opt.dis{color:var(--mut);cursor:not-allowed}.none{padding:8px;color:var(--mut)}
@media print{body>*:not(#preview){display:none!important}#preview{display:block!important;border:0}}
</style>
</head>
<body>
<h2>Asset Assignment</h2>
<div class="banner">Sandbox with fake data. Same client logic as your UI Page; GlideAjax is mocked. Reload to reset.</div>

<label>User</label>
<div class="ref"><input type="hidden" id="user"><input id="sys_display.user" placeholder="Search user name..." autocomplete="off"><div class="dd" id="dd_user"></div></div>

<label>Request #</label>
<div class="ref"><input type="hidden" id="req"><input id="sys_display.req" placeholder="RITM0010001" autocomplete="off"><div class="dd" id="dd_req"></div></div>

<label>Search asset by number (name or serial also works)</label>
<div class="row"><div class="ref" style="flex:1"><input type="hidden" id="asset"><input id="sys_display.asset" placeholder="e.g. P1000101" autocomplete="off"><div class="dd" id="dd_asset"></div></div><button type="button" onclick="addAsset()">Add</button></div>

<h3>Assigned assets</h3>
<div class="tw"><table id="list"></table></div>
<p id="msg"></p>

<div class="acts">
  <button type="button" class="sec" onclick="printAck()">Print</button>
  <button type="button" id="submitBtn" onclick="submitChanges()" disabled>Submit changes</button>
</div>

<div id="preview"></div>

<h3>Mock server log (work notes)</h3>
<div id="log">Nothing submitted yet.</div>

<script>
// ---------- MOCK SERVER ----------
var DB = {
  users: [{id:'u1',name:'Alice Nguyen'},{id:'u2',name:'Bob Martins'},{id:'u3',name:'Carla Diaz'}],
  ritms: ['RITM0010001','RITM0010002','RITM0010003'],
  assets: [
    {sys_id:'a1',number:'P1000101',name:'Dell Latitude 7440',serial:'DL7440-001',user:'u1'},
    {sys_id:'a2',number:'P1000102',name:'iPhone 15',serial:'IP15-778',user:'u1'},
    {sys_id:'a3',number:'P1000103',name:'MacBook Pro 14',serial:'MBP14-310',user:'u2'},
    {sys_id:'a4',number:'P1000104',name:'Dell Monitor U2723',serial:'DM2723-555',user:''},
    {sys_id:'a5',number:'P1000105',name:'Logitech Dock',serial:'LD-9021',user:''},
    {sys_id:'a6',number:'P1000106',name:'ThinkPad X1 Carbon',serial:'X1C-4410',user:''}
  ]
};
function uname(id){var u=DB.users.filter(function(x){return x.id==id})[0];return u?u.name:''}
function row(a){return {sys_id:a.sys_id,number:a.number,name:a.name,serial:a.serial}}
var SERVER = {
  searchUsers:function(p){var q=(p.sysparm_q||'').toLowerCase();return DB.users.filter(function(u){return u.name.toLowerCase().indexOf(q)>-1}).map(function(u){return {id:u.id,display:u.name,label:u.name}})},
  searchRequests:function(p){var q=(p.sysparm_q||'').toLowerCase();return DB.ritms.filter(function(r){return r.toLowerCase().indexOf(q)>-1}).map(function(r){return {id:r,display:r,label:r}})},
  searchAssets:function(p){var q=(p.sysparm_q||'').toLowerCase();return DB.assets.filter(function(a){return (a.number+' '+a.name+' '+a.serial).toLowerCase().indexOf(q)>-1}).map(function(a){return {id:a.sys_id,display:a.number,label:a.number+' - '+a.name+' ('+a.serial+')'+(a.user?' - assigned to '+uname(a.user):''),disabled:!!a.user}})},
  getAssets:function(p){return DB.assets.filter(function(a){return a.user==p.sysparm_user}).map(row)},
  getAsset:function(p){
    var a=DB.assets.filter(function(x){return x.sys_id==p.sysparm_asset})[0];
    if(!a) return {error:'Asset not found'};
    if(a.user) return {error:'Already assigned to '+uname(a.user)};
    return row(a);
  },
  submit:function(p){
    if(DB.ritms.indexOf(p.sysparm_request)<0) return {ok:false,msg:'Request '+p.sysparm_request+' not found'};
    var adds=JSON.parse(p.sysparm_adds),rem=JSON.parse(p.sysparm_removes),log=[];
    DB.assets.forEach(function(a){
      if(adds.indexOf(a.sys_id)>-1 && !a.user){a.user=p.sysparm_user;log.push('Assigned: '+a.name)}
      else if(rem.indexOf(a.sys_id)>-1){a.user='';log.push('Unassigned: '+a.name)}
    });
    document.getElementById('log').textContent=p.sysparm_request+' work note:\n'+(log.join('\n')||'No changes');
    return {ok:true,msg:'Saved '+log.length+' change(s)'};
  }
};
function GlideAjax(){
  var params={},name='';
  this.addParam=function(k,v){if(k=='sysparm_name')name=v;else params[k]=v};
  this.getXMLAnswer=function(cb){setTimeout(function(){cb(JSON.stringify(SERVER[name](params)))},150)};
}
function gel(id){return document.getElementById(id)}
function say(t,ok){var m=gel('msg');m.style.color=ok?'#1a7f37':'';m.textContent=t}

// ---------- SETUP PICKERS ----------
// Mimics g:ui_reference: hidden field = sys_id, sys_display.<name> = visible text, type-ahead list
function makeRef(name,method,onPick){
  var hid=gel(name),inp=gel('sys_display.'+name),dd=gel('dd_'+name),t;
  function show(rows){
    if(!rows.length){dd.innerHTML='<div class="none">No matches</div>';dd.style.display='block';return}
    dd.innerHTML=rows.map(function(r,i){return '<div class="opt'+(r.disabled?' dis':'')+'" data-i="'+i+'">'+esc(r.label)+'</div>'}).join('');
    dd.style.display='block';
    Array.prototype.forEach.call(dd.children,function(el){
      el.onmousedown=function(e){e.preventDefault();var r=rows[+el.getAttribute('data-i')];if(!r||r.disabled)return;hid.value=r.id;inp.value=r.display;dd.style.display='none';if(onPick)onPick(r)};
    });
  }
  function search(){
    var q=inp.value.trim();
    if(!q){dd.style.display='none';return}
    call(method,{sysparm_q:q},show);
  }
  inp.oninput=function(){hid.value='';clearTimeout(t);t=setTimeout(search,150)};
  inp.onblur=function(){dd.style.display='none'};
}

// ---------- YOUR CLIENT SCRIPT (pasted as-is, except clearAsset/printAck) ----------
var items = [];
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;')}
function call(name,params,cb){
  var ga=new GlideAjax('AssetAssignAjax');
  ga.addParam('sysparm_name',name);
  for(var k in params) ga.addParam(k,params[k]);
  ga.getXMLAnswer(function(a){cb(JSON.parse(a))});
}
function loadAssets(){
  items=[];
  var u=gel('user').value;
  if(!u) return render();
  call('getAssets',{sysparm_user:u},function(rows){
    for(var i=0;i<rows.length;i++){rows[i].state='existing';items.push(rows[i])}
    render();
  });
}
function addAsset(){
  var id=gel('asset').value;
  if(!id) return;
  for(var i=0;i<items.length;i++){
    if(items[i].sys_id==id){
      if(items[i].state=='removed') items[i].state='existing';
      return clearAsset();
    }
  }
  call('getAsset',{sysparm_asset:id},function(r){
    if(r.error){say(r.error);return}
    r.state='new';
    items.push(r);
    clearAsset();
  });
}
function clearAsset(){gel('asset').value='';gel('sys_display.asset').value='';render()}
function removeItem(i){
  if(items[i].state=='new') items.splice(i,1);
  else items[i].state=(items[i].state=='removed')?'existing':'removed';
  render();
}
function render(){
  var h='<tr><th>Number</th><th>Asset</th><th>Serial</th><th>Status</th><th></th></tr>';
  for(var i=0;i<items.length;i++){
    var it=items[i],gone=it.state=='removed';
    h+='<tr style="'+(gone?'text-decoration:line-through;color:#999':'')+'">'+
       '<td>'+esc(it.number)+'</td><td>'+esc(it.name)+'</td><td>'+esc(it.serial)+'</td><td>'+it.state+'</td>'+
       '<td><a href="#" onclick="removeItem('+i+');return false;">'+(gone?'Undo':'Remove')+'</a></td></tr>';
  }
  if(!items.length) h+='<tr><td colspan="5">No assets</td></tr>';
  gel('list').innerHTML=h;
}
function submitChanges(){
  gel('submitBtn').classList.remove('bounce');
  var user=gel('user').value,req=gel('sys_display.req').value.trim();
  if(!user||!req){say('Pick a user and enter a request number first.');return}
  var adds=[],removes=[];
  for(var i=0;i<items.length;i++){
    if(items[i].state=='new') adds.push(items[i].sys_id);
    if(items[i].state=='removed') removes.push(items[i].sys_id);
  }
  if(!adds.length&&!removes.length){say('Nothing to submit. Add or remove an asset first.');return}
  call('submit',{sysparm_user:user,sysparm_request:req,sysparm_adds:JSON.stringify(adds),sysparm_removes:JSON.stringify(removes)},function(r){
    say(r.msg,r.ok);
    if(r.ok){loadAssets();gel('submitBtn').disabled=true}
  });
}
// Sandbox: shows an on-page preview, then prints it (popups are often blocked here)
function printAck(){
  var u=gel('user'),user=gel('sys_display.user').value,req=gel('sys_display.req').value;
  if(!u.value){say('Pick a user first.');return}
  // Print authorizes the submit: enable it and bounce it up and down until it's clicked
  var btn=gel('submitBtn');
  btn.disabled=false;
  btn.classList.remove('bounce');
  void btn.offsetWidth; // restart the animation if it was already running
  btn.classList.add('bounce');
  var rows='';
  for(var i=0;i<items.length;i++){
    if(items[i].state!='removed') rows+='<tr><td>'+esc(items[i].number)+'</td><td>'+esc(items[i].name)+'</td><td>'+esc(items[i].serial)+'</td></tr>';
  }
  var p=gel('preview');
  p.style.display='block';
  p.innerHTML='<h2>Asset Acknowledgement</h2><p>User: '+esc(user)+'<br>Request: '+esc(req)+'<br>Date: '+new Date().toLocaleString()+'</p>'+
    '<table><tr><th>Number</th><th>Asset</th><th>Serial</th></tr>'+rows+'</table>'+
    '<p>I acknowledge receipt of the above assets and accept responsibility for them.</p><p>Signature: ____________________</p>';
  try{window.print()}catch(e){}
}

makeRef('user','searchUsers',function(){loadAssets()});
makeRef('asset','searchAssets');
makeRef('req','searchRequests');
render();
</script>
</body>
</html>