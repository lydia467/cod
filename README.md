<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>DIY 圣诞树&留言寄语</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#0b1020;height:100vh;overflow-x:hidden;text-align:center;padding:20px}
#container{margin-top:20px}
.tree-wrap{position:relative;display:inline-block}
.star{font-size:60px;color:#ffdd00;animation:twinkle 0.6s alternate infinite}
.layer{width:0;height:0;border-left:90px solid transparent;border-right:90px solid transparent;border-bottom:120px solid #27ae60;margin:-40px auto;cursor:pointer}
.layer:hover{transform:scale(1.05)}
.trunk{width:55px;height:80px;background:#8b4513;margin:-25px auto 0;border-radius:0 0 8px}
@keyframes twinkle{0%{opacity:1}100%{opacity:0.4}}
.ball{position:absolute;border-radius:50%;cursor:pointer}
#panel{margin-top:30px}
input{padding:8px;width:260px;font-size:16px}
button{padding:8px 16px;margin-left:6px;cursor:pointer}
#msgList{margin-top:20px;text-align:left;max-width:400px;margin:20px auto;color:#fff}
.msg-item{background:#182238;padding:8px;border-radius:6px;margin:4px 0}
</style>
</head>
<body>
<div id="container">
  <div class="tree-wrap" id="treeWrap">
    <div class="star">★</div>
    <div class="layer" data-color="#27ae60"></div>
    <div class="layer" data-color="#229954"></div>
    <div class="layer" data-color="#1e8449"></div>
    <div class="trunk"></div>
  </div>
</div>

<div id="panel">
  <h3 style="color:#fff">写下你的圣诞寄语✨</h3>
  <input id="inputText" placeholder="在这里输入寄语">
  <button onclick="addMsg()">提交！</button>
  <br><br>
  <h4 style="color:#fff">🎄DIY：点击圣诞树，添加彩球！</h4>
</div>

<div id="msgList"></div>

<script>
// 本地模拟留言（本机刷新会丢！后面说怎么真共享）
let messages = ["圣诞快乐！"]
renderMsg()

// 点树生成彩球
const treeWrap = document.getElementById('treeWrap')
treeWrap.onclick = function(e){
  const ball = document.createElement('div')
  const colors = ['#ff4444','#4488ff','#ffdd44','#ff88dd','#44ffff']
  ball.style.width = ball.style.height = (Math.random()*14+10)+'px'
  ball.style.background = colors[Math.floor(Math.random()*colors.length)]
  ball.style.left = (e.offsetX)+'px'
  ball.style.top = (e.offsetY)+'px'
  ball.className = "ball"
  treeWrap.appendChild(ball)
}

// 添加寄语
function addMsg(){
  const txt = document.getElementById('inputText').value.trim()
  if(!txt) return
  messages.push(txt)
  document.getElementById('inputText').value = ""
  renderMsg()
}

function renderMsg(){
  const box = document.getElementById('msgList')
  box.innerHTML = ""
  messages.forEach(m=>{
    const div = document.createElement('div')
    div.className = "msg-item"
    div.innerText = m
    box.appendChild(div)
  })
</script>
</body>
</html>
