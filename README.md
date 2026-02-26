AI YouTube Notes & Assessment Generator
This project is an AI-powered academic assistant that extracts content from YouTube videos and automatically generates structured study materials such as summaries, quizzes, 2-mark answers, and 16-mark detailed answers.
It first attempts to fetch subtitles using youtube-transcript-api, and if unavailable, it downloads the video audio using yt-dlp and converts speech to text using Whisper. 
The extracted text is then processed using Gemini 2.5 Flash via the Google GenAI API to generate high-quality academic content. 
This system helps students save time, improve revision efficiency, and automate exam preparation using Generative AI.
