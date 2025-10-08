<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Informe de Guardia Pasiva</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap" rel="stylesheet">
<style>
:root {
  --azul: #1f3c88;
  --gris-fondo: #f5f7fb;
  --borde: #d4dae3;
  --texto: #333;
}

body {
  font-family: 'Inter', sans-serif;
  background: var(--gris-fondo);
  margin: 20px 0;
  color: var(--texto);
  text-align: center;
}

.container {
  display: block;
  text-align: left;
  width: 700px;
  margin: 0 auto;
  padding: 30px 40px;
  background: white;
  border-radius: 14px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  box-sizing: border-box;
}

header {
  text-align: center;
  margin-bottom: 30px;
  border-bottom: 3px solid var(--azul);
  padding-bottom: 10px;
}

header h1 {
  color: var(--azul);
  font-size: 26px;
  font-weight: 600;
  margin: 0;
}

label {
  font-weight: 600;
  display: block;
  margin-bottom: 6px;
  color: var(--azul);
}

input[type="text"], input[type="datetime-local"], select {
  width: 100%;
  padding: 12px;
  border: 1px solid var(--borde);
  border-radius: 8px;
  font-size: 15px;
  background: #f0f3fa;
  box-sizing: border-box;
}

.editable {
  width: 100%;
  min-height: 100px;
  border: 1px solid var(--borde);
  border-radius: 8px;
  background: #f0f3fa;
  padding: 12px;
  font-size: 15px;
  line-height: 1.5;
  box-sizing: border-box;
  white-space: pre-wrap;
  word-wrap: break-word;
  overflow-wrap: break-word;
  outline: none;
}

.editable:focus {
  background: #fff;
  border-color: var(--azul);
  box-shadow: 0 0 6px rgba(31,60,136,0.2);
}

.row {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  page-break-inside: avoid;
}

.col {
  flex: 1;
  min-width: 260px;
}

.section {
  margin-bottom: 25px;
  page-break-inside: avoid;
  page-break-before: auto;
  page-break-after: auto;
}

.images-preview {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 10px;
  page-break-inside: avoid;
}

.images-preview img {
  width: 120px;
  height: 120px;
  object-fit: cover;
  border-radius: 10px;
  border: 2px solid var(--borde);
  page-break-inside: avoid;
}

.button-group {
  text-align: center;
  margin-top: 35px;
}

button {
  background: var(--azul);
  color: white;
  border: none;
  padding: 14px 28px;
  font-size: 16px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
}

button:hover {
  background: #294ea7;
}

@media print {
  body {
    background: white;
    margin: 0;
    padding: 0;
    text-align: center;
  }

  .container {
    width: 700px;
    margin: 0 auto;
    padding: 30px 40px;
    box-shadow: none;
    border-radius: 0;
    page-break-inside: avoid;
  }

  .section, .row, .images-preview {
    page-break-inside: avoid;
  }

  .editable {
    white-space: pre-wrap !important;
    word-wrap: break-word !important;
    overflow-wrap: break-word !important;
  }

  .images-preview img {
    page-break-inside: avoid;
    height: auto;
    max-width: 120px;
  }

  button, input[type="file"] {
    display: none;
  }
}
</style>
</head>
<body>

<div class="container" id="informe">
  <header>
    <h1>Informe de Guardia Pasiva</h1>
  </header>

  <div class="section">
    <div class="row">
      <div class="col">
        <label>Fecha y hora</label>
        <input type="datetime-local" id="fecha">
      </div>
      <div class="col">
        <label>Reportante</label>
        <input type="text" id="reportante" placeholder="Nombre del reportante">
      </div>
      <div class="col">
        <label>Técnico</label>
        <input type="text" id="tecnico" placeholder="Nombre del técnico">
      </div>
    </div>
  </div>

  <div class="section">
    <label>Asunto</label>
    <input type="text" id="asunto" placeholder="Ejemplo: Caída de cámaras en perímetro norte">
  </div>

  <div class="section">
    <label>Detalle del evento</label>
    <div class="editable" id="detalle" contenteditable="true" placeholder="Describa brevemente la situación..."></div>
  </div>

  <div class="section">
    <div class="row">
      <div class="col">
        <label>Área</label>
        <select id="area" onchange="actualizarElementos()">
          <option value="">Seleccionar área</option>
          <option value="seguridad">Seguridad</option>
          <option value="sistemas">Sistemas</option>
          <option value="operaciones">Operaciones</option>
        </select>
      </div>
      <div class="col">
        <label>Elemento afectado</label>
        <select id="elemento">
          <option value="">Seleccione un área primero</option>
        </select>
      </div>
    </div>
  </div>

  <div class="section">
    <label>Evidencia fotográfica</label>
    <input type="file" id="imagenes" multiple accept="image/*" onchange="mostrarImagenes(event)">
    <div class="images-preview" id="preview"></div>
  </div>

  <div class="section">
    <label>Observaciones / Acciones realizadas</label>
    <div class="editable" id="observaciones" contenteditable="true" placeholder="Detalle las acciones realizadas o notas adicionales..."></div>
  </div>

  <div class="button-group">
    <button onclick="guardarPDF()">Guardar como PDF</button>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
<script>
document.getElementById("fecha").value = new Date().toISOString().slice(0,16);

const elementos = {
  seguridad: ["Cable UTP dañado","Cámara","Domo","Extensor Ethernet","Fuente","Tamper microfónico","Radar","Teclado Software House","Lector de TAG","Placa I-Star","RM4","Problema físico de barrera"],
  sistemas: ["Térmica baja dentro del rack","Cable FO dañado","Patchcord FO","Switch","UPS","Radio enlace"],
  operaciones: ["Térmica baja fuera del rack","No llega tensión al rack"]
};

function actualizarElementos() {
  const area = document.getElementById("area").value;
  const elementoSelect = document.getElementById("elemento");
  elementoSelect.innerHTML = "";
  if (!area) {
    elementoSelect.innerHTML = "<option value=''>Seleccione un área primero</option>";
    return;
  }
  elementos[area].forEach(el => {
    const option = document.createElement("option");
    option.text = el;
    elementoSelect.add(option);
  });
}

function mostrarImagenes(event) {
  const preview = document.getElementById("preview");
  preview.innerHTML = "";
  Array.from(event.target.files).forEach(file => {
    const reader = new FileReader();
    reader.onload = e => {
      const img = document.createElement("img");
      img.src = e.target.result;
      img.crossOrigin = "anonymous";
      preview.appendChild(img);
    };
    reader.readAsDataURL(file);
  });
}

function guardarPDF() {
  const element = document.getElementById("informe");
  const opt = {
    margin:       [0.5, 0.5],
    filename:     'informe_guardia.pdf',
    image:        { type: 'jpeg', quality: 0.98 },
    html2canvas:  { scale: 2, useCORS: true },
    jsPDF:        { unit: 'in', format: 'a4', orientation: 'portrait' },
    pagebreak:    { mode: ['avoid-all', 'css', 'legacy'] }
  };
  html2pdf().set(opt).from(element).save();
}
</script>
</body>
</html>
