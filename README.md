<!DOCTYPE html>

<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kessin Kelda — Análises Astrológicas Integradas</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600;700&family=Crimson+Pro:wght@200;300;400;600&family=Playfair+Display:wght@400;600;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --midnight: #0a0e27;
            --deep-navy: #1a1f3a;
            --cosmic-blue: #2d3561;
            --accent-gold: #d4af37;
            --soft-gold: #f4e4c1;
            --silver: #c0c5ce;
            --off-white: #f8f6f1;
            --pure-white: #ffffff;
        }

```
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: 'Crimson Pro', serif;
        background: var(--midnight);
        color: var(--off-white);
        line-height: 1.7;
        overflow-x: hidden;
    }

    /* Cosmic Background Effect */
    body::before {
        content: '';
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: 
            radial-gradient(circle at 20% 30%, rgba(45, 53, 97, 0.4) 0%, transparent 50%),
            radial-gradient(circle at 80% 70%, rgba(212, 175, 55, 0.08) 0%, transparent 50%),
            radial-gradient(circle at 50% 50%, rgba(26, 31, 58, 0.6) 0%, transparent 100%);
        pointer-events: none;
        z-index: 0;
    }

    /* Animated stars */
    .stars {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        z-index: 1;
    }

    .star {
        position: absolute;
        width: 2px;
        height: 2px;
        background: var(--soft-gold);
        border-radius: 50%;
        opacity: 0;
        animation: twinkle 4s ease-in-out infinite;
    }

    @keyframes twinkle {
        0%, 100% { opacity: 0; }
        50% { opacity: 0.8; }
    }

    /* Content wrapper */
    .content {
        position: relative;
        z-index: 2;
    }

    /* Header */
    header {
        padding: 3rem 2rem;
        text-align: center;
        opacity: 0;
        animation: fadeInDown 1.2s ease-out 0.3s forwards;
    }

    @keyframes fadeInDown {
        from {
            opacity: 0;
            transform: translateY(-30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .monogram {
        font-family: 'Playfair Display', serif;
        font-size: 3.5rem;
        font-weight: 900;
        letter-spacing: 0.1em;
        color: var(--accent-gold);
        margin-bottom: 0.5rem;
        text-shadow: 0 0 30px rgba(212, 175, 55, 0.3);
    }

    .tagline {
        font-family: 'Cormorant Garamond', serif;
        font-size: 1.1rem;
        letter-spacing: 0.2em;
        text-transform: uppercase;
        color: var(--silver);
        font-weight: 300;
    }

    /* Hero Section */
    .hero {
        max-width: 900px;
        margin: 4rem auto;
        padding: 0 2rem;
        text-align: center;
        opacity: 0;
        animation: fadeIn 1.5s ease-out 0.6s forwards;
    }

    @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
    }

    .hero h1 {
        font-family: 'Playfair Display', serif;
        font-size: clamp(2.2rem, 5vw, 3.8rem);
        line-height: 1.3;
        margin-bottom: 2rem;
        font-weight: 600;
        color: var(--off-white);
    }

    .hero h1 .highlight {
        color: var(--accent-gold);
        font-style: italic;
        font-weight: 700;
    }

    .hero-description {
        font-size: 1.25rem;
        line-height: 1.8;
        color: var(--silver);
        margin-bottom: 3rem;
        font-weight: 300;
    }

    /* Services Grid */
    .services {
        max-width: 1200px;
        margin: 6rem auto;
        padding: 0 2rem;
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
        gap: 2.5rem;
    }

    .service-card {
        background: linear-gradient(135deg, rgba(26, 31, 58, 0.6) 0%, rgba(45, 53, 97, 0.4) 100%);
        border: 1px solid rgba(212, 175, 55, 0.2);
        padding: 3rem 2.5rem;
        border-radius: 0;
        position: relative;
        overflow: hidden;
        transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        opacity: 0;
        animation: slideUp 0.8s ease-out forwards;
    }

    .service-card:nth-child(1) { animation-delay: 0.8s; }
    .service-card:nth-child(2) { animation-delay: 1s; }
    .service-card:nth-child(3) { animation-delay: 1.2s; }

    @keyframes slideUp {
        from {
            opacity: 0;
            transform: translateY(40px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .service-card::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 2px;
        background: linear-gradient(90deg, transparent, var(--accent-gold), transparent);
        transform: scaleX(0);
        transition: transform 0.6s ease;
    }

    .service-card:hover::before {
        transform: scaleX(1);
    }

    .service-card:hover {
        transform: translateY(-8px);
        border-color: rgba(212, 175, 55, 0.4);
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
    }

    .service-icon {
        font-size: 2.5rem;
        margin-bottom: 1.5rem;
        display: block;
    }

    .service-title {
        font-family: 'Playfair Display', serif;
        font-size: 1.6rem;
        margin-bottom: 1rem;
        color: var(--accent-gold);
        font-weight: 600;
    }

    .service-subtitle {
        font-size: 0.95rem;
        color: var(--silver);
        margin-bottom: 1.5rem;
        text-transform: uppercase;
        letter-spacing: 0.15em;
        font-weight: 300;
    }

    .service-description {
        font-size: 1.05rem;
        line-height: 1.8;
        color: var(--off-white);
        margin-bottom: 2rem;
        font-weight: 300;
    }

    .service-features {
        list-style: none;
        margin-bottom: 2rem;
    }

    .service-features li {
        padding: 0.6rem 0;
        border-bottom: 1px solid rgba(192, 197, 206, 0.1);
        color: var(--silver);
        font-size: 0.95rem;
    }

    .service-features li:last-child {
        border-bottom: none;
    }

    .service-price {
        font-family: 'Playfair Display', serif;
        font-size: 1.8rem;
        color: var(--accent-gold);
        font-weight: 600;
        margin-bottom: 1.5rem;
    }

    .service-price .period {
        font-size: 0.9rem;
        color: var(--silver);
        font-weight: 300;
    }

    /* Differentials Section */
    .differentials {
        max-width: 1000px;
        margin: 8rem auto 6rem;
        padding: 0 2rem;
        text-align: center;
    }

    .section-title {
        font-family: 'Playfair Display', serif;
        font-size: 2.8rem;
        margin-bottom: 3rem;
        color: var(--accent-gold);
        font-weight: 600;
        position: relative;
        display: inline-block;
    }

    .section-title::after {
        content: '';
        position: absolute;
        bottom: -15px;
        left: 50%;
        transform: translateX(-50%);
        width: 80px;
        height: 2px;
        background: var(--accent-gold);
    }

    .differential-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 3rem;
        margin-top: 4rem;
    }

    .differential-item {
        text-align: center;
        opacity: 0;
        animation: fadeIn 0.8s ease-out forwards;
    }

    .differential-item:nth-child(1) { animation-delay: 1.4s; }
    .differential-item:nth-child(2) { animation-delay: 1.6s; }
    .differential-item:nth-child(3) { animation-delay: 1.8s; }
    .differential-item:nth-child(4) { animation-delay: 2s; }

    .differential-icon {
        font-size: 3rem;
        margin-bottom: 1.5rem;
        display: block;
    }

    .differential-title {
        font-family: 'Playfair Display', serif;
        font-size: 1.3rem;
        margin-bottom: 1rem;
        color: var(--accent-gold);
        font-weight: 600;
    }

    .differential-text {
        font-size: 1rem;
        line-height: 1.7;
        color: var(--silver);
        font-weight: 300;
    }

    /* CTA Section */
    .cta-section {
        max-width: 800px;
        margin: 6rem auto;
        padding: 4rem 2rem;
        text-align: center;
        background: linear-gradient(135deg, rgba(212, 175, 55, 0.1) 0%, rgba(45, 53, 97, 0.2) 100%);
        border-top: 1px solid rgba(212, 175, 55, 0.3);
        border-bottom: 1px solid rgba(212, 175, 55, 0.3);
    }

    .cta-title {
        font-family: 'Playfair Display', serif;
        font-size: 2.5rem;
        margin-bottom: 1.5rem;
        color: var(--off-white);
        font-weight: 600;
    }

    .cta-text {
        font-size: 1.2rem;
        margin-bottom: 3rem;
        color: var(--silver);
        font-weight: 300;
    }

    .cta-button {
        display: inline-block;
        padding: 1.2rem 3rem;
        background: var(--accent-gold);
        color: var(--midnight);
        font-family: 'Cormorant Garamond', serif;
        font-size: 1.1rem;
        font-weight: 600;
        letter-spacing: 0.1em;
        text-transform: uppercase;
        text-decoration: none;
        border: none;
        cursor: pointer;
        position: relative;
        overflow: hidden;
        transition: all 0.4s ease;
    }

    .cta-button::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 100%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
        transition: left 0.6s ease;
    }

    .cta-button:hover::before {
        left: 100%;
    }

    .cta-button:hover {
        transform: translateY(-3px);
        box-shadow: 0 10px 30px rgba(212, 175, 55, 0.4);
    }

    /* Footer */
    footer {
        text-align: center;
        padding: 3rem 2rem;
        border-top: 1px solid rgba(192, 197, 206, 0.1);
        margin-top: 6rem;
    }

    .footer-signature {
        font-family: 'Cormorant Garamond', serif;
        font-size: 1rem;
        color: var(--silver);
        font-weight: 300;
        letter-spacing: 0.1em;
    }

    .footer-signature .name {
        color: var(--accent-gold);
        font-weight: 600;
    }

    /* Responsive */
    @media (max-width: 768px) {
        .monogram {
            font-size: 2.5rem;
        }

        .tagline {
            font-size: 0.9rem;
        }

        .hero h1 {
            font-size: 2rem;
        }

        .hero-description {
            font-size: 1.1rem;
        }

        .services {
            grid-template-columns: 1fr;
            gap: 2rem;
            margin: 4rem auto;
        }

        .section-title {
            font-size: 2rem;
        }

        .differential-grid {
            grid-template-columns: 1fr;
            gap: 2.5rem;
        }

        .cta-title {
            font-size: 1.8rem;
        }
    }

    /* Scroll reveal */
    .reveal {
        opacity: 0;
        transform: translateY(30px);
        transition: all 0.8s ease-out;
    }

    .reveal.active {
        opacity: 1;
        transform: translateY(0);
    }
</style>
```

</head>
<body>
    <!-- Animated Stars Background -->
    <div class="stars" id="stars"></div>

```
<div class="content">
    <!-- Header -->
    <header>
        <div class="monogram">KK</div>
        <div class="tagline">Consultoria Astrológica Estratégica</div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Análises Astrológicas <span class="highlight">Integradas</span> para Decisões que Transformam Trajetórias</h1>
        <p class="hero-description">
            Mapa natal, I Ching, numerologia e cabala sintetizados em análises profundas que traduzem 
            configurações celestes em estratégias práticas para profissionais em transição, empreendedores 
            e pessoas atravessando momentos críticos de escolha.
        </p>
    </section>

    <!-- Services Section -->
    <section class="services">
        <!-- Service 1 -->
        <article class="service-card">
            <span class="service-icon">◈</span>
            <h3 class="service-title">Análise Estratégica de Transição</h3>
            <p class="service-subtitle">Consultoria Focal</p>
            <p class="service-description">
                Análise aprofundada de 15 a 20 páginas focada em momento específico de decisão. 
                Retorno de Saturno, mudança de carreira, compatibilidade de parceria ou navegação de crise.
            </p>
            <ul class="service-features">
                <li>Trânsitos atuais e futuros (12-18 meses)</li>
                <li>Hexagrama do I Ching para o momento</li>
                <li>Cronograma de datas críticas</li>
                <li>Recomendações práticas específicas</li>
                <li>Entrega em 7-10 dias úteis</li>
            </ul>
            <div class="service-price">
                R$ 800 - 1.200
            </div>
        </article>

        <!-- Service 2 -->
        <article class="service-card">
            <span class="service-icon">✦</span>
            <h3 class="service-title">Análise Integral de Mapa Natal</h3>
            <p class="service-subtitle">Consultoria Completa</p>
            <p class="service-description">
                Análise completa de 30 a 40 páginas integrando todos os sistemas simbólicos. 
                Missão de vida, desafios estruturais, talentos ocultos e orientação para os próximos 5 anos.
            </p>
            <ul class="service-features">
                <li>Mapa natal completo + aspectos profundos</li>
                <li>Numerologia pitagórica e cabala integradas</li>
                <li>Hexagrama pessoal e padrões de transformação</li>
                <li>Trânsitos críticos com datas específicas</li>
                <li>Entrega em 14-21 dias úteis</li>
            </ul>
            <div class="service-price">
                R$ 2.500 - 4.000
            </div>
        </article>

        <!-- Service 3 -->
        <article class="service-card">
            <span class="service-icon">✧</span>
            <h3 class="service-title">Consultoria de Acompanhamento</h3>
            <p class="service-subtitle">Orientação Contínua</p>
            <p class="service-description">
                Sessões mensais de 90 minutos + análises trimestrais escritas. 
                Acompanhamento longitudinal através de ciclos completos de transformação.
            </p>
            <ul class="service-features">
                <li>Análise integral completa (fundação)</li>
                <li>Sessões mensais por videochamada</li>
                <li>Relatórios trimestrais de trânsitos</li>
                <li>Orientação em tempo real sobre decisões</li>
                <li>Compromisso de 6 ou 12 meses</li>
            </ul>
            <div class="service-price">
                R$ 1.200 - 1.800 <span class="period">/ mês</span>
            </div>
        </article>
    </section>

    <!-- Differentials Section -->
    <section class="differentials">
        <h2 class="section-title">Diferencial Estrutural</h2>
        
        <div class="differential-grid">
            <div class="differential-item">
                <span class="differential-icon">⬡</span>
                <h4 class="differential-title">Integração Real</h4>
                <p class="differential-text">
                    Astrologia, I Ching, numerologia e cabala sintetizados em narrativa coerente, 
                    não justaposta. Sistemas dialogam entre si revelando padrões ocultos.
                </p>
            </div>

            <div class="differential-item">
                <span class="differential-icon">⬢</span>
                <h4 class="differential-title">Profundidade Analítica</h4>
                <p class="differential-text">
                    Além de descrições de personalidade: identificação de tensões estruturais, 
                    ciclos de desenvolvimento e padrões causais que organizam experiência.
                </p>
            </div>

            <div class="differential-item">
                <span class="differential-icon">⬣</span>
                <h4 class="differential-title">Aplicação Estratégica</h4>
                <p class="differential-text">
                    Foco em decisões práticas e planejamento de longo prazo. Datas específicas, 
                    cronogramas e orientações aplicáveis a situações reais.
                </p>
            </div>

            <div class="differential-item">
                <span class="differential-icon">⬠</span>
                <h4 class="differential-title">Rigor Metodológico</h4>
                <p class="differential-text">
                    Linguagem que equilibra precisão conceitual e clareza acessível. 
                    Análise estruturada que evita generalidades e misticismo vago.
                </p>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
        <h2 class="cta-title">Você Está em Momento de Transição?</h2>
        <p class="cta-text">
            Se você atravessa retorno planetário significativo, mudança de carreira, 
            decisão sobre parceria ou processo de transformação profunda, análises estão disponíveis.
        </p>
        <a href="https://forms.google.com" class="cta-button" target="_blank">
            Solicitar Análise
        </a>
    </section>

    <!-- Footer -->
    <footer>
        <p class="footer-signature">
            <span class="name">Kessin Kelda Halls Buck</span> — Análises Astrológicas Integradas
        </p>
    </footer>
</div>

<script>
    // Generate random stars
    function createStars() {
        const starsContainer = document.getElementById('stars');
        const numberOfStars = 100;

        for (let i = 0; i < numberOfStars; i++) {
            const star = document.createElement('div');
            star.className = 'star';
            star.style.left = Math.random() * 100 + '%';
            star.style.top = Math.random() * 100 + '%';
            star.style.animationDelay = Math.random() * 4 + 's';
            star.style.animationDuration = (Math.random() * 3 + 2) + 's';
            starsContainer.appendChild(star);
        }
    }

    // Scroll reveal effect
    function revealOnScroll() {
        const reveals = document.querySelectorAll('.reveal');
        
        reveals.forEach(element => {
            const windowHeight = window.innerHeight;
            const elementTop = element.getBoundingClientRect().top;
            const elementVisible = 150;
            
            if (elementTop < windowHeight - elementVisible) {
                element.classList.add('active');
            }
        });
    }

    // Initialize
    window.addEventListener('DOMContentLoaded', () => {
        createStars();
        revealOnScroll();
    });

    window.addEventListener('scroll', revealOnScroll);

    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function (e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                target.scrollIntoView({
                    behavior: 'smooth',
                    block: 'start'
                });
            }
        });
    });
</script>
```

</body>
</html>
