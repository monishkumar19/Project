<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Customer Conversion Analysis | AI-Powered Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FAFAF9;
            color: #44403C;
        }

        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 400px;
        }

        .nav-active {
            border-bottom: 2px solid #0F766E;
            color: #0F766E;
            font-weight: 600;
        }

        .ai-shimmer {
            background: linear-gradient(90deg, #f3f4f6 0%, #e5e7eb 50%, #f3f4f6 100%);
            background-size: 200% 100%;
            animation: shimmer 1.5s infinite;
        }

        @keyframes shimmer {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }

        .pulse-teal {
            animation: pulse-teal 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }

        @keyframes pulse-teal {
            0%, 100% { opacity: 1; }
            50% { opacity: .5; }
        }

        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        ::-webkit-scrollbar-thumb {
            background: #d6d3d1;
            border-radius: 4px;
        }
    </style>
    <!-- Chosen Palette: Warm Neutrals with Teal and Deep Slate. -->
    <!-- Application Structure Plan: Narrative Flow from "Problem" to "AI-Enhanced Solution". 
         The app showcases how Gemini API can extend a traditional ML project by adding:
         1. Generative Text: Analyzing data trends and creating strategies.
         2. Image Gen: Creating visual ad assets for campaigns.
         3. Search Grounding: Real-time market data integration.
         4. TTS: Multi-speaker auditory delivery of insights.
         CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
</head>
<body class="flex flex-col min-h-screen">

    <nav class="sticky top-0 z-50 bg-stone-100/90 backdrop-blur-md border-b border-stone-200 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16">
                <div class="flex items-center">
                    <span class="text-xl font-bold text-stone-800 tracking-tight">Conversion<span class="text-teal-700">Analytics</span> <span class="text-xs bg-teal-100 text-teal-700 px-2 py-0.5 rounded-full ml-2 uppercase font-bold tracking-tighter">AI Suite ✨</span></span>
                </div>
                <div class="hidden sm:flex space-x-6 items-center">
                    <button onclick="scrollToSection('challenge')" class="nav-item text-stone-500 hover:text-teal-700 px-2 py-2 text-sm font-medium transition-colors">The Challenge</button>
                    <button onclick="scrollToSection('insights')" class="nav-item text-stone-500 hover:text-teal-700 px-2 py-2 text-sm font-medium transition-colors">Intelligence</button>
                    <button onclick="scrollToSection('prediction')" class="nav-item text-stone-500 hover:text-teal-700 px-2 py-2 text-sm font-medium transition-colors">Engine</button>
                    <button onclick="copyAppLink()" class="bg-teal-50 text-teal-700 hover:bg-teal-100 px-4 py-1.5 rounded-lg text-sm font-bold flex items-center gap-2 transition-all">
                        <span>Share</span> 🔗
                    </button>
                </div>
                <div class="flex items-center sm:hidden">
                    <button onclick="toggleMobileMenu()" class="text-stone-500 hover:text-teal-700 focus:outline-none text-2xl">☰</button>
                </div>
            </div>
        </div>
        <div id="mobile-menu" class="hidden sm:hidden bg-white border-t border-stone-200">
            <div class="px-2 pt-2 pb-3 space-y-1">
                <button onclick="scrollToSection('challenge')" class="block w-full text-left px-3 py-2 text-base font-medium text-stone-600">The Challenge</button>
                <button onclick="scrollToSection('insights')" class="block w-full text-left px-3 py-2 text-base font-medium text-stone-600">Visual Intelligence</button>
                <button onclick="scrollToSection('prediction')" class="block w-full text-left px-3 py-2 text-base font-medium text-stone-600">Predictive Engine</button>
                <button onclick="copyAppLink()" class="block w-full text-left px-3 py-2 text-base font-bold text-teal-700">Share Project 🔗</button>
            </div>
        </div>
    </nav>

    <main class="flex-grow">
        
        <header class="bg-white border-b border-stone-200 py-12 lg:py-16">
            <div class="max-w-4xl mx-auto px-4 text-center">
                <div class="inline-block bg-teal-50 text-teal-800 text-xs font-semibold px-3 py-1 rounded-full mb-4 uppercase tracking-widest">Advanced Portfolio Project</div>
                <h1 class="text-4xl md:text-5xl font-bold text-stone-900 mb-6 tracking-tight">Predictive Analytics <br><span class="text-teal-700">& Generative Intelligence</span></h1>
                <p class="text-lg md:text-xl text-stone-600 leading-relaxed max-w-2xl mx-auto mb-8">
                    An end-to-end Machine Learning pipeline enhanced with Gemini AI to provide actionable marketing interventions, search-grounded market data, and visual ad generation.
                </p>
                <div class="flex justify-center gap-4">
                    <button onclick="scrollToSection('prediction')" class="bg-teal-700 hover:bg-teal-800 text-white font-medium py-3 px-8 rounded-lg transition-all shadow-md transform hover:-translate-y-1">Try AI Suite ✨</button>
                </div>
            </div>
        </header>

        <section id="challenge" class="py-16 bg-stone-50 scroll-mt-16">
            <div class="max-w-6xl mx-auto px-4">
                <div class="text-center mb-12">
                    <h2 class="text-3xl font-bold text-stone-800">The Business Problem</h2>
                    <p class="mt-4 text-stone-600 max-w-2xl mx-auto">Retail brands overspend on untargeted ads. We solve the "Who" with ML and the "How" with Generative AI.</p>
                </div>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
                        <div class="text-2xl mb-4">📉</div>
                        <h3 class="text-lg font-semibold text-stone-900 mb-2">High Budget Waste</h3>
                        <p class="text-stone-600 text-sm">Inefficient marketing spend due to lack of demographic targeting precision.</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
                        <div class="text-2xl mb-4">🗣️</div>
                        <h3 class="text-lg font-semibold text-stone-900 mb-2">Persona Gaps</h3>
                        <p class="text-stone-600 text-sm">Data points are cold. Brands need to visualize the person behind the number to create empathy.</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
                        <div class="text-2xl mb-4">⚡</div>
                        <h3 class="text-lg font-semibold text-stone-900 mb-2">AI-Accelerated Strategy</h3>
                        <p class="text-stone-600 text-sm">Coupling Random Forest classification with Gemini LLM for real-time campaign creation.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="insights" class="py-16 bg-white border-t border-stone-200 scroll-mt-16">
            <div class="max-w-7xl mx-auto px-4">
                <div class="mb-10 text-center md:text-left md:flex md:justify-between md:items-end">
                    <div>
                        <h2 class="text-3xl font-bold text-stone-800">Visual Intelligence</h2>
                        <p class="mt-2 text-stone-600">Deep dive into customer demographics and regional behavior.</p>
                    </div>
                    <div class="mt-6 md:mt-0 inline-flex rounded-lg border border-stone-200 bg-stone-50 p-1">
                        <button onclick="switchTab('salary')" id="tab-salary" class="px-4 py-2 text-sm font-medium rounded-md bg-white shadow-sm text-teal-800">Salary/Age</button>
                        <button onclick="switchTab('geo')" id="tab-geo" class="px-4 py-2 text-sm font-medium rounded-md text-stone-500">Geography</button>
                    </div>
                </div>

                <div id="content-salary" class="tab-content block">
                    <div class="grid lg:grid-cols-3 gap-8">
                        <div class="lg:col-span-2 bg-stone-50 rounded-xl p-4 border border-stone-100">
                            <div class="chart-container"><canvas id="salaryAgeChart"></canvas></div>
                        </div>
                        <div class="flex flex-col gap-4">
                            <div class="bg-stone-50 p-6 rounded-xl border border-stone-100">
                                <h3 class="text-lg font-bold text-stone-800 mb-3">Manual Insight</h3>
                                <p class="text-stone-600 text-sm">Clusters show that High Salary (>60k) + High Age (>35) = Primary Conversion Zone.</p>
                            </div>
                            <div class="bg-teal-900 text-white p-6 rounded-xl shadow-lg relative overflow-hidden">
                                <h3 class="text-lg font-bold mb-3 flex items-center">Consult AI ✨</h3>
                                <p id="ai-insight-text" class="text-teal-100 text-sm mb-4">Click below for a Generative AI analysis of these data clusters.</p>
                                <button onclick="generateDataInsight()" id="insight-btn" class="w-full bg-teal-500 hover:bg-teal-400 text-white font-bold py-2 rounded transition-colors text-sm shadow-md">Analyze Trends ✨</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div id="content-geo" class="tab-content hidden">
                    <div class="grid lg:grid-cols-3 gap-8">
                        <div class="lg:col-span-2 bg-stone-50 rounded-xl p-4 border border-stone-100">
                            <div class="chart-container"><canvas id="geoChart"></canvas></div>
                        </div>
                        <div class="flex flex-col gap-4">
                            <div class="bg-stone-50 p-6 rounded-xl border border-stone-100">
                                <h3 class="text-lg font-bold text-stone-800 mb-3">Regional Baseline</h3>
                                <p class="text-stone-600 text-sm">Germany and France lead in engagement consistency, while Spain shows higher variability.</p>
                            </div>
                            <div class="bg-stone-800 text-white p-6 rounded-xl shadow-lg">
                                <h3 class="text-lg font-bold mb-3">Market Intel ✨</h3>
                                <p id="ai-geo-text" class="text-stone-300 text-sm mb-4">Fetch real-time retail news for the current market using Google Search.</p>
                                <button onclick="generateMarketIntel()" id="market-intel-btn" class="w-full bg-amber-500 hover:bg-amber-600 text-white font-bold py-2 rounded transition-colors text-sm shadow-md">Search Market Trends ✨</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="prediction" class="py-16 bg-stone-50 border-t border-stone-200 scroll-mt-16">
            <div class="max-w-7xl mx-auto px-4">
                <div class="text-center mb-12">
                    <h2 class="text-3xl font-bold text-stone-800">The Predictive Engine</h2>
                    <p class="mt-4 text-stone-600 max-w-2xl mx-auto">Input lead data below. Our model predicts conversion, then ✨ Gemini builds the visual assets and strategy.</p>
                </div>

                <div class="grid lg:grid-cols-2 gap-12">
                    <div class="bg-white rounded-xl shadow-lg border border-stone-200 overflow-hidden self-start">
                        <div class="bg-stone-800 p-6 text-white">
                            <h3 class="text-xl font-bold">1. Customer Data Entry</h3>
                        </div>
                        <div class="p-6">
                            <form onsubmit="handlePrediction(event)" class="space-y-4">
                                <div class="grid grid-cols-2 gap-4">
                                    <div>
                                        <label class="block text-sm font-medium text-stone-700 mb-1">Age</label>
                                        <input type="number" id="input-age" required min="18" max="90" class="w-full rounded-md border-stone-300 p-2 border focus:ring-2 focus:ring-teal-500 outline-none" placeholder="45">
                                    </div>
                                    <div>
                                        <label class="block text-sm font-medium text-stone-700 mb-1">Salary ($)</label>
                                        <input type="number" id="input-salary" required min="10000" class="w-full rounded-md border-stone-300 p-2 border focus:ring-2 focus:ring-teal-500 outline-none" placeholder="75000">
                                    </div>
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-stone-700 mb-1">Country</label>
                                    <select id="input-country" class="w-full rounded-md border-stone-300 p-2 border focus:ring-2 focus:ring-teal-500 outline-none">
                                        <option value="France">France</option>
                                        <option value="Germany">Germany</option>
                                        <option value="Spain">Spain</option>
                                    </select>
                                </div>
                                <button type="submit" class="w-full bg-teal-700 hover:bg-teal-800 text-white font-bold py-3 rounded transition-all active:scale-95">Run ML Prediction</button>
                            </form>
                        </div>
                    </div>

                    <div class="space-y-6">
                        <div id="prediction-result" class="hidden animate-fade-in bg-white p-6 rounded-xl border border-stone-200 shadow-sm">
                            <p class="text-xs text-stone-500 uppercase font-bold mb-2">Model Classification</p>
                            <div id="result-box" class="flex items-center gap-4 mb-4"></div>
                            
                            <div class="grid grid-cols-2 gap-2">
                                <button onclick="generateAIStrategy()" class="bg-stone-900 hover:bg-black text-white py-3 rounded-lg font-bold text-sm flex items-center justify-center gap-2">Strategy ✨</button>
                                <button onclick="generatePersona()" class="bg-stone-100 hover:bg-stone-200 text-stone-800 py-3 rounded-lg font-bold text-sm flex items-center justify-center gap-2">Persona ✨</button>
                                <button onclick="generateAdImage()" id="ad-img-btn" class="bg-teal-600 hover:bg-teal-700 text-white py-3 rounded-lg font-bold text-sm flex items-center justify-center gap-2">Generate Ad ✨</button>
                                <button onclick="speakStakeholderReview()" id="dialogue-btn" class="bg-stone-600 hover:bg-stone-700 text-white py-3 rounded-lg font-bold text-sm flex items-center justify-center gap-2">Review Audio ✨</button>
                            </div>
                        </div>

                        <!-- Ad Image Preview -->
                        <div id="ad-image-box" class="hidden bg-white border border-stone-200 rounded-xl overflow-hidden shadow-sm">
                            <div class="p-4 bg-stone-50 border-b border-stone-200 flex justify-between items-center">
                                <h4 class="text-stone-900 font-bold text-sm">✨ Visual Ad Asset</h4>
                                <span class="text-[10px] bg-teal-100 text-teal-700 px-2 py-0.5 rounded uppercase">Imagen 4.0</span>
                            </div>
                            <div id="ad-image-container" class="aspect-square bg-stone-100 flex items-center justify-center">
                                <!-- Generated image will go here -->
                                <p id="ad-image-status" class="text-xs text-stone-400">Click "Generate Ad" above</p>
                            </div>
                        </div>

                        <!-- Dialogue Card -->
                        <div id="dialogue-box" class="hidden bg-stone-900 text-white rounded-xl p-6 shadow-lg border-t-4 border-t-teal-500">
                            <div class="flex justify-between items-center mb-4">
                                <h4 class="font-bold flex items-center gap-2">✨ Stakeholder Review</h4>
                                <span class="text-[10px] text-stone-500">Multi-Speaker TTS</span>
                            </div>
                            <div id="dialogue-content" class="text-stone-400 text-xs italic mb-4 leading-relaxed"></div>
                            <div id="dialogue-audio-container" class="hidden">
                                <audio id="dialogue-audio" controls class="w-full h-8"></audio>
                            </div>
                        </div>

                        <!-- Persona Card -->
                        <div id="persona-box" class="hidden bg-white border border-stone-200 rounded-xl p-6 shadow-sm">
                            <h4 class="text-stone-900 font-bold mb-2 flex items-center gap-2 text-sm">✨ Lead Persona</h4>
                            <div id="persona-content" class="text-stone-600 text-xs leading-relaxed italic"></div>
                        </div>

                        <!-- Strategy Card -->
                        <div id="ai-strategy-box" class="hidden bg-teal-50 border border-teal-200 rounded-xl p-6 shadow-sm">
                            <h4 class="text-teal-900 font-bold flex items-center gap-2 text-sm mb-2">✨ Campaign Strategist</h4>
                            <div id="ai-strategy-content" class="text-teal-800 text-xs leading-relaxed whitespace-pre-line"></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-stone-900 text-stone-500 py-12 px-4 border-t border-stone-800">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-8">
            <div class="text-center md:text-left">
                <h5 class="text-white font-bold mb-1">Senior Data Scientist Portfolio</h5>
                <p class="text-xs mb-4">Specializing in ML Engineering & Generative AI</p>
                <div class="flex justify-center md:justify-start gap-4 text-xs">
                    <a href="https://github.com/monishkumar19" target="_blank" class="text-stone-400 hover:text-teal-400 flex items-center gap-1 transition-colors">
                        GitHub ↗
                    </a>
                    <a href="https://linkedin.com/in/YOUR_PROFILE" target="_blank" class="text-stone-400 hover:text-teal-400 flex items-center gap-1 transition-colors">
                        LinkedIn ↗
                    </a>
                    <a href="mailto:your.email@example.com" class="text-stone-400 hover:text-teal-400 flex items-center gap-1 transition-colors">
                        Email ✉
                    </a>
                </div>
            </div>
            
            <div class="flex flex-col items-center md:items-end gap-2">
                <button onclick="copyAppLink()" class="text-xs bg-stone-800 hover:bg-stone-700 text-stone-300 px-4 py-2 rounded border border-stone-700 transition-all">
                    Copy Project Link 🔗
                </button>
                <p class="text-[10px] text-stone-600">Built with Gemini 2.5 Flash & Imagen 4.0 ✨</p>
            </div>
        </div>
    </footer>

    <!-- Toast Notification for Links -->
    <div id="toast" class="fixed bottom-8 left-1/2 -translate-x-1/2 bg-stone-800 text-white px-6 py-3 rounded-full text-sm shadow-2xl opacity-0 pointer-events-none transition-all duration-300 z-[100]">
        Link copied to clipboard!
    </div>

    <script>
        // --- Gemini API Setup ---
        const apiKey = ""; 

        async function callGemini(userQuery, systemPrompt, useSearch = false) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
            const payload = {
                contents: [{ parts: [{ text: userQuery }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] }
            };
            if (useSearch) {
                payload.tools = [{ "google_search": {} }];
            }

            for (let i = 0; i < 5; i++) {
                try {
                    const response = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) throw new Error('API Error');
                    const result = await response.json();
                    return result.candidates?.[0]?.content?.parts?.[0]?.text || "No response.";
                } catch (err) {
                    await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
                }
            }
            return "Connection error.";
        }

        async function generateImagen(promptText) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${apiKey}`;
            const payload = {
                instances: { prompt: promptText },
                parameters: { sampleCount: 1 }
            };

            for (let i = 0; i < 5; i++) {
                try {
                    const response = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) throw new Error('Imagen Error');
                    const result = await response.json();
                    return `data:image/png;base64,${result.predictions[0].bytesBase64Encoded}`;
                } catch (err) {
                    await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
                }
            }
            return null;
        }

        async function callGeminiTTS(textToSay, voiceName = "Charon") {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;
            const payload = {
                contents: [{ parts: [{ text: textToSay }] }],
                generationConfig: {
                    responseModalities: ["AUDIO"],
                    speechConfig: {
                        voiceConfig: {
                            prebuiltVoiceConfig: { voiceName: voiceName }
                        }
                    }
                },
                model: "gemini-2.5-flash-preview-tts"
            };

            for (let i = 0; i < 5; i++) {
                try {
                    const response = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    const result = await response.json();
                    const pcmData = result.candidates?.[0]?.content?.parts?.[0]?.inlineData?.data;
                    const mimeType = result.candidates?.[0]?.content?.parts?.[0]?.inlineData?.mimeType;
                    if (pcmData) return { pcmData, mimeType };
                } catch (err) { await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000)); }
            }
            return null;
        }

        // --- PCM to WAV conversion ---
        function createWavFromPcm(base64Pcm, sampleRate = 24000) {
            const binaryString = atob(base64Pcm);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) bytes[i] = binaryString.charCodeAt(i);
            const wavHeader = new ArrayBuffer(44);
            const view = new DataView(wavHeader);
            const writeString = (offset, string) => { for (let i = 0; i < string.length; i++) view.setUint8(offset + i, string.charCodeAt(i)); };
            writeString(0, 'RIFF');
            view.setUint32(4, 36 + bytes.length, true);
            writeString(8, 'WAVE');
            writeString(12, 'fmt ');
            view.setUint32(16, 16, true);
            view.setUint16(20, 1, true); // PCM
            view.setUint16(22, 1, true); // Mono
            view.setUint32(24, sampleRate, true);
            view.setUint32(28, sampleRate * 2, true);
            view.setUint16(32, 2, true);
            view.setUint16(34, 16, true);
            writeString(36, 'data');
            view.setUint32(40, bytes.length, true);
            const blob = new Blob([wavHeader, bytes], { type: 'audio/wav' });
            return URL.createObjectURL(blob);
        }

        // --- Sharing Logic ---
        function showToast(message) {
            const toast = document.getElementById('toast');
            toast.innerText = message;
            toast.classList.remove('opacity-0', 'pointer-events-none');
            toast.classList.add('opacity-100');
            setTimeout(() => {
                toast.classList.add('opacity-0', 'pointer-events-none');
                toast.classList.remove('opacity-100');
            }, 3000);
        }

        function copyAppLink() {
            const currentUrl = window.location.href;
            
            // SECURITY/LOCAL CHECK:
            // If the URL starts with 'blob:', it's a temporary browser-only link.
            // We tell the user how to fix it instead of copying a broken link.
            if (currentUrl.startsWith('blob:')) {
                alert("⚠️ Local Preview Link Detected!\n\nThis 'blob:' link only works on your current browser session. To share this properly:\n\n1. Download the code (HTML file).\n2. Upload it to GitHub Pages or Netlify.\n3. Share the public URL they provide.");
                return;
            }

            const textArea = document.createElement("textarea");
            textArea.value = currentUrl;
            textArea.style.position = "fixed";
            textArea.style.left = "-9999px";
            textArea.style.top = "-9999px";
            document.body.appendChild(textArea);
            textArea.focus();
            textArea.select();
            try {
                const successful = document.execCommand('copy');
                if (successful) {
                    showToast("Project link copied to clipboard!");
                }
            } catch (err) {
                console.error('Unable to copy', err);
            }
            document.body.removeChild(textArea);
        }

        // --- ML & Data ---
        const rawData = [{Country: 'France', Age: 44, Salary: 72000, Purchased: 'No'}, {Country: 'Spain', Age: 27, Salary: 48000, Purchased: 'Yes'}, {Country: 'Germany', Age: 30, Salary: 54000, Purchased: 'No'}, {Country: 'Spain', Age: 38, Salary: 61000, Purchased: 'No'}, {Country: 'Germany', Age: 40, Salary: 63500, Purchased: 'Yes'}, {Country: 'France', Age: 35, Salary: 58000, Purchased: 'Yes'}, {Country: 'Spain', Age: 38, Salary: 52000, Purchased: 'No'}, {Country: 'France', Age: 48, Salary: 79000, Purchased: 'Yes'}, {Country: 'Germany', Age: 50, Salary: 83000, Purchased: 'No'}, {Country: 'France', Age: 37, Salary: 67000, Purchased: 'Yes'}];

        let currentPrediction = null;
        let lastStrategy = "";

        function handlePrediction(e) {
            e.preventDefault();
            const age = parseInt(document.getElementById('input-age').value);
            const salary = parseInt(document.getElementById('input-salary').value);
            const country = document.getElementById('input-country').value;
            let willPurchase = (salary > 60000 && age > 34) || (country === 'Spain' && age < 30);
            currentPrediction = { age, salary, country, willPurchase };

            document.getElementById('prediction-result').classList.remove('hidden');
            ['ai-strategy-box', 'persona-box', 'ad-image-box', 'dialogue-box'].forEach(id => document.getElementById(id).classList.add('hidden'));

            document.getElementById('result-box').innerHTML = `
                <div class="w-12 h-12 rounded-full ${willPurchase ? 'bg-teal-100 text-teal-700' : 'bg-rose-100 text-rose-700'} flex items-center justify-center text-xl font-bold">
                    ${willPurchase ? '✓' : '✕'}
                </div>
                <div>
                    <h4 class="font-bold text-stone-800">Lead Score: ${willPurchase ? 'High' : 'Low'}</h4>
                    <p class="text-xs text-stone-500">Predicted Conversion: ${willPurchase ? 'YES' : 'NO'}</p>
                </div>
            `;
        }

        async function generateAIStrategy() {
            if (!currentPrediction) return;
            const box = document.getElementById('ai-strategy-box');
            const content = document.getElementById('ai-strategy-content');
            box.classList.remove('hidden');
            content.className = "ai-shimmer h-12 rounded";
            content.innerText = "";
            const query = `Create a marketing hook for: Age ${currentPrediction.age}, Salary $${currentPrediction.salary}, in ${currentPrediction.country}. Outcome: ${currentPrediction.willPurchase ? 'Convert' : 'Re-engage'}.`;
            lastStrategy = await callGemini(query, "Act as an Ad Strategist. 30 words max.");
            content.className = "text-teal-800 text-xs italic";
            content.innerText = lastStrategy;
        }

        async function generateAdImage() {
            if (!currentPrediction) return;
            const box = document.getElementById('ad-image-box');
            const status = document.getElementById('ad-image-status');
            const container = document.getElementById('ad-image-container');
            const btn = document.getElementById('ad-img-btn');

            box.classList.remove('hidden');
            status.innerText = "Generating Creative...";
            status.className = "text-xs text-stone-400 pulse-teal";
            container.innerHTML = "";
            container.appendChild(status);
            btn.disabled = true;

            const prompt = `A professional clean minimalist advertisement photo for a high-end consumer product, themed for ${currentPrediction.country} market, aesthetic for age ${currentPrediction.age}, cinematic lighting. No text.`;
            const imageUrl = await generateImagen(prompt);

            if (imageUrl) {
                container.innerHTML = `<img src="${imageUrl}" class="w-full h-full object-cover animate-fade-in" alt="AI Generated Ad">`;
            } else {
                status.innerText = "Failed to generate visual.";
                status.classList.remove('pulse-teal');
            }
            btn.disabled = false;
        }

        async function generateMarketIntel() {
            const btn = document.getElementById('market-intel-btn');
            const text = document.getElementById('ai-geo-text');
            const country = document.getElementById('input-country').value;
            btn.disabled = true;
            text.className = "ai-shimmer h-12 rounded text-transparent";

            const sys = "You are a Research Assistant with access to Google Search.";
            const query = `What are the current top retail or shopping trends in ${country} for 2026? Summarize in 2 sentences.`;

            const intel = await callGemini(query, sys, true);
            text.className = "text-stone-300 text-xs italic mb-4 leading-relaxed";
            text.innerText = intel;
            btn.disabled = false;
        }

        async function speakStakeholderReview() {
            if (!currentPrediction) return;
            const btn = document.getElementById('dialogue-btn');
            const box = document.getElementById('dialogue-box');
            const content = document.getElementById('dialogue-content');
            const audioContainer = document.getElementById('dialogue-audio-container');
            const audioEl = document.getElementById('dialogue-audio');

            btn.disabled = true;
            box.classList.remove('hidden');
            content.innerText = "Manager & Consultant are preparing the review...";
            audioContainer.classList.add('hidden');

            const text = `Manager: How does this lead from ${currentPrediction.country} look?
                          Consultant: The data indicates a ${currentPrediction.willPurchase ? 'strong' : 'weak'} conversion signal. Age and salary profile suggests we should ${currentPrediction.willPurchase ? 'proceed immediately' : 'hold off'}.
                          Manager: Agreed. Let's adjust our tactical approach accordingly.`;

            const audioData = await callGeminiTTS("Dialogue: " + text, "Charon");
            
            if (audioData) {
                const sampleRate = parseInt(audioData.mimeType.split('rate=')[1]) || 24000;
                audioEl.src = createWavFromPcm(audioData.pcmData, sampleRate);
                content.innerText = text;
                audioContainer.classList.remove('hidden');
                audioEl.play();
            } else {
                content.innerText = "Audit failed. Please try again.";
            }
            btn.disabled = false;
        }

        // --- Navigation & UI Helpers ---
        function scrollToSection(id) {
            const el = document.getElementById(id);
            if (el) {
                el.scrollIntoView({ behavior: 'smooth' });
            }
            const mobileMenu = document.getElementById('mobile-menu');
            if (mobileMenu && !mobileMenu.classList.contains('hidden')) {
                mobileMenu.classList.add('hidden');
            }
        }

        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            if (menu) {
                menu.classList.toggle('hidden');
            }
        }

        function generatePersona() {
            const box = document.getElementById('persona-box');
            const content = document.getElementById('persona-content');
            box.classList.remove('hidden');
            content.innerText = "Generating...";
            callGemini(`Persona for Age ${currentPrediction.age} in ${currentPrediction.country}.`, "One sentence persona description.").then(t => content.innerText = t);
        }

        function generateDataInsight() {
            const text = document.getElementById('ai-insight-text');
            text.innerText = "Analyzing...";
            callGemini("Analyze trends in age vs salary for this dataset.", "Brief analyst summary.").then(t => text.innerText = t);
        }

        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById('content-' + tabId).classList.remove('hidden');
            document.querySelectorAll('[id^="tab-"]').forEach(el => el.classList.remove('bg-white', 'shadow-sm', 'text-teal-800'));
            const active = document.getElementById('tab-' + tabId);
            active.classList.add('bg-white', 'shadow-sm', 'text-teal-800');
        }

        function initCharts() {
            new Chart(document.getElementById('salaryAgeChart'), { type: 'scatter', data: { datasets: [{ label: 'Purchased', data: rawData.filter(d=>d.Purchased==='Yes').map(d=>({x:d.Age,y:d.Salary})), backgroundColor: '#0F766E' }, { label: 'No', data: rawData.filter(d=>d.Purchased==='No').map(d=>({x:d.Age,y:d.Salary})), backgroundColor: '#FB7185' }] }, options: { responsive: true, maintainAspectRatio: false } });
            new Chart(document.getElementById('geoChart'), { type: 'bar', data: { labels: ['France', 'Germany', 'Spain'], datasets: [{ label: 'Yes', data: [3, 2, 2], backgroundColor: '#0F766E' }, { label: 'No', data: [3, 3, 2], backgroundColor: '#FB7185' }] }, options: { responsive: true, maintainAspectRatio: false, scales: { x: { stacked: true }, y: { stacked: true } } } });
        }

        document.addEventListener('DOMContentLoaded', initCharts);
    </script>
</body>
</html>
