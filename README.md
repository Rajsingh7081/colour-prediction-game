# colour-prediction-game
My First Game website 

<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Colour Game</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101827;color:white;
 font-family:Arial;text-align:center
}
header{
 background:#172b48;padding:22px;
 font-size:24px;font-weight:bold
}
.card{
 background:#1d2d47;margin:18px 12px;
 padding:20px;border-radius:15px
}
#timer{font-size:38px;color:#facc15}
button{
 border:0;padding:14px;margin:6px;
 border-radius:9px;color:white;
 font-size:16px;font-weight:bold
}
.green{background:#16a34a}
.red{background:#dc2626}
.violet{background:#9333ea}
.big{background:#2563eb}
.small{background:#ea580c}
#result{font-size:21px;color:#facc15}
table{width:100%;margin-top:15px}
td,th{padding:10px;border-bottom:1px solid #40516a}
</style>
</head>
<body>

<header>🎮 COLOUR GAME</header>

<div class="card">
<h2>1 Minute Demo Game</h2>
<p>अगला राउंड</p>
<div id="timer">01:00</div>
<p>केवल फ्री मनोरंजन डेमो</p>
</div>

<div class="card">
<h3>अपना कलर चुनें</h3>
<button class="green" onclick="choose('GREEN')">GREEN</button>
<button class="red" onclick="choose('RED')">RED</button>
<button class="violet" onclick="choose('VIOLET')">VIOLET</button>

<h3>Big या Small चुनें</h3>
<button class="big" onclick="choose('BIG')">BIG</button>
<button class="small" onclick="choose('SMALL')">SMALL</button>

<p id="choice">आपने अभी कुछ नहीं चुना</p>
<p id="result">रिजल्ट का इंतजार करें</p>
</div>

<div class="card">
<h3>📋 Result History</h3>
<table>
<thead>
<tr><th>Round</th><th>Number</th><th>Colour</th><th>Size</th></tr>
</thead>
<tbody id="history"></tbody>
</table>
</div>

<script>
let seconds=60;
let round=1;
let selected=[];

function choose(value){
 selected.push(value);
 document.getElementById("choice").innerText =
 "आपका चुनाव: "+selected.join(", ");
}

function updateTimer(){
 seconds--;
 document.getElementById("timer").innerText =
 "00:"+String(seconds).padStart(2,"0");

 if(seconds<=0){
  makeResult();
  seconds=60;
 }
}

function makeResult(){
 const number=Math.floor(Math.random()*10);
 const colours=["GREEN","RED","VIOLET"];
 const colour=colours[Math.floor(Math.random()*3)];
 const size=number>=5?"BIG":"SMALL";

 document.getElementById("result").innerText=
 "डेमो रिजल्ट: "+number+" | "+colour+" | "+size;

 const row=document.createElement("tr");
 [round,number,colour,size].forEach(value=>{
  const cell=document.createElement("td");
  cell.innerText=value;
  row.appendChild(cell);
 });
 const history=document.getElementById("history");
 history.prepend(row);
 while(history.children.length>10){
  history.removeChild(history.lastChild);
 }

 round++;
 selected=[];
 document.getElementById("choice").innerText=
 "नए राउंड के लिए चुनाव करें";
}

setInterval(updateTimer,1000);
</script>
</body>
</html>
