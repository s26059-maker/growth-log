# self-invocation: 안에서 부르면 프록시를 안 거친다

> 📅 2026-11-30 · 백엔드 기초 · 70점
> `#Spring` `#AOP` `#프록시` `#self-invocation`
> 같은 클래스 안에서 this로 부른 메서드에는 AOP가 안 먹는 이유를 프록시 구조로 설명하고, 별도 빈으로 분리해 주입받는 방식으로 해결

## 문제 상황

`PaymentService`의 모든 메서드에 시간 재는 `@Aspect`를 걸어뒀어.

```java
@Service
public class PaymentService {

    public void payAll(List<Long> orderIds) {
        for (Long orderId : orderIds) {
            pay(orderId);
        }
    }

    public void pay(Long orderId) {
        // 결제 처리
    }
}
```

컨트롤러에서 `payAll(List.of(1L, 2L, 3L))`을 부르면 `payAll 실행 시간`만 1번 찍히고, `pay 실행 시간`은 하나도 안 찍혀.

## 왜 안 찍힐까

`@Aspect`를 쓰면 스프링은 진짜 `PaymentService` 대신 **프록시(매니저)**를 컨트롤러에 넣어줘. 시간을 재는 건 이 매니저야.

```
컨트롤러 ──▶ 프록시(시간 재기) ──▶ 진짜 payAll()
                                      └─ this.pay()   ← 프록시를 안 거침
```

- 컨트롤러가 부른 `payAll()`은 프록시를 거쳐서 시간이 찍혀
- 진짜 `payAll()` 안의 `pay(orderId)`는 사실 `this.pay(orderId)`야. `this`는 프록시가 아니라 **진짜 자기 자신**이라서 프록시를 거치지 않아

연예인이 자기 일을 스스로 처리하면 매니저가 모르는 것과 같아. 이걸 **self-invocation**(자기 호출) 문제라고 해.

## 다른 빈으로 분리

`pay()`를 다른 빈으로 빼고, **주입받은 걸로** 부르면 돼. 주입받은 건 프록시라서 매니저를 거쳐.

```java
@Service
@RequiredArgsConstructor
public class PaymentService {

    private final PaymentProcessor paymentProcessor;   // 주입받으면 프록시가 들어옴

    public void payAll(List<Long> orderIds) {
        for (Long orderId : orderIds) {
            paymentProcessor.pay(orderId);   // 프록시를 거쳐서 시간이 찍힘
        }
    }
}

@Service
public class PaymentProcessor {

    public void pay(Long orderId) {
        // 결제 처리
    }
}
```

`@Around` 범위도 새 클래스까지 들어가게 넓혀야 해.

```java
@Around("execution(* com.example.payment..*(..))")   // payment 패키지 아래 모든 메서드
```

**중요한 점**: 분리한 클래스는 **주입받아서** 불러야 해. `new PaymentProcessor()`로 직접 만들면 스프링이 만든 프록시가 아니라서 똑같이 안 찍혀.

## 실무에서는

`@Transactional`도 프록시로 동작해서 똑같은 함정이 있어. 같은 클래스 안에서 부르면 **트랜잭션이 안 걸려.**

```java
@Service
public class OrderService {

    public void order() {
        saveOrder();   // this.saveOrder() → 트랜잭션이 안 걸림!
    }

    @Transactional
    public void saveOrder() {
        // 저장
    }
}
```

## 내가 놓쳤던 점

- 처음엔 왜 안 찍히는지 아예 몰랐음. 안에서 부르면 `this`라서 프록시를 안 거침
- 다른 클래스로 분리할 때 **주입받아서** 불러야 한다는 것과 `@Around` 범위 확인을 빠뜨림
