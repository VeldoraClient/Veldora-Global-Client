<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Veldora Aim Training</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #060b14 0%, #0a1120 100%);
            color: #ffffff;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }

        /* Ana Kart (Dashboard Box) */
        .main-card {
            background: rgba(15, 20, 30, 0.4);
            border: 1px solid rgba(255, 255, 255, 0.04);
            border-radius: 24px;
            width: 900px;
            padding: 50px;
            box-sizing: border-box;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.5), inset 0 1px 0 rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
        }

        /* Sol Üst Etiket */
        .badge {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.05);
            padding: 6px 14px;
            border-radius: 20px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 13px;
            font-weight: 500;
            color: #a1a1aa;
            margin-bottom: 40px;
        }

        .badge-dot {
            width: 6px;
            height: 6px;
            background: #60a5fa;
            border-radius: 50%;
            box-shadow: 0 0 10px #60a5fa;
        }

        /* Başlıklar */
        .title-section {
            text-align: center;
            margin-bottom: 40px;
        }

        .title-section h1 {
            font-size: 48px;
            font-weight: 700;
            margin: 0 0 10px 0;
            letter-spacing: -1px;
        }

        .title-section h1 span {
            color: #7dd3fc;
        }

        .title-section p {
            color: #9ca3af;
            font-size: 15px;
            line-height: 1.6;
            max-width: 600px;
            margin: 0 auto;
        }

        /* Butonlar */
        .btn-group {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 60px;
        }

        .btn {
            padding: 14px 28px;
            border-radius: 12px;
            font-size: 15px;
            font-weight: 500;
            text-decoration: none;
            transition: 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
        }

        .btn-primary {
            background: rgba(37, 99, 235, 0.2);
            border: 1px solid rgba(59, 130, 246, 0.4);
            color: #ffffff;
            box-shadow: 0 0 20px rgba(37, 99, 235, 0.15);
        }

        .btn-primary:hover {
            background: rgba(37, 99, 235, 0.3);
            border-color: rgba(59, 130, 246, 0.6);
        }

        .btn-secondary {
            background: transparent;
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: #ffffff;
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.05);
        }

        /* Alt Kartlar */
        .features-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }

        .feature-card {
            background: rgba(255, 255, 255, 0.015);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 16px;
            padding: 24px;
            transition: 0.3s;
        }

        .feature-card:hover {
            background: rgba(255, 255, 255, 0.03);
            border-color: rgba(255, 255, 255, 0.1);
        }

        .icon-box {
            width: 36px;
            height: 36px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
            font-size: 16px;
        }

        .card-1 .icon-box { background: rgba(56, 189, 248, 0.1); color: #38bdf8; border: 1px solid rgba(56, 189, 248, 0.2); }
        .card-2 .icon-box { background: rgba(74, 222, 128, 0.1); color: #4ade80; border: 1px solid rgba(74, 222, 128, 0.2); }
        .card-3 .icon-box { background: rgba(167, 139, 250, 0.1); color: #a78bfa; border: 1px solid rgba(167, 139, 250, 0.2); }

        .feature-card h3 {
            font-size: 18px;
            font-weight: 600;
            margin: 0 0 4px 0;
        }

        .feature-card h4 {
            font-size: 13px;
            font-weight: 500;
            color: #9ca3af;
            margin: 0 0 12px 0;
        }

        .feature-card p {
            font-size: 13px;
            color: #6b7280;
            line-height: 1.5;
            margin: 0;
        }
    </style>
</head>
<body>

    <div class="main-card">
        
        <div class="badge">
            <div class="badge-dot"></div>
            Veldora
        </div>

        <div class="title-section">
            <h1>Veldora<br><span>İndirme Merkezi</span></h1>
            <p>Aim modüllerine, ücretsiz indirmelere ve Discord destek hattına en temiz başlangıç noktası. Antrenmanını elinin altında, hızlı ve kolay erişilebilir tutmak için tasarlandı.</p>
        </div>

        <div class="btn-group">
            <a href="https://dosya.co/r3vz30y2bucf/VeldoraSetup.rar.html
            " class="btn btn-primary" download>Ücretsiz İndir ↓</a>
            <a href="#" class="btn btn-secondary">Discord'a Katıl ↗</a>
        </div>

        <div class="features-grid">
            <div class="feature-card card-1">
                <div class="icon-box">⚡</div>
                <h3>Hızlı</h3>
                <h4>Akıcı Erişim</h4>
                <p>Menüler arasında kaybolmadan antrenman alanlarına doğrudan ve hızlıca ulaşın.</p>
            </div>

            <div class="feature-card card-2">
                <div class="icon-box">🛡️</div>
                <h3>Ücretsiz</h3>
                <h4>Başlangıç Sürümü</h4>
                <p>Temel aim deneyimini ve platformun akıcılığını ücretsiz sürümle test edin.</p>
            </div>

            <div class="feature-card card-3">
                <div class="icon-box">💬</div>
                <h3>Discord</h3>
                <h4>Destek Merkezi</h4>
                <p>Güncellemeler, PRO lisansları ve aim yardımı için topluluk kanalımıza katılın.</p>
            </div>
        </div>

    </div>

</body>
</html>
