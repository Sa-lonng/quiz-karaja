# quiz-karaja
jogo de lingua sobre a lingua karja
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz Karajá - Multiplayer</title>
    <style>
        /* === CORES E VARIÁVEIS === */
        :root {
            --cor-fundo: #2c3e50;
            --cor-destaque: #e67e22;
            --cor-primaria: #27ae60;
            --cor-texto: #ecf0f1;
            --cor-erro: #c0392b;
            --cor-fase2: #8e44ad;
            --cor-fase3: #d35400;
            --cor-professor: #9b59b6;
            --cor-aluno: #3498db;
            --cor-ouro: #f1c40f;
            --cor-prata: #bdc3c7;
            --cor-bronze: #cd7f32;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--cor-fundo);
            color: var(--cor-texto);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background-image: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), 
                              url('https://images.unsplash.com/photo-1596423736736-79c585685834?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            padding: 10px;
            line-height: 1.5;
        }

        .container {
            background-color: rgba(255, 255, 255, 0.95);
            color: #333;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            width: 90%;
            max-width: 800px;
            text-align: center;
            border-top: 5px solid var(--cor-destaque);
        }

        h1 { color: var(--cor-fundo); margin-bottom: 0.5rem; font-size: 1.8rem; }
        h2 { color: var(--cor-fundo); margin: 1rem 0; }
        .subtitle { font-style: italic; color: #666; margin-bottom: 1.5rem; }
        .hide { display: none !important; }

        /* === SELETOR DE TIPO DE USUÁRIO === */
        .user-type-selector {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin: 20px 0;
            flex-wrap: wrap;
        }

        .user-type-btn {
            padding: 12px 25px;
            border: 3px solid transparent;
            border-radius: 10px;
            background: #f8f9fa;
            color: #333;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .user-type-btn.professor {
            border-color: var(--cor-professor);
            background: linear-gradient(135deg, #f4ecf7, #e8daef);
        }

        .user-type-btn.aluno {
            border-color: var(--cor-aluno);
            background: linear-gradient(135deg, #ebf5fb, #d6eaf8);
        }

        .user-type-btn.active {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .user-type-btn.professor.active { border-color: var(--cor-professor); }
        .user-type-btn.aluno.active { border-color: var(--cor-aluno); }

        /* === FORMULÁRIOS DE LOGIN === */
        .login-form {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 12px;
            margin: 20px 0;
            border: 2px solid var(--cor-aluno);
        }

        .login-form.professor {
            border-color: var(--cor-professor);
            background: linear-gradient(135deg, #fff, #f4ecf7);
        }

        .login-form input, .login-form select {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        .login-form input:focus, .login-form select:focus {
            outline: none;
            border-color: var(--cor-destaque);
        }

        .login-form .btn {
            margin-top: 15px;
            width: 100%;
        }

        .btn.professor { background-color: var(--cor-professor); }
        .btn.professor:hover { background-color: #7d3c98; }
        
        .btn.aluno { background-color: var(--cor-aluno); }
        .btn.aluno:hover { background-color: #2980b9; }

        .switch-form {
            margin-top: 15px;
            font-size: 0.9rem;
            color: #666;
        }

        .switch-form a {
            color: var(--cor-destaque);
            cursor: pointer;
            text-decoration: none;
            font-weight: bold;
        }

        .switch-form a:hover { text-decoration: underline; }

        /* === BOTÕES GERAIS === */
        .btn {
            background-color: var(--cor-fundo);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            transition: all 0.2s;
            font-weight: 500;
        }

        .btn:hover:not(:disabled) {
            background-color: var(--cor-destaque);
            transform: translateY(-2px);
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        .btn.start-btn { 
            background: linear-gradient(135deg, var(--cor-primaria), #1e8449);
            font-size: 1.2rem;
            padding: 18px;
        }

        .btn.start-btn:hover { 
            background: linear-gradient(135deg, #219150, #196f3d);
        }

        .btn-lg {
            padding: 18px 30px;
            font-size: 1.1rem;
            width: 100%;
            margin: 10px 0;
        }

        /* === LOBBY MULTIPLAYER === */
        .room-info {
            background: linear-gradient(135deg, var(--cor-professor), #7d3c98);
            color: white;
            padding: 20px;
            border-radius: 12px;
            margin: 20px 0;
        }

        .room-code {
            font-size: 2.5rem;
            font-weight: bold;
            letter-spacing: 8px;
            background: rgba(255,255,255,0.2);
            padding: 15px;
            border-radius: 10px;
            margin: 15px 0;
            font-family: monospace;
        }

        .players-list {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 15px;
            margin: 20px 0;
            text-align: left;
            max-height: 250px;
            overflow-y: auto;
        }

        .players-list h4 {
            margin: 0 0 10px 0;
            color: var(--cor-fundo);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .player-item {
            padding: 10px;
            margin: 5px 0;
            background: white;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-left: 4px solid var(--cor-aluno);
        }

        .player-item.teacher {
            border-left-color: var(--cor-professor);
            background: #f4ecf7;
        }

        .player-badge {
            font-size: 0.75rem;
            padding: 3px 10px;
            border-radius: 15px;
            font-weight: bold;
        }

        .badge-teacher { background: var(--cor-professor); color: white; }
        .badge-student { background: var(--cor-aluno); color: white; }
        .badge-ready { background: var(--cor-primaria); color: white; }

        /* === JOIN ROOM === */
        .join-room-form {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 12px;
            margin: 20px 0;
            border: 2px dashed var(--cor-destaque);
        }

        .join-room-form input {
            text-align: center;
            font-size: 1.5rem;
            letter-spacing: 5px;
            text-transform: uppercase;
        }

        /* === QUIZ MULTIPLAYER === */
        .quiz-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 15px;
            background: linear-gradient(135deg, var(--cor-primaria), #1e8449);
            border-radius: 10px;
            margin-bottom: 20px;
            color: white;
            flex-wrap: wrap;
            gap: 10px;
        }

        .quiz-header .phase-badge {
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
            background: rgba(255,255,255,0.2);
        }

        .players-in-game {
            display: flex;
            gap: 5px;
            flex-wrap: wrap;
        }

        .mini-player {
            background: rgba(255,255,255,0.2);
            padding: 3px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 20px;
        }

        .btn-answer {
            background-color: var(--cor-fundo);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            transition: all 0.2s;
            min-height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
        }

        .btn-answer:hover:not(:disabled) {
            background-color: var(--cor-destaque);
            transform: translateY(-2px);
        }

        .btn-answer:disabled {
            opacity: 0.7;
            cursor: not-allowed;
        }

        .btn-answer.correct {
            background-color: var(--cor-primaria) !important;
            animation: pulse 0.5s;
        }

        .btn-answer.wrong {
            background-color: var(--cor-erro) !important;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        /* === FEEDBACK E PROGRESSO === */
        .feedback-box {
            margin-top: 20px;
            padding: 15px;
            background-color: #f8f9fa;
            border-radius: 8px;
            border-left: 5px solid var(--cor-destaque);
            text-align: left;
            display: none;
            font-size: 0.95rem;
        }

        .progress-bar {
            width: 100%;
            height: 10px;
            background: #ecf0f1;
            border-radius: 5px;
            margin: 10px 0;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: var(--cor-primaria);
            width: 0%;
            transition: width 0.3s ease;
        }

        /* === PODIUM FINAL === */
        .podium {
            display: flex;
            justify-content: center;
            align-items: flex-end;
            gap: 15px;
            margin: 30px 0;
            padding: 20px;
            background: linear-gradient(180deg, #fff9e6, #fff);
            border-radius: 15px;
            border: 3px solid var(--cor-ouro);
        }

        .podium-place {
            text-align: center;
            padding: 15px 20px;
            border-radius: 10px;
            min-width: 120px;
            position: relative;
        }

        .podium-place.first {
            background: linear-gradient(135deg, #f1c40f, #f39c12);
            order: 2;
            transform: scale(1.1);
            box-shadow: 0 10px 30px rgba(241, 196, 15, 0.4);
        }

        .podium-place.second {
            background: linear-gradient(135deg, #bdc3c7, #95a5a6);
            order: 1;
        }

        .podium-place.third {
            background: linear-gradient(135deg, #cd7f32, #b9770e);
            order: 3;
        }

        .medal {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }

        .podium-name {
            font-weight: bold;
            font-size: 1.1rem;
            margin: 5px 0;
            color: #333;
        }

        .podium-score {
            font-size: 1.5rem;
            font-weight: bold;
            color: #333;
        }

        .podium-label {
            font-size: 0.85rem;
            opacity: 0.9;
            margin-top: 5px;
        }

        /* === SCORES EM TEMPO REAL === */
        .live-scores {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 15px;
            margin: 20px 0;
            text-align: left;
        }

        .live-scores h4 {
            margin: 0 0 10px 0;
            color: var(--cor-fundo);
        }

        .score-row {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid #eee;
            font-size: 0.95rem;
        }

        .score-row:last-child { border-bottom: none; }
        .score-row.current { 
            background: #e8f8f5; 
            border-radius: 5px;
            padding: 8px 12px;
            margin: 0 -12px;
        }

        /* === RESPONSIVIDADE === */
        @media (max-width: 600px) {
            .btn-grid { grid-template-columns: 1fr; }
            .podium { flex-direction: column; align-items: center; }
            .podium-place { order: unset !important; transform: none !important; width: 100%; }
            .user-type-selector { flex-direction: column; }
            .quiz-header { flex-direction: column; text-align: center; }
        }

        /* === ANIMAÇÕES === */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .animate-in {
            animation: fadeIn 0.4s ease forwards;
        }

        /* === BADGE DE STATUS === */
        .status-badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
            margin-left: 10px;
        }
        .status-waiting { background: #f39c12; color: white; }
        .status-playing { background: var(--cor-primaria); color: white; }
        .status-finished { background: var(--cor-fase2); color: white; }
    </style>
</head>
<body>

    <div class="container">
        <!-- ============ TELA DE SELEÇÃO DE TIPO ============ -->
        <div id="select-type-screen">
            <h1>🌿 Quiz Karajá</h1>
            <p class="subtitle">Modo Multiplayer • Língua Iny Rybè</p>
            
            <p style="margin: 25px 0 15px 0; font-weight: 500;">Quem está jogando?</p>
            
            <div class="user-type-selector">
                <button class="user-type-btn professor" onclick="selectUserType('professor')">
                    👨‍🏫 Sou Professor
                </button>
                <button class="user-type-btn aluno" onclick="selectUserType('aluno')">
                    🎒 Sou Aluno
                </button>
            </div>

            <p style="font-size: 0.85rem; color: #888; margin-top: 25px;">
                📝 O professor cria a sala e controla o jogo.<br>
                Alunos entram com o código da sala para participar.
            </p>
        </div>

        <!-- ============ LOGIN PROFESSOR ============ -->
        <div id="login-professor-screen" class="hide">
            <h1>👨‍🏫 Área do Professor</h1>
            <p class="subtitle">Crie uma sala para sua turma</p>
            
            <div class="login-form professor">
                <input type="text" id="prof-name" placeholder="Seu nome (ex: Prof. Maria)" maxlength="30">
                <input type="text" id="prof-class" placeholder="Nome da turma (ex: 5º Ano A)" maxlength="30">
                <select id="prof-phase">
                    <option value="1">Fase 1: Básico</option>
                    <option value="2">Fase 2: Intermediário</option>
                    <option value="3">Fase 3: Avançado</option>
                </select>
                <button class="btn professor btn-lg" onclick="createRoom()">🚀 Criar Sala de Jogo</button>
            </div>
            
            <p class="switch-form">
                <a onclick="goBack()">← Voltar</a>
            </p>
        </div>

        <!-- ============ LOGIN ALUNO ============ -->
        <div id="login-aluno-screen" class="hide">
            <h1>🎒 Entrar como Aluno</h1>
            <p class="subtitle">Entre na sala do seu professor</p>
            
            <div class="login-form">
                <input type="text" id="student-name" placeholder="Seu nome" maxlength="20">
                
                <div class="join-room-form">
                    <p style="margin: 0 0 10px 0; font-weight: 500;">Código da Sala:</p>
                    <input type="text" id="room-code-input" placeholder="ABC123" maxlength="6" 
                           style="text-transform: uppercase; letter-spacing: 3px;">
                </div>
                
                <button class="btn aluno btn-lg" onclick="joinRoom()">🔗 Entrar na Sala</button>
            </div>
            
            <p class="switch-form">
                <a onclick="goBack()">← Voltar</a>
            </p>
        </div>

        <!-- ============ LOBBY DO PROFESSOR ============ -->
        <div id="lobby-teacher-screen" class="hide">
            <div class="room-info">
                <p style="margin: 0; opacity: 0.9;">📋 Sala: <strong id="lobby-class-name">Turma</strong></p>
                <p style="margin: 5px 0 0 0; font-size: 0.9rem;">Código para alunos: <strong id="lobby-room-code" class="room-code">ABC123</strong></p>
                <p style="margin: 10px 0 0 0; font-size: 0.85rem; opacity: 0.9;">
                    Compartilhe este código com seus alunos para entrarem na sala.
                </p>
            </div>

            <div class="players-list">
                <h4>👥 Participantes (<span id="player-count">1</span>)</h4>
                <div id="players-container">
                    <!-- Jogadores serão adicionados aqui -->
                </div>
            </div>

            <button id="start-game-btn" class="btn start-btn" onclick="startGame()" disabled>
                🎮 Iniciar Jogo (Mín. 2 jogadores)
            </button>
            
            <button class="btn" onclick="copyRoomCode()" style="margin-top: 10px; background: #95a5a6;">
                📋 Copiar Código da Sala
            </button>
            
            <p style="margin-top: 20px; font-size: 0.85rem; color: #666;">
                💡 Dica: Aguarde os alunos entrarem antes de iniciar.
            </p>
        </div>

        <!-- ============ LOBBY DO ALUNO ============ -->
        <div id="lobby-student-screen" class="hide">
            <h2>✅ Você entrou na sala!</h2>
            <p style="margin: 15px 0;">
                <strong>Sala:</strong> <span id="student-class-name">Turma</span><br>
                <strong>Professor:</strong> <span id="student-teacher-name">Prof.</span>
            </p>
            
            <div class="players-list">
                <h4>👥 Na sala (<span id="student-player-count">1</span>)</h4>
                <div id="student-players-container"></div>
            </div>

            <div style="background: #e8f8f5; padding: 15px; border-radius: 10px; margin: 20px 0;">
                <p style="margin: 0; font-weight: 500;">🔄 Aguardando o professor iniciar...</p>
                <p style="margin: 5px 0 0 0; font-size: 0.9rem; color: #666;">
                    Quando o jogo começar, as perguntas aparecerão automaticamente.
                </p>
            </div>

            <button class="btn" onclick="leaveRoom()" style="background: #e74c3c;">
                🚪 Sair da Sala
            </button>
        </div>

        <!-- ============ TELA DO QUIZ ============ -->
        <div id="quiz-screen" class="hide">
            <div class="quiz-header">
                <span class="phase-badge" id="quiz-phase-badge">FASE 1</span>
                <span>👤 <strong id="quiz-player-name">Jogador</strong></span>
                <div class="players-in-game" id="quiz-players-indicator"></div>
            </div>
            
            <div class="progress-bar"><div class="progress-fill" id="progress-fill"></div></div>
            <p id="progress-text" style="font-size:0.9rem; color:#666; margin:5px 0 15px 0;">Questão 1 de 5</p>
            
            <h2 id="question" style="min-height:60px; display:flex; align-items:center; justify-content:center; color:var(--cor-fundo); font-size: 1.3rem;">
                Carregando pergunta...
            </h2>
            
            <div id="answer-buttons" class="btn-grid"></div>
            
            <div id="feedback" class="feedback-box">
                <strong>💡 Sabia que?</strong> <span id="feedback-text"></span>
            </div>

            <!-- Scores em tempo real (visível para todos) -->
            <div class="live-scores">
                <h4>📊 Pontuação em Tempo Real</h4>
                <div id="live-scores-container"></div>
            </div>

            <!-- Controle do professor (só aparece para ele) -->
            <div id="teacher-controls" class="hide" style="margin-top: 20px; padding: 15px; background: #f4ecf7; border-radius: 10px; border: 2px solid var(--cor-professor);">
                <p style="margin: 0 0 10px 0; font-weight: bold; color: var(--cor-professor);">👨‍🏫 Controles do Professor</p>
                <button class="btn professor" onclick="nextQuestionManual()" id="next-q-btn" disabled>
                    ➡️ Avançar para Próxima Pergunta
                </button>
                <p style="margin: 10px 0 0 0; font-size: 0.85rem; color: #666;">
                    Os alunos respondem individualmente. Use este botão para avançar quando todos terminarem.
                </p>
            </div>
        </div>

        <!-- ============ PODIUM FINAL ============ -->
        <div id="podium-screen" class="hide">
            <h2>🏆 Resultados Finais</h2>
            <p class="subtitle">Parabéns a todos os participantes!</p>
            
            <div class="podium">
                <!-- 2º Lugar -->
                <div class="podium-place second" id="podium-2nd">
                    <div class="medal">🥈</div>
                    <div class="podium-name" id="name-2nd">-</div>
                    <div class="podium-score" id="score-2nd">0</div>
                    <div class="podium-label">2º Lugar</div>
                </div>
                
                <!-- 1º Lugar -->
                <div class="podium-place first" id="podium-1st">
                    <div class="medal">🥇</div>
                    <div class="podium-name" id="name-1st">-</div>
                    <div class="podium-score" id="score-1st">0</div>
                    <div class="podium-label">🏆 Campeão</div>
                </div>
                
                <!-- 3º Lugar -->
                <div class="podium-place third" id="podium-3rd">
                    <div class="medal">🥉</div>
                    <div class="podium-name" id="name-3rd">-</div>
                    <div class="podium-score" id="score-3rd">0</div>
                    <div class="podium-label">3º Lugar</div>
                </div>
            </div>

            <!-- Lista completa de participantes -->
            <div style="background: #f8f9fa; padding: 15px; border-radius: 10px; margin: 20px 0; text-align: left;">
                <h4 style="margin: 0 0 10px 0; color: var(--cor-fundo);">📋 Todos os Participantes</h4>
                <div id="full-ranking"></div>
            </div>

            <div style="margin: 25px 0;">
                <p id="final-message" style="font-weight: 500; margin-bottom: 15px;"></p>
                
                <!-- Botões diferentes para professor e aluno -->
                <div id="teacher-end-buttons">
                    <button class="btn start-btn" onclick="createNewRoom()">🔄 Criar Nova Sala</button>
                    <button class="btn" onclick="returnToSelectType()" style="background: #95a5a6; margin-top: 10px;">🏠 Sair</button>
                </div>
                
                <div id="student-end-buttons" class="hide">
                    <button class="btn aluno" onclick="returnToSelectType()">🏠 Voltar ao Início</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        /* ==========================================
           BANCO DE PERGUNTAS (3 FASES)
           ========================================== */
        const questionsDB = {
            1: [
                {
                    question: "Como se diz 'Olá' em Karajá?",
                    answers: [
                        { text: "awire", correct: true },
                        { text: "Tupi", correct: false },
                        { text: "iny", correct: false },
                        { text: "Yby", correct: false }
                    ],
                    feedback: "'Awire' é o cumprimento padrão. 'Iny' significa 'nós' ou 'povo'."
                },
                {
                    question: "O que significa 'bera' na língua Karajá?",
                    answers: [
                        { text: "Sol", correct: false },
                        { text: "Fogo", correct: false },
                        { text: "Água / Rio", correct: true },
                        { text: "Peixe", correct: false }
                    ],
                    feedback: "'Bera' significa água ou rio — essencial para o povo que vive às margens do Araguaia."
                },
                {
                    question: "Como se diz 'Peixe' em Karajá?",
                    answers: [
                        { text: "Pira", correct: false },
                        { text: "kutura", correct: true },
                        { text: "Ybyra", correct: false },
                        { text: "Kara", correct: false }
                    ],
                    feedback: "'Kutura' é peixe. O Aruanã tem importância cultural nas festas Hetohoky."
                },
                {
                    question: "Qual é o nome que os Karajá usam para se referirem a si mesmos?",
                    answers: [
                        { text: "Iny", correct: true },
                        { text: "Karajá", correct: false },
                        { text: "Xambioá", correct: false },
                        { text: "Javaé", correct: false }
                    ],
                    feedback: "Eles se autodenominam 'Iny' (nós, o povo). 'Karajá' é um termo de origem Tupi."
                },
                {
                    question: "O que significa 'waha' e 'madi'?",
                    answers: [
                        { text: "Dia e Noite", correct: false },
                        { text: "Grande e Pequeno", correct: false },
                        { text: "Pai e Mãe", correct: true },
                        { text: "Céu e Terra", correct: false }
                    ],
                    feedback: "Em Karajá, 'waha' = pai e 'madi' = mãe. A língua marca gênero com sufixos!"
                }
            ],
            2: [
                {
                    question: "Como se diz 'Eu vou' em Karajá? (Verbo 'ir')",
                    answers: [
                        { text: "dè-hã", correct: true },
                        { text: "ina-hã", correct: false },
                        { text: "re-hã", correct: false },
                        { text: "wa-hã", correct: false }
                    ],
                    feedback: "'Dè-hã' = eu vou. Prefixos pessoais: dè- (eu), re- (você), ina- (nós)."
                },
                {
                    question: "Qual palavra significa 'casa' ou 'aldeia'?",
                    answers: [
                        { text: "õka", correct: true },
                        { text: "yby", correct: false },
                        { text: "kara", correct: false },
                        { text: "bera", correct: false }
                    ],
                    feedback: "'Õka' significa casa/aldeia. É o espaço central da vida comunitária Karajá."
                },
                {
                    question: "Como se diz 'Sol' em Karajá?",
                    answers: [
                        { text: "txi", correct: true },
                        { text: "jaci", correct: false },
                        { text: "guará", correct: false },
                        { text: "bera", correct: false }
                    ],
                    feedback: "'Txi' é o sol. Na cosmologia Karajá, o sol tem papel importante nos mitos de origem."
                },
                {
                    question: "Qual é o plural de 'kutura' (peixe)?",
                    answers: [
                        { text: "kutura-ra", correct: true },
                        { text: "kutura-ty", correct: false },
                        { text: "kutura-iny", correct: false },
                        { text: "kutura-wera", correct: false }
                    ],
                    feedback: "Em Karajá, um marcador de plural é o sufixo '-ra': kutura → kutura-ra (peixes)."
                },
                {
                    question: "O que significa a expressão 'Iny rybè'?",
                    answers: [
                        { text: "Rio grande", correct: false },
                        { text: "Língua do povo / Nossa fala", correct: true },
                        { text: "Casa de reza", correct: false },
                        { text: "Festa do milho", correct: false }
                    ],
                    feedback: "'Iny rybè' = 'nossa língua'. É assim que os Karajá chamam seu idioma nativo."
                }
            ],
            3: [
                {
                    question: "Na mitologia Karajá, quem é 'Berohokỹ'?",
                    answers: [
                        { text: "O deus do trovão", correct: false },
                        { text: "O herói criador que ensinou a cultura", correct: true },
                        { text: "O espírito da floresta", correct: false },
                        { text: "A mãe das águas", correct: false }
                    ],
                    feedback: "Berohokỹ é o herói cultural que ensinou aos Karajá a pesca, agricultura e rituais."
                },
                {
                    question: "Como se diz o número 'um' em Karajá?",
                    answers: [
                        { text: "ĩkõre", correct: true },
                        { text: "mokõi", correct: false },
                        { text: "moãhỹ", correct: false },
                        { text: "ỹrakỹ", correct: false }
                    ],
                    feedback: "'Ĩkõre' = um. O sistema numeral Karajá é baseado em contagem corporal e contextual."
                },
                {
                    question: "Qual som NÃO existe na fonética Karajá?",
                    answers: [
                        { text: "Nasalização (ã, õ)", correct: false },
                        { text: "Consoante 'R' forte como em 'carro'", correct: true },
                        { text: "Vogais longas", correct: false },
                        { text: "Glotalização", correct: false }
                    ],
                    feedback: "O Karajá não possui o 'R' retroflexo forte do português. Sua fonética é rica em nasais e tons."
                },
                {
                    question: "O que é o 'Hetohoky' na cultura Karajá?",
                    answers: [
                        { text: "Uma dança de guerra", correct: false },
                        { text: "Ritual de iniciação masculina com pinturas corporais", correct: true },
                        { text: "Festa da colheita do milho", correct: false },
                        { text: "Cerimônia fúnebre", correct: false }
                    ],
                    feedback: "Hetohoky é o ritual de iniciação onde jovens recebem pinturas de jenipapo e aprendem tradições."
                },
                {
                    question: "Qual destas palavras Karajá refere-se a 'estrela'?",
                    answers: [
                        { text: "txi", correct: false },
                        { text: "bera", correct: false },
                        { text: "ỹwã", correct: true },
                        { text: "kute", correct: false }
                    ],
                    feedback: "'Ỹwã' significa estrela. A astronomia tradicional Karajá orienta pesca, plantio e navegação no Araguaia."
                }
            ]
        };

        /* ==========================================
           ESTADO GLOBAL DO JOGO
           ========================================== */
        let currentUserType = null; // 'professor' ou 'aluno'
        let currentUser = null; // {name, type, id}
        let currentRoom = null; // {code, teacher, className, phase, players, gameState}
        let gameQuestions = [];
        let currentQuestionIndex = 0;
        let playerScores = {}; // {playerId: score}
        let playerAnswers = {}; // {playerId: {questionIndex: answerIndex}}
        let gameInterval = null;

        /* ==========================================
           FUNÇÕES DE NAVEGAÇÃO
           ========================================== */
        function showScreen(screenId) {
            document.querySelectorAll('.container > div').forEach(div => {
                div.classList.add('hide');
            });
            document.getElementById(screenId).classList.remove('hide');
        }

        function goBack() {
            showScreen('select-type-screen');
            currentUserType = null;
            currentUser = null;
            currentRoom = null;
        }

        function selectUserType(type) {
            currentUserType = type;
            document.querySelectorAll('.user-type-btn').forEach(btn => btn.classList.remove('active'));
            event.currentTarget.classList.add('active');
            
            if (type === 'professor') {
                showScreen('login-professor-screen');
            } else {
                showScreen('login-aluno-screen');
            }
        }

        /* ==========================================
           SISTEMA DE SALAS (SIMULADO)
           ========================================== */
        function generateRoomCode() {
            const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
            let code = '';
            for (let i = 0; i < 6; i++) {
                code += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return code;
        }

        function getRooms() {
            return JSON.parse(localStorage.getItem('karaja_rooms') || '{}');
        }

        function saveRooms(rooms) {
            localStorage.setItem('karaja_rooms', JSON.stringify(rooms));
        }

        function createRoom() {
            const name = document.getElementById('prof-name').value.trim();
            const className = document.getElementById('prof-class').value.trim();
            const phase = document.getElementById('prof-phase').value;

            if (!name || !className) {
                alert('⚠️ Preencha seu nome e o nome da turma!');
                return;
            }

            const roomCode = generateRoomCode();
            const rooms = getRooms();
            
            currentRoom = {
                code: roomCode,
                teacher: { name: name, id: 'teacher_' + Date.now() },
                className: className,
                phase: parseInt(phase),
                createdAt: new Date().toISOString(),
                players: [],
                gameState: 'waiting', // waiting, playing, finished
                currentQuestion: 0
            };
            
            // Adicionar professor como jogador
            currentRoom.players.push({
                id: currentRoom.teacher.id,
                name: name,
                type: 'professor',
                score: 0,
                ready: true
            });
            
            rooms[roomCode] = currentRoom;
            saveRooms(rooms);
            
            currentUser = { ...currentRoom.teacher, type: 'professor' };
            playerScores[currentUser.id] = 0;
            
            // Atualizar UI do lobby
            document.getElementById('lobby-class-name').textContent = className;
            document.getElementById('lobby-room-code').textContent = roomCode;
            updatePlayersList();
            
            showScreen('lobby-teacher-screen');
            
            // Simular "escuta" de novos jogadores (polling)
            startRoomPolling();
        }

        function joinRoom() {
            const name = document.getElementById('student-name').value.trim();
            const code = document.getElementById('room-code-input').value.trim().toUpperCase();
            
            if (!name || !code) {
                alert('⚠️ Preencha seu nome e o código da sala!');
                return;
            }
            
            const rooms = getRooms();
            const room = rooms[code];
            
            if (!room) {
                alert('❌ Sala não encontrada! Verifique o código.');
                return;
            }
            
            if (room.gameState !== 'waiting') {
                alert('🔒 Esta sala já está em jogo ou finalizada.');
                return;
            }
            
            // Verificar se nome já existe na sala
            if (room.players.some(p => p.name.toLowerCase() === name.toLowerCase())) {
                alert('⚠️ Já existe um jogador com este nome na sala. Escolha outro.');
                return;
            }
            
            // Criar jogador aluno
            const studentId = 'student_' + Date.now() + '_' + Math.random().toString(36).substr(2, 5);
            const newPlayer = {
                id: studentId,
                name: name,
                type: 'aluno',
                score: 0,
                ready: true
            };
            
            room.players.push(newPlayer);
            rooms[code] = room;
            saveRooms(rooms);
            
            currentUser = { id: studentId, name: name, type: 'aluno' };
            currentRoom = room;
            playerScores[studentId] = 0;
            
            // Atualizar UI
            document.getElementById('student-class-name').textContent = room.className;
            document.getElementById('student-teacher-name').textContent = room.teacher.name;
            updateStudentPlayersList();
            
            showScreen('lobby-student-screen');
            
            // Polling para atualizações
            startStudentPolling();
        }

        function leaveRoom() {
            if (!currentRoom || !currentUser) return;
            
            const rooms = getRooms();
            const room = rooms[currentRoom.code];
            
            if (room) {
                room.players = room.players.filter(p => p.id !== currentUser.id);
                
                // Se não houver mais jogadores, remover sala
                if (room.players.length <= 1 && currentUserType !== 'professor') {
                    delete rooms[currentRoom.code];
                } else {
                    rooms[currentRoom.code] = room;
                }
                saveRooms(rooms);
            }
            
            goBack();
        }

        function copyRoomCode() {
            const code = document.getElementById('lobby-room-code').textContent;
            navigator.clipboard.writeText(code).then(() => {
                alert('📋 Código copiado: ' + code);
            });
        }

        /* ==========================================
           POLLING PARA MULTIPLAYER (SIMULAÇÃO)
           ========================================== */
        function startRoomPolling() {
            // Atualiza lista de jogadores a cada 2 segundos
            if (gameInterval) clearInterval(gameInterval);
            gameInterval = setInterval(() => {
                if (!currentRoom) return;
                
                const rooms = getRooms();
                const room = rooms[currentRoom.code];
                
                if (room) {
                    currentRoom = room;
                    updatePlayersList();
                    
                    // Verificar se professor iniciou o jogo
                    if (room.gameState === 'playing' && currentUserType === 'professor') {
                        startQuizForTeacher();
                    }
                }
            }, 2000);
        }

        function startStudentPolling() {
            if (gameInterval) clearInterval(gameInterval);
            gameInterval = setInterval(() => {
                if (!currentRoom) return;
                
                const rooms = getRooms();
                const room = rooms[currentRoom.code];
                
                if (room) {
                    currentRoom = room;
                    updateStudentPlayersList();
                    
                    // Se jogo iniciou, carregar quiz
                    if (room.gameState === 'playing') {
                        startQuizForStudent();
                    }
                    
                    // Se jogo finalizou, mostrar podium
                    if (room.gameState === 'finished') {
                        showPodium(room);
                    }
                }
            }, 2000);
        }

        /* ==========================================
           ATUALIZAÇÃO DE LISTAS DE JOGADORES
           ========================================== */
        function updatePlayersList() {
            if (!currentRoom) return;
            
            const container = document.getElementById('players-container');
            document.getElementById('player-count').textContent = currentRoom.players.length;
            
            container.innerHTML = currentRoom.players.map(player => `
                <div class="player-item ${player.type === 'professor' ? 'teacher' : ''}">
                    <div>
                        <strong>${player.name}</strong>
                        <span class="player-badge ${player.type === 'professor' ? 'badge-teacher' : 'badge-student'}">
                            ${player.type === 'professor' ? '👨‍🏫 Prof' : '🎒 Aluno'}
                        </span>
                    </div>
                    ${player.ready ? '<span class="player-badge badge-ready">✅ Pronto</span>' : ''}
                </div>
            `).join('');
            
            // Habilitar botão de iniciar se houver 2+ jogadores
            document.getElementById('start-game-btn').disabled = currentRoom.players.length < 2;
        }

        function updateStudentPlayersList() {
            if (!currentRoom) return;
            
            const container = document.getElementById('student-players-container');
            document.getElementById('student-player-count').textContent = currentRoom.players.length;
            
            container.innerHTML = currentRoom.players.map(player => `
                <div class="player-item ${player.type === 'professor' ? 'teacher' : ''}">
                    <div>
                        <strong>${player.name}</strong>
                        ${player.type === 'professor' ? '<span class="player-badge badge-teacher">👨‍🏫 Professor</span>' : ''}
                    </div>
                    ${player.ready ? '✅' : ''}
                </div>
            `).join('');
        }

        /* ==========================================
           CONTROLE DO JOGO
           ========================================== */
        function startGame() {
            if (!currentRoom || currentUserType !== 'professor') return;
            
            const rooms = getRooms();
            const room = rooms[currentRoom.code];
            
            room.gameState = 'playing';
            room.currentQuestion = 0;
            room.questions = [...questionsDB[room.phase]]; // Copiar perguntas da fase
            
            // Resetar scores
            room.players.forEach(p => {
                p.score = 0;
                playerScores[p.id] = 0;
            });
            
            rooms[currentRoom.code] = room;
            saveRooms(rooms);
            currentRoom = room;
            
            // Para o professor, iniciar quiz imediatamente
            startQuizForTeacher();
        }

        function startQuizForTeacher() {
            if (gameInterval) clearInterval(gameInterval);
            
            gameQuestions = currentRoom.questions;
            currentQuestionIndex = 0;
            
            // Atualizar UI
            document.getElementById('quiz-phase-badge').textContent = `FASE ${currentRoom.phase}`;
            document.getElementById('quiz-phase-badge').style.background = 
                currentRoom.phase === 1 ? 'var(--cor-primaria)' : 
                currentRoom.phase === 2 ? 'var(--cor-fase2)' : 'var(--cor-fase3)';
            
            document.getElementById('quiz-player-name').textContent = currentUser.name;
            document.getElementById('teacher-controls').classList.remove('hide');
            
            updateQuizPlayersIndicator();
            showScreen('quiz-screen');
            loadQuestion();
        }

        function startQuizForStudent() {
            if (gameInterval) clearInterval(gameInterval);
            
            // Carregar perguntas da fase (mesmas para todos)
            gameQuestions = questionsDB[currentRoom.phase];
            currentQuestionIndex = 0;
            
            // Atualizar UI
            document.getElementById('quiz-phase-badge').textContent = `FASE ${currentRoom.phase}`;
            document.getElementById('quiz-phase-badge').style.background = 
                currentRoom.phase === 1 ? 'var(--cor-primaria)' : 
                currentRoom.phase === 2 ? 'var(--cor-fase2)' : 'var(--cor-fase3)';
            
            document.getElementById('quiz-player-name').textContent = currentUser.name;
            document.getElementById('teacher-controls').classList.add('hide'); // Aluno não vê controles
            
            updateQuizPlayersIndicator();
            showScreen('quiz-screen');
            loadQuestion();
        }

        function updateQuizPlayersIndicator() {
            const container = document.getElementById('quiz-players-indicator');
            container.innerHTML = currentRoom.players.slice(0, 4).map(p => 
                `<span class="mini-player">${p.name.split(' ')[0]}</span>`
            ).join('');
            
            if (currentRoom.players.length > 4) {
                container.innerHTML += `<span class="mini-player">+${currentRoom.players.length - 4}</span>`;
            }
        }

        function loadQuestion() {
            if (currentQuestionIndex >= gameQuestions.length) {
                endGame();
                return;
            }
            
            const question = gameQuestions[currentQuestionIndex];
            document.getElementById('question').textContent = question.question;
            document.getElementById('progress-text').textContent = 
                `Questão ${currentQuestionIndex + 1} de ${gameQuestions.length}`;
            document.getElementById('progress-fill').style.width = 
                `${((currentQuestionIndex) / gameQuestions.length) * 100}%`;
            
            // Botões de resposta
            const answersContainer = document.getElementById('answer-buttons');
            answersContainer.innerHTML = '';
            
            question.answers.forEach((answer, index) => {
                const btn = document.createElement('button');
                btn.textContent = answer.text;
                btn.className = 'btn btn-answer';
                btn.onclick = () => selectAnswer(index, answer.correct, question.feedback);
                answersContainer.appendChild(btn);
            });
            
            document.getElementById('feedback').style.display = 'none';
            updateLiveScores();
            
            // Professor pode avançar manualmente
            document.getElementById('next-q-btn').disabled = false;
        }

        function selectAnswer(answerIndex, isCorrect, feedback) {
            // Desabilitar botões
            document.querySelectorAll('.btn-answer').forEach((btn, idx) => {
                btn.disabled = true;
                if (gameQuestions[currentQuestionIndex].answers[idx].correct) {
                    btn.classList.add('correct');
                } else if (idx === answerIndex) {
                    btn.classList.add('wrong');
                }
            });
            
            // Atualizar score se correto
            if (isCorrect) {
                playerScores[currentUser.id] = (playerScores[currentUser.id] || 0) + 1;
                
                // Atualizar no "servidor"
                const rooms = getRooms();
                const room = rooms[currentRoom.code];
                const player = room.players.find(p => p.id === currentUser.id);
                if (player) {
                    player.score = playerScores[currentUser.id];
                    rooms[currentRoom.code] = room;
                    saveRooms(rooms);
                }
            }
            
            // Mostrar feedback
            document.getElementById('feedback-text').textContent = feedback;
            document.getElementById('feedback').style.display = 'block';
            
            updateLiveScores();
        }

        function nextQuestionManual() {
            if (currentUserType !== 'professor') return;
            
            currentQuestionIndex++;
            
            // Atualizar no "servidor"
            const rooms = getRooms();
            const room = rooms[currentRoom.code];
            if (room) {
                room.currentQuestion = currentQuestionIndex;
                rooms[currentRoom.code] = room;
                saveRooms(rooms);
            }
            
            loadQuestion();
        }

        function updateLiveScores() {
            const container = document.getElementById('live-scores-container');
            
            // Ordenar jogadores por score
            const sorted = Object.entries(playerScores)
                .map(([id, score]) => {
                    const player = currentRoom.players.find(p => p.id === id);
                    return { name: player?.name || 'Desconhecido', score, id };
                })
                .sort((a, b) => b.score - a.score);
            
            container.innerHTML = sorted.map((player, index) => `
                <div class="score-row ${player.id === currentUser.id ? 'current' : ''}">
                    <span>${index + 1}º ${player.name} ${player.id === currentUser.id ? '(você)' : ''}</span>
                    <strong>${player.score}</strong>
                </div>
            `).join('');
        }

        function endGame() {
            if (gameInterval) clearInterval(gameInterval);
            
            // Atualizar estado da sala para "finished"
            const rooms = getRooms();
            const room = rooms[currentRoom.code];
            if (room) {
                room.gameState = 'finished';
                
                // Atualizar scores finais dos jogadores
                room.players.forEach(p => {
                    p.score = playerScores[p.id] || 0;
                });
                
                rooms[currentRoom.code] = room;
                saveRooms(rooms);
            }
            
            showPodium(room);
        }

        function showPodium(room) {
            if (gameInterval) clearInterval(gameInterval);
            
            // Ordenar jogadores por score para o podium
            const sorted = [...room.players].sort((a, b) => b.score - a.score);
            
            // Preencher podium (top 3)
            const podiumData = [
                { id: '1st', player: sorted[0] },
                { id: '2nd', player: sorted[1] },
                { id: '3rd', player: sorted[2] }
            ];
            
            podiumData.forEach(({id, player}) => {
                if (player) {
                    document.getElementById(`name-${id}`).textContent = player.name;
                    document.getElementById(`score-${id}`).textContent = `${player.score}/5`;
                    document.getElementById(`podium-${id}`).style.opacity = '1';
                } else {
                    document.getElementById(`name-${id}`).textContent = '-';
                    document.getElementById(`score-${id}`).textContent = '0';
                }
            });
            
            // Lista completa de ranking
            const fullRanking = document.getElementById('full-ranking');
            fullRanking.innerHTML = sorted.map((player, index) => `
                <div class="score-row" style="padding: 10px 0; ${index < 3 ? 'font-weight: bold;' : ''}">
                    <span>
                        ${index + 1}º ${player.name} 
                        ${index === 0 ? '🥇' : index === 1 ? '🥈' : index === 2 ? '🥉' : ''}
                        ${player.type === 'professor' ? '👨‍🏫' : ''}
                    </span>
                    <strong>${player.score}/5</strong>
                </div>
            `).join('');
            
            // Mensagem final
            const champion = sorted[0];
            document.getElementById('final-message').textContent = 
                `🎉 Parabéns, ${champion?.name || 'Campeão'}! Você acertou ${champion?.score || 0} de 5 perguntas.`;
            
            // Mostrar botões apropriados
            if (currentUserType === 'professor') {
                document.getElementById('teacher-end-buttons').classList.remove('hide');
                document.getElementById('student-end-buttons').classList.add('hide');
            } else {
                document.getElementById('teacher-end-buttons').classList.add('hide');
                document.getElementById('student-end-buttons').classList.remove('hide');
            }
            
            showScreen('podium-screen');
        }

        function createNewRoom() {
            if (currentUserType === 'professor' && currentRoom) {
                const rooms = getRooms();
                delete rooms[currentRoom.code];
                saveRooms(rooms);
            }
            currentRoom = null;
            showScreen('login-professor-screen');
        }

        function returnToSelectType() {
            if (currentRoom) {
                const rooms = getRooms();
                if (rooms[currentRoom.code]) {
                    delete rooms[currentRoom.code];
                    saveRooms(rooms);
                }
            }
            goBack();
        }

        /* ==========================================
           INICIALIZAÇÃO
           ========================================== */
        document.addEventListener('DOMContentLoaded', () => {
            // Limpar salas antigas (mais de 24h) ao carregar
            const rooms = getRooms();
            const now = new Date();
            Object.keys(rooms).forEach(code => {
                const roomDate = new Date(rooms[code].createdAt);
                if ((now - roomDate) > 24 * 60 * 60 * 1000) {
                    delete rooms[code];
                }
            });
            saveRooms(rooms);
        });
    </script>
</body>
</html>
