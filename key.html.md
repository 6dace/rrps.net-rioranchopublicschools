\[

  {

    "title": "Game Name",

    "iframe": "https://example.com/embed",

    "game\_image\_icon": "https://example.com/thumb.png"

  }

]

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>rrps.netrioranchomiddleschools</title>



<style>

:root {

\&nbsp; --bg: #0f172a;

\&nbsp; --card: #1e293b;

\&nbsp; --accent: #3b82f6;

\&nbsp; --text: #e2e8f0;

\&nbsp; --muted: #94a3b8;

}



\\\* {

\&nbsp; margin: 0;

\&nbsp; padding: 0;

\&nbsp; box-sizing: border-box;

\&nbsp; font-family: 'Segoe UI', sans-serif;

}



body {

\&nbsp; background: var(--bg);

\&nbsp; color: var(--text);

\&nbsp; min-height: 100vh;

}



header {

\&nbsp; padding: 20px 40px;

\&nbsp; background: rgba(15,23,42,0.95);

\&nbsp; backdrop-filter: blur(10px);

\&nbsp; display: flex;

\&nbsp; justify-content: space-between;

\&nbsp; align-items: center;

\&nbsp; border-bottom: 1px solid #1f2937;

}



.logo {

\&nbsp; font-size: 1.3rem;

\&nbsp; font-weight: bold;

\&nbsp; color: var(--accent);

}



nav button {

\&nbsp; background: none;

\&nbsp; border: none;

\&nbsp; color: var(--text);

\&nbsp; font-size: 1rem;

\&nbsp; cursor: pointer;

\&nbsp; margin-left: 20px;

\&nbsp; transition: 0.2s;

}



nav button:hover {

\&nbsp; color: var(--accent);

}



.container {

\&nbsp; padding: 40px;

}



.grid {

\&nbsp; display: grid;

\&nbsp; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));

\&nbsp; gap: 20px;

}



.card {

\&nbsp; background: var(--card);

\&nbsp; border-radius: 12px;

\&nbsp; overflow: hidden;

\&nbsp; cursor: pointer;

\&nbsp; transition: 0.25s;

\&nbsp; box-shadow: 0 4px 15px rgba(0,0,0,0.3);

}



.card:hover {

\&nbsp; transform: translateY(-6px);

}



.card img {

\&nbsp; width: 100%;

\&nbsp; height: 140px;

\&nbsp; object-fit: cover;

}



.card h3 {

\&nbsp; padding: 12px;

\&nbsp; font-size: 1rem;

\&nbsp; text-align: center;

}



.game-view {

\&nbsp; display: none;

}



.game-frame {

\&nbsp; width: 100%;

\&nbsp; height: 75vh;

\&nbsp; border: none;

\&nbsp; border-radius: 12px;

\&nbsp; background: black;

}



.back-btn {

\&nbsp; margin-bottom: 20px;

\&nbsp; background: var(--accent);

\&nbsp; border: none;

\&nbsp; padding: 8px 16px;

\&nbsp; border-radius: 8px;

\&nbsp; color: white;

\&nbsp; cursor: pointer;

}



.loading {

\&nbsp; text-align: center;

\&nbsp; color: var(--muted);

}


</head>



<body>



<header>

  <div class="logo">rrps.netrioranchomiddleschools</div>

  <nav>

    <button onclick="showHome()">Home</button>

  </nav>

</header>



<div class="container">



  <div id="home-view">

    <div class="loading" id="loading">Loading games...</div>

    <div class="grid" id="game-grid"></div>

  </div>



  <div class="game-view" id="game-view">

    <button class="back-btn" onclick="showHome()">? Back</button>

    <h2 id="game-title"></h2>

    <br>

    <iframe id="game-frame" class="game-frame"></iframe>

  </div>



</div>



<script>

const JSON\\\_URL = "games.json"; // Replace with your approved JSON source



const grid = document.getElementById("game-grid");

const loading = document.getElementById("loading");

const homeView = document.getElementById("home-view");

const gameView = document.getElementById("game-view");

const gameFrame = document.getElementById("game-frame");

const gameTitle = document.getElementById("game-title");



let gamesData = \\\[];



async function loadGames() {

\&nbsp; try {

\&nbsp;   const response = await fetch(JSON\\\_URL);

\&nbsp;   gamesData = await response.json();

\&nbsp;   renderGames(gamesData);

\&nbsp; } catch (err) {

\&nbsp;   loading.innerText = "Failed to load games.";

\&nbsp; }

}



function renderGames(games) {

\&nbsp; loading.style.display = "none";

\&nbsp; grid.innerHTML = "";



\&nbsp; games.forEach((game, index) => {

\&nbsp;   const card = document.createElement("div");

\&nbsp;   card.className = "card";

\&nbsp;   card.onclick = () => openGame(index);



\&nbsp;   card.innerHTML = `

\&nbsp;     <img src="${game.game\\\_image\\\_icon}" alt="${game.title}">

\&nbsp;     <h3>${game.title}</h3>

\&nbsp;   `;



\&nbsp;   grid.appendChild(card);

\&nbsp; });

}



function openGame(index) {

\&nbsp; const game = gamesData\\\[index];

\&nbsp; gameTitle.innerText = game.title;

\&nbsp; gameFrame.src = game.iframe;



\&nbsp; homeView.style.display = "none";

\&nbsp; gameView.style.display = "block";



\&nbsp; window.scrollTo(0, 0);

}



function showHome() {

\&nbsp; gameFrame.src = "";

\&nbsp; gameView.style.display = "none";

\&nbsp; homeView.style.display = "block";

}



loadGames();




</body>

</html>

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>rrps.netrioranchomiddleschools</title>



<style>

:root {

\&nbsp; --bg: #0f172a;

\&nbsp; --card: #1e293b;

\&nbsp; --accent: #6366f1;

\&nbsp; --text: #e2e8f0;

\&nbsp; --muted: #94a3b8;

}



\\\* {

\&nbsp; margin: 0;

\&nbsp; padding: 0;

\&nbsp; box-sizing: border-box;

\&nbsp; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;

}



body {

\&nbsp; background: var(--bg);

\&nbsp; color: var(--text);

\&nbsp; min-height: 100vh;

}



header {

\&nbsp; padding: 18px 40px;

\&nbsp; display: flex;

\&nbsp; justify-content: space-between;

\&nbsp; align-items: center;

\&nbsp; background: rgba(15,23,42,0.9);

\&nbsp; backdrop-filter: blur(10px);

\&nbsp; border-bottom: 1px solid #1f2937;

}



.logo {

\&nbsp; font-weight: 600;

\&nbsp; font-size: 1.2rem;

\&nbsp; color: var(--accent);

}



nav button {

\&nbsp; background: none;

\&nbsp; border: none;

\&nbsp; color: var(--text);

\&nbsp; cursor: pointer;

\&nbsp; margin-left: 20px;

\&nbsp; font-size: 0.95rem;

\&nbsp; transition: 0.2s;

}



nav button:hover {

\&nbsp; color: var(--accent);

}



.container {

\&nbsp; padding: 40px;

}



.search-bar {

\&nbsp; margin-bottom: 30px;

\&nbsp; text-align: center;

}



.search-bar input {

\&nbsp; width: 100%;

\&nbsp; max-width: 400px;

\&nbsp; padding: 10px 15px;

\&nbsp; border-radius: 8px;

\&nbsp; border: none;

\&nbsp; outline: none;

\&nbsp; background: var(--card);

\&nbsp; color: var(--text);

}



.grid {

\&nbsp; display: grid;

\&nbsp; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));

\&nbsp; gap: 20px;

}



.card {

\&nbsp; background: var(--card);

\&nbsp; border-radius: 14px;

\&nbsp; overflow: hidden;

\&nbsp; cursor: pointer;

\&nbsp; transition: 0.25s ease;

\&nbsp; box-shadow: 0 4px 20px rgba(0,0,0,0.3);

}



.card:hover {

\&nbsp; transform: translateY(-6px);

}



.card img {

\&nbsp; width: 100%;

\&nbsp; height: 140px;

\&nbsp; object-fit: cover;

}



.card h3 {

\&nbsp; padding: 12px;

\&nbsp; text-align: center;

\&nbsp; font-size: 0.95rem;

}



.game-view {

\&nbsp; display: none;

}



.game-frame {

\&nbsp; width: 100%;

\&nbsp; height: 75vh;

\&nbsp; border: none;

\&nbsp; border-radius: 12px;

\&nbsp; background: black;

}



.back-btn {

\&nbsp; background: var(--accent);

\&nbsp; border: none;

\&nbsp; padding: 8px 16px;

\&nbsp; border-radius: 8px;

\&nbsp; color: white;

\&nbsp; cursor: pointer;

\&nbsp; margin-bottom: 20px;

}



.loading {

\&nbsp; text-align: center;

\&nbsp; color: var(--muted);

\&nbsp; margin-top: 40px;

}


</head>



<body>



<header>

  <div class="logo">rrps.netrioranchomiddleschools</div>

  <nav>

    <button onclick="showHome()">Home</button>

  </nav>

</header>



<div class="container">



  <!-- Home View -->

  <div id="home-view">

    <div class="search-bar">

      <input type="text" id="search" placeholder="Search games...">

    </div>

    <div class="loading" id="loading">Loading games...</div>

    <div class="grid" id="game-grid"></div>

  </div>



  <!-- Game View -->

  <div id="game-view" class="game-view">

    <button class="back-btn" onclick="showHome()">? Back</button>

    <h2 id="game-title"></h2>

    <br>

    <iframe id="game-frame" class="game-frame" allowfullscreen></iframe>

  </div>



</div>



<script>

const JSON\\\_URL = "https://raw.githubusercontent.com/swarmintelli/Unblocked-Games-CDN/main/games.json";



const grid = document.getElementById("game-grid");

const loading = document.getElementById("loading");

const homeView = document.getElementById("home-view");

const gameView = document.getElementById("game-view");

const gameFrame = document.getElementById("game-frame");

const gameTitle = document.getElementById("game-title");

const searchInput = document.getElementById("search");



let gamesData = \\\[];



async function loadGames() {

\&nbsp; try {

\&nbsp;   const response = await fetch(JSON\\\_URL);

\&nbsp;   gamesData = await response.json();

\&nbsp;   renderGames(gamesData);

\&nbsp; } catch (error) {

\&nbsp;   loading.innerText = "Unable to load games.";

\&nbsp; }

}



function renderGames(games) {

\&nbsp; loading.style.display = "none";

\&nbsp; grid.innerHTML = "";



\&nbsp; games.forEach((game, index) => {

\&nbsp;   const card = document.createElement("div");

\&nbsp;   card.className = "card";

\&nbsp;   card.onclick = () => openGame(index);



\&nbsp;   card.innerHTML = `

\&nbsp;     <img src="${game.game\\\_image\\\_icon}" alt="${game.title}">

\&nbsp;     <h3>${game.title}</h3>

\&nbsp;   `;



\&nbsp;   grid.appendChild(card);

\&nbsp; });

}



function openGame(index) {

\&nbsp; const game = gamesData\\\[index];

\&nbsp; gameTitle.innerText = game.title;

\&nbsp; gameFrame.src = game.iframe;



\&nbsp; homeView.style.display = "none";

\&nbsp; gameView.style.display = "block";

\&nbsp; window.scrollTo(0, 0);

}



function showHome() {

\&nbsp; gameFrame.src = "";

\&nbsp; gameView.style.display = "none";

\&nbsp; homeView.style.display = "block";

}



searchInput.addEventListener("input", () => {

\&nbsp; const query = searchInput.value.toLowerCase();

\&nbsp; const filtered = gamesData.filter(game =>

\&nbsp;   game.title.toLowerCase().includes(query)

\&nbsp; );

\&nbsp; renderGames(filtered);

});



loadGames();




</body>

</html>

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>rrps.netrioranchomiddleschools</title>



<link rel="manifest" href="data:application/json,{

  \&quot;name\&quot;:\&quot;rrps.netrioranchomiddleschools\&quot;,

  \&quot;short\_name\&quot;:\&quot;rrps\&quot;,

  \&quot;start\_url\&quot;:\&quot;.\&quot;,

  \&quot;display\&quot;:\&quot;standalone\&quot;,

  \&quot;background\_color\&quot;:\&quot;#0f172a\&quot;,

  \&quot;theme\_color\&quot;:\&quot;#6366f1\&quot;

}">



<style>

:root{

--bg:#0f172a;

--card:#1e293b;

--accent:#6366f1;

--text:#e2e8f0;

--muted:#94a3b8;

}



\\\*{margin:0;padding:0;box-sizing:border-box;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;}



body{background:var(--bg);color:var(--text);min-height:100vh;overflow-x:hidden;}



header{

padding:18px 40px;

display:flex;

justify-content:space-between;

align-items:center;

background:rgba(15,23,42,0.9);

backdrop-filter:blur(10px);

border-bottom:1px solid #1f2937;

}



.logo{font-weight:600;color:var(--accent);}



nav button{

background:none;border:none;color:var(--text);

cursor:pointer;margin-left:20px;font-size:0.9rem;

transition:0.2s;

}



nav button:hover{color:var(--accent);}



.container{padding:40px;transition:opacity 0.3s ease, transform 0.3s ease;}



.fade-out{opacity:0;transform:translateY(10px);}

.fade-in{opacity:1;transform:translateY(0);}



.controls{

display:flex;

flex-wrap:wrap;

gap:15px;

margin-bottom:25px;

justify-content:center;

}



input, select{

padding:8px 12px;

border-radius:8px;

border:none;

background:var(--card);

color:var(--text);

}



.grid{

display:grid;

grid-template-columns:repeat(auto-fill,minmax(200px,1fr));

gap:20px;

}



.card{

background:var(--card);

border-radius:14px;

overflow:hidden;

cursor:pointer;

transition:0.25s;

box-shadow:0 4px 20px rgba(0,0,0,0.3);

position:relative;

}



.card:hover{transform:translateY(-6px);}



.card img{width:100%;height:140px;object-fit:cover;}



.card h3{padding:12px;text-align:center;font-size:0.9rem;}



.favorite{

position:absolute;top:10px;right:10px;

background:rgba(0,0,0,0.6);

border-radius:50%;padding:6px;

cursor:pointer;font-size:14px;

}



.favorite.active{color:gold;}



.section-title{

margin:30px 0 15px;

font-size:1.1rem;

color:var(--muted);

}



.game-view{display:none;}



.game-frame{

width:100%;height:75vh;border:none;

border-radius:12px;background:black;

}



.game-controls{

display:flex;gap:10px;margin-bottom:15px;

}



.btn{

background:var(--accent);

border:none;padding:8px 14px;

border-radius:8px;color:white;

cursor:pointer;font-size:0.85rem;

}



footer{

margin-top:40px;

text-align:center;

font-size:0.75rem;

color:var(--muted);

}


</head>



<body>



<header>

<div class="logo">rrps.netrioranchomiddleschools</div>

<nav>

<button onclick="showHome()">Home</button>

<button onclick="showFavorites()">Favorites</button>

</nav>

</header>



<div class="container fade-in" id="main-container">



<div id="home-view">



<div class="controls">

<input type="text" id="search" placeholder="Search...">

<select id="sort">

<option value="az">Sort A-Z</option>

<option value="za">Sort Z-A</option>

</select>

</div>



<div id="recent-section"></div>

<div id="games-section">

<div class="grid" id="game-grid"></div>

</div>



</div>



<div id="game-view" class="game-view">

<div class="game-controls">

<button class="btn" onclick="showHome()">? Back</button>

<button class="btn" onclick="toggleFullscreen()">Fullscreen</button>

<button class="btn" onclick="toggleFavorite(currentGame)">? Favorite</button>

</div>

<h2 id="game-title"></h2>

<br>

<iframe id="game-frame" class="game-frame" allowfullscreen></iframe>

</div>



<footer>

rrps.netrioranchomiddleschools © 2026

</footer>



</div>



<script>

const JSON\\\_URL="https://raw.githubusercontent.com/swarmintelli/Unblocked-Games-CDN/main/games.json";

const CACHE\\\_KEY="rrps\\\_games\\\_cache";



const grid=document.getElementById("game-grid");

const searchInput=document.getElementById("search");

const sortSelect=document.getElementById("sort");

const homeView=document.getElementById("home-view");

const gameView=document.getElementById("game-view");

const gameFrame=document.getElementById("game-frame");

const gameTitle=document.getElementById("game-title");

const container=document.getElementById("main-container");

const recentSection=document.getElementById("recent-section");



let gamesData=\\\[];

let currentGame=null;



function fadeTransition(callback){

container.classList.add("fade-out");

setTimeout(()=>{

callback();

container.classList.remove("fade-out");

container.classList.add("fade-in");

},200);

}



async function loadGames(){

let cached=localStorage.getItem(CACHE\\\_KEY);

if(cached){

gamesData=JSON.parse(cached);

renderGames(gamesData);

}

try{

const res=await fetch(JSON\\\_URL);

const data=await res.json();

gamesData=data;

localStorage.setItem(CACHE\\\_KEY,JSON.stringify(data));

renderGames(gamesData);

}catch(e){}

}



function renderGames(games){

grid.innerHTML="";

games.forEach((game,i)=>{

const card=document.createElement("div");

card.className="card";

card.innerHTML=`

<div class="favorite ${isFavorite(game.title)?'active':''}" onclick="event.stopPropagation();toggleFavorite(${i})">?</div>

<img src="${game.game\\\_image\\\_icon}">

<h3>${game.title}</h3>

`;

card.onclick=()=>openGame(i);

grid.appendChild(card);

});

renderRecent();

}



function openGame(index){

fadeTransition(()=>{

const game=gamesData\\\[index];

currentGame=index;

gameTitle.innerText=game.title;

gameFrame.src=game.iframe;

homeView.style.display="none";

gameView.style.display="block";

addRecent(game.title);

});

}



function showHome(){

fadeTransition(()=>{

gameFrame.src="";

gameView.style.display="none";

homeView.style.display="block";

});

}



function toggleFullscreen(){

if(!document.fullscreenElement){

gameFrame.requestFullscreen();

}else{

document.exitFullscreen();

}

}



function toggleFavorite(index){

const game=gamesData\\\[index];

let favs=JSON.parse(localStorage.getItem("favorites")||"\\\[]");

if(favs.includes(game.title)){

favs=favs.filter(f=>f!==game.title);

}else{

favs.push(game.title);

}

localStorage.setItem("favorites",JSON.stringify(favs));

renderGames(gamesData);

}



function isFavorite(title){

let favs=JSON.parse(localStorage.getItem("favorites")||"\\\[]");

return favs.includes(title);

}



function showFavorites(){

let favs=JSON.parse(localStorage.getItem("favorites")||"\\\[]");

let filtered=gamesData.filter(g=>favs.includes(g.title));

renderGames(filtered);

}



function addRecent(title){

let recent=JSON.parse(localStorage.getItem("recent")||"\\\[]");

recent=\\\[title,...recent.filter(r=>r!==title)].slice(0,5);

localStorage.setItem("recent",JSON.stringify(recent));

}



function renderRecent(){

let recent=JSON.parse(localStorage.getItem("recent")||"\\\[]");

if(!recent.length){recentSection.innerHTML="";return;}

let html=`<div class="section-title">Recently Played</div><div class="grid">`;

recent.forEach(title=>{

let game=gamesData.find(g=>g.title===title);

if(game){

html+=`<div class="card" onclick="openGame(${gamesData.indexOf(game)})">

<img src="${game.game\\\_image\\\_icon}">

<h3>${game.title}</h3>

</div>`;

}

});

html+="</div>";

recentSection.innerHTML=html;

}



searchInput.addEventListener("input",()=>{

let q=searchInput.value.toLowerCase();

let filtered=gamesData.filter(g=>g.title.toLowerCase().includes(q));

renderGames(filtered);

});



sortSelect.addEventListener("change",()=>{

let sorted=\\\[...gamesData];

if(sortSelect.value==="az") sorted.sort((a,b)=>a.title.localeCompare(b.title));

else sorted.sort((a,b)=>b.title.localeCompare(a.title));

renderGames(sorted);

});



loadGames();




</body>

</html>

\[

  {

    "title": "Cool Game",

    "iframe": "https://example.com/embed",

    "game\_image\_icon": "https://example.com/thumb.jpg"

  },

  ...

]

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>rrps.netrioranchomiddleschools</title>



<style>

:root{

\&nbsp; --bg:#0f172a;

\&nbsp; --card:#1e293b;

\&nbsp; --accent:#3b82f6;

\&nbsp; --text:#f1f5f9;

}



\\\*{box-sizing:border-box;margin:0;padding:0;font-family:Segoe UI,Roboto,sans-serif}



body{

\&nbsp; background:var(--bg);

\&nbsp; color:var(--text);

}



header{

\&nbsp; padding:20px;

\&nbsp; font-size:24px;

\&nbsp; font-weight:600;

\&nbsp; text-align:center;

\&nbsp; background:rgba(0,0,0,0.2);

\&nbsp; backdrop-filter:blur(6px);

}



\\#container{

\&nbsp; padding:30px;

\&nbsp; max-width:1400px;

\&nbsp; margin:auto;

}



.grid{

\&nbsp; display:grid;

\&nbsp; grid-template-columns:repeat(auto-fill,minmax(200px,1fr));

\&nbsp; gap:20px;

}



.card{

\&nbsp; background:var(--card);

\&nbsp; border-radius:16px;

\&nbsp; overflow:hidden;

\&nbsp; cursor:pointer;

\&nbsp; transition:0.25s ease;

\&nbsp; box-shadow:0 4px 20px rgba(0,0,0,0.4);

}



.card:hover{

\&nbsp; transform:translateY(-5px);

\&nbsp; box-shadow:0 8px 30px rgba(0,0,0,0.6);

}



.card img{

\&nbsp; width:100%;

\&nbsp; height:150px;

\&nbsp; object-fit:cover;

}



.card h3{

\&nbsp; padding:12px;

\&nbsp; font-size:15px;

\&nbsp; text-align:center;

}



\\#gameView{

\&nbsp; display:none;

\&nbsp; flex-direction:column;

}



\\#backBtn{

\&nbsp; margin-bottom:15px;

\&nbsp; padding:10px 18px;

\&nbsp; border:none;

\&nbsp; border-radius:8px;

\&nbsp; background:var(--accent);

\&nbsp; color:white;

\&nbsp; cursor:pointer;

\&nbsp; width:120px;

}



iframe{

\&nbsp; width:100%;

\&nbsp; height:75vh;

\&nbsp; border:none;

\&nbsp; border-radius:16px;

\&nbsp; box-shadow:0 10px 40px rgba(0,0,0,0.6);

}


</head>

<body>



<header>rrps.netrioranchomiddleschools</header>



<div id="container">

  <div id="gameList" class="grid"></div>



  <div id="gameView">

    <button id="backBtn">? Back</button>

    <iframe id="gameFrame"></iframe>

  </div>

</div>



<script>

const JSON\\\_SOURCE = "https://raw.githubusercontent.com/swarmintelli/Unblocked-Games-CDN/main/games.json";



const gameList = document.getElementById("gameList");

const gameView = document.getElementById("gameView");

const gameFrame = document.getElementById("gameFrame");

const backBtn = document.getElementById("backBtn");



let gamesData = \\\[];



async function loadGames(){

\&nbsp; try{

\&nbsp;   const res = await fetch(JSON\\\_SOURCE);

\&nbsp;   const data = await res.json();



\&nbsp;   // Remove duplicates by title

\&nbsp;   const unique = {};

\&nbsp;   data.forEach(game=>{

\&nbsp;     if(!unique\\\[game.title]){

\&nbsp;       unique\\\[game.title] = game;

\&nbsp;     }

\&nbsp;   });



\&nbsp;   gamesData = Object.values(unique);



\&nbsp;   renderGames(gamesData);

\&nbsp; }catch(err){

\&nbsp;   gameList.innerHTML = "<p>Failed to load games.</p>";

\&nbsp; }

}



function renderGames(games){

\&nbsp; gameList.innerHTML = "";



\&nbsp; games.forEach((game,index)=>{

\&nbsp;   const card = document.createElement("div");

\&nbsp;   card.className = "card";

\&nbsp;   card.innerHTML = `

\&nbsp;     <img src="${game.game\\\_image\\\_icon}" alt="">

\&nbsp;     <h3>${game.title}</h3>

\&nbsp;   `;

\&nbsp;   card.onclick = ()=>openGame(index);

\&nbsp;   gameList.appendChild(card);

\&nbsp; });

}



function openGame(index){

\&nbsp; const game = gamesData\\\[index];

\&nbsp; gameFrame.src = game.iframe;

\&nbsp; gameList.style.display = "none";

\&nbsp; gameView.style.display = "flex";

\&nbsp; window.scrollTo(0,0);

}



backBtn.onclick = ()=>{

\&nbsp; gameFrame.src = "";

\&nbsp; gameView.style.display = "none";

\&nbsp; gameList.style.display = "grid";

};



loadGames();




</body>

</html>

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>rrps.netrioranchomiddleschools</title>



<style>

:root{

\&nbsp; --bg:#0f172a;

\&nbsp; --card:rgba(255,255,255,0.06);

\&nbsp; --accent:#3b82f6;

\&nbsp; --text:#f1f5f9;

\&nbsp; --glass:rgba(255,255,255,0.08);

}



\\\*{box-sizing:border-box;margin:0;padding:0;font-family:Segoe UI,Roboto,sans-serif}



body{

\&nbsp; background:linear-gradient(135deg,#0f172a,#1e293b);

\&nbsp; color:var(--text);

\&nbsp; min-height:100vh;

}



header{

\&nbsp; padding:20px;

\&nbsp; font-size:24px;

\&nbsp; font-weight:600;

\&nbsp; text-align:center;

\&nbsp; backdrop-filter:blur(12px);

\&nbsp; background:rgba(0,0,0,0.4);

\&nbsp; position:sticky;

\&nbsp; top:0;

\&nbsp; z-index:100;

}



.controls{

\&nbsp; display:flex;

\&nbsp; gap:15px;

\&nbsp; flex-wrap:wrap;

\&nbsp; margin-bottom:20px;

}



input,select{

\&nbsp; padding:10px;

\&nbsp; border-radius:10px;

\&nbsp; border:none;

\&nbsp; background:var(--glass);

\&nbsp; color:white;

}



button{

\&nbsp; padding:10px 15px;

\&nbsp; border:none;

\&nbsp; border-radius:10px;

\&nbsp; background:var(--accent);

\&nbsp; color:white;

\&nbsp; cursor:pointer;

\&nbsp; transition:0.2s;

}



button:hover{opacity:0.85}



\\#container{

\&nbsp; padding:30px;

\&nbsp; max-width:1400px;

\&nbsp; margin:auto;

}



.grid{

\&nbsp; display:grid;

\&nbsp; grid-template-columns:repeat(auto-fill,minmax(200px,1fr));

\&nbsp; gap:20px;

}



.card{

\&nbsp; background:var(--card);

\&nbsp; border-radius:16px;

\&nbsp; overflow:hidden;

\&nbsp; cursor:pointer;

\&nbsp; transition:0.3s ease;

\&nbsp; backdrop-filter:blur(8px);

\&nbsp; box-shadow:0 10px 30px rgba(0,0,0,0.4);

\&nbsp; position:relative;

}



.card:hover{

\&nbsp; transform:translateY(-5px);

}



.card img{

\&nbsp; width:100%;

\&nbsp; height:150px;

\&nbsp; object-fit:cover;

}



.card h3{

\&nbsp; padding:10px;

\&nbsp; font-size:14px;

\&nbsp; text-align:center;

}



.favorite{

\&nbsp; position:absolute;

\&nbsp; top:8px;

\&nbsp; right:8px;

\&nbsp; background:rgba(0,0,0,0.6);

\&nbsp; padding:6px;

\&nbsp; border-radius:50%;

\&nbsp; cursor:pointer;

}



\\#gameView{

\&nbsp; display:none;

\&nbsp; flex-direction:column;

\&nbsp; gap:15px;

}



iframe{

\&nbsp; width:100%;

\&nbsp; height:75vh;

\&nbsp; border:none;

\&nbsp; border-radius:16px;

\&nbsp; box-shadow:0 10px 40px rgba(0,0,0,0.6);

}



.loader{

\&nbsp; text-align:center;

\&nbsp; padding:40px;

\&nbsp; font-size:18px;

\&nbsp; animation:pulse 1.5s infinite;

}



@keyframes pulse{

\&nbsp; 0%{opacity:0.3}

\&nbsp; 50%{opacity:1}

\&nbsp; 100%{opacity:0.3}

}



.admin-panel{

\&nbsp; margin-top:40px;

\&nbsp; padding:20px;

\&nbsp; border-radius:16px;

\&nbsp; background:var(--glass);

\&nbsp; backdrop-filter:blur(10px);

}


</head>

<body>



<header>rrps.netrioranchomiddleschools</header>



<div id="container">



<div class="controls">

<input type="text" id="search" placeholder="Search games...">

<select id="categoryFilter">

<option value="all">All Categories</option>

<option value="favorite">Favorites</option>

</select>

<button onclick="showAdmin()">Admin Panel</button>

</div>



<div id="gameList" class="grid"></div>



<div id="gameView">

<button onclick="back()">? Back</button>

<button onclick="fullscreen()">? Fullscreen</button>

<iframe id="gameFrame"></iframe>

</div>



<div id="adminPanel" class="admin-panel" style="display:none;">

<h3>Add Game</h3>

<input id="adminTitle" placeholder="Game Title"><br><br>

<input id="adminIframe" placeholder="Iframe URL"><br><br>

<input id="adminThumb" placeholder="Thumbnail URL"><br><br>

<input id="adminCategory" placeholder="Category"><br><br>

<button onclick="addGame()">Add Game</button>

</div>



</div>



<script>

const JSON\\\_SOURCE="https://raw.githubusercontent.com/swarmintelli/Unblocked-Games-CDN/main/games.json";



let games=\\\[];

let favorites=JSON.parse(localStorage.getItem("favorites")||"\\\[]");



const list=document.getElementById("gameList");

const frame=document.getElementById("gameFrame");



async function load(){

list.innerHTML="<div class='loader'>Loading Games...</div>";

const res=await fetch(JSON\\\_SOURCE);

const data=await res.json();



const unique={};

data.forEach(g=>{

if(!unique\\\[g.title]){

unique\\\[g.title]={

title:g.title,

iframe:g.iframe,

thumb:g.game\\\_image\\\_icon,

category:g.category||"General"

};

}

});



const stored=JSON.parse(localStorage.getItem("customGames")||"\\\[]");

games=\\\[...Object.values(unique),...stored];



render();

}



function render(){

list.innerHTML="";

const search=document.getElementById("search").value.toLowerCase();

const filter=document.getElementById("categoryFilter").value;



games.forEach((g,i)=>{

if(g.title.toLowerCase().includes(search)){

if(filter==="favorite" \\\&\\\& !favorites.includes(g.title)) return;



const card=document.createElement("div");

card.className="card";

card.innerHTML=`

<img src="${g.thumb}">

<h3>${g.title}</h3>

<div class="favorite">${favorites.includes(g.title)?"?":"?"}</div>

`;



card.querySelector(".favorite").onclick=(e)=>{

e.stopPropagation();

toggleFavorite(g.title);

};



card.onclick=()=>openGame(i);

list.appendChild(card);

}

});

}



function openGame(i){

frame.src=games\\\[i].iframe;

document.getElementById("gameView").style.display="flex";

list.style.display="none";

}



function back(){

frame.src="";

document.getElementById("gameView").style.display="none";

list.style.display="grid";

}



function fullscreen(){

frame.requestFullscreen();

}



function toggleFavorite(title){

if(favorites.includes(title)){

favorites=favorites.filter(f=>f!==title);

}else{

favorites.push(title);

}

localStorage.setItem("favorites",JSON.stringify(favorites));

render();

}



function showAdmin(){

const panel=document.getElementById("adminPanel");

panel.style.display=panel.style.display==="none"?"block":"none";

}



function addGame(){

const title=document.getElementById("adminTitle").value;

const iframe=document.getElementById("adminIframe").value;

const thumb=document.getElementById("adminThumb").value;

const category=document.getElementById("adminCategory").value||"Custom";



if(!title||!iframe||!thumb) return alert("Fill all fields");



const newGame={title,iframe,thumb,category};

const stored=JSON.parse(localStorage.getItem("customGames")||"\\\[]");



if(stored.find(g=>g.title===title)) return alert("Game already exists");



stored.push(newGame);

localStorage.setItem("customGames",JSON.stringify(stored));



games.push(newGame);

render();

alert("Game Added");

}



document.getElementById("search").addEventListener("input",render);

document.getElementById("categoryFilter").addEventListener("change",render);



load();




</body>

</html>

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>rrps.netrioranchomiddleschools</title>



<meta http-equiv="Content-Security-Policy" content="default-src 'self' https: data: blob:; frame-src https:; img-src https: data:;">

<meta name="referrer" content="no-referrer">



<style>

:root{

\&nbsp; --bg:#0e1117;

\&nbsp; --card:#161b22;

\&nbsp; --accent:#3b82f6;

\&nbsp; --text:#e6edf3;

\&nbsp; --muted:#8b949e;

}



\\\*{box-sizing:border-box;margin:0;padding:0;font-family:Inter,system-ui,sans-serif}



body{

\&nbsp; background:var(--bg);

\&nbsp; color:var(--text);

}



header{

\&nbsp; padding:20px;

\&nbsp; font-size:22px;

\&nbsp; font-weight:600;

\&nbsp; text-align:center;

\&nbsp; border-bottom:1px solid #222;

\&nbsp; letter-spacing:0.5px;

}



.container{

\&nbsp; max-width:1400px;

\&nbsp; margin:auto;

\&nbsp; padding:30px;

}



.controls{

\&nbsp; display:flex;

\&nbsp; flex-wrap:wrap;

\&nbsp; gap:15px;

\&nbsp; margin-bottom:30px;

}



input,select{

\&nbsp; padding:10px 14px;

\&nbsp; border-radius:8px;

\&nbsp; border:1px solid #222;

\&nbsp; background:#0d1117;

\&nbsp; color:white;

\&nbsp; min-width:180px;

}



button{

\&nbsp; padding:10px 16px;

\&nbsp; border:none;

\&nbsp; border-radius:8px;

\&nbsp; background:var(--accent);

\&nbsp; color:white;

\&nbsp; cursor:pointer;

}



.grid{

\&nbsp; display:grid;

\&nbsp; grid-template-columns:repeat(auto-fill,minmax(220px,1fr));

\&nbsp; gap:20px;

}



.card{

\&nbsp; background:var(--card);

\&nbsp; border-radius:12px;

\&nbsp; overflow:hidden;

\&nbsp; transition:0.25s;

\&nbsp; cursor:pointer;

\&nbsp; border:1px solid #222;

}



.card:hover{

\&nbsp; transform:translateY(-4px);

}



.card img{

\&nbsp; width:100%;

\&nbsp; height:150px;

\&nbsp; object-fit:cover;

\&nbsp; background:#111;

}



.card h3{

\&nbsp; padding:12px;

\&nbsp; font-size:14px;

\&nbsp; text-align:center;

}



.favorite{

\&nbsp; position:absolute;

\&nbsp; top:8px;

\&nbsp; right:8px;

\&nbsp; font-size:18px;

\&nbsp; cursor:pointer;

}



\\#gameView{

\&nbsp; display:none;

\&nbsp; flex-direction:column;

\&nbsp; gap:15px;

}



iframe{

\&nbsp; width:100%;

\&nbsp; height:80vh;

\&nbsp; border:none;

\&nbsp; border-radius:12px;

\&nbsp; background:black;

}



.loader{

\&nbsp; text-align:center;

\&nbsp; padding:40px;

\&nbsp; color:var(--muted);

}



.fade{

\&nbsp; animation:fadeIn 0.4s ease;

}



@keyframes fadeIn{

\&nbsp; from{opacity:0;transform:translateY(5px)}

\&nbsp; to{opacity:1;transform:translateY(0)}

}


</head>

<body>



<header>rrps.netrioranchomiddleschools</header>



<div class="container">



<div class="controls">

<input id="search" placeholder="Search games...">

<select id="category">

<option value="all">All Categories</option>

<option value="Action">Action</option>

<option value="Puzzle">Puzzle</option>

<option value="Multiplayer">Multiplayer</option>

<option value="Arcade">Arcade</option>

<option value="favorite">Favorites</option>

</select>

<button onclick="toggleAdmin()">Admin</button>

</div>



<div id="gameList" class="grid"></div>



<div id="gameView">

<div>

<button onclick="back()">Back</button>

<button onclick="fullscreen()">Fullscreen</button>

</div>

<iframe id="frame" sandbox="allow-scripts allow-same-origin allow-forms"></iframe>

</div>



<div id="adminPanel" style="display:none;margin-top:40px;">

<h3>Add Game</h3><br>

<input id="aTitle" placeholder="Title"><br><br>

<input id="aIframe" placeholder="Iframe URL"><br><br>

<input id="aThumb" placeholder="Thumbnail URL"><br><br>

<select id="aCategory">

<option>Action</option>

<option>Puzzle</option>

<option>Multiplayer</option>

<option>Arcade</option>

</select><br><br>

<button onclick="addGame()">Add</button>

</div>



</div>



<script>

const JSON\\\_SOURCE="https://raw.githubusercontent.com/swarmintelli/Unblocked-Games-CDN/main/games.json";



let games=\\\[];

let favorites=JSON.parse(localStorage.getItem("favorites")||"\\\[]");



const list=document.getElementById("gameList");

const frame=document.getElementById("frame");



async function load(){

list.innerHTML="<div class='loader'>Loading library...</div>";

const res=await fetch(JSON\\\_SOURCE);

const data=await res.json();



const unique={};

data.forEach(g=>{

if(!unique\\\[g.title]){

unique\\\[g.title]={

title:g.title,

iframe:g.iframe,

thumb:g.game\\\_image\\\_icon,

category:g.category||"Arcade"

};

}

});



const custom=JSON.parse(localStorage.getItem("custom")||"\\\[]");

games=\\\[...Object.values(unique),...custom];



render();

}



function render(){

list.innerHTML="";

const search=document.getElementById("search").value.toLowerCase();

const cat=document.getElementById("category").value;



games.forEach((g,i)=>{

if(!g.title.toLowerCase().includes(search)) return;

if(cat==="favorite" \\\&\\\& !favorites.includes(g.title)) return;

if(cat!=="all" \\\&\\\& cat!=="favorite" \\\&\\\& g.category!==cat) return;



const card=document.createElement("div");

card.className="card fade";

card.innerHTML=`

<img loading="lazy" src="${g.thumb}">

<h3>${g.title}</h3>

`;

card.onclick=()=>openGame(i);

list.appendChild(card);

});

}



function openGame(i){

frame.src=games\\\[i].iframe;

document.getElementById("gameView").style.display="flex";

list.style.display="none";

}



function back(){

frame.src="";

document.getElementById("gameView").style.display="none";

list.style.display="grid";

}



function fullscreen(){

frame.requestFullscreen();

}



function toggleAdmin(){

const panel=document.getElementById("adminPanel");

panel.style.display=panel.style.display==="none"?"block":"none";

}



function addGame(){

const title=aTitle.value;

const iframe=aIframe.value;

const thumb=aThumb.value;

const category=aCategory.value;



if(!title||!iframe||!thumb) return alert("Fill all fields");



const custom=JSON.parse(localStorage.getItem("custom")||"\\\[]");

if(custom.find(g=>g.title===title)) return alert("Duplicate");



custom.push({title,iframe,thumb,category});

localStorage.setItem("custom",JSON.stringify(custom));

games.push({title,iframe,thumb,category});

render();

alert("Added");

}



search.oninput=render;

category.onchange=render;



load();




</body>

</html>

rrps-portal/

¦

+-- client/ (Next.js frontend)

¦   +-- pages/

¦   +-- components/

¦   +-- public/

¦   +-- styles/

¦   +-- next.config.js

¦   +-- package.json

¦

+-- server/ (Node backend)

¦   +-- index.js

¦   +-- routes/

¦   +-- models/

¦   +-- package.json

¦

+-- database.sql

CREATE TABLE users (

  id SERIAL PRIMARY KEY,

  username VARCHAR(50) UNIQUE NOT NULL,

  password\_hash TEXT NOT NULL,

  created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

);



CREATE TABLE games (

  id SERIAL PRIMARY KEY,

  title TEXT NOT NULL,

  iframe TEXT NOT NULL,

  thumbnail TEXT,

  category TEXT,

  created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

);



CREATE TABLE ratings (

  id SERIAL PRIMARY KEY,

  user\_id INTEGER REFERENCES users(id),

  game\_id INTEGER REFERENCES games(id),

  rating INTEGER CHECK (rating BETWEEN 1 AND 5),

  created\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

);



CREATE TABLE views (

  id SERIAL PRIMARY KEY,

  game\_id INTEGER REFERENCES games(id),

  viewed\_at TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

);

const jwt = require("jsonwebtoken");



app.post("/login", async (req,res)=>{

  const {username,password} = req.body;

  // validate password

  const token = jwt.sign({username}, process.env.JWT\_SECRET);

  res.json({token});

});

**:root {**

**--bg: #0e1117;**

**--text: #ffffff;**

**}**



**\[data-theme="light"] {**

**--bg: #ffffff;**

**--text: #000000;**

**}**

**document.documentElement.dataset.theme =**

**document.documentElement.dataset.theme === "light"**

**? "dark" : "light";**

**document.addEventListener("keydown", e=>{**

**if(e.key==="f") fullscreen();**

**if(e.key==="Escape") closeGame();**

**if(e.key==="/") searchInput.focus();**

**});**

