<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>غرفة خاصة</title>
    <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
    <style>
        * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
        body { margin: 0; background: #0f172a; color: #f8fafc; height: 100dvh; display: flex; flex-direction: column; }
        #loginScreen {
            margin: auto; width: 90%; max-width: 380px; background: #1e293b;
            padding: 25px; border-radius: 16px; box-shadow: 0 10px 25px rgba(0,0,0,0.4); text-align: center;
        }
        #loginScreen h2 { margin: 0 0 8px; color: #38bdf8; font-size: 1.4rem; }
        #loginScreen p { margin: 0 0 20px; color: #94a3b8; font-size: 0.85rem; }
        input, select {
            width: 100%; padding: 14px; border-radius: 10px; border: 1px solid #334155;
            background: #0f172a; color: #fff; font-size: 1rem; margin-bottom: 12px; text-align: center;
        }
        input:focus { outline: none; border-color: #38bdf8; }
        button {
            width: 100%; padding: 14px; border-radius: 10px; border: none;
            background: #0284c7; color: #fff; font-size: 1rem; font-weight: bold; cursor: pointer;
        }
        button:active { opacity: 0.85; }
        #statusMsg { margin-top: 12px; font-size: 0.85rem; color: #fbbf24; min-height: 20px; }
        #chatScreen { display: none; flex-direction: column; height: 100dvh; }
        .header {
            background: #1e293b; padding: 12px 15px; display: flex; justify-content: space-between;
            align-items: center; border-bottom: 1px solid #334155;
        }
        .status-badge { display: flex; align-items: center; gap: 8px; font-size: 0.9rem; font-weight: bold; }
        .dot { width: 10px; height: 10px; border-radius: 50%; background: #f59e0b; }
        .dot.online { background: #22c55e; box-shadow: 0 0 8px #22c55e; }
        .timer-tag { font-size: 0.75rem; color: #94a3b8; background: #0f172a; padding: 4px 8px; border-radius: 6px; }
        .btn-exit {
            width: auto; padding: 8px 14px; background: #dc2626; font-size: 0.85rem; border-radius: 8px;
        }
        .messages {
            flex: 1; overflow-y: auto; padding: 15px; display: flex; flex-direction: column; gap: 10px;
        }
        .msg {
            max-width: 78%; padding: 10px 14px; border-radius: 14px; font-size: 0.95rem;
            line-height: 1.4; word-wrap: break-word; animation: fadeIn 0.2s ease;
        }
        .msg.me { align-self: flex-start; background: #0284c7; color: #fff; border-bottom-right-radius: 4px; }
        .msg.them { align-self: flex-end; background: #334155; color: #f8fafc; border-bottom-left-radius: 4px; }
        .sys-msg { align-self: center; font-size: 0.8rem; color: #94a3b8; background: #1e293b; padding: 5px 12px; border-radius: 20px; text-align: center; }
        .input-bar {
            background: #1e293b; padding: 10px; display: flex; gap: 8px; border-top: 1px solid #334155;
        }
        .input-bar input { margin: 0; text-align: right; flex: 1; padding: 12px; }
        .input-bar button { width: auto; padding: 0 20px; background: #22c55e; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body>
    <div id="loginScreen">
        <h2>🔒 اتصال مشفر لطرفين</h2>
        <p>أدخل الرمز السري الموحد بينك وبين الطرف الآخر</p>
        <input type="text" id="secretPass" placeholder="اكتب الرمز السري هنا..." autocomplete="off">
        <select id="autoWipeTime">
            <option value="60">مسح تلقائي بعد دقيقة خمول</option>
            <option value="180" selected>مسح تلقائي بعد 3 دقائق خمول</option>
            <option value="300">مسح تلقائي بعد 5 دقائق خمول</option>
        </select>
        <button onclick="enterRoom()">دخول الغرفة</button>
        <div id="statusMsg"></div>
    </div>
    <div id="chatScreen">
        <div class="header">
            <div class="status-badge">
                <span class="dot" id="connDot"></span>
                <span id="connText">في انتظار الطرف الآخر...</span>
            </div>
            <span class="timer-tag" id="countdownDisplay">--</span>
            <button class="btn-exit" onclick="wipeAndExit('تم إنهاء الجلسة ومسح البيانات')">مسح وخروج</button>
        </div>
        <div class="messages" id="chatBox"></div>
        <div class="input-bar">
            <input type="text" id="msgInput" placeholder="انتظر اكتمال الربط..." disabled onkeypress="if(event.key==='Enter') sendMessage()">
            <button id="sendBtn" onclick="sendMessage()" disabled>إرسال</button>
        </div>
    </div>
    <script>
        let peer = null;
        let conn = null;
        let wipeSeconds = 180;
        let remainingSeconds = 180;
        let countdownInterval = null;

        // إعدادات سيرفرات العبور لتجاوز حظر شبكات الجوال 4G/5G
        const peerConfig = {
            debug: 1,
            config: {
                iceServers: [
                    { urls: "stun:stun.l.google.com:19302" },
                    { urls: "stun:stun1.l.google.com:19302" },
                    { urls: "stun:stun.relay.metered.ca:80" },
                    {
                        urls: "turn:global.relay.metered.ca:80",
                        username: "e8dd65b92f62d3e365b807c9",
                        credential: "uWdWNmkhvyqTEAcO"
                    },
                    {
                        urls: "turn:global.relay.metered.ca:443",
                        username: "e8dd65b92f62d3e365b807c9",
                        credential: "uWdWNmkhvyqTEAcO"
                    },
                    {
                        urls: "turns:global.relay.metered.ca:443?transport=tcp",
                        username: "e8dd65b92f62d3e365b807c9",
                        credential: "uWdWNmkhvyqTEAcO"
                    }
                ]
            }
        };

        async function hashPassword(pass) {
            const encoder = new TextEncoder();
            const cleanPass = pass.trim().toLowerCase();
            const data = encoder.encode("SD_PRIV_CHAT_V2_" + cleanPass);
            const hashBuffer = await crypto.subtle.digest('SHA-256', data);
            const hashArray = Array.from(new Uint8Array(hashBuffer));
            return "rm-" + hashArray.map(b => b.toString(16).padStart(2, '0')).join('').substring(0, 24);
        }

        async function enterRoom() {
            const pass = document.getElementById('secretPass').value;
            if (pass.trim().length < 4) {
                document.getElementById('statusMsg').innerText = "الرجاء إدخال رمز لا يقل عن 4 خانات";
                return;
            }
            wipeSeconds = parseInt(document.getElementById('autoWipeTime').value);
            document.getElementById('statusMsg').innerText = "جاري تأمين الاتصال...";
            const roomId = await hashPassword(pass);

            peer = new Peer(roomId, peerConfig);

            peer.on('open', () => {
                showChatScreen();
                addSystemMsg("تم فتح الغرفة (أنت الطرف الأول). في انتظار دخول الطرف الثاني بنفس الرمز...");
            });

            peer.on('connection', (incomingConn) => {
                if (conn && conn.open) {
                    incomingConn.close();
                    return;
                }
                addSystemMsg("الطرف الثاني يحاول الدخول... جاري الربط الآمن");
                conn = incomingConn;
                setupConnection();
            });

            peer.on('error', (err) => {
                if (err.type === 'unavailable-id') {
                    peer.destroy();
                    joinAsGuest(roomId);
                } else {
                    document.getElementById('statusMsg').innerText = "تعذر الاتصال بالسيرفر، تأكد من الإنترنت.";
                }
            });
        }

        function joinAsGuest(roomId) {
            peer = new Peer(peerConfig);
            peer.on('open', () => {
                showChatScreen();
                addSystemMsg("تم العثور على الغرفة (أنت الطرف الثاني). جاري الربط...");
                conn = peer.connect(roomId, { reliable: true });
                setupConnection();
            });
            peer.on('error', () => {
                wipeAndExit("فشل الاتصال بالغرفة، حاول مرة أخرى.");
            });
        }

        function setupConnection() {
            conn.on('open', () => {
                document.getElementById('connDot').classList.add('online');
                document.getElementById('connText').innerText = "متصل (مشفّر)";
                const input = document.getElementById('msgInput');
                input.disabled = false;
                input.placeholder = "اكتب رسالتك هنا...";
                document.getElementById('sendBtn').disabled = false;
                addSystemMsg("✅ تم الربط بنجاح! يمكنكم الكتابة الآن.");
                resetTimer();
            });

            conn.on('data', (data) => {
                addMessage(data, 'them');
                resetTimer();
            });

            conn.on('close', () => {
                wipeAndExit("انقطع اتصال الطرف الآخر — تم مسح المحادثة تلقائياً.");
            });

            conn.on('error', () => {
                wipeAndExit("حدث خطأ في الاتصال — تم مسح الجلسة.");
            });
        }

        function sendMessage() {
            const input = document.getElementById('msgInput');
            const text = input.value.trim();
            if (!text || !conn || !conn.open) return;
            conn.send(text);
            addMessage(text, 'me');
            input.value = '';
            resetTimer();
        }

        function addMessage(text, sender) {
            const box = document.getElementById('chatBox');
            const div = document.createElement('div');
            div.className = `msg ${sender}`;
            div.innerText = text;
            box.appendChild(div);
            box.scrollTop = box.scrollHeight;
        }

        function addSystemMsg(text) {
            const box = document.getElementById('chatBox');
            const div = document.createElement('div');
            div.className = 'sys-msg';
            div.innerText = text;
            box.appendChild(div);
            box.scrollTop = box.scrollHeight;
        }

        function showChatScreen() {
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('chatScreen').style.display = 'flex';
        }

        function resetTimer() {
            clearInterval(countdownInterval);
            remainingSeconds = wipeSeconds;
            updateTimerUI();
            countdownInterval = setInterval(() => {
                remainingSeconds--;
                updateTimerUI();
                if (remainingSeconds <= 0) {
                    wipeAndExit("انتهى وقت الخمول — تم مسح المحادثة تلقائياً.");
                }
            }, 1000);
        }

        function updateTimerUI() {
            document.getElementById('countdownDisplay').innerText = `مسح: ${remainingSeconds}ث`;
        }

        function wipeAndExit(reason) {
            clearInterval(countdownInterval);
            if (conn) { try { conn.close(); } catch(e){} conn = null; }
            if (peer) { try { peer.destroy(); } catch(e){} peer = null; }
            document.getElementById('chatBox').innerHTML = '';
            const input = document.getElementById('msgInput');
            input.value = '';
            input.disabled = true;
            input.placeholder = "انتظر اكتمال الربط...";
            document.getElementById('sendBtn').disabled = true;
            document.getElementById('connDot').classList.remove('online');
            document.getElementById('connText').innerText = "غير متصل";
            document.getElementById('countdownDisplay').innerText = "--";
            document.getElementById('chatScreen').style.display = 'none';
            document.getElementById('loginScreen').style.display = 'block';
            document.getElementById('statusMsg').innerText = reason || "";
        }

        document.addEventListener("visibilitychange", () => {
            if (document.visibilityState === "hidden" && conn && conn.open) {
                wipeAndExit("تم إغلاق التطبيق ومسح الجلسة للأمان.");
            }
        });
    </script>
</body>
</html>
