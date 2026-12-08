<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Llessik.uy | Accesorios y papelería</title>
  <style>
    :root {
      --rosa: #f7e5e9;
      --rosa-fuerte: #d98298;
      --texto: #493d40;
      --fondo: #fffaf8;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      color: var(--texto);
      background: var(--fondo);
    }

    header {
      background: white;
      padding: 18px 6%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      border-bottom: 1px solid var(--rosa);
    }

    .logo {
      font-size: 1.5rem;
      font-weight: bold;
      color: var(--rosa-fuerte);
      text-decoration: none;
    }

    nav { display: flex; gap: 18px; }

    nav a {
      color: var(--texto);
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover { color: var(--rosa-fuerte); }

    .hero {
      text-align: center;
      padding: 70px 20px;
      background: var(--rosa);
    }

    .hero h1 { margin: 0 0 12px; font-size: 2.3rem; }
    .hero p { margin: 0; font-size: 1.1rem; }

    main {
      max-width: 1000px;
      margin: auto;
      padding: 35px 18px;
    }

    section { scroll-margin-top: 20px; }

    h2 {
      text-align: center;
      margin: 15px 0 24px;
    }

    .categoria {
      margin: 35px 0;
    }

    .producto {
      max-width: 330px;
      margin: auto;
      background: white;
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 4px 16px #493d4014;
      text-align: center;
      padding-bottom: 22px;
    }

    .producto img {
      width: 100%;
      height: 240px;
      object-fit: cover;
      display: block;
      background: var(--rosa);
    }

    .producto h3 { margin: 18px 12px 8px; }
    .precio { font-size: 1.2rem; font-weight: bold; margin: 10px; }

    .boton {
      display: inline-block;
      margin-top: 8px;
      padding: 12px 22px;
      border-radius: 8px;
      background: var(--rosa-fuerte);
      color: white;
      text-decoration: none;
      font-weight: bold;
    }

    .boton:hover { background: #c56c83; }

    .contacto {
      text-align: center;
      background: var(--rosa);
      padding: 28px 18px;
      border-radius: 14px;
    }

    footer {
      text-align: center;
      padding: 22px;
      font-size: 0.9rem;
    }

    @media (max-width: 480px) {
      header { justify-content: center; }
      nav { justify-content: center; }
      .hero h1 { font-size: 1.8rem; }
    }
  </style>
</head>
<body>
  <header>
    <a class="logo" href="#inicio">Llessik.uy</a>
    <nav aria-label="Navegación principal">
      <a href="#inicio">Inicio</a>
      <a href="#productos">Productos</a>
      <a href="#contacto">Contacto</a>
    </nav>
  </header>

  <section class="hero" id="inicio">
    <h1>Detalles que te encantan</h1>
    <p>Accesorios y papelería para acompañar tus días.</p>
  </section>

  <main>
    <section id="productos">
      <h2>Nuestros productos</h2>

      <div class="categoria">
        <h2>Accesorios</h2>
        <article class="producto">
          <img src="box-accesorios.jpg" alt="Box de accesorios surtidos">
          <h3>Box de accesorios surtidos</h3>
          <p class="precio">$590</p>
          <a class="boton"
             href="https://link.mercadopago.com.uy/llessik"
             target="_blank"
             rel="noopener">
            Comprar
          </a>
        </article>
      </div>

      <div class="categoria">
        <h2>Papelería</h2>
        <p style="text-align:center;">Próximamente agregaremos productos de papelería.</p>
      </div>
    </section>

    <section class="contacto" id="contacto">
      <h2>Contacto</h2>
      <p>¿Tienes alguna consulta? Escríbenos por nuestras redes sociales.</p>
      <!-- Reemplaza esta línea por tus datos o enlace de contacto cuando quieras -->
      <p>Llessik.uy</p>
    </section>
  </main>

  <footer>
    © 2026 Llessik.uy
  </footer>
</body>
</html>
