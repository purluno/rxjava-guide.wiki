편의 상 Kotlin을 사용함. 몇몇 연산만 적었다.

# 만들기

* `Observable.just(item)` -- 원소 하나 보내고 완료
* `Observable.empty()` -- 원소 안보내고 완료
* `Observable.never()` -- 원소도 안보내고 완료도 하지 않음
* `Observable.error(exception)` -- 에러 보냄
* `Observable.fromArray("A", "B", "C")` -- 원소 세개 보내고 완료
* `Observable.fromIterable(list)` -- 리스트에 있는 원소를 모두 보내고 완료
* `Observable.fromFuture(future)` -- Future의 결과를 보내고 완료
* `Observable.fromCallable(callable)` -- 코드를 호출하고 리턴값을 보낸 후 완료
* `Observable.create(...)` -- 다른 기법의 비동기 처리를 `Observable`로 만드는 방법
* `Observable.timer(...)` -- 일정 시간 후 (원소 안보내고) 완료

# 단순한 연산

`Observable`의 흐름을 변환시키는 새 `Observable`을 만드는 연산 중 단순한 것

* `observable.map { x -> x + 1 }` -- 원소를 다른 값으로 바꾼다. 다른 타입으로도 바꿀 수 있다.
* `observable.filter { x -> x > 10 }` -- 특정 조건을 만족하는 원소만 통과시킨다.
* `observable.take(5)` -- 원소를 5개까지만 통과시키고 완료
* `observable.takeLast(5)` -- 원소를 마지막 5개만 통과시키고 완료
* `observable.takeWhile { x -> x < 10 }` -- 조건을 만족할 때까지만 통과시키고 한번이라도 틀리면 완료
* `observable.takeUntil { x -> x < 10 }` -- `.takeWhile()`의 반대
* `observable.skip(5)` -- 원소를 5개 무시하고 그다음부터 통과
* `observable.skipLast(5)` -- 마지막 5개의 원소를 무시

# 복잡한 연산

* `observable.flatMap { ... }` -- 원소를 받아 `Observable`로 변환시켜 보낸다.
  * `Observable`을 보내는 것이기 때문에 원소 하나를 받고선 하나도 안보내거나 여러개를 보내거나
    완료시켜버리거나 에러 처리를 할 수도 있다.
  * 직렬로 처리해야 할 작업을 연결시킬 때 쓸 수 있는 좋은 방법이다.
