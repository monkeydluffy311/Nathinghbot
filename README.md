<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Universal AI Chat</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
    <style>
        /* Hide scrollbars but allow scrolling */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* Custom transitions */
        .sidebar-transition { transition: transform 0.3s ease-in-out; }
        
        /* Loading Screen */
        #loading {
            position: fixed;
            inset: 0;
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            font-family: sans-serif;
        }

        .dark #loading { background: #1e1e1e; color: white; }

        /* Mobile specific fixes */
        body { -webkit-tap-highlight-color: transparent; }
        
        /* Markdown Styling */
        .prose pre { background: #f3f4f6; padding: 1rem; border-radius: 0.5rem; overflow-x: auto; margin: 0.5rem 0; }
        .dark .prose pre { background: #2d2d2d; color: #e5e7eb; }
        .prose code { font-family: monospace; font-size: 0.9em; }
        .prose p { margin-bottom: 0.75rem; }
    </style>
</head>
<body class="bg-gray-50 dark:bg-zinc-900 text-gray-900 dark:text-gray-100 min-h-screen flex flex-col">

    <div id="loading">
        <div class="flex flex-col items-center">
            <div class="w-12 h-12 border-4 border-blue-500 border-t-transparent rounded-full animate-spin mb-4"></div>
            <p class="font-medium">Initializing AI Interface...</p>
        </div>
    </div>

    <div id="app" class="hidden flex flex-1 overflow-hidden h-screen">
        
        <aside id="sidebar" class="sidebar-transition fixed inset-y-0 left-0 z-50 w-72 bg-white dark:bg-zinc-800 border-r border-gray-200 dark:border-zinc-700 transform -translate-x-full lg:translate-x-0 lg:static flex flex-col">
            <div class="p-4 flex items-center justify-between border-b border-gray-200 dark:border-zinc-700">
                <button onclick="createNewChat()" class="flex items-center gap-2 px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded-full transition-colors w-full justify-center shadow-sm">
                    <span>+</span> <span class="text-sm font-medium">New Chat</span>
                </button>
            </div>
            
            <div id="chat-list" class="flex-1 overflow-y-auto p-2 space-y-1 no-scrollbar">
                </div>

            <div class="p-4 border-t border-gray-200 dark:border-zinc-700 space-y-2">
                <button onclick="toggleDarkMode()" class="flex items-center gap-3 w-full p-2 hover:bg-gray-100 dark:hover:bg-zinc-700 rounded-lg transition-colors">
                    <span id="dark-mode-icon">🌙</span> <span class="text-sm">Theme</span>
                </button>
                <button onclick="openSettings()" class="flex items-center gap-3 w-full p-2 hover:bg-gray-100 dark:hover:bg-zinc-700 rounded-lg transition-colors">
                    <span>⚙️</span> <span class="text-sm">Settings</span>
                </button>
            </div>
        </aside>

        <main class="flex-1 flex flex-col min-w-0 relative h-full">
            
            <header class="h-14 border-b border-gray-200 dark:border-zinc-700 flex items-center px-4 justify-between bg-white/80 dark:bg-zinc-900/80 backdrop-blur-md sticky top-0 z-30">
                <div class="flex items-center gap-3">
                    <button onclick="toggleSidebar()" class="lg:hidden p-2 hover:bg-gray-100 dark:hover:bg-zinc-800 rounded-md">
                        ☰
                    </button>
                    <h1 id="current-chat-title" class="font-semibold text-sm truncate max-w-[150px] sm:max-w-xs">New Chat</h1>
                </div>
                <div id="model-badge" class="text-[10px] uppercase tracking-widest bg-gray-100 dark:bg-zinc-800 px-2 py-1 rounded text-gray-500">
                    DeepSeek-R1
                </div>
            </header>

            <div id="messages-container" class="flex-1 overflow-y-auto p-4 space-y-6 no-scrollbar pb-32">
                <div id="welcome-screen" class="h-full flex flex-col items-center justify-center text-center opacity-50 space-y-4">
                    <div class="text-5xl">✨</div>
                    <h2 class="text-xl font-bold">How can I help you today?</h2>
                    <p class="text-sm max-w-xs">Enter your OpenRouter API key in settings to start chatting.</p>
                </div>
            </div>

            <div class="absolute bottom-0 left-0 right-0 p-4 bg-gradient-to-t from-white dark:from-zinc-900 via-white dark:via-zinc-900 to-transparent">
                <div class="max-w-4xl mx-auto relative group">
                    <textarea 
                        id="user-input" 
                        rows="1" 
                        placeholder="Message AI..." 
                        class="w-full p-4 pr-14 rounded-2xl border border-gray-300 dark:border-zinc-600 bg-white dark:bg-zinc-800 shadow-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none resize-none transition-all"
                        oninput="autoGrow(this)"
                        onkeydown="handleKeyDown(event)"
                    ></textarea>
                    <button 
                        id="send-btn"
                        onclick="sendMessage()"
                        class="absolute right-3 bottom-3 p-2 bg-blue-600 text-white rounded-xl hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all shadow-md"
                    >
                        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-5 h-5">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M6 12L3.269 3.126A59.768 59.768 0 0121.485 12 59.77 59.77 0 013.27 20.876L5.999 12zm0 0h7.5" />
                        </svg>
                    </button>
                </div>
            </div>
        </main>
    </div>

    <div id="settings-modal" class="hidden fixed inset-0 z-[100] bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-zinc-800 rounded-2xl w-full max-w-md shadow-2xl overflow-hidden">
            <div class="p-6 space-y-4">
                <div class="flex justify-between items-center">
                    <h3 class="text-lg font-bold">Settings</h3>
                    <button onclick="closeSettings()" class="text-2xl">&times;</button>
                </div>
                
                <div class="space-y-4">
                    <div>
                        <label class="block text-xs font-bold uppercase mb-1 opacity-60">OpenRouter API Key</label>
                        <input type="password" id="api-key-input" class="w-full p-2 rounded bg-gray-100 dark:bg-zinc-700 border-none outline-none focus:ring-2 focus:ring-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase mb-1 opacity-60">Model Identifier</label>
                        <input type="text" id="model-input" placeholder="e.g. deepseek/deepseek-r1:free" class="w-full p-2 rounded bg-gray-100 dark:bg-zinc-700 border-none outline-none focus:ring-2 focus:ring-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase mb-1 opacity-60">Global System Prompt</label>
                        <textarea id="system-prompt-input" rows="3" class="w-full p-2 rounded bg-gray-100 dark:bg-zinc-700 border-none outline-none focus:ring-2 focus:ring-blue-500 text-sm"></textarea>
                    </div>
                </div>

                <button onclick="saveSettings()" class="w-full py-3 bg-blue-600 hover:bg-blue-700 text-white font-bold rounded-xl transition-colors mt-2">
                    Save Changes
                </button>
            </div>
        </div>
    </div>

    <script>
        // State Management
        let state = {
            apiKey: localStorage.getItem('api_key') || '',
            model: localStorage.getItem('ai_model') || 'deepseek/deepseek-r1:free',
            systemPrompt: localStorage.getItem('system_prompt') || 'You are a helpful assistant.',
            chats: JSON.parse(localStorage.getItem('chats')) || [],
            currentChatId: null,
            isDark: localStorage.getItem('theme') === 'dark',
            isStreaming: false
        };

        // DOM Elements
        const el = {
            loading: document.getElementById('loading'),
            app: document.getElementById('app'),
            chatList: document.getElementById('chat-list'),
            messages: document.getElementById('messages-container'),
            userInput: document.getElementById('user-input'),
            settingsModal: document.getElementById('settings-modal'),
            sidebar: document.getElementById('sidebar'),
            currentTitle: document.getElementById('current-chat-title'),
            welcome: document.getElementById('welcome-screen'),
            apiKeyInp: document.getElementById('api-key-input'),
            modelInp: document.getElementById('model-input'),
            systemInp: document.getElementById('system-prompt-input'),
            modelBadge: document.getElementById('model-badge')
        };

        // Initialize App
        function init() {
            try {
                if (state.isDark) document.documentElement.classList.add('dark');
                renderChatList();
                updateModelBadge();
                
                // Show app, hide loader
                el.loading.classList.add('hidden');
                el.app.classList.remove('hidden');
                
                // Auto-open newest chat or create one
                if (state.chats.length > 0) {
                    loadChat(state.chats[0].id);
                } else {
                    createNewChat();
                }
            } catch (e) {
                console.error("Init Error:", e);
                alert("Initialization failed. Check console.");
            }
        }

        // --- Core Logic ---

        function saveState() {
            localStorage.setItem('chats', JSON.stringify(state.chats));
            localStorage.setItem('api_key', state.apiKey);
            localStorage.setItem('ai_model', state.model);
            localStorage.setItem('system_prompt', state.systemPrompt);
            localStorage.setItem('theme', state.isDark ? 'dark' : 'light');
        }

        async function sendMessage() {
            const text = el.userInput.value.trim();
            if (!text || state.isStreaming) return;
            if (!state.apiKey) return openSettings();

            const chat = state.chats.find(c => c.id === state.currentChatId);
            
            // Add user message
            const userMsg = { role: 'user', content: text, id: Date.now() };
            chat.messages.push(userMsg);
            
            // Update Title if it's the first message
            if (chat.title === 'New Chat') {
                chat.title = text.substring(0, 30) + (text.length > 30 ? '...' : '');
                renderChatList();
            }

            el.userInput.value = '';
            el.userInput.style.height = 'auto';
            renderMessages();
            
            // Setup AI message placeholder
            const aiMsgId = Date.now() + 1;
            const aiMsg = { role: 'assistant', content: '', id: aiMsgId };
            chat.messages.push(aiMsg);
            state.isStreaming = true;
            
            const aiBubble = createMessageBubble(aiMsg);
            el.messages.appendChild(aiBubble);
            el.messages.scrollTop = el.messages.scrollHeight;

            try {
                const response = await fetch("https://openrouter.ai/api/v1/chat/completions", {
                    method: "POST",
                    headers: {
                        "Authorization": `Bearer ${state.apiKey}`,
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify({
                        model: state.model,
                        messages: [
                            { role: "system", content: state.systemPrompt },
                            ...chat.messages.filter(m => m.content).slice(-10) // Context window
                        ],
                        stream: true
                    })
                });

                const reader = response.body.getReader();
                const decoder = new TextDecoder();
                let fullContent = "";

                while (true) {
                    const { done, value } = await reader.read();
                    if (done) break;

                    const chunk = decoder.decode(value);
                    const lines = chunk.split("\n");

                    for (const line of lines) {
                        if (line.startsWith("data: ")) {
                            const dataStr = line.replace("data: ", "");
                            if (dataStr === "[DONE]") break;
                            try {
                                const data = JSON.parse(dataStr);
                                const content = data.choices[0]?.delta?.content || "";
                                fullContent += content;
                                
                                // Update UI
                                aiMsg.content = fullContent;
                                aiBubble.querySelector('.prose').innerHTML = marked.parse(fullContent);
                                el.messages.scrollTop = el.messages.scrollHeight;
                            } catch (e) {}
                        }
                    }
                }
            } catch (err) {
                aiMsg.content = "⚠️ Error: " + err.message;
                renderMessages();
            } finally {
                state.isStreaming = false;
                saveState();
            }
        }

        // --- UI Rendering ---

        function renderMessages() {
            const chat = state.chats.find(c => c.id === state.currentChatId);
            el.messages.innerHTML = '';
            el.currentTitle.innerText = chat.title;
            
            if (chat.messages.length === 0) {
                el.welcome.classList.remove('hidden');
            } else {
                el.welcome.classList.add('hidden');
                chat.messages.forEach(msg => {
                    el.messages.appendChild(createMessageBubble(msg));
                });
            }
            el.messages.scrollTop = el.messages.scrollHeight;
        }

        function createMessageBubble(msg) {
            const div = document.createElement('div');
            div.className = `flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'} animate-in fade-in duration-300`;
            
            const content = `
                <div class="max-w-[85%] sm:max-w-[70%] p-4 rounded-2xl shadow-sm ${
                    msg.role === 'user' 
                    ? 'bg-blue-600 text-white rounded-tr-none' 
                    : 'bg-white dark:bg-zinc-800 border border-gray-200 dark:border-zinc-700 rounded-tl-none'
                }">
                    <div class="prose dark:prose-invert text-sm break-words">
                        ${marked.parse(msg.content || '...')}
                    </div>
                </div>
            `;
            div.innerHTML = content;
            return div;
        }

        function renderChatList() {
            el.chatList.innerHTML = '';
            state.chats.forEach(chat => {
                const isActive = chat.id === state.currentChatId;
                const item = document.createElement('div');
                item.className = `group flex items-center justify-between p-3 rounded-xl cursor-pointer transition-all ${
                    isActive ? 'bg-blue-50 dark:bg-blue-900/20 text-blue-600' : 'hover:bg-gray-100 dark:hover:bg-zinc-700'
                }`;
                item.onclick = () => loadChat(chat.id);
                
                item.innerHTML = `
                    <div class="flex items-center gap-3 truncate">
                        <span>💬</span>
                        <span class="text-sm font-medium truncate">${chat.title}</span>
                    </div>
                    <button onclick="event.stopPropagation(); deleteChat(${chat.id})" class="opacity-0 group-hover:opacity-100 p-1 hover:bg-red-100 dark:hover:bg-red-900/30 rounded text-red-500 transition-opacity">
                        🗑️
                    </button>
                `;
                el.chatList.appendChild(item);
            });
        }

        // --- Actions ---

        function createNewChat() {
            const id = Date.now();
            state.chats.unshift({
                id,
                title: 'New Chat',
                messages: []
            });
            state.currentChatId = id;
            saveState();
            renderChatList();
            renderMessages();
            if (window.innerWidth < 1024) toggleSidebar();
        }

        function loadChat(id) {
            state.currentChatId = id;
            renderChatList();
            renderMessages();
            if (window.innerWidth < 1024) toggleSidebar();
        }

        function deleteChat(id) {
            state.chats = state.chats.filter(c => c.id !== id);
            if (state.currentChatId === id) {
                state.currentChatId = state.chats.length > 0 ? state.chats[0].id : null;
            }
            if (!state.currentChatId) createNewChat();
            saveState();
            renderChatList();
            renderMessages();
        }

        function toggleSidebar() {
            const isHidden = el.sidebar.classList.contains('-translate-x-full');
            if (isHidden) {
                el.sidebar.classList.remove('-translate-x-full');
            } else {
                el.sidebar.classList.add('-translate-x-full');
            }
        }

        function toggleDarkMode() {
            state.isDark = !state.isDark;
            document.documentElement.classList.toggle('dark');
            document.getElementById('dark-mode-icon').innerText = state.isDark ? '☀️' : '🌙';
            saveState();
        }

        // --- Settings ---

        function openSettings() {
            el.apiKeyInp.value = state.apiKey;
            el.modelInp.value = state.model;
            el.systemInp.value = state.systemPrompt;
            el.settingsModal.classList.remove('hidden');
        }

        function closeSettings() {
            el.settingsModal.classList.add('hidden');
        }

        function saveSettings() {
            state.apiKey = el.apiKeyInp.value.trim();
            state.model = el.modelInp.value.trim() || 'deepseek/deepseek-r1:free';
            state.systemPrompt = el.systemInp.value.trim();
            saveState();
            updateModelBadge();
            closeSettings();
        }

        function updateModelBadge() {
            el.modelBadge.innerText = state.model.split('/')[1]?.split(':')[0] || state.model;
        }

        // --- Helpers ---

        function autoGrow(element) {
            element.style.height = "auto";
            element.style.height = (element.scrollHeight) + "px";
            if (element.scrollHeight > 200) {
                element.style.overflowY = "auto";
                element.style.height = "200px";
            } else {
                element.style.overflowY = "hidden";
            }
        }

        function handleKeyDown(e) {
            if (e.key === 'Enter' && !e.shiftKey && window.innerWidth > 768) {
                e.preventDefault();
                sendMessage();
            }
        }

        // Boot
        window.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
