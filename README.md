<html lang="pt-BR">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Quiz: Endereçamento Logístico (EAD SENAI)</title>
    <style>
        :root {
            --bg: #f4f6f8;
            --card: #ffffff;
            --primary: #007bff;
            --primary-dark: #0056b3;
            --success: #28a745;
            --danger: #dc3545;
            --warning: #ffc107;
            --muted: #6c757d;
        }
        body {
            font-family: 'Arial', sans-serif;
            background: var(--bg);
            margin: 0;
            padding: 20px;
            color: #212529;
            line-height: 1.6;
        }
        .container {
            max-width: 900px;
            margin: 0 auto;
            background: var(--card);
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 2px solid #e9ecef;
        }
        header img {
            height: 60px;
            border-radius: 4px;
        }
        .header-info {
            text-align: right;
        }
        .header-info h1 {
            font-size: 24px;
            color: var(--primary);
            margin: 0 0 5px 0;
        }
        .header-info p {
            margin: 0;
            font-size: 14px;
            color: var(--muted);
        }

        /* Inputs */
        .form-group {
            margin-bottom: 20px;
        }
        .form-group label {
            display: block;
            font-weight: bold;
            margin-bottom: 8px;
        }
        .form-group input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ced4da;
            border-radius: 6px;
            box-sizing: border-box;
        }

        /* Quiz */
        .quiz-section {
            margin-top: 30px;
        }
        .question-card {
            background: #f8f9fa;
            border: 1px solid #e9ecef;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
        }
        .question-card h4 {
            margin-top: 0;
            color: #343a40;
            font-size: 16px;
        }
        .option label {
            display: block;
            padding: 8px 0;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        .option label:hover {
            background-color: #e2e6ea;
        }
        .option input[type="radio"] {
            margin-right: 10px;
        }

        /* Buttons */
        .actions {
            margin-top: 25px;
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        button {
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
            transition: background-color 0.2s;
        }
        #checkBtn {
            background-color: var(--primary);
            color: white;
        }
        #checkBtn:hover {
            background-color: var(--primary-dark);
        }
        #exportBtn, #resetBtn {
            background-color: var(--muted);
            color: white;
        }
        #exportBtn:hover, #resetBtn:hover {
            background-color: #5a6268;
        }
        
        /* Results and Feedback */
        #results {
            margin-top: 30px;
            padding: 20px;
            border-radius: 8px;
            border: 1px solid #ddd;
            display: none;
            background-color: #fff3cd; /* Amarelo claro para destaque */
        }
        .feedback {
            margin-top: 10px;
            padding: 10px;
            border-radius: 4px;
            font-size: 14px;
        }
        .correct {
            background-color: #d4edda;
            color: var(--success);
            border: 1px solid var(--success);
        }
        .incorrect {
            background-color: #f8d7da;
            color: var(--danger);
            border: 1px solid var(--danger);
        }

        /* Medals */
        #medal {
            font-size: 28px;
            margin-left: 15px;
        }

        /* Videos */
        .video-section {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px dashed #ced4da;
        }
        .video-section ul {
            list-style: none;
            padding: 0;
        }
        .video-section li {
            margin-bottom: 10px;
        }
        .video-section a {
            color: var(--primary);
            text-decoration: none;
            font-weight: bold;
        }
        .video-section a:hover {
            text-decoration: underline;
        }

        /* PDF Export Styling */
        @media print {
            body { background: white; padding: 0; }
            .container { box-shadow: none; border: none; padding: 0; max-width: none; }
            .actions, .video-section { display: none !important; }
            header { border-bottom: none; }
            #results { display: block !important; border: 1px solid #000; background: #eee; }
            .question-card, .feedback { break-inside: avoid; }
        }
    </style>
</head>
<body>

<div class="container" id="activityArea">
    <header>
        <img src="https://www.senairs.org.br/sites/default/files/styles/scale_sm/public/logos/avatares_sistema_fiergs_senai_cor.png?itok=fuuHGGm3" alt="Logo SENAI">
        <div class="header-info">
            <h1>Endereçamento de Armazém</h1>
            <p>Professor: Luiz Eduardo Peixoto</p>
            <p>Curso EAD: Assistente em Operações em Logística</p>
        </div>
    </header>
    
    <div class="form-group">
        <label for="studentName">Nome Completo do Aluno(a):</label>
        <input type="text" id="studentName" placeholder="Digite seu nome para registro">
    </div>

    <section class="quiz-section">
        <h2>Quiz Interativo: Endereçamento (15 Questões)</h2>
        <div id="quizForm">
            </div>

        <div class="actions">
            <button id="checkBtn">Verificar Respostas e Pontuação</button>
            <button id="resetBtn">Limpar Respostas / Novo Quiz</button>
            <button id="exportBtn">Exportar Resultados para PDF</button>
        </div>
    </section>

    <section id="results">
        <h3>Pontuação e Desempenho</h3>
        <p><strong>Aluno(a):</strong> <span id="resName"></span></p>
        <p><strong>Acertos:</strong> <span id="resScore">0</span> / 15</p>
        <p><strong>Medalha:</strong> <span id="medal">Nenhuma</span></p>
        
        <div id="feedbackDetails">
            </div>
    </section>
    
    <section class="video-section">
        <h3>🎥 Vídeos Recomendados para Aprofundamento</h3>
        <p>Assista aos vídeos a seguir para complementar seu aprendizado sobre Endereçamento Logístico e Acuracidade de Estoque:</p>
        <ul>
            <li><a href="https://www.youtube.com/watch?v=YIYyILR4aIE" target="_blank">Como Funciona o Endereçamento Logístico</a></li>
            <li><a href="https://www.youtube.com/watch?v=S8NIe5LFmB4" target="_blank">Endereçamento</a></li>
            <li><a href="https://www.youtube.com/watch?v=z5zrpL8nGsE" target="_blank">Curva ABC</a></li>
        </ul>
    </section>

</div>

<script>
    // --- Dados do Quiz (15 Questões) ---
    const quizData = [
        {
            q: '1. Qual é o principal objetivo do **Endereçamento Logístico** em um armazém?',
            options: ['A) Aumentar o número de funcionários', 'B) Diminuir a acuracidade do inventário', 'C) Facilitar a localização e movimentação de produtos', 'D) Apenas cumprir normas fiscais', 'E) Aumentar o tempo de picking'],
            correct: 2, // Index of the correct option (0-based)
            expl: 'O endereçamento é o alicerce da organização, permitindo que a localização, o picking e o rastreamento dos itens sejam ágeis e precisos.'
        },
        {
            q: '2. Na analogia comum do endereçamento (como em um WMS), o que representa o **Corredor** do armazém?',
            options: ['A) O Vão (Bay)', 'B) O Andar (Nível)', 'C) A Rua', 'D) O Apartamento', 'E) O Palete'],
            correct: 2,
            expl: 'Os corredores são as "ruas" do armazém, por onde os equipamentos e operadores transitam. A codificação geralmente começa pela Rua (Corredor).'
        },
        {
            q: '3. O sistema de endereçamento onde um produto tem um **local de estocagem permanente e exclusivo**, sem que o espaço possa ser usado por outro item, é chamado de:',
            options: ['A) Endereçamento Caótico', 'B) Endereçamento Dinâmico', 'C) Endereçamento Rotativo', 'D) Endereçamento Misto', 'E) Endereçamento Fixo'],
            correct: 4,
            expl: 'No Endereçamento Fixo, cada SKU (item) possui um endereço reservado, ideal para itens de alta demanda ou armazéns menores, mas pode gerar subutilização de espaço.'
        },
        {
            q: '4. Qual sistema de endereçamento é **mais adequado** para empresas com grande variedade de produtos e **alta rotatividade**, visando a otimização máxima do espaço?',
            options: ['A) Endereçamento Fixo', 'B) Endereçamento Rotativo (ou Dinâmico)', 'C) Endereçamento Misto', 'D) Endereçamento por Corredor', 'E) Endereçamento por Nível'],
            correct: 1,
            expl: 'O Endereçamento Rotativo (Dinâmico) permite que o produto seja alocado em qualquer local disponível, maximizando o uso do espaço vertical e horizontal, mas exige um WMS robusto.'
        },
        {
            q: '5. Em uma codificação padrão (ex: C-05-V2-P3), qual componente geralmente representa a (altura) da prateleira?',
            options: ['A) O Corredor', 'B) O Módulo', 'C) O Vão', 'D) O Andar ou Nível', 'E) A Zona'],
            correct: 3,
            expl: 'Na estrutura Rua (Corredor) - Prédio (Módulo/Coluna) - Andar (Nível) - Apartamento (Vão), o Nível indica a altura da posição de armazenagem.'
        },
        {
            q: '6. Qual é a recomendação de alocação de produtos baseada na **Curva ABC** (Giro) de inventário?',
            options: ['A) Produtos C (baixo giro) nas áreas de picking de fácil acesso', 'B) Produtos A (alto giro) em locais mais altos e distantes', 'C) Produtos A (alto giro) próximos às docas de expedição', 'D) Produtos B (giro médio) espalhados aleatoriamente', 'E) Todos os produtos no mesmo corredor'],
            correct: 2,
            expl: 'Produtos A (alto giro) devem ser colocados em áreas de fácil acesso (próximas às docas de expedição e no nível do chão) para reduzir o tempo de deslocamento (picking).'
        },
        {
            q: '7. O que significa o termo **"Acuracidade de Estoque"**?',
            options: ['A) A velocidade de entrega ao cliente', 'B) A diferença entre o estoque físico e o registrado no sistema', 'C) O custo total do estoque armazenado', 'D) O peso total das mercadorias', 'E) O tempo de validade dos produtos'],
            correct: 1,
            expl: 'A acuracidade é a precisão do inventário, ou seja, o quão próximo o estoque físico está do registro no sistema de gestão. O endereçamento contribui diretamente para aumentá-la.'
        },
        {
            q: '8. Qual tecnologia é **fundamental** para automatizar o endereçamento, controlar a localização e rastrear produtos em tempo real, especialmente em sistemas dinâmicos?',
            options: ['A) Máquina de escrever', 'B) Paleteira manual', 'C) Sistema WMS (Warehouse Management System)', 'D) Balança simples', 'E) Impressora a jato de tinta'],
            correct: 2,
            expl: 'O WMS (Sistema de Gerenciamento de Armazém) é o software responsável por atribuir, registrar e controlar todas as movimentações e endereços de estoque.'
        },
        {
            q: '9. O que a boa prática geralmente recomenda em relação à **numeração de Níveis** (andares) em um porta-paletes?',
            options: ['A) Começar do nível mais alto para o mais baixo', 'B) Usar letras e símbolos', 'C) Começar do nível mais baixo para o mais alto (em ordem crescente)', 'D) Usar apenas números ímpares', 'E) Numerar aleatoriamente'],
            correct: 2,
            expl: 'Para lógica e fácil leitura, a numeração dos níveis deve começar de baixo (nível 1, 01 ou A, etc.) para cima, seguindo a ordem crescente.'
        },
        {
            q: '10. Em um endereçamento codificado como **C-05-V2-P3**, o que o elemento **\'05\'** provavelmente representa, seguindo a estrutura padrão de Rua-Prédio-Andar-Apto?',
            options: ['A) Corredor', 'B) Vão', 'C) Nível', 'D) Módulo (ou Coluna)', 'E) Zona'],
            correct: 3,
            expl: 'Em C-05-V2-P3, "C" é Corredor, "05" é o Módulo/Coluna, "V2" é o Vão e "P3" é o Nível/Prateleira (a ordem pode variar, mas Módulo é o componente que viria após o Corredor).'
        },
        {
            q: '11. Qual benefício direto o endereçamento logístico traz para o processo de **Picking** (separação de pedidos)?',
            options: ['A) Aumento do volume de embalagens', 'B) Minimização do deslocamento e tempo de busca', 'C) Necessidade de mais empilhadeiras', 'D) Atraso na expedição', 'E) Maior complexidade de registro'],
            correct: 1,
            expl: 'Ao saber a posição exata, o operador minimiza o tempo gasto procurando o item, otimizando o deslocamento e aumentando a produtividade do picking.'
        },
        {
            q: '12. O que são **Blocados** no contexto de armazenagem e endereçamento?',
            options: ['A) Estruturas de estantes porta-paletes', 'B) Empilhamento simples de paletes sem uso de estantes', 'C) Produtos de giro baixíssimo', 'D) Corredores de acesso restrito', 'E) Software de gestão de armazém'],
            correct: 1,
            expl: 'Blocados referem-se ao empilhamento direto de paletes no chão do armazém, sem a necessidade de estruturas de estantes. Nesses casos, o endereço não precisa indicar Nível ou Vão.'
        },
        {
            q: '13. Qual é uma boa prática para a confecção de **etiquetas de endereçamento** em armazéns?',
            options: ['A) Usar cores chamativas e muitas letras', 'B) Aplicar o código de barras de forma ilegível', 'C) Planejamento meticuloso, visibilidade e uso de códigos de barra', 'D) Usar apenas caracteres especiais', 'E) Alterar as etiquetas diariamente'],
            correct: 2,
            expl: 'As etiquetas devem ser planejadas para máxima legibilidade (tamanho adequado, contraste) e posicionamento estratégico, geralmente utilizando códigos de barras para leitura por coletores.'
        },
        {
            q: '14. O endereçamento por **Zoneamento** é a prática de:',
            options: ['A) Armazenar produtos com base em sua data de validade', 'B) Dividir o armazém em áreas específicas (ex: produtos frágeis, produtos pesados)', 'C) Usar apenas endereçamento fixo', 'D) Usar apenas endereçamento dinâmico', 'E) Priorizar apenas o custo do produto'],
            correct: 1,
            expl: 'O zoneamento divide o armazém em zonas lógicas baseadas em características do produto (temperatura, peso, fragilidade, tipo de embalagem), para otimizar a movimentação e segurança.'
        },
        {
            q: '15. Para a utilização de **códigos de barra** ou QR codes em endereçamento, a boa prática é **priorizar a utilização de**:',
            options: ['A) Apenas letras e símbolos', 'B) Números e pares de dígitos, evitando letras', 'C) Barras muito finas e longas', 'D) Códigos longos e complexos', 'E) Corredores ímpares'],
            correct: 1,
            expl: 'Códigos de barra são melhor lidos por coletores quando utilizam apenas números e, preferencialmente, pares de dígitos (ex: 01, 02), para simplificar a codificação digital.'
        }
    ];

    // --- Lógica do Quiz ---
    function renderQuiz() {
        const quizForm = document.getElementById('quizForm');
        quizForm.innerHTML = quizData.map((q, qIndex) => `
            <div class="question-card" id="q-${qIndex}">
                <h4>${q.q}</h4>
                ${q.options.map((opt, oIndex) => `
                    <div class="option">
                        <input type="radio" id="q${qIndex}o${oIndex}" name="question${qIndex}" value="${oIndex}">
                        <label for="q${qIndex}o${oIndex}">${opt}</label>
                    </div>
                `).join('')}
                <div class="feedback" id="feedback-${qIndex}" style="display:none;"></div>
            </div>
        `).join('');
    }

    function checkAnswers() {
        const studentName = document.getElementById('studentName').value.trim();
        if (!studentName) {
            alert('Por favor, preencha seu Nome Completo para registrar a atividade.');
            return;
        }

        let score = 0;
        const feedbackDetails = document.getElementById('feedbackDetails');
        feedbackDetails.innerHTML = '';

        quizData.forEach((q, qIndex) => {
            const selectedOption = document.querySelector(`input[name="question${qIndex}"]:checked`);
            const feedbackEl = document.getElementById(`feedback-${qIndex}`);
            const questionCard = document.getElementById(`q-${qIndex}`);
            const questionText = questionCard.querySelector('h4').textContent;
            
            feedbackEl.style.display = 'block';

            let isCorrect = false;

            if (selectedOption) {
                const selectedIndex = parseInt(selectedOption.value);
                if (selectedIndex === q.correct) {
                    score++;
                    isCorrect = true;
                }
            }

            // Show feedback
            if (isCorrect) {
                const correctOptionText = q.options[q.correct];
                feedbackEl.className = 'feedback correct';
                feedbackEl.innerHTML = `✅ **Correto!** (Resposta: ${correctOptionText}). *${q.expl}*`;
            } else {
                feedbackEl.className = 'feedback incorrect';
                feedbackEl.innerHTML = `❌ **Incorreto ou Não Respondido.** Tente novamente!`;
            }
            
            // Add to PDF details
            feedbackDetails.innerHTML += `
                <div class="question-card">
                    <h4>${questionText}</h4>
                    <p>Sua Resposta: ${selectedOption ? q.options[selectedOption.value] : 'NÃO RESPONDEU'}</p>
                    <p class="${isCorrect ? 'correct' : 'incorrect'}">Status: ${isCorrect ? 'ACERTOU' : 'ERROU'}</p>
                    ${isCorrect ? `<p>Resposta Correta: ${q.options[q.correct]}</p>` : ''}
                </div>
            `;
        });

        // Update Results Section
        const medal = getMedal(score);
        document.getElementById('resName').textContent = studentName;
        document.getElementById('resScore').textContent = score;
        document.getElementById('medal').innerHTML = `${medal.emoji} ${medal.name}`;
        document.getElementById('results').style.display = 'block';
    }

    function getMedal(score) {
        if (score >= 14) return { name: 'Ouro', emoji: '🥇' }; // 14-15
        if (score >= 11) return { name: 'Prata', emoji: '🥈' }; // 11-13
        if (score >= 8) return { name: 'Bronze', emoji: '🥉' };  // 8-10
        return { name: 'Nenhuma', emoji: '😔' };
    }

    // --- Exportação para PDF (CORRIGIDA para conteúdo longo) ---
    function loadScripts(scripts) {
        return Promise.all(scripts.map(src => new Promise((resolve, reject) => {
            if (document.querySelector(`script[src="${src}"]`)) {
                return resolve();
            }
            const s = document.createElement('script');
            s.src = src;
            s.onload = resolve;
            s.onerror = reject;
            document.head.appendChild(s);
        })));
    }

    async function exportToPDF() {
        const studentName = document.getElementById('studentName').value.trim();
        if (!studentName) {
            alert('Por favor, preencha seu Nome Completo antes de exportar.');
            return;
        }

        checkAnswers(); // Garante que o resultado está visível e atualizado
        
        alert('Preparando a exportação... Aguarde.');
        
        try {
            await loadScripts([
                'https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js',
                'https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js'
            ]);

            const area = document.getElementById('activityArea');
            document.getElementById('results').style.display = 'block'; 

            // 1. Captura o elemento HTML completo, garantindo a altura total (scrollHeight)
            const canvas = await html2canvas(area, { 
                scale: 2, 
                useCORS: true, 
                // Estas opções forçam a captura do conteúdo completo, mesmo que não esteja visível
                windowWidth: area.scrollWidth,
                windowHeight: area.scrollHeight,
            });

            const imgData = canvas.toDataURL('image/png');
            const { jsPDF } = window.jspdf;
            
            // 2. Inicializa o PDF no formato A4 padrão
            const pdf = new jsPDF('p', 'pt', 'a4'); // 'p' = portrait, 'pt' = points (unidade), 'a4' = tamanho
            const pdfWidth = pdf.internal.pageSize.getWidth(); // Largura da página A4
            const pdfHeight = pdf.internal.pageSize.getHeight(); // Altura da página A4

            // 3. Calcula o tamanho da imagem na escala do PDF
            const imgHeight = canvas.height * pdfWidth / canvas.width;
            let heightLeft = imgHeight;
            let position = 0;

            // 4. Adiciona a imagem, dividindo em várias páginas se necessário (loop)
            pdf.addImage(imgData, 'PNG', 0, position, pdfWidth, imgHeight);
            heightLeft -= pdfHeight;

            while (heightLeft >= 0) {
                position = heightLeft - imgHeight;
                pdf.addPage();
                pdf.addImage(imgData, 'PNG', 0, position, pdfWidth, imgHeight);
                heightLeft -= pdfHeight;
            }

            pdf.save(`Resultado_Quiz_Enderecamento_${studentName.replace(/ /g, '_')}.pdf`);
            
        } catch (error) {
            console.error('Erro ao gerar PDF:', error);
            alert('Ocorreu um erro ao gerar o PDF. Verifique o console para mais detalhes.');
        }
    }
    // ... restante do código (getMedal, renderQuiz, checkAnswers, resetQuiz) é mantido.

    // --- Inicialização ---
    document.addEventListener('DOMContentLoaded', () => {
        renderQuiz();
        document.getElementById('checkBtn').addEventListener('click', checkAnswers);
        document.getElementById('exportBtn').addEventListener('click', exportToPDF);
        document.getElementById('resetBtn').addEventListener('click', resetQuiz);
    });

</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</body>
</html>
