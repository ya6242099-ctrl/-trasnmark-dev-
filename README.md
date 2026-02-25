# -trasnmark-dev-
Smart Marketing Translation Platform - AI powered
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TrasnMark - Smart Marketing Translation</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --black: #0B0B0B;
            --maroon: #800020;
            --white: #FFFFFF;
            --dark-bg: #111111;
            --card-border: #222222;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--black);
            color: var(--white);
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
        }

        /* NAVBAR */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 60px;
            border-bottom: 1px solid var(--card-border);
            position: sticky;
            top: 0;
            backdrop-filter: blur(10px);
            background-color: rgba(11, 11, 11, 0.95);
            z-index: 1000;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            letter-spacing: -0.5px;
            cursor: pointer;
        }

        .logo span {
            color: var(--maroon);
        }

        nav .nav-links {
            display: flex;
            gap: 30px;
            align-items: center;
        }

        nav button {
            background: none;
            border: none;
            color: var(--white);
            cursor: pointer;
            font-size: 16px;
            font-weight: 500;
            transition: color 0.3s;
            padding: 0;
        }

        nav button:hover {
            color: var(--maroon);
        }

        nav button.active {
            color: var(--maroon);
            border-bottom: 2px solid var(--maroon);
            padding-bottom: 5px;
        }

        /* PAGES */
        .page {
            display: none;
        }

        .page.active {
            display: block;
            animation: fadeIn 0.3s;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* HOME PAGE */
        .hero {
            text-align: center;
            padding: 100px 20px;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(128, 0, 32, 0.1) 0%, transparent 70%);
            filter: blur(120px);
            z-index: -1;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background-color: #1a1a1a;
            border: 1px solid var(--card-border);
            padding: 10px 20px;
            border-radius: 50px;
            font-size: 14px;
            color: #999;
            margin-bottom: 30px;
            animation: pulse 2s infinite;
        }

        .badge-dot {
            width: 8px;
            height: 8px;
            background-color: var(--maroon);
            border-radius: 50%;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        .hero h1 {
            font-size: 56px;
            font-weight: 700;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .hero h1 span {
            color: var(--maroon);
        }

        .hero p {
            font-size: 20px;
            color: #999;
            margin-bottom: 40px;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .cta-btn {
            background-color: var(--maroon);
            color: var(--white);
            border: none;
            padding: 16px 32px;
            font-size: 18px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
            display: inline-block;
        }

        .cta-btn:hover {
            background-color: #9a0026;
            box-shadow: 0 0 30px rgba(128, 0, 32, 0.5);
            transform: scale(1.05);
        }

        /* TRANSLATOR PAGE */
        .translator-section {
            padding: 60px 0;
        }

        .translator-card {
            background-color: var(--dark-bg);
            border: 1px solid var(--card-border);
            border-radius: 20px;
            padding: 30px;
        }

        .translator-card h2 {
            font-size: 28px;
            margin-bottom: 30px;
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            font-size: 14px;
            color: #999;
            margin-bottom: 12px;
            font-weight: 600;
        }

        textarea {
            width: 100%;
            height: 150px;
            background-color: #0f0f0f;
            border: 1px solid #333;
            border-radius: 12px;
            color: var(--white);
            padding: 15px;
            font-family: 'Inter', sans-serif;
            font-size: 14px;
            resize: none;
            transition: border-color 0.3s;
        }

        textarea:focus {
            outline: none;
            border-color: var(--maroon);
        }

        .mode-selector {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 12px;
        }

        .mode-btn {
            background-color: #0f0f0f;
            border: 1px solid #333;
            border-radius: 12px;
            padding: 15px;
            cursor: pointer;
            text-align: center;
            transition: all 0.3s;
            color: #999;
        }

        .mode-btn:hover {
            border-color: #666;
        }

        .mode-btn.active {
            background-color: rgba(128, 0, 32, 0.2);
            border-color: var(--maroon);
            color: var(--white);
            box-shadow: 0 0 15px rgba(128, 0, 32, 0.3);
        }

        .mode-icon {
            font-size: 24px;
            margin-bottom: 8px;
        }

        .mode-name {
            font-weight: 600;
            font-size: 14px;
        }

        .mode-desc {
            font-size: 12px;
            color: #666;
            margin-top: 10px;
        }

        .translate-btn {
            width: 100%;
            padding: 14px;
            background-color: var(--maroon);
            color: var(--white);
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            margin: 20px 0;
        }

        .translate-btn:hover:not(:disabled) {
            background-color: #9a0026;
            box-shadow: 0 0 25px rgba(128, 0, 32, 0.4);
        }

        .translate-btn:disabled {
            background-color: #333;
            color: #666;
            cursor: not-allowed;
        }

        .output-section {
            margin-top: 30px;
            padding-top: 30px;
            border-top: 1px solid var(--card-border);
            display: none;
        }

        .output-section.show {
            display: block;
        }

        .output-box {
            background-color: #0f0f0f;
            border: 1px solid #333;
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
            min-height: 120px;
            line-height: 1.8;
        }

        .action-buttons {
            display: flex;
            gap: 12px;
        }

        .action-btn {
            flex: 1;
            padding: 12px;
            border-radius: 8px;
            border: none;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: all 0.3s;
        }

        .copy-btn {
            background-color: #222;
            color: var(--white);
        }

        .copy-btn:hover {
            background-color: #333;
        }

        .regen-btn {
            background-color: rgba(128, 0, 32, 0.2);
            color: var(--white);
            border: 1px solid var(--maroon);
        }

        .regen-btn:hover {
            background-color: rgba(128, 0, 32, 0.3);
        }

        /* FEATURES PAGE */
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            padding: 60px 0;
        }

        .feature-card {
            background-color: var(--dark-bg);
            border: 1px solid var(--card-border);
            padding: 30px;
            border-radius: 15px;
            transition: all 0.3s;
        }

        .feature-card:hover {
            border-color: var(--maroon);
            box-shadow: 0 0 20px rgba(128, 0, 32, 0.2);
            transform: translateY(-5px);
        }

        .feature-icon {
            font-size: 32px;
            margin-bottom: 15px;
        }

        .feature-card h3 {
            font-size: 18px;
            margin-bottom: 12px;
        }

        .feature-card p {
            color: #999;
            font-size: 14px;
            line-height: 1.6;
        }

        /* PRICING PAGE */
        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            padding: 60px 0;
        }

        .pricing-card {
            background-color: var(--dark-bg);
            border: 1px solid var(--card-border);
            padding: 40px 30px;
            border-radius: 15px;
            text-align: center;
            transition: all 0.3s;
        }

        .pricing-card:hover {
            border-color: var(--maroon);
            transform: translateY(-10px);
        }

        .pricing-card.featured {
            border-color: var(--maroon);
            box-shadow: 0 0 30px rgba(128, 0, 32, 0.2);
            position: relative;
            top: -20px;
        }

        .pricing-card h3 {
            font-size: 24px;
            margin-bottom: 15px;
        }

        .price {
            font-size: 48px;
            color: var(--maroon);
            font-weight: 700;
            margin: 20px 0;
        }

        .price-period {
            color: #999;
            font-size: 14px;
        }

        .pricing-features {
            list-style: none;
            margin: 30px 0;
            text-align: left;
        }

        .pricing-features li {
            padding: 10px 0;
            border-bottom: 1px solid var(--card-border);
            color: #999;
            font-size: 14px;
        }

        .pricing-features li:before {
            content: "✓ ";
            color: var(--maroon);
            font-weight: bold;
            margin-right: 8px;
        }

        .pricing-btn {
            width: 100%;
            padding: 12px;
            background-color: var(--maroon);
            color: var(--white);
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
            margin-top: 20px;
        }

        .pricing-btn:hover {
            background-color: #9a0026;
        }

        /* CONTACT PAGE */
        .contact-container {
            max-width: 600px;
            margin: 60px auto;
            background-color: var(--dark-bg);
            border: 1px solid var(--card-border);
            padding: 40px;
            border-radius: 15px;
        }

        .contact-container h2 {
            font-size: 32px;
            margin-bottom: 10px;
        }

        .contact-container p {
            color: #999;
            margin-bottom: 30px;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            background-color: #0f0f0f;
            border: 1px solid #333;
            border-radius: 8px;
            padding: 12px;
            color: var(--white);
            font-family: 'Inter', sans-serif;
            margin-bottom: 20px;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--maroon);
        }

        .submit-btn {
            width: 100%;
            padding: 12px;
            background-color: var(--maroon);
            color: var(--white);
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }

        .submit-btn:hover {
            background-color: #9a0026;
            box-shadow: 0 0 20px rgba(128, 0, 32, 0.4);
        }

        /* PAGE TITLES */
        .page-title {
            font-size: 48px;
            font-weight: 700;
            margin: 60px 0 40px;
            text-align: center;
        }

        .page-title span {
            color: var(--maroon);
        }

        /* FOOTER */
        footer {
            background-color: var(--black);
            border-top: 1px solid var(--card-border);
            padding: 50px 20px;
            margin-top: 60px;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-col h4 {
            margin-bottom: 20px;
        }

        .footer-col a {
            display: block;
            color: #999;
            text-decoration: none;
            margin-bottom: 10px;
            transition: color 0.3s;
        }

        .footer-col a:hover {
            color: var(--white);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid var(--card-border);
            color: #666;
            font-size: 14px;
        }

        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            border-top-color: var(--white);
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        @media (max-width: 768px) {
            nav {
                padding: 15px 20px;
            }

            nav .nav-links {
                flex-direction: column;
                gap: 10px;
                width: 100%;
            }

            .hero h1 {
                font-size: 36px;
            }

            .page-title {
                font-size: 32px;
            }

            .mode-selector {
                grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
            }

            .pricing-grid {
                grid-template-columns: 1fr;
            }

            .pricing-card.featured {
                top: 0;
            }
        }
    </style>
</head>
<body>
    <!-- NAVBAR -->
    <nav>
        <div class="logo" onclick="showPage('home')">Trasn<span>Mark</span></div>
        <div class="nav-links">
            <button onclick="showPage('home')" class="nav-btn active" id="btn-home">Home</button>
            <button onclick="showPage('translator')" class="nav-btn" id="btn-translator">Translator</button>
            <button onclick="showPage('features')" class="nav-btn" id="btn-features">Features</button>
            <button onclick="showPage('pricing')" class="nav-btn" id="btn-pricing">Pricing</button>
            <button onclick="showPage('contact')" class="nav-btn" id="btn-contact">Contact</button>
        </div>
    </nav>

    <!-- PAGE 1: HOME -->
    <div id="home" class="page active">
        <section class="hero">
            <div class="hero-badge">
                <span class="badge-dot"></span>
                AI-Powered Marketing Translation
            </div>
            <h1>Translate Meaning.<br><span>Deliver Influence.</span></h1>
            <p>Transform your Arabic content into powerful marketing English. Not just translation — influence creation.</p>
            <button class="cta-btn" onclick="showPage('translator')">Start Translating →</button>
        </section>
    </div>

    <!-- PAGE 2: TRANSLATOR -->
    <div id="translator" class="page">
        <div class="container">
            <h2 class="page-title">Smart <span>Translator</span></h2>
            <div style="margin-bottom: 60px;">
                <div class="translator-card">
                    <div class="form-group">
                        <label>Arabic Input</label>
                        <textarea id="arabicText" placeholder="اكتب النص العربي هنا... Write your Arabic text here..."></textarea>
                    </div>

                    <div class="form-group">
                        <label>Target Audience</label>
                        <div class="mode-selector">
                            <button class="mode-btn active" onclick="selectMode('youth', this)">
                                <div class="mode-icon">🔥</div>
                                <div class="mode-name">Youth</div>
                            </button>
                            <button class="mode-btn" onclick="selectMode('business', this)">
                                <div class="mode-icon">💼</div>
                                <div class="mode-name">Business</div>
                            </button>
                            <button class="mode-btn" onclick="selectMode('luxury', this)">
                                <div class="mode-icon">✨</div>
                                <div class="mode-name">Luxury</div>
                            </button>
                            <button class="mode-btn" onclick="selectMode('casual', this)">
                                <div class="mode-icon">😊</div>
                                <div class="mode-name">Casual</div>
                            </button>
                            <button class="mode-btn" onclick="selectMode('professional', this)">
                                <div class="mode-icon">🎯</div>
                                <div class="mode-name">Professional</div>
                            </button>
                        </div>
                    </div>

                    <button class="translate-btn" onclick="translateText()">Translate to Marketing English</button>

                    <div class="output-section" id="outputSection">
                        <label style="font-size: 14px; color: #999; font-weight: 600;">Marketing English Output</label>
                        <div class="output-box" id="output">Your marketing translation will appear here...</div>
                        <div class="action-buttons">
                            <button class="action-btn copy-btn" onclick="copyText()">📋 Copy Text</button>
                            <button class="action-btn regen-btn" onclick="regenerate()">🔄 Regenerate</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 3: FEATURES -->
    <div id="features" class="page">
        <div class="container">
            <h2 class="page-title">Why <span>TrasnMark</span>?</h2>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">🧠</div>
                    <h3>AI Marketing Brain</h3>
                    <p>Understands audience psychology and crafts messages that resonate deeply with your target market.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🎯</div>
                    <h3>Audience Targeting</h3>
                    <p>Different tone and style for every reader. Youth, Business, Luxury, Casual, or Professional.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">⚡</div>
                    <h3>Smart Rewrite</h3>
                    <p>No literal translations — only marketing-optimized content that sells your message.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🌍</div>
                    <h3>Global Ready</h3>
                    <p>Publish-ready English that works for international audiences and global markets.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">⚙️</div>
                    <h3>Easy Integration</h3>
                    <p>Works seamlessly with your workflow. Translate, copy, and publish in seconds.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🔒</div>
                    <h3>Privacy First</h3>
                    <p>Your content stays private. No data storage, no tracking. Pure translation power.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 4: PRICING -->
    <div id="pricing" class="page">
        <div class="container">
            <h2 class="page-title">Simple <span>Pricing</span></h2>
            <div class="pricing-grid">
                <div class="pricing-card">
                    <h3>Starter</h3>
                    <div class="price">$0<span class="price-period">/month</span></div>
                    <ul class="pricing-features">
                        <li>10 translations/month</li>
                        <li>All 5 audience modes</li>
                        <li>Basic support</li>
                        <li>Standard features</li>
                    </ul>
                    <button class="pricing-btn">Get Started</button>
                </div>

                <div class="pricing-card featured">
                    <h3>Pro</h3>
                    <div class="price">$29<span class="price-period">/month</span></div>
                    <ul class="pricing-features">
                        <li>Unlimited translations</li>
                        <li>All 5 audience modes</li>
                        <li>Priority support</li>
                        <li>Advanced analytics</li>
                        <li>Custom brand tones</li>
                    </ul>
                    <button class="pricing-btn">Start Free Trial</button>
                </div>

                <div class="pricing-card">
                    <h3>Business</h3>
                    <div class="price">$99<span class="price-period">/month</span></div>
                    <ul class="pricing-features">
                        <li>Unlimited everything</li>
                        <li>Team collaboration</li>
                        <li>24/7 support</li>
                        <li>API access</li>
                        <li>Dedicated manager</li>
                    </ul>
                    <button class="pricing-btn">Contact Sales</button>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 5: CONTACT -->
    <div id="contact" class="page">
        <div class="container">
            <div class="contact-container">
                <h2>Get in <span>Touch</span></h2>
                <p>Have questions? We'd love to hear from you. Send us a message and we'll respond as soon as possible.</p>

                <form onsubmit="submitContact(event)">
                    <div class="form-group">
                        <input type="text" placeholder="Your Name" required>
                    </div>
                    <div class="form-group">
                        <input type="email" placeholder="Your Email" required>
                    </div>
                    <div class="form-group">
                        <input type="text" placeholder="Subject" required>
                    </div>
                    <div class="form-group">
                        <textarea placeholder="Your Message" rows="5" required></textarea>
                    </div>
                    <button type="submit" class="submit-btn">Send Message</button>
                </form>
            </div>
        </div>
    </div>

    <!-- FOOTER -->
    <footer>
        <div class="footer-content">
            <div class="footer-col">
                <h4>TrasnMark</h4>
                <p style="color: #666; font-size: 14px;">Smart Marketing Translation Platform powered by AI</p>
            </div>
            <div class="footer-col">
                <h4>Product</h4>
                <a onclick="showPage('translator')">Translator</a>
                <a onclick="showPage('features')">Features</a>
                <a onclick="showPage('pricing')">Pricing</a>
            </div>
            <div class="footer-col">
                <h4>Company</h4>
                <a href="#">About Us</a>
                <a href="#">Blog</a>
                <a onclick="showPage('contact')">Contact</a>
            </div>
            <div class="footer-col">
                <h4>Legal</h4>
                <a href="#">Privacy Policy</a>
                <a href="#">Terms of Service</a>
            </div>
        </div>
        <div class="footer-bottom">
            © 2026 TrasnMark AI. All rights reserved.
        </div>
    </footer>

    <script>
        let currentMode = 'youth';

        const translations = {
            youth: "🔥 Experience the future of connection — bold, fresh, and designed exclusively for the next generation of trailblazers. This is YOUR movement!",
            business: "A strategic solution engineered to maximize productivity and drive measurable results. Elevate your business performance with enterprise-grade excellence.",
            luxury: "An exclusive invitation to refine your essence. Indulge in unparalleled sophistication where every detail whispers prestige and timeless elegance.",
            casual: "Just the way you like it — simple, easy, and ready whenever you are. No stress, just results that make life better.",
            professional: "A reliable solution engineered for professional environments. Seamless integration with your workflow to deliver consistent excellence."
        };

        function showPage(pageName) {
            // Hide all pages
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });

            // Remove active from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });

            // Show selected page
            document.getElementById(pageName).classList.add('active');

            // Add active to selected button
            document.getElementById('btn-' + pageName).classList.add('active');

            // Scroll to top
            window.scrollTo(0, 0);
        }

        function selectMode(mode, element) {
            currentMode = mode;
            document.querySelectorAll('.mode-btn').forEach(btn => btn.classList.remove('active'));
            element.classList.add('active');
        }

        function translateText() {
            const arabicText = document.getElementById('arabicText').value.trim();
            if (!arabicText) {
                alert('Please enter Arabic text first');
                return;
            }

            const btn = event.target;
            btn.disabled = true;
            btn.innerHTML = '<span class="loading"></span> Translating...';

            setTimeout(() => {
                const output = document.getElementById('output');
                output.textContent = translations[currentMode];
                document.getElementById('outputSection').classList.add('show');
                btn.disabled = false;
                btn.innerHTML = 'Translate to Marketing English';
            }, 1500);
        }

        function copyText() {
            const text = document.getElementById('output').textContent;
            navigator.clipboard.writeText(text).then(() => {
                const btn = event.target;
                const originalText = btn.innerHTML;
                btn.innerHTML = '✓ Copied!';
                setTimeout(() => {
                    btn.innerHTML = originalText;
                }, 2000);
            });
        }

        function regenerate() {
            document.getElementById('arabicText').focus();
            translateText();
        }

        function submitContact(e) {
            e.preventDefault();
            alert('Thank you for your message! We will get back to you soon.');
            e.target.reset();
        }
    </script>
</body>
</htm
