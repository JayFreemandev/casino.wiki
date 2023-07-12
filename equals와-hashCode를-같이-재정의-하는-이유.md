CompTransaction에는 equals와 hashCode를 같이 override 했다. 객체의 동등성 비교를 위해 equals 메서드를 재정의하는 것은 자바에서 일반적으로 사용되는 패턴이지만 equals만 재정의하는 것으로는 충분하지 않다 해시 기반의 컬렉션을 사용하는 경우 hashCode 메서드도 함께 재정의해야 한다 왜냐하면 논리적인 일관성과 컬렉션의 올바른 동작을 보장 때문이다.

```java
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        CompTransaction that = (CompTransaction) o;
        return Double.compare(that.amount, amount) == 0 && date.equals(that.date) && description.equals(that.description);
    }

    @Override
    public int hashCode() {
        return Objects.hash(date, amount, description);
    }
```

### equals만 재정의하면 안되는 이유
equals()만 재정의하고 hashCode()를 재정의하지 않은 경우 해시 컬렉션(예를 들어, HashMap, HashSet)에서 예상치 못한 동작이 발생할 수 있다. 예를 들어, HashMap이나 HashSet과 같은 해시 기반의 컬렉션은 객체의 hashCode를 사용하여 요소를 저장하고 검색한다. hashCode는 객체의 해시 값을 반환하며, 이 값을 기반으로 컬렉션 내부에서 요소의 위치를 결정한다. 따라서 두 객체가 동일한 hashCode를 가지면 해시 컬렉션은 equals 메서드를 호출하여 객체의 동등성을 확인하게 된다.

만약 equals만 재정의하고 hashCode를 재정의하지 않은 경우, 동일한 내용을 가지는 두 객체가 다른 hashCode를 가질 수 있다. 이렇게 되면 해시 컬렉션에서 예기치 않은 동작을 초래할 수 있다. 같은 내용의 두 객체를 해시 컬렉션에 넣은 경우, hashCode가 다르기 때문에 다른 위치에 저장된다. 따라서 같은 객체로 인식되어야 할 상황에서도 컬렉션에서 검색 시 null을 반환하거나 잘못된 결과를 얻을 수 있다.

```java
Map<CompTransaction, String> transactionMap = new HashMap<>();

CompTransaction transaction1 = new CompTransaction(LocalDate.of(2023, Month.JANUARY, 1), 100, "식권");
CompTransaction transaction2 = new CompTransaction(LocalDate.of(2023, Month.JANUARY, 1), 100, "식권");

transactionMap.put(transaction1, "Comp 1");
transactionMap.put(transaction2, "Comp 2");

System.out.println(transactionMap.get(transaction1)); 
System.out.println(transactionMap.get(transaction2));
```
println으로 출력되는 예상값은 Comp 1, Comp 2가 아니라 Comp 1과 null 이다. transaction2를 해시맵에 넣었는데 이게 무슨일인가? 두 객체 모두 필드값이 동일하다. 하지만 해시코드를 재정의하지 않았기 때문에 두 객체의 해시값은 다르다. 그렇기때문에 null을 반환한다.

해시코드는 hash값 -> equals값 -> true (동등 객체)로 판단한다. Object 클래스의 hashCode 메서드는 객체의 고유한 주소 값을 int 값으로 변환하기 때문에 객체마다 다른 값을 리턴한다. 두 개의 Car 객체는 equals로 비교도 하기 전에 서로 다른 hashCode 메서드의 리턴 값으로 인해 다른 객체로 판단된 것.

```java
    @Override
    public int hashCode() {
        return Objects.hash(date, amount, description);
    }
```
해시 컬렉션을 사용하지 않는다면 재정의를 하지 않아도 상관 없지만 equals가 재정의 되어있다면 팀원이 해당 클래스를 가져다가 해시와 함께 사용 할 가능성도 있기 때문에 재정의해주자.


