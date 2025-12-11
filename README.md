<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Hoja de Vida — Gineth Maribel Ramírez Guevara</title>
  <style>
    :root{
      --accent:#6C63FF;
      --bg:#f6f7fb;
      --card:#ffffff;
      --muted:#6b7280;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:var(--bg);color:#111}
    .container{max-width:900px;margin:36px auto;padding:28px}
    .card{background:var(--card);border-radius:14px;padding:28px;box-shadow:0 8px 24px rgba(13,16,35,0.06);display:grid;grid-template-columns:260px 1fr;gap:24px}
    @media (max-width:780px){.card{grid-template-columns:1fr;padding:20px} .sidebar{order:0}}

    /* Sidebar */
    .sidebar{padding:12px}
    .photo{width:100%;height:260px;border-radius:10px;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,var(--accent),#4f46e5);color:white;font-weight:700;font-size:20px}
    .name{margin-top:14px;font-size:20px;font-weight:700}
    .role{color:var(--muted);font-size:14px;margin-top:4px}
    .contact{margin-top:18px;font-size:14px}
    .contact p{margin:8px 0;color:var(--muted)}
    .skills{margin-top:16px}
    .skill{background:#f1f5f9;padding:6px 8px;border-radius:8px;display:inline-block;margin:6px 6px 0 0;font-size:13px;color:#334155}

    /* Main */
    .main-header{display:flex;justify-content:space-between;align-items:flex-start}
    .summary{color:var(--muted);line-height:1.5;margin-top:8px}
    h3{margin:0 0 8px 0}
    .section{margin-top:18px}
    .job{padding:12px;border-left:3px solid transparent}
    .job h4{margin:0;font-size:16px}
    .meta{color:var(--muted);font-size:13px;margin-top:6px}
    .desc{margin-top:8px;color:#0f172a;line-height:1.5}

    /* Footer / actions */
    .actions{margin-top:18px;display:flex;gap:10px}
    .btn{display:inline-block;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:600}
    .btn-primary{background:var(--accent);color:#fff}
    .btn-outline{border:1px solid #e6e9ff;color:#3730a3;background:white}

    /* small list */
    ul{padding-left:18px;margin:8px 0}
  </style>
</head>
<body>
  <div class="container">
    <div class="card">
      <aside class="sidebar">
        <div class="photo">GINETH RAMÍREZ</div>
        <div class="name">Gineth Maribel Ramírez Guevara</div>
        <div class="role">Estudiante Tecnólogo en Desarrollo Multimedia y Web</div>

        <div class="contact">
          <p>📍 Fusagasugá, Cundinamarca, Colombia</p>
          <p>📧 gineth.ramirezg@gmail.com</p>
          <p>📱 +57 301 323 9869</p>
        </div>

        <div class="skills">
          <h4>Habilidades</h4>
          <div class="skill">HTML &amp; CSS</div>
          <div class="skill">Básico de JavaScript</div>
          <div class="skill">Diseño web</div>
          <div class="skill">Diseño técnico / Dibujo</div>
          <div class="skill">Excel (nivel medio)</div>
          <div class="skill">Inglés básico</div>
          <div class="skill">Trabajo remoto</div>
        </div>

        <div class="actions">
          <a class="btn btn-primary" href="#contact">Contactar</a>
          <a class="btn btn-outline" href="/" onclick="event.preventDefault();window.print();">Imprimir</a>
        </div>

      </aside>

      <main>
        <div class="main-header">
          <div>
            <h2>Perfil profesional</h2>
            <p class="summary">Estudiante de Desarrollo Multimedia y Web con formación técnica en dibujo arquitectónico y experiencia en atención al cliente, ventas y labores administrativas. Busco oportunidades para aplicar y ampliar mis conocimientos en diseño y desarrollo web, con disponibilidad para trabajo remoto.</p>
          </div>
        </div>

        <div class="section">
          <h3>Experiencia laboral</h3>

          <div class="job">
            <h4>Radio operadora — Asoind</h4>
            <div class="meta">2018 — 3 meses</div>
            <p class="desc">Asignación de conductores y gestión de comunicación operativa. Manejo de grupos de mensajería y control de disponibilidad.</p>
          </div>

          <div class="job">
            <h4>Vendedora — Tienda de calzado</h4>
            <div class="meta">2019 — 2020</div>
            <p class="desc">Atención al cliente, ventas y organización de inventario.</p>
          </div>

          <div class="job">
            <h4>Promotora — Emserfusa ESP</h4>
            <div class="meta">2022 — 6 meses</div>
            <p class="desc">Promoción de servicios, atención al público y apoyo en campañas informativas.</p>
          </div>

          <div class="job">
            <h4>Secretaria y dibujante de planos — Ingtoc Sumapaz SAS</h4>
            <div class="meta">4 meses</div>
            <p class="desc">Tareas administrativas, elaboración y replanteo de planos técnicos.</p>
          </div>

          <div class="job">
            <h4>Mercaimpulsadora / Promotora (contratista)</h4>
            <div class="meta">Varios periodos</div>
            <p class="desc">Actividades de merchandaising, exhibición y apoyo en ventas.</p>
          </div>
        </div>

        <div class="section">
          <h3>Educación</h3>
          <div class="job">
            <h4>Tecnólogo — Desarrollo Multimedia y Web (SENA)</h4>
            <div class="meta">En curso</div>
            <p class="desc">Formación en diseño web, multimedia, y herramientas digitales.</p>
          </div>

          <div class="job">
            <h4>Técnico — Dibujo Arquitectónico</h4>
            <div class="meta">Colegio José Celestino Mutis (2010)</div>
            <p class="desc">Formación técnica en dibujo y representación gráfica.</p>
          </div>
        </div>

        <div class="section">
          <h3>Proyectos y portafolio</h3>
          <p class="desc">Puedes enlazar aquí proyectos personales, prácticas, o el repositorio de GitHub. Ejemplos:
            <ul>
              <li>Proyecto: Presentación multimedia — clase de inglés</li>
              <li>Mockup: Registro para asistente virtual (Balsamiq)</li>
              <li>Video: Presentación personal (mínimo texto)</li>
            </ul>
          </p>
        </div>

        <div class="section">
          <h3>Referencias</h3>
          <p class="desc">Referencias disponibles bajo petición.</p>
        </div>

        <div id="contact" class="section">
          <h3>Contacto</h3>
          <p class="desc">Si desea contactarme: <strong>gineth.ramirezg@gmail.com</strong> — <strong>+57 301 323 9869</strong></p>
        </div>

      </main>
    </div>
  </div>
</body>
</html>
