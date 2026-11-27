<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VLIXTV - Web Player</title>
  <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }
    body { background: #0b0e14; color: #fff; min-height: 100vh; }
    .login-wrap {
      min-height: 100vh; display: flex; align-items: center; justify-content: center;
      padding: 20px; background: radial-gradient(circle at top, #172236, #0b0e14 70%);
    }
    .login-box {
      width: 100%; max-width: 370px; background: #141923; padding: 32px 24px;
      border-radius: 14px; border: 1px solid rgba(255,255,255,0.1); text-align: center;
    }
    .logo { font-size: 1.9rem; font-weight: 800; letter-spacing: 2px; margin-bottom: 6px; }
    .logo span { color: #00d2ff; }
    .sub { color: #94a3b8; font-size: 0.9rem; margin-bottom: 20px; }
    input {
      width: 100%; padding: 11px 12px; margin-bottom: 12px; border-radius: 8px;
      border: 1px solid #2d3748; background: #0b0e14; color: #fff; font-size: 0.95rem;
    }
    button.btn {
      width: 100%; padding: 12px; border: none; border-radius: 8px;
      background: #00d2ff; color: #05161d; font-weight: 800; font-size: 0.95rem; cursor: pointer;
    }
    #msg { color: #ff6b6b; font-size: 0.85rem; margin-top: 10px; min-height: 18px; }

    #player-ui { display: none; padding: 16px; max-width: 1100px; margin: 0 auto; }
    .top-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .layout { display: grid; grid-template-columns: 280px 1fr; gap: 16px; }
    .channels {
      background: #141923; border-radius: 12px; padding: 10px;
      max-height: 75vh; overflow-y: auto; border: 1px solid rgba(255,255,255,0.08);
    }
    .ch-item {
      padding: 9px 10px; border-radius: 8px; cursor: pointer; font-size: 0.88rem;
      margin-bottom: 6px; background: rgba(255,255,255,0.03);
    }
    .ch-item:hover, .ch-item.active { background: #1e293b; color: #00d2ff; font-weight: 700; }
    .tv-box { background: #000; border-radius: 12px; overflow: hidden; border: 1px solid rgba(255,255,255,0.1); }
    video { width: 100%; max-height: 68vh; display: block; background: #000; }
    .tv-title { padding: 12px 16px; background: #141923; font-size: 0.95rem; }

    @media (max-width: 768px) {
      .layout { grid-template-columns: 1fr; }
      .channels { max-height: 260px; }
    }
  </style>
</head>
<body>
  <div class="login-wrap" id="login-ui">
    <div class="login-box">
      <div class="logo">VLIX<span>TV</span></div>
      <p class="sub">Entra con tu usuario y contraseña</p>
      <input type="text" id="user" placeholder="Usuario" />
      <input type="password" id="pass" placeholder="Contraseña" />
      <button class="btn" id="btn-entrar" onclick="entrar()">Ver en el navegador</button>
      <div id="msg"></div>
    </div>
  </div>

  <div id="player-ui">
    <div class="top-bar">
      <div class="logo" style="font-size:1.4rem;margin:0;">VLIX<span>TV</span></div>
      <button onclick="location.reload()" style="padding:8px 12px;border-radius:8px;border:none;background:#263042;color:#fff;cursor:pointer;">Salir</button>
    </div>
    <div class="layout">
      <div class="channels" id="lista-canales"></div>
      <div class="tv-box">
        <video id="video" controls autoplay playsinline></video>
        <div class="tv-title" id="titulo-canal">Elige un canal de la lista</div>
      </div>
    </div>
  </div>

  <script>
    // CAMBIA ESTA URL POR LA DE TU SERVIDOR IPTV
    const SERVIDOR = "https://tuservidor.com:8443";

    let creds = { u: "", p: "" };
    let hls = null;

    async function entrar() {
      const u = document.getElementById("user").value.trim();
      const p = document.getElementById("pass").value.trim();
      const msg = document.getElementById("msg");
      if (!u || !p) { msg.textContent = "Escribe tu usuario y contraseña
