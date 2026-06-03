# Look-5-U1-Game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Postal Vocabulary Game - SYLA</title>
    <style>
        :root {
            --primary-blue: #3498db;
            --dark-navy: #1b2a4a;
            --accent-yellow: #f1c40f;
            --light-bg: #f8f9fa;
            --success-green: #2ecc71;
            --error-red: #e74c3c;
        }

        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--light-bg);
            color: var(--dark-navy);
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        header {
            text-align: center;
            margin-bottom: 25px;
            width: 100%;
            max-width: 800px;
        }

        .logo {
            max-width: 320px;
            height: auto;
            margin-bottom: 15px;
        }

        h1 {
            font-size: 1.8rem;
            color: var(--dark-navy);
            margin-bottom: 10px;
        }

        .nav-tabs {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-bottom: 25px;
        }

        .tab-btn {
            background-color: #ddd;
            border: none;
            padding: 10px 20px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 25px;
            transition: all 0.3s ease;
            color: var(--dark-navy);
        }

        .tab-btn.active {
            background-color: var(--primary-blue);
            color: white;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .game-container {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.05);
            width: 100%;
            max-width: 800px;
            min-height: 400px;
            position: relative;
        }

        .game-panel {
            display: none;
        }

        .game-panel.active {
            display: block;
        }

        /* --- Matching Game Layout --- */
        .matching-instructions {
            margin-bottom: 20px;
            font-style: italic;
            text-align: center;
            color: #666;
        }

        .columns-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
        }

        .column {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .draggable, .dropzone {
            padding: 15px;
            background: #f1f3f5;
            border: 2px solid #e9ecef;
            border-radius: 8px;
            font-size: 0.95rem;
            min-height: 54px;
            display: flex;
            align-items: center;
            transition: all 0.2s ease;
        }

        .draggable {
            cursor: grab;
            background: white;
            border-color: var(--primary-blue);
            color: var(--dark-navy);
            font-weight: 600;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        .draggable:active {
            cursor: grabbing;
        }

        .draggable.dragging {
            opacity: 0.4;
        }

        .dropzone {
            border: 2px dashed #cbd5e1;
            justify-content: space-between;
        }

        .dropzone.drag-over {
            background: #e3faf2;
            border-color: var(--success-green);
        }

        .dropzone.correct {
            background-color: #d4edda;
            border-color: var(--success-green);
            color: #155724;
        }

        /* --- Scramble Game Layout --- */
        .scramble-prompt {
            font-size: 1.1rem;
            margin-bottom: 15px;
            text-align: center;
            font-weight: bold;
        }

        .scramble-hint {
            font-size: 0.95rem;
            color: #666;
            text-align: center;
            margin-bottom: 25px;
            background: #f8f9fa;
            padding: 10px;
            border-radius: 5px;
            border-left: 4px solid var(--accent-yellow);
        }

        .word-pool {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
            margin-bottom: 25px;
            min-height: 50px;
        }

        .scramble-word {
            background: white;
            border: 2px solid var(--primary-blue);
            padding: 10px 18px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: 600;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            transition: all 0.2s ease;
        }

        .scramble-word:hover {
            transform: translateY(-2px);
            background-color: #edf2f7;
        }

        .scramble-word.used {
            opacity: 0.3;
            pointer-events: none;
        }

        .answer-zone {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
            align-items: center;
            border-bottom: 3px dashed var(--dark-navy);
            min-height: 60px;
            padding-bottom: 10px;
            margin-bottom: 25px;
        }

        .answer-word {
            background: var(--dark-navy);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            cursor: pointer;
            animation: popIn 0.2s ease;
        }

        @keyframes popIn {
            0% { transform: scale(0.8); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        .scramble-controls {
            display: flex;
            justify-content: center;
            gap: 15px;
        }

        .btn {
            padding: 12px 25px;
            font-size: 1rem;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: background 0.2s;
        }

        .btn-check { background-color: var(--primary-blue); color: white; }
        .btn-check:hover { background-color: #2980b9; }
        .btn-clear { background-color: #95a5a6; color: white; }
        .btn-clear:hover { background-color: #7f8c8d; }

        .feedback-message {
            text-align: center;
            font-size: 1.2rem;
            font-weight: bold;
            margin-top: 20px;
            height: 30px;
        }

        /* --- Win Overlay Screen --- */
        .win-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.96);
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border-radius: 15px;
            z-index: 10;
            text-align: center;
            padding: 20px;
        }

        .win-screen.active {
            display: flex;
        }

        .win-screen h2 {
            font-size: 2.5rem;
            color: var(--success-green);
            margin-bottom: 15px;
        }

        .win-screen p {
            font-size: 1.2rem;
            margin-bottom: 25px;
        }

        .btn-restart {
            background-color: var(--accent-yellow);
            color: var(--dark-navy);
            font-size: 1.2rem;
        }
        .btn-restart:hover {
            background-color: #e6b800;
        }

        /* Responsive Mobile Tweak */
        @media (max-width: 600px) {
            .columns-container {
                grid-template-columns: 1fr;
            }
            .dropzone {
                flex-direction: column;
                gap: 10px;
                align-items: stretch;
            }
        }
    </style>
</head>
<body>

    <header>
        <img src="1._Logo_long-tranparent.png" alt="Sers Yeung Language Academy Logo" class="logo">
        <h1>Postal Vocabulary Challenge</h1>
    </header>

    <div class="nav-tabs">
        <button class="tab-btn active" onclick="switchGame('matching')">1. Word Matching</button>
        <button class="tab-btn" onclick="switchGame('scramble')">2. Sentence Scrambler</button>
    </div>

    <div class="game-container">
        
        <div class="win-screen" id="winScreen">
            <h2>🎉 Fantastic Job! 🎉</h2>
            <p>You have mastered all the postal service words!</p>
            <button class="btn btn-restart" onclick="restartCurrentGame()">Play Again 🔄</button>
        </div>

        <div id="matchingPanel" class="game-panel active">
            <p class="matching-instructions">Drag the correct vocabulary words from the left and drop them into their definitions on the right!</p>
            <div class="columns-container">
                <div class="column" id="wordsColumn">
                    </div>
                <div class="column" id="definitionsColumn">
                    </div>
            </div>
        </div>

        <div id="scramblePanel" class="game-panel">
            <div class="scramble-prompt">Unscramble the sentence below:</div>
            <div class="scramble-hint" id="scrambleHint">Hint will show here...</div>
            
            <div class="answer-zone" id="answerZone">
                </div>

            <div class="word-pool" id="wordPool">
                </div>

            <div class="scramble-controls">
                <button class="btn btn-clear" onclick="clearScrambleAnswer()">Clear</button>
                <button class="btn btn-check" onclick="checkScrambleAnswer()">Check Answer</button>
            </div>
            <div class="feedback-message" id="scrambleFeedback"></div>
        </div>

    </div>

    <script>
        /*************************************************************
         * TARGET LANGUAGE VOCABULARY DATA
         * Easily add, modify, or translate items here.
         *************************************************************/
        const vocabularyData = [
            { word: "Envelope", definition: "A paper cover for a letter." },
            { word: "Letter", definition: "A message written on paper." },
            { word: "Post", definition: "To send a letter." },
            { word: "Postbox", definition: "A box for letters." },
            { word: "Postcard", definition: "A card you can write on and send." },
            { word: "Post Office", definition: "A place where people send letters." },
            { word: "Stamp", definition: "A small sticker for sending a letter." }
        ];

        // Sentence Scrambler sentences corresponding to the words
        const scrambleData = [
            { hint: "Envelope: A paper cover for a letter.", sentence: "Put the letter inside the clean envelope." },
            { hint: "Letter: A message written on paper.", sentence: "I am writing a long letter to my grandmother." },
            { hint: "Post: To send a letter.", sentence: "Can you post this package for me today?" },
            { hint: "Postbox: A box for letters.", sentence: "He dropped his postcards into the red postbox." },
            { hint: "Postcard: A card you can write on and send.", sentence: "She sent a beautiful postcard from her vacation." },
            { hint: "Post Office: A place where people send letters.", sentence: "The post office closes at five o'clock." },
            { hint: "Stamp: A small sticker for sending a letter.", sentence: "Do not forget to buy a stamp for the envelope." }
        ];

        let currentScrambleIndex = 0;
        let selectedScrambleWords = [];

        // Game State Switcher
        function switchGame(gameType) {
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelectorAll('.game-panel').forEach(panel => panel.classList.remove('active'));
            document.getElementById('winScreen').classList.remove('active');

            if (gameType === 'matching') {
                document.querySelector('.tab-btn:nth-child(1)').classList.add('active');
                document.getElementById('matchingPanel').classList.add('active');
                initMatchingGame();
            } else {
                document.querySelector('.tab-btn:nth-child(2)').classList.add('active');
                document.getElementById('scramblePanel').classList.add('active');
                currentScrambleIndex = 0;
                initScrambleRound();
            }
        }

        // Helper function to shuffle arrays
        function shuffle(array) {
            return array.sort(() => Math.random() - 0.5);
        }

        /*************************************************************
         * GAME 1: DRAG AND DROP MATCHING
         *************************************************************/
        function initMatchingGame() {
            const wordsCol = document.getElementById('wordsColumn');
            const defsCol = document.getElementById('definitionsColumn');
            
            wordsCol.innerHTML = '';
            defsCol.innerHTML = '';

            // Generate words items shuffled
            const shuffledWords = shuffle([...vocabularyData]);
            shuffledWords.forEach(item => {
                const wordEl = document.createElement('div');
                wordEl.classList.add('draggable');
                wordEl.setAttribute('draggable', 'true');
                wordEl.innerText = item.word;
                wordEl.id = `word-${item.word.replace(/\s+/g, '-')}`;
                
                wordEl.addEventListener('dragstart', dragStart);
                wordEl.addEventListener('dragend', dragEnd);
                
                wordsCol.appendChild(wordEl);
            });

            // Generate definitions items shuffled
            const shuffledDefs = shuffle([...vocabularyData]);
            shuffledDefs.forEach(item => {
                const defEl = document.createElement('div');
                defEl.classList.add('dropzone');
                defEl.dataset.match = item.word;
                defEl.innerHTML = `<span>${item.definition}</span>`;
                
                defEl.addEventListener('dragover', dragOver);
                defEl.addEventListener('dragenter', dragEnter);
                defEl.addEventListener('dragleave', dragLeave);
                defEl.addEventListener('drop', dragDrop);
                
                defsCol.appendChild(defEl);
            });
        }

        let draggedElement = null;

        function dragStart(e) {
            draggedElement = this;
            setTimeout(() => this.classList.add('dragging'), 0);
        }

        function dragEnd() {
            this.classList.remove('dragging');
            draggedElement = null;
        }

        function dragOver(e) { e.preventDefault(); }
        function dragEnter(e) { e.preventDefault(); this.classList.add('drag-over'); }
        function dragLeave() { this.classList.remove('drag-over'); }

        function dragDrop(e) {
            this.classList.remove('drag-over');
            if (!draggedElement) return;

            const droppedWord = draggedElement.innerText;
            const targetWord = this.dataset.match;

            if (droppedWord === targetWord) {
                // Correct Match
                this.classList.add('correct');
                this.innerHTML = `<strong>${droppedWord}</strong> — ${this.firstChild.innerText}`;
                draggedElement.remove();
                
                // Visual validation confirmation flash
                this.style.backgroundColor = "#2ecc71";
                setTimeout(() => this.style.backgroundColor = "#d4edda", 400);

                checkMatchingWin();
            } else {
                // Incorrect Match Visual Flash
                const originalBg = this.style.backgroundColor;
                this.style.backgroundColor = "rgba(231, 76, 60, 0.4)";
                setTimeout(() => this.style.backgroundColor = originalBg, 500);
            }
        }

        function checkMatchingWin() {
            const remainingDraggables = document.querySelectorAll('.draggable');
            if (remainingDraggables.length === 0) {
                setTimeout(() => {
                    document.getElementById('winScreen').classList.add('active');
                }, 600);
            }
        }

        /*************************************************************
         * GAME 2: SENTENCE SCRAMBLER
         *************************************************************/
        function initScrambleRound() {
            document.getElementById('scrambleFeedback').innerText = "";
            document.getElementById('scrambleFeedback').style.color = "initial";
            clearScrambleAnswer();

            if (currentScrambleIndex >= scrambleData.length) {
                document.getElementById('winScreen').classList.add('active');
                return;
            }

            const currentData = scrambleData[currentScrambleIndex];
            document.getElementById('scrambleHint').innerText = currentData.hint;

            // Prepare words pool split by space
            const baseWords = currentData.sentence.replace(/[.,\/#!$%\^&\*;:{}=\-_`~()]/g,"").split(" ");
            const shuffledWords = shuffle([...baseWords]);

            const poolEl = document.getElementById('wordPool');
            poolEl.innerHTML = '';

            shuffledWords.forEach((word, index) => {
                const wordBtn = document.createElement('button');
                wordBtn.classList.add('scramble-word');
                wordBtn.innerText = word;
                wordBtn.dataset.index = index;
                wordBtn.onclick = () => selectWord(wordBtn, word, index);
                poolEl.appendChild(wordBtn);
            });
        }

        function selectWord(element, word, index) {
            element.classList.add('used');
            selectedScrambleWords.push({ word, index });
            renderAnswerZone();
        }

        function deselectWord(wordObj) {
            selectedScrambleWords = selectedScrambleWords.filter(item => !(item.index === wordObj.index));
            const wordPoolBtn = document.querySelector(`.scramble-word[data-index='${wordObj.index}']`);
            if (wordPoolBtn) wordPoolBtn.classList.remove('used');
            renderAnswerZone();
        }

        function renderAnswerZone() {
            const answerZone = document.getElementById('answerZone');
            answerZone.innerHTML = '';
            selectedScrambleWords.forEach(item => {
                const wordBlock = document.createElement('span');
                wordBlock.classList.add('answer-word');
                wordBlock.innerText = item.word;
                wordBlock.onclick = () => deselectWord(item);
                answerZone.appendChild(wordBlock);
            });
        }

        function clearScrambleAnswer() {
            selectedScrambleWords = [];
            renderAnswerZone();
            document.querySelectorAll('.scramble-word').forEach(btn => btn.classList.remove('used'));
        }

        function checkScrambleAnswer() {
            const currentData = scrambleData[currentScrambleIndex];
            const cleanTargetStr = currentData.sentence.replace(/[.,\/#!$%\^&\*;:{}=\-_`~()]/g,"").toLowerCase().trim();
            const userStr = selectedScrambleWords.map(item => item.word).join(" ").toLowerCase().trim();
            const feedbackEl = document.getElementById('scrambleFeedback');

            if (userStr === cleanTargetStr) {
                feedbackEl.innerText = "Correct! Well done! ⭐";
                feedbackEl.style.color = "var(--success-green)";
                
                // Advance to next sentence puzzle after short break
                setTimeout(() => {
                    currentScrambleIndex++;
                    initScrambleRound();
                }, 1500);
            } else {
                feedbackEl.innerText = "Not quite right, try again!";
                feedbackEl.style.color = "var(--error-red)";
            }
        }

        /*************************************************************
         * GLOBAL CONTROLS
         *************************************************************/
        function restartCurrentGame() {
            document.getElementById('winScreen').classList.remove('active');
            if (document.getElementById('matchingPanel').classList.contains('active')) {
                initMatchingGame();
            } else {
                currentScrambleIndex = 0;
                initScrambleRound();
            }
        }

        // Initialize application on screen load window setup
        window.onload = () => {
            initMatchingGame();
        };
    </script>
</body>
</html>
