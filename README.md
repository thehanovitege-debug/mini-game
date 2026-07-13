<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>周期表 — Interactive Periodic Table</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #090d13;
    --bg-grid: #0d131b;
    --panel: #121a25;
    --panel-2: #17202c;
    --line: #232f3d;
    --text: #e9eef3;
    --sub: #8695a7;
    --sub-dim: #566374;

    --c-alkali: #ff6b6b;
    --c-alkaline: #ffb15e;
    --c-transition: #5b9cf6;
    --c-post: #4ad991;
    --c-metalloid: #2dd4bf;
    --c-nonmetal: #ffd93d;
    --c-halogen: #ff8fc7;
    --c-noble: #b18cf7;
    --c-lantha: #38c6f4;
    --c-actinide: #f4749b;
    --c-unknown: #5c6675;
  }

  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:
      radial-gradient(ellipse 900px 500px at 15% -10%, #101b2b 0%, transparent 60%),
      radial-gradient(ellipse 700px 500px at 100% 10%, #1a1230 0%, transparent 55%),
      var(--bg);
    color:var(--text);
    font-family:'Space Grotesk', sans-serif;
    min-height:100vh;
    padding:28px 20px 60px;
  }

  .mono{font-family:'JetBrains Mono', monospace;}

  header{
    max-width:1400px;
    margin:0 auto 22px;
    display:flex;
    flex-wrap:wrap;
    justify-content:space-between;
    align-items:flex-end;
    gap:16px;
    border-bottom:1px solid var(--line);
    padding-bottom:18px;
  }
  header h1{
    font-size:26px;
    letter-spacing:0.02em;
    margin:0 0 4px;
    font-weight:700;
  }
  header h1 span{
    color:var(--sub-dim);
    font-weight:500;
    font-size:14px;
    margin-left:10px;
    font-family:'JetBrains Mono', monospace;
    letter-spacing:0;
  }
  header p{
    margin:0;
    color:var(--sub);
    font-size:13px;
  }

  .search-wrap{
    display:flex;
    align-items:center;
    gap:10px;
  }
  #search{
    background:var(--panel);
    border:1px solid var(--line);
    color:var(--text);
    padding:9px 14px;
    border-radius:8px;
    font-family:'JetBrains Mono', monospace;
    font-size:13px;
    width:220px;
    outline:none;
    transition:border-color .15s;
  }
  #search:focus{border-color:#5b9cf6;}
  #search::placeholder{color:var(--sub-dim);}

  .layout{
    max-width:1400px;
    margin:0 auto;
    display:grid;
    grid-template-columns: 1fr;
    gap:20px;
  }

  /* legend / filter */
  .legend{
    display:flex;
    flex-wrap:wrap;
    gap:8px;
    margin-bottom:4px;
  }
  .legend button{
    display:flex;
    align-items:center;
    gap:6px;
    background:var(--panel);
    border:1px solid var(--line);
    color:var(--sub);
    font-family:'Space Grotesk', sans-serif;
    font-size:12px;
    padding:6px 10px 6px 8px;
    border-radius:20px;
    cursor:pointer;
    transition:all .15s;
  }
  .legend button:hover{ color:var(--text); border-color:#3a4a5e; }
  .legend button.active{ background:var(--panel-2); color:var(--text); border-color:#3a4a5e; }
  .legend .dot{ width:9px; height:9px; border-radius:50%; flex:none; }
  .legend button.dim{ opacity:0.35; }

  /* grid */
  .table-scroll{
    overflow-x:auto;
    padding-bottom:8px;
  }
  #grid{
    display:grid;
    grid-template-columns: repeat(18, 54px);
    grid-template-rows: repeat(10, 54px);
    gap:4px;
    width:max-content;
    margin:0 auto;
  }

  .cell{
    position:relative;
    border-radius:6px;
    background:var(--panel);
    border:1px solid var(--line);
    cursor:pointer;
    padding:4px 5px;
    display:flex;
    flex-direction:column;
    justify-content:space-between;
    overflow:hidden;
    transition: transform .12s ease, box-shadow .12s ease, border-color .12s ease, opacity .15s;
  }
  .cell::before{
    content:"";
    position:absolute; left:0; top:0; bottom:0; width:3px;
    background:var(--accent, var(--sub-dim));
  }
  .cell:hover{
    transform:translateY(-2px);
    border-color:var(--accent, #3a4a5e);
    box-shadow:0 6px 16px -6px rgba(0,0,0,.6);
    z-index:2;
  }
  .cell.selected{
    border-color:var(--accent);
    box-shadow:0 0 0 2px var(--accent), 0 8px 20px -6px rgba(0,0,0,.7);
    z-index:3;
  }
  .cell.dim{ opacity:0.18; }
  .cell .num{ font-family:'JetBrains Mono', monospace; font-size:9px; color:var(--sub); }
  .cell .sym{ font-size:17px; font-weight:700; line-height:1; color:var(--text); }
  .cell .name{ font-size:7.5px; color:var(--sub); line-height:1.1; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }

  .cell.placeholder{
    background:transparent;
    border:1px dashed var(--line);
    cursor:default;
    justify-content:center;
    align-items:center;
    color:var(--sub-dim);
    font-size:10px;
  }
  .cell.placeholder::before{ display:none; }
  .cell.placeholder:hover{ transform:none; box-shadow:none; }

  /* detail panel */
  #detail{
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:14px;
    padding:22px 24px;
    display:grid;
    grid-template-columns: 220px 1fr 260px;
    gap:26px;
    align-items:center;
    min-height:190px;
  }
  #detail.empty{
    grid-template-columns: 1fr;
    justify-items:center;
    text-align:center;
    color:var(--sub);
    font-size:13px;
  }
  #detail .big-tile{
    aspect-ratio:1;
    border-radius:14px;
    border:1px solid var(--line);
    background:var(--panel-2);
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    position:relative;
    overflow:hidden;
  }
  #detail .big-tile::before{
    content:"";
    position:absolute; inset:0;
    background:linear-gradient(160deg, var(--accent) 0%, transparent 45%);
    opacity:0.16;
  }
  #detail .big-tile .num{ font-family:'JetBrains Mono', monospace; font-size:13px; color:var(--sub); position:relative; }
  #detail .big-tile .sym{ font-size:54px; font-weight:700; color:var(--text); line-height:1; position:relative; }
  #detail .big-tile .mass{ font-family:'JetBrains Mono', monospace; font-size:12px; color:var(--sub); position:relative; }

  #detail .info h2{
    font-size:22px;
    margin:0 0 2px;
  }
  #detail .info .jp-name{
    color:var(--accent);
    font-size:14px;
    margin:0 0 14px;
    font-weight:500;
  }
  #detail .info .rows{
    display:grid;
    grid-template-columns: repeat(2, minmax(0,1fr));
    gap:8px 20px;
  }
  #detail .info .row{
    display:flex;
    justify-content:space-between;
    border-bottom:1px solid var(--line);
    padding:4px 0;
    font-size:12.5px;
  }
  #detail .info .row .k{ color:var(--sub); }
  #detail .info .row .v{ font-family:'JetBrains Mono', monospace; }

  #orbit-wrap{
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:8px;
  }
  #orbit-wrap .caption{
    font-size:10.5px;
    color:var(--sub-dim);
    text-align:center;
    font-family:'JetBrains Mono', monospace;
  }

  footer{
    max-width:1400px;
    margin:26px auto 0;
    color:var(--sub-dim);
    font-size:11.5px;
    text-align:center;
    line-height:1.7;
  }

  @media (max-width: 900px){
    #grid{ grid-template-columns: repeat(18, 34px); grid-template-rows: repeat(10, 34px); gap:2px;}
    .cell .sym{ font-size:11px; }
    .cell .name{ display:none; }
    .cell .num{ font-size:7px; }
    #detail{ grid-template-columns:1fr; }
    #detail .big-tile{ width:140px; margin:0 auto; }
  }

  @media (prefers-reduced-motion: reduce){
    .cell, #detail .big-tile, .orbit-e { transition:none !important; animation:none !important; }
  }
</style>
</head>
<body>

<header>
  <div>
    <h1>周期表<span>PERIODIC TABLE OF ELEMENTS — 118 elements</span></h1>
    <p>元素をクリックすると、詳細データと電子配置モデルが表示されます。</p>
  </div>
  <div class="search-wrap">
    <input id="search" type="text" placeholder="元素名・記号・原子番号で検索…" autocomplete="off">
  </div>
</header>

<div class="layout">
  <div class="legend" id="legend"></div>

  <div class="table-scroll">
    <div id="grid"></div>
  </div>

  <div id="detail" class="empty">
    <div>元素をクリックすると、ここに詳細が表示されます。</div>
  </div>
</div>

<footer>
  電子殻モデルは概念的な近似(ボーアモデル簡略版)であり、量子力学的な軌道の厳密な表現ではありません。<br>
  原子量は IUPAC 標準原子量(2021年版相当)に基づく概算値です。
</footer>

<script>
/* ---------- element data ----------
   [number, symbol, englishName, japaneseName, atomicMass, category, row, col]
   category keys: alkali, alkaline, transition, post, metalloid, nonmetal, halogen, noble, lantha, actinide, unknown
------------------------------------- */
const ELEMENTS = [
[1,"H","Hydrogen","水素",1.008,"nonmetal",1,1],
[2,"He","Helium","ヘリウム",4.003,"noble",1,18],
[3,"Li","Lithium","リチウム",6.94,"alkali",2,1],
[4,"Be","Beryllium","ベリリウム",9.012,"alkaline",2,2],
[5,"B","Boron","ホウ素",10.81,"metalloid",2,13],
[6,"C","Carbon","炭素",12.011,"nonmetal",2,14],
[7,"N","Nitrogen","窒素",14.007,"nonmetal",2,15],
[8,"O","Oxygen","酸素",15.999,"nonmetal",2,16],
[9,"F","Fluorine","フッ素",18.998,"halogen",2,17],
[10,"Ne","Neon","ネオン",20.180,"noble",2,18],
[11,"Na","Sodium","ナトリウム",22.990,"alkali",3,1],
[12,"Mg","Magnesium","マグネシウム",24.305,"alkaline",3,2],
[13,"Al","Aluminium","アルミニウム",26.982,"post",3,13],
[14,"Si","Silicon","ケイ素",28.085,"metalloid",3,14],
[15,"P","Phosphorus","リン",30.974,"nonmetal",3,15],
[16,"S","Sulfur","硫黄",32.06,"nonmetal",3,16],
[17,"Cl","Chlorine","塩素",35.45,"halogen",3,17],
[18,"Ar","Argon","アルゴン",39.948,"noble",3,18],
[19,"K","Potassium","カリウム",39.098,"alkali",4,1],
[20,"Ca","Calcium","カルシウム",40.078,"alkaline",4,2],
[21,"Sc","Scandium","スカンジウム",44.956,"transition",4,3],
[22,"Ti","Titanium","チタン",47.867,"transition",4,4],
[23,"V","Vanadium","バナジウム",50.942,"transition",4,5],
[24,"Cr","Chromium","クロム",51.996,"transition",4,6],
[25,"Mn","Manganese","マンガン",54.938,"transition",4,7],
[26,"Fe","Iron","鉄",55.845,"transition",4,8],
[27,"Co","Cobalt","コバルト",58.933,"transition",4,9],
[28,"Ni","Nickel","ニッケル",58.693,"transition",4,10],
[29,"Cu","Copper","銅",63.546,"transition",4,11],
[30,"Zn","Zinc","亜鉛",65.38,"transition",4,12],
[31,"Ga","Gallium","ガリウム",69.723,"post",4,13],
[32,"Ge","Germanium","ゲルマニウム",72.630,"metalloid",4,14],
[33,"As","Arsenic","ヒ素",74.922,"metalloid",4,15],
[34,"Se","Selenium","セレン",78.971,"nonmetal",4,16],
[35,"Br","Bromine","臭素",79.904,"halogen",4,17],
[36,"Kr","Krypton","クリプトン",83.798,"noble",4,18],
[37,"Rb","Rubidium","ルビジウム",85.468,"alkali",5,1],
[38,"Sr","Strontium","ストロンチウム",87.62,"alkaline",5,2],
[39,"Y","Yttrium","イットリウム",88.906,"transition",5,3],
[40,"Zr","Zirconium","ジルコニウム",91.224,"transition",5,4],
[41,"Nb","Niobium","ニオブ",92.906,"transition",5,5],
[42,"Mo","Molybdenum","モリブデン",95.95,"transition",5,6],
[43,"Tc","Technetium","テクネチウム",98,"transition",5,7],
[44,"Ru","Ruthenium","ルテニウム",101.07,"transition",5,8],
[45,"Rh","Rhodium","ロジウム",102.906,"transition",5,9],
[46,"Pd","Palladium","パラジウム",106.42,"transition",5,10],
[47,"Ag","Silver","銀",107.868,"transition",5,11],
[48,"Cd","Cadmium","カドミウム",112.414,"transition",5,12],
[49,"In","Indium","インジウム",114.818,"post",5,13],
[50,"Sn","Tin","スズ",118.710,"post",5,14],
[51,"Sb","Antimony","アンチモン",121.760,"metalloid",5,15],
[52,"Te","Tellurium","テルル",127.60,"metalloid",5,16],
[53,"I","Iodine","ヨウ素",126.904,"halogen",5,17],
[54,"Xe","Xenon","キセノン",131.293,"noble",5,18],
[55,"Cs","Caesium","セシウム",132.905,"alkali",6,1],
[56,"Ba","Barium","バリウム",137.327,"alkaline",6,2],
[57,"La","Lanthanum","ランタン",138.905,"lantha",6,3],
[72,"Hf","Hafnium","ハフニウム",178.49,"transition",6,4],
[73,"Ta","Tantalum","タンタル",180.948,"transition",6,5],
[74,"W","Tungsten","タングステン",183.84,"transition",6,6],
[75,"Re","Rhenium","レニウム",186.207,"transition",6,7],
[76,"Os","Osmium","オスミウム",190.23,"transition",6,8],
[77,"Ir","Iridium","イリジウム",192.217,"transition",6,9],
[78,"Pt","Platinum","白金",195.084,"transition",6,10],
[79,"Au","Gold","金",196.967,"transition",6,11],
[80,"Hg","Mercury","水銀",200.592,"transition",6,12],
[81,"Tl","Thallium","タリウム",204.38,"post",6,13],
[82,"Pb","Lead","鉛",207.2,"post",6,14],
[83,"Bi","Bismuth","ビスマス",208.980,"post",6,15],
[84,"Po","Polonium","ポロニウム",209,"post",6,16],
[85,"At","Astatine","アスタチン",210,"halogen",6,17],
[86,"Rn","Radon","ラドン",222,"noble",6,18],
[87,"Fr","Francium","フランシウム",223,"alkali",7,1],
[88,"Ra","Radium","ラジウム",226,"alkaline",7,2],
[89,"Ac","Actinium","アクチニウム",227,"actinide",7,3],
[104,"Rf","Rutherfordium","ラザホージウム",267,"transition",7,4],
[105,"Db","Dubnium","ドブニウム",268,"transition",7,5],
[106,"Sg","Seaborgium","シーボーギウム",269,"transition",7,6],
[107,"Bh","Bohrium","ボーリウム",270,"transition",7,7],
[108,"Hs","Hassium","ハッシウム",269,"transition",7,8],
[109,"Mt","Meitnerium","マイトネリウム",278,"unknown",7,9],
[110,"Ds","Darmstadtium","ダームスタチウム",281,"unknown",7,10],
[111,"Rg","Roentgenium","レントゲニウム",282,"unknown",7,11],
[112,"Cn","Copernicium","コペルニシウム",285,"transition",7,12],
[113,"Nh","Nihonium","ニホニウム",286,"post",7,13],
[114,"Fl","Flerovium","フレロビウム",289,"post",7,14],
[115,"Mc","Moscovium","モスコビウム",290,"post",7,15],
[116,"Lv","Livermorium","リバモリウム",293,"post",7,16],
[117,"Ts","Tennessine","テネシン",294,"halogen",7,17],
[118,"Og","Oganesson","オガネソン",294,"noble",7,18],
[58,"Ce","Cerium","セリウム",140.116,"lantha",9,4],
[59,"Pr","Praseodymium","プラセオジム",140.908,"lantha",9,5],
[60,"Nd","Neodymium","ネオジム",144.242,"lantha",9,6],
[61,"Pm","Promethium","プロメチウム",145,"lantha",9,7],
[62,"Sm","Samarium","サマリウム",150.36,"lantha",9,8],
[63,"Eu","Europium","ユウロピウム",151.964,"lantha",9,9],
[64,"Gd","Gadolinium","ガドリニウム",157.25,"lantha",9,10],
[65,"Tb","Terbium","テルビウム",158.925,"lantha",9,11],
[66,"Dy","Dysprosium","ジスプロシウム",162.500,"lantha",9,12],
[67,"Ho","Holmium","ホルミウム",164.930,"lantha",9,13],
[68,"Er","Erbium","エルビウム",167.259,"lantha",9,14],
[69,"Tm","Thulium","ツリウム",168.934,"lantha",9,15],
[70,"Yb","Ytterbium","イッテルビウム",173.045,"lantha",9,16],
[71,"Lu","Lutetium","ルテチウム",174.967,"lantha",9,17],
[90,"Th","Thorium","トリウム",232.038,"actinide",10,4],
[91,"Pa","Protactinium","プロトアクチニウム",231.036,"actinide",10,5],
[92,"U","Uranium","ウラン",238.029,"actinide",10,6],
[93,"Np","Neptunium","ネプツニウム",237,"actinide",10,7],
[94,"Pu","Plutonium","プルトニウム",244,"actinide",10,8],
[95,"Am","Americium","アメリシウム",243,"actinide",10,9],
[96,"Cm","Curium","キュリウム",247,"actinide",10,10],
[97,"Bk","Berkelium","バークリウム",247,"actinide",10,11],
[98,"Cf","Californium","カリホルニウム",251,"actinide",10,12],
[99,"Es","Einsteinium","アインスタイニウム",252,"actinide",10,13],
[100,"Fm","Fermium","フェルミウム",257,"actinide",10,14],
[101,"Md","Mendelevium","メンデレビウム",258,"actinide",10,15],
[102,"No","Nobelium","ノーベリウム",259,"actinide",10,16],
[103,"Lr","Lawrencium","ローレンシウム",262,"actinide",10,17],
];

const CATEGORY_LABELS = {
  alkali: "アルカリ金属",
  alkaline: "アルカリ土類金属",
  transition: "遷移金属",
  post: "卑金属(典型金属)",
  metalloid: "半金属",
  nonmetal: "非金属",
  halogen: "ハロゲン",
  noble: "貴ガス",
  lantha: "ランタノイド",
  actinide: "アクチノイド",
  unknown: "性質未確定"
};

const SHELL_CAP = [2,8,18,32,32,18,8];

function shellConfig(z){
  let remaining = z;
  const shells = [];
  for(const cap of SHELL_CAP){
    if(remaining <= 0) break;
    const put = Math.min(cap, remaining);
    shells.push(put);
    remaining -= put;
  }
  return shells;
}

/* ---------- build legend ---------- */
const legendEl = document.getElementById("legend");
let activeCategory = null;

function buildLegend(){
  const allBtn = document.createElement("button");
  allBtn.textContent = "すべて表示";
  allBtn.className = "active";
  allBtn.dataset.cat = "";
  legendEl.appendChild(allBtn);

  Object.keys(CATEGORY_LABELS).forEach(cat=>{
    const btn = document.createElement("button");
    btn.dataset.cat = cat;
    const dot = document.createElement("span");
    dot.className = "dot";
    dot.style.background = `var(--c-${cat})`;
    btn.appendChild(dot);
    btn.appendChild(document.createTextNode(CATEGORY_LABELS[cat]));
    legendEl.appendChild(btn);
  });

  legendEl.addEventListener("click", (e)=>{
    const btn = e.target.closest("button");
    if(!btn) return;
    const cat = btn.dataset.cat;
    activeCategory = cat === "" ? null : cat;
    [...legendEl.children].forEach(b=> b.classList.toggle("active", b === btn));
    applyFilter();
  });
}

/* ---------- build grid ---------- */
const gridEl = document.getElementById("grid");
const cellByNumber = {};

function buildGrid(){
  ELEMENTS.forEach(el=>{
    const [num, sym, en, ja, mass, cat, row, col] = el;
    const cell = document.createElement("div");
    cell.className = "cell";
    cell.style.setProperty("--accent", `var(--c-${cat})`);
    cell.style.gridRow = row;
    cell.style.gridColumn = col;
    cell.dataset.num = num;
    cell.dataset.cat = cat;
    cell.dataset.search = (sym + en + ja + num).toLowerCase();
    cell.innerHTML = `
      <div class="num">${num}</div>
      <div class="sym">${sym}</div>
      <div class="name">${ja}</div>
    `;
    cell.addEventListener("click", ()=> selectElement(num));
    gridEl.appendChild(cell);
    cellByNumber[num] = {el, cellDom: cell};
  });

  // ランタノイド/アクチノイドの位置マーカー(メイン表側)
  addLabelCell(9,3,"57–71","La–Lu");
  addLabelCell(10,3,"89–103","Ac–Lr");
}

function addLabelCell(row,col,rangeTxt,label){
  const cell = document.createElement("div");
  cell.className = "cell placeholder";
  cell.style.gridRow = row;
  cell.style.gridColumn = col;
  cell.innerHTML = `<div style="text-align:center;line-height:1.3;">${rangeTxt}<br>${label}</div>`;
  gridEl.appendChild(cell);
}

/* ---------- filter ---------- */
function applyFilter(){
  const q = document.getElementById("search").value.trim().toLowerCase();
  Object.values(cellByNumber).forEach(({cellDom})=>{
    const cat = cellDom.dataset.cat;
    const matchesCat = !activeCategory || cat === activeCategory;
    const matchesSearch = !q || cellDom.dataset.search.includes(q);
    cellDom.classList.toggle("dim", !(matchesCat && matchesSearch));
  });
}

document.getElementById("search").addEventListener("input", applyFilter);

/* ---------- detail panel ---------- */
const detailEl = document.getElementById("detail");
let selectedNum = null;

function selectElement(num){
  selectedNum = num;
  Object.values(cellByNumber).forEach(({cellDom})=> cellDom.classList.remove("selected"));
  cellByNumber[num].cellDom.classList.add("selected");

  const [n, sym, en, ja, mass, cat, row, col] = cellByNumber[num].el;
  const shells = shellConfig(n);
  const configStr = shells.join(" · ");

  detailEl.classList.remove("empty");
  detailEl.style.setProperty("--accent", `var(--c-${cat})`);

  detailEl.innerHTML = `
    <div class="big-tile">
      <div class="num">${n}</div>
      <div class="sym">${sym}</div>
      <div class="mass">${mass}</div>
    </div>
    <div class="info">
      <h2>${en}</h2>
      <p class="jp-name">${ja} / ${CATEGORY_LABELS[cat]}</p>
      <div class="rows">
        <div class="row"><span class="k">原子番号</span><span class="v">${n}</span></div>
        <div class="row"><span class="k">原子量</span><span class="v">${mass}</span></div>
        <div class="row"><span class="k">周期</span><span class="v">${row}</span></div>
        <div class="row"><span class="k">族</span><span class="v">${col <= 18 && row <= 7 ? col : "—"}</span></div>
        <div class="row"><span class="k">分類</span><span class="v">${CATEGORY_LABELS[cat]}</span></div>
        <div class="row"><span class="k">電子殻構成</span><span class="v">${configStr}</span></div>
      </div>
    </div>
    <div id="orbit-wrap">
      ${renderOrbitSVG(shells, cat)}
      <div class="caption">電子殻モデル(簡略近似)</div>
    </div>
  `;
}

function renderOrbitSVG(shells, cat){
  const size = 220;
  const cx = size/2, cy = size/2;
  const maxR = 95;
  const step = shells.length > 1 ? maxR / shells.length : maxR;
  let rings = "";
  let electrons = "";

  shells.forEach((count, i)=>{
    const r = step * (i+1) * 0.78 + 14;
    rings += `<circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="var(--line)" stroke-width="1"/>`;
    const dur = (6 + i*2.4).toFixed(1);
    const dir = i % 2 === 0 ? "normal" : "reverse";
    for(let e=0; e<count; e++){
      const angleOffset = (360/count) * e;
      electrons += `
        <g style="transform-origin:${cx}px ${cy}px; animation: spin${i%2===0?'':'-rev'} ${dur}s linear infinite;">
          <circle cx="${cx + r}" cy="${cy}" r="3.2" fill="var(--c-${cat})" transform="rotate(${angleOffset} ${cx} ${cy})"/>
        </g>`;
    }
  });

  return `
  <svg width="${size}" height="${size}" viewBox="0 0 ${size} ${size}" style="overflow:visible;">
    <style>
      @keyframes spin { from{ transform:rotate(0deg);} to{ transform:rotate(360deg);} }
      @keyframes spin-rev { from{ transform:rotate(0deg);} to{ transform:rotate(-360deg);} }
    </style>
    ${rings}
    <circle cx="${cx}" cy="${cy}" r="9" fill="var(--c-${cat})" opacity="0.9"/>
    ${electrons}
  </svg>`;
}

/* ---------- init ---------- */
buildLegend();
buildGrid();
</script>
</body>
</html>

