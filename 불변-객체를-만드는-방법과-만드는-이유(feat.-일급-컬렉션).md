## 불변 객체를 만드는 방법과 이유
불변 객체가 왜 필요할까? 스레드에 안전하다, 보안에 좋다 등의 얘기를 찾을 수 있었지만, 그 중에서도 가장 와닿았던건 재사용을 위한 캐싱이다.

예를 들면 String이 중복이 많은 경우, 모든 String 변수의 문자열 값을 위해 heap에 String 객체가 마구 만들어지는 것이 아니라, 사용한 String을 StringPool에 저장하고, 이 후 그 값을 사용하게 된다면 그 곳을 동일하게 참조하게 하면 되도록 한다. 반대로 중복이 적고 변화가 많은 경우 StringBuilder 처럼 가변 객체를 사용해서 캐시 없이 객체로 관리할 수 있다.  

자주 사용하는 Integer 클래스도 불변형이다. final로 지정되어 상속을 제한했고 내부적으로는 max, min 값들이 static final하게 지정되어있다. 내부 int value는 최초에만 대입된다 class를 끼고 직접 메모리 참조값을 바꾸는 경우가 아니라면 이후는 변경이 불가능한 객체다.  

참조 타입
원시 타입은 참조값이 존재하지않아서 외부로 내보내는 경우 불변이라 setter를 이용해 값을 직접 바꾸는거 아닌 이상은 불변 상태를 유지 할 수 있지만 참조 타입 경우는 이야기가 다르다. 

```java
public class AgentGroup {
    private final List<Agent> AgentGroup ;

    public Cars(List<Agent> AgentGroup ) {
    	this.AgentGroup = AgentGroup ;
    }
}

public class Agent{
    private final String name;

    public Agent(String name) {
    	this.name = name;
    }
}
```

위의 예제에서 AgentGroup은 이름을 가지고 있는 에이전트 List 의 형태로 가지고 있습니다.  
이 경우 AgentGroup 클래스는 Setter와 Getter가 존재하지 않기 때문에 외부에서 값을 제어 할 수 없다고 생각할 수 있지만 final이 너무나 쉽게 값이 변경된다.  
```java
public static void main(String[] args) {
    List<Agent> Agents = new ArrayList<>();
    Agents.add(new Agent("양정팔"));
    AgentGroup agentGroup = new AgentGroup(Agents);  

    for(Agent agent : agentGroup) {
        System.out.println(Agents.toString()); // 결과 : 양정팔
    }

    System.out.println(agentGroup);  // 주소 @4b1210ee

    out.add(new Car("이상구")); 
    System.out.println(cars) // @4b1210ee

    for(Agent agent : agentGroup) {
        System.out.println(Agents.toString()); // 결과 : 양정팔 이상구
    }
}
```
AgentGroup이 생성될 때 인자로 넘어온 리스트를 외부에서 변경하면 AgentGroup가 참조하고 있는 내부 인스턴스 또한 변한다. 위의 예에서 AgentGroup의 인스턴스 변수인 private final List<Agent> agentGroup 가 불변이길 원하지만 다른 값을 넣더라도 같은 주소값을 가지면서 값을 추가적으로 갖게 된다. 불변 객체란 외부에서 불변 객체의 값을 수정 할 수 없는 객체를 의미하지만 위 상황은 불변 객체라고 이야기 할 수없다.

```java
public class AgentGroup{
    private final List<Agent> agents;

    public AgentGroup(List<Agent> agents) {
        this.agents= new ArrayList<>(agents);
    }

    public List<Agent> getAgents() {
    	return agents;
    }
}
```
생성자를 통해 값을 전달받을 때 new ArrayList<>(agents) 를 통해 새로운 값을 참조하도록 복사해서. 이렇게 되면 외부에서 넘겨주는 List와 내부적으로 사용하는 인스턴스 변수가 참조하는 값이 다르기 때문에 외부에서 제어가 불가능 하다. 하지만 Getter를 사용해서 얼마든지 값을 변경해버릴 수 있기때문에 완벽한 불변이라고는 할 수 없다. 따라서 unmodifiableList를 통한 방어적 복사를 이용해야한다.

```java
public class AgentGroup {
    private final List<Agent> agents;

    public AgentGroup(List<Car> agents) {
    	this.agents= new ArrayList<>(agents);
    }

    public List<Agent> getAgents() {
        return Collections.unmodifiableList(agents);
    }
}
```
new ArrayList<> 없이 그냥 unmodifiableList만 사용한다면 다음과 같은 [문제점](https://github.com/JayFreemandev/Casino/wiki/UnmodifiableList%EA%B0%80-%EB%B6%88%EB%B3%80%EC%9D%84-%EB%B3%B4%EC%9E%A5%ED%95%B4%EC%A3%BC%EC%A7%80%EB%8A%94-%EC%95%8A%EB%8A%94%EB%8B%A4.)이 발생한다. 다른 위키에서 프로젝트에서 사용한 예시와 함께 정리했다.


**객체 복사에 관한 정리 **  
unmodifiableList말고도 다른 복사 방법이 있지만 copyOf는 사용한 적이 없어서 어떤 상황에서 쓸지 정리했다.   
List.copyOf는 함수호출로 생성된 객체가 원본 객체를 복사한 객체이므로 둘 사이의 아무런 관계가 없다.  
하지만, Collections.unmodifiableList는 내부적으로 원본 객체를 그대로 가지고 있기 때문에 원본 객체 수정 시 unmodifiable list 또한 영향을 받는다.

만약 new ArrayList로 참조 끊어주는거 아니면 copyOf 사용하면 될 거 같다.  

**final에 대한 반대 의견**    
인수와 변수 선언에서 final 키워드를 모두 없앴다. 실질적인 가치는 없으면서 코드만 복잡하게 만든다고 판단했기 때문이다. final을 제거하겠다는 결정은 일부 기존 관례에 어긋난다. 예를 들어, 로버트 시몬스는 "코드 전체에 final을 사용하라....."고 강력히 권장한다. 확실히 나와 다른 생각이다. 내가 보기에 final 키워드는 final 상수 등 몇 군데를 제하면 별다른 가치가 없으며 코드만 복잡하게 만든다. 어쩌면 내가 이렇게 느끼는 이유는 내가 짠 단위 테스트가 final 키워드로 잡아낼 오류를 모두 잡아내기 때문인지도 모르겠다.
<클린코드 p.356 >

사실 final의 사용을 추천 하는 자료들도 더 많은데다가 위 책의 내용도 자신의 주장이 일반적이지 않다는걸 드러냅니다. 중요한건 final을 얼마나 알고 어떤 의도로 사용하는지가 중요하다고 생각합니다. 일급 컬렉션 경우 조금은 다른 이야기지만 불변 객체를 사용한다면 객체가 계속 생성된다면 어떤 단점이 있을까? 예를 들면 총 시도를 1000번 했다고 가정하면 인스턴스화가 1000개. 이정도로 불변을 적용해야 할까?

### 일급 컬렉션
콜렉션을 포함한 클래스는 반드시 다른 멤버 변수가 없어야 한다. Collection을 Wrapping 하면서, Wrapping 한 Collection 외 다른 멤버 변수가 없는 상태를 일급 컬렉션이라고 한다. 

**특징**
- 명확한 이름을 가진 컬렉션
- 컬렉션 불변성 보장
- 상태와 행위를 한 곳에서 관리(응집도)
- 비지니스에 종속적인 자료구조

카지노에서 에이전트들은 손님들의 숙박, 식사, 환전등을 도와주는 사람이다.  
- 최대 5명만 등록가능하고 에이전트는 중복 등록이 불가능하다.

```java
public class AgentService {
    private static final int AGENT_MAX_SIZE = 5;

    public void createAgentList() {
        List<Agent> agents = createNonDuplicateAgents();
        validateAgentSize(agents);
        validateAgentDuplicate(agents);
    }

    private void validateAgentSize(List<Agent> agents) {
        if (agents.size() > AGENT_MAX_SIZE) {
            throw new IllegalArgumentException("에이전트는 최대 5명까지만 등록할 수 있습니다.");
        }
    }

    private void validateAgentDuplicate(List<Agent> agents) {
        Set<Agent> nonDuplicateAgents = new HashSet<>(agents);
        if (nonDuplicateAgents.size() != agents.size()) {
            throw new IllegalArgumentException("중복되는 에이전트를 등록할 수 없습니다.");
        }
    }

    private List<Agent> createNonDuplicateAgents() {
        return new ArrayList<Agent>();
    }
}
```
예시들을 살펴보면 List<Agent>는 그럼 모두 위와 같은 벨리데이션 검증 로직이 사용되야하는가?  
신규 입사자가 위 서비스 로직을 본다면 어떻게 검증 로직이 필요한지 알 수 있을까?  
필요한 조건을 만족하는 자료구조를 만들기 위해 일급 컬렉션을 사용한다.  

```java
    private static final int AGENT_MAX_SIZE = 10;

    private final List<Agent> agents;

    public AgentGroup(List<Agent> agents) {
        validateAgentSize(agents);
        this.agents = agents;
    }

    public List<Agent> getAllAgents() {
        return Collections.unmodifiableList(agents);
    }

    private void validateAgentSize(List<Agent> agents) {
        if (agents.size() > AGENT_MAX_SIZE) {
            throw new IllegalArgumentException("에이전트는 10명까지만 등록할 수 있습니다.");
        }
    }
}
```
필요한 조건을 검증하는 커스텀한 자료구조를 가진 일급 컬렉션을 적용한다면 비지니스의 종속된 자료구조가 완성된다.  
```java
public class AgentService {
    public void createAgentList() {
        AgentGroup agentGroup = new AgentGroup(createNonDuplicateAgents());
    }

    private List<Agent> createNonDuplicateAgents() {
        return new ArrayList<Agent>();
    }
}
```
그렇다면 List<Agent>의 원소중에서 내가 원하는 에이전트를 조회하기 위해서 find 메서드를 만든다고 가정해 보면  만약 비즈니스 로직에서 find 행위를 수행하는 메소드를 작성하면, List<Agent> 을 사용하는 모든 영역에서 중복되는 find 메소드를 작성해야 할 것이다.

즉, find 메서드를 필요로 하는 여러 개의 클래스나 메서드가 있다면, 각각에서 find 메서드를 구현해야 합니다. 이는 코드의 중복과 유지보수의 어려움을 초래할 수 있습니다. 이런것을 막아주는 역할 또한 일급 컬렉션이 수행할 수 있다. 
멤버변수의 상태와 필요한 로직을 수행하는 행위를 enum처럼 일급 컬렉션 클래스에서 한번에 관리하는 것이다.

```java
public class AgentGroup {
    public Optional<Agent> findAgentByName(final String name) {
        return agents.stream()
                .filter(agent -> agent.getAgentName().equals(name))
                .findFirst();
    }
}

```
정리하면 일급 컬렉션은 특정 도메인 개념을 한 번 더 래핑하여 의미 있는 이름과 함께 해당 개념을 조작하는 메서드를 제공하는 컬렉션입니다 AgentGroup 클래스를 통해 Agent 객체들을 한 곳에서 관리하고 조작할 수 있으며, 그룹 내의 특정 조건에 맞는 Agent를 검색하는 기능을 제공합니다. 이로써 도메인 개념을 표현하는 일급 컬렉션을 활용하여 코드의 가독성과 응집도를 높일 수 있습니다.

reference  
https://tecoble.techcourse.co.kr/post/2020-05-18-immutable-object/
https://ecsimsw.tistory.com/entry/%EC%9E%90%EB%B0%94-%EA%B9%8A%EC%9D%B4-%EC%95%8C%EA%B8%B0-Immutable-%EA%B0%9D%EC%B2%B4%EC%99%80-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EA%B5%AC%EC%84%B1  
https://dev-cool.tistory.com/28  
https://jojoldu.tistory.com/412  
