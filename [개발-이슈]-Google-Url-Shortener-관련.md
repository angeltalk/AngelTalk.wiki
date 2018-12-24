Google의 Url Shortener를 사용한 목적은 파이어베이스 Function을 호출하기 위한 긴  URL을 짧게 만들기 위해 사용하였으며,

Android 얩 내에서 retrofit API를 활용하여 REST 요청을 보내고, 응답으로 짧은 url 을 받아 활용 하였다.



요청을 보낼때 , 구글  API Key 를 같이보내 주어야 한다.

혹시라도 해당 Key를 다시 발급 받아서 요청해야 하는 경우가 생길수도 있다. 그럼 다음을 참고해서 고치도록 할것.



현재 발급 되어 있는 키는 다음과 같고 strings.xml 파일에 resource로 등록되어 있다. 

<string name="share_api_key">AIzaSyAZQwhfKiXxAGMZx4aoKHv9A54YoFMLeBQ</string>

```java
public interface UrlService {
    @POST("urlshortener/v1/url")
    Call<ResponseBody> getShortenerUrl(@Query("key") String apiKey, @Body RequestBody params);
}
```

재 발급 받으면 위 부분을 변경하고 앱을 다시 배포하면 된다.