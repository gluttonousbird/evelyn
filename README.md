# evelyn
one perfect loop

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>EVELYN | The Loop Puzzle</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:22px 12px;background:#f5effa;color:#34203f;font-family:system-ui;text-align:center}
h1{font: bold 38px Georgia;color:#542675;letter-spacing:9px;margin:10px}
p{color:#817489;line-height:1.6}
main{max-width:650px;margin:auto}
.board{background:white;border-radius:20px;padding:8px;box-shadow:0 5px 25px #0001}
canvas{width:100%;height:auto;display:block;touch-action:pan-y}
button{border:0;border-radius:30px;padding:13px 19px;margin:5px;background:#eee6f4;color:#542675;font-weight:bold;font-size:15px}
.primary{background:#5c267d;color:white}
#status{padding:12px;background:white;border-radius:12px;min-height:45px}
</style>
</head>
<body>
<main>
<h1>EVELYN</h1>
<p>A little puzzle. One perfect loop.</p>
<h2>The Loop Puzzle</h2>
<p>Connect the dots to make one continuous loop. Each number tells you how many of its four surrounding edges belong to the loop.</p>
<div class="board">
<canvas id="game" width="660" height="660"></canvas>
<button class="primary" onclick="check()">Check my loop</button>
<button onclick="undo()">Undo</button>
<button onclick="reset()">Reset</button>
<div id="status">Tap an edge between two dots to draw your loop.</div>
</div>
<p>Tap once to draw. Tap again to mark an edge as excluded. Tap a third time to clear it.</p>
<p>Made with 💜 by Evelyn</p>
</main>
<script>
const N=10,P=44,S=57;
const clues=[
[null,3,3,null,2,null,null,1,null,null],
[1,null,null,null,1,null,null,2,null,null],
[2,null,null,1,null,0,2,null,3,0],
[null,2,1,null,null,null,null,2,null,null],
[1,null,null,3,3,null,null,1,null,1],
[2,null,0,null,null,1,2,null,null,3],
[null,null,3,null,null,null,null,2,3,null],
[2,2,null,2,1,null,1,null,null,1],
[null,null,3,null,null,2,null,null,null,2],
[null,null,1,null,null,1,null,3,3,null]
];
let H=Array.from({length:11},()=>Array(10).fill(0));
let V=Array.from({length:10},()=>Array(11).fill(0));
let past=[];
const cv=document.getElementById('game'),ctx=cv.getContext('2d');
function save(){past.push({H:H.map(x=>[...x]),V:V.map(x=>[...x])})}
function draw(){
ctx.clearRect(0,0,660,660);ctx.fillStyle='#fff';ctx.fillRect(0,0,660,660);
ctx.textAlign='center';ctx.textBaseline='middle';ctx.font='bold 29px Georgia';
for(let r=0;r<10;r++)for(let c=0;c<10;c++)
if(clues[r][c]!==null){ctx.fillStyle='#48215e';ctx.fillText(clues[r][c],P+(c+.5)*S,P+(r+.5)*S)}
ctx.lineCap='round';
function line(x1,y1,x2,y2,v){
ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);
ctx.strokeStyle=v===1?'#5c267d':v===2?'#b9a9c5':'#e8e0ed';
ctx.lineWidth=v===1?7:v===2?3:2;
ctx.setLineDash(v===2?[5,7]:[]);ctx.stroke();
}
for(let r=0;r<=10;r++)for(let c=0;c<10;c++)
line(P+c*S,P+r*S,P+(c+1)*S,P+r*S,H[r][c]);
for(let r=0;r<10;r++)for(let c=0;c<=10;c++)
line(P+c*S,P+r*S,P+c*S,P+(r+1)*S,V[r][c]);
ctx.setLineDash([]);
for(let r=0;r<=10;r++)for(let c=0;c<=10;c++){
ctx.beginPath();ctx.arc(P+c*S,P+r*S,5.5,0,Math.PI*2);
ctx.fillStyle='#48215e';ctx.fill();
}}
function tap(e){
let b=cv.getBoundingClientRect();
let x=(e.clientX-b.left)*660/b.width;
let y=(e.clientY-b.top)*660/b.height;
let best=null,dmin=1e9;
for(let r=0;r<=10;r++)for(let c=0;c<10;c++){
let d=Math.hypot(y-(P+r*S),x-(P+(c+.5)*S));
if(d<dmin){dmin=d;best={t:'h',r,c};}}
for(let r=0;r<10;r++)for(let c=0;c<=10;c++){
let d=Math.hypot(x-(P+c*S),y-(P+(r+.5)*S));
if(d<dmin){dmin=d;best={t:'v',r,c};}}
if(dmin>S*.27)return;
save();
let a=best.t==='h'?H:V;
a[best.r][best.c]=(a[best.r][best.c]+1)%3;
draw();
document.getElementById('status').textContent='Keep going! Complete the clues and close your loop.';
}
cv.addEventListener('pointerdown',tap);
function undo(){
if(!past.length)return;
let s=past.pop();H=s.H;V=s.V;draw();
document.getElementById('status').textContent='Move undone.';
}
function reset(){
save();H=H.map(x=>x.map(()=>0));V=V.map(x=>x.map(()=>0));draw();
document.getElementById('status').textContent='Board reset!';
}
function check(){
for(let r=0;r<10;r++)for(let c=0;c<10;c++){
if(clues[r][c]!==null){
let n=H[r][c]+H[r+1][c]+V[r][c]+V[r][c+1];
if(n!==clues[r][c]){
document.getElementById('status').textContent='Some numbered clues are not correct yet. Keep trying!';
return;
}}}
let deg=Array(121).fill(0),adj=Array.from({length:121},()=>[]);
const id=(r,c)=>r*11+c;
function link(a,b){deg[a]++;deg[b]++;adj[a].push(b);adj[b].push(a);}
for(let r=0;r<=10;r++)for(let c=0;c<10;c++)if(H[r][c]===1)link(id(r,c),id(r,c+1));
for(let r=0;r<10;r++)for(let c=0;c<=10;c++)if(V[r][c]===1)link(id(r,c),id(r+1,c));
let active=deg.map((d,i)=>d?i:-1).filter(i=>i>=0);
if(!active.length||active.some(i=>deg[i]!==2)){
document.getElementById('status').textContent='Every used dot needs exactly two lines. Check for open ends or branches!';
return;
}
let seen=new Set(),stack=[active[0]];
while(stack.length){let u=stack.pop();if(seen.has(u))continue;seen.add(u);adj[u].forEach(v=>stack.push(v));}
document.getElementById('status').textContent=seen.size===active.length?'🎉 YOU DID IT! One perfect loop!':'You have multiple loops. Connect them into one!';
}
draw();
</script>
</body>
</html>
