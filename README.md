<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Simfoni Waktu: Game interaktif persahabatan eksklusif tingkat premium dan VIP untuk Azriel, Fikri, Abid, dan Arfa.">
    <title>Simfoni Waktu: Ruang VIP Geng Sekolah</title>
    <style>
        /* Reset & Kontrol Premium Global */
        * { box-sizing: border-box; margin: 0; padding: 0; }
        html { scroll-behavior: smooth; }
        body {
            background: #02040a;
            color: #f8fafc;
            font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        /* Latar Belakang Aurora Cair & Interaksi Partikel Mesh */
        #particle-canvas {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            z-index: 1; pointer-events: none;
        }
        .aurora-bg {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: 
                radial-gradient(circle at 15% 25%, rgba(0, 242, 254, 0.08) 0%, transparent 45%),
                radial-gradient(circle at 85% 75%, rgba(124, 58, 237, 0.08) 0%, transparent 45%);
            z-index: 1; pointer-events: none;
        }

        .scroller { position: relative; z-index: 2; }

        /* BAR LEVEL UP SUPER PREMIUM DI ATAS LAYAR */
        .vip-status-bar {
            position: fixed; top: 0; left: 0; width: 100%; background: rgba(9, 13, 22, 0.9);
            padding: 10px 24px; border-bottom: 1px solid rgba(0, 242, 254, 0.2);
            display: flex; justify-content: space-between; align-items: center;
            z-index: 999; backdrop-filter: blur(10px);
        }
        .level-badge { background: #eab308; color: #02040a; font-weight: 900; padding: 4px 12px; border-radius: 50px; font-size: 0.8rem; box-shadow: 0 0 10px #eab308; }
        .xp-container { width: 60%; background: #02040a; height: 10px; border-radius: 10px; border: 1px solid rgba(255,255,255,0.1); overflow: hidden; position: relative; }
        .xp-bar { width: 10%; height: 100%; background: linear-gradient(90deg, #00f2fe, #7c3aed); transition: width 0.3s ease; box-shadow: 0 0 10px #00f2fe; }

        /* Halaman Utama (Hero Section) */
        .main-content {
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            min-height: 100vh; padding: 80px 24px 40px 24px; text-align: center;
        }

        .quote-card {
            background: rgba(255, 255, 255, 0.98);
            padding: 45px 40px; border-radius: 36px;
            box-shadow: 0 30px 70px rgba(0, 0, 0, 0.8), 0 0 50px rgba(0, 242, 254, 0.15);
            max-width: 660px; width: 100%; margin-bottom: 35px;
            transition: all 0.5s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .quote-card:hover { transform: translateY(-5px); box-shadow: 0 40px 80px rgba(0, 242, 254, 0.3); }

        h1 {
            color: #ffffff; font-size: 2.6rem; margin-bottom: 24px; font-weight: 900;
            line-height: 1.3; text-shadow: 0 0 25px rgba(0, 242, 254, 0.4);
        }
        
        .highlight {
            color: #00f2fe; border-right: 3px solid #00f2fe;
            white-space: nowrap; padding-right: 4px;
            animation: blink 0.75s step-end infinite;
        }
        @keyframes blink { from, to { border-color: transparent } 50% { border-color: #00f2fe; } }

        p { font-size: 1.15rem; line-height: 2; color: #0f172a; font-style: italic; }

        .karakter-link {
            color: #0284c7; font-weight: 700; font-style: normal;
            background: rgba(56, 189, 248, 0.15); padding: 2px 8px; border-radius: 8px;
            text-decoration: none; transition: all 0.2s;
        }
        .karakter-link:hover { background: #00f2fe; color: #02040a; box-shadow: 0 0 15px #00f2fe; }

        button, .btn-action {
            background: linear-gradient(135deg, #00f2fe, #7c3aed);
            color: #ffffff; font-size: 1.05rem; font-weight: 700;
            padding: 18px 40px; border-radius: 50px; border: none; cursor: pointer;
            box-shadow: 0 0 25px rgba(0, 242, 254, 0.4); letter-spacing: 0.5px;
            transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        button:hover, .btn-action:hover { transform: translateY(-4px) scale(1.04); box-shadow: 0 0 45px rgba(124, 58, 237, 0.8); }

        /* Widget Visualizer Suara */
        .music-widget {
            display: flex; align-items: center; gap: 15px; background: rgba(15, 23, 42, 0.6);
            border: 1px solid rgba(255,255,255,0.05); padding: 12px 24px; border-radius: 50px;
            margin-top: 25px; box-shadow: 0 10px 25px rgba(0,0,0,0.3); backdrop-filter: blur(10px);
        }
        .music-bar { width: 3px; height: 15px; background: #00f2fe; animation: soundWave 1.2s ease-in-out infinite alternate; border-radius: 3px; }
        .music-bar:nth-child(2) { animation-delay: 0.3s; height: 25px; }
        .music-bar:nth-child(3) { animation-delay: 0.6s; height: 18px; }
        @keyframes soundWave { 0% { transform: scaleY(0.3); } 100% { transform: scaleY(1); } }
        .music-title { font-size: 0.85rem; font-weight: 600; color: #94a3b8; }

        /* INTERAKTIF ENERGY METER */
        .game-section { max-width: 660px; width: 100%; margin: 0 auto; padding: 40px 24px; text-align: center; }
        .game-card {
            background: rgba(15, 23, 42, 0.5); border: 1px solid rgba(0, 242, 254, 0.15);
            padding: 35px; border-radius: 32px; box-shadow: 0 20px 50px rgba(0,0,0,0.6); backdrop-filter: blur(15px);
        }
        .game-card h2 { color: #ffffff; font-size: 1.7rem; margin-bottom: 12px; font-weight: 800; }
        .meter-container { background: #02040a; width: 100%; height: 26px; border-radius: 50px; margin: 25px 0; overflow: hidden; border: 1px solid rgba(255,255,255,0.05); position: relative; }
        .meter-bar { width: 45%; height: 100%; background: linear-gradient(90deg, #7c3aed, #00f2fe); border-radius: 50px; transition: width 0.6s ease; box-shadow: 0 0 20px #00f2fe; }
        .meter-text { position: absolute; width: 100%; text-align: center; font-size: 0.85rem; font-weight: 800; color: #ffffff; top: 4px; left: 0; }

        /* DATABASE PROFIL 3D DENGAN STAT BAR GAME RPG */
        .character-section { max-width: 880px; width: 100%; margin: 0 auto; padding: 60px 24px; text-align: center; }
        .section-title { font-size: 2.3rem; color: #ffffff; margin-bottom: 8px; font-weight: 800; }
        .section-subtitle { color: #4b5563; font-size: 0.95rem; margin-bottom: 50px; }
        
        .grid-container { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 25px; perspective: 1200px; }
        .flip-card { background-color: transparent; height: 350px; perspective: 1200px; cursor: pointer; }
        .flip-card-inner { position: relative; width: 100%; height: 100%; text-align: center; transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1); transform-style: preserve-3d; }
        .flip-card:hover .flip-card-inner, .flip-card.active .flip-card-inner { transform: rotateY(180deg); }
        
        .card-front, .card-back { position: absolute; width: 100%; height: 100%; -webkit-backface-visibility: hidden; backface-visibility: hidden; border-radius: 28px; padding: 24px; display: flex; flex-direction: column; justify-content: center; align-items: center; }
        .card-front { background: rgba(15, 23, 42, 0.65); border: 1px solid rgba(0, 242, 254, 0.15); box-shadow: 0 20px 40px rgba(0,0,0,0.5); backdrop-filter: blur(12px); }
        
        .avatar { width: 80px; height: 80px; background: linear-gradient(135deg, #00f2fe, #7c3aed); color: #ffffff; font-size: 1.8rem; font-weight: 800; display: flex; align-items: center; justify-content: center; border-radius: 50%; margin-bottom: 18px; box-shadow: 0 0 25px rgba(0, 242, 254, 0.5); }
        .card-front h3 { font-size: 1.4rem; color: #ffffff; margin-bottom: 6px; font-weight: 700; }
        .card-front span { font-size: 0.75rem; color: #64748b; font-weight: 700; text-transform: uppercase; letter-spacing: 1.5px; }
        
        .card-back { background: linear-gradient(135deg, #02040a, #0f172a); color: #ffffff; transform: rotateY(180deg); box-shadow: 0 25px 50px rgba(0, 242, 254, 0.1); padding: 24px; border: 1px solid #00f2fe; }
        .card-back h3 { font-size: 1.35rem; font-weight: 800; margin-bottom: 8px; color: #00f2fe; }
        .card-back p { font-size: 0.85rem; color: #cbd5e1; line-height: 1.5; font-style: normal; margin-bottom: 14px; }
        
        .stat-group { width: 100%; text-align: left; margin-bottom: 8px; }
        .stat-label { font-size: 0.7rem; text-transform: uppercase; color: #64748b; font-weight: 700; margin-bottom: 2px; display: block; }
        .stat-bar-bg { width: 100%; height: 6px; background: #02040a; border-radius: 5px; overflow: hidden; border: 1px solid rgba(255,255,255,0.05); }
        .stat-bar-fill { height: 100%; background: #00f2fe; border-radius: 5px; }
        .btn-card { background: transparent; color: #00f2fe; padding: 6px 14px; border-radius: 20px; font-size: 0.75rem; font-weight: 700; border: 1px solid rgba(0, 242, 254, 0.4); transition: all 0.2s; cursor: pointer; margin-top: 10px; }
        .btn-card:hover { background: #00f2fe; color: #02040a; }

        /* FITUR BARU: PAPAN SKOR LEADERBOARD KONTRIBUSI INTERAKTIF */
        .leaderboard-section { max-width: 660px; width: 100%; margin: 0 auto; padding: 40px 24px; text-align: center; }
        .leaderboard-card { background: rgba(15, 23, 42, 0.5); border: 1px solid rgba(124, 58, 237, 0.2); padding: 35px; border-radius: 32px; box-shadow: 0 20px 50px rgba(0,0,0,0.6); backdrop-filter: blur(15px); }
