# Be Develop



## Guide

```
docs
-- domain
---- API.md
---- DEVELOP.md
---- EVENT.md
```

- API : 요청 주소, 요청 값, 응답, 예외에 관한 정보를 기록합니다.
- DEVELOP : API를 어떠한 방식으로 구현할 것인지, 어떤 예외가 생길 수 있는지 기록합니다.
- EVENT : DEVELOP에서 발행할 이벤트에 대해 정의합니다.



### API와 DEVELOP에서 예외의 차이

API에서의 예외는 Controller에서 검증시 발생할 수 있는 예외를 의미한다.

DEVELOP에서 예외는 UseCase 및 Service에서 발생할 수 있는 예외를 의미한다.
