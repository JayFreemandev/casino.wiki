CompTransaction에는 equals와 hashCode를 override 했는데객체끼리 동등성 비교와 해쉬 기반 컬렉션 사용을 대비하기 위해서이다.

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
equals()만 재정의하고 hashCode()를 재정의하지 않은 경 객체를 저장하는 해시 컬렉션(예를 들어, HashMap, HashSet)에서 예상치 못한 동작이 발생할 수 있다. hashCode()는 객체의 해시 값을 반환하여 해시 컬렉션에서 객체를 저장하거나 검색할 때 사용된다.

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


