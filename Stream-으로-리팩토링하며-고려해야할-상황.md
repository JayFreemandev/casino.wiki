BankStatementProcessor 클래스에는 계산을 담당하는 로직들이 모여있다. 스트림을 사용하면 깔끔해지지만 잘못 사용하는 경우 읽기가 어려워 유지보수와 가독성을 잃어버릴 수도 있다. 주로 원소들을 컬렉션에 모으거나, 특정 조건을 만족하는 원소를 찾거나, 하나의 연산을 사용하여 결합하는 경우가 알맞은 상황이다.

n백만건 이상의 컬렉션들을 다루지 않거나 성능에 민감한 도메인이 아닌 경우 가독성이 좋게 코드를 작성하는것이 옳아보인다. 아래는 간단한 for문이지만 그냥 함수형 자바를 사용해보고싶어서 for문들을 리팩토링하였다. 도중 겪었던 고민은 스트림 사용으로 교환하게 되는 트레이드 오프, 가독성에 영향을 주는 메소드 체이닝 개수, findBy or FindFirst와 같은 병렬 문제가 존재했다.
 
Before
```java
    public double calculateTotalAmount() {
        double total = 0;
        for (final BankTransaction bankTransaction : bankTransactions) {
            total += bankTransaction.getAmount();
        }
        return total;
    }

    public double calculateTotalInMonth(final Month month) {
        double total = 0;
        for (final BankTransaction bankTransaction : bankTransactions) {
            if (bankTransaction.getDate().getMonth() == month) {
                total += bankTransaction.getAmount();
            }
        }
        return total;
    }

    public double calculateTotalForCategory(final String category) {
        double total = 0;
        for (final BankTransaction bankTransaction : bankTransactions) {
            if (bankTransaction.getDescription().equals(category)) {
                total += bankTransaction.getAmount();
            }
        }
        return total;
    }
```

After
```java
public double calculateTotalAmount() {
    return bankTransactions.stream()
            .mapToDouble(BankTransaction::getAmount)
            .sum();
}

public double calculateTotalInMonth(final Month month) {
    return bankTransactions.stream()
            .filter(transaction -> transaction.getDate().getMonth() == month)
            .mapToDouble(BankTransaction::getAmount)
            .sum();
}

public double calculateTotalForCategory(final String category) {
    return bankTransactions.stream()
            .filter(transaction -> transaction.getDescription().equals(category))
            .mapToDouble(BankTransaction::getAmount)
            .sum();
}
```
mapToDouble() 메소드를 사용하여 BankTransaction 객체의 getAmount() 값을 추출하고, sum() 메소드를 사용하여 총합을 계산합니다. filter() 메소드를 사용하여 조건에 맞는 트랜잭션만 선택합니다. 스트림을 실무에서 적용하기까지 많은 기능들을 숙지하고 있어야하고 과도하게 쓰려다 가독성을 해치는 경우도 생긴다. 이때 생각한거는 메소드 체이닝을 3개이상 가져가지말자.

### 가독성을 해치는 경우
```java
double result = bankTransactions.stream()
        .filter(transaction -> transaction.getAmount() > 0)
        .map(BankTransaction::getDescription)
        .distinct()
        .sorted()
        .limit(5)
        .mapToDouble(description -> description.length())
        .sum();
```
아주 간단한 예시여서 아래로 금방 읽혀지긴 하지만 만약 팀원들이 모른다는 상황이면 좀 부담스러울 수 있을거같다.   
최소 3개로 끊을 수 없다면 그냥 스트림 리팩토링이 단점이 될거같다고 느꼈다.

### 스트림을 리턴하지 말자
```java
public Stream<BankTransaction> getBankTransactionStream() {
    return bankTransactions.stream();
}
```
위의 예시에서 getBankTransactionStream() 메소드는 bankTransactions 리스트를 스트림으로 변환하여 반환하는 메소드입니다. 스트림을 반환하거나 파라미터로 사용하는 것에는 몇 가지 문제점이 있는데 예시로 든 메소드처럼 단순한 경우에는 문제가 없을 수 있지만 복잡한 비즈니스 로직에서는 스트림의 상태와 동작을 예측하기 어렵고 버그를 발생시킬 수 있습니다.

일반적으로 스트림은 한 번 사용하면 닫혀서 재사용할 수 없습니다 이미 사용한 스트림을 다시 사용하려고 하면IllegalStateException 예외가 발생할 수 있습니다 왜냐하면 스트림이 내부 상태를 가지고 있고 중간 연산이 지연 평가(Lazy)되기 때문입니다.

스트림을 파라미터로 전달하면 해당 스트림의 상태를 외부에서 변경할 수 있으므로 예상치 못한 동작이 발생할 수 있습니다. 이는 코드의 예측 가능성을 낮출 수 있고, 버그의 가능성을 높일 수 있습니다. 따라서, 스트림을 반환하거나 파라미터로 사용할 때는 해당 스트림이 한 번 사용되고 소비되며, 상태 변경이나 재사용이 없는지 주의해야 합니다. 

### ArrayList 가변 추가 대신 스트림
```java
List<BankTransaction> bankTransactions = new ArrayList<>();
for (int i = 0; i < totalOfTransactions; i++) {
    bankTransactions.add(new BankTransaction());
}
```

Stream 
```java
List<BankTransaction> bankTransactions = Stream.generate(BankTransaction::new)
        .limit(totalOfTransactions)
        .collect(Collectors.toList());
```
가변으로 ArrayList에 add를 하는 형태보다 Stream을 활용하여 불변으로 구현하면 여러가지 장점이 존재한다.
- 가변 리스트에 add() 메소드를 사용하여 요소를 추가하는 방식은 리스트의 크기를 늘려야 하므로 메모리 사용량과 성능에 영향을 줄 수 있지만?  Stream을 사용하여 불변 리스트를 생성하면 필요한 요소만 생성하여 메모리 사용량면에서 최적화 가능
- 불변 리스트는 스레드 안전성을 보장합니다. 여러 스레드가 동시에 가변 리스트에 접근하여 요소를 추가하는 경우 충돌이 발생할 수 있습니다. 하지만 불변 리스트는 변경이 불가능하므로 스레드 간의 안전한 공유가 가능


### Stream 사용시 findFirst와 findAny
스트림 사용시 헷갈리던 findFirst와 findAny를 트랜잭션 코드를 샘플로 삼아서 연습을 했다. 이 두가지의 차이점은 findFirst는 스트림의 첫번째 요소를 반환한다 즉 정렬되어 있으면 아주 유용하고 findAny는 순서에 의존하지 않는 병렬 작업에서 유리하게 사용할 수 있다.

이때 stateful과 병렬에 대해서 알고 있어야 하는데
Stateful 연산은 요소들 간의 종속성을 가지고 처리되는 연산이라 스트림의 상태(state)에 의존하여 작동합니다. sorted()나 distinct()와 같은 연산들이 stateful한 연산입니다.

Parallel: 병렬 처리는 스트림을 병렬로 처리하는 것을 의미하고 스트림의 요소들을 여러 쓰레드에서 동시에 처리하여 작업의 속도를 향상시킬 수 있습니다. parallel() 메서드를 사용하여 스트림을 병렬 처리 스트림으로 변환할 수 있습니다.

BankStatementProcessor 클래스에 보면 findFirstTransactionByCategory랑 findAnyTransactionAboveAmount가 존재한다.  
```java
    public Optional<BankTransaction> findFirstTransactionByCategory(String category) {
        return bankTransactions.stream()
                .filter(transaction -> transaction.getDescription().equals(category))
                .findFirst();
    }

    // 병렬
    public Optional<BankTransaction> findAnyTransactionAboveAmount(double amount) {
        return bankTransactions.parallelStream()
                .filter(transaction -> transaction.getAmount() > amount)
                .findAny();
    }
```
findFirstTransactionByCategory는  주어진 카테고리와 일치하는 첫 번째 트랜잭션을 찾습니다. 순서가 중요하고 첫 번째 요소를 찾는 상황에서 사용되고 findAnyTransactionAboveAmount는 주어진 금액보다 높은 임의의 트랜잭션을 찾습니다. 병렬 처리를 통해 성능을 향상시키기 위해 parallelStream()을 사용하여 병렬 처리 스트림으로 반환, 순서에 의존하지 않는 작업에 사용

findAny, findFirst 의 경우 아무것도 반환하지 않을 수 있다. 즉, null을 반환하게 되는데 이는 에러를 쉽게 일으키는 요인 중 하나다. 에러 방지를 위해 optional을 필수적으로 사용해야되는 특징을 가지고있다. 실무에서 사용하려면 스트림의 다양한 기능들을 숙지할 필요가 있다고 느꼈다.