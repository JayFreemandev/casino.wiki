음식 재료 List들을 반환하는 메소드를 읽기 전용으로 만들어서 수정할 수 없게 만들기 위해 Collections.unmodifieableList를 사용하였는데 불변을 보장하기 위해 사용했지만 외부 수정은 막을 수 있으나 원본 수정시 변형이 일어나는것을 발견했다.
```java
    public List<String> getIngredients() {
        return Collections.unmodifiableList(ingredients);
    }
```

예를 들어서, 
```java
List<String> originalList = new ArrayList<>();
originalList.add("Apple");
originalList.add("Banana");

List<String> unmodifiableList = Collections.unmodifiableList(originalList);

System.out.println(unmodifiableList); 

originalList.add("Orange"); // 원본 리스트에 새로운 요소 추가

System.out.println(unmodifiableList);
```
첫 번째 출력은 "Apple, Banana"로 나타나지만, 원본 리스트에 "Orange"이 추가된 후에는 두 번째 출력에서 "Apple, Banana, Orange"가 출력됩니다. unmodifiableList로 생성한 객체의 수정은 UnsupportedOperationException로 막지만 원본이 바뀌면 불변성을 보장하지 않게 된다.  

여기서 간단한 해결 방법은 방어적 복사를 이용하여 변경을 방지하는법이다.

**방어적 복사**  
```java
public List<String> getIngredients() {
    List<String> copy = new ArrayList<>(ingredients);
    return Collections.unmodifiableList(copy);
}
```
위 코드에서는 ArrayList의 생성자를 사용하여 ingredients의 복사본을 생성하고, 복사된 리스트를Collections.unmodifiableList로 래핑하여 반환했다. 이렇게 함으로써 원본 리스트의 수정이 UnmodifiableList에 영향을 주지 않으며, UnmodifiableList는 불변성을 보장할 수 있게 된다.

```java
List<String> ingredients = new ArrayList<>();
ingredients.add("Salt");
ingredients.add("Pepper");

Meal meal = new Meal("Chicken", ingredients);
List<String> mealIngredients = meal.getIngredients();

System.out.println(mealIngredients); 

// 원본 컬렉션에 마늘 추가
ingredients.add("Garlic");

System.out.println(mealIngredients); 
```
두 출력값 모두 [Salt, Pepper], 마늘이 보이지 않는다.  
원본 컬렉션인 ingredients를 수정해도 mealIngredients에는 영향을 주지 않고 동일한 값을 유지하는걸 볼 수 있다.  