<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>カルキ スシル ポートフォリオ</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=Noto+Sans+JP:wght@300;400;500;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #0047FF;
            --secondary: #FF3366;
            --accent: #00FFB8;
            --dark: #0A0E27;
            --light: #F8F9FA;
            --gray: #6B7280;
            --gradient: linear-gradient(135deg, #0047FF 0%, #00FFB8 100%);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Noto Sans JP', sans-serif;
            background: var(--dark);
            color: var(--light);
            line-height: 1.8;
            overflow-x: hidden;
        }

        /* アニメーション背景 */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            opacity: 0.15;
        }

        .bg-animation span {
            position: absolute;
            display: block;
            width: 20px;
            height: 20px;
            background: var(--accent);
            border-radius: 50%;
            animation: float 15s infinite;
        }

        .bg-animation span:nth-child(1) { left: 10%; animation-delay: 0s; }
        .bg-animation span:nth-child(2) { left: 30%; animation-delay: 2s; }
        .bg-animation span:nth-child(3) { left: 50%; animation-delay: 4s; }
        .bg-animation span:nth-child(4) { left: 70%; animation-delay: 6s; }
        .bg-animation span:nth-child(5) { left: 90%; animation-delay: 8s; }

        @keyframes float {
            0%, 100% { transform: translateY(100vh) scale(0); opacity: 0; }
            10%, 90% { opacity: 1; }
            50% { transform: translateY(-100vh) scale(1); }
        }

        /* ナビゲーション */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 2rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(10, 14, 39, 0.9);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(0, 255, 184, 0.1);
            animation: slideDown 0.8s ease-out;
        }

        @keyframes slideDown {
            from { transform: translateY(-100%); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .logo {
            font-family: 'Syne', sans-serif;
            font-size: 1.5rem;
            font-weight: 800;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: var(--light);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent);
            transition: width 0.3s ease;
        }

        nav a:hover::after {
            width: 100%;
        }

        /* ヒーローセクション */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 0 5%;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            max-width: 900px;
            animation: fadeInUp 1s ease-out 0.3s both;
        }

        @keyframes fadeInUp {
            from { transform: translateY(50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .hero-tag {
            display: inline-block;
            padding: 0.5rem 1.5rem;
            background: rgba(0, 71, 255, 0.1);
            border: 1px solid var(--primary);
            border-radius: 50px;
            color: var(--accent);
            font-size: 0.85rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease-out 0.5s both;
            font-weight: 500;
        }

        h1 {
            font-family: 'Noto Sans JP', sans-serif;
            font-size: clamp(3rem, 8vw, 5.5rem);
            font-weight: 900;
            line-height: 1.2;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, #ffffff 0%, var(--accent) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-subtitle {
            font-size: clamp(1.3rem, 3vw, 2rem);
            color: var(--gray);
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease-out 0.7s both;
            font-weight: 500;
        }

        .hero-description {
            font-size: 1.1rem;
            line-height: 2;
            color: var(--gray);
            margin-bottom: 3rem;
            max-width: 700px;
            animation: fadeInUp 1s ease-out 0.9s both;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            animation: fadeInUp 1s ease-out 1.1s both;
        }

        .btn {
            padding: 1rem 2.5rem;
            font-family: 'Noto Sans JP', sans-serif;
            font-size: 1rem;
            font-weight: 500;
            text-decoration: none;
            border-radius: 8px;
            transition: all 0.3s ease;
            display: inline-block;
            cursor: pointer;
            border: none;
        }

        .btn-primary {
            background: var(--gradient);
            color: var(--dark);
            font-weight: 700;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(0, 255, 184, 0.3);
        }

        .btn-secondary {
            background: transparent;
            color: var(--light);
            border: 2px solid var(--primary);
        }

        .btn-secondary:hover {
            background: var(--primary);
            transform: translateY(-3px);
        }

        /* セクションスタイル */
        section {
            padding: 8rem 5%;
            position: relative;
        }

        .section-tag {
            display: inline-block;
            font-size: 0.9rem;
            color: var(--accent);
            font-weight: 700;
            margin-bottom: 1rem;
            text-transform: uppercase;
            letter-spacing: 3px;
        }

        .section-title {
            font-family: 'Noto Sans JP', sans-serif;
            font-size: clamp(2.5rem, 5vw, 4rem);
            font-weight: 900;
            margin-bottom: 4rem;
            color: var(--light);
        }

        /* 強み・ハイライト */
        .highlights-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .highlight-card {
            background: linear-gradient(135deg, rgba(0, 71, 255, 0.1) 0%, rgba(0, 255, 184, 0.05) 100%);
            border: 2px solid rgba(0, 255, 184, 0.2);
            border-radius: 16px;
            padding: 3rem 2rem;
            text-align: center;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .highlight-card::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(0, 255, 184, 0.1) 0%, transparent 70%);
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .highlight-card:hover::before {
            opacity: 1;
        }

        .highlight-card:hover {
            border-color: var(--accent);
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 71, 255, 0.2);
        }

        .highlight-number {
            font-family: 'Syne', sans-serif;
            font-size: 4rem;
            font-weight: 900;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 1rem;
            line-height: 1;
        }

        .highlight-label {
            color: var(--light);
            font-size: 1rem;
            font-weight: 500;
            line-height: 1.6;
        }

        /* 自己紹介セクション */
        .about-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .about-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 16px;
            padding: 2.5rem;
            transition: all 0.3s ease;
        }

        .about-card:hover {
            transform: translateY(-10px);
            border-color: var(--accent);
            box-shadow: 0 20px 40px rgba(0, 255, 184, 0.1);
        }

        .about-card h3 {
            font-family: 'Noto Sans JP', sans-serif;
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            color: var(--accent);
            font-weight: 700;
        }

        .about-card p {
            line-height: 2;
            color: var(--gray);
        }

        /* スキルセクション */
        .skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .skill-category {
            background: rgba(0, 71, 255, 0.05);
            border: 1px solid rgba(0, 71, 255, 0.2);
            border-radius: 12px;
            padding: 2.5rem;
            transition: all 0.3s ease;
        }

        .skill-category:hover {
            border-color: var(--primary);
            transform: translateY(-5px);
        }

        .skill-category h3 {
            font-family: 'Noto Sans JP', sans-serif;
            color: var(--accent);
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
            font-weight: 700;
        }

        .skill-list {
            list-style: none;
        }

        .skill-list li {
            padding: 0.5rem 0;
            color: var(--gray);
            font-size: 1rem;
        }

        .skill-list li::before {
            content: '▹';
            color: var(--accent);
            margin-right: 0.5rem;
            font-weight: bold;
        }

        /* 教育タイムライン */
        .timeline {
            position: relative;
            padding-left: 3rem;
            margin-top: 3rem;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            height: 100%;
            width: 2px;
            background: var(--gradient);
        }

        .timeline-item {
            position: relative;
            margin-bottom: 3rem;
            padding-left: 2rem;
        }

        .timeline-item::before {
            content: '';
            position: absolute;
            left: -3.5rem;
            top: 0;
            width: 15px;
            height: 15px;
            background: var(--accent);
            border-radius: 50%;
            border: 3px solid var(--dark);
        }

        .timeline-date {
            color: var(--accent);
            font-size: 0.95rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }

        .timeline-title {
            font-family: 'Noto Sans JP', sans-serif;
            font-size: 1.4rem;
            color: var(--light);
            margin-bottom: 0.8rem;
            font-weight: 700;
        }

        .timeline-description {
            color: var(--gray);
            line-height: 2;
        }

        /* プロジェクトセクション */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .project-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 16px;
            padding: 2.5rem;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .project-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: var(--gradient);
            transform: scaleX(0);
            transform-origin: left;
            transition: transform 0.3s ease;
        }

        .project-card:hover::before {
            transform: scaleX(1);
        }

        .project-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
            box-shadow: 0 20px 50px rgba(0, 71, 255, 0.2);
        }

        .project-number {
            font-family: 'Syne', sans-serif;
            font-size: 3rem;
            font-weight: 800;
            color: rgba(0, 255, 184, 0.1);
            margin-bottom: 1rem;
        }

        .project-card h3 {
            font-family: 'Noto Sans JP', sans-serif;
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            color: var(--light);
            font-weight: 700;
        }

        .project-description {
            color: var(--gray);
            line-height: 2;
            margin-bottom: 1.5rem;
        }

        .project-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
        }

        .tag {
            padding: 0.4rem 1rem;
            background: rgba(0, 71, 255, 0.1);
            border: 1px solid var(--primary);
            border-radius: 20px;
            font-size: 0.85rem;
            color: var(--accent);
            font-weight: 500;
        }

        /* 資格セクション */
        .certifications {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .cert-card {
            background: rgba(0, 71, 255, 0.05);
            border: 1px solid rgba(0, 71, 255, 0.2);
            border-radius: 12px;
            padding: 2rem;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .cert-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 100px;
            height: 100px;
            background: var(--gradient);
            opacity: 0.05;
            border-radius: 50%;
            transform: translate(30%, -30%);
        }

        .cert-card:hover {
            border-color: var(--accent);
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 71, 255, 0.15);
        }

        .cert-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .cert-card h3 {
            font-size: 1.3rem;
            color: var(--light);
            margin-bottom: 0.5rem;
            font-weight: 700;
        }

        .cert-date {
            color: var(--accent);
            font-size: 0.9rem;
            font-weight: 500;
        }

        /* コンタクトセクション */
        .contact-content {
            max-width: 700px;
            margin: 0 auto;
            text-align: center;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .contact-item {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 1rem;
            transition: all 0.3s ease;
        }

        .contact-item:hover {
            border-color: var(--accent);
            transform: translateX(10px);
        }

        .contact-item a {
            color: var(--light);
            text-decoration: none;
            font-size: 1.1rem;
        }

        /* フッター */
        footer {
            text-align: center;
            padding: 3rem 5%;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: var(--gray);
        }

        /* スクロールアニメーション */
        .reveal {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease-out;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* レスポンシブ */
        @media (max-width: 768px) {
            nav ul {
                display: none;
            }

            section {
                padding: 5rem 5%;
            }

            .timeline {
                padding-left: 2rem;
            }

            .projects-grid,
            .about-grid,
            .skills-container,
            .certifications,
            .highlights-grid {
                grid-template-columns: 1fr;
            }

            h1 {
                font-size: 2.5rem;
            }

            .hero-subtitle {
                font-size: 1.2rem;
            }

            .highlight-number {
                font-size: 3rem;
            }
        }
    </style>
</head>
<body>
    <div class="bg-animation">
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
    </div>

    <nav>
        <div class="logo">SK</div>
        <ul>
            <li><a href="#highlights">強み</a></li>
            <li><a href="#about">自己紹介</a></li>
            <li><a href="#skills">スキル</a></li>
            <li><a href="#education">学歴</a></li>
            <li><a href="#certifications">資格</a></li>
            <li><a href="#projects">実績</a></li>
            <li><a href="#contact">連絡先</a></li>
        </ul>
    </nav>

    <section class="hero">
        <div class="hero-content">
            <div class="hero-tag">データサイエンス学生 • 大阪在住 • 4ヶ国語話者 • 満24歳</div>
            <h1>カルキ スシル</h1>
            <div class="hero-subtitle">データサイエンティスト志望</div>
            <p class="hero-description">
                ヒンディー語、英語、日本語、ネパール語の4ヶ国語を操るグローバル人材として、データサイエンス、デジタルマーケティング、問題解決に情熱を持っています。多様な価値観を尊重し、「相手の立場に立って考える」柔軟な視点で、ITの専門知識とコミュニケーション能力を武器に、即戦力として貢献します。
            </p>
            <div class="cta-buttons">
                <a href="#contact" class="btn btn-primary">お問い合わせ</a>
                <a href="#projects" class="btn btn-secondary">実績を見る</a>
            </div>
        </div>
    </section>

    <section id="highlights">
        <span class="section-tag">Highlights</span>
        <h2 class="section-title">私の強み</h2>
        <div class="highlights-grid reveal">
            <div class="highlight-card">
                <div class="highlight-number">4</div>
                <div class="highlight-label">ヶ国語話者<br>ヒンディー語・英語<br>日本語・ネパール語</div>
            </div>
            <div class="highlight-card">
                <div class="highlight-number">N2</div>
                <div class="highlight-label">日本語能力試験<br>合格済み<br>(2023年12月)</div>
            </div>
            <div class="highlight-card">
                <div class="highlight-number">18K+</div>
                <div class="highlight-label">ソーシャルメディア<br>総フォロワー数<br>(Facebook + TikTok)</div>
            </div>
            <div class="highlight-card">
                <div class="highlight-number">3+</div>
                <div class="highlight-label">年間の日本での<br>学習・成長経験<br>(2022年〜現在)</div>
            </div>
        </div>
    </section>

    <section id="about">
        <span class="section-tag">About Me</span>
        <h2 class="section-title">自己紹介</h2>
        <div class="about-grid reveal">
            <div class="about-card">
                <h3>🌏 グローバル人材</h3>
                <p>ネパール出身で、自分の人生を変えるために日本に留学する大胆な決断をしました。言語の壁、異なる習慣、初めての一人暮らしなど、様々な困難を乗り越えてきました。この3年間の経験が、精神的な強さと自律性を養い、今の私を形成しています。</p>
            </div>
            <div class="about-card">
                <h3>💬 多言語コミュニケーター</h3>
                <p>ヒンディー語、英語、日本語、ネパール語の4ヶ国語を話すことができます。この語学力を活かして多くの外国籍の友人と深く交流し、多様な価値観を尊重する柔軟な視点を養いました。異なる背景を持つ人々との日常的な対話を通じて、信頼を築くコミュニケーション能力を磨いています。</p>
            </div>
            <div class="about-card">
                <h3>💡 デジタルマーケター</h3>
                <p>高校時代、Facebookで1万人、TikTokで8千人のフォロワーを持つソーシャルメディアを運営していました。この経験がデジタルマーケティングの楽しさを知り、ITへの関心を深めるきっかけとなりました。コンテンツ作成とエンゲージメント戦略の実践経験があります。</p>
            </div>
            <div class="about-card">
                <h3>🎯 問題解決志向</h3>
                <p>PBLコースで岸和田市の観光客減少問題に取り組みました。現地を訪れて原因を徹底的に調査し、新しいアイデアを考え、市のリーダーに直接プレゼンテーションを実施。学んだことを実践に応用する力を養い、実社会での問題解決経験を積むことができました。</p>
            </div>
        </div>
    </section>

    <section id="skills">
        <span class="section-tag">Capabilities</span>
        <h2 class="section-title">スキル・技術</h2>
        <div class="skills-container reveal">
            <div class="skill-category">
                <h3>プログラミング言語</h3>
                <ul class="skill-list">
                    <li>Python</li>
                    <li>Java</li>
                    <li>R</li>
                    <li>HTML</li>
                    <li>CSS</li>
                </ul>
            </div>
            <div class="skill-category">
                <h3>ツール・技術</h3>
                <ul class="skill-list">
                    <li>Anaconda</li>
                    <li>Excel</li>
                    <li>データ分析</li>
                    <li>統計解析</li>
                </ul>
            </div>
            <div class="skill-category">
                <h3>言語能力</h3>
                <ul class="skill-list">
                    <li>日本語（JLPT N2）</li>
                    <li>英語（流暢）</li>
                    <li>ヒンディー語（流暢）</li>
                    <li>ネパール語（母国語）</li>
                </ul>
            </div>
            <div class="skill-category">
                <h3>ソフトスキル</h3>
                <ul class="skill-list">
                    <li>多文化コミュニケーション</li>
                    <li>問題解決能力</li>
                    <li>柔軟な適応力</li>
                    <li>日本のビジネスマナー</li>
                    <li>プレゼンテーション力</li>
                </ul>
            </div>
        </div>
    </section>

    <section id="education">
        <span class="section-tag">Academic Path</span>
        <h2 class="section-title">学歴</h2>
        <div class="timeline reveal">
            <div class="timeline-item">
                <div class="timeline-date">2024年4月 - 2026年3月（卒業見込）</div>
                <div class="timeline-title">エール学園ICT校 データサイエンス学科</div>
                <div class="timeline-description">データサイエンスコース - Python、Java、R、Excel、HTML、CSS、Anacondaを使った実践的なデータ分析を学んでいます。PBLコースでは実社会の問題解決に取り組み、プレゼンテーション能力も磨きました。</div>
            </div>
            <div class="timeline-item">
                <div class="timeline-date">2022年4月 - 2024年3月</div>
                <div class="timeline-title">J国際学院</div>
                <div class="timeline-description">日本語学習 - 日本での高等教育に備えて、集中的な日本語トレーニングを修了。多くの外国籍の友人と交流し、異文化理解とコミュニケーション能力を向上させました。</div>
            </div>
            <div class="timeline-item">
                <div class="timeline-date">2019年3月卒業</div>
                <div class="timeline-title">ネパール GOLDENGATE INTERNATIONAL COLLEGE</div>
                <div class="timeline-description">高等学校 - ネパールで中等教育を修了。在学中からソーシャルメディアでの活動を通じて、デジタルマーケティングへの関心を深めました。</div>
            </div>
        </div>
    </section>

    <section id="certifications">
        <span class="section-tag">Qualifications</span>
        <h2 class="section-title">免許・資格</h2>
        <div class="certifications reveal">
            <div class="cert-card">
                <div class="cert-icon">🏆</div>
                <h3>日本語能力試験 N2</h3>
                <p class="cert-date">2023年12月 合格</p>
            </div>
            <div class="cert-card">
                <div class="cert-icon">🏨</div>
                <h3>宿泊分野特定技能1号評価試験</h3>
                <p class="cert-date">2025年11月 合格</p>
            </div>
        </div>
    </section>

    <section id="projects">
        <span class="section-tag">Experience</span>
        <h2 class="section-title">実績・プロジェクト</h2>
        <div class="projects-grid reveal">
            <div class="project-card">
                <div class="project-number">01</div>
                <h3>岸和田市観光分析プロジェクト</h3>
                <p class="project-description">
                    PBLコースで岸和田市の観光客が少ない問題について、現地を訪れて原因を徹底的に調査しました。問題解決のために新しいアイデアを複数考案し、岸和田市のリーダーの方々に直接プレゼンテーションを実施。この経験を通して、問題解決能力と学んだことを実践に応用する力を養うことができました。
                </p>
                <div class="project-tags">
                    <span class="tag">フィールドリサーチ</span>
                    <span class="tag">データ分析</span>
                    <span class="tag">プレゼンテーション</span>
                    <span class="tag">問題解決</span>
                </div>
            </div>
            <div class="project-card">
                <div class="project-number">02</div>
                <h3>ソーシャルメディア成長戦略</h3>
                <p class="project-description">
                    高校時代、FacebookとTikTokで合計18,000人以上のフォロワーを持つコミュニティを構築しました。コンテンツ作成、オーディエンスエンゲージメント、成長戦略を独自に管理し、デジタルマーケティングの実践経験を積みました。この経験がITへの興味を深めるきっかけとなりました。
                </p>
                <div class="project-tags">
                    <span class="tag">デジタルマーケティング</span>
                    <span class="tag">コンテンツ作成</span>
                    <span class="tag">SNS運用</span>
                    <span class="tag">エンゲージメント戦略</span>
                </div>
            </div>
            <div class="project-card">
                <div class="project-number">03</div>
                <h3>データサイエンス実践プロジェクト</h3>
                <p class="project-description">
                    授業でPython、Java、R、Excel、HTML、CSS、Anacondaを学び、その基礎を使って業務に応用できる実践的なスキルを開発しました。データ分析と可視化の手法を習得し、実世界のデータサイエンス問題に取り組む準備を整えています。
                </p>
                <div class="project-tags">
                    <span class="tag">Python</span>
                    <span class="tag">Java</span>
                    <span class="tag">R</span>
                    <span class="tag">データ分析</span>
                    <span class="tag">可視化</span>
                    <span class="tag">Anaconda</span>
                </div>
            </div>
        </div>
    </section>

    <section id="contact">
        <span class="section-tag">Let's Connect</span>
        <h2 class="section-title">お問い合わせ</h2>
        <div class="contact-content reveal">
            <p style="color: var(--gray); font-size: 1.1rem; margin-bottom: 2rem; line-height: 2;">
                現在、データサイエンティストとしての機会を探しています。<br>
                この経験で培った精神的な強さと自律性を活かし、新しいデータフレームワークや複雑な分析手法にも迅速に適応し、貴社の事業成功に貢献したいと考えております。<br><br>
                質問がある方、または単にご挨拶したい方は、お気軽にご連絡ください！
            </p>
            <div class="contact-info">
                <div class="contact-item">
                    <span>📧</span>
                    <a href="mailto:sushilkarki367@gmail.com">sushilkarki367@gmail.com</a>
                </div>
                <div class="contact-item">
                    <span>📱</span>
                    <a href="tel:+819063882824">090-6388-2824</a>
                </div>
                <div class="contact-item">
                    <span>📍</span>
                    <span>大阪府大阪市西成区千本北2丁目32-34</span>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <p>© 2026 カルキ スシル</p>
    </footer>

    <script>
        // スムーススクロール
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });

        // スクロールアニメーション
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -100px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.reveal').forEach(el => {
            observer.observe(el);
        });
        

        // アクティブなナビリンク
        window.addEventListener('scroll', () => {
            let current = '';
            const sections = document.querySelectorAll('section');
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                if (scrollY >= (sectionTop - 200)) {
                    current = section.getAttribute('id');
                }
            });

            document.querySelectorAll('nav a').forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href').slice(1) === current) {
                    link.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
