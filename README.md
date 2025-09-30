# CodeAlpha_languagetranslatortool
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Universal Translator</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        .text-gradient {
            background: linear-gradient(90deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        .language-selector {
            transition: all 0.3s ease;
        }
        .language-selector:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        .swap-btn {
            transition: all 0.3s ease;
        }
        .swap-btn:hover {
            transform: rotate(180deg);
        }
        .translate-btn {
            transition: all 0.3s ease;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        .translate-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 8px rgba(0, 0, 0, 0.15);
        }
        .textarea-container {
            position: relative;
        }
        .char-count {
            position: absolute;
            bottom: 10px;
            right: 10px;
            background: rgba(255, 255, 255, 0.7);
            padding: 2px 6px;
            border-radius: 10px;
            font-size: 12px;
        }
    </style>
</head>
<body class="min-h-screen gradient-bg text-gray-800">
    <div class="container mx-auto px-4 py-12">
        <div class="max-w-4xl mx-auto bg-white rounded-xl shadow-2xl overflow-hidden">
            <!-- Header -->
            <div class="p-6 bg-gradient-to-r from-indigo-500 to-purple-600 text-white">
                <div class="flex justify-between items-center">
                    <h1 class="text-3xl font-bold"><i class="fas fa-language mr-2"></i>Universal Translator</h1>
                    <div class="flex items-center space-x-2">
                        <span class="text-sm bg-white bg-opacity-20 px-3 py-1 rounded-full">Beta</span>
                    </div>
                </div>
                <p class="mt-2 opacity-90">Break language barriers instantly with AI-powered translation</p>
            </div>

            <!-- Main Content -->
            <div class="p-6">
                <!-- Language Selection -->
                <div class="flex flex-col md:flex-row justify-between items-center mb-6 space-y-4 md:space-y-0 md:space-x-4">
                    <!-- Source Language -->
                    <div class="w-full md:w-2/5">
                        <label class="block text-sm font-medium text-gray-700 mb-1">From</label>
                        <div class="language-selector relative bg-gray-50 rounded-lg p-2 border border-gray-200">
                            <select id="sourceLanguage" class="w-full bg-transparent outline-none text-gray-700">
                                <option value="auto">Detect Language</option>
                                <option value="en">English</option>
                                <option value="es">Spanish</option>
                                <option value="fr">French</option>
                                <option value="de">German</option>
                                <option value="it">Italian</option>
                                <option value="pt">Portuguese</option>
                                <option value="ru">Russian</option>
                                <option value="zh">Chinese</option>
                                <option value="ja">Japanese</option>
                                <option value="ar">Arabic</option>
                                <option value="hi">Hindi</option>
                                <option value="ko">Korean</option>
                                <option value="tr">Turkish</option>
                                <option value="nl">Dutch</option>
                                <option value="sv">Swedish</option>
                                <option value="fi">Finnish</option>
                                <option value="da">Danish</option>
                                <option value="pl">Polish</option>
                                <option value="th">Thai</option>
                                <option value="vi">Vietnamese</option>
                            </select>
                        </div>
                    </div>

                    <!-- Swap Button -->
                    <div class="flex items-center justify-center">
                        <button id="swapLanguages" class="swap-btn bg-gray-200 hover:bg-gray-300 p-3 rounded-full">
                            <i class="fas fa-exchange-alt text-gray-600"></i>
                        </button>
                    </div>

                    <!-- Target Language -->
                    <div class="w-full md:w-2/5">
                        <label class="block text-sm font-medium text-gray-700 mb-1">To</label>
                        <div class="language-selector relative bg-gray-50 rounded-lg p-2 border border-gray-200">
                            <select id="targetLanguage" class="w-full bg-transparent outline-none text-gray-700">
                                <option value="en">English</option>
                                <option value="es">Spanish</option>
                                <option value="fr">French</option>
                                <option value="de">German</option>
                                <option value="it">Italian</option>
                                <option value="pt">Portuguese</option>
                                <option value="ru">Russian</option>
                                <option value="zh">Chinese</option>
                                <option value="ja">Japanese</option>
                                <option value="ar">Arabic</option>
                                <option value="hi">Hindi</option>
                                <option value="ko">Korean</option>
                                <option value="tr">Turkish</option>
                                <option value="nl">Dutch</option>
                                <option value="sv">Swedish</option>
                                <option value="fi">Finnish</option>
                                <option value="da">Danish</option>
                                <option value="pl">Polish</option>
                                <option value="th">Thai</option>
                                <option value="vi">Vietnamese</option>
                            </select>
                        </div>
                    </div>
                </div>

                <!-- Text Areas -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                    <!-- Source Text -->
                    <div class="textarea-container">
                        <label class="block text-sm font-medium text-gray-700 mb-1">Text to translate</label>
                        <textarea id="sourceText" class="w-full h-48 p-4 border border-gray-300 rounded-lg resize-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500" placeholder="Enter text here..."></textarea>
                        <div class="char-count" id="sourceCharCount">0/5000</div>
                    </div>

                    <!-- Target Text -->
                    <div class="textarea-container">
                        <label class="block text-sm font-medium text-gray-700 mb-1">Translation</label>
                        <textarea id="targetText" class="w-full h-48 p-4 border border-gray-300 rounded-lg resize-none bg-gray-50" placeholder="Translation will appear here..." readonly></textarea>
                        <div class="flex justify-end space-x-2 mt-2">
                            <button id="copyTranslation" class="text-sm bg-gray-200 hover:bg-gray-300 px-3 py-1 rounded">
                                <i class="fas fa-copy mr-1"></i> Copy
                            </button>
                            <button id="speakTranslation" class="text-sm bg-gray-200 hover:bg-gray-300 px-3 py-1 rounded">
                                <i class="fas fa-volume-up mr-1"></i> Speak
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Action Buttons -->
                <div class="flex justify-center">
                    <button id="translateBtn" class="translate-btn bg-indigo-600 hover:bg-indigo-700 text-white px-8 py-3 rounded-lg font-medium flex items-center">
                        <i class="fas fa-exchange-alt mr-2"></i> Translate
                    </button>
                </div>
            </div>

            <!-- Footer -->
            <div class="p-4 bg-gray-50 text-center text-sm text-gray-600">
                <p>Powered by Google Translate API | Characters remaining: <span id="apiCharCount">100000</span></p>
            </div>
        </div>

        <!-- Features Section -->
        <div class="max-w-4xl mx-auto mt-8 grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="bg-white p-4 rounded-lg shadow">
                <div class="text-indigo-600 mb-2"><i class="fas fa-bolt text-2xl"></i></div>
                <h3 class="font-bold mb-1">Instant Translation</h3>
                <p class="text-sm text-gray-600">Get translations in milliseconds with our AI-powered engine.</p>
            </div>
            <div class="bg-white p-4 rounded-lg shadow">
                <div class="text-indigo-600 mb-2"><i class="fas fa-globe text-2xl"></i></div>
                <h3 class="font-bold mb-1">100+ Languages</h3>
                <p class="text-sm text-gray-600">Translate between dozens of languages with high accuracy.</p>
            </div>
            <div class="bg-white p-4 rounded-lg shadow">
                <div class="text-indigo-600 mb-2"><i class="fas fa-lock text-2xl"></i></div>
                <h3 class="font-bold mb-1">Secure & Private</h3>
                <p class="text-sm text-gray-600">Your data is encrypted and never stored permanently.</p>
            </div>
        </div>
    </div>

    <script>
        // DOM Elements
        const sourceText = document.getElementById('sourceText');
        const targetText = document.getElementById('targetText');
        const sourceLanguage = document.getElementById('sourceLanguage');
        const targetLanguage = document.getElementById('targetLanguage');
        const translateBtn = document.getElementById('translateBtn');
        const swapLanguages = document.getElementById('swapLanguages');
        const copyTranslation = document.getElementById('copyTranslation');
        const speakTranslation = document.getElementById('speakTranslation');
        const sourceCharCount = document.getElementById('sourceCharCount');
        const apiCharCount = document.getElementById('apiCharCount');

        // Character counter
        sourceText.addEventListener('input', () => {
            const count = sourceText.value.length;
            const remaining = 5000 - count;
            sourceCharCount.textContent = `${count}/5000`;
            sourceCharCount.style.color = remaining < 100 ? '#ef4444' : '#6b7280';
        });

        // Swap languages
        swapLanguages.addEventListener('click', () => {
            const tempLang = sourceLanguage.value;
            sourceLanguage.value = targetLanguage.value;
            targetLanguage.value = tempLang;
            
            if (sourceText.value && targetText.value) {
                const tempText = sourceText.value;
                sourceText.value = targetText.value;
                targetText.value = tempText;
            }
        });

        // Copy translation
        copyTranslation.addEventListener('click', () => {
            if (targetText.value) {
                navigator.clipboard.writeText(targetText.value).then(() => {
                    const originalText = copyTranslation.innerHTML;
                    copyTranslation.innerHTML = '<i class="fas fa-check mr-1"></i> Copied!';
                    setTimeout(() => {
                        copyTranslation.innerHTML = originalText;
                    }, 2000);
                });
            }
        });

        // Text-to-speech
        speakTranslation.addEventListener('click', () => {
            if (targetText.value) {
                const utterance = new SpeechSynthesisUtterance(targetText.value);
                utterance.lang = targetLanguage.value;
                speechSynthesis.speak(utterance);
            }
        });

        // Translation function
        async function translateText(text, sourceLang, targetLang) {
            // In a real implementation, you would call the Google Translate API here
            // This is a mock implementation for demonstration purposes
            
            // Simulate API delay
            await new Promise(resolve => setTimeout(resolve, 800));
            
            // Mock translations for some common phrases
            const mockTranslations = {
                'en-es': {
                    'hello': 'hola',
                    'good morning': 'buenos días',
                    'how are you': 'cómo estás',
                    'thank you': 'gracias',
                    'goodbye': 'adiós'
                },
                'es-en': {
                    'hola': 'hello',
                    'buenos días': 'good morning',
                    'cómo estás': 'how are you',
                    'gracias': 'thank you',
                    'adiós': 'goodbye'
                },
                'en-fr': {
                    'hello': 'bonjour',
                    'good morning': 'bonjour',
                    'how are you': 'comment allez-vous',
                    'thank you': 'merci',
                    'goodbye': 'au revoir'
                },
                'fr-en': {
                    'bonjour': 'hello',
                    'comment allez-vous': 'how are you',
                    'merci': 'thank you',
                    'au revoir': 'goodbye'
                },
                'en-de': {
                    'hello': 'hallo',
                    'good morning': 'guten morgen',
                    'how are you': 'wie geht es dir',
                    'thank you': 'danke',
                    'goodbye': 'auf wiedersehen'
                },
                'de-en': {
                    'hallo': 'hello',
                    'guten morgen': 'good morning',
                    'wie geht es dir': 'how are you',
                    'danke': 'thank you',
                    'auf wiedersehen': 'goodbye'
                }
            };
            
            const translationKey = `${sourceLang}-${targetLang}`;
            const mockTranslationMap = mockTranslations[translationKey] || {};
            
            // Try to find a mock translation, or return a placeholder
            const lowerText = text.toLowerCase();
            if (mockTranslationMap[lowerText]) {
                return mockTranslationMap[lowerText];
            } else if (text.trim()) {
                return `[Mock Translation: ${text} in ${targetLang}]`;
            } else {
                return '';
            }
        }

        // Translate button click handler
        translateBtn.addEventListener('click', async () => {
            if (!sourceText.value.trim()) {
                alert('Please enter text to translate');
                return;
            }

            if (sourceText.value.length > 5000) {
                alert('Text exceeds maximum length of 5000 characters');
                return;
            }

            // Show loading state
            translateBtn.disabled = true;
            translateBtn.innerHTML = '<i class="fas fa-spinner fa-spin mr-2"></i> Translating...';
            
            try {
                const translation = await translateText(
                    sourceText.value,
                    sourceLanguage.value,
                    targetLanguage.value
                );
                
                targetText.value = translation;
                
                // Update API character count (mock)
                const newCount = parseInt(apiCharCount.textContent) - sourceText.value.length;
                apiCharCount.textContent = Math.max(0, newCount);
                
            } catch (error) {
                console.error('Translation error:', error);
                targetText.value = 'Error: Could not translate text. Please try again.';
            } finally {
                // Reset button state
                translateBtn.disabled = false;
                translateBtn.innerHTML = '<i class="fas fa-exchange-alt mr-2"></i> Translate';
            }
        });

        // Initialize API character count (mock)
        function updateApiCharCount() {
            // Simulate API character count
            const randomCount = Math.floor(Math.random() * 90000) + 10000;
            apiCharCount.textContent = randomCount.toLocaleString();
        }

        // Update every 30 seconds
        updateApiCharCount();
        setInterval(updateApiCharCount, 30000);
    </script>
</body>
</html>
