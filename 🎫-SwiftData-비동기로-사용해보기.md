[@JustHm](https://github.com/justhm)

이전 프로젝트에서 내부 DB가 필요할 때 CoreData를 주로 사용했는데<br/>
SwiftData도 알아두면 추후에 마이그레이션 하기 좋을 거 같아 iOS 17 부터 사용할 수 있는 SwiftData를 이번 기회에 도입해보기로 결정했다.

CoreData보다 쉽게 모델을 정의하고, 비슷하게 CRUD를 할 수 있는점 덕분에 SwiftData 도입에 어려운것은 없었다! 

**난관에 봉착한 때는 CoreData처럼 BackgroundContext를 이용해 비동기로 CRUD 작업을 해보기 위한 도전부터 시작됐다..**

---

여기부터 공부하고 적용한것 문제상황 정리하기