<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Шинэ Жил 2027 🎄✨</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }
        body {
            background: linear-gradient(135deg, #0b192c, #1e3e62, #0f2027);
            color: #fff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 15px;
            overflow-x: hidden;
        }
        .top-bar {
            width: 100%;
            max-width: 450px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            z-index: 10;
        }
        .admin-badge {
            background: rgba(0, 230, 118, 0.2);
            border: 1px solid #00e676;
            color: #00e676;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
            cursor: pointer;
        }
        .nav-tabs {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
            justify-content: center;
            margin-bottom: 16px;
            z-index: 10;
            max-width: 450px;
        }
        .tab-btn {
            background: rgba(255, 255, 255, 0.15);
            border: 1px solid rgba(255, 255, 255, 0.25);
            color: #fff;
            padding: 8px 13px;
            border-radius: 20px;
            font-size: 0.85rem;
            cursor: pointer;
        }
        .tab-btn.active {
            background: #ffd700;
            color: #0b192c;
            font-weight: bold;
        }
        .container {
            background: rgba(255, 255, 255, 0.12);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.25);
            border-radius: 24px;
            padding: 22px 18px;
            width: 100%;
            max-width: 450px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.4);
            z-index: 10;
            text-align: center;
        }
        .section { display: none; }
        .section.active { display: block; }

        h2 { color: #ffd700; margin-bottom: 10px; font-size: 1.35rem; }
        p.sub { font-size: 0.88rem; color: #d0e8f2; margin-bottom: 14px; line-height: 1.4; }

        input, textarea {
            width: 100%;
            padding: 12px;
            margin-bottom: 10px;
            border-radius: 12px;
            border: 1px solid rgba(255,255,255,0.3);
            background: rgba(0,0,0,0.35);
            color: #fff;
            font-size: 0.95rem;
            outline: none;
        }
        input::placeholder, textarea::placeholder { color: #bbb; }
        
        .btn {
            background: linear-gradient(45deg, #ff416c, #ff4b2b);
            color: white;
            border: none;
            padding: 13px 20px;
            font-size: 0.95rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            width: 100%;
            margin-top: 4px;
            box-shadow: 0 4px 15px rgba(255, 75, 43, 0.35);
        }
        .btn-green {
            background: linear-gradient(45deg, #00b09b, #96c93d);
            color: #000;
        }
        .btn-secondary {
            background: rgba(255, 255, 255, 0.2);
            box-shadow: none;
            margin-top: 8px;
        }
        .btn:active { transform: scale(0.97); }

        /* Тоолуур */
        .countdown {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 6px;
            background: rgba(0,0,0,0.35);
            padding: 12px 8px;
            border-radius: 16px;
            margin-bottom: 16px;
        }
        .time-box span { display: block; font-size: 1.35rem; font-weight: bold; color: #ff6b6b; }
        .time-box small { font-size: 0.7rem; color: #ccc; }

        /* Ил захидал карт */
        .greeting-card {
            background: linear-gradient(145deg, rgba(255, 215, 0, 0.18), rgba(255, 75, 43, 0.15));
            border: 1.5px solid #ffd700;
            padding: 18px 15px;
            border-radius: 18px;
            margin-bottom: 16px;
            position: relative;
        }
        .greeting-from {
            margin-top: 12px;
            font-size: 0.88rem;
            color: #ffd700;
            text-align: right;
            font-style: italic;
        }

        /* Ирсэн мэндчилгээний дугтуй дэлгэц */
        #envelope-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(135deg, #091526, #1a365d);
            z-index: 999;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 25px;
            text-align: center;
        }
        .envelope-icon {
            font-size: 5rem;
            margin-bottom: 15px;
            animation: bounce 1.5s infinite;
        }
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-12px); }
        }

        /* Бусад хэсгүүд */
        .result-item, .wish-item, .admin-list-item {
            background: rgba(0,0,0,0.3);
            padding: 10px 12px;
            border-radius: 12px;
            margin-bottom: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            text-align: left;
            font-size: 0.9rem;
        }
        .reveal-btn {
            background: #ffd700;
            color: #000;
            border: none;
            padding: 6px 12px;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
        }
        .wheel-box {
            font-size: 3.5rem;
            margin: 12px 0;
            transition: transform 1s ease-out;
            display: inline-block;
        }
        .fortune-result {
            background: rgba(0,0,0,0.35);
            padding: 14px;
            border-radius: 14px;
            margin-top: 12px;
            color: #ffd700;
            min-height: 55px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .wish-item img {
            width: 50px; height: 50px; border-radius: 8px; object-fit: cover; margin-right: 10px;
        }
        .del-btn { background: none; border: none; color: #ff6b6b; font-size: 1.1rem; cursor: pointer; padding: 4px; }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 100;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        .modal-content {
            background: #16293d;
            border: 1px solid #00e676;
            padding: 22px;
            border-radius: 20px;
            width: 100%;
            max-width: 340px;
            text-align: center;
        }
        .snowflake {
            position: fixed;
            top: -10px;
            color: white;
            user-select: none;
            pointer-events: none;
            animation: fall linear infinite;
            z-index: 1;
        }
        @keyframes fall { to { transform: translateY(105vh); } }
    </style>
</head>
<body>

    <!-- Линкээр орж ирсэн хүнд харагдах дугтуй -->
    <div id="envelope-overlay">
        <div class="envelope-icon">💌</div>
        <h2 style="font-size: 1.6rem; margin-bottom: 10px;">Танд Шинэ Жилийн Мэндчилгээ Ирлээ!</h2>
        <p id="env-sender-text" style="color: #d0e8f2; margin-bottom: 25px;">Тусгай ил захидал хүлээж байна ✨</p>
        <button class="btn" style="max-width: 260px;" onclick="openEnvelope()">🎁 Ил захидлыг нээх</button>
    </div>

    <div class="top-bar">
        <span style="font-weight: bold; color: #ffd700;">🎄 NEW YEAR 2027</span>
        <button class="admin-badge" id="admin-status-btn" onclick="openAdminModal()">🔒 Админ</button>
    </div>

    <div class="nav-tabs">
        <button class="tab-btn active" onclick="switchTab('card-sec', this)">🎄 Мэндчилгээ</button>
        <button class="tab-btn" onclick="switchTab('santa-sec', this)">🎅 Нууц Санта</button>
        <button class="tab-btn" onclick="switchTab('fortune-sec', this)">🎡 2027 Мэргэ</button>
        <button class="tab-btn" onclick="switchTab('wish-sec', this)">🎁 Хүсэл</button>
        <button class="tab-btn" id="admin-nav-btn" style="display:none; border-color:#00e676; color:#00e676;" onclick="switchTab('admin-sec', this)">👑 Админ</button>
    </div>

    <div class="container">
        <!-- 1. МЭНДЧИЛГЭЭ ИЛГЭЭХ -->
        <div id="card-sec" class="section active">
            <h2>✨ Шинэ Жилийн Мэнд! ✨</h2>
            <div class="countdown">
                <div class="time-box"><span id="days">00</span><small>Өдөр</small></div>
                <div class="time-box"><span id="hours">00</span><small>Цаг</small></div>
                <div class="time-box"><span id="minutes">00</span><small>Минут</small></div>
                <div class="time-box"><span id="seconds">00</span><small>Секунд</small></div>
            </div>

            <div class="greeting-card">
                <h3 id="display-to" style="color:#ffd700; margin-bottom:8px;">Хайрт чамдаа ❤️</h3>
                <p id="display-msg" style="font-size:0.95rem; line-height:1.5;">Ирж буй 2027 он танд инээд хөөр, аз жаргал, хамгийн сайхан бүхнийг авчрах болтугай!</p>
                <div class="greeting-from" id="display-from"></div>
            </div>

            <div id="card-editor">
                <input type="text" id="input-to" placeholder="Хэнд: (Жишээ нь: Найз Номин-д)" oninput="updateCard()">
                <textarea id="input-msg" rows="3" placeholder="Мэндчилгээний үгээ энд бичнэ үү..." oninput="updateCard()"></textarea>
                <input type="text" id="input-from" placeholder="Хэнээс: (Таны нэр)" oninput="updateCard()">
                
                <button class="btn btn-green" onclick="sendGreeting()">📤 Мэндчилгээ илгээх (Share)</button>
                <button class="btn btn-secondary" onclick="copyGreetingLink()">🔗 Линк хуулах</button>
            </div>
            <button class="btn btn-secondary" id="create-own-btn" style="display:none;" onclick="resetToCreateMode()">✍️ Өөрийн мэндчилгээг бичих</button>
        </div>

        <!-- 2. НУУЦ САНТА -->
        <div id="santa-sec" class="section">
            <h2>🎅 Нууц Санта Сугалаа</h2>
            <p class="sub">Нэрсийг мөр бүрт бичээд сугалааг татаарай.</p>
            <textarea id="santa-names" rows="4" placeholder="Болд&#10;Сарнай&#10;Тэмүүлэн&#10;Номин"></textarea>
            <button class="btn" onclick="drawSanta()">🎲 Сугалаа татах</button>
            <div id="santa-results" style="margin-top:15px;"></div>
        </div>

        <!-- 3. 2027 МЭРГЭ -->
        <div id="fortune-sec" class="section">
            <h2>🎡 2027 оны Азын Мэргэ</h2>
            <p class="sub">Нэрээ бичээд хүрдийг эргүүлээрэй!</p>
            <input type="text" id="fortune-name" placeholder="Таны нэр...">
            <div class="wheel-box" id="wheel-icon">🎁</div>
            <button class="btn" onclick="spinFortune()">✨ Хүрд эргүүлэх</button>
            <div id="fortune-output" class="fortune-result">Таны 2027 оны мэргэ энд гарч ирнэ...</div>
        </div>

        <!-- 4. ХҮСЛИЙН ЖАГСААЛТ -->
        <div id="wish-sec" class="section">
            <h2>🎁 Хүслийн Жагсаалт</h2>
            <input type="text" id="wish-title" placeholder="Бэлэгний нэр (Жишээ: AirPods)">
            <input type="text" id="wish-price" placeholder="Үнэ (Жишээ: 650,000₮)">
            <button class="btn" onclick="addWish()">➕ Жагсаалтад нэмэх</button>
            <div id="wish-list-container" style="margin-top:15px;"></div>
            <button class="btn btn-green" onclick="shareWishList()">📤 Жагсаалтаа хуваалцах</button>
        </div>

        <!-- 5. АДМИН САМБАР -->
        <div id="admin-sec" class="section">
            <h2 style="color: #00e676;">👑 Админ Удирдлага</h2>
            <p class="sub">Тусгай хүний нэр дээр мэргэ тааруулах:</p>
            <input type="text" id="rig-name" placeholder="Хүний нэр (Жишээ: Болд)">
            <input type="text" id="rig-text" placeholder="Буух мэргэ...">
            <button class="btn btn-green" onclick="adminAddRigged()">🎯 Хадгалах</button>
            <div id="admin-rigged-list" style="margin-top:10px;"></div>

            <p class="sub" style="margin-top:15px;">Нууц Санта сүүлийн үр дүн:</p>
            <div id="admin-santa-monitor"></div>

            <input type="text" id="new-admin-pass" placeholder="Шинэ админ нууц үг..." style="margin-top:15px;">
            <button class="btn btn-secondary" onclick="changeAdminPass()">🔑 Нууц үг солих</button>
            <button class="btn btn-secondary" onclick="logoutAdmin()">🚪 Гарах</button>
        </div>
    </div>

    <!-- Админ нэвтрэх цонх -->
    <div class="modal" id="admin-modal">
        <div class="modal-content">
            <h3 style="color:#00e676; margin-bottom:10px;">👑 Админ Нэвтрэх</h3>
            <p style="font-size:0.85rem; color:#ccc; margin-bottom:12px;">Нууц үг: <b>2027</b></p>
            <input type="password" id="admin-pass-input" placeholder="Нууц үг...">
            <button class="btn btn-green" onclick="checkAdminLogin()">Нэвтрэх</button>
            <button class="btn btn-secondary" onclick="closeAdminModal()">Хаах</button>
        </div>
    </div>

    <script>
        let isAdmin = false;
        let adminPass = localStorage.getItem('ny_admin_pass') || '2027';
        let fortunes = [
            "✈️ 2027 онд мөрөөдлийн улс руугаа аялах тийз гарт тань орно!",
            "💰 Санхүүгийн хувьд гэнэтийн орлого, амжилт дагуулсан баян жил болно!",
            "❤️ Хайр дурлал, халуун дулаан учралаар дүүрэн гайхалтай он хүлээж байна!",
            "🚀 Эхлүүлсэн бизнес, төсөл бүр тань хурдацтай өсөж, олны талархлыг хүлээнэ!",
            "🏡 Шинэ байр, шинэ машин гээд томоохон хөрөнгө оруулалт хийх жил!"
        ];
        let riggedFortunes = JSON.parse(localStorage.getItem('ny_rigged') || '{}');
        let wishes = JSON.parse(localStorage.getItem('ny_wishes') || '[]');
        let lastSantaPairs = [];

        // Цэс солих
        function switchTab(secId, btn) {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(secId).classList.add('active');
            if (btn) btn.classList.add('active');
        }

        // Тоолуур
        const targetDate = new Date("January 1, 2027 00:00:00").getTime();
        setInterval(() => {
            const diff = targetDate - new Date().getTime();
            if (diff > 0) {
                document.getElementById("days").innerText = Math.floor(diff / 86400000);
                document.getElementById("hours").innerText = Math.floor((diff % 86400000) / 3600000);
                document.getElementById("minutes").innerText = Math.floor((diff % 3600000) / 60000);
                document.getElementById("seconds").innerText = Math.floor((diff % 60000) / 1000);
            }
        }, 1000);

        // Мэндчилгээ шинэчлэх
        function updateCard() {
            const to = document.getElementById('input-to').value.trim();
            const msg = document.getElementById('input-msg').value.trim();
            const from = document.getElementById('input-from').value.trim();

            document.getElementById('display-to').innerText = to || "Хайрт чамдаа ❤️";
            document.getElementById('display-msg').innerText = msg || "Ирж буй 2027 он танд инээд хөөр, аз жаргал, хамгийн сайхан бүхнийг авчрах болтугай!";
            document.getElementById('display-from').innerText = from ? `— ${from}-аас` : "";
        }

        // Мэндчилгээний линк үүсгэх (Base64 крилл үсэг алдаагүй дамжуулах)
        function buildGreetingUrl() {
            const data = {
                to: document.getElementById('display-to').innerText,
                msg: document.getElementById('display-msg').innerText,
                from: document.getElementById('input-from').value.trim()
            };
            const encoded = btoa(encodeURIComponent(JSON.stringify(data)));
            return window.location.href.split('#')[0] + '#g=' + encoded;
        }

        // Шууд илгээх (Share API)
        async function sendGreeting() {
            const shareUrl = buildGreetingUrl();
            const toName = document.getElementById('display-to').innerText;
            
            if (navigator.share) {
                try {
                    await navigator.share({
                        title: 'Шинэ Жилийн Мэндчилгээ 🎄',
                        text: `${toName} зориулсан тусгай ил захидал ✨`,
                        url: shareUrl
                    });
                } catch (err) {
                    copyGreetingLink();
                }
            } else {
                copyGreetingLink();
            }
        }

        function copyGreetingLink() {
            const shareUrl = buildGreetingUrl();
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(shareUrl).then(() => {
                    alert("Мэндчилгээний линк хуулагдлаа! Messenger эсвэл чат руугаа Paste хийгээд явуулаарай 💌");
                }).catch(() => prompt("Энэ линкийг хуулж аваад явуулаарай:", shareUrl));
            } else {
                prompt("Энэ линкийг хуулж аваад явуулаарай:", shareUrl);
            }
        }

        function openEnvelope() {
            document.getElementById('envelope-overlay').style.display = 'none';
        }

        function resetToCreateMode() {
            window.location.hash = '';
            document.getElementById('card-editor').style.display = 'block';
            document.getElementById('create-own-btn').style.display = 'none';
            document.getElementById('input-to').value = '';
            document.getElementById('input-msg').value = '';
            document.getElementById('input-from').value = '';
            updateCard();
        }

        // Нууц Санта
        function drawSanta() {
            const names = document.getElementById('santa-names').value.split('\n').map(n => n.trim()).filter(Boolean);
            if (names.length < 2) return alert("Хамгийн багадаа 2 нэр оруулна уу!");
            let receivers = [...names];
            let valid = false;
            while (!valid) {
                receivers.sort(() => Math.random() - 0.5);
                valid = names.every((g, i) => g !== receivers[i]);
            }
            lastSantaPairs = names.map((giver, i) => ({ giver, receiver: receivers[i] }));
            const resDiv = document.getElementById('santa-results');
            resDiv.innerHTML = lastSantaPairs.map(p => `
                <div class="result-item">
                    <span>🎅 <b>${p.giver}</b></span>
                    <button class="reveal-btn" onclick="this.innerText='🎁 ${p.receiver}'">Харах</button>
                </div>
            `).join('');
            renderAdminPanel();
        }

        // 2027 Мэргэ
        let rotation = 0;
        function spinFortune() {
            const rawName = document.getElementById('fortune-name').value.trim();
            const name = rawName || "Танд";
            rotation += 720 + Math.floor(Math.random() * 360);
            document.getElementById('wheel-icon').style.transform = `rotate(${rotation}deg)`;
            
            const out = document.getElementById('fortune-output');
            out.innerText = "Эргэж байна...";
            setTimeout(() => {
                const lowerKey = Object.keys(riggedFortunes).find(k => k.toLowerCase() === rawName.toLowerCase());
                const pick = lowerKey ? riggedFortunes[lowerKey] : fortunes[Math.floor(Math.random() * fortunes.length)];
                out.innerText = `${name}: ${pick}`;
            }, 900);
        }

        // Хүслийн жагсаалт
        function addWish() {
            const title = document.getElementById('wish-title').value.trim();
            const price = document.getElementById('wish-price').value.trim();
            if (!title) return alert("Бэлэгний нэр бичнэ үү!");
            wishes.push({ title, price: price || "" });
            localStorage.setItem('ny_wishes', JSON.stringify(wishes));
            document.getElementById('wish-title').value = "";
            document.getElementById('wish-price').value = "";
            renderWishes();
        }
        function removeWish(i) {
            wishes.splice(i, 1);
            localStorage.setItem('ny_wishes', JSON.stringify(wishes));
            renderWishes();
        }
        function renderWishes() {
            document.getElementById('wish-list-container').innerHTML = wishes.map((w, i) => `
                <div class="wish-item">
                    <div><b>🎁 ${w.title}</b> <span style="color:#ffd700; font-size:0.85rem;">${w.price}</span></div>
                    <button class="del-btn" onclick="removeWish(${i})">✕</button>
                </div>
            `).join('');
        }
        function shareWishList() {
            if (!wishes.length) return alert("Эхлээд жагсаалтад бэлэг нэмнэ үү!");
            const encoded = btoa(encodeURIComponent(JSON.stringify(wishes)));
            const url = window.location.href.split('#')[0] + '#w=' + encoded;
            if (navigator.share) {
                navigator.share({ title: 'Миний хүслийн жагсаалт 🎁', url }).catch(() => prompt("Линк хуулах:", url));
            } else {
                prompt("Линк хуулах:", url);
            }
        }

        // Админ функцүүд
        function openAdminModal() {
            if (isAdmin) return switchTab('admin-sec', document.getElementById('admin-nav-btn'));
            document.getElementById('admin-modal').style.display = 'flex';
        }
        function closeAdminModal() { document.getElementById('admin-modal').style.display = 'none'; }
        function checkAdminLogin() {
            if (document.getElementById('admin-pass-input').value === adminPass) {
                isAdmin = true;
                closeAdminModal();
                document.getElementById('admin-pass-input').value = '';
                document.getElementById('admin-nav-btn').style.display = 'inline-block';
                document.getElementById('admin-status-btn').innerText = '👑 Админ';
                renderAdminPanel();
                switchTab('admin-sec', document.getElementById('admin-nav-btn'));
            } else {
                alert("Нууц үг буруу байна!");
            }
        }
        function logoutAdmin() {
            isAdmin = false;
            document.getElementById('admin-nav-btn').style.display = 'none';
            document.getElementById('admin-status-btn').innerText = '🔒 Админ';
            switchTab('card-sec', document.querySelectorAll('.tab-btn')[0]);
        }
        function changeAdminPass() {
            const np = document.getElementById('new-admin-pass').value.trim();
            if (!np) return;
            adminPass = np;
            localStorage.setItem('ny_admin_pass', np);
            document.getElementById('new-admin-pass').value = '';
            alert("Нууц үг солигдлоо!");
        }
        function adminAddRigged() {
            const name = document.getElementById('rig-name').value.trim();
            const text = document.getElementById('rig-text').value.trim();
            if (!name || !text) return;
            riggedFortunes[name] = text;
            localStorage.setItem('ny_rigged', JSON.stringify(riggedFortunes));
            document.getElementById('rig-name').value = '';
            document.getElementById('rig-text').value = '';
            renderAdminPanel();
        }
        function adminDelRigged(k) {
            delete riggedFortunes[k];
            localStorage.setItem('ny_rigged', JSON.stringify(riggedFortunes));
            renderAdminPanel();
        }
        function renderAdminPanel() {
            document.getElementById('admin-rigged-list').innerHTML = Object.entries(riggedFortunes).map(([k, v]) => `
                <div class="admin-list-item"><span><b>${k}:</b> ${v}</span><button class="del-btn" onclick="adminDelRigged('${k}')">✕</button></div>
            `).join('');
            document.getElementById('admin-santa-monitor').innerHTML = lastSantaPairs.length
                ? lastSantaPairs.map(p => `<div class="admin-list-item">🎅 ${p.giver} ➡️ 🎁 ${p.receiver}</div>`).join('')
                : "<p style='font-size:0.8rem; color:#999;'>Сугалаа татагдаагүй байна</p>";
        }

        // Хуудас ачаалахад ирсэн линк шалгах
        window.addEventListener('DOMContentLoaded', () => {
            renderWishes();
            const hash = window.location.hash;
            if (hash.startsWith('#g=')) {
                try {
                    const data = JSON.parse(decodeURIComponent(atob(hash.slice(3))));
                    document.getElementById('display-to').innerText = data.to || "Хайрт чамдаа ❤️";
                    document.getElementById('display-msg').innerText = data.msg || "";
                    document.getElementById('display-from').innerText = data.from ? `— ${data.from}-аас` : "";
                    
                    document.getElementById('card-editor').style.display = 'none';
                    document.getElementById('create-own-btn').style.display = 'block';
                    
                    if (data.from) {
                        document.getElementById('env-sender-text').innerText = `${data.from}-аас танд илгээсэн тусгай мэндчилгээ ✨`;
                    }
                    document.getElementById('envelope-overlay').style.display = 'flex';
                } catch (e) {}
            } else if (hash.startsWith('#w=')) {
                try {
                    wishes = JSON.parse(decodeURIComponent(atob(hash.slice(3))));
                    renderWishes();
                    switchTab('wish-sec', document.querySelectorAll('.tab-btn')[3]);
                } catch (e) {}
            }
        });

        // Цас
        setInterval(() => {
            const snow = document.createElement("div");
            snow.className = "snowflake";
            snow.innerText = "❄";
            snow.style.left = Math.random() * 100 + "vw";
            snow.style.fontSize = (Math.random() * 10 + 10) + "px";
            snow.style.opacity = Math.random();
            snow.style.animationDuration = (Math.random() * 3 + 3) + "s";
            document.body.appendChild(snow);
            setTimeout(() => snow.remove(), 6000);
        }, 300);
    </script>
</body>
</html>
