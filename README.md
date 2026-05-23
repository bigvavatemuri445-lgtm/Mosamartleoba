<!DOCTYPE html>
<html lang="ka">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>მოსამართლეობა - The Game</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #1a1a2e;
            color: #e2e2e2;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }
        .game-container {
            width: 100%;
            max-width: 900px;
            background: #16213e;
            border-radius: 12px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.5);
            overflow: hidden;
            border: 2px solid #0f3460;
        }
        .header {
            background: #0f3460;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid #e94560;
        }
        .header h1 {
            font-size: 24px;
            color: #fff;
        }
        .player-count {
            background: #e94560;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 14px;
        }
        .screen {
            padding: 30px;
            display: none;
        }
        .screen.active {
            display: block;
        }
        .btn {
            background: #e94560;
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            border-radius: 6px;
            cursor: pointer;
            transition: 0.3s;
            margin-top: 15px;
            width: 100%;
        }
        .btn:hover {
            background: #ff6b81;
        }
        .btn-secondary {
            background: #0f3460;
            margin-top: 10px;
        }
        .btn-secondary:hover {
            background: #1f4e79;
        }
        .chat-box {
            background: #1a1a2e;
            border: 1px solid #0f3460;
            padding: 15px;
            border-radius: 6px;
            height: 150px;
            overflow-y: auto;
            margin-bottom: 15px;
        }
        .case-card {
            background: #1f4e79;
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 15px;
            border-left: 5px solid #e94560;
        }
        .danger-alert {
            background: #741928;
            border: 1px solid #e94560;
            padding: 15px;
            border-radius: 6px;
            margin-top: 15px;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { opacity: 0.9; }
            50% { opacity: 1; }
            100% { opacity: 0.9; }
        }
    </style>
</head>
<body>

<div class="game-container">
    <!-- ტოპ ბარი: მულტიპლეიერის სტატუსის ჩვენება -->
    <div class="header">
        <h1>⚖️ მოსამართლეობა</h1>
        <div class="player-count" id="lobbyStatus">ოთახი: 1/3</div>
    </div>

    <!-- ეკრანი 1: მთავარი მენიუ -->
    <div class="screen active" id="menuScreen">
        <h2>კეთილი იყოს თქვენი მობრძანება იურიდიულ სიმულატორში</h2>
        <p style="margin: 15px 0; color: #b0b0b0;">აირჩიეთ თამაშის რეჟიმი ან შექმენით ოთახი მეგობრებისთვის.</p>
        <button class="btn" onclick="startSolo()">🙋‍♂️ მარტო თამაში (სოლო)</button>
        <button class="btn btn-secondary" onclick="generateLink()">🔗 მულტიპლეიერის ლინკის გენერაცია</button>
        <div id="linkDisplay" style="margin-top: 15px; word-break: break-all; color: #e94560; font-weight: bold;"></div>
    </div>

    <!-- ეკრანი 2: მულტიპლეიერ ლობი (მოთამაშეების მოლოდინი) -->
    <div class="screen" id="lobbyScreen">
        <h2>👥 მოთამაშეების მოლოდინი...</h2>
        <p style="margin: 10px 0;">თქვენი მეგობრები უერთდებიან სესიას. სტატუსი: <span id="playerLiveCount">2/3</span></p>
        <div class="chat-box" id="lobbyChat">
            <p style="color: #888;">[სისტემა]: მულტიპლეიერ კავშირი დამყარებულია...</p>
            <p><b>მოთამაშე_2:</b> მე ადვოკატი ვიქნები ამ საქმეში!</p>
            <p><b>მოთამაშე_3:</b> მე პროკურატურას ავიღებ, შენ მოსამართლე იყავი!</p>
        </div>
        <button class="btn" onclick="startMatch()">🚀 მატჩის დაწყება</button>
    </div>

    <!-- ეკრანი 3: გეიმპლეი და საქმეების პანელი -->
    <div class="screen" id="gameplayScreen">
        <h2>📂 სასამართლო წარმოება და აქტიური ქეისები</h2>
        <p style="margin-bottom: 20px; color: #b0b0b0;">აირჩიეთ ერთ-ერთი საქმე წარმოებაში მისაღებად:</p>
        
        <div class="case-card">
            <h3>⚖️ ქეისი 1: სისხლის სამართალი (ელგუჯას საქმე)</h3>
            <p>ბრალდება: საწყობის განზრახ აფეთქება და ქიმიური ინტოქსიკაცია.</p>
            <button class="btn btn-secondary" onclick="triggerPlot('case1')">დოკუმენტების განხილვა</button>
        </div>

        <div class="case-card">
            <h3>🏢 ქეისი 2: sამოქალაქო დავა (კომპანია ინოვატექსი)</h3>
            <p>ბრალდება: პლაგიატი, საავტორო უფლებების დარღვევა და კოდის მოპარვა.</p>
            <button class="btn btn-secondary" onclick="triggerPlot('case2')">დოკუმენტების განხილვა</button>
        </div>

        <!-- სიუჟეტური მოვლენების მოდული (მუქარები) -->
        <div id="storyEvent" class="danger-alert" style="display: none;">
            <h3 style="color: #ff6b81;">🚨 მძაფრი სიუჟეტი: ანონიმური შეტყობინება!</h3>
            <p id="eventText">შეტყობინება: "თუ ამ საქმეს კომპანიის სასარგებლოდ არ გადაწყვეტ, შენს ოჯახს საფრთხე დაემუქრება!"</p>
            <button class="btn" style="background:#53121e;" onclick="handleThreat('ignore')">❌ იგნორირება</button>
            <button class="btn" style="background:#2e7d32; margin-top: 5px;" onclick="handleThreat('council')">🛡️ რეაგირება (იუსტიციის საბჭო / დაცვა)</button>
        </div>
    </div>
</div>

<script>
    function changeScreen(screenId) {
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
        document.getElementById(screenId).classList.add('active');
    }

    function startSolo() {
        document.getElementById('lobbyStatus').innerText = "ოთახი: 1/1 (სოლო)";
        changeScreen('gameplayScreen');
    }

    function generateLink() {
        const fakeRoomId = Math.floor(Math.random() * 90000) + 10000;
        const gameLink = window.location.href.split('?')[0] + "?room=" + fakeRoomId;
        document.getElementById('linkDisplay').innerText = "ბმული მეგობრებისთვის: " + gameLink;
        
        // იმიტაცია მეგობრების შემოგვიანების
        setTimeout(() => {
            document.getElementById('lobbyStatus').innerText = "ოთახი: 2/3";
            document.getElementById('playerLiveCount').innerText = "2/3";
            changeScreen('lobbyScreen');
        }, 1500);
    }

    function startMatch() {
        document.getElementById('lobbyStatus').innerText = "ოთახი: 3/3 (სრული)";
        changeScreen('gameplayScreen');
    }

    function triggerPlot(caseType) {
        const eventDiv = document.getElementById('storyEvent');
        eventDiv.style.display = 'block';
        if(caseType === 'case1') {
            document.getElementById('eventText').innerText = "🚨 მუქარა: 'თუ ელგუჯას გაამტყუნებ, შენს ძაღლს რაღაც დაემართება! საქმის მასალები სასწრაფოდ შეცვალე!'";
        } else {
            document.getElementById('eventText').innerText = "🚨 მუქარა: 'ინოვატექსის წინააღმდეგ თუ წახვალ, შენს კარიერას დავასრულებთ. იუსტიციის საბჭოში გავლენიანი ხალხი გვყავს!'";
        }
    }

    function handleThreat(action) {
        if(action === 'ignore') {
            alert("⚠️ თქვენ დააიგნორეთ მუქარა. პროცესის დასრულების შემდეგ თქვენს სახლთან საეჭვო პირები გამოჩნდნენ. სიტუაცია კონტროლიდან გადის!");
        } else {
            alert("🛡️ თქვენ მიმართეთ იუსტიციის უმაღლეს საბჭოს და პოლიციას. დაუყოვნებლივ დაგინიშნათ სახელმწიფო დაცვა. თქვენ უსაფრთხოდ ხართ!");
        }
        document.getElementById('storyEvent').style.display = 'none';
    }
</script>

</body>
</html>
