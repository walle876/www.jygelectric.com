<!DOCTYPE html><html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cotizador JYG Electric</title>
<style>
body{font-family:Arial;margin:0;background:#0f172a;color:#fff}
header{background:#111827;padding:20px;text-align:center}
.logo{font-size:28px;font-weight:bold;color:#22c55e}
.container{padding:20px}
.card{background:#1f2937;padding:15px;margin-bottom:15px;border-radius:10px}
input, textarea{width:100%;padding:8px;margin:5px 0;border:none;border-radius:5px}
button{background:#22c55e;color:#000;padding:10px;border:none;border-radius:5px;cursor:pointer}
.total{font-size:20px;margin-top:20px}
</style>
</head>
<body>
<header>
<div class="logo">⚡ JYG Electric</div>
<p>Cotizador Profesional</p>
</header><div class="container" id="jobs"></div><div class="container">
<button onclick="addJob()">+ Agregar Trabajo</button>
<div class="total">Total: € <span id="total">0</span></div>
</div><script>
let count = 0;
function addJob(){
 count++;
 let div = document.createElement('div');
 div.className='card';
 div.innerHTML=`
 <h3>Trabajo ${count}</h3>
 <input type='file'>
 <textarea placeholder='Descripción del trabajo'></textarea> <input type='number' placeholder='Costo de materiales' oninput='calculate()'>
 <input type='number' placeholder='Mano de obra' oninput='calculate()'>
 `;
 document.getElementById('jobs').appendChild(div);
}function calculate(){ let total=0; document.querySelectorAll("input[type='number']").forEach(i=>{ total+=Number(i.value)||0; }); document.getElementById('total').innerText=total.toFixed(2); }

for(let i=0;i<3;i++) addJob(); </script>

</body>
</html>
