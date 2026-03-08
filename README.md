<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>С 8 марта 💐</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Roboto:wght@300;400;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            font-family: 'Roboto', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            position: relative;
            overflow-x: hidden;
        }
        
        /* Анимированный фон с цветами */
        .floating-flowers {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }
        
        .flower {
            position: absolute;
            font-size: 24px;
            opacity: 0.3;
            animation: float 20s infinite linear;
        }
        
        @keyframes float {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0.3;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0.1;
            }
        }
        
        /* Основная карточка */
        .card {
            position: relative;
            z-index: 1;
            max-width: 1100px;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 60px;
            padding: 50px 40px;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.3), 
                        0 0 0 8px #ffd700,
                        0 0 0 12px #ff69b4;
            animation: cardAppear 1s ease-out;
        }
        
        @keyframes cardAppear {
            from {
                opacity: 0;
                transform: scale(0.8) translateY(50px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }
        
        /* Заголовок */
        .title-section {
            text-align: center;
            margin-bottom: 40px;
            position: relative;
        }
        
        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 80px;
            font-weight: 900;
            background: linear-gradient(45deg, #c44569, #e67e22, #f1c40f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 5px 5px 15px rgba(0,0,0,0.2);
            margin-bottom: 20px;
            animation: titleGlow 2s ease-in-out infinite alternate;
        }
        
        @keyframes titleGlow {
            from {
                filter: drop-shadow(0 0 10px #ff69b4);
            }
            to {
                filter: drop-shadow(0 0 20px #ff1493);
            }
        }
        
        .subtitle {
            font-size: 28px;
            color: #8e44ad;
            font-weight: 300;
            letter-spacing: 2px;
        }
        
        /* Декоративные элементы */
        .decor-line {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 30px 0;
            font-size: 40px;
            animation: sparkle 1.5s ease-in-out infinite;
        }
        
        @keyframes sparkle {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.7; transform: scale(1.2); }
        }
        
        /* Основное поздравление */
        .greeting-section {
            background: linear-gradient(135deg, #fff5f5, #fff0f7);
            border-radius: 50px;
            padding: 50px;
            margin: 40px 0;
            border: 4px dashed #ff99cc;
            box-shadow: inset 0 0 30px rgba(255, 105, 180, 0.2);
        }
        
        #greeting {
            font-family: 'Playfair Display', serif;
            font-size: 48px;
            color: #2c3e50;
            text-align: center;
            line-height: 1.4;
            min-height: 140px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.5s ease;
        }
        
        /* Блок с открытками */
        .cards-showcase {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin: 50px 0;
        }
        
        .showcase-card {
            background: white;
            border-radius: 30px;
            padding: 30px 20px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
            cursor: pointer;
            border: 3px solid transparent;
        }
        
        .showcase-card:hover {
            transform: translateY(-10px) rotate(2deg);
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            border-color: #ff69b4;
        }
        
        .showcase-emoji {
            font-size: 60px;
            margin-bottom: 15px;
            display: block;
        }
        
        .showcase-title {
            font-size: 24px;
            color: #c44569;
            font-weight: bold;
            margin-bottom: 10px;
        }
        
        .showcase-text {
            font-size: 18px;
            color: #555;
        }
        
        /* Редактор поздравлений */
        .editor-section {
            background: linear-gradient(to right, #f8cdda, #f8edf0);
            border-radius: 50px;
            padding: 40px;
            margin: 40px 0;
        }
        
        .section-title {
            font-size: 36px;
            color: #8e44ad;
            text-align: center;
            margin-bottom: 30px;
            font-weight: 700;
        }
        
        .input-group {
            display: flex;
            gap: 15px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        
        input {
            flex: 3;
            padding: 20px 30px;
            font-size: 24px;
            border: 4px solid #ff99cc;
            border-radius: 60px;
            background: white;
            transition: all 0.3s;
            font-family: 'Playfair Display', serif;
        }
        
        input:focus {
            outline: none;
            border-color: #ff1493;
            box-shadow: 0 0 20px rgba(255, 20, 147, 0.3);
            transform: scale(1.02);
        }
        
        .btn {
            border: none;
            background: linear-gradient(45deg, #ff69b4, #ff1493);
            color: white;
            font-size: 26px;
            font-weight: bold;
            padding: 18px 35px;
            border-radius: 60px;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 10px 20px rgba(255, 20, 147, 0.3);
            border: 3px solid white;
            letter-spacing: 1px;
        }
        
        .btn:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 15px 30px rgba(255, 20, 147, 0.4);
        }
        
        .btn:active {
            transform: translateY(5px);
            box-shadow: 0 5px 15px rgba(255, 20, 147, 0.3);
        }
        
        .quick-buttons {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            margin: 30px 0;
        }
        
        .quick-btn {
            background: linear-gradient(135deg, #8e44ad, #9b59b6);
            font-size: 20px;
            padding: 15px 25px;
            min-width: 160px;
            border: 2px solid white;
        }
        
        .reset-btn {
            background: linear-gradient(135deg, #e67e22, #d35400);
            font-size: 22px;
            width: auto;
            margin: 20px auto 0;
            display: inline-block;
            padding: 15px 40px;
        }
        
        /* Галерея пожеланий */
        .wishes-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 40px 0;
        }
        
        .wish-item {
            background: rgba(255, 255, 255, 0.7);
            border-radius: 30px;
            padding: 20px;
            text-align: center;
            font-size: 18px;
            color: #555;
            border: 2px solid #ff99cc;
            transition: all 0.3s;
            cursor: pointer;
        }
        
        .wish-item:hover {
            background: white;
            transform: scale(1.05);
            border-color: #ff1493;
        }
        
        .wish-emoji {
            font-size: 30px;
            margin-bottom: 10px;
            display: block;
        }
        
        /* Подвал */
        .footer {
            text-align: center;
            margin-top: 50px;
            padding: 30px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 40px;
            color: white;
            font-size: 32px;
            font-weight: bold;
            border: 5px solid #ffd700;
            position: relative;
            overflow: hidden;
        }
        
        .footer::before {
            content: "🌸🌺🌷🌹🌼";
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            animation: shine 3s infinite;
        }
        
        @keyframes shine {
            to {
                left: 100%;
            }
        }
        
        /* Адаптивность */
        @media (max-width: 768px) {
            h1 {
                font-size: 50px;
            }
            
            #greeting {
                font-size: 32px;
            }
            
            .card {
                padding: 30px 20px;
            }
            
            .btn {
                font-size: 20px;
                padding: 15px 25px;
            }
            
            input {
                font-size: 18px;
                padding: 15px 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Анимированные цветы на фоне -->
    <div class="floating-flowers" id="floatingFlowers"></div>

    <div class="card">
        <!-- Шапка -->
        <div class="title-section">
            <h1>🌸 С 8 марта! 🌸</h1>
            <div class="subtitle">С всемирным женским праздником</div>
        </div>
        
        <!-- Декоративная линия -->
        <div class="decor-line">
            <span>✨</span>
            <span>💐</span>
            <span>✨</span>
            <span>🌷</span>
            <span>✨</span>
        </div>
        
        <!-- Основное поздравление -->
        <div class="greeting-section">
            <div id="greeting">
                💕 Самой лучшей девушке на свете! 💕
            </div>
        </div>
        
        <!-- Галерея готовых открыток -->
        <div class="cards-showcase">
            <div class="showcase-card" onclick="setQuick('🌷 Мамочка, с 8 марта! Ты мой ангел-хранитель. Спасибо за твою любовь и заботу! 🌷')">
                <span class="showcase-emoji">👩‍👧</span>
                <div class="showcase-title">Для мамулечки</div>
                <div class="showcase-text">Самое теплое поздравление</div>
            </div>
            
            <div class="showcase-card" onclick="setQuick('🌹 Бабуля, с праздником! Ты наша мудрость и вдохновение. Крепкого здоровья и счастья! 🌹')">
                <span class="showcase-emoji">👵</span>
                <div class="showcase-title">Для бабули</div>
                <div class="showcase-text">С любовью и уважением</div>
            </div>
            
            <div class="showcase-card" onclick="setQuick('💐 Сестренка, с 8 марта! Оставайся такой же яркой и жизнерадостной. Пусть сбудутся мечты! 💐')">
                <span class="showcase-emoji">👭</span>
                <div class="showcase-title">Для сестрёнки</div>
                <div class="showcase-text">Теплые пожелания</div>
            </div>
            
            <div class="showcase-card" onclick="setQuick('📚 Учительница первая моя, с 8 марта! Спасибо за ваше терпение и доброту! 📚')">
                <span class="showcase-emoji">👩‍🏫</span>
                <div class="showcase-title">Для учителя</div>
                <div class="showcase-text">Благодарность и признание</div>
            </div>
        </div>
        
        <!-- Редактор поздравлений -->
        <div class="editor-section">
            <div class="section-title">💝 Создай своё поздравление 💝</div>
            
            <div class="input-group">
                <input type="text" id="textInput" value="цветов, улыбок, весеннего настроения и исполнения желаний!">
                <button class="btn" onclick="changeGreeting()">Готово ✨</button>
            </div>
            
            <div class="quick-buttons">
                <button class="btn quick-btn" onclick="setQuick('🌸 Мамочка, с праздником! Ты самая лучшая на свете! 🌸')">Для мамули</button>
                <button class="btn quick-btn" onclick="setQuick('🌺 Бабуля, здоровья и радости! С 8 марта! 🌺')">Для бабули</button>
                <button class="btn quick-btn" onclick="setQuick('🌷 Сестричка, будь счастлива! С праздником! 🌷')">Для сестрёнки</button>
                <button class="btn quick-btn" onclick="setQuick('📖 Учитель, спасибо за знания! С 8 марта! 📖')">Для учителя</button>
                <button class="btn quick-btn" onclick="setQuick('💕 Подружка, с 8 марта! Ты чудесная! 💕')">Для подруги</button>
            </div>
            
            <!-- Популярные пожелания -->
            <div class="wishes-gallery">
                <div class="wish-item" onclick="setQuick('💐 Пусть каждый день дарит цветы и улыбки! С 8 марта! 💐')">
                    <span class="wish-emoji">💐</span>
                    Цветов и улыбок
                </div>
                <div class="wish-item" onclick="setQuick('✨ Счастья, здоровья, любви и исполнения желаний! ✨')">
                    <span class="wish-emoji">✨</span>
                    Счастья и любви
                </div>
                <div class="wish-item" onclick="setQuick('🌟 Оставайся такой же прекрасной! С праздником! 🌟')">
                    <span class="wish-emoji">🌟</span>
                    Будь прекрасной
                </div>
                <div class="wish-item" onclick="setQuick('🎀 Весеннего настроения и радости! 🎀')">
                    <span class="wish-emoji">🎀</span>
                    Весеннего настроения
                </div>
            </div>
            
            <div style="text-align: center;">
                <button class="btn reset-btn" onclick="resetGreeting()">↺ Вернуть оригинал</button>
            </div>
        </div>
        
        <!-- Подвал -->
        <div class="footer">
            🎀 от Араза с любовью 🎀
        </div>
    </div>

    <script>
        // Создание плавающих цветов на фоне
        function createFloatingFlowers() {
            const container = document.getElementById('floatingFlowers');
            const flowers = ['🌸', '🌺', '🌷', '🌹', '🌼', '🌻', '💐', '✨', '⭐', '💮'];
            
            for (let i = 0; i < 30; i++) {
                const flower = document.createElement('div');
                flower.className = 'flower';
                flower.innerHTML = flowers[Math.floor(Math.random() * flowers.length)];
                flower.style.left = Math.random() * 100 + '%';
                flower.style.fontSize = (20 + Math.random() * 30) + 'px';
                flower.style.animationDuration = (15 + Math.random() * 20) + 's';
                flower.style.animationDelay = Math.random() * 10 + 's';
                container.appendChild(flower);
            }
        }
        
        // Оригинальный текст
        const originalText = "💕 Самой волшебной и красивой девушке! 💕";
        
        // Функция изменения поздравления
        function changeGreeting() {
            let newText = document.getElementById('textInput').value;
            if (newText.trim() !== '') {
                document.getElementById('greeting').innerText = newText;
                // Добавляем эффект
                document.getElementById('greeting').style.transform = 'scale(1.1)';
                setTimeout(() => {
                    document.getElementById('greeting').style.transform = 'scale(1)';
                }, 300);
            }
        }
        
        // Функция быстрой установки текста
        function setQuick(text) {
            document.getElementById('greeting').innerText = text;
            document.getElementById('textInput').value = text;
            // Эффект появления
            document.getElementById('greeting').style.opacity = '0';
            setTimeout(() => {
                document.getElementById('greeting').style.opacity = '1';
            }, 100);
        }
        
        // Сброс к оригиналу
        function resetGreeting() {
            document.getElementById('greeting').innerText = originalText;
            document.getElementById('textInput').value = originalText;
            // Эффект
            document.getElementById('greeting').style.animation = 'none';
            setTimeout(() => {
                document.getElementById('greeting').style.animation = 'titleGlow 2s ease-in-out infinite alternate';
            }, 10);
        }
        
        // Добавляем обработку нажатия Enter в поле ввода
        document.getElementById('textInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                changeGreeting();
            }
        });
        
        // Создаем цветы при загрузке
        window.onload = function() {
            createFloatingFlowers();
        };
    </script>
</body>
</html>
