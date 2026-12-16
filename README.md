<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Laboratorio – Liceo Salinas N.º 2</title>
  <style>
    :root {
      --primary: #0f4c81;
      --primary-dark: #093256;
      --accent: #0d9488;
      --bg: #f4f7fa;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #cbd5e1;
      --ok-bg: #dcfce7;
      --ok-text: #166534;
      --err-bg: #fee2e2;
      --err-text: #991b1b;
      --warn-bg: #fef3c7;
      --warn-text: #92400e;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    /* ENCABEZADO */
    header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 1.5rem 1rem;
      box-shadow: 0 2px 10px rgba(0,0,0,0.12);
    }
    .header-inner {
      max-width: 1020px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 1rem;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 1rem;
    }
    .brand img {
      width: 64px;
      height: 64px;
      object-fit: cover;
      border-radius: 50%;
      background: #fff;
      border: 2px solid rgba(255,255,255,0.4);
    }
    .logo-fallback {
      width: 64px;
      height: 64px;
      border-radius: 50%;
      background: rgba(255,255,255,0.15);
      border: 2px solid rgba(255,255,255,0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 1.2rem;
    }
    .brand h1 { font-size: 1.45rem; font-weight: 700; }
    .brand p { font-size: 0.92rem; opacity: 0.9; }

    .btn-inventario {
      background: var(--accent);
      color: #fff;
      text-decoration: none;
      padding: 0.65rem 1.15rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.95rem;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      transition: background 0.2s;
      box-shadow: 0 2px 6px rgba(0,0,0,0.15);
    }
    .btn-inventario:hover { background: #0f766e; }

    /* NAVEGACIÓN */
    nav {
      background: #fff;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .nav-inner {
      max-width: 1020px;
      margin: 0 auto;
      display: flex;
      gap: 0.5rem;
      padding: 0 1rem;
      overflow-x: auto;
    }
    .tab-btn {
      background: none;
      border: none;
      border-bottom: 3px solid transparent;
      padding: 0.95rem 1.2rem;
      font-size: 0.98rem;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      white-space: nowrap;
      transition: all 0.2s;
    }
    .tab-btn:hover { color: var(--primary); }
    .tab-btn.active {
      color: var(--primary);
      border-bottom-color: var(--primary);
    }

    /* CONTENIDO PRINCIPAL */
    main {
      max-width: 1020px;
      margin: 1.75rem auto;
      padding: 0 1rem 3rem;
    }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    .card {
      background: var(--card);
      border-radius: 12px;
      padding: 1.6rem;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.06);
      border: 1px solid #e2e8f0;
      margin-bottom: 1.5rem;
    }
    .card h2 {
      color: var(--primary);
      font-size: 1.3rem;
      margin-bottom: 0.85rem;
    }

    /* PORTADA */
    .banner-wrapper {
      width: 100%;
      max-height: 260px;
      overflow: hidden;
      border-radius: 10px;
      margin-bottom: 1.25rem;
      background: linear-gradient(120deg, #dbeafe, #ccfbf1);
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .banner-wrapper img {
      width: 100%;
      height: 260px;
      object-fit: cover;
      display: block;
    }
    .grid-info {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.1rem;
      margin-top: 1.25rem;
    }
    .info-box {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-left: 4px solid var(--primary);
      border-radius: 8px;
      padding: 1.1rem;
    }
    .info-box h3 {
      font-size: 1rem;
      color: var(--primary-dark);
      margin-bottom: 0.4rem;
    }
    .info-box p { font-size: 0.93rem; color: #334155; }

    /* TABLAS DE HORARIOS */
    .horarios-section {
      margin-top: 1.75rem;
      padding-top: 1.25rem;
      border-top: 1px solid #e2e8f0;
    }
    .horarios-section h3 {
      color: var(--primary-dark);
      font-size: 1.12rem;
      margin-bottom: 0.35rem;
    }
    .nota-cruce {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      color: #1e40af;
      padding: 0.65rem 0.9rem;
      border-radius: 8px;
      font-size: 0.9rem;
      margin-bottom: 1rem;
    }
    .horarios-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1.25rem;
    }
    .tabla-turno {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.92rem;
      background: #fff;
      border-radius: 8px;
      overflow: hidden;
      border: 1px solid #e2e8f0;
    }
    .tabla-turno caption {
      background: var(--primary);
      color: #fff;
      font-weight: 700;
      padding: 0.65rem;
      font-size: 0.98rem;
    }
    .tabla-turno.vesp caption {
      background: var(--accent);
    }
    .tabla-turno th, .tabla-turno td {
      padding: 0.55rem 0.85rem;
      text-align: left;
      border-bottom: 1px solid #e2e8f0;
    }
    .tabla-turno th {
      background: #f8fafc;
      color: #475569;
      font-weight: 600;
    }
    .tabla-turno tr.fila-compartida {
      background: #fef9c3;
      font-weight: 600;
    }

    .cta-row {
      margin-top: 1.5rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.85rem;
    }
    .btn-primary {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 0.75rem 1.35rem;
      border-radius: 8px;
      font-size: 0.98rem;
      font-weight: 600;
      cursor: pointer;
    }
    .btn-primary:hover { background: var(--primary-dark); }
    .btn-secondary {
      background: #e2e8f0;
      color: var(--text);
      border: none;
      padding: 0.75rem 1.35rem;
      border-radius: 8px;
      font-size: 0.98rem;
      font-weight: 600;
      cursor: pointer;
    }
    .btn-secondary:hover { background: #cbd5e1; }

    /* AGENDA */
    .agenda-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-bottom: 1rem;
    }
    .evento-item {
      border: 1px solid #e2e8f0;
      border-left: 4px solid var(--accent);
      border-radius: 8px;
      padding: 0.95rem 1.1rem;
      margin-bottom: 0.8rem;
      background: #f8fafc;
    }
    .evento-item.pendiente { border-left-color: #d97706; }
    .evento-fecha {
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--primary);
      text-transform: uppercase;
    }
    .evento-titulo {
      font-size: 1.05rem;
      font-weight: 700;
      margin: 0.2rem 0;
    }
    .evento-desc {
      font-size: 0.9rem;
      color: var(--muted);
    }

    /* FORMULARIO */
    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1rem;
    }
    .form-group { margin-bottom: 1rem; }
    label {
      display: block;
      font-weight: 600;
      font-size: 0.92rem;
      margin-bottom: 0.35rem;
      color: #334155;
    }
    input, select, textarea {
      width: 100%;
      padding: 0.65rem 0.8rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.96rem;
      font-family: inherit;
      background: #fff;
    }
    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(15, 76, 129, 0.12);
    }
    input[readonly] { background: #f1f5f9; color: #475569; }
    textarea { min-height: 110px; resize: vertical; }

    .asistente-horario {
      background: #f8fafc;
      border: 1px dashed #94a3b8;
      border-radius: 8px;
      padding: 0.9rem 1rem;
      margin-bottom: 1rem;
    }
    .asistente-horario small {
      display: block;
      color: var(--muted);
      margin-bottom: 0.55rem;
    }

    .alert {
      padding: 0.85rem 1rem;
      border-radius: 8px;
      font-size: 0.93rem;
      margin-bottom: 1rem;
      display: none;
    }
    .alert.ok { background: var(--ok-bg); color: var(--ok-text); display: block; }
    .alert.err { background: var(--err-bg); color: var(--err-text); display: block; }
    .alert.warn { background: var(--warn-bg); color: var(--warn-text); display: block; }

    footer {
      text-align: center;
      padding: 1.5rem 1rem;
      font-size: 0.86rem;
      color: var(--muted);
      border-top: 1px solid #e2e8f0;
      background: #fff;
    }
  </style>
</head>
<body>

  <header>
    <div class="header-inner">
      <div class="brand">
        <img src="LOGO.jpg" alt="Escudo Liceo Salinas N.º 2" onerror="this.style.display='none'; document.getElementById('logoFallback').style.display='flex';" />
        <div id="logoFallback" class="logo-fallback" style="display:none;">LS2</div>
        <div>
          <h1>Laboratorio – Liceo Salinas N.º 2</h1>
          <p>Salinas, Canelones · Portal de Gestión y Reservas</p>
        </div>
      </div>
      <!-- Reemplazá el href con el enlace definitivo a tu inventario WEB-DOCENTE cuando esté publicado -->
      <a class="btn-inventario" href="https://github.com" target="_blank" rel="noopener">
        📦 Ver Inventario de Materiales
      </a>
    </div>
  </header>

  <nav>
    <div class="nav-inner">
      <button class="tab-btn active" onclick="abrirTab('inicio', this)">Inicio</button>
      <button class="tab-btn" onclick="abrirTab('agenda', this)">Agenda en Vivo</button>
      <button class="tab-btn" onclick="abrirTab('pedir', this)">Pedir Materiales y Espacio</button>
    </div>
  </nav>

  <main>
    <!-- PESTAÑA 1: INICIO -->
    <section id="tab-inicio" class="tab-panel active">
      <div class="card">
        <div class="banner-wrapper" id="bannerBox">
          <img src="banner-lab.jpeg" alt="Laboratorio Liceo Salinas N.º 2" onerror="document.getElementById('bannerBox').style.display='none';" />
        </div>
        <h2>Bienvenidos al Portal del Laboratorio – Liceo Salinas N.º 2</h2>
        <p>
          Un espacio dedicado a la experimentación, la investigación y el aprendizaje activo de las ciencias.
          Desde esta plataforma los docentes pueden consultar la disponibilidad en vivo de los espacios, gestionar
          sus pedidos de materiales y equipos con anticipación y acceder al inventario actualizado del laboratorio.
        </p>

        <div class="grid-info">
          <div class="info-box">
            <h3>👩‍🔬 Equipo y Horarios de Apoyo</h3>
            <p><strong>Ayudante Preparadora (Turno Vespertino):</strong> Ana Bidart</p>
            <p><strong>Horarios de atención y apoyo:</strong> A confirmar próximamente.</p>
          </div>

          <div class="info-box">
            <h3>🔬 Espacio y Equipamiento</h3>
            <p><strong>Espacio disponible:</strong> Laboratorio (Espacio único).</p>
            <p><strong>Equipamiento fijo:</strong> Televisor fijo integrado en el laboratorio (incluido con la reserva del espacio).</p>
          </div>

          <div class="info-box">
            <h3>📋 Pautas para Solicitudes</h3>
            <p>Consultá previamente la <strong>Agenda en Vivo</strong> para verificar que el laboratorio no esté ocupado en tu franja horaria y detallá claramente los reactivos o materiales necesarios.</p>
          </div>
        </div>

        <!-- GRILLA DE HORARIOS DE CLASE -->
        <div class="horarios-section">
          <h3>🕒 Horarios de Clase por Turno</h3>
          <p class="nota-cruce">
            <strong>Importante:</strong> La franja de <strong>12:50 a 13:30</strong> corresponde simultáneamente a la <strong>8.ª hora del Turno Matutino</strong> y a la <strong>Hora 0 del Turno Vespertino</strong>. El sistema bloquea automáticamente superposiciones entre ambos turnos.
          </p>

          <div class="horarios-grid">
            <table class="tabla-turno">
              <caption>Turno Matutino (1.ª a 8.ª hora)</caption>
              <thead>
                <tr>
                  <th>Hora / Módulo</th>
                  <th>Horario</th>
                </tr>
              </thead>
              <tbody>
                <tr><td>1.ª hora</td><td>07:30 – 08:15</td></tr>
                <tr><td>2.ª hora</td><td>08:20 – 09:00</td></tr>
                <tr><td>3.ª hora</td><td>09:00 – 09:40</td></tr>
                <tr><td>4.ª hora</td><td>09:45 – 10:30</td></tr>
                <tr><td>5.ª hora</td><td>10:40 – 11:25</td></tr>
                <tr><td>6.ª hora</td><td>11:30 – 12:10</td></tr>
                <tr><td>7.ª hora</td><td>12:10 – 12:50</td></tr>
                <tr class="fila-compartida"><td>8.ª hora (= Hora 0 Vesp.)</td><td>12:50 – 13:30</td></tr>
              </tbody>
            </table>

            <table class="tabla-turno vesp">
              <caption>Turno Vespertino (Hora 0 a 7.ª hora)</caption>
              <thead>
                <tr>
                  <th>Hora / Módulo</th>
                  <th>Horario</th>
                </tr>
              </thead>
              <tbody>
                <tr class="fila-compartida"><td>Hora 0 (= 8.ª Mat.)</td><td>12:50 – 13:30</td></tr>
                <tr><td>1.ª hora</td><td>13:30 – 14:15</td></tr>
                <tr><td>2.ª hora</td><td>14:20 – 15:00</td></tr>
                <tr><td>3.ª hora</td><td>15:00 – 15:40</td></tr>
                <tr><td>4.ª hora</td><td>15:50 – 16:30</td></tr>
                <tr><td>5.ª hora</td><td>16:30 – 17:10</td></tr>
                <tr><td>6.ª hora</td><td>17:15 – 17:55</td></tr>
                <tr><td>7.ª hora</td><td>17:55 – 18:35</td></tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="cta-row">
          <button class="btn-primary" onclick="irAPestana('pedir')">Solicitar Laboratorio / Materiales</button>
          <button class="btn-secondary" onclick="irAPestana('agenda')">Consultar Agenda en Vivo</button>
        </div>
      </div>
    </section>

    <!-- PESTAÑA 2: AGENDA EN VIVO -->
    <section id="tab-agenda" class="tab-panel">
      <div class="card">
        <div class="agenda-header">
          <div>
            <h2>Agenda del Laboratorio (Próximos 45 días)</h2>
            <p style="font-size:0.9rem; color:var(--muted);">Reservas sincronizadas en tiempo real con Google Calendar.</p>
          </div>
          <button class="btn-secondary" onclick="cargarAgenda()">🔄 Actualizar Agenda</button>
        </div>
        <div id="agendaEstado" class="alert"></div>
        <div id="listaEventos">Cargando reservas...</div>
      </div>
    </section>

    <!-- PESTAÑA 3: PEDIR MATERIALES -->
    <section id="tab-pedir" class="tab-panel">
      <div class="card">
        <h2>Solicitud de Laboratorio y Materiales</h2>
        <p style="font-size:0.92rem; color:var(--muted); margin-bottom:1.2rem;">
          Si ya figurás como docente activo, seleccioná tu nombre para autocompletar tus datos. Si es tu primera vez, seleccioná "Nuevo docente / Otro" y tu pedido quedará pendiente de validación.
        </p>

        <form id="formPedido" onsubmit="enviarPedido(event)">
          <div class="form-grid">
            <div class="form-group">
              <label for="tipoSolicitante">Tipo de solicitante *</label>
              <select id="tipoSolicitante" required>
                <option value="Docente">Docente</option>
                <option value="Ayudante Preparador">Ayudante Preparador</option>
                <option value="Adscripción / Dirección">Adscripción / Dirección</option>
              </select>
            </div>

            <div class="form-group">
              <label for="selectDocente">Seleccionar Docente Registrado</label>
              <select id="selectDocente" onchange="autocompletarDocente()">
                <option value="">-- Cargando padrón docente... --</option>
              </select>
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label for="cedula">Cédula de Identidad (sin puntos ni guiones) *</label>
              <input type="text" id="cedula" placeholder="Ej: 41234567" required />
            </div>

            <div class="form-group">
              <label for="nombre">Apellido y Nombre *</label>
              <input type="text" id="nombre" placeholder="Ej: Pérez, María" required />
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label for="correo">Correo electrónico *</label>
              <input type="email" id="correo" placeholder="docente@ejemplo.edu.uy" required />
            </div>

            <div class="form-group">
              <label for="telefono">Teléfono de contacto *</label>
              <input type="tel" id="telefono" placeholder="Ej: 099123456" required />
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label for="asignatura">Asignatura *</label>
              <select id="asignatura" required>
                <option value="">-- Seleccionar asignatura --</option>
                <option value="Biología">Biología</option>
                <option value="Química">Química</option>
                <option value="Física">Física</option>
                <option value="Ciencias Físicas">Ciencias Físicas</option>
                <option value="Astronomía">Astronomía</option>
                <option value="Otra">Otra</option>
              </select>
            </div>

            <div class="form-group">
              <label for="grupos">Grupo(s) *</label>
              <input type="text" id="grupos" placeholder="Ej: 8.º 2 / 2.º EMS 1" required />
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label for="espacio">Espacio a utilizar *</label>
              <input type="text" id="espacio" value="Laboratorio (Espacio único)" readonly />
            </div>

            <div class="form-group">
              <label for="fecha">Fecha a utilizar *</label>
              <input type="date" id="fecha" required onchange="chequearDisponibilidadEnVivo()" />
            </div>
          </div>

          <!-- ASISTENTE RÁPIDO DE MÓDULOS HORARIOS -->
          <div class="asistente-horario">
            <label style="margin-bottom:0.15rem;">⚡ Selección rápida por módulo de clase (opcional)</label>
            <small>Elegí desde qué hora hasta qué hora vas a usar el laboratorio para completar el reloj automáticamente:</small>
            <div class="form-grid">
              <div>
                <select id="modInicio" onchange="aplicarModulos()">
                  <option value="">-- Módulo de inicio --</option>
                  <optgroup label="Turno Matutino">
                    <option value="07:30">Matutino - 1.ª hora (07:30)</option>
                    <option value="08:20">Matutino - 2.ª hora (08:20)</option>
                    <option value="09:00">Matutino - 3.ª hora (09:00)</option>
                    <option value="09:45">Matutino - 4.ª hora (09:45)</option>
                    <option value="10:40">Matutino - 5.ª hora (10:40)</option>
                    <option value="11:30">Matutino - 6.ª hora (11:30)</option>
                    <option value="12:10">Matutino - 7.ª hora (12:10)</option>
                    <option value="12:50">Matutino - 8.ª hora (12:50)</option>
                  </optgroup>
                  <optgroup label="Turno Vespertino">
                    <option value="12:50">Vespertino - Hora 0 (12:50)</option>
                    <option value="13:30">Vespertino - 1.ª hora (13:30)</option>
                    <option value="14:20">Vespertino - 2.ª hora (14:20)</option>
                    <option value="15:00">Vespertino - 3.ª hora (15:00)</option>
                    <option value="15:50">Vespertino - 4.ª hora (15:50)</option>
                    <option value="16:30">Vespertino - 5.ª hora (16:30)</option>
                    <option value="17:15">Vespertino - 6.ª hora (17:15)</option>
                    <option value="17:55">Vespertino - 7.ª hora (17:55)</option>
                  </optgroup>
                </select>
              </div>
              <div>
                <select id="modFin" onchange="aplicarModulos()">
                  <option value="">-- Módulo de finalización --</option>
                  <optgroup label="Turno Matutino">
                    <option value="08:15">Matutino - Fin 1.ª hora (08:15)</option>
                    <option value="09:00">Matutino - Fin 2.ª hora (09:00)</option>
                    <option value="09:40">Matutino - Fin 3.ª hora (09:40)</option>
                    <option value="10:30">Matutino - Fin 4.ª hora (10:30)</option>
                    <option value="11:25">Matutino - Fin 5.ª hora (11:25)</option>
                    <option value="12:10">Matutino - Fin 6.ª hora (12:10)</option>
                    <option value="12:50">Matutino - Fin 7.ª hora (12:50)</option>
                    <option value="13:30">Matutino - Fin 8.ª hora (13:30)</option>
                  </optgroup>
                  <optgroup label="Turno Vespertino">
                    <option value="13:30">Vespertino - Fin Hora 0 (13:30)</option>
                    <option value="14:15">Vespertino - Fin 1.ª hora (14:15)</option>
                    <option value="15:00">Vespertino - Fin 2.ª hora (15:00)</option>
                    <option value="15:40">Vespertino - Fin 3.ª hora (15:40)</option>
                    <option value="16:30">Vespertino - Fin 4.ª hora (16:30)</option>
                    <option value="17:10">Vespertino - Fin 5.ª hora (17:10)</option>
                    <option value="17:55">Vespertino - Fin 6.ª hora (17:55)</option>
                    <option value="18:35">Vespertino - Fin 7.ª hora (18:35)</option>
                  </optgroup>
                </select>
              </div>
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label for="horaInicio">Hora de inicio *</label>
              <input type="time" id="horaInicio" required onchange="chequearDisponibilidadEnVivo()" />
            </div>

            <div class="form-group">
              <label for="horaFin">Hora final *</label>
              <input type="time" id="horaFin" required onchange="chequearDisponibilidadEnVivo()" />
            </div>
          </div>

          <div id="alertaDisponibilidad" class="alert"></div>

          <div class="form-group">
            <label for="materiales">Lista de materiales, reactivos o equipos necesarios *</label>
            <textarea id="materiales" placeholder="Detallá cantidades, concentraciones, material de vidrio, uso del televisor fijo, etc." required></textarea>
          </div>

          <div id="alertaEnvio" class="alert"></div>

          <button type="submit" id="btnEnviar" class="btn-primary">Enviar Solicitud y Agendar</button>
        </form>
      </div>
    </section>
  </main>

  <footer>
    Laboratorio de Ciencias · Liceo Salinas N.º 2 (Salinas, Canelones)
  </footer>

  <script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbz6U7sWTJNP_b-AvjvLJUS3D65yGzTBSRq6BRy2qRHV3TVnB5QFJRI5WuYpac154y4/exec";
    let listaDocentes = [];

    document.addEventListener("DOMContentLoaded", () => {
      const hoy = new Date().toISOString().split("T")[0];
      document.getElementById("fecha").setAttribute("min", hoy);
      cargarDocentes();
      cargarAgenda();
    });

    function abrirTab(nombreTab, boton) {
      document.querySelectorAll(".tab-panel").forEach(p => p.classList.remove("active"));
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      document.getElementById("tab-" + nombreTab).classList.add("active");
      boton.classList.add("active");
    }

    function irAPestana(nombreTab) {
      const botones = document.querySelectorAll(".tab-btn");
      const indice = nombreTab === "inicio" ? 0 : (nombreTab === "agenda" ? 1 : 2);
      abrirTab(nombreTab, botones[indice]);
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function aplicarModulos() {
      const mIni = document.getElementById("modInicio").value;
      const mFin = document.getElementById("modFin").value;
      if (mIni) document.getElementById("horaInicio").value = mIni;
      if (mFin) document.getElementById("horaFin").value = mFin;
      chequearDisponibilidadEnVivo();
    }

    // 1. Cargar padrón de docentes activos
    async function cargarDocentes() {
      const select = document.getElementById("selectDocente");
      try {
        const res = await fetch(`${SCRIPT_URL}?action=docentes`);
        const data = await res.json();
        select.innerHTML = '<option value="">-- Nuevo docente / Ingresar datos manualmente --</option>';

        if (data.status === "ok" && Array.isArray(data.docentes)) {
          listaDocentes = data.docentes;
          listaDocentes.forEach((doc, idx) => {
            const opt = document.createElement("option");
            opt.value = idx;
            opt.textContent = `${doc.nombre} (${doc.asignatura || "Docente"})`;
            select.appendChild(opt);
          });
        }
      } catch (err) {
        select.innerHTML = '<option value="">-- Ingresar datos manualmente --</option>';
      }
    }

    function autocompletarDocente() {
      const idx = document.getElementById("selectDocente").value;
      if (idx === "") {
        document.getElementById("cedula").value = "";
        document.getElementById("nombre").value = "";
        document.getElementById("correo").value = "";
        return;
      }
      const doc = listaDocentes[Number(idx)];
      if (doc) {
        document.getElementById("cedula").value = doc.cedula || "";
        document.getElementById("nombre").value = doc.nombre || "";
        document.getElementById("correo").value = doc.correo || "";
        if (doc.asignatura) {
          const selAsig = document.getElementById("asignatura");
          for (let i = 0; i < selAsig.options.length; i++) {
            if (selAsig.options[i].value.toLowerCase() === doc.asignatura.toLowerCase()) {
              selAsig.selectedIndex = i;
              break;
            }
          }
        }
      }
    }

    // 2. Cargar Agenda Pública (próximos 45 días)
    async function cargarAgenda() {
      const contenedor = document.getElementById("listaEventos");
      const estado = document.getElementById("agendaEstado");
      estado.className = "alert";
      contenedor.innerHTML = "Consultando calendario del laboratorio...";

      try {
        const res = await fetch(SCRIPT_URL);
        const data = await res.json();

        if (data.status !== "ok") {
          throw new Error(data.message || "No se pudo leer la agenda.");
        }

        if (!data.eventos || data.eventos.length === 0) {
          contenedor.innerHTML = "<p>No hay reservas registradas para los próximos 45 días. El laboratorio se encuentra libre.</p>";
          return;
        }

        contenedor.innerHTML = "";
        data.eventos.forEach(ev => {
          const esPendiente = ev.titulo.startsWith("PENDIENTE");
          const div = document.createElement("div");
          div.className = "evento-item" + (esPendiente ? " pendiente" : "");
          div.innerHTML = `
            <div class="evento-fecha">📅 ${formatearFechaLatina(ev.fecha)} · ⏰ ${ev.inicio} a ${ev.fin} hs</div>
            <div class="evento-titulo">${escaparHTML(ev.titulo)}</div>
            <div class="evento-desc">${escaparHTML(ev.descripcion)}</div>
          `;
          contenedor.appendChild(div);
        });
      } catch (err) {
        contenedor.innerHTML = "";
        estado.textContent = "Error al cargar la agenda: " + err.message;
        estado.className = "alert err";
      }
    }

    // 3. Verificar disponibilidad en tiempo real antes de enviar
    async function chequearDisponibilidadEnVivo() {
      const fecha = document.getElementById("fecha").value;
      const inicio = document.getElementById("horaInicio").value;
      const fin = document.getElementById("horaFin").value;
      const alerta = document.getElementById("alertaDisponibilidad");

      if (!fecha || !inicio || !fin) {
        alerta.className = "alert";
        return;
      }

      if (fin <= inicio) {
        alerta.textContent = "⚠️ La hora final debe ser posterior a la hora de inicio.";
        alerta.className = "alert err";
        return;
      }

      alerta.textContent = "Verificando disponibilidad del laboratorio...";
      alerta.className = "alert warn";

      try {
        const url = `${SCRIPT_URL}?action=disponibilidad&fecha=${encodeURIComponent(fecha)}&inicio=${encodeURIComponent(inicio)}&fin=${encodeURIComponent(fin)}`;
        const res = await fetch(url);
        const data = await res.json();

        if (data.disponible) {
          alerta.textContent = "✅ El Laboratorio está disponible en esa fecha y franja horaria.";
          alerta.className = "alert ok";
        } else {
          const choque = data.ocupados && data.ocupados.length > 0
            ? `Ya está reservado de ${data.ocupados[0].inicio} a ${data.ocupados[0].fin} (${data.ocupados[0].titulo}).`
            : (data.motivo || "Horario no disponible.");
          alerta.textContent = "❌ Superposición detectada: " + choque;
          alerta.className = "alert err";
        }
      } catch (err) {
        alerta.className = "alert";
      }
    }

    // 4. Enviar pedido (POST)
    async function enviarPedido(e) {
      e.preventDefault();
      const btn = document.getElementById("btnEnviar");
      const alerta = document.getElementById("alertaEnvio");

      const payload = {
        tipoSolicitante: document.getElementById("tipoSolicitante").value,
        cedula: document.getElementById("cedula").value,
        nombre: document.getElementById("nombre").value,
        correo: document.getElementById("correo").value,
        telefono: document.getElementById("telefono").value,
        asignatura: document.getElementById("asignatura").value,
        grupos: document.getElementById("grupos").value,
        espacio: document.getElementById("espacio").value,
        fecha: document.getElementById("fecha").value,
        horaInicio: document.getElementById("horaInicio").value,
        horaFin: document.getElementById("horaFin").value,
        materiales: document.getElementById("materiales").value
      };

      btn.disabled = true;
      btn.textContent = "Procesando reserva...";
      alerta.className = "alert";

      try {
        const res = await fetch(SCRIPT_URL, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        });
        const data = await res.json();

        if (data.status === "ok") {
          alerta.textContent = "✅ " + data.message;
          alerta.className = "alert ok";
          document.getElementById("formPedido").reset();
          document.getElementById("espacio").value = "Laboratorio (Espacio único)";
          document.getElementById("alertaDisponibilidad").className = "alert";
          cargarAgenda();
          cargarDocentes();
        } else {
          alerta.textContent = "❌ " + (data.message || "No se pudo registrar el pedido.");
          alerta.className = "alert err";
        }
      } catch (err) {
        alerta.textContent = "❌ Error de conexión al enviar el pedido: " + err.message;
        alerta.className = "alert err";
      } finally {
        btn.disabled = false;
        btn.textContent = "Enviar Solicitud y Agendar";
      }
    }

    function formatearFechaLatina(iso) {
      if (!iso) return "";
      const [y, m, d] = iso.split("-");
      return `${d}/${m}/${y}`;
    }

    function escaparHTML(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }
  </script>
</body>
</html>
