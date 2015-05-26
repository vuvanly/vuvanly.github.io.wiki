# Deal with Audio problem
## Play and Pause audio inside webview:
When you have an `audio` tag in webview content, the audio is played, you pressed the pause button and you want to pause the audio. Here are the code that you can use to do that: 
```java
WebView wvQuestion;
String javascript="javascript: document.getElementsByClassName('audio')[0].pause();";
wvQuestion.loadUrl(javascript);
```
If you want to play the audio, just replace the `pause` with `play`. Here, audio tag has class `audio`.

## The audio cannot play in Android 4.0 ~ 4.3
When i load the html file has audio tag, the phone with Android version > 4.3 can work well but the phone with lower version cannot play audio. So the problem is the `Webview` has some change from Android 4.3 to 4.4. And one more problems here is that i put the html file inside `Internal Storage` so that it cannot be loaded. So i move the html file into `External Storage` and the problem is solved.