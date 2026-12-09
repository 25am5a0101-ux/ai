# ai
ai profficional website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VAMSI AI - Your AI Assistant</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, sans-serif;
}

body {
    background: #101116;
    color: white;
    height: 100vh;
    overflow: hidden;
}

/* Main Layout */
.app {
    display: flex;
    height: 100vh;
}

/* Sidebar */
.sidebar {
    width: 260px;
    background: #18191f;
    padding: 20px;
    display: flex;
    flex-direction: column;
    border-right: 1px solid #292a33;
    transition: 0.3s;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    margin-bottom: 30px;
    background: linear-gradient(90deg, #8c7bff, #38d9ff);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
}

.new-chat {
    padding: 13px;
    background: #292b36;
    color: white;
    border: 1px solid #414351;
    border-radius: 12px;
    cursor: pointer;
    text-align: left;
    font-size: 15px;
    margin-bottom: 25px;
}

.new-chat:hover {
    background: #373947;
}

.side-title {
    font-size: 12px;
    color: #888b9c;
    margin-bottom: 15px;
    text-transform: uppercase;
}

.history {
    overflow-y: auto;
    flex: 1;
}

.history-item {
    padding: 12px;
    color: #c4c5d0;
    border-radius: 9px;
    cursor: pointer;
    font-size: 14px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.history-item:hover {
    background: #292b36;
}

.profile {
    padding-top: 18px;
    border-top: 1px solid #33343d;
    color: #c6c6d0;
    font-size: 14px;
}

/* Main Content */
.main {
    flex: 1;
    display: flex;
    flex-direction: column;
    min-width: 0;
}

.topbar {
    height: 65px;
    border-bottom: 1px solid #292a33;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 25px;
}

.menu-btn {
    display: none;
    border: none;
    background: transparent;
    color: white;
    font-size: 24px;
    cursor: pointer;
}

.model {
    color: #e2e2ed;
    font-weight: 600;
    font-size: 15px;
}

.top-right {
    color: #999aaa;
    font-size: 13px;
}

/* Chat Area */
.chat-area {
    flex: 1;
    overflow-y: auto;
    padding: 30px 20px;
}

.welcome {
    max-width: 750px;
    margin: 12vh auto 0;
    text-align: center;
}

.welcome h1 {
    font-size: clamp(30px, 5vw, 45px);
    margin-bottom: 15px;
    background: linear-gradient(90deg, #ffffff, #9a8cff, #46d8ff);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
}

.welcome p {
    color: #9698a9;
    font-size: 16px;
    margin-bottom: 40px;
}

.suggestions {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
}

.suggestion {
    background: #1b1c24;
    border: 1px solid #30313c;
    border-radius: 14px;
    padding: 20px;
    text-align: left;
    cursor: pointer;
    transition: 0.2s;
    color: white;
}

.suggestion:hover {
    background: #272936;
    border-color: #8277ec;
    transform: translateY(-3px);
}

.suggestion h3 {
    font-size: 15px;
    margin-bottom: 8px;
}

.suggestion p {
    font-size: 13px;
    color: #9294a5;
    margin: 0;
}

/* Messages */
.messages {
    max-width: 800px;
    margin: auto;
}

.message {
    display: flex;
    gap: 13px;
    margin-bottom: 27px;
    line-height: 1.7;
    animation: appear 0.3s ease;
}

@keyframes appear {
    from { opacity: 0; transform: translateY(8px); }
    to { opacity: 1; transform: translateY(0); }
}

.avatar {
    width: 34px;
    height: 34px;
    min-width: 34px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    font-size: 16px;
}

.user-avatar {
    background: #393c50;
}

.ai-avatar {
    background: linear-gradient(135deg, #7665ef, #24bde5);
}

.message-content {
    flex: 1;
    min-width: 0;
    color: #e5e5ed;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

.message-name {
    font-weight: 600;
    font-size: 13px;
    margin-bottom: 5px;
    color: #a5a6b6;
}

.typing {
    color: #999;
    font-size: 14px;
    padding: 10px 0;
}

/* Input Area */
.input-section {
    padding: 15px 20px 22px;
}

.input-box {
    max-width: 800px;
    margin: auto;
    background: #20212a;
    border: 1px solid #41424e;
    border-radius: 18px;
    padding: 12px 14px;
    display: flex;
    align-items: flex-end;
    gap: 12px;
    transition: 0.2s;
}

.input-box:focus-within {
    border-color: #8276ef;
}

textarea {
    flex: 1;
    background: transparent;
    border: none;
    outline: none;
    color: white;
    resize: none;
    font-size: 15px;
    line-height: 1.5;
    max-height: 150px;
    min-height: 28px;
    padding: 5px 0;
}

textarea::placeholder {
    color: #858797;
}

.send-btn {
    width: 38px;
    height: 38px;
    border: none;
    border-radius: 11px;
    background: linear-gradient(135deg, #8875f5, #4b9cf2);
    color: white;
    font-size: 19px;
    cursor: pointer;
}

.send-btn:hover {
    opacity: 0.85;
}

.send-btn:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

.disclaimer {
    text-align: center;
    color: #737586;
    font-size: 11px;
    margin-top: 12px;
}

/* Mobile */
@media(max-width: 700px) {
    .sidebar {
        position: fixed;
        left: -270px;
        top: 0;
        bottom: 0;
        z-index: 10;
    }

    .sidebar.active {
        left: 0;
    }

    .menu-btn {
        display: block;
    }

    .topbar {
        padding: 0 15px;
    }

    .suggestions {
        grid-template-columns: 1fr;
    }

    .welcome {
        margin-top: 8vh;
    }

    .chat-area {
        padding: 20px 13px;
    }

    .input-section {
        padding: 10px 12px 15px;
    }
}
</style>
</head>

<body>

<div class="app">

    <!-- Sidebar -->
    <aside class="sidebar" id="sidebar">

        <div class="logo">✦ Nova AI</div>

        <button class="new-chat" onclick="newChat()">
            + &nbsp; New Chat
        </button>

        <div class="side-title">Recent Chats</div>

        <div class="history" id="history"></div>

        <div class="profile">
            👤 &nbsp; My Account
        </div>

    </aside>

    <!-- Main -->
    <main class="main">

        <header class="topbar">

            <div style="display:flex;align-items:center;gap:15px;">
                <button class="menu-btn" onclick="toggleSidebar()">☰</button>
                <div class="model">Nova AI <span style="color:#8586a0">▼</span></div>
            </div>

            <div class="top-right">AI Assistant</div>

        </header>

        <!-- Chat Area -->
        <section class="chat-area" id="chatArea">

            <div class="welcome" id="welcome">

                <h1>What can I help you with?</h1>

                <p>Your intelligent AI assistant for learning, creating and exploring.</p>

                <div class="suggestions">

                    <div class="suggestion" onclick="suggest('Explain Artificial Intelligence in simple words')">
                        <h3>✦ Learn something</h3>
                        <p>Explain complex topics in simple words.</p>
                    </div>

                    <div class="suggestion" onclick="suggest('Write a professional website using HTML CSS and JavaScript')">
                        <h3>⌘ Build something</h3>
                        <p>Create websites and write code.</p>
                    </div>

                    <div class="suggestion" onclick="suggest('Give me creative business ideas')">
                        <h3>✧ Get creative</h3>
                        <p>Explore fresh ideas and inspiration.</p>
                    </div>

                    <div class="suggestion" onclick="suggest('Create a study plan for programming')">
                        <h3>◈ Study smarter</h3>
                        <p>Learn new skills and prepare for exams.</p>
                    </div>

                </div>
            </div>

            <div class="messages" id="messages"></div>

        </section>

        <!-- Input -->
        <footer class="input-section">

            <div class="input-box">

                <textarea
                    id="userInput"
                    placeholder="Message Nova AI..."
                    rows="1"
                    oninput="resizeInput()"
                    onkeydown="handleKey(event)"
                ></textarea>

                <button class="send-btn" id="sendBtn" onclick="sendMessage()">
                    ↑
                </button>

            </div>

            <div class="disclaimer">
                Nova AI demo · Connect an AI API for real AI responses.
            </div>

        </footer>

    </main>

</div>

<script>

const input = document.getElementById("userInput");
const messages = document.getElementById("messages");
const welcome = document.getElementById("welcome");
const chatArea = document.getElementById("chatArea");
const historyBox = document.getElementById("history");
const sendBtn = document.getElementById("sendBtn");

let chatHistory = [];
let isThinking = false;

function resizeInput() {
    input.style.height = "auto";
    input.style.height = Math.min(input.scrollHeight, 150) + "px";
}

function handleKey(event) {
    if (event.key === "Enter" && !event.shiftKey) {
        event.preventDefault();
        sendMessage();
    }
}

function suggest(text) {
    input.value = text;
    sendMessage();
}

function toggleSidebar() {
    document.getElementById("sidebar").classList.toggle("active");
}

function addMessage(text, sender) {

    const message = document.createElement("div");
    message.className = "message";

    const avatar = document.createElement("div");
    avatar.className = "avatar " +
        (sender === "user" ? "user-avatar" : "ai-avatar");

    avatar.textContent = sender === "user" ? "👤" : "✦";

    const content = document.createElement("div");
    content.className = "message-content";

    const name = document.createElement("div");
    name.className = "message-name";
    name.textContent = sender === "user" ? "You" : "Nova AI";

    const body = document.createElement("div");
    body.textContent = text;

    content.appendChild(name);
    content.appendChild(body);

    message.appendChild(avatar);
    message.appendChild(content);

    messages.appendChild(message);

    chatArea.scrollTop = chatArea.scrollHeight;

    return body;
}

function showTyping() {

    const typing = document.createElement("div");
    typing.className = "typing";
    typing.id = "typing";
    typing.textContent = "✦ Nova AI is thinking...";

    messages.appendChild(typing);
    chatArea.scrollTop = chatArea.scrollHeight;
}

function removeTyping() {
    const typing = document.getElementById("typing");
    if (typing) typing.remove();
}

// Demo response only: replace with a real AI API to get
// intelligent responses to arbitrary questions.
function demoResponse(question) {

    const q = question.toLowerCase();

    if (q.includes("hello") || q.includes("hi")) {
        return "Hello! 👋 Welcome to Nova AI. How can I help you today?";
    }

    if (q.includes("who are you") || q.includes("your name")) {
        return "I am Nova AI, a chatbot website demo. I am designed to help with learning, coding and creative tasks.";
    }

    if (q.includes("html")) {
        return "HTML stands for HyperText Markup Language. It is used to create the structure of web pages. You can combine HTML with CSS for design and JavaScript for interactivity.";
    }

    if (q.includes("css")) {
        return "CSS stands for Cascading Style Sheets. It controls the colors, layouts, fonts, spacing and overall appearance of a website.";
    }

    if (q.includes("javascript") || q.includes("java")) {
        return "JavaScript is a programming language used to add functionality and interactivity to websites. It can handle events, update content and communicate with servers.";
    }

    if (q.includes("website")) {
        return "To build a professional website, start with HTML for structure, CSS for styling and JavaScript for interactive features. You can later add a backend and database.";
    }

    if (q.includes("thank")) {
        return "You're welcome! 😊 Feel free to ask me something else.";
    }

    return "Thanks for your message! This is the Nova AI frontend demo. To answer general questions intelligently like ChatGPT or Gemini, connect this website to a real AI model through a secure backend API.";
}

function updateHistory(question) {

    const item = document.createElement("div");
    item.className = "history-item";
    item.textContent = "💬 " + question;

    item.onclick = () => {
        newChat();
        input.value = question;
        sendMessage();
    };

    historyBox.prepend(item);
}

async function sendMessage() {

    const text = input.value.trim();

    if (!text || isThinking) return;

    welcome.style.display = "none";

    addMessage(text, "user");

    if (chatHistory.length === 0) {
        updateHistory(text);
    }

    chatHistory.push({
        role: "user",
        content: text
    });

    input.value = "";
    input.style.height = "auto";

    isThinking = true;
    sendBtn.disabled = true;

    showTyping();

    // Simulated response for frontend demonstration.
    await new Promise(resolve => setTimeout(resolve, 900));

    removeTyping();

    const answer = demoResponse(text);

    addMessage(answer, "ai");

    chatHistory.push({
        role: "assistant",
        content: answer
    });

    isThinking = false;
    sendBtn.disabled = false;

    input.focus();
}

function newChat() {

    messages.innerHTML = "";
    welcome.style.display = "block";

    chatHistory = [];

    input.value = "";
    input.style.height = "auto";

    document.getElementById("sidebar").classList.remove("active");
}

</script>

</body>
</html>
