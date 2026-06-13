🎙️ Bol-Pay: The AI Voice Ledger
Bol-Pay is a zero-click, voice-based financial technology platform built for the "oral economy." Designed specifically for fast-paced retail environments in Pakistan (such as Kiryanas, Mandi wholesale markets, and agriculture), it translates informal "Roman Urdu" and English bazaar speech into structured digital Khata (ledger) records instantly.

🚀 The Problem vs. The Solution
The Friction (Today):

Workers must wash messy hands (flour, oil, dirt) before typing on touchscreen ledgers.

High literacy barriers and complex UIs block adoption among traditional merchants.

Constant "he said, she said" debt arguments due to lack of transaction proof.

The Solution (Bol-Pay):

100% Hands-Free: Keep your hands free and speak while you work. Up to 60% faster than manual typing.

Dialect-Ready NLP: Understands contextual credit/debit commands in Roman Urdu (e.g., "Bashir ko 500 bhej diye", "Malik se 1000 mile").

Offline-First: Runs entirely in the browser using local storage. No internet? No problem.

✨ Key Features
Intelligent Voice Engine: Uses the Web Speech API to capture audio, extract numerical amounts, match contact names, and classify the intent (Credit vs. Debit) automatically.

Real-Time Dashboard: Tracks Net Vault Balance, Total Received (Credit), and Total Spent (Debit) dynamically.

Entity Directory Engine: Manage custom targets categorized as Customers (Udhaar), Vendors (Supply), or Utilities (Bills).

Data Persistence: Transactions and entities are saved securely in your browser's Local Storage. Your data remains safe even if you refresh or close the app.

CSV Export: Generate and download a professional .csv spreadsheet report of your entire ledger with one click.

Transaction Reversal: Mistakes happen. Click the undo button on any ledger entry to reverse the math and delete the record.

🛠️ Tech Stack (Front-End PWA Edition)
This iteration of Bol-Pay operates as a completely serverless, client-side application for maximum speed and offline capability.

Core: HTML5, Vanilla JavaScript (ES6+)

Styling: Tailwind CSS (via CDN)

Icons: FontAwesome 6.4

AI/Voice: Native Browser Web Speech API (SpeechRecognition & SpeechSynthesisUtterance)

Storage: HTML5 localStorage API

💻 How to Run (Installation)
Because Bol-Pay is built as a serverless Single Page Application (SPA), installation takes seconds.

Download or clone the repository.

Ensure you have Google Chrome or Microsoft Edge installed (these browsers have the best native support for the Web Speech API).

Double-click the index.html (or app.html) file to open it in your browser.

Note: If the browser prompts you for Microphone permissions, click Allow.

📖 Usage Guide
Initialization: On the first load, enter your Name and Business Name to deploy your local vault.

Add Contacts: Navigate to the Directory tab (Sidebar). Add at least one contact (e.g., Name: "Bashir", Category: "Customer"). The AI needs contacts to match your voice commands.

Record a Transaction: * Go to the Dashboard.

Click the big green Microphone button.

Speak naturally into your device. Try saying: "I gave 500 to Bashir" or "Bashir se 2000 mile".

The NLP engine will parse the text, update the balance, log the transaction, and provide an audio confirmation beep.

Export: Click the "Export CSV" button at the top of the dashboard to download your records.

🧠 System Architecture (The NLP Engine)
The local NLP (Natural Language Processing) engine follows a 4-step execution flow:

ASR (Automatic Speech Recognition): Captures the audio stream and converts it to a text string.

Amount Parsing: Uses Regex to extract integers, handling multipliers like "thousand" or "hundred".

Fuzzy Entity Matching: Cleans the string of punctuation and cross-references it against the local Directory array.

Intent Classification: Scans for localized keywords (e.g., 'mile', 'aaye', 'jama' for Credit; 'diye', 'de', 'kharach' for Debit) to determine the math logic.
