<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>ArmyTube – Views dos MVs do BTS</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
  <style>
    * { margin:0; padding:0; box-sizing:border-box; }
    body { font-family:'Montserrat', sans-serif; background-color:#0b0b0b; color:#fff; display:flex; flex-direction:column; min-height:100vh; }
    header { padding:50px 20px; background: linear-gradient(135deg,#e62117,#b30000); text-align:center; color:#fff; box-shadow:0 10px 30px rgba(0,0,0,0.6); border-bottom:5px solid #fff; }
    header h1 { font-size:3rem; letter-spacing:2px; text-transform:uppercase; text-shadow:2px 2px 10px rgba(0,0,0,0.6); margin-bottom:15px; }
    header p { font-size:1.2rem; color:#ffcccc; max-width:700px; margin:0 auto; line-height:1.5; }
    main { flex:1; padding:40px 20px; display:flex; flex-direction:column; align-items:center; }
    canvas { max-width:1000px; width:90%; background:#1a1a1a; border-radius:25px; padding:40px; box-shadow:0 15px 50px rgba(230,0,38,0.5); transition: transform 0.3s ease; }
    canvas:hover { transform:scale(1.02); }
    footer { padding:20px; background-color:#111; text-align:center; color:#e62117; font-weight:500; box-shadow:0 -5px 25px rgba(0,0,0,0.5); }
    select { margin:20px; padding:10px 15px; border-radius:8px; border:none; font-size:16px; font-weight:bold; }
    @media(max-width:768px){ header h1{font-size:2.2rem;} header p{font-size:1rem;} canvas{padding:25px;} }
  </style>
</head>
<body>

<header>
  <h1>ArmyTube</h1>
  <p>Veja as views dos MVs do BTS em tempo real. Interativo, elegante e moderno – feito para ARMYs que acompanham cada conquista!</p>
</header>

<main>
  <div>
    <select id="filterSelect">
      <option value="all">Todos os MVs</option>
      <option value="Dynamite">Dynamite</option>
      <option value="Butter">Butter</option>
      <option value="Yet To Come">Yet To Come</option>
      <option value="Life Goes On">Life Goes On</option>
      <option value="Permission to Dance">Permission to Dance</option>
    </select>
  </div>
  <canvas id="mvChart"></canvas>
</main>

<footer>
  &copy; 2025 ArmyTube – Dados do YouTube
</footer>

<script>
const apiKey = "SUA_API_KEY_AQUI"; // Coloque sua API Key
const videos = [
  {id:"gdZLi9oWNZg", name:"Dynamite"},
  {id:"WMweEpGlu_U", name:"Butter"},
  {id:"mbv7HcQDGdM", name:"Yet To Come"},
  {id:"co8P8l0bF9Q", name:"Life Goes On"},
  {id:"kTlv5_Bs8aw", name:"Permission to Dance"}
];

let chart;

async function fetchViews(videoId){
  const res = await fetch(`https://www.googleapis.com/youtube/v3/videos?part=statistics&id=${videoId}&key=${apiKey}`);
  const data = await res.json();
  return parseInt(data.items[0].statistics.viewCount);
}

async function updateChart(filter="all"){
  const labels = [];
  const viewsArray = [];

  for(let video of videos){
    if(filter!=="all" && video.name!==filter) continue;
    const views = await fetchViews(video.id);
    labels.push(video.name);
    viewsArray.push(views);
  }

  const ctx = document.getElementById('mvChart').getContext('2d');
  const gradient = ctx.createLinearGradient(0,0,0,400);
  gradient.addColorStop(0,"#e62117");
  gradient.addColorStop(1,"#000");

  if(chart) chart.destroy();

  chart = new Chart(ctx,{
    type:'bar',
    data:{
      labels:labels,
      datasets:[{
        label:'Views',
        data:viewsArray,
        backgroundColor:gradient,
        borderColor:'#b30000',
        borderWidth:2,
        hoverBackgroundColor:'#ff3333'
      }]
    },
    options:{
      responsive:true,
      animation:{ duration:1800, easing:'easeOutQuart' },
      plugins:{
        legend:{ display:false },
        tooltip:{
          callbacks:{
            label:function(context){
              return ` ${context.dataset.label}: ${context.raw.toLocaleString()} views`;
            }
          }
        }
      },
      scales:{
        y:{ beginAtZero:true, ticks:{ color:'#e62117', font:{ weight:'bold', size:14 } }, grid:{ color:'rgba(255,0,0,0.1)' } },
        x:{ ticks:{ color:'#fff', font:{ weight:'bold', size:14 } }, grid:{ display:false } }
      }
    }
  });
}

// Inicializa o gráfico com todos os MVs
updateChart();

// Filtro interativo
document.getElementById("filterSelect").addEventListener("change",(e)=>{
  updateChart(e.target.value);
});
</script>

</body>
</html>
