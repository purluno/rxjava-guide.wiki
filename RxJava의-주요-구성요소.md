# 개요

`Observable`, `Single`, `Maybe`, `Completable`에 대해 설명한다.
* `Observable`은 나머지 셋의 기능을 다 제공할 수 있다.
* 나머지 셋은 가능성을 제한함으로써 소스코드 가독성을 높인다.

# Observable

* RxJava의 핵심 요소
* `Observable`에 `Observer`가 `subscribe`하는 순간 로직이 실행된다.
* `Observable`은 원소를 여러개 가질 수 있다는 점에서 collection에 가깝다.
* `Observable`은 비동기로 결과가 나온다는 점에서 `CompletableFuture`나 JavaScript의 `Promise`와 비슷하다.
* 어느 executor(thread pool)에서 값을 받아올지 지정할 수 있다.
* `Observable`은 subscribe한 `Observer`에게 다음 주요 이벤트를 발생시킨다.
  * `onNext` -- 다음 원소를 보내는 이벤트
  * `onComplete` -- 스트림이 끝났다는 이벤트
  * `onError` -- 에러가 발생했다는 이벤트

# Single

하나의 값만 보낼 수 있다는 점에서 `CompletableFuture`나 `Promise`와 유사한 타입이다.

* `Observer`에게 다음 주요 이벤트를 발생시킨다.
  * `onSuccess` -- 성공적으로 원소 하나를 보내고 끝내는 이벤트
  * `onError` -- 에러가 발생했다는 이벤트

# Maybe

하나의 값을 보낼 수도 있고 안보내고 끝낼 수도 있다. `Optional`의 reactive 형태라 할 수 있다.

* `Observer`에게 다음 주요 이벤트를 발생시킨다.
  * `onSuccess` -- 원소 하나를 보내고 끝내는 이벤트
  * `onComplete` -- 원소를 보내지 않고 끝내는 이벤트
  * `onError` -- 에러가 발생했다는 이벤트

# Completable

값은 보낼 수 없고 작업이 끝났거나 에러가 났다고만 알릴 수 있는 타입.

* `Observer`에게 다음 주요 이벤트를 발생시킨다.
  * `onComplete` -- 작업을 끝내는 이벤트
  * `onError` -- 에러가 발생했다는 이벤트
