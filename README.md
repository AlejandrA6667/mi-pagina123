<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mis 15 Años - Invitación</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Playfair+Display:ital,wght@0,400;1,700&family=Montserrat:wght@300;400&display=swap" rel="stylesheet">
    <style>
        :root {
            --oro: #d4af37;
            --Azul-Plateado: #ADEAF0;
            --rosa-acento: #B6D0D1;
            --texto: #4a4a4a;
            /* Nuevos colores para botones */
            --verde-asistir: #28a745;
            --rojo-no-asistir: #dc3545;
            --whatsapp: #25D366; /* Color oficial de WhatsApp */
        }

        body, html {
            margin: 0;
            padding: 0;
            font-family: 'Montserrat', sans-serif;
            background-color: white; /* Corregido de var(--rosa-claro) que no estaba definido */
            color: var(--texto);
            overflow-x: hidden;
        }

        /* --- INTERFAZ 1: LA CARTA (ANIMACIÓN DE INICIO) --- */
        #sobre-container {
            position: fixed; /* Cambiado a fixed para que cubra todo al inicio */
            top: 0; left: 0; width: 100%;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: radial-gradient(circle, #fff 0%, #B4DDDE 100%);
            transition: transform 1s ease-in-out, opacity 0.8s ease;
            z-index: 2000;
        }

        .sobre {
            background: white;
            padding: 50px;
            border-radius: 5px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            border: 2px solid var(--oro);
            max-width: 400px;
            animation: flotar 3s infinite ease-in-out;
        }

        @keyframes flotar {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        .sobre h1 { font-family: 'Dancing Script', cursive; font-size: 3rem; color: var(--oro); margin-bottom: 10px; }
        
        .btn-abrir {
            background-color: var(--oro);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1rem;
            cursor: pointer;
            border-radius: 50px;
            transition: 0.3s;
            margin-top: 20px;
            letter-spacing: 2px;
        }

        .btn-abrir:hover { transform: scale(1.05); background-color: #D8E9EB; }

        /* --- INTERFAZ 2: INVITACIÓN --- */
        #invitacion-main {
            display: none;
            opacity: 0;
            transition: opacity 1s ease;
            padding-bottom: 50px;
        }

        .header-inv {
            text-align: center;
            padding: 80px 20px;
            background: white;
        }

        .header-inv h2 { font-family: 'Dancing Script', cursive; font-size: 4rem; color: var(--oro); margin: 0; }

        /* Contador */
        #countdown {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 40px 0;
        }

        .time-box {
            background: white;
            border: 1px solid var(--oro);
            padding: 15px;
            min-width: 80px;
            border-radius: 8px;
        }

        .time-box span { display: block; font-size: 2rem; font-weight: bold; color: var(--oro); }

        /* Galería de Imágenes */
        .galeria {
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
        }

        .foto-card {
            background: white;
            margin-bottom: 40px;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            border: 1px solid var(--rosa-acento);
        }

        .foto-card img {
            width: 100%;
            height: 500px;
            object-fit: cover;
            display: block;
        }

        .foto-texto {
            padding: 25px;
            text-align: center;
            font-family: 'Playfair Display', serif;
            font-style: italic;
            font-size: 1.2rem;
        }

        /* --- SECCIÓN DE VOTOS --- */
        .votos-section {
            background: white;
            max-width: 500px;
            margin: 40px auto;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            border: 1px solid var(--oro);
            text-align: center;
        }

        .botones-voto {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 20px 0;
        }

        .btn-voto {
            padding: 15px 25px;
            border: none;
            border-radius: 10px;
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }

        .verde { background-color: var(--verde-asistir); }
        .rojo { background-color: var(--rojo-no-asistir); }
        .btn-voto:hover { transform: translateY(-3px); box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
        .btn-voto:disabled { background-color: #ccc; cursor: not-allowed; transform: none; }

        .contador-votos-display {
            display: flex;
            justify-content: space-around;
            margin-top: 20px;
            font-size: 1.1rem;
        }
        .numero-voto { font-size: 2rem; display: block; color: var(--oro); font-weight: bold; }

        /* --- BOTÓN WHATSAPP NUEVO --- */
        .ws-container {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px dashed var(--oro);
        }

        .btn-whatsapp {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background-color: var(--whatsapp);
            color: white;
            text-decoration: none;
            padding: 15px 25px;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(37, 211, 102, 0.3);
            animation: latido 2s infinite;
        }

        .btn-whatsapp:hover {
            transform: scale(1.1);
            background-color: #1eb956;
            box-shadow: 0 6px 20px rgba(37, 211, 102, 0.5);
        }

        @keyframes latido {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .ubicacion-section {
            text-align: center;
            padding: 60px 20px;
            background-color: var(--rosa-acento);
        }

        .btn-mapa {
            display: inline-block;
            text-decoration: none;
            background: #4a4a4a;
            color: white;
            padding: 15px 30px;
            border-radius: 5px;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <audio id="musica" loop>
        <source src="C:\Users\yuli1\OneDrive\Documentos\cumpleaños\LMFAO - Sexy and I Know It [wyx6JDQCslE].mp3" type="audio/mpeg">
    </audio>

    <div id="sobre-container">
        <div class="sobre">
            <p>Tienes una invitación especial para...</p>
            <h1>Mis 15 Años</h1>
            <button class="btn-abrir" onclick="abrirInvitacion()">ABRIR INVITACIÓN</button>
        </div>
    </div>

    <div id="invitacion-main">
        <div class="header-inv">
            <p>Acompañame a celebrar este día tan especial</p>
            <h2>Marlem Cristell Ramirez Trujillo</h2>
            <div id="countdown"></div>
        </div>

        <div class="galeria">
            <div class="foto-card">
                <img src="C:\Users\yuli1\OneDrive\Documentos\cumpleaños\b816b2d547a12cd8621ba9ceb47c8c70.jpg" alt="Foto 1">
                <div class="foto-texto">"Mesa De Regalos"</div>
            </div>

            <div class="foto-card">
                <img src="C:\Users\yuli1\OneDrive\Documentos\cumpleaños\509429953_9856296784481921_638771539786707306_n.jpg" alt="Foto 2">
                <div class="foto-texto">"Salon De Fiesta."</div>
            </div>

            <div class="foto-card">
                <img src="C:\Users\yuli1\OneDrive\Documentos\cumpleaños\AU_ZVEEsJSGAbGU0lsaSBLb8LQk7C1S7nTCku4YLQi5A9U7Q-e4QQvv7pEONzxjbII0Fx0AbooPzoQ1kBAeHYV5eYJyUdt7fAPuBmIsvzHM6LEwTBa5hm9EwP6Bl7foakEwb4yvDLgFvGC20n5H0xV0ZR7qBNm3HqQOaaP9IG6LROPy2ma3QiuIHz2TFFwwhNDxxpabvZrTfD3ZRS.jpg" alt="Foto 3">
                <div class="foto-texto">"El Templo De La Misa."</div>
            </div>

            <div class="foto-card">
                <img src="foto4.jpg" alt="Foto 4">
                <div class="foto-texto">"Gracias por ser parte de mi historia."</div>
            </div>

            <div class="foto-card">
                <img src="C:\Users\yuli1\OneDrive\Desktop\15 años\475120608_1159834492513401_684553523485796776_n.jpg" alt="Foto 5">
                <div class="foto-texto">"¡Te espero para celebrar juntos!"</div>
            </div>
        </div>

        <div class="votos-section">
            <h3>¿Confirmas tu asistencia?</h3>
            <div class="botones-voto">
                <button id="btnSi" class="btn-voto verde" onclick="votar('si')">SÍ ASISTIRÉ</button>
                <button id="btnNo" class="btn-voto rojo" onclick="votar('no')">NO PODRÉ IR</button>
            </div>
            <p id="msg-voto">Solo puedes votar una vez.</p>
            
            <div class="contador-votos-display">
                <div><span id="contSi" class="numero-voto">0</span>Confirmados</div>
                <div><span id="contNo" class="numero-voto">0</span>No asistirán</div>
            </div>

            <div class="ws-container">
                <p>O envíame un mensaje directo:</p>
                <a href="https://wa.me/524777208371?text=%C2%A1Hola%20Marlem!%20Confirmando%20con%20mucha%20alegr%C3%ADa%20que%20asistir%C3%A9%20a%20tus%20XV%20a%C3%B1os.%20%C2%A1Ah%C3%AD%20nos%20vemos!" 
                   target="_blank" 
                   class="btn-whatsapp">
                   📲 ENVIAR CONFIRMACIÓN POR WHATSAPP
                </a>
            </div>
        </div>

        <div class="ubicacion-section">
            <h3>Lugar del Evento</h3>
            <p>Salón de Eventos "Salon Manhattan"</p>
            <p>Aldama #36400, Purisima de bustos, Hora 6:00 p.m</p>
            <a href="https://maps.google.com" target="_blank" class="btn-mapa">VER UBICACIÓN EN GOOGLE MAPS</a>
        </div>
    </div>

    <script>
        // FUNCIÓN PARA ABRIR Y ACTIVAR MÚSICA
        function abrirInvitacion() {
            // Reproducir música
            document.getElementById('musica').play().catch(e => console.log("Audio activo"));

            // Animación de salida del sobre
            const sobre = document.getElementById('sobre-container');
            sobre.style.opacity = '0';
            setTimeout(() => {
                sobre.style.display = 'none';
                const inv = document.getElementById('invitacion-main');
                inv.style.display = 'block';
                setTimeout(() => { inv.style.opacity = '1'; }, 50);
            }, 800);

            // Cargar votos previos al abrir
            mostrarVotos();
            revisarVotoUnico();
        }

        // LÓGICA DE VOTOS
        function votar(tipo) {
            // 1. Guardar que este usuario ya votó para siempre en este navegador
            localStorage.setItem('yaVoto', 'true');
            localStorage.setItem('opcionElegida', tipo);

            // 2. Simular el conteo en tiempo real
            let si = parseInt(localStorage.getItem('votosSi') || "0");
            let no = parseInt(localStorage.getItem('votosNo') || "0");

            if(tipo === 'si') {
                si++;
                localStorage.setItem('votosSi', si);
            } else {
                no++;
                localStorage.setItem('votosNo', no);
            }

            mostrarVotos();
            revisarVotoUnico();
        }

        function mostrarVotos() {
            document.getElementById('contSi').innerText = localStorage.getItem('votosSi') || "0";
            document.getElementById('contNo').innerText = localStorage.getItem('votosNo') || "0";
        }

        function revisarVotoUnico() {
            if(localStorage.getItem('yaVoto') === 'true') {
                document.getElementById('btnSi').disabled = true;
                document.getElementById('btnNo').disabled = true;
                document.getElementById('msg-voto').innerText = "¡Tu respuesta ha sido guardada!";
            }
        }

        // TU TEMPORIZADOR ORIGINAL (NO TOCADO)
        const targetDate = new Date("August 8, 2026 00:00:00").getTime();
        const timer = setInterval(function() {
            const now = new Date().getTime();
            const diff = targetDate - now;
            const d = Math.floor(diff / (1000 * 60 * 60 * 24));
            const h = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const m = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const s = Math.floor((diff % (1000 * 60)) / 1000);
            document.getElementById("countdown").innerHTML = `
                <div class="time-box"><span>${d}</span>Días</div>
                <div class="time-box"><span>${h}</span>Horas</div>
                <div class="time-box"><span>${m}</span>Min</div>
                <div class="time-box"><span>${s}</span>Seg</div>
            `;
            if (diff < 0) {
                clearInterval(timer);
                document.getElementById("countdown").innerHTML = "¡HOY ES EL GRAN DÍA!";
            }
        }, 1000);
    </script>
</body>
</html>
