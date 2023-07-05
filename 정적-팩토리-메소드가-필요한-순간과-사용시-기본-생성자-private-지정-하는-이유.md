카지노 프로젝트에서 칩의 생성을 책임지는 ChipCalculatorFactory 클래스가 존재한다.

```java
public class ChipCalculatorMapFactory {
    private static final Map<ChipColor, ChipCalculator> calculatorMap = new HashMap<>();

    private ChipCalculatorMapFactory() {
    }

    static {
        calculatorMap.put(ChipColor.RED, new RedChipCalculator());
        calculatorMap.put(ChipColor.BLACK, new BlackChipCalculator());
        calculatorMap.put(ChipColor.GOLD, new GoldChipCalculator());
    }

    public static ChipCalculator createChipCalculator(ChipColor chipColor) {
        ChipCalculator calculator = calculatorMap.get(chipColor);
        if (calculator == null) {
            throw new IllegalArgumentException("잘못된 칩 종류 입니다!: " + chipColor);
        }
        return calculator;
    }
}
```

### 정적 팩토리 메소드를 사용한 이유
기본 생성자와 같이 둘다 객체를 생성한다는 같은 역할을 가지고있지만 이 생성자가 어떤 객체 생성 목적을 가진지 명시하고싶었다. 이름을 명시할 수 있고 내부 구현을 모르더라도 객체 생성을 캡슐화할 수 있다. if else의 반복을 끊어 내기 위한 리팩토링이였기 때문에 객체 생성 역할 자체가 중요한 시점이였다. 사용되는 인스턴스들이 정해져있기 때문에 값을 미리 생성해놓고 요청시 캐싱할 수 있기때문에 객체를 매번 새롭게 만들어 줄 필요가 없다. 

### 정적 팩토리 메서드의 단점
여러 장점들이 존재했지만 상속에는 public이나 protected 생성자가 필요한 경우 정적 팩토리 메소드만 제공하는 클래스에서 상속이 불가능하다. 문서화가 자세히 되어있지 않은 경우에는 다른 개발자들이 소스코드 이해도가 낮은 상태라면 찾기 어려운 상황이 생긴다.

### 정적 팩토리 메서드 구현시 생성자를 private로 지정하는 이유
```java
        // 생성자를 public으로 설정한 경우
        ChipCalculatorMapFactory factory = new ChipCalculatorMapFactory(); // 생성자 호출
        ChipCalculator calculator = factory.createChipCalculator(ChipColor.RED); // 팩토리 메소드 호출
```
생성자를 public으로 설정한 경우 외부에서 직접적으로 ChipCalculatorMapFactory의 인스턴스를 생성할 수 있게된다. 하지만 이런 방법은 정적 팩토리 메소드를 사용하는 의도와 달라지게 된다. 정적 팩토리 메소드 클래스의 목적은 객체의 생성을 제어하는 것인데 외부에서 직접 객체를 생성할 수 있으므로, 팩토리 메소드를 우회하는 상황이 일어난다.

팩토리 메소드를 통해 객체를 생성하지 않고 생성자를 직접 호출하면, 동일한 객체를 유지하는 것이 보장되지 않는다. ChipCalculatorMapFactory 클래스는 calculatorMap을 사용하여 이미 생성한 ChipCalculator 객체를 재활용하는 방식으로 동작하는데 외부에서 생성자를 직접 호출하면 ChipCalculatorMapFactory의 인스턴스가 별도로 생성되므로 calculatorMap이 공유되지 않게 됩니다. -> 객체의 일관성이 깨짐



