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
mapToDouble() 메소드를 사용하여 BankTransaction 객체의 getAmount() 값을 추출하고, sum() 메소드를 사용하여 총합을 계산합니다. filter() 메소드를 사용하여 조건에 맞는 트랜잭션만 선택합니다. 

Stream 사용시 findFirst와 findAny를 사용(stateful 순서와 병렬 처리)