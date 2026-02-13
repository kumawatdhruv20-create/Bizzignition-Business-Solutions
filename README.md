# Bizzignition-Business-Solutions
<html lang="en">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bizzignition - Business Setup &amp; Corporate Banking</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            height: 100%;
            overflow-y: auto;
        }

        :root {
            --primary-gold: #D4AF37;
            --deep-charcoal: #1A1A1A;
            --vibrant-orange: #FF6B35;
            --rich-purple: #6B2D5C;
            --electric-blue: #00D9FF;
            --soft-cream: #F5F1E8;
            --accent-gold: #FFD700;
            --dark-purple: #4A1F47;
            --warm-orange: #FF8C42;
            --slate-gray: #3A3A3A;
            --text-dark: #1A1A1A;
            --text-light: #666666;
        }

        body {
            font-family: 'Segoe UI', 'Roboto', sans-serif;
            color: var(--text-dark);
            background-color: var(--soft-cream);
            line-height: 1.6;
        }

        .container-wrapper {
            width: 100%;
            background-color: var(--soft-cream);
        }

        /* ==================== PREMIUM LOGO DESIGN ==================== */
        .logo-premium {
            position: relative;
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Outer ring - represents global business */
        .logo-outer-ring {
            position: absolute;
            width: 100%;
            height: 100%;
            border: 3px solid var(--primary-gold);
            border-radius: 50%;
            animation: rotateClockwise 20s linear infinite;
        }

        /* Inner rocket/ignition - represents growth and spark */
        .logo-rocket {
            position: absolute;
            width: 35px;
            height: 35px;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: floatUp 3s ease-in-out infinite;
        }

        /* Rocket body */
        .rocket-body {
            width: 12px;
            height: 20px;
            background: linear-gradient(180deg, var(--vibrant-orange) 0%, var(--warm-orange) 100%);
            border-radius: 6px 6px 0 0;
            position: relative;
            box-shadow: 0 0 10px rgba(255, 107, 53, 0.6);
        }

        /* Rocket flame */
        .rocket-flame {
            position: absolute;
            bottom: -12px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 6px solid transparent;
            border-right: 6px solid transparent;
            border-top: 12px solid var(--vibrant-orange);
            animation: flameFlicker 0.3s ease-in-out infinite;
            filter: drop-shadow(0 0 5px rgba(255, 107, 53, 0.8));
        }

        /* Rocket wings */
        .rocket-wing {
            position: absolute;
            bottom: 5px;
            width: 6px;
            height: 8px;
            background: var(--accent-gold);
            border-radius: 2px;
        }

        .rocket-wing-left {
            left: -6px;
            transform: rotate(-30deg);
        }

        .rocket-wing-right {
            right: -6px;
            transform: rotate(30deg);
        }

        /* Sparkles around rocket */
        .logo-sparkles {
            position: absolute;
            width: 100%;
            height: 100%;
        }

        .sparkle {
            position: absolute;
            width: 3px;
            height: 3px;
            background: var(--primary-gold);
            border-radius: 50%;
            animation: twinkle 1.5s ease-in-out infinite;
        }

        .sparkle-1 { top: 5px; left: 50%; animation-delay: 0s; }
        .sparkle-2 { top: 15px; right: 8px; animation-delay: 0.3s; }
        .sparkle-3 { bottom: 8px; right: 10px; animation-delay: 0.6s; }
        .sparkle-4 { top: 18px; left: 8px; animation-delay: 0.9s; }

        /* Center nucleus - represents business core */
        .logo-nucleus {
            position: absolute;
            width: 6px;
            height: 6px;
            background: var(--electric-blue);
            border-radius: 50%;
            box-shadow: 0 0 8px var(--electric-blue);
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes rotateClockwise {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        @keyframes floatUp {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }

        @keyframes flameFlicker {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.3); }
        }

        /* ==================== NAVIGATION ==================== */
        nav {
            position: sticky;
            top: 0;
            z-index: 50;
            background: linear-gradient(135deg, var(--deep-charcoal) 0%, var(--dark-purple) 100%);
            backdrop-filter: blur(10px);
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3);
            border-bottom: 2px solid var(--primary-gold);
        }

        nav-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 2rem;
        }

        .logo-section {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-shrink: 0;
        }

        .logo-text {
            font-size: 1.3rem;
            font-weight: 900;
            background: linear-gradient(135deg, var(--primary-gold), var(--accent-gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: 2px;
            font-variant: small-caps;
        }

        nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
            margin: 0;
            flex: 1;
        }

        nav-links a {
            color: var(--soft-cream);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            transition: all 0.3s ease;
            position: relative;
            letter-spacing: 0.3px;
        }

        nav-links a:hover {
            color: var(--primary-gold);
        }

        nav-links a::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, var(--vibrant-orange), var(--primary-gold));
            transition: width 0.3s ease;
        }

        nav-links a:hover::after {
            width: 100%;
        }

        .cta-button {
            background: linear-gradient(135deg, var(--vibrant-orange) 0%, var(--warm-orange) 100%);
            color: var(--soft-cream);
            padding: 0.75rem 1.5rem;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 700;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(255, 107, 53, 0.3);
            letter-spacing: 0.5px;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            white-space: nowrap;
            flex-shrink: 0;
        }

        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 30px rgba(255, 107, 53, 0.5);
            color: var(--soft-cream);
        }

        .cta-button-alt {
            background: linear-gradient(135deg, var(--rich-purple) 0%, var(--dark-purple) 100%);
            box-shadow: 0 4px 15px rgba(107, 45, 92, 0.3);
        }

        .cta-button-alt:hover {
            box-shadow: 0 8px 30px rgba(107, 45, 92, 0.5);
        }

        /* ==================== HERO SECTION ==================== */
        .hero {
            background: linear-gradient(135deg, var(--deep-charcoal) 0%, var(--dark-purple) 50%, var(--slate-gray) 100%);
            padding: 6rem 2rem;
            text-align: center;
            min-height: 600px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            color: var(--soft-cream);
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 20% 50%, rgba(255, 107, 53, 0.08) 0%, transparent 50%),
                        radial-gradient(circle at 80% 80%, rgba(212, 175, 55, 0.08) 0%, transparent 50%);
            pointer-events: none;
        }

        .hero::after {
            content: '';
            position: absolute;
            width: 300px;
            height: 300px;
            background: radial-gradient(circle, rgba(0, 217, 255, 0.1) 0%, transparent 70%);
            border-radius: 50%;
            top: 50%;
            left: 10%;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0); }
            25% { transform: translate(20px, -20px); }
            50% { transform: translate(0, -40px); }
            75% { transform: translate(-20px, -20px); }
        }

        .hero-content {
            max-width: 900px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
            animation: slideInUp 0.8s ease-out;
        }

        @keyframes slideInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 900;
            margin-bottom: 1rem;
            line-height: 1.2;
            letter-spacing: -0.5px;
            color: var(--soft-cream);
            text-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
        }

        .hero h1 .highlight {
            background: linear-gradient(135deg, var(--primary-gold), var(--accent-gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            color: rgba(245, 241, 232, 0.95);
            font-weight: 300;
            letter-spacing: 0.3px;
            line-height: 1.7;
        }

        .hero-badges {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-bottom: 2.5rem;
            flex-wrap: wrap;
        }

        .badge {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-weight: 600;
            color: var(--soft-cream);
            font-size: 0.95rem;
            background: rgba(212, 175, 55, 0.12);
            padding: 0.75rem 1.5rem;
            border-radius: 50px;
            border: 1px solid rgba(212, 175, 55, 0.3);
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
            margin-bottom: 2rem;
        }

        /* ==================== FEATURE CARDS ==================== */
        .features-grid {
            max-width: 1400px;
            margin: 0 auto;
            padding: 4rem 2rem;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%);
            border: 2px solid var(--primary-gold);
            border-radius: 12px;
            padding: 2rem;
            text-align: center;
            transition: all 0.3s ease;
            animation: fadeInUp 0.6s ease-out forwards;
            opacity: 0;
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--vibrant-orange), var(--primary-gold));
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .feature-card:nth-child(1) { animation-delay: 0.1s; }
        .feature-card:nth-child(2) { animation-delay: 0.2s; }
        .feature-card:nth-child(3) { animation-delay: 0.3s; }
        .feature-card:nth-child(4) { animation-delay: 0.4s; }

        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(255, 107, 53, 0.2);
            border-color: var(--vibrant-orange);
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(255, 107, 53, 0.08) 100%);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
            display: inline-block;
        }

        .feature-card h3 {
            font-size: 1.25rem;
            color: var(--deep-charcoal);
            margin-bottom: 0.75rem;
            font-weight: 700;
            letter-spacing: 0.3px;
        }

        .feature-card p {
            color: var(--text-light);
            font-size: 0.95rem;
            line-height: 1.6;
            font-weight: 400;
        }

        /* ==================== SECTION HEADERS ==================== */
        .section-header {
            text-align: center;
            margin-bottom: 3rem;
            animation: slideInUp 0.8s ease-out;
        }

        .section-header h2 {
            font-size: 2.5rem;
            color: var(--deep-charcoal);
            margin-bottom: 1rem;
            font-weight: 900;
            letter-spacing: 0.5px;
        }

        .section-header h2 .gradient-text {
            background: linear-gradient(135deg, var(--vibrant-orange), var(--primary-gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .section-header p {
            font-size: 1.1rem;
            color: var(--text-light);
            max-width: 600px;
            margin: 0 auto;
        }

        /* ==================== SECTIONS ==================== */
        section {
            padding: 4rem 2rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        section:nth-child(odd) {
            background-color: rgba(212, 175, 55, 0.05);
        }

        /* ==================== PROFILE SECTION ==================== */
        .profile-content {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(107, 45, 92, 0.08) 100%);
            padding: 3rem;
            border-radius: 12px;
            border: 2px solid var(--primary-gold);
            margin: 2rem 0;
        }

        .profile-content h3 {
            color: var(--vibrant-orange);
            font-size: 1.75rem;
            font-weight: 700;
            margin-bottom: 1rem;
            letter-spacing: 0.3px;
        }

        .profile-content p {
            color: var(--text-dark);
            line-height: 1.9;
            font-size: 1.05rem;
            font-weight: 400;
        }

        /* ==================== TABS ==================== */
        .tabs-container {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
            border-bottom: 2px solid var(--primary-gold);
            flex-wrap: wrap;
        }

        .tab-button {
            padding: 1rem 1.5rem;
            background: none;
            border: none;
            border-bottom: 3px solid transparent;
            color: var(--text-dark);
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1rem;
            letter-spacing: 0.3px;
            position: relative;
        }

        .tab-button.active {
            color: var(--vibrant-orange);
            border-bottom-color: var(--vibrant-orange);
        }

        .tab-button:hover {
            color: var(--primary-gold);
        }

        .tab-content {
            display: none;
            animation: fadeIn 0.3s ease-out;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .tab-content-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin-top: 1.5rem;
        }

        .deliverable-item {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%);
            padding: 1.5rem;
            border-radius: 10px;
            border-left: 4px solid var(--vibrant-orange);
            border: 2px solid var(--primary-gold);
        }

        .deliverable-item::before {
            content: '✓';
            font-size: 1.5rem;
            color: var(--vibrant-orange);
            font-weight: 800;
            margin-right: 0.75rem;
        }

        .deliverable-item h4 {
            color: var(--deep-charcoal);
            font-weight: 700;
            margin-bottom: 0.25rem;
            letter-spacing: 0.3px;
        }

        .deliverable-item p {
            color: var(--text-light);
            font-size: 0.9rem;
        }

        /* ==================== PRICING CARDS ==================== */
        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .pricing-card {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%);
            border: 2px solid var(--primary-gold);
            border-radius: 12px;
            padding: 2.5rem;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .pricing-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--vibrant-orange), var(--primary-gold));
        }

        .pricing-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(255, 107, 53, 0.2);
            border-color: var(--vibrant-orange);
        }

        .pricing-card h3 {
            color: var(--deep-charcoal);
            font-size: 1.5rem;
            margin-bottom: 1rem;
            font-weight: 700;
            letter-spacing: 0.3px;
        }

        .pricing-amount {
            font-size: 2.5rem;
            color: var(--vibrant-orange);
            font-weight: 800;
            margin-bottom: 0.5rem;
        }

        .pricing-period {
            color: var(--text-light);
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
        }

        .pricing-features {
            list-style: none;
            margin-bottom: 2rem;
        }

        .pricing-features li {
            color: var(--text-dark);
            margin-bottom: 0.75rem;
            padding-left: 1.5rem;
            position: relative;
            font-weight: 500;
        }

        .pricing-features li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--vibrant-orange);
            font-weight: 800;
        }

        /* ==================== FREEZONE GRID ==================== */
        .freezone-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .freezone-card {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%);
            border: 2px solid var(--primary-gold);
            border-radius: 12px;
            padding: 2rem;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .freezone-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--vibrant-orange), var(--primary-gold));
        }

        .freezone-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 12px 35px rgba(255, 107, 53, 0.15);
            border-color: var(--vibrant-orange);
        }

        .freezone-card h3 {
            color: var(--deep-charcoal);
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 0.75rem;
            letter-spacing: 0.3px;
        }

        .freezone-price {
            font-size: 2rem;
            color: var(--vibrant-orange);
            font-weight: 800;
            margin-bottom: 1.5rem;
        }

        .freezone-card p {
            color: var(--text-light);
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
            line-height: 1.6;
        }

        .freezone-buttons {
            display: flex;
            gap: 1rem;
            flex-direction: column;
        }

        .whatsapp-btn {
            background: linear-gradient(135deg, #0F8C3D 0%, #0A5C2A 100%);
            color: white;
            padding: 0.75rem 1.5rem;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 700;
            border: none;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.75rem;
            font-size: 0.95rem;
            box-shadow: 0 4px 12px rgba(15, 140, 61, 0.25);
            letter-spacing: 0.3px;
        }

        .whatsapp-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(15, 140, 61, 0.35);
        }

        .call-btn {
            background: linear-gradient(135deg, var(--vibrant-orange) 0%, var(--warm-orange) 100%);
            color: var(--soft-cream);
            padding: 0.75rem 1.5rem;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 700;
            border: none;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.75rem;
            font-size: 0.95rem;
            box-shadow: 0 4px 12px rgba(255, 107, 53, 0.25);
            letter-spacing: 0.3px;
        }

        .call-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(255, 107, 53, 0.35);
        }

        /* ==================== PROCESS FLOW ==================== */
        .process-flow {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .process-step {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%);
            border: 2px solid var(--primary-gold);
            border-radius: 12px;
            padding: 2rem;
            text-align: center;
            position: relative;
            transition: all 0.3s ease;
            overflow: hidden;
        }

        .process-step::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--vibrant-orange), var(--primary-gold));
        }

        .process-step:hover {
            box-shadow: 0 10px 30px rgba(255, 107, 53, 0.15);
            border-color: var(--vibrant-orange);
            transform: translateY(-5px);
        }

        .process-number {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 55px;
            height: 55px;
            background: linear-gradient(135deg, var(--vibrant-orange), var(--warm-orange));
            color: var(--soft-cream);
            border-radius: 50%;
            font-weight: 800;
            font-size: 1.5rem;
            margin: 0 auto 1rem;
            box-shadow: 0 4px 12px rgba(255, 107, 53, 0.3);
        }

        .process-step h4 {
            color: var(--deep-charcoal);
            margin-bottom: 0.75rem;
            font-weight: 700;
            letter-spacing: 0.3px;
        }

        .process-step p {
            color: var(--text-light);
            font-size: 0.95rem;
            line-height: 1.5;
        }

        /* ==================== STATS GRID ==================== */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%);
            padding: 2rem;
            border-radius: 12px;
            text-align: center;
            border: 2px solid var(--primary-gold);
            transition: all 0.3s ease;
        }

        .stat-card:hover {
            box-shadow: 0 10px 30px rgba(255, 107, 53, 0.15);
            border-color: var(--vibrant-orange);
            transform: translateY(-5px);
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--vibrant-orange);
            margin-bottom: 0.5rem;
        }

        .stat-label {
            color: var(--deep-charcoal);
            font-weight: 700;
            font-size: 1rem;
            letter-spacing: 0.3px;
        }

        .stat-description {
            color: var(--text-light);
            font-size: 0.9rem;
            margin-top: 0.5rem;
        }

        /* ==================== BUSINESS VERTICALS ==================== */
        .vertical-card {
            background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%);
            padding: 1.5rem;
            border-radius: 10px;
            border-left: 4px solid var(--vibrant-orange);
            border: 2px solid var(--primary-gold);
        }

        .vertical-card h4 {
            color: var(--deep-charcoal);
            font-weight: 700;
            margin-bottom: 0.75rem;
            letter-spacing: 0.3px;
        }

        .vertical-card p {
            color: var(--text-light);
            font-size: 0.9rem;
        }

        /* ==================== FOOTER ==================== */
        footer {
            background: linear-gradient(135deg, var(--deep-charcoal) 0%, var(--dark-purple) 100%);
            color: rgba(245, 241, 232, 0.95);
            padding: 3rem 2rem;
            text-align: center;
            border-top: 2px solid var(--primary-gold);
        }

        footer h2 {
            font-size: 1.5rem;
            font-weight: 900;
            margin-bottom: 1rem;
            letter-spacing: 0.5px;
            background: linear-gradient(135deg, var(--primary-gold), var(--accent-gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        footer p {
            opacity: 0.9;
        }

        footer a {
            color: rgba(245, 241, 232, 0.95);
            text-decoration: none;
            transition: all 0.3s ease;
            position: relative;
        }

        footer a:hover {
            color: var(--vibrant-orange);
        }

        /* ==================== RESPONSIVE ==================== */
        @media (max-width: 768px) {
            nav-links {
                gap: 1rem;
                font-size: 0.85rem;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .section-header h2 {
                font-size: 1.75rem;
            }

            section {
                padding: 2rem 1rem;
            }

            .hero {
                padding: 3rem 1rem;
                min-height: 400px;
            }

            .freezone-buttons {
                flex-direction: column;
            }

            nav-container {
                flex-wrap: wrap;
                gap: 1rem;
            }

            .cta-button {
                padding: 0.6rem 1.2rem;
                font-size: 0.85rem;
            }
        }
    </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="/_sdk/element_sdk.js" type="text/javascript"></script>
 </head>
 <body>
  <div class="container-wrapper"><!-- Navigation -->
   <nav><nav-container>
     <div class="logo-section">
      <div class="logo-premium"><!-- Outer Ring -->
       <div class="logo-outer-ring"></div><!-- Rocket -->
       <div class="logo-rocket">
        <div class="rocket-body">
         <div class="rocket-flame"></div>
         <div class="rocket-wing rocket-wing-left"></div>
         <div class="rocket-wing rocket-wing-right"></div>
        </div>
       </div><!-- Sparkles -->
       <div class="logo-sparkles">
        <div class="sparkle sparkle-1"></div>
        <div class="sparkle sparkle-2"></div>
        <div class="sparkle sparkle-3"></div>
        <div class="sparkle sparkle-4"></div>
       </div><!-- Center Nucleus -->
       <div class="logo-nucleus"></div>
      </div>
      <div class="logo-text">
       BIZZIGNITION
      </div>
     </div>
     <nav-links>
      <li><a href="#home" onclick="smoothScroll(event, 'home')">Home</a></li>
      <li><a href="#about" onclick="smoothScroll(event, 'about')">About</a></li>
      <li><a href="#services" onclick="smoothScroll(event, 'services')">Services</a></li>
      <li><a href="#contact" onclick="smoothScroll(event, 'contact')">Contact</a></li>
     </nav-links>
     <a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20learning%20more%20about%20Bizzignition%20services.%20Can%20you%20help%20me%20get%20started%3F" target="_blank" class="cta-button">💬 WhatsApp Now</a>
    </nav-container>
   </nav><!-- Hero Section -->
   <section id="home" class="hero">
    <div class="hero-content">
     <h1>Ignite Your <span class="highlight">Business</span> Into Global Reality</h1>
     <p>Expert guidance in business setup, corporate banking, funding, and compliance across UAE, India, and Cayman Islands</p>
     <div class="hero-badges">
      <div class="badge">
       ⚡ Setup in 14-17 days
      </div>
      <div class="badge">
       🔒 24/7 Support
      </div>
      <div class="badge">
       ⏱️ Response in 15 mins
      </div>
     </div>
     <div class="hero-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%20need%20an%20instant%20quote%20for%20business%20setup.%20Please%20help%20me.%20Thanks%21" target="_blank" class="cta-button">📋 Get Instant Quote</a> <a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20a%20free%20consultation%20about%20my%20business%20setup.%20Can%20we%20schedule%20a%20call%3F" target="_blank" class="cta-button cta-button-alt">🎯 Free Consultation</a>
     </div>
    </div>
   </section><!-- Features Grid -->
   <section class="features-grid">
    <div class="feature-card">
     <div class="feature-icon">
      📋
     </div>
     <h3>Business Registration</h3>
     <p>Complete registration support for UAE Mainland, Free Zones, and international jurisdictions. All documentation handled professionally.</p>
    </div>
    <div class="feature-card">
     <div class="feature-icon">
      🏦
     </div>
     <h3>Corporate Banking</h3>
     <p>End-to-end banking solutions including account opening, documentation, profiling, and full activation with top banks.</p>
    </div>
    <div class="feature-card">
     <div class="feature-icon">
      💼
     </div>
     <h3>Business Visas</h3>
     <p>Streamlined visa and Emirates ID processing for your team. Quick approval and reliable coordination with authorities.</p>
    </div>
    <div class="feature-card">
     <div class="feature-icon">
      💰
     </div>
     <h3>Funding Solutions</h3>
     <p>Access to unsecured funding up to ₹5-10 Crore and secured funding ₹50+ Crore. Expert guidance through every step.</p>
    </div>
   </section><!-- About Section -->
   <section id="about">
    <div class="section-header">
     <h2>About <span class="gradient-text">BIZZIGNITION</span></h2>
     <p>Your trusted partner in global business excellence and growth</p>
    </div>
    <div class="profile-content">
     <h3>Founder - Dhruv Kumawat</h3>
     <p>With a passion for entrepreneurship and a deep understanding of global business structures, Dhruv founded Bizzignition to bridge the gap between startup ambitions and operational reality. His mission is to empower Indian entrepreneurs and women founders to scale their businesses across borders without the complexity of legal and regulatory hurdles. Dhruv's expertise spans business setup, corporate banking, international compliance, and growth strategy across multiple jurisdictions. Under his leadership, Bizzignition has successfully established 300+ businesses globally and continues to innovate in providing comprehensive business solutions.</p>
    </div>
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; margin-top: 2rem;">
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border-left: 4px solid var(--vibrant-orange); border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--vibrant-orange); font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">Our Story</h3>
      <p style="color: var(--text-dark); line-height: 1.8;">Bizzignition was built to solve a critical problem: entrepreneurs struggle with complex business setup, banking, and compliance requirements. We realized there was a gap between startup ambitions and operational reality. Our platform bridges that gap by providing expert guidance, streamlined processes, and genuine support.</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border-left: 4px solid #00D9FF; border: 2px solid var(--primary-gold);">
      <h3 style="color: #00D9FF; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">Our Vision</h3>
      <p style="color: var(--text-dark); line-height: 1.8;">We don't just help you register a company—we help you build a legitimate, scalable business. Our vision is to empower entrepreneurs with the tools, knowledge, and support to grow beyond borders. Your success is our success.</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border-left: 4px solid var(--vibrant-orange); border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--vibrant-orange); font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">Our Mission</h3>
      <p style="color: var(--text-dark); line-height: 1.8;">To create real business outcomes, not just process paperwork. We help entrepreneurs from idea stage to structured company formation with focus on sustainable, profitable businesses.</p>
     </div>
    </div>
    <div style="margin-top: 3rem;">
     <div class="stats-grid">
      <div class="stat-card">
       <div class="stat-number">
        300+
       </div>
       <div class="stat-label">
        Businesses Served
       </div>
       <div class="stat-description">
        Successfully established globally
       </div>
      </div>
      <div class="stat-card">
       <div class="stat-number">
        5 Years
       </div>
       <div class="stat-label">
        Industry Excellence
       </div>
       <div class="stat-description">
        Proven track record since 2019
       </div>
      </div>
      <div class="stat-card">
       <div class="stat-number">
        15+
       </div>
       <div class="stat-label">
        Countries Served
       </div>
       <div class="stat-description">
        Global reach with local expertise
       </div>
      </div>
     </div>
    </div>
   </section><!-- Services Section -->
   <section id="services">
    <div class="section-header">
     <h2>Our <span class="gradient-text">Services</span></h2>
     <p>Comprehensive solutions tailored to your business needs</p>
    </div>
    <div class="tabs-container"><button class="tab-button active" onclick="switchTab(event, 'uae-mainland')">UAE Mainland</button> <button class="tab-button" onclick="switchTab(event, 'deliverables')">Deliverables</button> <button class="tab-button" onclick="switchTab(event, 'banking')">Corporate Banking</button>
    </div><!-- Tab 1: UAE Mainland -->
    <div id="uae-mainland" class="tab-content active">
     <h3 style="color: var(--deep-charcoal); font-size: 1.5rem; margin-bottom: 1rem; font-weight: 700; letter-spacing: 0.3px;">UAE Mainland Company Setup</h3>
     <p style="color: var(--text-dark); font-size: 1rem; line-height: 1.8; margin-bottom: 1.5rem;">UAE Mainland business setup gives you unlimited market access within the Emirates. You can trade directly with government entities and private consumers without restrictions. Perfect for retail, restaurants, consultancies, trading companies, and service-based businesses.</p>
     <div style="background: linear-gradient(135deg, rgba(255, 107, 53, 0.05), rgba(212, 175, 55, 0.05)); padding: 1.5rem; border-radius: 12px; border-left: 4px solid var(--vibrant-orange); border: 2px solid var(--primary-gold);">
      <h4 style="color: var(--deep-charcoal); font-weight: 700; margin-bottom: 0.75rem; letter-spacing: 0.3px;">Why Choose Mainland?</h4>
      <ul style="color: var(--text-dark); line-height: 1.8;">
       <li>✓ Unlimited retail and B2C access</li>
       <li>✓ Government contracting opportunities</li>
       <li>✓ Direct consumer market reach</li>
       <li>✓ Faster corporate banking activation</li>
       <li>✓ Higher credit limit potential</li>
      </ul>
     </div>
     <div style="margin-top: 2rem;"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20UAE%20Mainland%20company%20setup.%20Can%20you%20provide%20details%3F" target="_blank" class="cta-button">💬 Ask About UAE Mainland</a>
     </div>
    </div><!-- Tab 2: Deliverables -->
    <div id="deliverables" class="tab-content">
     <h3 style="color: var(--deep-charcoal); font-size: 1.5rem; margin-bottom: 1rem; font-weight: 700; letter-spacing: 0.3px;">What You'll Receive</h3>
     <p style="color: var(--text-dark); font-size: 1rem; line-height: 1.8; margin-bottom: 1.5rem;">Every business setup comes with a complete package of documents and registrations essential for banking, operations, compliance, and legal purposes.</p>
     <div class="tab-content-grid">
      <div class="deliverable-item">
       <h4>Trade License</h4>
       <p>Official business authorization from authority</p>
      </div>
      <div class="deliverable-item">
       <h4>Memorandum &amp; Articles</h4>
       <p>Legal document defining company structure</p>
      </div>
      <div class="deliverable-item">
       <h4>Establishment Card</h4>
       <p>Identity card for your company</p>
      </div>
      <div class="deliverable-item">
       <h4>Bank Readiness Letter</h4>
       <p>Supporting document for bank account</p>
      </div>
      <div class="deliverable-item">
       <h4>Visa Stamps (3-4)</h4>
       <p>Work visa allocations for team</p>
      </div>
      <div class="deliverable-item">
       <h4>Emirates ID</h4>
       <p>Personal ID for visa holders</p>
      </div>
      <div class="deliverable-item">
       <h4>Office Lease Agreement</h4>
       <p>Registered tenancy contract</p>
      </div>
      <div class="deliverable-item">
       <h4>Corporate Bank Account</h4>
       <p>Fully activated business account</p>
      </div>
     </div>
     <div style="margin-top: 2rem;"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27d%20like%20to%20know%20more%20about%20the%20complete%20deliverables%20package.%20Please%20explain%20all%20documents.%20Thanks%21" target="_blank" class="cta-button">📄 Get Full Deliverables List</a>
     </div>
    </div><!-- Tab 3: Corporate Banking -->
    <div id="banking" class="tab-content">
     <h3 style="color: var(--deep-charcoal); font-size: 1.5rem; margin-bottom: 1rem; font-weight: 700; letter-spacing: 0.3px;">Corporate Banking Solutions</h3>
     <p style="color: var(--text-dark); font-size: 1rem; line-height: 1.8; margin-bottom: 1.5rem;">We provide end-to-end corporate banking support with documentation, profiling, compliance, and activation.</p>
     <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem;">
      <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
       <h4 style="color: var(--deep-charcoal); font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">Documentation</h4>
       <p style="color: var(--text-light); line-height: 1.6;">All required documents prepared including company certificate, trade license, MOA, director ID copies, and financial statements.</p>
      </div>
      <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
       <h4 style="color: var(--deep-charcoal); font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">Bank Profiling</h4>
       <p style="color: var(--text-light); line-height: 1.6;">We profile your company with banks based on industry and business model for better terms and higher credit limits.</p>
      </div>
      <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
       <h4 style="color: var(--deep-charcoal); font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">Compliance &amp; KYC</h4>
       <p style="color: var(--text-light); line-height: 1.6;">We manage regulatory compliance and KYC requirements including AML checks and beneficial ownership verification.</p>
      </div>
     </div>
     <div style="margin-top: 2rem;"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%20need%20help%20with%20corporate%20banking%20setup.%20What%20are%20the%20steps%20and%20timeline%3F" target="_blank" class="cta-button">🏦 Setup Banking Now</a>
     </div>
    </div>
   </section><!-- Freezone Section -->
   <section id="freezone">
    <div class="section-header">
     <h2>Freezone Setup - <span class="gradient-text">UAE</span></h2>
     <p>Premium tax-free business setup across all major UAE Freezones</p>
    </div>
    <p style="text-align: center; color: var(--text-dark); font-size: 1rem; margin-bottom: 2rem; max-width: 800px; margin-left: auto; margin-right: auto;">Freezones offer 100% foreign ownership, tax exemption on profits, and full repatriation of funds. Perfect for trading, IT, consulting, and FMCG businesses.</p>
    <div class="freezone-grid">
     <div class="freezone-card">
      <h3>IFZA</h3>
      <div class="freezone-price">
       AED 19,000
      </div>
      <p>International Free Zone Authority Dubai. Perfect for trading, IT, and professional services.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20IFZA%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>RAK</h3>
      <div class="freezone-price">
       AED 13,000
      </div>
      <p>Ras Al Khaimah Free Zone with cost-effective setup and strong government support.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20RAK%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>Meydan</h3>
      <div class="freezone-price">
       AED 23,000
      </div>
      <p>Premium free zone in Dubai with focus on logistics and high-value businesses.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20Meydan%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>SPC</h3>
      <div class="freezone-price">
       AED 14,300
      </div>
      <p>Saadiyat Free Zone Abu Dhabi. Great for tech startups and consultancies.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20SPC%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>SHAMS</h3>
      <div class="freezone-price">
       AED 14,000
      </div>
      <p>Sharjah Media City with focus on media, IT, and creative businesses.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20SHAMS%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>Ajman</h3>
      <div class="freezone-price">
       AED 10,800
      </div>
      <p>Most cost-effective Freezone option with zero restrictions on profit repatriation.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20Ajman%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>DMCC</h3>
      <div class="freezone-price">
       AED 43,000
      </div>
      <p>Precious Metals &amp; Diamonds Free Zone for commodity trading with international recognition.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20DMCC%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>Fujairah</h3>
      <div class="freezone-price">
       AED 9,000
      </div>
      <p>Most affordable Freezone with growing business community for trading and e-commerce.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20Fujairah%20Freezone%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>Mussafah Abu Dhabi</h3>
      <div class="freezone-price">
       AED 13,000
      </div>
      <p>Industrial and trading freezone ideal for manufacturing and industrial businesses.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20Mussafah%20Abu%20Dhabi%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
     <div class="freezone-card">
      <h3>Masdar Abu Dhabi</h3>
      <div class="freezone-price">
       AED 22,000
      </div>
      <p>Premium sustainable business zone focused on renewable energy and green businesses.</p>
      <div class="freezone-buttons"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20Masdar%20Abu%20Dhabi%20setup.%20Please%20provide%20details%20and%20pricing.%20Thanks%21" target="_blank" class="whatsapp-btn">💬 WhatsApp Info</a> <a href="tel:+919822182741" class="call-btn">📞 Call Now</a>
      </div>
     </div>
    </div>
   </section><!-- Cayman Islands Section -->
   <section>
    <div class="section-header">
     <h2>International Expansion - <span class="gradient-text">Cayman Islands</span></h2>
     <p>Tax-efficient corporate structure for global business operations</p>
    </div>
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; margin-top: 2rem;">
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--vibrant-orange); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">🌍 What Is Cayman Company?</h3>
      <p style="color: var(--text-dark); line-height: 1.8;">A Cayman Islands company is an international business entity offering zero tax on profits, complete privacy, and strong regulatory framework. Perfect for entrepreneurs looking to scale globally and optimize tax efficiency. Setup takes 15-20 working days.</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
      <h3 style="color: #00D9FF; font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">💰 Why Choose Cayman?</h3>
      <ul style="color: var(--text-dark); line-height: 1.8;">
       <li>✓ Zero corporate tax on profits</li>
       <li>✓ Complete financial privacy</li>
       <li>✓ Strong regulatory reputation</li>
       <li>✓ International banking support</li>
       <li>✓ Easy fund repatriation</li>
       <li>✓ Recognized globally</li>
      </ul>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--vibrant-orange); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">📋 Setup Process</h3>
      <p style="color: var(--text-dark); line-height: 1.8;"><strong>Step 1:</strong> Submit details. <strong>Step 2:</strong> We process registration. <strong>Step 3:</strong> Receive certificate. <strong>Step 4:</strong> Open bank account. <strong>Step 5:</strong> Complete compliance setup.</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
      <h3 style="color: #00D9FF; font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">⚖️ Compliance Requirements</h3>
      <ul style="color: var(--text-dark); line-height: 1.8;">
       <li>• Registered office in Cayman Islands</li>
       <li>• Company director (can be nominee)</li>
       <li>• Secretary (optional but recommended)</li>
       <li>• Annual statutory filing</li>
       <li>• Bank account with international bank</li>
      </ul>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--vibrant-orange); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">🏦 International Banking</h3>
      <p style="color: var(--text-dark); line-height: 1.8;">Access to major international banks including Standard Chartered, HSBC, and Citi Bank. Banking supports multi-currency transactions and international trade. Account activation takes 5-10 working days after incorporation.</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--vibrant-orange) 0%, var(--warm-orange) 100%); padding: 2.5rem; border-radius: 12px; color: var(--soft-cream); border: 2px solid var(--primary-gold);">
      <h3 style="font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">💎 Pricing &amp; Setup</h3>
      <p style="font-size: 1.1rem; margin-bottom: 0.5rem;"><strong>Company Setup: USD 5,000</strong></p>
      <p style="margin-bottom: 1.5rem;">Includes registration, certificate of incorporation, compliance documents, and initial bank readiness.</p>
      <p style="font-size: 1rem; margin-bottom: 0.5rem;"><strong>Annual Compliance Package: USD 3,000 + VAT</strong></p>
      <p style="margin-bottom: 1.5rem;">Regulatory compliance, annual filing, and statutory requirements</p>
      <div style="display: flex; gap: 1rem; flex-wrap: wrap;"><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20Cayman%20Islands%20company%20setup.%20Please%20provide%20complete%20details.%20Thanks%21" target="_blank" class="cta-button" style="display: inline-flex;">💬 WhatsApp Agent</a> <a href="tel:+919822182741" class="cta-button" style="display: inline-flex;">📞 Call Agent</a>
      </div>
     </div>
    </div>
   </section><!-- Business Verticals Section -->
   <section>
    <div class="section-header">
     <h2>Business Verticals We <span class="gradient-text">Handle</span></h2>
     <p>100+ different business types across all industries - from trading to technology</p>
    </div>
    <p style="text-align: center; color: var(--text-dark); font-size: 1rem; margin-bottom: 2rem; max-width: 800px; margin-left: auto; margin-right: auto;">We have successfully set up businesses across virtually every industry. Our team has expertise in handling diverse business models and compliance requirements.</p>
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1.5rem; margin-top: 2rem;">
     <div class="vertical-card">
      <h4>📱 Technology &amp; IT</h4>
      <p>Software development, IT consulting, SaaS, web development, AI/ML solutions</p>
     </div>
     <div class="vertical-card">
      <h4>🛍️ E-Commerce &amp; Retail</h4>
      <p>Online stores, dropshipping, retail outlets, marketplace sellers, fashion</p>
     </div>
     <div class="vertical-card">
      <h4>🏭 Import/Export &amp; Trading</h4>
      <p>General trading, wholesale distribution, commodities, finished goods</p>
     </div>
     <div class="vertical-card">
      <h4>💼 Consulting &amp; Professional Services</h4>
      <p>Management consulting, business consulting, legal services, accounting</p>
     </div>
     <div class="vertical-card">
      <h4>🍽️ Food &amp; Beverage</h4>
      <p>Restaurants, cafes, food delivery, catering, beverage brands</p>
     </div>
     <div class="vertical-card">
      <h4>🏥 Healthcare &amp; Wellness</h4>
      <p>Medical clinics, healthcare consultancy, fitness centers, pharmaceuticals</p>
     </div>
     <div class="vertical-card">
      <h4>✈️ Travel &amp; Tourism</h4>
      <p>Travel agencies, tour operators, hospitality, hotels, resorts</p>
     </div>
     <div class="vertical-card">
      <h4>🎓 Education &amp; Training</h4>
      <p>Online courses, training centers, tutoring, e-learning platforms</p>
     </div>
    </div>
    <div style="background: linear-gradient(135deg, var(--vibrant-orange) 0%, var(--warm-orange) 100%); padding: 2.5rem; border-radius: 12px; margin-top: 2rem; color: var(--soft-cream); text-align: center; border: 2px solid var(--primary-gold);">
     <h3 style="font-size: 1.5rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.5px;">✨ Your Industry Not Listed?</h3>
     <p style="margin-bottom: 1.5rem; font-size: 1rem;">No problem! We work with virtually any business type. Contact us to discuss your specific requirements.</p><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20My%20industry%20is%20unique.%20Can%20you%20help%20me%20set%20up%20my%20business%3F%20Let%27s%20discuss%21" target="_blank" class="cta-button" style="display: inline-flex;">💬 Contact Us</a>
    </div>
   </section><!-- Funding Section -->
   <section>
    <div class="section-header">
     <h2>Business Funding Solutions - <span class="gradient-text">India</span></h2>
     <p>Access capital for growth without collateral or with secure backing</p>
    </div>
    <div class="pricing-grid">
     <div class="pricing-card">
      <h3>Unsecured Funding</h3>
      <div class="pricing-amount">
       ₹5-10 Cr
      </div>
      <p class="pricing-period">Quick access to growth capital</p>
      <ul class="pricing-features">
       <li>No collateral requirement</li>
       <li>CIBIL score 700+ required</li>
       <li>Minimum 2 years operation</li>
       <li>ITR and financial statements</li>
       <li>10 working days processing</li>
       <li>12-24 months repayment</li>
      </ul><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20unsecured%20funding%20up%20to%205-10%20crore.%20Please%20share%20details.%20Thanks%21" class="cta-button" style="width: 100%; text-align: center;">Get More Info</a>
     </div>
     <div class="pricing-card">
      <h3>Secured Funding</h3>
      <div class="pricing-amount">
       ₹50+ Cr
      </div>
      <p class="pricing-period">Large-scale capital with collateral</p>
      <ul class="pricing-features">
       <li>Property or asset backed</li>
       <li>CIBIL score 750+ required</li>
       <li>Minimum 3 years operation</li>
       <li>Audited financials required</li>
       <li>10 working days processing</li>
       <li>24-60 months repayment</li>
      </ul><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20secured%20funding%2050%2B%20crore.%20Please%20share%20details.%20Thanks%21" class="cta-button" style="width: 100%; text-align: center;">Get More Info</a>
     </div>
     <div class="pricing-card">
      <h3>Woman Founder Funding</h3>
      <div class="pricing-amount">
       ₹1-5 Cr
      </div>
      <p class="pricing-period">Special support for women entrepreneurs</p>
      <ul class="pricing-features">
       <li>Dedicated funding programs</li>
       <li>Lower CIBIL requirement</li>
       <li>Flexible eligibility criteria</li>
       <li>Government support schemes</li>
       <li>10 working days processing</li>
       <li>12 months minimum repayment</li>
      </ul><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20a%20woman%20founder%20interested%20in%20funding%201-5%20crore.%20Please%20share%20details.%20Thanks%21" class="cta-button cta-button-alt" style="width: 100%; text-align: center;">Get More Info</a>
     </div>
    </div>
   </section><!-- Compliance Section -->
   <section>
    <div class="section-header">
     <h2>Compliance &amp; Ongoing <span class="gradient-text">Support</span></h2>
     <p>Monthly support to keep your business compliant and audit-ready</p>
    </div>
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem; margin-top: 2rem;">
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border-top: 4px solid var(--vibrant-orange); border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--deep-charcoal); font-size: 1.25rem; font-weight: 700; margin-bottom: 0.5rem; letter-spacing: 0.3px;">UAE Mainland &amp; Freezone</h3>
      <div style="font-size: 1.5rem; color: var(--vibrant-orange); font-weight: 800; margin-bottom: 1rem;">
       AED 4,000/mo
      </div>
      <p style="color: var(--text-light); margin-bottom: 1.5rem; font-size: 0.95rem;">Complete bookkeeping, VAT, audit support, and legal handling</p>
      <h4 style="color: var(--deep-charcoal); font-weight: 700; margin: 1rem 0 0.75rem; letter-spacing: 0.3px;">What's Included:</h4>
      <ul style="color: var(--text-dark); line-height: 1.8; font-size: 0.95rem;">
       <li>✓ Complete bookkeeping</li>
       <li>✓ Monthly bank reconciliation</li>
       <li>✓ VAT filing &amp; support</li>
       <li>✓ Annual audit coordination</li>
       <li>✓ Financial statements prep</li>
       <li>✓ Tax planning advice</li>
       <li>✓ Legal compliance check</li>
       <li>✓ Regulatory filing support</li>
      </ul><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20UAE%20compliance%20package.%20Please%20explain%20all%20services%20included.%20Thanks%21" class="cta-button" style="width: 100%; text-align: center; margin-top: 1rem;">Connect with Agent</a>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border-top: 4px solid #00D9FF; border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--deep-charcoal); font-size: 1.25rem; font-weight: 700; margin-bottom: 0.5rem; letter-spacing: 0.3px;">Cayman Islands</h3>
      <div style="font-size: 1.5rem; color: var(--vibrant-orange); font-weight: 800; margin-bottom: 1rem;">
       USD 3,000 + VAT/yr
      </div>
      <p style="color: var(--text-light); margin-bottom: 1.5rem; font-size: 0.95rem;">Annual compliance, statutory filing, and regulatory requirements - DIFFERENT from UAE</p>
      <h4 style="color: var(--deep-charcoal); font-weight: 700; margin: 1rem 0 0.75rem; letter-spacing: 0.3px;">What's Included:</h4>
      <ul style="color: var(--text-dark); line-height: 1.8; font-size: 0.95rem;">
       <li>✓ Annual statutory filing</li>
       <li>✓ Regulatory compliance</li>
       <li>✓ Financial statement prep</li>
       <li>✓ Legal documentation</li>
       <li>✓ Director reporting</li>
       <li>✓ Beneficial ownership update</li>
       <li>✓ Compliance advisory</li>
       <li>✓ 24/7 support access</li>
      </ul><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20interested%20in%20Cayman%20compliance%20package.%20Please%20explain%20all%20services%20included.%20Thanks%21" class="cta-button cta-button-alt" style="width: 100%; text-align: center; margin-top: 1rem;">Connect with Agent</a>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold);">
      <h3 style="color: var(--deep-charcoal); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">Why Compliance Matters</h3>
      <p style="color: var(--text-dark); line-height: 1.8; margin-bottom: 1rem; font-size: 0.95rem;">Compliance protects your business from penalties and legal issues. Proper bookkeeping helps you understand your business and prepare for growth.</p>
      <ul style="color: var(--text-dark); line-height: 1.8; font-size: 0.95rem;">
       <li>🛡️ Avoid government penalties</li>
       <li>📊 Real-time financial visibility</li>
       <li>🏦 Better banking relationships</li>
       <li>💰 Easier funding qualification</li>
       <li>⚖️ Legal protection</li>
       <li>📈 Growth readiness</li>
      </ul>
     </div>
    </div>
   </section><!-- Process Section -->
   <section>
    <div class="section-header">
     <h2>Our Complete <span class="gradient-text">Process</span></h2>
     <p>From idea to operational business in structured steps</p>
    </div>
    <div class="process-flow">
     <div class="process-step">
      <div class="process-number">
       1
      </div>
      <h4>Understand Your Idea</h4>
      <p>We learn about your business, goals, and industry to recommend the best structure.</p>
     </div>
     <div class="process-step">
      <div class="process-number">
       2
      </div>
      <h4>Choose Jurisdiction</h4>
      <p>We recommend UAE Mainland, Freezone, Cayman Islands, or India based on your needs.</p>
     </div>
     <div class="process-step">
      <div class="process-number">
       3
      </div>
      <h4>Register Company</h4>
      <p>We handle all registration paperwork and government submissions within 14-17 days.</p>
     </div>
     <div class="process-step">
      <div class="process-number">
       4
      </div>
      <h4>Process Visas &amp; IDs</h4>
      <p>Work visas and Emirates IDs are processed for directors and employees.</p>
     </div>
     <div class="process-step">
      <div class="process-number">
       5
      </div>
      <h4>Arrange Banking</h4>
      <p>We prepare documentation and activate your corporate bank account with full access.</p>
     </div>
     <div class="process-step">
      <div class="process-number">
       6
      </div>
      <h4>Support Funding</h4>
      <p>We assist with funding applications, connecting you with financial institutions.</p>
     </div>
     <div class="process-step">
      <div class="process-number">
       7
      </div>
      <h4>Assist Operations</h4>
      <p>We provide ongoing compliance support, bookkeeping, and advisory services.</p>
     </div>
     <div class="process-step">
      <div class="process-number">
       8
      </div>
      <h4>Handover &amp; Support</h4>
      <p>We transfer everything to you with full documentation and remain 24/7 available.</p>
     </div>
    </div>
    <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2.5rem; border-radius: 12px; margin-top: 3rem; text-align: center; border: 2px solid var(--primary-gold);">
     <h3 style="color: var(--deep-charcoal); font-size: 1.5rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">🎯 Total Timeline: 14-17 Working Days</h3>
     <p style="color: var(--text-dark); font-size: 1rem; line-height: 1.8;">From initial consultation to fully operational company with corporate bank account. We manage all complexity—you focus on business strategy.</p>
    </div>
   </section><!-- Contact Section -->
   <section id="contact">
    <div class="section-header">
     <h2>Get In <span class="gradient-text">Touch</span></h2>
     <p>We're available 24/7 to answer your questions</p>
    </div>
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem; margin-top: 2rem;">
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold); text-align: center;">
      <h3 style="color: var(--vibrant-orange); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">📞 Phone</h3><a href="tel:+919822182741" style="color: var(--text-dark); font-size: 1.1rem; font-weight: 600; margin-bottom: 0.5rem; display: block; text-decoration: none; transition: all 0.3s ease;">+91 9822182741</a>
      <p style="color: var(--text-light);">Available 24/7 for calls</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold); text-align: center;">
      <h3 style="color: #0F8C3D; font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">💬 WhatsApp</h3><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27d%20like%20to%20connect%20with%20your%20team%20for%20business%20setup.%20Available%20now%3F" target="_blank" style="color: var(--text-dark); font-size: 1.1rem; font-weight: 600; margin-bottom: 0.5rem; display: block; text-decoration: none; transition: all 0.3s ease;">+91 9822182741</a>
      <p style="color: var(--text-light);">Quick responses to messages</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold); text-align: center;">
      <h3 style="color: var(--deep-charcoal); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">✉️ Email</h3><a href="mailto:Info@bizzignition.com" style="color: var(--text-dark); font-size: 1.1rem; font-weight: 600; margin-bottom: 0.5rem; display: block; text-decoration: none; transition: all 0.3s ease;">Info@bizzignition.com</a>
      <p style="color: var(--text-light);">Response within 2 hours</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold); text-align: center;">
      <h3 style="color: var(--vibrant-orange); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">📍 Dubai Office</h3>
      <p style="color: var(--text-dark); font-size: 1rem; margin-bottom: 0.5rem;">Business Bay, Dubai</p>
      <p style="color: var(--text-light);">Monday - Friday: 9 AM - 6 PM</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold); text-align: center;">
      <h3 style="color: var(--deep-charcoal); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">🇮🇳 India Office</h3>
      <p style="color: var(--text-dark); font-size: 1rem; margin-bottom: 0.5rem;">Mumbai, India</p>
      <p style="color: var(--text-light);">IST: 10 AM - 7 PM</p>
     </div>
     <div style="background: linear-gradient(135deg, var(--soft-cream) 0%, rgba(212, 175, 55, 0.1) 100%); padding: 2rem; border-radius: 12px; border: 2px solid var(--primary-gold); text-align: center;">
      <h3 style="color: var(--vibrant-orange); font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.3px;">⏱️ Quick Response</h3>
      <p style="color: var(--text-dark); font-size: 1rem; margin-bottom: 0.5rem;">15 Minutes Average</p>
      <p style="color: var(--text-light);">Our team responds quickly to all inquiries</p>
     </div>
    </div>
    <div style="background: linear-gradient(135deg, var(--vibrant-orange) 0%, var(--warm-orange) 100%); padding: 2rem; border-radius: 12px; margin-top: 2rem; color: var(--soft-cream); text-align: center; border: 2px solid var(--primary-gold);">
     <h3 style="font-size: 1.5rem; font-weight: 700; margin-bottom: 1rem; letter-spacing: 0.5px;">🚀 Ready to Start?</h3>
     <p style="margin-bottom: 1.5rem; font-size: 1rem;">Don't wait. Get your quote now and let's turn your business idea into reality.</p><a href="https://wa.me/919822182741?text=Hey%20Entrepreneur%21%20I%27m%20ready%20to%20start.%20Let%27s%20discuss%20my%20business%20setup%20now%21" target="_blank" class="cta-button" style="display: inline-flex;">💬 WhatsApp Now</a>
    </div>
   </section><!-- Footer -->
   <footer>
    <div style="max-width: 1400px; margin: 0 auto;">
     <h2 style="letter-spacing: 0.5px;">🚀 BIZZIGNITION</h2>
     <p style="margin-bottom: 1.5rem;">Transforming business ideas into global realities. Expert guidance in setup, banking, funding, and compliance.</p>
     <div style="display: flex; justify-content: center; gap: 2rem; margin-top: 1.5rem; flex-wrap: wrap;"><a href="#home" onclick="smoothScroll(event, 'home')">Home</a> <a href="#about" onclick="smoothScroll(event, 'about')">About</a> <a href="#services" onclick="smoothScroll(event, 'services')">Services</a> <a href="#contact" onclick="smoothScroll(event, 'contact')">Contact</a>
     </div>
     <div style="margin-top: 2rem; padding-top: 2rem; border-top: 1px solid rgba(245, 241, 232, 0.2); text-align: center;">
      <p style="font-size: 0.9rem; opacity: 0.9;">© 2024 Bizzignition. All rights reserved. | Privacy Policy | Terms &amp; Conditions</p>
      <p style="font-size: 0.9rem; opacity: 0.9; margin-top: 0.5rem;">300+ Businesses Successfully Setup | 5 Years of Excellence | Serving 15+ Countries</p>
     </div>
    </div>
   </footer>
  </div>
  <script>
        function smoothScroll(event, targetId) {
            event.preventDefault();
            const target = document.getElementById(targetId);
            if (target) {
                const headerOffset = 80;
                const elementPosition = target.getBoundingClientRect().top;
                const offsetPosition = elementPosition + window.pageYOffset - headerOffset;
                
                window.scrollTo({
                    top: offsetPosition,
                    behavior: 'smooth'
                });
            }
        }

        function switchTab(event, tabName) {
            event.preventDefault();
            const tabs = document.querySelectorAll('.tab-content');
            tabs.forEach(tab => tab.classList.remove('active'));
            const buttons = document.querySelectorAll('.tab-button');
            buttons.forEach(btn => btn.classList.remove('active'));
            const selectedTab = document.getElementById(tabName);
            if (selectedTab) {
                selectedTab.classList.add('active');
            }
            event.target.classList.add('active');
        }
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9cd372f024a79a8d',t:'MTc3MDk3NjUxNS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
