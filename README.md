<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>For My Love 💗</title>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
<style>
  body { margin:0; font-family:Poppins,sans-serif; background:linear-gradient(120deg,#ff9ad5,#ffd1e8); color:#fff; text-align:center; overflow-x:hidden;}
  .lockscreen{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;flex-direction:column;background:linear-gradient(120deg,#ff9ad5,#ffd1e8);z-index:9}
  .lockscreen input{padding:12px 16px;border-radius:999px;border:none;text-align:center}
  .hearts span{position:fixed;bottom:-20px;font-size:20px;animation:fall 10s linear infinite;opacity:.75}
  @keyframes fall{to{transform:translateY(-120vh)}}
  h1{margin-top:64px}
  #thankyou{display:none;font-size:40px;margin:12px 0}
  button{padding:14px 22px;border-radius:999px;border:none;font-size:16px;margin:6px;cursor:pointer;transition:.25s}
  #yes{background:#ff4d9e;color:#fff} #no{background:#333;color:#fff}
  #box{display:none;max-width:560px;margin:20px auto;background:rgba(255,255,255,.18);border-radius:20px;padding:16px}
  .script{font-family:'Great Vibes',cursive;font-size:24px;line-height:1.6;white-space:pre-line}
  textarea,input{width:92%;border:none;border-radius:12px;padding:10px;margin:8px 0}
  .album img{width:80px;height:80px;object-fit:cover;border-radius:12px;margin:4px}
  .border1{border:5px solid #ff9ad5;padding:10px;border-radius:16px}
  .border2{border:5px solid #fff;padding:10px;border-radius:16px}
  .tiny{opacity:.9;font-size:13px}
</style>
</head>
<body>

<div class="lockscreen" id="lock">
  <h2>💗 For My Love Only 💗</h2>
  <p>Enter our secret password</p>
  <input id="pass" type="password" placeholder="mylove" />
  <button onclick="unlock()">Unlock 💌</button>
  <p class="tiny">Tip: password is <b>mylove</b> (you can change later)</p>
</div>

<audio id="bgm" loop>
  <source src="https://cdn.pixabay.com/audio/2023/02/28/audio_74d9fcb2b3.mp3" type="audio/mpeg">
</audio>

<div class="hearts" id="hearts"></div>

<h1 id="q">Will you be my Valentine, My Love? 💗</h1>
<div id="thankyou">THANK YOU BABYYY 💖</div>

<div>
  <button id="yes">YES 💖</button>
  <button id="no">NO 😅</button>
</div>
<p id="noMsg"></p>

<div id="box">
  <h3>💌 Open Your Letter</h3>
  <textarea id="msg">
My love,

I’ve been thinking about you a lot lately, about how you walked into my life in the most unexpected way and somehow made everything feel lighter...
(You can edit this message later 💗)
  </textarea>
  <button onclick="openEnvelope()">Open Envelope 💌</button>
  <p class="script" id="final"></p>

  <h3>🎵 Our Song</h3>
  <a target="_blank" href="https://www.youtube.com/results?search_query=fallen+lola+amour">Play “Fallen” – Lola Amour 🎶</a>

  <h3>📸 Photo Album</h3>
  <input type="file" multiple onchange="loadPhotos(event)" />
  <div id="album" class="album border1"></div>

  <h3>🌸 Album Border</h3>
  <button onclick="setBorder('border1')">Floral Pink</button>
  <button onclick="setBorder('border2')">Classic White</button>

  <h3>💘 Secret Letters</h3>
  <button onclick="letters()">Generate 1000 Love Letters</button>
  <p id="lettersOut"></p>
</div>

<script>
  const SECRET="mylove";
  function unlock(){ 
    if(pass.value===SECRET){ lock.style.display="none"; bgm.play().catch(()=>{}); }
    else alert("Wrong password 😅");
  }
  for(let i=0;i<28;i++){const s=document.createElement("span");s.textContent="💗";s.style.left=Math.random()*100+"vw";s.style.animationDuration=(5+Math.random()*6)+"s";hearts.appendChild(s);}
  let n=0,ys=1,ns=1; const msgs=["Are you sure?","Really?","Your baby will get sad ☹️"];
  no.onclick=()=>{ noMsg.textContent=msgs[n%msgs.length]; ns-=.1; ys+=.1; no.style.transform=`scale(${ns})`; yes.style.transform=`scale(${ys})`; n++; }
  yes.onclick=()=>{ thankyou.style.display="block"; q.style.display="none"; box.style.display="block"; }
  function openEnvelope(){ final.textContent=msg.value; }
  function loadPhotos(e){ album.innerHTML=""; [...e.target.files].forEach(f=>{const i=document.createElement("img"); i.src=URL.createObjectURL(f); album.appendChild(i);}); }
  function setBorder(c){ album.className="album "+c; }
  function letters(){ lettersOut.textContent=("I love you ").repeat(200)+"💗"; }
</script>

</body>
</html>
