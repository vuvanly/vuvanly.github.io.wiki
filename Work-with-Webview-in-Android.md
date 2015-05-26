# Deal with Audio problem
## Pause audio inside webview:
-- When you have an `audio` tag in webview content, the audio is played, you pressed the pause button and you want to pause the audio. Here are the code that you can use to do that: 
```java
WebView wvQuestion;
String javascript="javascript: document.getElementsByClassName('audio')[0].pause();";
wvQuestion.loadUrl(javascript);
```
If you want to play the audio, just replace the `pause` with `play`. Here, audio tag has class `audio`.