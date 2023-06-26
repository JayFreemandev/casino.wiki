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
각 계산 클래스들을 추상화한 큰 틀의 인터페이스를 추출시키고 각 칩의 계산을 담당하는 메소드들을 추출하여 클래스화하였다.  
하지만 팩토리 메서드가 칩 객체 안에 존재하기 때문에 강하게 결합된 상태이다. 칩 객체에서 칩의 종류별로 계산을 책임지는 팩토리로 분리 하였다.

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

만약 다루는 데이터가 정적이라면 Factory가 아니라 Enum을 사용하는것고 고려해야한다.