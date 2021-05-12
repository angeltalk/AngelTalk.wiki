# AngelTalk 개발 이슈 및 향후 개발/운영 비용

작성일자 : 2021-05-12

작성자 : 정영윤

> AngelTalk 개발 이슈

- android app 개선
    - 분석 툴 적용 - Google Analytics  🆕
    - AAC 상징 사용 기능 신규 개발  🆕
    - 태블릿 및 폴더블폰 등 대응
    - android OS version update 대응(minSDK, targetSDK) (매년)
    - third party library version update 대응 (필요시) - 카카오톡, whatsapp, google firebase 등
    - 추가 개발 코드에 대해 kotlin 언어 도입 → 기존 java 코드 점진적으로 kotilin 코드로 변환
- iOS 대응 🆕
    - 여러가지 방안 중 선택
        - hybrid app 개발 - flutter, react native 등
        - native iOS app 개발
        - mobile web page 개발
- 웹 페이지 [angeltalk.info](http://angeltalk.info) 개편
    - 추가 기능, 문서 등 관련 컨텐츠 업데이트

> AngelTalk 개발 및 운영 예상 비용

### 합계 : ₩411,000 / 년

- Domain(angeltalk.info) 유지 비용 : ₩42,000 / 년
- Apple 개발자 등록비용 : 매년 ₩129,000 / 년 ($99 / year)
- Cloud Storage 비용
    - 매월 ₩20,000 (Firebase cloud storage 매월 500GB 저장, 50GB 전송기준 : $17.5 / month)
- Cloud Function, Database, Hosting 비용 : Firebase 무료 Tier로 커버 가능
- CI / CD : TravisCI 무료 Tier 로 커버 가능

![AngelTalk%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%B5%E1%84%89%E1%85%B2%20%E1%84%86%E1%85%B5%E1%86%BE%20%E1%84%92%E1%85%A3%E1%86%BC%E1%84%92%E1%85%AE%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%8B%E1%85%A7%E1%86%BC%20%E1%84%87%E1%85%B5%E1%84%8B%E1%85%AD%E1%86%BC%204566ed9da0f54779a47899b55c960901/Screen_Shot_2021-05-12_at_9.50.10.png](AngelTalk%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%B5%E1%84%89%E1%85%B2%20%E1%84%86%E1%85%B5%E1%86%BE%20%E1%84%92%E1%85%A3%E1%86%BC%E1%84%92%E1%85%AE%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%8B%E1%85%A7%E1%86%BC%20%E1%84%87%E1%85%B5%E1%84%8B%E1%85%AD%E1%86%BC%204566ed9da0f54779a47899b55c960901/Screen_Shot_2021-05-12_at_9.50.10.png)

![AngelTalk%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%B5%E1%84%89%E1%85%B2%20%E1%84%86%E1%85%B5%E1%86%BE%20%E1%84%92%E1%85%A3%E1%86%BC%E1%84%92%E1%85%AE%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%8B%E1%85%A7%E1%86%BC%20%E1%84%87%E1%85%B5%E1%84%8B%E1%85%AD%E1%86%BC%204566ed9da0f54779a47899b55c960901/Screen_Shot_2021-05-12_at_9.33.59.png](AngelTalk%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%B5%E1%84%89%E1%85%B2%20%E1%84%86%E1%85%B5%E1%86%BE%20%E1%84%92%E1%85%A3%E1%86%BC%E1%84%92%E1%85%AE%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%8B%E1%85%A7%E1%86%BC%20%E1%84%87%E1%85%B5%E1%84%8B%E1%85%AD%E1%86%BC%204566ed9da0f54779a47899b55c960901/Screen_Shot_2021-05-12_at_9.33.59.png)

![AngelTalk%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%B5%E1%84%89%E1%85%B2%20%E1%84%86%E1%85%B5%E1%86%BE%20%E1%84%92%E1%85%A3%E1%86%BC%E1%84%92%E1%85%AE%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%8B%E1%85%A7%E1%86%BC%20%E1%84%87%E1%85%B5%E1%84%8B%E1%85%AD%E1%86%BC%204566ed9da0f54779a47899b55c960901/Screen_Shot_2021-05-12_at_9.34.30.png](AngelTalk%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%B5%E1%84%89%E1%85%B2%20%E1%84%86%E1%85%B5%E1%86%BE%20%E1%84%92%E1%85%A3%E1%86%BC%E1%84%92%E1%85%AE%20%E1%84%80%E1%85%A2%E1%84%87%E1%85%A1%E1%86%AF%20%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%8B%E1%85%A7%E1%86%BC%20%E1%84%87%E1%85%B5%E1%84%8B%E1%85%AD%E1%86%BC%204566ed9da0f54779a47899b55c960901/Screen_Shot_2021-05-12_at_9.34.30.png)