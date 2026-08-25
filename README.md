<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vínculo Seguro — Generador Wi-Fi HTML</title>
    <style>
        :root { --primary: #0F172A; --accent: #2563EB; --bg: #F8FAFC; }
        body { font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: #334155; padding: 20px; }
        .box { max-width: 600px; margin: 0 auto; background: #fff; padding: 25px; border-radius: 12px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); border: 1px solid #E2E8F0; }
        h2 { color: var(--primary); margin-bottom: 15px; font-size: 1.3rem; border-bottom: 2px solid var(--accent); padding-bottom: 8px; }
        label { display: block; margin: 12px 0 4px; font-weight: 600; font-size: 0.9rem; }
        input, select { width: 100%; padding: 10px; border: 1px solid #CBD5E1; border-radius: 6px; box-sizing: border-box; font-size: 0.95rem; }
        button { width: 100%; background: var(--accent); color: #fff; border: 0; padding: 12px; border-radius: 6px; font-weight: bold; margin-top: 18px; cursor: pointer; font-size: 1rem; }
        button:hover { background: #1D4ED8; }
        textarea { width: 100%; height: 200px; margin-top: 15px; font-family: monospace; font-size: 0.8rem; padding: 10px; box-sizing: border-box; border: 1px solid #CBD5E1; border-radius: 6px; background: #0F172A; color: #38BDF8; }
    </style>
</head>
<body>
    <div class="box">
        <h2>⚡ Generador de Landing Page Wi-Fi (NFC / QR)</h2>
        <label>Nombre de Red (SSID)</label>
        <input type="text" id="ssid" placeholder="Ej: Totalplay-2.4G-02c8">
        
        <label>Contraseña de la Red</label>
        <input type="text" id="pass" placeholder="Ej: ClaveDeAcceso123">
        
        <label>Tipo de Cifrado</label>
        <select id="type">
            <option value="WPA">WPA / WPA2 / WPA3 (Estándar)</option>
            <option value="WEP">WEP</option>
            <option value="nopass">Red Abierta (Sin Contraseña)</option>
        </select>
        
        <button onclick="generateHTML()">Generar HTML para Subir al Servidor</button>
        
        <textarea id="output" readonly placeholder="El código HTML resultante aparecerá aquí..."></textarea>
    </div>

    <script>
    function generateHTML() {
        const ssid = document.getElementById('ssid').value.trim();
        const pass = document.getElementById('pass').value.trim();
        const type = document.getElementById('type').value;
        const qrString = `WIFI:S:${ssid};T:${type};P:${pass};;`;

        const code = `<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Conectar a ${ssid} — Vínculo Seguro</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"><\/script>
    <style>
        body { font-family: -apple-system, sans-serif; background: #0F172A; color: #F8FAFC; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; padding: 15px; box-sizing: border-box; }
        .card { background: #1E293B; border-radius: 16px; padding: 25px; text-align: center; max-width: 380px; width: 100%; box-shadow: 0 10px 25px rgba(0,0,0,0.3); border: 1px solid #334155; }
        h1 { font-size: 1.25rem; margin-bottom: 5px; color: #FFFFFF; }
        p { font-size: 0.85rem; color: #94A3B8; margin-bottom: 20px; }
        .qr-wrapper { background: #FFFFFF; padding: 15px; border-radius: 12px; display: inline-block; margin-bottom: 15px; }
        .btn { background: #2563EB; color: #FFF; border: none; padding: 12px; border-radius: 8px; width: 100%; font-weight: 600; cursor: pointer; margin-top: 10px; font-size: 0.95rem; }
        .pass-box { background: #0F172A; padding: 10px; border-radius: 8px; font-family: monospace; font-size: 1.1rem; color: #38BDF8; letter-spacing: 1px; margin: 10px 0; border: 1px dashed #334155; }
        .footer { font-size: 0.75rem; color: #64748B; margin-top: 20px; }
    </style>
</head>
<body>
    <div class="card">
        <h1>📶 Conexión Wi-Fi</h1>
        <p>Red: <strong style="color:#FFF">${ssid}</strong></p>
        <div class="qr-wrapper" id="qrcode"></div>
        <p style="margin: 5px 0 10px;">Escanea con la cámara para conectar en automático</p>
        <div class="pass-box" id="passText">${pass}</div>
        <button class="btn" onclick="copyPass()">Copiar Contraseña</button>
        <div class="footer">Powered by Vínculo Seguro NFC</div>
    </div>
    <script>
        new QRCode(document.getElementById("qrcode"), { text: "${qrString}", width: 180, height: 180 });
        function copyPass() {
            navigator.clipboard.writeText("${pass}");
            alert("¡Contraseña copiada al portapapeles!");
        }
    <\/script>
</body>
</html>`;
        document.getElementById('output').value = code;
    }
    </script>
</body>
</html>
