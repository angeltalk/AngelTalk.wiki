Firebase Cloud Functions을 사용한 목적은 사용자가 SMS 문자의 링크를 클릭 했을때 Angeltalk App 을 실행시키는 것이다.

Cloud Function을 호출하면 app://angeltalk?key=123 과 같은 형태로 리다이렉트 메세지를 리턴해주는 Function을 Cloud Function에 구현하였다.

소스 내용은 다음과 같다.

```java
var functions = require('firebase-functions');
 
 exports.redirectApp = functions.https.onRequest((request, response) => {
 
    var key = (request.url).replace("/","");
    response.writeHead(302,  {Location: "app://angeltalk?key="+key});
    response.end();
 
 });

```

* 관련정보

GitHub URL : https://github.com/lab-act/AngelTalk-Web/blob/master/functions/index.js

Project Console: https://console.firebase.google.com/project/angeltalk-app-a26d8/overview

Hosting URL: https://angeltalk-app-a26d8.firebaseapp.com

Function URL (redirectApp): https://us-central1-angeltalk-app-a26d8.cloudfunctions.net/redirectApp

* 소스 수정 & 반영방법 

firebase node.js 앱을 수정하고 firebase deploy 명령어 수행