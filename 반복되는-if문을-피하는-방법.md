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

그거 말고 enum을 쓰면 뭐가 좋은가?
자바에서의 열거형(enums)
처음 자바를 배웠을 때, annotation와 함께 가장 신기한 개념이었다. 어떻게 동작하는지도 모르고, 그저 사용 방식을 외워 사용해왔던 것 같아, 이번 포스팅을 정리하면서 좀 더 스스로 명확히 할 수 있도록 공부하려고 한다.

 

더하여 열거형의 조상 java.lang.Enum 타입을 흉내 내 보았다.

 

 

타입에 안전한 열거형 (Typesafe enum)
C언어의 Enum은 단순히 이름과 상수를 매핑하는 것에 가깝다. 이를 테면, 아래 C언어에서의 열거형 예시에서 DayOfweek.Tuesday와 Numers.Three 둘 다 상수 2가 할당이 되어있으므로, 논리적으로는 맞지 않으나 C언어에서는 '같다'로 처리된다. 

#include <stdio.h>

enum DayOfWeek {  
    Sunday = 0,        
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};

enum Numbers {  
    One = 0,        
    Two,
    Three,
    Four,
    Five
};

int main()
{    
    printf("%d\n", Three == Tuesday);    // true??
    return 0;
}
반면 자바에서는 서로 다른 Enum 타입의 비교는 컴파일 에러를 낳는다. 

class Typesafe_자바의Enum{
    enum DayOfWeek {
        Sunday,Monday,Tuesday,Wednesday,Thursday,Friday,Saturday
    }

    enum Numbers {
        One,Two,Three,Four,Five
    }

    public static void main(String[] args) {
        System.out.println(DayOfWeek.Tuesday == Numbers.Three); // ERROR!!
    }
}
별거 아닌 것 같은 차이라고 넘길 수 있지만 개인적으로 Typesafe하다는 점은 굉장히 중요한 포인트라고 생각한다. 사용자의 입력을 열거형을 이용해서 받는다고 할 때를 가정해보자.  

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
main 함수에서 if(input == 0) 과 같은 꼴은 상수 코드를 매직넘버로 사용한다. Yes와 No 뿐이라 크게 불편함을 느끼지 않겠지만, 대답의 유형이 많아지거나 상수 코드가 자주 바뀔 때 가독성을 해칠 뿐 아니라 유지 보수를 어렵게 만들 것이다.

 

Typesafe하지 않은 꼴에서는 if(input == MyErrorCode.IllegalArgumentException) 같은 비논리적인 비교를 컴파일 에러로 거르지 않기 때문에 안전하지 못한 코드를 만들기 십상이다.

 

'Typesafe 하다'의 의미는 더 공부하고, 경험하면서 계속 고민하고, 생각해봐야겠다. 

 

 

관련된 속성과 행위 묶기
자바의 열거형은 멤버를 가질 수 있다. '관련된 속성과 행위 묶기'라는 소제목을 사용한 이유는 멤버를 갖을 수 있다는 문법 자체보다, '코드 응집을 위한 설계'에 포인트를 주고 싶었기 때문이다.

 

(단순히 문법을 공부하기보다 사용해야 하는 이유에 집중하고 싶다는 말인데, 위 문장은 작성한 나조차 어렵고 막연한 것 같다. 최대한 쉽고 간단하게 설명해야 하는데..)

 

아래 코드처럼 Vehicle 열거형을 정의하면서 각 열거형 상수에 속성을 추가할 수 있다. 물론 여러 값을 지정할 수 도 있다.

enum Vehicle{
    BUS(1500), AIRPLANE(300000), TAXI(3000);

    private int price;

    Vehicle(int price){
        this.price = price;
    }
}
사용하는 이유에 집중하고 싶다고 했다. 이걸 언제 사용할 수 있을까? 왜 사용해야 할까. 내가 생각한 그 이유가 바로 '관련된 것끼리의 응집'이었다.

 

탈 것에 따라 다른 금액으로, 비용을 계산하는 로직을 짠다고 생각해보자. 

enum Vehicle{
   BUS, AIRPLANE, TAXI;
}

int calculateAmount(int person, Vehicle vehicleType){
   return getFee(vehicleType) * person;
}

int getFee(Vehicle vehicleType){
   if(vehicleType == VehicleType.BUS){
      return 1500;
   }
   
   if(vehicleType == VehicleType.AIRPLANE){
      return 300000;
   }
   
   if(vehicleType == VehicleType.TAXI){
     return 3000;
   }
}
이렇게 하면 결국엔 Vehicle 열거형은 열거형대로, 요금 조회와 계산은 또 다른 함수대로 별도의 메소드나 클래스를 필요로 하게 된다. 코드가 길어질 뿐 아니라, 탈 것의 유형이나 금액에 변경이 생길 때마다 메소드가 변경되어야 한다. 

 

Enum에서 멤버를 추가하면 다음처럼 관련된 코드를 묶을 수 있다.

enum Vehicle{
    BUS(1500), AIRPLANE(30000), TAXI(30000);

    private int fee;

    Vehicle(int fee){
        this.fee = fee;
    }
    
    int calculateAmount(int person){
        return fee * person;
    }
}

public static void main(String[] args) {
    Vehicle.BUS.calculateAmount(3);
}
또는 멤버로 Collection 자료형이나 아래처럼 함수형 인터페이스를 추가할 수 있다. 

enum VehicleType{
    BUS(1500, ()-> System.out.println("DRIVING")),
    AIRPLANE(300000, ()->System.out.println("FLYING")),
    TAXI(30000, ()->System.out.println("DRIVING"));

    private int fee;
    private Runnable go;

    VehicleType(int fee, Runnable go){
        this.fee = fee;
        this.go = go;
    }
    
    int calculateAmount(int person){
        return fee * person;
    }

    void run(){
        go.run();
    }
}
 

위 코드에서 요금을 계산하는 방식이 person * fee로 각 운송 수단마다 똑같다는 점이 불만족스럽다. 각 수단마다 반드시 요금 계산 방식을 정의하도록 하고 싶을 때는 추상 메소드를 사용할 수 있다.

enum VehicleType {
    BUS(1500) {
        @Override
        int calculateAmount(int person) {
            return person * fee;
        }
    },
    AIRPLANE(300000) {
        @Override
        int calculateAmount(int person) {
            int additionalFee = 30000;
            return person * fee + additionalFee * person;
        }
    },
    TAXI(30000) {
        @Override
        int calculateAmount(int person) {
            return fee;
        }
    };

    //private  int fee;
    protected int fee;
    
    VehicleType(int fee) {
        this.fee = fee;
    }

    abstract int calculateAmount(int person);
}
추상 메소드 calculateAmount를 각 열거형 상수마다 정의하도록 강제하여 요금 계산 방식을 정의한다. 이때 fee는 protected이어야 한다.

 

다음 파트에서는 왜 이런 문법이 적용되었는지, 동작 원리가 뭔지를 설명하겠다.

 

 

Enum의 원리
위 Enum 문법이 명확하게 와 닿지 않았다. 그래서 그 동작 원리를 알고 싶었다. 동작 원리를 알면 왜 이런 문법을 사용해야 하는지를 알 수 있을 것 같았다.

 

일단 열거형의 조상 java.lang.Enum을 흉내내기 앞서, Enum 또한 클래스 문법과 같다는 사실을 생각하고 시작해야 한다. 결국 class의 규칙을 똑같이 따른다. 아래 코드를 보자.

enum Vehicle{
    BUS(1500), AIRPLANE(300000), TAXI(3000);

    private int price;

    Vehicle(int price){
        this.price = price;
    }
}
열거형 상수부터 이해해야 한다. 사실 각 열거형 상수가 Vehicle 객체이다. 왜 뜬금없이 아래에 생성자를 정의하는지 이해가 되는가. 왜 static final로 정의하는지는 직접 고민해보길 바란다.    

abstract class Vehicle extends MyEnum {
    public static final Vehicle BUS = new MyVehicleType("BUS", 1500);
    public static final Vehicle AIRPLANE = new MyVehicleType("AIRPLANE", 300000);
    public static final Vehicle TAXI = new MyVehicleType("TAXI", 30000);

    private int fee;

    Vehicle(String name, int fee) {
        super(name);
        this.price = fee;
    }
}
그렇다면 왜 abstract 클래스로 Vehicle이 정의되었을까. 추상 메소드를 멤버로 추가하는 상황을 생각해보자.

abstract class Vehicle extends MyEnum {
    public static final Vehicle BUS = new Vehicle("BUS", 1500) {
        @Override
        int calculateAmount(int person) {
            return person * fee;
        }
    };
    public static final Vehicle AIRPLANE = new Vehicle("AIRPLANE", 300000) {
        @Override
        int calculateAmount(int person) {
            int additionalFee = 30000;
            return person * fee + additionalFee * person;
        }
    };
    public static final Vehicle TAXI = new Vehicle("TAXI", 30000) {
        @Override
        int calculateAmount(int person) {
            return fee;
        }
    };

    protected int fee;

    Vehicle(String name, int fee) {
        super(name);
        this.fee = fee;
    }

    abstract int calculateAmount(int person);
}
Vehicle을 추상 클래스로 정의하여 calculateAmount를 정의하지 않은 채로 두고, 각 열거형 상수 (Vehicle 객체)는 Vehicle 클래스의 익명 클래스로 인스턴스 되는 것이다. 

 

그래서 앞선 예시 코드에서 추상 클래스를 정의한 enum일 때만 fee를 private으로 둬선 안된다고 언급했던 것이다. fee는 익명 클래스가 생성될 때 calculateAmount를 정의하면서 사용될 것이기 때문에 마치 자식 클래스에 권한을 주는 것처럼 protected로 선언해야 했던 것이다.

 

이 배경을 알고 보면 앞선 Enum 문법이 조금은 덜 이상하고 신기해 보일 것이라고 생각한다.

enum VehicleType {
    BUS(1500) {
        @Override
        int calculateAmount(int person) {
            return person * fee;
        }
    },
    AIRPLANE(300000) {
        @Override
        int calculateAmount(int person) {
            int additionalFee = 30000;
            return person * fee + additionalFee * person;
        }
    },
    TAXI(30000) {
        @Override
        int calculateAmount(int person) {
            return fee;
        }
    };

    protected int fee;
    
    VehicleType(int fee) {
        this.fee = fee;
    }

    abstract int calculateAmount(int person);
}
 

java.lang.Enum 흉내 내기
마지막으로 java.lang.Enum을 흉내내 보려고 한다. enum의 기본적인 메소드 (compareTo(), equals(), valueOf(), values(), ordinal(), name())을 구현해보았다.

abstract class MyEnum<T extends MyEnum> implements Comparable<T>{
    //private static int index = 0;
    private int ordinal;
    private String name;

    protected MyEnum(String name, int ordinal){
        this.name = name;
        this.ordinal = ordinal;
    }

    protected String name(){
        return name;
    }

    protected int ordinal(){
        return ordinal;
    }

    // XXX :: values()와 valueOf()는 컴파일러가 생성한다.

    @Override
    public boolean equals(Object object){
        return object == this;
    }
    
    @Override
    public int compareTo(T o) {
       if(this.getClass() != o.getClass()){
            throw new ClassCastException();
       }

       return this.ordinal - o.ordinal();
    }
}
index(현재 등록된 열거형 상수 개수)와 enumList를 클래스 변수로 두어 상속한 열거형 타입의 상수 개수와 객체들을 공용으로 관리할 수 있도록 하였다. 객체를 저장한 List에서 매개변수로 들어온 이름에 해당하는 객체를 찾아 반환한다. 존재하지 않을 경우 예외를 발생시킨다.

 

위 코드에서 enum의 values()와 valueOf() 메소드를 잘못 구현했었다가 댓글을 확인하고 정정하였습니다.

 

enum의 values()와 valueOf()는 컴파일러가 자동 생성합니다.

 

 

비교되는 객체가 o를 MyEnum을 상속한 클래스 객체로 제한하기 위해 MyEnum<T extends MyEnum> implements Comparable<T> 꼴로 T를 지정하였다. o.ordinal가 포함됨을 보장할 수 있다.

 

정리
우아한테크코스 프리코스를 준비하면서 코드의 가독성을 위해 Enum을 사용했다.

 

사실 이전까지 Enum이 있다는 것을 알았지 왜 써야 하는지, 어떤 점이 좋은지 생각해본 적 없었다. 객체지향 프로그래밍을 고민하면서 느낀 Enum의 사용 이유를 동작 원리와 함께 정리하고 싶었다.

 

Enum을 직접 구현하는 것이 재밌었다. 아직 흉내 정도지만 왜 Enum 문법이 그렇게 되었나를 생각하면서 반대로 거슬러 올라가 이렇게 짜였지 않았을까 고민하는 시간이 공부가 많이 되었던 것 같다.

전략 패턴과 템플릿 패턴
Strategy 패턴을 써보셨군요 ㅎ 어떤 장점이 있을까요?

### 결론
메소드 추출, 인터페이스 추상화로 클라이언트의 결합도를 낮추는 방법으로 접근을 시작했다. 반복되는 로직들을 팩토리로 분리했지만 확장시 클래스 생성과 else if 추가가 불가피한 상황이 존재했다. if else를 지우기 위해 팩토리 클래스를 map으로 변경도해보고 정적인 경우는 함수형 인터페이스를 적용한 enum으로도 리팩토링을 진행을 했지만 다양한 방법이 있을뿐 클라이언트의 변경을 최소화 시킨 시점 이후로는 같이 일하는 팀원이 더 편한 방식으로 같이 컨벤션을 맞춰 나갈꺼 같다. 
