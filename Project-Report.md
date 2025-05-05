<html>
<body>
<hr>
<h1>App Project Report – OCR AI Study Assistant</h1>
<h2>I. Project Description</h2>
<p>The OCR AI Study Assistant is a mobile Android app that enables users to extract and summarize text from images. It combines Google ML Kit for optical character recognition (OCR) with an AI model via OpenRouter for free real-time summarization. The goal is to help students digitize and review notes faster and more efficiently by simply scanning handwritten or printed text.</p>
<hr>
<h2>II. Problem Addressing</h2>
<p>Students and learners often take handwritten notes or receive printed handouts that are difficult to review or summarize effectively. Manual transcription is time-consuming and inefficient. This app addresses the need for quick digitization and intelligent summarization of physical content using free tools—making study sessions more productive and accessible.</p>
<hr>
<h2>III. Platform</h2>
<ul>
<li>
<p><strong>Target OS:</strong> Android</p>
</li>
<li>
<p><strong>IDE:</strong> Android Studio Giraffe/AI 2.0</p>
</li>
<li>
<p><strong>Language:</strong> Kotlin</p>
</li>
<li>
<p><strong>Device Compatibility:</strong> Android phones (API level 24 and above)</p>
</li>
</ul>
<hr>
<h2>IV. Front-End / Back-End Support</h2>
<ul>
<li>
<p><strong>Front-End:</strong></p>
<ul>
<li>
<p>Jetpack Compose UI framework</p>
</li>
<li>
<p>Material3 design components</p>
</li>
<li>
<p>Image selection from local gallery</p>
</li>
</ul>
</li>
<li>
<p><strong>Back-End:</strong></p>
<ul>
<li>
<p>ML Kit TextRecognizer for OCR (offline functionality)</p>
</li>
<li>
<p>HTTP client with Retrofit and OkHttp</p>
</li>
<li>
<p>Summarization via OpenRouter AI APIs (free model: <code inline="">qwen/qwen3-0.6b-04-28:free</code>)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>V. Functionality</h2>
<ul>
<li>
<p>User selects an image from the gallery</p>
</li>
<li>
<p>The app processes the image using ML Kit and extracts text</p>
</li>
<li>
<p>The extracted text is sent to a free LLM via OpenRouter for summarization</p>
</li>
<li>
<p>The final result is displayed in the app: full OCR text and concise summary</p>
</li>
</ul>
<hr>
<h2>VI. Design (Wireframes)</h2>
<h3>Main Screen</h3>
<ul>
<li>
<p>TopAppBar: "OCR AI Study Assistant"</p>
</li>
<li>
<p>Button: “Scan Image from Gallery”</p>
</li>
<li>
<p>Output Text Field: Displays OCR text followed by AI-generated summary</p>
</li>
</ul>
<h3>Flow</h3>
<ol>
<li>
<p>Launch app → "Scan Image"</p>
</li>
<li>
<p>Choose image → OCR extraction</p>
</li>
<li>
<p>AI summarizes content</p>
</li>
<li>
<p>Result shown in readable format</p>
</li>
</ol>
<hr>
<h2>VIII. Changelog (Version History)</h2>

Version | Date | Changes Made
-- | -- | --
1.0 | Week 1 | Initial outline submitted with proposed idea and features
1.1 | Week 4 | App structure and ML Kit OCR integrated; OpenAI API attempted
1.2 | Week 6 | Switched from OpenAI to OpenRouter AI due to free access and token handling
1.3 | Week 7 | Finalized AI summarization integration using qwen/qwen3-0.6b model
1.4 | Week 8 | Code pushed to GitHub, secrets protected, and README.md updated


</body>
</html>