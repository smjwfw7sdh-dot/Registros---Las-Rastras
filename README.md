# Registros---Las-Rastras
Registro de Waste Burger King Las Rastras
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bitácora de Merma - Burger King</title>
  <meta name="theme-color" content="#D62300">
  
  <link href="https://db.onlinewebfonts.com/c/565a681be0eb6f1d92c6bc57c629ea35?family=Flame+Bold" rel="stylesheet">

  <script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore-compat.js"></script>
  
  <style>
    :root {
      --primary: #D62300;
      --secondary: #F58025;
      --light: #F5EBDC;
      --dark: #1c1c1c;
    }

    body { 
      font-family: 'Flame Bold', Impact, 'Arial Black', sans-serif; 
      background: #f4f4f4; 
      margin: 0; 
      padding: 0; 
    }

    h1, h2, h3, th, button { 
      font-family: 'Flame Bold', Impact, 'Arial Black', sans-serif; 
    }

    .container { 
      max-width: 1200px; 
      margin: 0 auto; 
      background: white; 
      border-radius: 12px; 
      box-shadow: 0 4px 15px rgba(0,0,0,0.2); 
      overflow: hidden; 
    }
    header { 
      background: var(--primary); 
      color: white; 
      padding: 18px; 
      text-align: center; 
    }
    .header-info { 
      background: #f8f8f8; 
      padding: 12px; 
      display: flex; 
      flex-wrap: wrap; 
      gap: 10px; 
      border-bottom: 3px solid var(--secondary); 
    }
    input, select, button { 
      padding: 12px; 
      margin: 6px 0; 
      border-radius: 8px; 
      border: 1px solid #ccc; 
      width: 100%; 
      box-sizing: border-box; 
      font-size: 16px; 
    }
    button { 
      background: var(--primary); 
      color: white; 
      font-weight: bold; 
      cursor: pointer; 
    }
    button:hover { background: var(--secondary); }
    .export-btn { background: var(--secondary); }

    table { width: 100%; border-collapse: collapse; margin-top: 10px; }
    th, td { padding: 12px; text-align: center; border-bottom: 1px solid #ddd; }
    th { background: var(--dark); color: white; }
    .resumen { background: var(--light); padding: 15px; margin: 15px 0; border-radius: 10px; border: 2px solid var(--secondary); text-align: center; font-weight: bold; font-size: 18px; }
    .delete-btn { background:#e74c3c; color:white; border:none; padding:8px 12px; border-radius:6px; font-size: 14px; }

    @media (max-width: 768px) {
      .header-info { flex-direction: column; }
      table { display: block; overflow-x: auto; white-space: nowrap; }
    }
  </style>
</head>
<body>

  <div class="container">
    <header>
      <h1>Bitácora de Merma</h1>
      <h2>BURGER KING</h2>
    </header>

    <div class="header-info">
      <input type="date" id="fecha" onchange="cambiarFecha()">
      <select id="turno">
        <option value="AM">AM</option>
        <option value="PM">PM</option>
        <option value="Trasnoche">Trasnoche</option>
      </select>
      <input type="text" id="responsable" placeholder="Nombre del responsable">
    </div>

    <div style="padding: 15px;">
      <h2>Registrar Nueva Merma</h2>
      
      <select id="categoria" onchange="cargarProductosPorCategoria()" style="margin-bottom:8px;">
        <option value="">Seleccionar Categoría...</option>
        <option value="Carnes">Carnes</option>
        <option value="Pan">Pan</option>
        <option value="Postres">Postres</option>
        <option value="Snacks">Snacks</option>
        <option value="Bebidas">Bebidas</option>
        <option value="Otros">Otros</option>
      </select>

      <select id="productoSelect" style="margin-bottom:12px;">
        <option value="">Seleccionar producto...</option>
      </select>
      
      <input type="time" id="hora">
      <input type="number" id="cantidad" placeholder="Cantidad" step="0.01">
      
      <select id="motivo">
        <option value="">Seleccionar Motivo...</option>
        <option value="Q">Q - Quemado</option>
        <option value="V">V - Vencido</option>
        <option value="C">C - Contaminado / Caído al piso</option>
        <option value="E">E - Error de preparación</option>
        <option value="D">D - Daño de fábrica o transporte</option>
      </select>
      
      <button onclick="agregarMerma()" style="margin-top:12px;">Registrar Merma</button>

      <div class="resumen" id="resumen">Total del día: <span id="totalMerma">0</span> unidades</div>

      <h2>Registros - <span id="fechaActual"></span></h2>
      <table id="tablaMermas">
        <thead>
          <tr>
            <th>Hora</th>
            <th>Turno</th>
            <th>Producto</th>
            <th>Cantidad</th>
            <th>Motivo</th>
            <th>Responsable</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody id="listaMermas"></tbody>
      </table>

      <br>
      <button onclick="exportarCSV()" class="export-btn">Exportar CSV (Análisis)</button>
    </div>
  </div>

  <script>
    // ==================== FIREBASE ====================
    const firebaseConfig = {
      apiKey: "AIzaSyBzJsuxacvqTVqF7TLIvEV3Rh8Mn1sY-nY",
      authDomain: "bklasrastras.firebaseapp.com",
      projectId: "bklasrastras",
      storageBucket: "bklasrastras.firebasestorage.app",
      messagingSenderId: "259558703101",
      appId: "1:259558703101:web:84c37427bad55867f7e394"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.firestore();
    const collectionName = "mermasBK";

    const productosPorCategoria = {
      "Carnes": ["Whopper Patty", "Mega Patty", "Rebel Patty", "Chicken Patty", "Chicken Patty Vegetal", "Pollo JR", "Hamburguesa XT 7oz"],
      "Pan": ["Pan Whopper", "Pan Hamburguesa", "Pan de Papa", "Pan Queso", "Pan Sesamo Negro", "Pan Masa Madre", "Pan especial"],
      "Postres": ["Muffin Triple Chocolate", "Donut Fresa", "Donut Tricolor", "Pie de Manzana", "Pie de Chocolate", "Medialuna"],
      "Snacks": ["Chicken Fries", "Empanadas", "Nuggets", "Cheese Pilows", "Aros de Cebolla"],
      "Bebidas": ["Lata Pepsi", "Lata Pepsi Zero", "Lata Kem", "Lata Crush", "Cachantun con Gas", "Cachantun Sin Gas", "Red Bull", "Red Bull Free"],
      "Otros": ["Lechuga", "Tomate", "Cebolla", "Queso Cheddar", "Tocino", "Vaso Cerámica Mandalorian"]
    };

    function cargarProductosPorCategoria() {
      const categoria = document.getElementById('categoria').value;
      const productoSelect = document.getElementById('productoSelect');
      productoSelect.innerHTML = '<option value="">Seleccionar producto...</option>';
      if (categoria && productosPorCategoria[categoria]) {
        productosPorCategoria[categoria].forEach(p => {
          const opt = document.createElement('option');
          opt.value = p;
          opt.textContent = p;
          productoSelect.appendChild(opt);
        });
      }
    }

    function getFecha() { return document.getElementById('fecha').value; }

    async function agregarMerma() {
      const fecha = getFecha();
      const hora = document.getElementById('hora').value;
      const producto = document.getElementById('productoSelect').value;
      const cantidad = parseFloat(document.getElementById('cantidad').value);
      const motivo = document.getElementById('motivo').value;
      const responsable = document.getElementById('responsable').value.trim() || "Sin firma";
      const turno = document.getElementById('turno').value;

      if (!hora || !producto || isNaN(cantidad) || !motivo) {
        alert("Por favor completa todos los campos obligatorios");
        return;
      }

      try {
        await db.collection(collectionName).add({
          fecha, hora, producto, cantidad, motivo, responsable, turno,
          timestamp: firebase.firestore.FieldValue.serverTimestamp()
        });
        alert("Merma registrada correctamente");
        limpiarFormulario();
        renderizarTabla();
      } catch (error) {
        alert("Error al guardar");
      }
    }

    function limpiarFormulario() {
      document.getElementById('cantidad').value = '';
      document.getElementById('hora').value = '';
      document.getElementById('productoSelect').value = '';
    }

    async function renderizarTabla() {
      const fecha = getFecha();
      document.getElementById('fechaActual').textContent = fecha || "Hoy";

      try {
        const snapshot = await db.collection(collectionName)
          .where("fecha", "==", fecha)
          .orderBy("hora", "desc")
          .get();

        const tbody = document.getElementById('listaMermas');
        tbody.innerHTML = '';
        let total = 0;

        snapshot.forEach(doc => {
          const m = doc.data();
          total += parseFloat(m.cantidad) || 0;

          const tr = document.createElement('tr');
          tr.innerHTML = `
            <td>${m.hora}</td>
            <td>${m.turno || '-'}</td>
            <td>${m.producto}</td>
            <td>${m.cantidad}</td>
            <td>${m.motivo}</td>
            <td>${m.responsable || '-'}</td>
            <td><button class="delete-btn" onclick="eliminar('${doc.id}')">Eliminar</button></td>
          `;
          tbody.appendChild(tr);
        });

        document.getElementById('totalMerma').textContent = total.toFixed(2);
      } catch (error) {
        console.error(error);
      }
    }

    async function eliminar(id) {
      if (confirm("¿Está seguro de eliminar este registro?")) {
        await db.collection(collectionName).doc(id).delete();
        renderizarTabla();
      }
    }

    async function exportarCSV() {
      const fecha = getFecha();
      if (!fecha) return alert("Selecciona una fecha primero");

      try {
        const snapshot = await db.collection(collectionName)
          .where("fecha", "==", fecha)
          .orderBy("hora")
          .get();

        if (snapshot.empty) return alert("No hay registros para esta fecha.");

        let csv = "Fecha,Hora,Turno,Producto,Cantidad,Motivo,Responsable\n";

        snapshot.forEach(doc => {
          const m = doc.data();
          csv += `"${m.fecha}","${m.hora}","${m.turno || ''}","${m.producto.replace(/"/g, '""')}","${m.cantidad}","${m.motivo}","${(m.responsable || '').replace(/"/g, '""')}"\n`;
        });

        const blob = new Blob(["\uFEFF" + csv], { type: 'text/csv;charset=utf-8;' });
        const link = document.createElement("a");
        link.href = URL.createObjectURL(blob);
        link.download = `Merma_BK_${fecha}.csv`;
        link.click();
      } catch (error) {
        alert("Error al generar el CSV");
      }
    }

    function cambiarFecha() {
      renderizarTabla();
    }

    // Inicializar
    document.getElementById('fecha').value = new Date().toISOString().split('T')[0];
    renderizarTabla();
  </script>
</body>
</html>
