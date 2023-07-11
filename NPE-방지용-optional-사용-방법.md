http://homoefficio.github.io/2019/10/03/Java-Optional-%EB%B0%94%EB%A5%B4%EA%B2%8C-%EC%93%B0%EA%B8%B0/

Optional 사용 시 주의점
1. .isPresent(), .get()은 잘못 만들어진 함수다.
- 결국 null 확인 후, 반환하는 코드로 밖에 안된다.
- orElse(), orElseGet(), orElseThrow 를 사용하라

 

Optional<Integer> sampleOptional = Optional.of(null);
if(sampleOptional.isPresent()){
sampleOptional.get();
}

 

2. null 보다 기본 값을 사용하자.
int test = sampleOptional.orElse(null); // NPE :: 컴파일 시점에서는 잡을 수 없다.
test = sampleOptional.orElse(0); // 리스트라면 Collections.emptyList();

 

3. Optional 로 null 을 참조하지 말자.
Optional<Integer> optionalInteger = null; // optional 변수가 null 인지 확인하고, 내부가 null 인지 확인하고...

 

4. of와 ofNullable 를 구분하자.
- 반드시 x가 null 일 수 있는 경우에만 ofNullable 를 사용한다.
Optional.ofNullable(null);
Optional.of(null);

 

5. Optional 을 필드, 매개 변수, 제네릭 타입으로 쓰지 말아라
- someFunction(Optional<Integer> i)

 
null 사용 시 주의점
1. API 에 가급적 null 을 사용하지 않는다.
- null에 유연한 메소드가 아닌, 명시적으로 기능을 분리할 수 있는 방법을 찾아라

 

1-1. null을 반환하지 말아라

 

- 반환값이 반드시 있어야 하는데 처리 결과가 없는 경우 예외를 터트리는 방법도 고려해라.
- null이 아닌 기본값으로 표시할 순 없는지 고민하라 (정수라면 0, 리스트라면 빈 리스트 등)
- 정 안될 경우 Optional 반환해라.

 

1-2. null을 인자로 받지 말아라


- 연사자 오버로딩으로 null을 받는 함수를 숨기자.

 

2. 메서드와 클래스를 작게 만들어라 (null의 범위를 캡슐화해라)
- 상태(null)를 메소드 안에 숨기는 식으로 개발하면, NPE 또는 기타 사이드 이펙트를 줄일 수 있을 것이다.
- 설계가 잘된 코드에선 null위험도 적다. null에 안전한 코드가 좋은 코드, 역으로 좋은 코드를 짜면 null에 안전하다.

 

3. 초기화를 명확히해라
 

4. 여담) 자바의 엘비스 연산자 도입
자바에서도 코틀린의 엘비스 연산자, assertion 도입에 대한 논의가 있었다고 한다.

 

person?.getName()?.split(“,”)?.length 와 같은 형태 꼴은- 디미터 법칙을 무시하고, 오히려 null 사용을 부추긴다.


- 이런 꼴이 필요한 설계는 좋은 설계가 아니다. 좋지 못한 설계를 열어주는 것과 같다.
- Optional를 사용해라는 이유로 채택되지 못했다.

Optional 정리하기
stream의 최종 연산으로 Optional을 반환하는 경우가 많다. (findAny(), findFirst(), max(), min(), reduce().. )

대충 아는 정도였지 제대로 알지 못하여 항상 정리하기로 마음만 먹고 미뤄왔던 것 같아 자주 사용하는 문법이라도 정리할 생각으로 글을 작성한다.

 

Optional 객체 생성 :: of(), ofNullable(), empty()
Optional.of를 사용해서 value를 담은 Optional 객체를 생성할 수 있다. value가 null인 경우 NullPointerexception을 발생시킨다.

public static void of(String[] args) {
    Optional<String> opStr1 = Optional.of("111");
    Optional<String> opStr2 = Optional.of(null); // NullPointerException
}
 

Optional.ofNullable를 사용하여 value를 담은 Optional 객체를 생성할 수 있다. 이름처럼 value가 null인 경우에도 NPE를 발생시키지 않으며 empty 객체로 초기화 된다.

public static void ofNullable(String[] args) {
    Optional<String> opStr3 = Optional.ofNullable("111");
    Optional<String> opStr4 = Optional.ofNullable(null);
}
 

empty 객체는 Optional의 value 값이 null인 Optaional이다. Optional을 초기화할 때는 직접 null로 초기화하는 것보다, empty() 객체를 참조하도록 하는 것이 바람직하다. (empty는 제네릭 메소드로 Optional.value의 타입을 지정할 수 있다.)

 

null을 대입해버리면 의미를 갖지 못한채 NPE를 야기할 수 있지만, empty()를 사용하면 이것으로 '없음'을 나타낼 수 있기 때문이다.

public static void empty(String[] args) {
    Optional<String> opStr5 = Optional.<String>empty();
}
 

Optional 생성과 관련된 자바 코드를 살펴보면 다음과 같다. 

public final class Optional<T> {
    private static final Optional<?> EMPTY = new Optional<>();

    private final T value;

    private Optional() {
        this.value = null;
    }

    public static<T> Optional<T> empty() {
        @SuppressWarnings("unchecked")
        Optional<T> t = (Optional<T>) EMPTY;
        return t;
    }

    private Optional(T value) {
        this.value = Objects.requireNonNull(value);
    }
    
    public static <T> Optional<T> of(T value) {
        return new Optional<>(value);
    }

    public static <T> Optional<T> ofNullable(T value) {
        return value == null ? empty() : of(value);
    }
}
 

Optional value 가져오기 :: get(), orElse(), orElseGet(), orElseThrow()
Optional에 담긴 value를 가져올 땐 get(), orElse(), orElseGet()을 사용한다. 

 

get()은 value 값 자체를 반환하고, null 일 경우에는 NoSuchElementException을 발생시킨다. 

 

이를 대비할 수 있는 방법이 orElse()와 orElseGet()인데, orElse는 예외 시 대신하여 리턴할 대체 값을 지정하고, orElseGet은 인자로 받은  supplier를 실행한다. 또는 orElseThrow()로 NoSuchElementException 외에도 지정한 예외를 발생시킬 수 있다. 

public static void main(String[] args) {
    Optional<String> opStr1 = Optional.ofNullable("something");
    System.out.println(opStr1.get()); // something
    System.out.println(opStr1.orElse("empty")); // something
    System.out.println(opStr1.orElseGet(String::new)); // something

    Optional<String> opStr2 = Optional.ofNullable(null);
    System.out.println(opStr2.get()); // NoSuchElementException
    System.out.println(opStr2.orElse("empty")); // empty
    System.out.println(opStr2.orElseGet(String::new)); 
    opStr2.orElseThrow(IllegalArgumentException::new); // IllegalArgumentException
}
 

Optional value 처리, 가공하기 :: filter(), map(), flatMap()
Optional 객체에서도 Stream에서처럼 filter(), map(), flatMap()이 구현되어있다. Stream과의 사용이 똑같고, 아래 예제로도 이해가 쉬워 코드로 정리하고 넘어간다.

class Optional처리하기 {
    public static void main(String[] args) {
        Optional<String> opStr1 = Optional.ofNullable("something");
        Name validName = opStr1.filter(s -> s.length() > 3)
                .map(Name::new)
                .orElseThrow(IllegalArgumentException::new);
    }
}
class Name{
    private final String name;
    public Name(final String name){
        if(name.length() <= 3){
            new IllegalArgumentException();
        }

        this.name = name;
    }
}
 

Optional value가 null인 경우 :: isPresent(), ifPresent(), ifPresentOrElse()
null인 경우를 확인하거나 null인 경우를 처리할 로직을 정할 수 있다.

 

isPresent()는 값이 존재하는지 boolean 값을 반환하고, ifPresent(Consumer<T> action)은 null이 아닐 경우에만 action을 실행한다.

 

ifPresentOrElse(Consumer action, Runnable emptyAction)는 value가 null인 경우 처리할 로직과 null이 아닌 경우 처리할 로직을 모두 넘길 수 있다.

/**
 * If a value is present, performs the given action with the value,
 * otherwise does nothing.
 *
 * @param action the action to be performed, if a value is present
 * @throws NullPointerException if value is present and the given action is
 *         {@code null}
 */
public void ifPresent(Consumer<? super T> action) {
    if (value != null) {
        action.accept(value);
    }
}

/**
 * If a value is present, performs the given action with the value,
 * otherwise performs the given empty-based action.
 *
 * @param action the action to be performed, if a value is present
 * @param emptyAction the empty-based action to be performed, if no value is
 *        present
 * @throws NullPointerException if a value is present and the given action
 *         is {@code null}, or no value is present and the given empty-based
 *         action is {@code null}.
 * @since 9
 */
public void ifPresentOrElse(Consumer<? super T> action, Runnable emptyAction) {
    if (value != null) {
        action.accept(value);
    } else {
        emptyAction.run();
    }
}
 

Optional로 '없음'을 알리는 습관
어떤 로직의 계산 결과가 없음을 알리는 방법으로 가장 쉬운 것은 역시 null을 반환해버리는 것이라고 생각한다. 그 계산 결과를 받아서 처리하는 다음 로직에서 null을 어떻게 처리할지를 전혀 신경쓰지 않는다면 말이다.

 

다음 로직은 반환된 결과가 null인지 매번 if문으로 체크를 해야할 것이다. null이 가능함을 생각하지 못하고 오류를 만들 여지가 있고, 처리한다고 하더라도 가독성이 좋지 못한 코드를 만들어야할 것이다.

 

자바에서도 직접적인 null 비교 (ex, car == null)를 피할 수 있도록 Objects 클래스에 isNull(), nonNull(), requireNonNull() 과 같은 메소드를 제공하고 있다.

 

Optional을 사용하면 계산의 결과가 null임을 쉽게 알리거나 그런 상황을 대비한 로직을 마련할 수 있다.

 

앞으로는 계산의 결과가 '없음'을 null로 리턴하는 것이 아닌 Optional로 감싸는 것은 어떤지 고민하고 선택의 근거를 잡을 생각이다.


NPE 방지를 위해 사용중인 TextFile 클래스에 Optional을 적용했다.
```JAVA
public class TextFile {

    private final Map<String, String> attributes;
    private final List<String> lines;

    public TextFile(File file) throws IOException {
        attributes = new HashMap<>();
        attributes.put("path", file.getPath());
        lines = Files.lines(file.toPath()).collect(Collectors.toList());
    }

    public Map<String, String> getAttributes() {
        return attributes;
    }

    public void addLineSuffix(final String prefix, final String attributeName) {
        for (String line : lines) {
            if (line.startsWith(prefix)) {
                attributes.put(attributeName, line.substring(prefix.length()));
                break;
            }
        }
    }

    public int addLines(int start, Predicate<String> isEnd, String attributeName) {
        final StringBuilder accumulator = new StringBuilder();
        int lineNumber;
        for (lineNumber = start; lineNumber < lines.size(); lineNumber++) {
            final String line = lines.get(lineNumber);
            if (isEnd.test(line)) {
                break;
            }
            accumulator.append(line).append("\n");
        }
        attributes.put(attributeName, accumulator.toString().trim());
        return lineNumber;
    }
}
```
NPE 발생 가능한 포인트는 많이 존재한다. 

1. File 매개 변수 자체가 없을 가능성  
```java
attributes.put("path", Optional.ofNullable(file).map(File::getPath).orElse(null));
```
2. File이 null인 경우 lines 에서 NPE  
```java
lines = Optional.ofNullable(file).map(this::readLinesFromFile).orElse(Collections.emptyList());
```


