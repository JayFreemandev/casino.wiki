실제 개발을 진행하다보면 반복적인 if else 구문이 추가되고 앞으로도 확장될 가능성이 존재한다. 카지노에서 손님이 돈을주고 칩을 바꿔야하는데 여기서 칩의 종류마다 계산 방식이 달라질것이다. 현재 코드는 칩 종류가 변경될 때마다 기존 코드를 수정해야되고. 종류의 추가, 삭제, 변경 등에 대응하기 어렵고, 확장성이 제한된다. 새로운 칩 종류를 쉽게 추가하거나 기존 로직을 변경하지 않고도 새로운 계산 로직을 적용할 수 있어야한다.

```java
    public long calculateChipFee(Chip chip) {
        ChipColor chipColor = chip.getChipColor();
        long fee = chip.getFee();

        if (chipColor == ChipColor.RED) {
            fee = fee * 5;
        } else if (chipColor == ChipColor.BLACK) {
            fee = fee * 10;
        } else if (chipColor == ChipColor.GOLD) {
            fee = fee * 100;
        }

        return fee;
    }
```

**유연성과 확장성 부족 문제**  
- 새로운 칩 종류가 추가될 때마다 calculateChipFee 메서드의 if-else 문을 수정해야하고 기존 코드의 수정으로 인해 다른 부분에도 영향
- ChipCalculator 클래스는 칩의 종류에 따라 계산 로직을 처리하면서, 칩 객체 자체의 역할을 넘어서 다른 역할까지 수행한다.  
 각 클래스는 하나의 책임만 가져야 하며, 한 가지 종류에 대한 계산 로직을 담당하는 별도의 클래스로 분리가 필요

### 팩토리 분리(전략 패턴)
```java
public interface ChipCalculator {
    long calculateChipFee(Chip chip);
}

public class RedChipCalculator implements ChipCalculator {
    @Override
    public long calculateChipFee(Chip chip) {
        long fee = chip.getFee();
        // RED 칩의 계산 로직
        return fee * 5;
    }
}

public class BlackChipCalculator implements ChipCalculator {
    @Override
    public long calculateChipFee(Chip chip) {
        long fee = chip.getFee();
        // BLACK 칩의 계산 로직
        return fee * 10;
    }
}

public class GoldChipCalculator implements ChipCalculator {
    @Override
    public long calculateChipFee(Chip chip) {
        long fee = chip.getFee();
        // GOLD 칩의 계산 로직
        return fee * 100;
    }
}
```
각 계산 클래스들을 추상화한 큰 틀의 인터페이스를 추출시키고 각 칩의 계산을 담당하는 메소드들을 추출하여 클래스화하였다. 하지만 팩토리 메서드가 칩 객체 안에 존재하기 때문에 강하게 결합된 상태이다. 칩 객체에서 칩의 종류별로 계산을 책임지는 팩토리로 분리 하였다.

```java
public class ChipCalculatorFactory{

    public static ChipCalculator createChipCalculator(ChipColor chipColor) {
        if (chipColor == ChipColor.RED) {
            return new RedChipCalculator();
        } else if (chipColor == ChipColor.BLACK) {
            return new BlackChipCalculator();
        } else if (chipColor == ChipColor.GOLD) {
            return new GoldChipCalculator();
        } else {
            throw new IllegalArgumentException("잘못된 칩 종류 입니다!: " + chipColor);
        }
    }
}
```
팩토리 분리 이후 DIP를 통한 강한 결합의 구현 클래스에서 유연한 인터페이스를 바탕으로 확장성이 생겼다.
<br>

**현재 클래스의 다이어그램**   
![image](https://github.com/JayFreemandev/Casino/assets/72185011/9149c865-1c71-40ce-bb19-00234679e43b)

새로운 칩의 종류가 등장하더라도 돈을 주고 바꾸는 손님 클래스(클라이언트) 변경 없이 ChipCalculator 인터페이스를 구현받은 클래스를 확장시키면된다.  
하지만 계속적으로 팽창한다면 추가적인 클래스들이 등장하면서 코드의 복잡성이 증가할 수도있다.

**Java 12의 Switch**  
```java
public static ChipCalculator createChipCalculator(ChipColor chipColor) {
    return switch (chipColor) {
        case RED -> new RedChipCalculator();
        case BLACK -> new BlackChipCalculator();
        case GOLD -> new GoldChipCalculator();
        default -> throw new IllegalArgumentException("잘못된 칩 종류 입니다!: " + chipColor);
    };
}
```
Switch를 사용하면 위와 같이 변경도 가능하다. 
<hr>

팩토리를 사용해 인터페이스로 추상화를 시킨고 외부에서 new를 만들어주며 클라이언트의 변경을 최소화하였지만 늘어나는 else if는 피할 수 없다.  

### if else -> map
if 분기문이 아니라 map을 사용하여 가독성을 늘리는 방법을 팩토리 클래스에서 진행해보았다.
런타임 시점에 동적으로 키, 값을 추가하거나 제거할 수가 있고 객체를 키로 사용할 수 있어서 색상 뿐만 아니라 다른 속성에 따른 동작을 지정할 수 있는 유연성을 가지고 있는 방법이다.  

enum에 비해 hashmap을 사용하는 경우는 코드의 의도를 명확하게 전달하는게 어려워질 수 있고 구현에 있어서 복잡해 질 가능성이 존재하는 단점이 있다.  
```java
public class ChipCalculatorMapFactory {
    private static final Map<ChipColor, ChipCalculator> calculatorMap = new HashMap<>();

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
여기서 해시맵 생성자를 private static final로 지정한 이유
1. 외부에서 calculatorMap을 수정하지 못하게 막아야한다.(캡슐화)
2. 한번 초기화되면 변경 못하도록 final 키워드를 붙여 불변성을 만든다.
3. static으로 같은 인스턴스 참조하여 메모리 사용량을 줄이고 캐싱시킨다.


createChipCalculator를 static으로 만든 이유
1. 팩토리 메서드를 사용해서 명확한 메소드명을 사용가능
2. 클린 코드 관점에서 메서드가 객체 상태에 의존하지 않고 독립적임

맵을 사용한다면 if else 대신 가독성을 높일 수 도있다.

### if else -> enum 
만약 다루는 데이터가 정적이라면 Factory가 아니라 Enum을 사용하여 리팩토링도 가능하다.  
enum을 사용했을때 장점은 각 색상별 계산 로직(전략)을 한 곳에 모아 응집도를 높일 수 있다. 
컴파일 시점에 모든 상수와 메소드들이 정의되기 때문에 실행중 누락 가능성이 없지만 단점으로는 정적이 아니라 동적으로 상수값이 변경되야 하는 경우 다시 배포해야한다.  

```java
    RED {
        @Override
        public long calculateChipFee(Chip chip) {
            long fee = chip.getFee();
            return fee * 5;
        }
    },
    BLACK {
        @Override
        public long calculateChipFee(Chip chip) {
            long fee = chip.getFee();
            return fee * 10;
        }
    },
    GOLD {
        @Override
        public long calculateChipFee(Chip chip) {
            long fee = chip.getFee();
            return fee * 100;
        }
    };

    public abstract long calculateChipFee(Chip chip);

    public static ChipColor getColor(String color) {
        return Arrays.stream(ChipColor.values())
                .filter(chipColor -> chipColor.name().equalsIgnoreCase(color))
                .findFirst()
                .orElse(null);
    }
```
여기서 Chip을 받는 calculateChipFee를 abstract 키워드를 사용한 이유
1. 칩의 색깔별 계산 로직이 다르다. 내부에서 abstract를 선언하며 각 색상별로 자체적인 구현을 가지도록 다형성을 활용하고 싶었다.
2. abstract를 사용했기 때문에 하위 클래스에서 반드시 구현해서 사용해야하는 강제성을 부여한다.  

abstract 대신 자바8부터 함수형 인터페이스와 람다를 이용하면 조금 더 읽기 편한 enum을 구현할 수 있다.
```java
    RED(chip -> chip.getFee() * 5),
    BLACK(chip -> chip.getFee() * 10),
    GOLD(chip -> chip.getFee() * 100);

    private final Function<Chip, Long> feeCalculator;

    ChipColor(Function<Chip, Long> feeCalculator) {
        this.feeCalculator = feeCalculator;
    }

    public long calculateChipFee(Chip chip) {
        return feeCalculator.apply(chip);
    }

    public static ChipColor getColor(String color) {
        return Arrays.stream(ChipColor.values())
                .filter(chipColor -> chipColor.name().equalsIgnoreCase(color))
                .findFirst()
                .orElse(null);
    }
```

### enum을 쓰면 뭐가 좋은가?
타입에 안전한 열거형 (Typesafe enum), Typesafe하다는 점은 굉장히 중요한 포인트라고 생각한다.  

```java
class Sample{

    enum UserInputButton {
        Yes, No
    }
    
    public static void main(String[] args) {
        UserInputButton input = getUserInput();

        if(input == 0){
           // Typesafe하지 않는, 0은 매직 넘버
        }
        
        if(input == MyErrorCode.IllegalArgumentException){
           // Typesafe하지 않는, 비논리적
        }

        if(input == UserInputButton.Yes){
           // Typesafe한 
        }
    }
}
```
main 함수에서 if(input == 0) 과 같은 꼴은 상수 코드를 매직넘버로 사용한다. Yes와 No 뿐이라 크게 불편함을 느끼지 않겠지만, 대답의 유형이 많아지거나 상수 코드가 자주 바뀔 때 가독성을 해칠 뿐 아니라 유지 보수를 어렵게 만들 것이다. Typesafe하지 않은 꼴에서는 if(input == MyErrorCode.IllegalArgumentException) 같은 비논리적인 비교를 컴파일 에러로 거르지 않기 때문에 안전하지 못한 코드를 만들기 십상이다.

**관련된 속성과 행위 묶기**  
자바의 열거형은 멤버를 가질 수 있다. 이를 '관련된 속성과 행위 묶기'라는 소제목으로 설명한 이유는 멤버를 가질 수 있는 문법 자체보다는, 코드의 응집력을 높이기 위한 설계 측면을 강조하고 싶었기 때문이다. 열거형을 사용하면 관련된 속성과 행위를 함께 묶을 수 있어서 코드의 구조를 더 명확하고 의미 있는 단위로 만들 수 있다.(코드의 가독성과 유지보수성을 향상)

### **전략 패턴과 템플릿 패턴을 참고용으로 다시 한번 정리**  
if else를 끊고자 팩토리로 생성부분을 분리하고 전략 패턴을 적용하였다. 실행중에 알고리즘 전략을 선택하여 객체 동작을 바뀌도록 하는 디자인 패턴인데 알고리즘 전략(조건)이 빈번하게 수정, 추가 되는 경우 적합한 패턴이다. SOLID중 OCP, DIP, 컴포지션, 다향성, 캡슐화등이 녹아있는 패턴이다.  

조건들을 전략 구현체로 정의하고 각각의 전략들을 캡슐화하여 인터페이스로 추상화 시킨다. 호출하는 클라이언트와는 상관ㅇ벗이 독립적으로 사용이 가능하고 메소드를 통해 전략 객체를 실시간으로 변경할 수 있다. 위와 같은 장점들이 있지만 전략이 늘어날 수록 ex) RedChipCalculator, BlackChipCalculator처럼 객체의 수가 늘어나서 관리하기가 힘들어진다.

### **템플릿 패턴**  
전략 패턴에 대해 공부하는중에 템플릿 패턴도 유사한점을 가지고있어서 둘의 확실한 차이점을 짚고 가고 싶었다. 전략 패턴과 템플릿 패턴 모두 알고리즘을 조건에 따라 적용한다는 공통점을 가지고있고 두 패턴 모두 OCP 원칙을 충족해서 클라이언트의 변경 없이 쉽게 확장하는 기능을 수행한다.  

가장 두드러지는 차이점은 템플릿 패턴은 상속을 이용하고 전략 패턴은 합성(컴포지션)을 사용한다. 따라서 전략 패턴은 클라이언트와 객체간의 결합 관계가 느슨한 반면에 템플릿 패턴은 더 밀접하게 (결합도가 높다)라고 이야기 할 수 있다. 전략 패턴은 인터페이스를 사용하지만 템플릿 패턴은 추상 클래스나 구체적인 클래스에 의존한다.  

따라서 단일 상속만이 가능한 자바에서는 상속 제한이 있는 템플릿 메서드 패턴보다는 많은 전략들을 느슨하게 사용할 수 있는 전략 패턴이 더 많이 사용되는것이다.  

### 결론
메소드 추출, 인터페이스 추상화로 클라이언트의 결합도를 낮추는 방법으로 접근을 시작했다. 반복되는 로직들을 팩토리로 분리했지만 확장시 클래스 생성과 else if 추가가 불가피한 상황이 존재했다. if else를 지우기 위해 팩토리 클래스를 map으로 변경도해보고 정적인 경우는 함수형 인터페이스를 적용한 enum으로도 리팩토링을 진행을 했지만 다양한 방법이 있을뿐 클라이언트의 변경을 최소화 시킨 시점 이후로는 같이 일하는 팀원이 더 편한 방식으로 같이 컨벤션을 맞춰 나갈꺼 같다. 
