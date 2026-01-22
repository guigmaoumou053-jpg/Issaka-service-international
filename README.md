<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>Issaka Service International | Recharges Express</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-green: #00ff88;
            --dark-bg: #05070a; /* Plus sombre pour faire ressortir les joueurs */
            --accent-gold: #ffd700;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
        body { background-color: var(--dark-bg); color: white; overflow-x: hidden; }

        /* HEADER / AFFICHE STYLE COUPE DU MONDE */
        .hero-poster {
            position: relative;
            height: 90vh;
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: flex-end; /* Texte en bas des joueurs */
            overflow: hidden;
            background: radial-gradient(circle at center, #1a2c24 0%, var(--dark-bg) 100%);
        }

        /* Montage des joueurs fusionnés */
        .players-montage {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            mask-image: linear-gradient(to bottom, black 70%, transparent 100%); /* Fond le bas des joueurs */
            -webkit-mask-image: linear-gradient(to bottom, black 70%, transparent 100%);
        }

        .players-montage img {
            height: 90%;
            position: absolute;
            bottom: 0;
            filter: drop-shadow(0 0 20px rgba(0,255,136,0.3));
            transition: transform 0.3s ease;
        }

        /* Positionnement style "Affiche" */
        .img-1 { z-index: 3; transform: translateX(-50%); } /* Joueur central (ex: Messi) */
        .img-2 { z-index: 2; transform: translateX(-110%) scale(0.9); opacity: 0.8; } /* Gauche */
        .img-3 { z-index: 2; transform: translateX(10%) scale(0.9); opacity: 0.8; } /* Droite */
        .img-4 { z-index: 1; transform: translateX(-160%) scale(0.8); opacity: 0.5; filter: blur(2px); } /* Fond gauche */
        .img-5 { z-index: 1; transform: translateX(60%) scale(0.8); opacity: 0.5; filter: blur(2px); } /* Fond droite */

        .hero-content {
            position: relative;
            z-index: 10;
            text-align: center;
            padding-bottom: 50px;
            background: linear-gradient(transparent, var(--dark-bg));
            width: 100%;
        }

        h1 { font-size: clamp(2.5rem, 8vw, 5rem); font-weight: 900; line-height: 0.9; text-transform: uppercase; }
        h1 span { color: var(--primary-green); text-shadow: 0 0 20px var(--primary-green); }
        .hero-sub { color: var(--accent-gold); letter-spacing: 5px; font-weight: 600; margin-bottom: 20px; }

        /* RESTE DU DESIGN */
        .container { max-width: 1000px; margin: 0 auto; padding: 20px; }

        .promo-box {
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid var(--primary-green);
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            margin: -30px 20px 40px;
            position: relative;
            z-index: 20;
            backdrop-filter: blur(10px);
        }

        .promo-box strong { font-size: 3rem; color: var(--accent-gold); display: block; }

        .btn-whatsapp {
            display: block;
            background: #25D366;
            color: white;
            padding: 20px;
            border-radius: 15px;
            text-decoration: none;
            font-weight: 800;
            font-size: 1.2rem;
            text-align: center;
            transition: 0.3s;
            margin-bottom: 50px;
        }

        .bookmakers {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 20px;
        }
        .badge {
            background: #1e293b;
            padding: 5px 15px;
            border-radius: 5px;
            font-size: 0.7rem;
            border: 1px solid #334155;
        }

        footer { text-align: center; padding: 40px; color: #475569; font-size: 0.8rem; }
    </style>
</head>
<body>

<section class="hero-poster">
    <div class="players-montage">
        <img src="https://www.pngarts.com/files/3/Lionel-Messi-PNG-Image-with-Transparent-Background.png" class="img-1" alt="Messi">
        <img src="https://www.pngarts.com/files/3/Cristiano-Ronaldo-PNG-Transparent-Image.png" class="img-2" alt="Ronaldo">
        <img src="https://www.pngarts.com/files/10/Kylian-Mbappe-PNG-Photo.png" class="img-3" alt="Mbappé">
        <img src="https://www.pngarts.com/files/10/Erling-Haaland-PNG-Free-Download.png" class="img-4" alt="Haaland">
        <img src="https://www.pngarts.com/files/10/Vinicius-Junior-PNG-Pic.png" class="img-5" alt="Vinicius">
    </div>

    <div class="hero-content">
        <p class="hero-sub">PLATEFORME OFFICIELLE DE RECHARGE</p>
        <h1>ISSAKA <span>SERVICE</span></h1>
        <div class="bookmakers">
            <span class="badge">1XBET</span>
            <span class="badge">MELBET</span>
            <span class="badge">1WIN</span>
            <span class="badge">888STARZ</span>
        </div>
    </div>
</section>

<div class="container">
    <div class="promo-box">
        <p>UTILISEZ LE CODE PROMO</p>
        <strong>SAKO75</strong>
        <p style="color: var(--primary-green);">ET RECOIVEZ 200% DE BONUS IMMÉDIAT</p>
    </div>

    <a href="https://wa.me/22675244584" class="btn-whatsapp">
        CONTACTER SUR WHATSAPP (+226 75 24 45 84)
    </a>

    <footer>
        <p>© 2026 ISSAKA SERVICE INTERNATIONAL - BURKINA FASO</p>
    </footer>
</div>

</body>
</html>
