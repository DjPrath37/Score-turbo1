<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SCORE TURBO - Nome Limpo em 90 Dias | Aumente Seu Score Serasa</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f9f9f9;
        }

        header {
            background: linear-gradient(135deg, #0072CE 0%, #004A8F 100%);
            color: white;
            padding: 20px 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header h1 {
            font-size: 28px;
            font-weight: bold;
            margin-bottom: 5px;
        }

        header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .hero {
            background: linear-gradient(135deg, #0072CE 0%, #004A8F 100%);
            color: white;
            padding: 60px 20px;
            text-align: center;
        }

        .hero h2 {
            font-size: 42px;
            margin-bottom: 20px;
            font-weight: bold;
        }

        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
            line-height: 1.8;
        }

        .cta-button {
            background-color: #FFD700;
            color: #0072CE;
            padding: 18px 40px;
            font-size: 18px;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            text-decoration: none;
            display: inline-block;
        }

        .cta-button:hover {
            background-color: #FFC700;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
        }

        .section {
            padding: 60px 20px;
            background-color: white;
            margin: 20px 0;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        }

        .section h3 {
            font-size: 28px;
            color: #0072CE;
            margin-bottom: 30px;
            text-align: center;
            font-weight: bold;
        }

        .pain-points {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .pain-point {
            background-color: #f0f0f0;
            padding: 20px;
            border-left: 4px solid #0072CE;
            border-radius: 4px;
        }

        .pain-point h4 {
            color: #0072CE;
            margin-bottom: 10px;
            font-size: 16px;
        }

        .benefits {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .benefit {
            background: linear-gradient(135deg, #0072CE 0%, #004A8F 100%);
            color: white;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }

        .benefit h4 {
            font-size: 20px;
            margin-bottom: 15px;
            font-weight: bold;
        }

        .benefit p {
            font-size: 14px;
            line-height: 1.6;
        }

        .content-list {
            background-color: #f9f9f9;
            padding: 30px;
            border-radius: 8px;
            margin: 30px 0;
        }

        .content-list h4 {
            color: #0072CE;
            font-size: 18px;
            margin-bottom: 15px;
            font-weight: bold;
        }

        .content-list ul {
            list-style: none;
            padding-left: 0;
        }

        .content-list li {
            padding: 10px 0;
            padding-left: 30px;
            position: relative;
            font-size: 15px;
        }

        .content-list li:before {
            content: "✓";
            position: absolute;
            left: 0;
            color: #0072CE;
            font-weight: bold;
            font-size: 18px;
        }

        .bonus-section {
            background: linear-gradient(135deg, #FFD700 0%, #FFC700 100%);
            color: #0072CE;
            padding: 40px;
            border-radius: 8px;
            margin: 30px 0;
            text-align: center;
        }

        .bonus-section h3 {
            color: #0072CE;
            font-size: 24px;
            margin-bottom: 20px;
        }

        .bonus-item {
            background-color: white;
            padding: 20px;
            margin: 15px 0;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .bonus-item h4 {
            color: #0072CE;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .guarantee {
            background-color: #e8f4f8;
            border-left: 4px solid #0072CE;
            padding: 30px;
            border-radius: 8px;
            margin: 30px 0;
            text-align: center;
        }

        .guarantee h3 {
            color: #0072CE;
            margin-bottom: 15px;
        }

        .guarantee p {
            font-size: 15px;
            line-height: 1.8;
        }

        .pricing {
            background: linear-gradient(135deg, #0072CE 0%, #004A8F 100%);
            color: white;
            padding: 40px;
            border-radius: 8px;
            text-align: center;
            margin: 30px 0;
        }

        .pricing h3 {
            color: white;
            font-size: 24px;
            margin-bottom: 20px;
        }

        .price-old {
            font-size: 18px;
            text-decoration: line-through;
            opacity: 0.7;
            margin-bottom: 10px;
        }

        .price-new {
            font-size: 36px;
            font-weight: bold;
            color: #FFD700;
            margin-bottom: 20px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 30px 20px;
            font-size: 12px;
        }

        .faq {
            margin: 30px 0;
        }

        .faq-item {
            background-color: #f9f9f9;
            padding: 20px;
            margin: 15px 0;
            border-left: 4px solid #0072CE;
            border-radius: 4px;
        }

        .faq-item h4 {
            color: #0072CE;
            margin-bottom: 10px;
            font-weight: bold;
        }

        .faq-item p {
            font-size: 14px;
            line-height: 1.6;
        }

        @media (max-width: 768px) {
            .hero h2 {
                font-size: 32px;
            }

            .hero p {
                font-size: 16px;
            }

            .section h3 {
                font-size: 22px;
            }

            header h1 {
                font-size: 22px;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>🚀 SCORE TURBO</h1>
            <p>O Método Rápido e Legal para Aumentar Sua Pontuação e Abrir Portas</p>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h2>PARE DE SER REFÉM DO SEU SCORE BAIXO!</h2>
            <p>Se você está cansado de ter crédito negado, pagar juros abusivos e ver seus sonhos financeiros adiados, este é o guia que você esperava.</p>
            <button class="cta-button">QUERO MEU SCORE TURBO AGORA! (De R$ 97,00 por apenas R$ 47,00)</button>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <h3>💔 A Dor que Você Sente Hoje</h3>
            <div class="pain-points">
                <div class="pain-point">
                    <h4>❌ Crédito Negado</h4>
                    <p>Seu pedido de cartão, financiamento ou empréstimo é constantemente recusado.</p>
                </div>
                <div class="pain-point">
                    <h4>❌ Juros Proibitivos</h4>
                    <p>Se consegue crédito, as taxas são tão altas que parecem punição.</p>
                </div>
                <div class="pain-point">
                    <h4>❌ Limites Ridículos</h4>
                    <p>Seu cartão mal cobre as despesas básicas.</p>
                </div>
                <div class="pain-point">
                    <h4>❌ Sonhos Adiados</h4>
                    <p>A casa própria, o carro novo ou o investimento ficam cada vez mais distantes.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <h3>✨ O Que Você Vai Desbloquear</h3>
            <div class="benefits">
                <div class="benefit">
                    <h4>🔑 Nome Limpo em 5 Dias</h4>
                    <p>O passo a passo exato para negociar dívidas e garantir a baixa da negativação no prazo legal.</p>
                </div>
                <div class="benefit">
                    <h4>📈 Score Acima de 700</h4>
                    <p>Aplique o método que ataca os fatores de maior peso e veja sua pontuação disparar.</p>
                </div>
                <div class="benefit">
                    <h4>💰 Juros Baixos Garantidos</h4>
                    <p>Finalmente conseguir financiamentos e empréstimos com as melhores taxas do mercado.</p>
                </div>
                <div class="benefit">
                    <h4>😌 Paz de Espírito</h4>
                    <p>Deixe de se preocupar com o Score e foque no que realmente importa.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <h3>📚 Conteúdo Tático do Seu Ebook</h3>
            
            <div class="content-list">
                <h4>Fase 1 (Dias 1-30): Ações de Choque</h4>
                <ul>
                    <li>Passo a passo detalhado para limpar o nome (incluindo dívidas caducadas)</li>
                    <li>A ativação estratégica do Cadastro Positivo</li>
                    <li>Como atualizar seus dados cadastrais para melhorar a confiança</li>
                </ul>
            </div>

            <div class="content-list">
                <h4>Fase 2 (Dias 31-60): Disciplina e Controle</h4>
                <ul>
                    <li>O segredo do Pagamento Pontual (55% do Score)</li>
                    <li>Como aplicar a Regra dos 30% para maximizar seu limite de crédito</li>
                    <li>Estratégia de uso estratégico do cartão de crédito</li>
                </ul>
            </div>

            <div class="content-list">
                <h4>Fase 3 (Dias 61-90): Consolidação e Estabilidade</h4>
                <ul>
                    <li>A tática para evitar consultas de crédito que derrubam sua pontuação</li>
                    <li>Estratégias para diversificar seu crédito e mostrar maturidade financeira</li>
                    <li>Como manter a estabilidade e consolidar um Score acima de 700</li>
                </ul>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <div class="bonus-section">
                <h3>🎁 BÔNUS EXCLUSIVOS (Por Tempo Limitado!)</h3>
                <div class="bonus-item">
                    <h4>✓ Checklist de 90 Dias (PDF Imprimível)</h4>
                    <p>Um guia de acompanhamento diário para você marcar cada ação tática e garantir que está no caminho certo para o Score 700+.</p>
                </div>
                <div class="bonus-item">
                    <h4>✓ Planilha de Controle de Utilização de Crédito (Excel/Google Sheets)</h4>
                    <p>A ferramenta essencial para aplicar a Regra dos 30% com precisão. Basta inserir seus limites e gastos para saber exatamente quanto você pode usar.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <h3>❓ Perguntas Frequentes</h3>
            
            <div class="faq">
                <div class="faq-item">
                    <h4>Quanto tempo leva para ver resultados?</h4>
                    <p>A maioria dos clientes relata melhoras no Score em até 30 dias após aplicar a Fase 1. O Score completo acima de 700 é alcançado em 90 dias.</p>
                </div>

                <div class="faq-item">
                    <h4>Preciso ter dívidas para usar o método?</h4>
                    <p>Não. O método funciona para qualquer pessoa que queira aumentar seu Score, tenha ou não dívidas. A Fase 1 é específica para quem tem negativações.</p>
                </div>

                <div class="faq-item">
                    <h4>O método é legal?</h4>
                    <p>100% legal. Todas as estratégias são baseadas nas regras oficiais da Serasa e na legislação brasileira de proteção ao consumidor.</p>
                </div>

                <div class="faq-item">
                    <h4>Quanto vou economizar com juros mais baixos?</h4>
                    <p>A economia depende do valor do seu financiamento, mas em média, um Score acima de 700 pode economizar de R$ 5.000 a R$ 50.000 em juros em um financiamento de carro ou imóvel.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <div class="guarantee">
                <h3>🔒 Garantia Risco Zero</h3>
                <p>Temos tanta certeza da eficácia do Método SCORE TURBO que oferecemos uma <strong>Garantia Incondicional de 7 Dias</strong>.</p>
                <p style="margin-top: 15px;">Se você aplicar as estratégias da Fase 1 e não sentir que o eBook vale cada centavo, basta nos enviar um e-mail dentro de 7 dias e devolveremos 100% do seu investimento.</p>
                <p style="margin-top: 15px; font-weight: bold;">Você não tem nada a perder, e um Score alto a ganhar!</p>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <div class="pricing">
                <h3>🛒 CHAMADA PARA AÇÃO</h3>
                <p style="margin-bottom: 20px; font-size: 16px;">Seu futuro financeiro começa agora.</p>
                <div class="price-old">De R$ 97,00</div>
                <div class="price-new">Por apenas R$ 47,00</div>
                <button class="cta-button">QUERO MEU SCORE TURBO AGORA!</button>
                <p style="margin-top: 20px; font-size: 14px;">✓ Acesso Imediato<br>✓ Receba o eBook + Bônus em seu e-mail em menos de 2 minutos</p>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2025 SCORE TURBO. Todos os direitos reservados.</p>
            <p style="margin-top: 10px; font-size: 11px;">Disclaimer: Este é um guia educacional. Os resultados podem variar de pessoa para pessoa e dependem da aplicação correta das estratégias.</p>
        </div>
    </footer>
</body>
</html>
