# Welcome to the AI article generator wiki

This page contains the documentation regarding this app. The purpose of this app is to take a youtube link, pass that link to pytube to get the details about that video and download the audio file of that video as an mp3. This mp3 is then passed to the assemblyai API in order to generate a transcript of the video. The transcript is then used to feed the openai api and get an article back from openai. 

I have decided to host this in AWS. Here is a diagram of what this app looks like architecturally:

 ![architectural diagram](https://github.com/Reaganramsarup/ai_article_generator/blob/main/images/ai_web_app.jpg)

