<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Proyecto Educativo Interactivo</title>

<!-- Bootstrap -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- SweetAlert2 -->
<script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

<style>

:root{
    --bg:#0d1117;
    --card:#161b22;
    --text:#ffffff;
    --yellow:#ffd000;
    --green:#39ff14;
}

body{
    margin:0;
    background:var(--bg);
    color:var(--text);
    overflow-x:hidden;
    font-family:Arial, Helvetica, sans-serif;
    transition:0.5s;
}

.light-mode{
    --bg:#f4f4f4;
    --card:#ffffff;
    --text:#000000;
}

.screen{
    display:none;
    min-height:100vh;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    padding:20px;
}

.active{
    display:flex;
}

/* =======================
MENU SOL
======================= */

#menu{
    position:relative;
}

.sun-container{
    position:relative;
    width:500px;
    height:500px;
}

.sun{
    width:220px;
    height:220px;
    border-radius:50%;
    background:radial-gradient(circle, #fff700, #00ff66);
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%, -50%);
    box-shadow:0 0 50px yellow, 0 0 80px #00ff66;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    z-index:5;
}

.eye{
    width:15px;
    height:15px;
    background:black;
    border-radius:50%;
    display:inline-block;
    margin:10px;
}

.smile{
    width:80px;
    height:40px;
    border-bottom:6px solid black;
    border-radius:0 0 100px 100px;
}

.ray{
    position:absolute;
    width:180px;
    height:55px;
    background:linear-gradient(90deg,#ffd000,#00ff66);
    border:none;
    border-radius:20px;
    cursor:pointer;
    font-weight:bold;
    color:black;
    transition:0.3s;
    box-shadow:0 0 15px #00ff66;
}

.ray:hover{
    transform:scale(1.08);
}

.r1{ top:20px; left:160px; transform:rotate(0deg);}
.r2{ top:120px; right:-40px; transform:rotate(40deg);}
.r3{ bottom:120px; right:-40px; transform:rotate(-40deg);}
.r4{ bottom:20px; left:160px; transform:rotate(0deg);}
.r5{ top:120px; left:-40px; transform:rotate(-40deg);}

.module{
    background:var(--card);
    padding:20px;
    border-radius:20px;
    box-shadow:0 0 20px rgba(0,0,0,0.5);
}

/* =======================
SOPA
======================= */

.word-grid{
    display:grid;
    grid-template-columns:repeat(12,40px);
    gap:2px;
}

.cell{
    width:40px;
    height:40px;
    background:#222;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    cursor:pointer;
    user-select:none;
    font-weight:bold;
}

.selected{
    background:#00ccff !important;
}

.found{
    background:#00ff66 !important;
    color:black;
}

.word-list li.found-word{
    text-decoration:line-through;
    color:#00ff66;
}

/* =======================
CRUCIGRAMA
======================= */

.crossword{
    display:grid;
    grid-template-columns:repeat(15,35px);
    gap:2px;
}

.cross-cell{
    width:35px;
    height:35px;
    text-align:center;
    text-transform:uppercase;
    font-weight:bold;
}

.black{
    background:black;
}

/* =======================
QUIZ
======================= */

.option-btn{
    width:100%;
    margin:5px 0;
}

/* =======================
SUDOKU
======================= */

.sudoku-grid{
    display:grid;
    grid-template-columns:repeat(9,50px);
}

.sudoku-grid input{
    width:50px;
    height:50px;
    text-align:center;
    font-size:20px;
    border:1px solid #555;
}

.fixed{
    background:#444;
    color:#fff;
    font-weight:bold;
}

.correct{
    background:#00ff66 !important;
}

.wrong{
    background:#ff4444 !important;
}

/* =======================
SERPIENTES
======================= */

.board{
    display:grid;
    grid-template-columns:repeat(10,60px);
}

.square{
    width:60px;
    height:60px;
    border:1px solid #333;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:12px;
    font-weight:bold;
    position:relative;
}

.player{
    width:20px;
    height:20px;
    background:red;
    border-radius:50%;
    position:absolute;
    bottom:5px;
}

</style>
</head>

<body>

<!-- ================= MENU ================= -->
<div id="menu" class="screen active">

<button class="btn btn-light position-absolute top-0 end-0 m-3" onclick="toggleTheme()">
🌙 / ☀
</button>

<div class="sun-container">

<button class="ray r1" onclick="showModule('sopa')">SOPA DE LETRAS</button>
<button class="ray r2" onclick="showModule('crucigrama')">CRUCIGRAMA</button>
<button class="ray r3" onclick="showModule('quiz')">CUESTIONARIO</button>
<button class="ray r4" onclick="showModule('sudoku')">SUDOKU</button>
<button class="ray r5" onclick="showModule('serpientes')">SERPIENTES</button>

<div class="sun">
<div>
<span class="eye"></span>
<span class="eye"></span>
</div>
<div class="smile"></div>
</div>

</div>
</div>

<!-- ================= SOPA ================= -->

<div id="sopa" class="screen">

<div class="module">

<h2 class="text-center mb-4">Sopa de Letras</h2>

<div class="d-flex gap-4">

<div id="wordGrid" class="word-grid"></div>

<div>
<h4>Palabras</h4>
<ul class="word-list">
<li id="ROJO">ROJO</li>
<li id="AZUL">AZUL</li>
<li id="AMARILLO">AMARILLO</li>
<li id="VERDE">VERDE</li>
</ul>

<h4 id="timer">60</h4>

<button class="btn btn-success mb-2" onclick="startSopa()">Iniciar</button>
<button class="btn btn-warning mb-2" onclick="hint()">Pista (+10)</button>
<button class="btn btn-info mb-2" onclick="pauseSopa()">Pausa</button>
<button class="btn btn-danger mb-2" onclick="resetSopa()">Reset</button>
<button class="btn btn-secondary" onclick="backMenu()">Inicio</button>

</div>

</div>

</div>
</div>

<!-- ================= CRUCIGRAMA ================= -->

<div id="crucigrama" class="screen">

<div class="module">

<h2>Crucigrama de Animales</h2>

<p><b>Palabras:</b>
PERRO, GATO, TIGRE, LEON, CEBRA, MONO, LOBO, OSO, RANA, VACA
</p>

<div id="crossword" class="crossword"></div>

<button class="btn btn-primary mt-3" onclick="checkCrossword()">Verificar</button>
<button class="btn btn-secondary mt-3" onclick="backMenu()">Inicio</button>

</div>
</div>

<!-- ================= QUIZ ================= -->

<div id="quiz" class="screen">

<div class="module" style="max-width:700px;">

<h2>Historia de la Ciencia</h2>

<div id="quizContainer"></div>

<button class="btn btn-secondary mt-3" onclick="backMenu()">Inicio</button>

</div>
</div>

<!-- ================= SUDOKU ================= -->

<div id="sudoku" class="screen">

<div class="module">

<h2>Sudoku</h2>

<div id="sudokuGrid" class="sudoku-grid"></div>

<div class="mt-3">
<button class="btn btn-success" onclick="generateSudoku()">Nuevo Juego</button>
<button class="btn btn-primary" onclick="checkSudoku()">Verificar</button>
<button class="btn btn-secondary" onclick="backMenu()">Inicio</button>
</div>

</div>
</div>

<!-- ================= SERPIENTES ================= -->

<div id="serpientes" class="screen">

<div class="module text-center">

<h2>Serpientes y Escaleras</h2>

<div id="board" class="board mb-3"></div>

<h4 id="diceResult">Lanza el dado</h4>

<button class="btn btn-warning" onclick="rollDice()">🎲 Lanzar Dado</button>
<button class="btn btn-secondary" onclick="backMenu()">Inicio</button>

<div id="eventPanel" class="mt-3"></div>

</div>
</div>

<script>

/* =========================
NAVEGACION
========================= */

function showModule(id){
    document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
}

function backMenu(){
    document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
    document.getElementById('menu').classList.add('active');
}

function toggleTheme(){
    document.body.classList.toggle('light-mode');
}

/* =========================
SOPA DE LETRAS
========================= */

const words = ["ROJO","AZUL","AMARILLO","VERDE"];
let selected = [];
let foundWords = [];

const gridSize = 12;
const grid = [];

function createGrid(){

    const container = document.getElementById("wordGrid");
    container.innerHTML="";

    for(let i=0;i<gridSize;i++){
        grid[i]=[];
        for(let j=0;j<gridSize;j++){
            grid[i][j] = String.fromCharCode(65 + Math.floor(Math.random()*26));
        }
    }

    // insertar palabras
    placeWord("ROJO",0,0,0,1);
    placeWord("AZUL",2,0,0,1);
    placeWord("AMARILLO",0,5,1,0);
    placeWord("VERDE",6,6,1,1);

    for(let i=0;i<gridSize;i++){
        for(let j=0;j<gridSize;j++){

            const cell = document.createElement("div");
            cell.className="cell";
            cell.innerText=grid[i][j];
            cell.dataset.row=i;
            cell.dataset.col=j;

            cell.onclick=()=>selectCell(cell);

            container.appendChild(cell);
        }
    }
}

function placeWord(word,row,col,dr,dc){
    for(let i=0;i<word.length;i++){
        grid[row+i*dr][col+i*dc]=word[i];
    }
}

function selectCell(cell){

    cell.classList.toggle("selected");

    selected.push(cell.innerText);

    let formed = selected.join("");

    words.forEach(word=>{
        if(formed.includes(word) && !foundWords.includes(word)){
            foundWords.push(word);
            document.getElementById(word).classList.add("found-word");

            document.querySelectorAll(".selected").forEach(c=>{
                c.classList.add("found");
            });

            Swal.fire("Excelente","Encontraste "+word,"success");

            if(foundWords.length===words.length){
                Swal.fire("GANASTE","Completaste la sopa","success");
            }
        }
    });
}

let time=60;
let timerInterval;
let paused=false;

function startSopa(){

    clearInterval(timerInterval);

    timerInterval = setInterval(()=>{

        if(!paused){
            time--;
            document.getElementById("timer").innerText=time;

            if(time<=0){
                clearInterval(timerInterval);

                Swal.fire("Tiempo terminado","Perdiste","error");

                resetSopa();
            }
        }

    },1000);
}

function pauseSopa(){
    paused=!paused;
}

function hint(){
    time+=10;
}

function resetSopa(){

    time=60;
    foundWords=[];
    selected=[];

    document.getElementById("timer").innerText=time;

    document.querySelectorAll(".word-list li").forEach(li=>{
        li.classList.remove("found-word");
    });

    createGrid();
}

/* =========================
CRUCIGRAMA
========================= */

const crosswordWords = [
"PERRO","GATO","TIGRE","LEON","CEBRA",
"MONO","LOBO","OSO","RANA","VACA"
];

function generateCrossword(){

    const size=15;
    const board=[];

    for(let i=0;i<size;i++){
        board[i]=[];
        for(let j=0;j<size;j++){
            board[i][j]="";
        }
    }

    crosswordWords.forEach((word,index)=>{

        let row=index+1;

        for(let i=0;i<word.length;i++){
            board[row][i+2]=word[i];
        }

    });

    const container=document.getElementById("crossword");
    container.innerHTML="";

    for(let i=0;i<size;i++){
        for(let j=0;j<size;j++){

            if(board[i][j]===""){
                const black=document.createElement("div");
                black.className="black";
                container.appendChild(black);
            }else{
                const input=document.createElement("input");
                input.maxLength=1;
                input.className="cross-cell";
                input.dataset.letter=board[i][j];
                container.appendChild(input);
            }
        }
    }
}

function checkCrossword(){

    let correct=true;

    document.querySelectorAll(".cross-cell").forEach(cell=>{
        if(cell.value.toUpperCase()!==cell.dataset.letter){
            correct=false;
        }
    });

    if(correct){
        Swal.fire("Excelente","Crucigrama completado","success");
    }else{
        Swal.fire("Incorrecto","Hay errores","error");
    }
}

/* =========================
QUIZ
========================= */

const questions = [

{
q:"¿Quién propuso la teoría de la relatividad?",
o:["Newton","Einstein","Tesla","Darwin"],
a:1
},

{
q:"¿Quién descubrió la gravedad?",
o:["Newton","Galileo","Edison","Bohr"],
a:0
},

{
q:"¿Quién formuló la teoría de la evolución?",
o:["Tesla","Darwin","Curie","Copérnico"],
a:1
},

{
q:"¿Quién descubrió la penicilina?",
o:["Fleming","Pasteur","Galileo","Faraday"],
a:0
},

{
q:"¿Qué científico estudió el sistema heliocéntrico?",
o:["Copérnico","Newton","Tesla","Mendel"],
a:0
},

{
q:"¿Quién descubrió la radiactividad?",
o:["Curie","Tesla","Bohr","Aristóteles"],
a:0
},

{
q:"¿Quién inventó la bombilla?",
o:["Edison","Newton","Einstein","Faraday"],
a:0
},

{
q:"¿Quién estudió la genética con guisantes?",
o:["Mendel","Darwin","Tesla","Curie"],
a:0
},

{
q:"¿Quién formuló las leyes del movimiento?",
o:["Newton","Bohr","Galileo","Faraday"],
a:0
},

{
q:"¿Quién estudió la electricidad?",
o:["Faraday","Darwin","Tesla","Pasteur"],
a:0
}

];

let score=0;
let current=0;

function loadQuestion(){

    if(current>=questions.length){

        Swal.fire(
            "Resultado Final",
            "Correctas: "+score+" de 10",
            "info"
        );

        return;
    }

    const q=questions[current];

    let html=`<h4>${q.q}</h4>`;

    q.o.forEach((opt,index)=>{
        html+=`
        <button class="btn btn-outline-light option-btn"
        onclick="answer(${index})">
        ${opt}
        </button>`;
    });

    document.getElementById("quizContainer").innerHTML=html;
}

function answer(index){

    const q=questions[current];

    if(index===q.a){
        score++;
        Swal.fire("Correcto","","success");
    }else{
        Swal.fire("Incorrecto","","error");
    }

    current++;

    loadQuestion();
}

/* =========================
SUDOKU
========================= */

const sudokuPuzzle = [
[5,3,'','',7,'','','',''],
[6,'','',1,9,5,'','',''],
['',9,8,'','','','',6,''],
[8,'','','',6,'','','',3],
[4,'','',8,'',3,'','',1],
[7,'','','',2,'','','',6],
['',6,'','','','',2,8,''],
['','','',4,1,9,'','',5],
['','','','',8,'','',7,9]
];

const sudokuSolution = [
[5,3,4,6,7,8,9,1,2],
[6,7,2,1,9,5,3,4,8],
[1,9,8,3,4,2,5,6,7],
[8,5,9,7,6,1,4,2,3],
[4,2,6,8,5,3,7,9,1],
[7,1,3,9,2,4,8,5,6],
[9,6,1,5,3,7,2,8,4],
[2,8,7,4,1,9,6,3,5],
[3,4,5,2,8,6,1,7,9]
];

function generateSudoku(){

    const grid=document.getElementById("sudokuGrid");
    grid.innerHTML="";

    for(let i=0;i<9;i++){
        for(let j=0;j<9;j++){

            const input=document.createElement("input");

            if(sudokuPuzzle[i][j]!==''){
                input.value=sudokuPuzzle[i][j];
                input.disabled=true;
                input.classList.add("fixed");
            }

            input.dataset.row=i;
            input.dataset.col=j;

            grid.appendChild(input);
        }
    }
}

function checkSudoku(){

    document.querySelectorAll("#sudokuGrid input").forEach(input=>{

        const r=input.dataset.row;
        const c=input.dataset.col;

        if(input.value==sudokuSolution[r][c]){
            input.classList.add("correct");
            input.classList.remove("wrong");
        }else{
            input.classList.add("wrong");
            input.classList.remove("correct");
        }

    });
}

/* =========================
SERPIENTES
========================= */

let playerPos=1;

const snakes={
16:6,
47:26,
49:11,
56:53,
62:19
};

const ladders={
2:38,
7:14,
8:31,
15:26,
21:42
};

function createBoard(){

    const board=document.getElementById("board");
    board.innerHTML="";

    for(let i=100;i>=1;i--){

        const square=document.createElement("div");
        square.className="square";
        square.id="sq"+i;
        square.innerText=i;

        if(i===playerPos){

            const p=document.createElement("div");
            p.className="player";
            square.appendChild(p);
        }

        board.appendChild(square);
    }
}

function rollDice(){

    let dice=Math.floor(Math.random()*6)+1;

    document.getElementById("diceResult").innerText=
    "Salió: "+dice;

    playerPos+=dice;

    if(playerPos>100){
        playerPos-=dice;
    }

    if(snakes[playerPos]){
        playerPos=snakes[playerPos];

        document.getElementById("eventPanel").innerHTML=
        "<h5>🐍 Bajaste por una serpiente</h5>";
    }

    if(ladders[playerPos]){
        playerPos=ladders[playerPos];

        document.getElementById("eventPanel").innerHTML=
        "<h5>🪜 Subiste una escalera</h5>";
    }

    if(playerPos===100){
        Swal.fire("GANASTE","Llegaste a la casilla 100","success");
        playerPos=1;
    }

    createBoard();
}

/* =========================
INICIO
========================= */

createGrid();
generateCrossword();
loadQuestion();
generateSudoku();
createBoard();

</script>

</body>
</html># informatica203
