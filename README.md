<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DevMaster Pro | Curso Completo</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        /* Variáveis de Cor - Padrão Premium Dark */
        :root {
            --bg-dark: #09090b;
            --bg-card: #18181b;
            --primary: #3b82f6; /* Azul Tech */
            --primary-hover: #2563eb;
            --bb-yellow: #facc15; /* Amarelo remetendo ao BB */
            --bb-blue: #1e3a8a; /* Azul BB */
            --text-main: #f8fafc;
            --text-muted: #a1a1aa;
            --success: #10b981;
            --border: #27272a;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Inter', sans-serif; }
        body { background-color: var(--bg-dark); color: var(--text-main); line-height: 1.5; -webkit-font-smoothing: antialiased; }

        /* Utilitários */
        .container { max-width: 1100px; margin: 0 auto; padding: 0 20px; }
        .flex { display: flex; } .items-center { align-items: center; } .justify-between { justify-content: space-between; }
        .hidden { display: none !important; }

        /* Header Premium */
        header { border-bottom: 1px solid var(--border); background: rgba(9, 9, 11, 0.8); backdrop-filter: blur(12px); position: sticky; top: 0; z-index: 50; padding: 15px 0; }
        .logo { font-size: 1.5rem; font-weight: 800; letter-spacing: -1px; }
        .logo span { color: var(--primary); }

        /* Botões */
        .btn { padding: 12px 24px; border-radius: 8px; font-weight: 600; cursor: pointer; transition: 0.2s; border: none; font-size: 0.95rem; }
        .btn-primary { background: var(--primary); color: white; box-shadow: 0 4px 14px rgba(59, 130, 246, 0.3); }
        .btn-primary:hover { background: var(--primary-hover); transform: translateY(-1px); }
        .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text-main); }
        .btn-outline:hover { background: var(--bg-card); }
        .btn-bb { background: var(--bb-yellow); color: #000; width: 100%; margin-top: 15px; font-weight: 800; }
        .btn-bb:hover { background: #eab308; }

        /* Hero Section */
        .hero { padding: 80px 0; text-align: center; }
        .hero h1 { font-size: 3.5rem; font-weight: 800; line-height: 1.1; margin-bottom: 20px; }
        .hero p { color: var(--text-muted); font-size: 1.2rem; max-width: 600px; margin: 0 auto 40px; }
        .trust-badges { display: flex; justify-content: center; gap: 20px; margin-top: 40px; color: var(--text-muted); font-size: 0.85rem; }
        .trust-badges div { display: flex; align-items: center; gap: 5px; }

        /* Checkout Modal - Estilo Checkout Transparente */
        .modal-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); backdrop-filter: blur(5px); z-index: 100; display: flex; justify-content: center; align-items: center; opacity: 0; pointer-events: none; transition: 0.3s; }
        .modal-overlay.active { opacity: 1; pointer-events: all; }
        
        .checkout-card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 16px; width: 100%; max-width: 400px; padding: 30px; box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5); transform: translateY(20px); transition: 0.3s; }
        .modal-overlay.active .checkout-card { transform: translateY(0); }
        
        .checkout-header { text-align: center; border-bottom: 1px solid var(--border); padding-bottom: 20px; margin-bottom: 20px; }
        .price { font-size: 2.5rem; font-weight: 800; color: var(--text-main); }
        .price span { font-size: 1rem; color: var(--text-muted); font-weight: 400; }
        
        /* Área do Pix BB */
        .pix-area { background: #fff; padding: 20px; border-radius: 12px; text-align: center; border: 2px solid var(--bb-yellow); position: relative; overflow: hidden; }
        .pix-area::before { content: 'Ambiente Seguro Banco do Brasil'; display: block; background: var(--bb-blue); color: white; font-size: 0.7rem; font-weight: 800; position: absolute; top: 0; left: 0; width: 100%; padding: 4px 0; text-transform: uppercase; }
        .qr-placeholder { width: 180px; height: 180px; margin: 25px auto 10px; background: #f1f5f9; border: 1px dashed #cbd5e1; display: flex; align-items: center; justify-content: center; color: #64748b; font-size: 0.8rem; border-radius: 8px;}
        .qr-placeholder img { width: 100%; height: 100%; border-radius: 8px; display: none; }

        .loader { border: 3px solid #f3f3f3; border-top: 3px solid var(--bb-blue); border-radius: 50%; width: 24px; height: 24px; animation: spin 1s linear infinite; margin: 0 auto; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        /* Área do Aluno */
        .dashboard { display: grid; grid-template-columns: 320px 1fr; min-height: calc(100vh - 70px); }
        .sidebar { background: var(--bg-card); border-right: 1px solid var(--border); padding: 20px; overflow-y: auto; }
        .module-title { font-size: 0.8rem; text-transform: uppercase; color: var(--text-muted); font-weight: 800; margin: 20px 0 10px; letter-spacing: 1px; }
        .lesson { padding: 12px 15px; border-radius: 8px; margin-bottom: 5px; cursor: pointer; color: var(--text-muted); font-size: 0.95rem; transition: 0.2s; border-left: 3px solid transparent; }
        .lesson:hover { background: rgba(255,255,255,0.05); color: var(--text-main); }
        .lesson.active { background: rgba(59, 130, 246, 0.1); color: var(--primary); border-left-color: var(--primary); font-weight: 600; }
        .video-wrapper { padding: 40px; display: flex; justify-content: center; align-items: flex-start; background: var(--bg-dark); }
        .video-container { width: 100%; max-width: 900px; aspect-ratio: 16/9; background: #000; border-radius: 12px; overflow: hidden; border: 1px solid var(--border); box-shadow: 0 10px 30px rgba(0,0,0,0.5); }
        iframe { width: 100%; height: 100%; border: none; }
    </style>
</head>
<body>

    <header>
        <div class="container flex justify-between items-center">
            <div class="logo">Dev<span>Master</span> Pro</div>
            <div>
                <button class="btn btn-outline" onclick="checkLogin()">Acessar Aulas</button>
            </div>
        </div>
    </header>

    <section id="landing-page" class="container hero">
        <h1>Aprenda a programar.<br>Sem enrolação.</h1>
        <p>Acesse agora o método validado para sair do zero e dominar o desenvolvimento web com projetos reais.</p>
        
        <button class="btn btn-primary" style="font-size: 1.1rem; padding: 16px 32px;" onclick="openCheckout()">
            Garantir Minha Vaga por R$ 19,90
        </button>

        <div class="trust-badges">
            <div>🔒 Pagamento Seguro BB</div>
            <div>⚡ Acesso Imediato</div>
            <div>🏆 Certificado Incluso</div>
        </div>
    </section>

    <section id="dashboard-page" class="dashboard hidden">
        <div class="sidebar">
            <h2 style="font-size: 1.2rem; margin-bottom: 20px;">Trilha de Aulas</h2>
            
            <div class="module-title">Módulo 1: Fundamentos</div>
            <div class="lesson active" onclick="changeVideo('zOjov-2OZ0E', this)">1. Boas-vindas e Mindset</div>
            <div class="lesson" onclick="changeVideo('pQN-pnXPaVg', this)">2. Seu primeiro código HTML</div>
            
            <div class="module-title">Módulo 2: Estilização</div>
            <div class="lesson" onclick="changeVideo('1Rs2ND1ryYc', this)">3. Dominando o CSS3</div>
            
            <div class="module-title">Módulo 3: Lógica</div>
            <div class="lesson" onclick="changeVideo('W6NZfCO5SIk', this)">4. Javascript na prática</div>
            
            <button class="btn btn-outline" style="width: 100%; margin-top: 30px; font-size: 0.8rem;" onclick="logout()">Sair da Conta</button>
        </div>
        
        <div class="video-wrapper">
            <div class="video-container">
                <iframe id="player" src="" allowfullscreen></iframe>
            </div>
        </div>
    </section>

    <div id="checkout-modal" class="modal-overlay">
        <div class="checkout-card">
            <div class="checkout-header">
                <div style="color: var(--text-muted); font-size: 0.9rem; margin-bottom: 5px;">Acesso Vitalício + Certificado</div>
                <div class="price">R$ 19,90 <span>à vista</span></div>
            </div>

            <div class="pix-area" id="pix-content">
                <div id="loader-area">
                    <p style="color: #64748b; font-size: 0.9rem; margin-top: 20px; font-weight: 600;">Conectando com Banco do Brasil...</p>
                    <div class="loader" style="margin-top: 15px;"></div>
                </div>
                
                <div id="qr-area" class="hidden">
                    <div class="qr-placeholder">
                        <img id="qr-image" src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=00020126720014br.gov.bcb.pix..." alt="QR Code Pix">
                    </div>
                    <p style="color: #64748b; font-size: 0.75rem; margin-top: 5px;">Escaneie o código com o app do seu banco</p>
                    <button class="btn btn-bb" onclick="simulatePaymentConfirm()">Simular Pagamento Pago</button>
                </div>
            </div>

            <button class="btn btn-outline" style="width: 100%; margin-top: 15px; border: none;" onclick="closeCheckout()">Cancelar</button>
        </div>
    </div>

    <script>
        // Lógica de Navegação
        const landingPage = document.getElementById('landing-page');
        const dashboardPage = document.getElementById('dashboard-page');
        const modal = document.getElementById('checkout-modal');

        // Verifica se o usuário já "comprou"
        function checkLogin() {
            if(localStorage.getItem('devmaster_acesso') === 'aprovado') {
                landingPage.classList.add('hidden');
                dashboardPage.classList.remove('hidden');
                changeVideo('zOjov-2OZ0E', document.querySelector('.lesson.active'));
            } else {
                alert('Você precisa adquirir o acesso primeiro.');
                openCheckout();
            }
        }

        // Abre modal e simula geração do Pix via API
        function openCheckout() {
            modal.classList.add('active');
            document.getElementById('loader-area').classList.remove('hidden');
            document.getElementById('qr-area').classList.add('hidden');
            
            // Simula o tempo que uma API real do Banco do Brasil levaria para gerar o QR Code
            setTimeout(() => {
                document.getElementById('loader-area').classList.add('hidden');
                document.getElementById('qr-area').classList.remove('hidden');
                document.getElementById('qr-image').style.display = 'block';
            }, 1500);
        }

        function closeCheckout() {
            modal.classList.remove('active');
        }

        // Simula a confirmação automática do banco (Webhook)
        function simulatePaymentConfirm() {
            alert('✅ Pagamento via Banco do Brasil confirmado! Liberando acesso...');
            localStorage.setItem('devmaster_acesso', 'aprovado');
            closeCheckout();
            checkLogin();
        }

        function logout() {
            localStorage.removeItem('devmaster_acesso');
            location.reload(); // Recarrega a página
        }

        function changeVideo(id, element) {
            document.getElementById('player').src = `https://www.youtube.com/embed/${id}?autoplay=1`;
            
            // Atualiza classe ativa no menu
            document.querySelectorAll('.lesson').forEach(el => el.classList.remove('active'));
            if(element) element.classList.add('active');
        }

        // Inicialização: se já tiver logado, pula a página de vendas
        if(localStorage.getItem('devmaster_acesso') === 'aprovado') {
            checkLogin();
        }
    </script>
</body>
</html>
