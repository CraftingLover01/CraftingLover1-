<!DOCTYPE html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<meta name='viewport' content='width=device-width,initial-scale=1'>
<title>Crafting Lover 1</title>
<style>
 body{margin:0;font-family:Georgia,serif;background:#fff7f8;color:#4a3b3f}
 header{display:flex;justify-content:space-between;align-items:center;padding:14px 16px;background:#fde4ea}
 h1{font-size:20px;margin:0}
 button{border:0;border-radius:20px;padding:10px 18px;background:#e58ba3;color:#fff;font-size:15px;margin:3px}
 button.alt{background:#fff;color:#c4577a;border:1px solid #e58ba3}
 .box{background:#fff;border-radius:16px;padding:14px;margin:12px;box-shadow:0 2px 8px #0001}
 .grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px}
 .card{background:#fff;border-radius:16px;padding:10px;text-align:center;box-shadow:0 2px 8px #0001}
 .card img{width:100%;border-radius:12px;background:#f4d3dc;aspect-ratio:1;object-fit:cover}
 .ph{width:100%;border-radius:12px;background:#f4d3dc;aspect-ratio:1}
 #lang{position:fixed;inset:0;background:#fff7f8;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;z-index:9}
 .pop{position:fixed;inset:0;background:#0006;display:none;align-items:center;justify-content:center;z-index:8}
 .pop div{background:#fff;border-radius:18px;padding:20px;margin:20px;max-width:320px;text-align:center}
 select,input{padding:9px;border-radius:10px;border:1px solid #e0b8c4;margin:4px 0;width:100%;box-sizing:border-box;font-size:15px}
</style>
</head>
<body>
<div id=lang>
 <h1>Crafting Lover 1</h1>
 <button data-l=en onclick=setLang(this.dataset.l)>English</button>
 <button data-l=it onclick=setLang(this.dataset.l)>Italiano</button>
 <a href=# onclick=moreL() style=font-size:13px>Want another language?</a>
</div>
<header><h1>Crafting Lover 1</h1><button class=alt onclick=show('igpop')>Instagram</button></header>
<div class=box id=hello></div>
<div class=box id=status style=display:none></div>
<div class=grid id=shop></div>
<div class=box>
 <h3 id=bt></h3>
 <label id=l1></label><input id=n type=number min=1 value=5 oninput=calc()>
 <label id=l2></label><select id=w onchange=calc()><option value=0>Kraft</option><option value=2>Ivory paper</option><option value=3>Pink paper</option></select>
 <label id=l3></label><select id=r onchange=calc()><option value=0>None</option><option value=1>Satin bow</option></select>
 <p><b id=tot></b></p>
 <button id=addb onclick=addB()></button>
</div>
<div class=box>
 <h3 id=ot></h3>
 <p id=items></p>
 <p><b id=ctot>€0.00</b></p>
 <input id=nm><input id=ph>
 <label id=ptl></label><input id=pt type=datetime-local>
 <select id=how onchange=howCh()><option value=p></option><option value=d></option></select>
 <input id=ad style=display:none>
 <div id=dmap style='height:200px;display:none;border-radius:12px'></div>
 <p id=hn></p>
 <select id=pay onchange=howCh()><option value=on></option><option value=cash></option><option value=card></option></select>
 <p id=pn></p>
 <button id=sendb onclick=doSend()></button>
</div>
<link rel=stylesheet href='https://unpkg.com/leaflet@1.9.4/dist/leaflet.css'>
<script src='https://unpkg.com/leaflet@1.9.4/dist/leaflet.js'></script>
<div class=pop id=igpop><div><p id=igt></p><button onclick=goIG()>Instagram</button> <button class=alt onclick=hide('igpop')>X</button></div></div>
<div class=pop id=cardpop><div><p id=cardt></p><button onclick=hide('cardpop')>OK</button></div></div>
<script src='https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js'></script>
<script src='https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js'></script>
<script>
firebase.initializeApp({apiKey:'AIzaSyBf9Xn6bndmdhLR1unRI1NL2SgAecXyBIA',authDomain:'craftinglover1.firebaseapp.com',projectId:'craftinglover1',storageBucket:'craftinglover1.firebasestorage.app',messagingSenderId:'67734261160',appId:'1:67734261160:web:30895da49eeec802a3a19d'});
var db=firebase.firestore();
var T={en:{hi:'Welcome! Handmade flowers, made with love.',bt:'Build your bouquet',l1:'How many flowers?',l2:'Wrapping',l3:'Ribbon',tot:'Estimated total: ',addb:'Add bouquet to order',ct:'Your order',empty:'Nothing yet. Tap + on a flower.',nm:'Your name',ph:'Phone number',ad:'Full address and house number',how1:'Pickup at the shop',how2:'Delivery (daylight only)',on:'Pay online (PayPal or card)',cash:'Pay cash',card:'Pay by card at pickup',send:'Send order',ig:'Check out my Instagram! Say hi and send me your ideas.',pu:'Pickup address: ',dn:'Delivery only inside my delivery area, in daylight. Please give your full address and house number.',late:'Sorry, I am a one-person shop and cannot deliver after dark. Please pick up at the shop or order for tomorrow morning!',cardn:'Quick note! I do not have my own card machine, so I use my parents. It takes a tiny fee, which matters for a small shop. If you can, please bring cash. If not, card is totally okay. Thank you!',cashn:'Cash is perfect, thank you!',onn:'I will send you a safe payment link.',need:'Please fill in your name and phone.',needad:'Please add your address for delivery.',thanks:'Thank you! Your order number is ',fail:'Sorry, something went wrong. Please try again.',sold:'Sold out'},it:{hi:'Benvenuto! Fiori fatti a mano, con amore.',bt:'Crea il tuo bouquet',l1:'Quanti fiori?',l2:'Carta',l3:'Nastro',tot:'Totale stimato: ',addb:'Aggiungi il bouquet all ordine',ct:'Il tuo ordine',empty:'Ancora niente. Tocca + su un fiore.',nm:'Il tuo nome',ph:'Telefono',ad:'Indirizzo completo e numero civico',how1:'Ritiro in negozio',how2:'Consegna (solo di giorno)',on:'Paga online (PayPal o carta)',cash:'Paga in contanti',card:'Paga con carta al ritiro',send:'Invia ordine',ig:'Guarda il mio Instagram! Scrivimi le tue idee.',pu:'Indirizzo di ritiro: ',dn:'Consegna solo nella mia zona, di giorno. Scrivi indirizzo completo e numero civico.',late:'Mi dispiace, sono da sola e non consegno dopo il tramonto. Ritira in negozio o ordina per domani mattina!',cardn:'Piccola nota! Non ho un POS mio, uso quello dei miei genitori e trattiene una piccola commissione. Se puoi, porta contanti, altrimenti va benissimo la carta. Grazie!',cashn:'I contanti vanno benissimo, grazie!',onn:'Ti mando un link di pagamento sicuro.',need:'Scrivi nome e telefono.',needad:'Scrivi l indirizzo per la consegna.',thanks:'Grazie! Il numero del tuo ordine è ',fail:'Mi dispiace, qualcosa non ha funzionato. Riprova.',sold:'Esaurito'}};
var SAMPLE=[{id:'s1',name:'Pink rose',price:4},{id:'s2',name:'Mini bouquet',price:18},{id:'s3',name:'Sunflower',price:5},{id:'s4',name:'Lily',price:6}];
var L='en',CUTOFF=18,ADDR='',DLAT=null,DLNG=0,DRAD=5,DMAP=null,IG='https://instagram.com/CRAFTING_LOVER_01',products=[],cart={},extra=null,Q=String.fromCharCode(39);
function $(i){return document.getElementById(i)}
function list(){return products.length?products:SAMPLE}
function find(id){return list().filter(function(p){return p.id===id})[0]}
function setLang(l){L=l;$('lang').style.display='none';draw()}
function moreL(){alert('More languages come in the next part.')}
function show(i){$(i).style.display='flex'}
function hide(i){$(i).style.display='none'}
function goIG(){location.href=IG}
function draw(){var t=T[L];
 ['hello:hi','bt:bt','l1:l1','l2:l2','l3:l3','ot:ct','igt:ig','addb:addb','sendb:send'].forEach(function(p){var a=p.split(':');$(a[0]).textContent=t[a[1]]});
 $('ptl').textContent=L==='it'?'Quando? Scegli giorno e ora':'When? Pick a day and time';$('nm').placeholder=t.nm;$('ph').placeholder=L==='it'?'Telefono, WhatsApp o Instagram (facoltativo)':'Phone, WhatsApp or Instagram (optional)';$('ad').placeholder=t.ad;
 var h=[t.how1,t.how2];document.querySelectorAll('#how option').forEach(function(o,i){o.textContent=h[i]});
 var p=[t.on,t.cash,t.card];document.querySelectorAll('#pay option').forEach(function(o,i){o.textContent=p[i]});
 $('shop').innerHTML=list().map(function(p){var pic=p.img?'<img alt=x src='+Q+p.img+Q+'>':'<div class=ph></div>';var btn=p.soldOut?t.sold:'<button data-id='+p.id+' onclick=add(this.dataset.id)>+</button>';return '<div class=card>'+pic+'<b>'+p.name+'</b><br>€'+p.price+'<br>'+btn+'</div>'}).join('');
 calc();howCh();ren();}
function calc(){var t=T[L];var v=$('n').value*3+Number($('w').value)+Number($('r').value)*2;$('tot').textContent=t.tot+'€'+v.toFixed(2);return v}
function add(id){cart[id]=(cart[id]||0)+1;ren()}
function addB(){extra={name:'Custom bouquet ('+$('n').value+' flowers)',price:calc()};ren()}
function ren(){var t=T[L],s=0,txt=[];Object.keys(cart).forEach(function(id){var p=find(id);if(!p)return;s+=p.price*cart[id];txt.push(p.name+' x'+cart[id])});if(extra){s+=extra.price;txt.push(extra.name)}
 $('items').textContent=txt.length?txt.join(', '):t.empty;$('ctot').textContent='€'+s.toFixed(2);return {txt:txt.join(', '),total:s}}
function late(){var h=new Date().getHours();return h>=CUTOFF||h<7}
function howCh(){var t=T[L],d=$('how').value==='d',pv=$('pay').value;
 $('ad').style.display=d?'block':'none';showMap(d);$('hn').textContent=d?t.dn:t.pu+ADDR;
 $('pn').textContent=pv==='card'?t.cardn:pv==='cash'?t.cashn:t.onn;}
function viewOrder(){var id=new URLSearchParams(location.search).get('o');if(!id)return;var st=$('status');st.style.display='block';db.collection('orders').doc(id).onSnapshot(function(d){var o=d.data();if(!o){st.textContent='Order not found';return}var full=new URLSearchParams(location.search).get('full')==='1';var url=location.origin+location.pathname.replace(/[^\/]*$/,'')+'receipt.html?o='+id;var lab={new:'Waiting for the shop to accept',accepted:'Accepted!',making:'Being made with love',declined:'Sorry, the shop could not take this order',done:'Picked up. Thank you!'};if(full){st.innerHTML='<h3>Order #'+o.number+'</h3><p><b>'+(lab[o.status]||o.status)+'</b></p><p>'+String(o.items||'').split(' | ').join('<br>')+'</p><p>Total €'+o.total+'</p><p><b>'+(o.paid?'PAID':'UNPAID - please pay at the shop')+'</b></p><p><a href='+location.pathname+'>Back to shop</a></p>';return}
st.innerHTML='<h3>Order #'+o.number+'</h3><p><b>'+(lab[o.status]||o.status)+'</b></p>'+(o.status==='accepted'||o.status==='making'||o.status==='done'?'<p>Show this at pickup:</p><img alt=QR width=200 height=200 src=https://api.qrserver.com/v1/create-qr-code/?size=200x200&data='+encodeURIComponent(url)+'>':'')+'<p><a href='+location.pathname+'>Back to shop</a></p>'},function(){st.textContent='Could not load order'})}
function showMap(d){var m=$('dmap');if(!d||DLAT===null){m.style.display='none';return}m.style.display='block';if(!DMAP){DMAP=L.map('dmap').setView([DLAT,DLNG],11);L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png',{attribution:'© OpenStreetMap'}).addTo(DMAP);L.circle([DLAT,DLNG],{radius:DRAD*1000,color:'#c4577a'}).addTo(DMAP)}DMAP.invalidateSize()}
function doSend(){var t=T[L],o=ren(),nm=$('nm').value.trim(),ph=$('ph').value.trim(),d=$('how').value==='d',ad=$('ad').value.trim(),pv=$('pay').value;
 if(!o.txt){alert(t.empty);return}
 if(!nm){alert(t.need);return}
 if(!$('pt').value){alert(L==='it'?'Scegli giorno e ora.':'Please pick a day and time.');return}
 if(d&&!ad){alert(t.needad);return}
 if(d&&!ph){alert(L==='it'?'Per la consegna serve un telefono.':'For delivery please add a phone number.');return}
 if(d&&late()){$('cardt').textContent=t.late;show('cardpop');return}
 var num=Math.floor(1000+Math.random()*9000);
 var info=o.txt+' | When: '+$('pt').value.replace('T',' ')+' | '+nm+' '+ph+' | '+(d?'Delivery: '+ad:'Pickup')+' | '+pv;
 db.collection('orders').add({number:num,when:Date.now(),pickup:new Date($('pt').value).getTime(),name:nm,contact:ph,items:info,total:+o.total.toFixed(2),paid:false,status:'new',urgent:false}).then(function(ref){cart={};extra=null;ren();location.href='?o='+ref.id}).catch(function(){alert(t.fail)});}
db.collection('products').onSnapshot(function(s){products=s.docs.map(function(d){var x=d.data();x.id=d.id;return x});draw()},function(){});
db.collection('settings').doc('main').get().then(function(d){viewOrder();var s=d.data();if(s){CUTOFF=s.cutoff||18;ADDR=s.address||'';if(s.lat){DLAT=s.lat;DLNG=s.lng;DRAD=s.rad||5}if(s.instagram)IG=s.instagram}draw()}).catch(function(){});
draw();
</script>
</body>
</html>
