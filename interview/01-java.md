## Java의 특징
- 객체 지향 언어로써 캡슐화, 상속, 추상화, 다형성을 지원한다. (각각의 의미는 아래 `객체지향의 4대 특징` 항목에서 정리한다.)
- JVM에서 동작하기 때문에 운영체제와 상관없이 독립적으로 작동하여 이식성이 높다.
- Garbage Collector에 의해 메모리가 관리된다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/37)
<br><br><br>



## 객체지향 프로그래밍이란?
- 객체지향 프로그래밍(Object-Oriented Programming, OOP)이란?
  - 프로그램을 여러 개의 독립적인 객체(Object)들의 집합으로 바라보고, 각 객체가 가진 데이터(속성)와 행위(메서드)를 정의한 뒤, 객체 간의 상호작용(메시지 전달)을 통해 전체 비즈니스 로직을 구성하는 프로그래밍 패러다임이다.
- 절차지향 프로그래밍과의 차이
  - 절차지향 프로그래밍은 "무엇을 할 것인가"에 초점을 맞춰, 데이터와 그 데이터를 처리하는 함수(로직)를 분리하여 순서대로 실행하는 방식이다.
  - 객체지향 프로그래밍은 "누가 할 것인가"에 초점을 맞춰, 데이터와 그 데이터를 다루는 함수(메서드)를 하나의 객체로 묶어(캡슐화) 관리한다.
  - 절차지향은 로직이 단순할 때는 이해하기 쉽지만, 규모가 커질수록 데이터와 함수 간의 관계가 복잡해져 유지보수가 어려워지는 반면, 객체지향은 객체 단위로 책임을 분리해 대규모 시스템의 복잡도를 관리하기에 유리하다.
- 객체지향 프로그래밍의 목적
  - 현실 세계의 사물이나 개념을 소프트웨어 상의 객체로 모델링함으로써, 코드의 재사용성을 높이고 유지보수를 용이하게 하는 것을 목표로 한다.
  - 이를 위해 캡슐화, 상속, 추상화, 다형성이라는 4대 특징을 기반으로 설계 원칙(SOLID)을 적용한다.
- 장점과 단점
  - 장점: 코드의 재사용성이 높고, 유지보수와 확장이 용이하며, 대규모 협업 개발에 적합하다.
  - 단점: 객체 간의 상호작용(메시지 호출)이 많아질수록 처리 속도가 절차지향에 비해 상대적으로 느릴 수 있고, 설계 단계에 많은 시간과 노력이 필요하다.
<br><br><br>



## 객체지향의 4대 특징
- 캡슐화
  - 데이터(변수)와 관련된 기능(메서드)을 하나의 클래스로 묶어서 사용할 수 있으며, 이를 통해 정보은닉 효과를 얻을 수 있다.
- 상속성
  - 부모 클래스의 변수나 메서드를 자식 클래스에게 물려줄 수 있다.
  - 자식 클래스는 부모 클래스에게 상속받음으로써 변수나 메서드를 다시 선언하지 않고 사용할 수 있다.
- 추상화
  - 사물들의 공통적인 특징을 파악해서 하나의 개념으로 다루는 것을 뜻한다.
  - 객체의 공통적인 속성과 행위를 추출하여 정의하는 것을 말한다.
  - 공통적인 속성과 행위를 모아 정의하면, 반복적인 코드를 줄일 수 있고, 보다 효과적인 클래스 간의 관계를 설정하여 유지보수가 용이해진다.
- 다형성
  - 하나의 객체나 메서드가 여러가지 다른 형태를 가질 수 있는 것을 뜻한다.
  - 오버라이딩과 오버로딩 그리고 상속받은 객체의 참조변수 형변환 등이 있다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/38)
<br><br><br>



## 객체지향의 5대 원칙(SOLID)
- 단일 책임 원칙(Single Responsibility Principle)
  - 소프트웨어의 설계 부품(클래스, 함수 등)은 하나의 책임만 가진다.
  - 클래스의 기능(책임)이 많아지면 내부 함수끼리 강한 결합이 발생할 가능성이 높으므로 응집도는 높이고 결합도는 낮춰야 한다.
    - `결합도 : 모듈(클래스) 간의 상호 의존 정도로써, 결합도가 낮으면 상호 의존성이 줄어들어 객체의 재사용이나 수정, 유지보수가 용이해진다.`
    - `응집도 : 하나의 모듈 내부에 존재하는 구성 요소들의 기능적 관련성으로, 응집도가 높은 모듈은 하나의 책임에 집중하고 독립성이 높아져 재사용이나 기능의 수정, 유지보수가 용이해진다.`
- 개방-폐쇄 원칙(Open-Closed Principle)
  - 소프트웨어 엔티티(클래스, 모듈, 함수 등)는 확장에 대해서는 열려 있어야 하지만 변경에 대해서는 닫혀 있어야 한다.
  - 이를 위해 인터페이스를 사용하기도 한다.
- 리스코프 치환 원칙(Liskov Substitution Principle)
  - 자식 클래스는 부모 클래스의 기능을 대체해서 수행할 수 있어야 한다.
  - 부모 클래스의 인스턴스 대신에 자식 클래스의 인스턴스를 사용해도 문제가 없어야 한다는 것을 의미한다.
- 인터페이스 분리 원칙(Interface Segregation Principle)
  - 자신이 사용하지 않는 메서드에 의존 관계를 맺으면 안된다.
  - 큰 덩어리의 인터페이스들을 작은 단위들로 분리시키고, 꼭 필요한 메서드들만 사용하여 내부 의존성 관계를 느슨하게 한다.
- 의존 역전 원칙(Dependency Inversion Principle)
  - 상위 모듈은 하위 모듈에 종속되어서는 안된다.
  - 의존 관계를 맺을 때, 구체적인 클래스보다는 인터페이스나 추상 클래스와 관계를 맺어야 한다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/39)
<br><br><br>



## 배열 인덱스 접근 방식
- 배열(Array)이란?
  - 동일한 타입의 데이터를 메모리상에 연속된 공간에 나열하여 저장하는 자료구조이다.
  - 선언과 동시에 크기가 고정되며, 각 요소는 인덱스(0부터 시작하는 정수)를 통해 접근한다.
- 시간 복잡도
  - 배열의 특정 인덱스에 대한 접근(조회)은 O(1)의 시간 복잡도를 갖는다.
- 인덱스 접근 원리
  - 배열은 메모리상에 연속된 공간에 저장되므로, 특정 인덱스 i에 접근할 때 `기준 주소(배열의 시작 주소) + (i × 데이터 타입의 크기)`를 계산하면 바로 해당 요소가 저장된 메모리 주소를 구할 수 있다.
  - 이 계산은 인덱스 값과 무관하게 항상 곱셈과 덧셈 한 번으로 끝나기 때문에, 배열의 크기가 아무리 커져도 특정 인덱스에 접근하는 속도는 항상 일정하다(O(1)).
  - 예를 들어 int 배열(4바이트)의 시작 주소가 1000이라면, 인덱스 3에 위치한 요소의 주소는 `1000 + (3 × 4) = 1012`로 즉시 계산할 수 있다.
- 삽입/삭제와의 비교
  - 배열은 인덱스를 이용한 조회에는 O(1)로 매우 빠르지만, 중간에 데이터를 삽입하거나 삭제할 때는 이후 요소들을 한 칸씩 이동시켜야 하므로 O(n)의 시간 복잡도를 갖는다.
  - 반면 LinkedList는 포인터로 노드를 연결하는 구조라 임의 인덱스 접근에는 O(n)이 걸리지만, 이미 위치를 알고 있는 노드의 삽입/삭제는 O(1)에 가능하다는 점에서 대조적이다.
<br><br><br>



## 클래스, 객체, 인스턴스 비교
- 클래스
  - 객체를 만들어내기 위한 설계도로써 객체의 상태를 나타내는 필드(field)와 객체의 행동을 나타내는 메서드(method)로 구성된다.
- 객체
  - 클래스로 구현할 모든 대상을 뜻한다.
- 인스턴스
  - 객체가 메모리에 할당되어 실제 사용될 때를 지칭한다.
- 예제코드
  ``` java
  public class Animal { // 클래스
      // ...
  }
   
  public class Main {
       public static void main(String[] args) {
           Animal cat, dog; // 객체
  
           // 인스턴스화
           cat = new Animal();
           dog = new Animal();
       }
  }
  ```
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/40)
<br><br><br>



## 동일성과 동등성
- 동일성
  - 동일성(Identity)은 두 객체의 메모리 주소가 같음을 의미한다.
- 동등성
  - 동등성(Equality)은 두 객체의 값이 같음을 의미한다.
- JAVA에서의 동일성과 동등성
  - 동일성은 '=='로, 동등성은 'equals'로 확인 가능하다.
  - 단, `equals()`를 재정의하지 않으면 `Object.equals()`의 기본 구현이 `==`와 똑같이 참조를 비교하므로, 동등성 비교가 의도대로 동작하려면 클래스가 `equals()`(그리고 `hashCode()`)를 재정의해야 한다. `String`이나 래퍼 클래스처럼 이미 재정의된 클래스는 값 비교가 된다.
  - 예제코드
    ``` java
    class Point {           // equals()를 재정의하지 않은 클래스
        int x;
        Point(int x) { this.x = x; }
    }

    Point p1 = new Point(1), p2 = new Point(1);
    System.out.println(p1 == p2);      // false (동일성: 서로 다른 인스턴스)
    System.out.println(p1.equals(p2)); // false (재정의하지 않아 ==와 동일하게 동작)

    String s1 = new String("a"), s2 = new String("a");
    System.out.println(s1 == s2);      // false
    System.out.println(s1.equals(s2)); // true  (String은 equals()가 값 비교로 재정의되어 있다)
    ```
- Ref.
[도둑탈을 쓴 애쉬](https://xxeol.tistory.com/15)
<br><br><br>



## String, StringBuffer, StringBuilder 비교
- String
  - 불변(immutable)의 속성을 갖는다. 한 번 생성된 String의 내용은 절대 변경되지 않으며, `+`나 `concat()` 같은 변경 연산은 기존 객체를 수정하는 것이 아니라 **새로운 String 객체를 만들어 반환**한다.
  - 따라서 변경 연산을 반복하면 중간 결과 객체들이 모두 쓰레기가 되어, 힙에 많은 가비지가 쌓이고 GC 부담이 늘어난다.
  - 불변성을 가지기 때문에 멀티스레드 환경에서 별도 동기화 없이도 thread-safe하다.
- StringBuffer
  - String과 다르게 가변성을 갖는다. 내부 버퍼 배열을 직접 수정하므로 변경 때마다 새 객체를 만들지 않는다. (Java 9의 Compact Strings 도입 이후 내부 버퍼는 `char[]`가 아니라 `byte[]` + 인코딩 정보(coder)로 저장된다.)
  - 주요 메서드에 `synchronized`가 걸려 있어 멀티스레드 환경에서도 안전하지만, 그만큼 락 획득 비용이 발생한다.
- StringBuilder
  - StringBuffer와 기능·구현이 거의 동일하지만 동기화를 지원하지 않는다.
  - 동기화 비용이 없어 단일 스레드 환경에서는 StringBuffer보다 빠르며, 대부분의 문자열 조립 작업은 메서드 내 지역 변수로 처리되므로 실무에서는 StringBuilder를 쓰는 경우가 압도적으로 많다.
- String을 불변으로 설계한 이유
  - String Pool 공유의 안전성 : 리터럴로 만든 같은 내용의 문자열은 String Pool에서 하나의 객체를 여러 참조가 공유한다. 만약 String이 가변이었다면 한쪽에서 값을 바꿨을 때 그 문자열을 공유하는 다른 모든 코드가 함께 영향을 받게 된다.
  - 보안 : DB 접속 정보, 파일 경로, 네트워크 주소 등이 String으로 전달되는데, 가변이라면 검증을 통과한 뒤 실제 사용되기 직전에 값이 바뀌는 공격이 가능해진다.
  - hashCode 캐싱 : 내용이 변하지 않으므로 처음 계산한 해시값을 내부에 캐싱해두고 재사용할 수 있다. String이 HashMap의 키로 자주 쓰이면서도 빠른 이유다.
  - thread-safe : 상태가 변하지 않으므로 여러 스레드가 동시에 접근해도 동기화가 필요 없다.
- 반복문 안에서의 `+` 연산이 문제인 이유
  - 컴파일러는 문자열 결합을 그대로 두지 않고 최적화한다. 컴파일 타임 상수끼리의 결합(`"a" + "b"`)은 아예 하나의 상수로 합쳐지고, 변수가 섞인 결합은 Java 8까지는 `StringBuilder` 호출로 치환되었으며 **Java 9부터는 `invokedynamic` 기반의 `StringConcatFactory`**(JEP 280)가 처리한다. 즉 요즘 JDK에서는 `+` 한 줄이 StringBuilder를 만들지 않는다.
  - 하지만 **반복문 안에서 `+=`로 누적하는 경우**에는 최적화 방식과 무관하게 **반복마다 새로운 String 객체가 만들어진다.** String이 불변이라 기존 문자열을 수정할 방법이 없기 때문이며, 문자열이 길어질수록 매번 전체 내용을 새 객체로 복사하게 되어 비용이 누적된다. 이 경우에는 StringBuilder를 루프 **밖에서** 한 번만 만들어 `append()`로 누적해야 한다.
- 선택 기준
  - 문자열이 변경되지 않거나 결합 횟수가 적다면 → String (가독성이 가장 좋고 불변의 이점을 누림)
  - 단일 스레드에서 문자열을 반복적으로 조립해야 한다면 → StringBuilder
  - 여러 스레드가 하나의 문자열 버퍼를 공유하며 변경해야 한다면 → StringBuffer (단, 실무에서는 버퍼 자체를 공유하지 않도록 설계하는 편이 일반적이라 사용 빈도가 낮다)
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/42)
<br><br><br>



## String Pool
- String Pool이란?
  - String Pool은 같은 내용의 문자열 리터럴을 하나의 객체로 공유하기 위해 JVM이 관리하는 영역이다. Java 6까지는 PermGen에 있었지만 Java 7부터 Heap으로 이동했다. 즉 String Pool도 Heap 안에 있으며, "Pool에 있다"와 "Heap에 있다"는 **Heap 내에서 Pool로 관리되는지 여부**의 차이로 이해해야 한다.
  - 문자열 객체라고 모두 String Pool에 저장되는 것은 아니다. 리터럴 문자열(= 쌍 따옴표를 이용해 선언한 문자)은 저장 대상이지만 String 클래스 생성자를 통해 만들어진 문자열은 대상이 아니다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/a77b2b23-7a2b-4b73-aaf3-b2352f955329)
    - s1과 s2는 리터럴로 생성되었기에 String Pool에 저장되어 재사용되므로 동일성을 보장한다.
    - s3은 String 클래스의 생성자를 통해 만들어진 문자이기 때문에 Heap영역에 저장되어 s1과 s2와 동일비교(==)를 하면 false를 반환한다. 이 때는 동등비교(equals)를 진행해야한다.
    - ``` java
      public static void main(String... args) {
        String s1 = "Cat";
        String s2 = "Cat";
        String s3 = new String("Cat");
        
        // 객체의 주소값을 비교
        System.out.println(s1 == s2); // true
        System.out.println(s1 == s3); // false
        
        // equals는 문자열을 비교하기 때문에 true
        System.out.println(s1.equals(s3)); // true
      }
      ```
  - 리터럴로 만든 문자열에 연산을 수행해 만들어진 결과 문자열은 Pool에 등록되지 않고 Heap에 일반 객체로 생성된다. 따라서 연산 결과끼리는 내용이 같아도 `==` 비교가 false가 되며, 연산이 반복되면 그만큼 객체가 쌓이므로 문자열 조립에는 StringBuilder(또는 StringBuffer)를 사용해야 한다.
  - 참고로 `intern()`을 호출하면 Heap에 있는 문자열을 Pool에 등록(또는 이미 있으면 그 참조를 반환)해 공유시킬 수 있다.
- Ref.
[hjtree.log](https://velog.io/@jeb1225/JAVA-String-Pool)
<br><br><br>



## 접근 제어자
- public
  - 모든 접근을 허용한다.
  - 적용대상 : 필드, 생성자, 메서드, 클래스
- protected
  - 같은 패키지 또는 다른 패키지이지만 해당 클래스를 상속받은 자식 클래스에서의 접근을 허용한다.
  - 적용대상 : 필드, 생성자, 메서드, 중첩 클래스
- default
  - 같은 패키지 내에서의 접근을 허용한다.
  - 적용대상 : 필드, 생성자, 메서드, 클래스
- private
  - 같은 클래스 내에서의 접근만 허용한다.
  - 적용대상 : 필드, 생성자, 메서드, 중첩 클래스
- 접근 범위 정리
  - 넓은 순서로 `public > protected > default(package-private) > private`이다.
  - 최상위(top-level) 클래스에는 `public`과 `default`만 붙일 수 있고, `protected`·`private`는 중첩 클래스에만 사용할 수 있다.
- protected의 자주 놓치는 제약
  - 다른 패키지의 자식 클래스에서 부모의 `protected` 멤버에 접근할 때는, **자기 자신(또는 자기 타입의 하위) 인스턴스를 통해서만** 접근할 수 있다. 부모 타입 변수를 통해 접근하려 하면 컴파일 에러가 난다.
  - 즉 "다른 패키지의 자식이면 무조건 접근 가능"이 아니라 "자기 계층의 객체를 통해서만 가능"하다는 제약이 붙는다.
- 왜 필드를 private으로 두는가
  - 외부에서 필드를 직접 바꾸지 못하게 막고 메서드를 통해서만 상태를 변경하도록 하면, 값의 유효성 검증이나 변경 규칙을 한곳에서 강제할 수 있다. 이것이 캡슐화와 정보 은닉의 실질적인 이유다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/46)
<br><br><br>



## final 제어자
- final 이란?
  - Java에서는 불변성을 확보하거나 동작을 제한할 수 있는 final 키워드를 제공한다.
  - final 키워드는 변수(variable), 메서드(method), 클래스(class)에 사용할 수 있다.
- final 변수
  - 변수에 final 키워드를 사용할 경우, 한 번 값이 할당된 뒤에는 변경하지 못하도록 제한할 수 있다.
  - 선언 시점에 값을 주지 않고 비워둘 수도 있다(blank final). 이 경우 **인스턴스 필드는 생성자나 인스턴스 초기화 블록에서**, **static 필드는 static 초기화 블록에서** 반드시 한 번 초기화해야 하며, 그렇지 않으면 컴파일 에러가 난다. 덕분에 "생성 시점에 값이 정해지고 이후 바뀌지 않는" 객체를 만들 수 있다.
  - 지역 변수에 붙이면 재할당을 막는데, 람다나 익명 클래스가 지역 변수를 캡처할 때는 그 변수가 final이거나 사실상 final(effectively final)이어야 한다는 제약과 연결된다.
- 참조형 변수에 final을 붙였을 때의 함정
  - `final`은 **참조(어떤 객체를 가리키는지)만 고정**하며, 그 객체 내부의 상태까지 불변으로 만들어주지는 않는다.
  - 예를 들어 `final List<String> list = new ArrayList<>();` 에서 `list = new ArrayList<>()`처럼 다른 객체로 바꾸는 것은 불가능하지만, `list.add("a")`로 내용을 바꾸는 것은 얼마든지 가능하다.
  - 따라서 진짜 불변 객체를 만들려면 필드를 final로 선언하는 것만으로는 부족하고, 가변 객체를 필드로 가질 경우 방어적 복사나 불변 컬렉션을 함께 사용해야 한다. (아래 `불변 객체(Immutable Object)` 항목 참고)
- final 메서드
  - 메서드에 final 키워드를 사용할 경우, 하위 클래스에서의 재정의를 제한할 수 있다. 상속 구조에서 반드시 지켜져야 하는 로직(예: 템플릿 메서드 패턴의 전체 흐름)을 고정하는 데 쓰인다.
- final 클래스
  - 클래스에 final 키워드를 사용할 경우, 상속을 제한할 수 있다. `String`, 래퍼 클래스들이 final로 선언된 대표적인 예이며, 하위 클래스가 동작을 바꿔 불변성이나 보안 전제를 깨뜨리는 것을 막는 효과가 있다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/44)
<br><br><br>



## 래퍼클래스(Wrapper Class)와 박싱(Boxing), 언박싱(Unboxing)
- 래퍼클래스란?
  - 자바의 자료형은 크게 기본 타입(Primitive type)과 참조 타입(Reference type)으로 나누어진다.
  - 기본 타입을 객체로 다루기 위해서 사용하는 클래스들을 래퍼 클래스(Wrapper class)라고 한다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/6568409b-fdd3-4ab7-9e77-1410f542f1f8)
- 박싱(Boxing) / 언박싱(UnBoxing)
  - Boxing은 기본 타입의 값을 래퍼 클래스로 변환하는 것을 의미한다.
  - Unboxing은 래퍼 클래스를 기본 타입으로 변환하는 것을 의미한다.
  - ``` java
    int n = 10;
    
    // 박싱
    Integer boxingNum = new Integer(n);
    System.out.println("boxingNum = " + boxingNum); // 10
    
    // 언박싱
    int unboxingNum = boxingNum.intValue();
    System.out.println("unboxingNum = " + unboxingNum); // 10
    ```
  - ※ `new Integer(n)`는 Java 9부터 deprecated 되었으며, 캐싱을 활용하는 `Integer.valueOf(n)` 사용이 권장된다.
- 오토 박싱(Auto Boxing) / 오토 언박싱(Auto UnBoxing)
  - JDK 1.5부터 지원하는 기능으로써, 명시적으로 표현하지 않아도 컴파일러가 자동으로 박싱과 언박싱을 처리를 해준다.
  - ``` java
    int n = 10;
    
    // 오토 박싱
    Integer autoBoxingNum = n;
    System.out.println("autoBoxingNum = " + autoBoxingNum); // 10
    
    // 오토 언박싱
    int autoUnboxingNum = autoBoxingNum;
    System.out.println("autoUnboxingNum = " + autoUnboxingNum); // 10
    ```
- Integer 캐싱과 `==` 비교의 함정
  - `Integer.valueOf()`는 **-128 ~ 127** 범위의 값에 대해 미리 만들어둔 객체를 캐싱해두고 재사용한다. 오토박싱도 내부적으로 `valueOf()`를 호출하므로 이 캐싱이 그대로 적용된다.
  - 그 결과 아래처럼 같은 비교 코드인데 값의 범위에 따라 결과가 달라지는 현상이 발생한다.
  - ``` java
    Integer a = 127, b = 127;
    System.out.println(a == b);   // true  (캐시된 같은 객체를 참조)

    Integer c = 128, d = 128;
    System.out.println(c == d);   // false (캐시 범위 밖이라 각각 새 객체 생성)

    System.out.println(c.equals(d)); // true (값 비교이므로 항상 안전)

    int e = 128;
    System.out.println(c == e);   // true  (한쪽이 기본형이면 c가 언박싱되어 값 비교가 된다)
    ```
  - 캐시 범위가 -128 ~ 127인 것은 byte가 표현할 수 있는 범위와 같으며, 실무에서 자주 쓰이는 작은 정수를 매번 새로 만들지 않기 위한 최적화다. (`-XX:AutoBoxCacheMax`로 상한을 늘릴 수 있다.)
  - 결론적으로 **래퍼 클래스끼리의 값 비교에는 반드시 `equals()`를 사용**해야 하며, `==`는 참조 비교이므로 캐시 범위에 따라 결과가 달라질 수 있다.
- 오토박싱/언박싱 사용 시 주의할 점
  - 성능 : 반복문 안에서 래퍼 타입으로 값을 누적하면(`Long sum = 0L; for(...) sum += i;`) 반복마다 박싱 객체가 새로 생성되어 심각한 성능 저하를 유발한다. 누적 변수는 기본형으로 선언해야 한다.
  - NPE : 래퍼 타입은 null을 가질 수 있는데, null인 상태에서 언박싱이 일어나면(`int x = integerValue;`) `NullPointerException`이 발생한다. DB 조회 결과나 API 응답처럼 null이 올 수 있는 값을 기본형으로 받을 때 특히 자주 겪는 문제다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/123)
<br><br><br>



## 추상클래스
- 추상클래스란?
  - 추상 메서드를 선언해 놓고 상속을 통해 자식 클래스에서 메서드를 완성하도록 유도하는 클래스이다.
  - 반드시 사용되어야 하는 메서드를 추상 클래스에 추상 메서드로 선언해 놓으면, 이 클래스를 상속받는 모든 클래스에서는 이 추상 메서드를 반드시 재정의해야 한다.
  - 추상클래스는 abstract 키워드를 붙여 선언할 수 있다.
  - ``` java
    abstract class Animal {
        abstract void cry();
    }
    ```
  - ``` java
    class Bird extends Animal {
        @Override
        void cry() { // 반드시 cry()를 구현해야한다.
            System.out.println("짹짹");
        }
    }
    
    class Cat extends Animal {
        @Override
        void cry() { // 반드시 cry()를 구현해야한다.
            System.out.println("야옹");
        }
    }
    
    class Dog extends Animal {
        @Override
        void cry() { // 반드시 cry()를 구현해야한다.
            System.out.println("멍멍");
        }
    }
    ```
- 추상클래스 특징
  - 구현해야 하는 메서드들은 상위클래스에서 선언을 해놓고, 구현의 책임을 하위클래스에 위임한다.
  - 메서드와 클래스에 abstract 예약어를 사용한다.
  - 추상메서드가 없어도 abstract 키워드를 사용하면 추상클래스가 된다. 단, 추상메서드가 하나라도 존재한다면 그 클래스는 반드시 추상 클래스가 돼야 한다.
  - 생성자를 가질 수 있고, 일반 메서드도 가질 수 있다. (단, 생성자를 갖지만 객체 생성은 불가능하다.)
- 추상클래스 장점
  - 추상클래스를 만든 후 상속을 받는다면 중복코드 제거 및 코드 재사용성 증대 효과를 얻을 수 있다.
  - 추상클래스를 사용하여 상속을 통해 자식클래스를 구현한다면, 각각의 클래스들을 그룹화하여 제어할 수 있다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/124)
<br><br><br>



## 인터페이스
- 인터페이스란?
  - 자바에서 클래스들이 구현해야 하는 동작을 지정하는 용도로 사용되는 추상 자료형이다.
  - 인터페이스는 interface 키워드를 붙여 선언할 수 있으며, 기본적으로는 상수와 추상메서드로 구성된다. 하지만 자바8부터는 default 메서드와  static 메서드를 지원한다.
  - ``` java
    interface InterfaceSample {
    
        public static final int NUM = 10; // public static final 생략 가능. 컴파일 시에 자동 생성
        public abstract void calc(); // public abstract 생략 가능. 컴파일 시에 자동 생성
   
        default void defaultMethod() { // Java8부터 사용 가능한 default 메서드
            // ...
        }
    
        static void staticMethod() { // Java8부터 사용 가능한 static 메서드
            // ...
        }
      
    }
    ```
- 인터페이스 특징
  - 인터페이스는 interface 키워드를 사용하여 정의한다.
  - 인터페이스는 상수와 추상메서드로 구성되어 있다. (자바8부터 default와  static 메서드 사용 가능)
  - 인터페이스 안의 모든 상수는 public static final 타입이다. (생략 가능)
  - 인터페이스 안의 모든 추상메서드는 public abstract 타입이다. (생략 가능)
  - 추상클래스와 마찬가지로 인스턴스를 생성할 수 없다.
  - 인터페이스는 다른 인터페이스를 extends 키워드로 상속받을 수 있으며, 다중 상속이 가능하다.
  - 클래스에서 인터페이스의 구현은 implements 키워드를 사용하여 구현할 인터페이스를 지정 후, 추상메서드를 모두 오버라이드하여 내용을 완성해야 한다.
- 인터페이스 장점
  - 개발시간을 단축시킬 수 있다.
    - 인터페이스가 작성되면, 메서드를 호출하는 쪽에서는 선언부만 알면 되기 때문에 구현부의 완성여부와 상관없이 작업을 동시에 진행할 수 있다.
  - 표준화가 가능하다.
    - 기본 틀을 기준으로 개발하기때문에 일관성있고 정형화된 프로그램 개발이 가능하다.
  - 서로 관계없는 클래스들에게 관계를 맺어줄 수 있다.
    - 서로 상속관계 있지 않으며, 같은 조상클래스를 가지고 있지 않더라도 서로 아무런 관계없는 클래스에게 하나의 인터페이스를 공통적으로 구현함으로써 관계를 맺어줄 수 있다.
  - 독립적인 프로그래밍이 가능하다.
    - 인터페이스를 이용하면 클래스의 선언과 구현을 분리시킬 수 있기 때문에 실제 구현에 독립적인 프로그램을 작성하는 것이 가능하다.
    - 클래스와 클래스간에 직접적인 관계를 인터페이스를 통해 간접적인 관계로 변경하면, 한 클래스에서 변경되어도 다른 클래스에게 영향을 미치지 않는 독립적인 프로그래밍이 가능하게 된다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/125)
<br><br><br>



## 추상클래스와 인터페이스의 차이
- 추상클래스와 인터페이스의 차이점
  - 추상클래스와 인터페이스의 관계도
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/960f18b5-d588-4ddc-ac10-c1998b383bb1)
  - 추상클래스
    - 자식클래스 is kind of 부모클래스
  - 인터페이스
    - 자식클래스 is able to 부모인터페이스
  - 차이점
    - 추상클래스는 계층 구조에서 공통된 속성들을 뽑아서 하나의 클래스로 만들고 자신의 기능들을 하위로 확장시키는 것으로 볼 수 있으며, 인터페이스는 계층 구조는 아니지만 같은 기능이 필요한 경우 사용하는 것으로 볼 수 있다.
    - 추상클래스는 코드 재사용과 일관된 구현이 목적이고, 인터페이스는 느슨한 결합이 목적이다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/126)
<br><br><br>



## Overloading vs Overriding
- 오버로딩(Overloading)
  - 매개변수의 개수나 자료형을 다르게하여 같은 이름의 메서드를 사용하는 것을 뜻한다.
  - ``` java
    int sum(int num1, int num2) {
        return num1 + num2;
    }

    // 새로 추가된 sum() 메서드 - OverLoading이 적용되었다.
    double sum(double num1, double num2) {
        return num1 + num2;
    }
    ```
  - Java 컴파일러에서 오버로딩된 함수들은 메서드 시그니처를 통해 식별한다.
    - 메서드 시그니처란 메서드명과 매개변수의 자료형을 의미한다.
    - 메서드의 반환 타입은 해당되지 않는다.
- 오버라이딩(Overriding)
  - 오버라이딩이란 부모클래스로부터 상속받은 메서드의 내용을 변경(=재정의)하여 사용하는 것을 뜻한다.
  - 오버라이딩 적용X
    - ``` java
      class ParentClass {
          void sayName(String name) {
              System.out.println("[부모클래스] name=" + name);
          }
      }
       
      class ChildClass extends ParentClass {
      }
       
      public class OverridingTest {
      
          public static void main(String[] args) {
              ChildClass child = new ChildClass();
              child.sayName("choi"); // [부모클래스] name=choi
          }
       
      }
      ```
  - 오버라이딩 적용O
    - ``` java
      class ParentClass {
          void sayName(String name) {
              System.out.println("[부모클래스] name=" + name);
          }
      }
      
      class ChildClass extends ParentClass {
          @Override
          void sayName(String name) {
              System.out.println("[자식클래스] name=" + name);
          }
      }
      
      public class OverridingTest {
      
          public static void main(String[] args) {
              ChildClass child = new ChildClass();
              child.sayName("choi"); // [자식클래스] name=choi
          }
      
      }
      ```
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/127)
<br><br><br>



## 제네릭(Generic)
- 제네릭(Generic)이란
  - 제네릭이란 클래스 내부에서 사용할 데이터 타입을 외부에서 지정하는 기법을 의미한다.
  - ``` java
    // String 타입으로 선언 및 생성
    List<String> stringList = new ArrayList<>();
    
    // Integer 타입으로 선언 및 생성
    List<Integer> integerList = new ArrayList<>();
    ```
- 제네릭(Generic)의 장점
  - 컴파일 시점에 타입 검사를 통한 예외 방지
    - 제네릭이 없다면 컬렉션에 아무 타입이나 담을 수 있어, 꺼내 쓰는 시점에야 `ClassCastException`이 런타임에 터진다. 제네릭은 이 오류를 컴파일 시점으로 앞당겨준다.
  - 불필요한 캐스팅 제거
    - 꺼낼 때마다 `(String)`처럼 형변환하지 않아도 되므로 코드가 간결해지고 실수 가능성이 줄어든다.
- 제네릭 메서드
  - 클래스 전체가 아니라 특정 메서드에만 타입 파라미터를 둘 수 있다. 반환 타입 앞에 타입 파라미터를 선언한다.
  - ``` java
    public static <T> void printAll(List<T> list) {
        for (T item : list) System.out.println(item);
    }
    ```
- 바운디드 타입 파라미터(Bounded Type Parameter)
  - `<T extends Number>`처럼 타입 파라미터가 특정 타입의 하위여야 한다는 제약을 걸 수 있다.
  - 제약을 걸면 그 상위 타입의 메서드를 호출할 수 있게 된다는 점이 중요하다. 아무 제약 없는 `<T>`는 `Object`의 메서드만 쓸 수 있지만, `<T extends Number>`는 `intValue()` 같은 메서드를 호출할 수 있다.
  - ``` java
    public static <T extends Number> double sum(List<T> list) {
        double total = 0;
        for (T n : list) total += n.doubleValue(); // 제약 덕분에 호출 가능
        return total;
    }
    ```
- 제네릭의 한계
  - 자바의 제네릭은 컴파일 시점에만 존재하고 런타임에는 타입 정보가 지워진다(타입 소거). 그래서 `new T()`로 인스턴스를 만들거나 `list instanceof List<String>`처럼 타입 인자를 런타임에 검사하는 것이 불가능하다.
  - 기본 타입(primitive)은 타입 인자로 쓸 수 없어 `List<int>`가 아니라 `List<Integer>`를 써야 하며, 이 때문에 박싱 비용이 발생한다.
  - 타입 소거와 와일드카드(`? extends`, `? super`)의 상세한 내용은 아래 `제네릭의 타입 소거(Type Erasure)와 와일드카드` 항목에서 정리한다.
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/128)
<br><br><br>



## 컬렉션 프레임워크(Collection Framework)
- 컬렉션 프레임워크(Collection Framework)란?
  - 다수의 데이터를 쉽고 효과적으로 처리할 수 있는 표준화된 방법을 제공하는 클래스의 집합을 의미한다.
  - 컬렉션 프레임워크의 주요 인터페이스에는 List, Set, Map이 있으며 각각의 인터페이스들은 구현체를 가지고 있다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/c00b20fb-2031-4b27-ae67-1c0efa18e549)
- 컬렉션 프레임워크의 종류
  - List
    - 순서가 있는 데이터 집합이다.
    - 데이터의 중복을 허용한다.
    - 종류
      - ArrayList
        - 내부적으로 Object[] 배열을 사용하는 구조(포인터로 연결된 구조가 아님)이기 때문에 인덱스로 접근하므로 조회할 때는 유리하지만, 데이터의 삽입이나 삭제가 발생할 경우 이후 요소들의 인덱스를 조정(이동)하는 추가 작업이 필요하다.
        - 메모리 고속 복사 연산을 사용한다.
          - 중간 위치에 데이터를 추가할 경우, 추가할 위치 이후의 데이터를 모두 한 칸씩 뒤로 이동시키는 작업을 해야한다.
          - 이 때, 배열의 요소 이동은 시스템 레벨에서 최적화된 메모리 고속 복사 연산을 사용하여 비교적 빠르게 수행된다.
            - System.arraycopy() 사용
      - LinkedList
        - 순차 접근만 가능하여 조회할 때는 불리하지만, 양방향 포인터 구조이기 때문에 데이터의 삽입, 삭제 시에는 유리하다.            
        - 마지막 노드에 대한 참조
          - LinkedList는 first/last 노드에 대한 참조를 유지하는 이중 연결 리스트(doubly linked list)이므로, 순차 접근이 필요한 중간 삽입과 달리 리스트의 맨 끝에 데이터를 추가(addLast)하는 연산은 설계상 처음부터 O(1)의 성능을 제공한다.
        - 마지막 노드를 가지고 있으며 양방향 포인터 구조의 특징 덕분에 사이즈의 절반 크기 이상의 인덱스를 조회할 경우, 뒤에서부터 조회하여 성능을 최적화 할 수 있다.
      - Vector
        - ArrayList와 구현 원리와 기능적인 측면에서 동일하며, 동기화를 지원한다.
    - 시간복잡도
      - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/c3c4f910-beb9-4a2b-988b-30b5ad30d966)
    - 시간 복잡도와 실제 성능
      - 이론적으로 LinkedList의 중간 삽입 연산은 ArrayList보다 빠르다.
      - 그러나 실제 성능은 요소의 순차적 접근 속도, 메모리 할당 및 해제 비용, CPU 캐시 활용도 등 다양한 요소에 의해 결정된다.
        - ArrayList의 경우 요소들이 메모리상에 연속적으로 위치하여 CPU 캐시 효율이 좋고 메모리 접근 속도가 빨라 LinkedList보다 빠를 수 있다.
      - 배열 첫 번째에서 삽입/삭제가 발생하는 경우를 제외하고는 실제 성능은 ArrayList가 더 나은 성능을 보여주는 경우가 많다.
  - Set
    - 순서가 없는 데이터 집합이다.
    - 데이터의 중복을 허용하지 않는다.
    - 종류
      - HashSet
        - 가장 빠르게 접근할 수 있으나 순서를 보장하지 않는다.
      - TreeSet
        - 입력한 순서대로 값을 저장하지 않지만, 기본적으로 오름차순으로 정렬한다.
      - LinkedHashSet
        - 입력한 순서대로 값을 저장한다.
    - 시간복잡도
      - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/c2ffd676-f00c-4f06-a20c-ccaea5886118)
  - Map
    - 키와 값의 한 쌍으로 이루어진 데이터 집합으로 순서가 없다.
    - 키의 중복은 허용하지 않고, 값의 중복은 허용한다.
    - 종류
      - TreeMap
        - 데이터를 이진 검색 트리(Red-Black Tree)의 형태로 저장하며, 삽입/삭제/검색이 O(log n)의 시간복잡도를 갖는다. 배열 기반 구조보다는 삽입/삭제가 빠르지만, 평균 O(1)인 HashMap보다는 느리다.
      - HashMap
        - 가장 많이 사용되는 클래스 중 하나이며, 해시 알고리즘을 사용하여 검색 속도가 매우 빠르다.
      - Hashtable
        - HashMap과 다르게 동기화를 보장한다.
    - 시간복잡도
      - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/c78422a1-bb45-4909-abf8-d908ff6b0b12)
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/129),
[Medium](https://yogeshkkhichi.medium.com/time-and-space-complexity-of-collections-5a00c7b1d32b)
<br><br><br>



## Fail-Fast와 Fail-Safe 이터레이터
- 문제 상황
  - `ArrayList`를 for-each(또는 Iterator)로 순회하는 도중에 그 컬렉션 자체에 `remove()`나 `add()`를 호출하면, 런타임에 `ConcurrentModificationException`이 발생한다. 이는 컬렉션을 순회 중일 때 흔히 마주치는 대표적인 런타임 예외이다.
- Fail-Fast(빠른 실패) 이터레이터
  - `ArrayList`, `HashMap` 등 대부분의 일반 컬렉션이 채택하는 방식으로, 컬렉션 내부에 구조적 변경(추가/삭제) 횟수를 기록하는 `modCount`라는 값을 두고, 이터레이터 생성 시점의 `modCount`를 기억해둔다.
  - 순회 중 `next()`를 호출할 때마다 현재 `modCount`가 이터레이터가 기억해둔 값과 일치하는지 검사하고, 그 사이에 컬렉션이 변경(`modCount` 증가)되었다면 문제가 더 깊어지기 전에 즉시(Fail-Fast) `ConcurrentModificationException`을 던져 알려준다.
  - 다만 이 검사는 안전성을 100% 보장하기 위한 것이 아니라 버그를 조기에 발견하도록 돕는 장치(Best-Effort)일 뿐이며, 멀티스레드 환경에서는 타이밍에 따라 예외가 발생하지 않고 넘어갈 수도 있어 동시성 제어 수단으로 사용해서는 안 된다.
  - 컬렉션을 순회하며 원소를 제거해야 한다면, 일반 `for`문으로 인덱스를 직접 다루거나(ArrayList), `Iterator`가 제공하는 `remove()` 메서드를 사용해야 한다. `Iterator.remove()`는 호출 시 내부적으로 이터레이터가 기억한 기대값(`expectedModCount`)도 함께 갱신해주기 때문에 예외 없이 안전하게 제거할 수 있다.
- Fail-Safe(안전한 실패) 이터레이터
  - `CopyOnWriteArrayList`, `ConcurrentHashMap` 등 `java.util.concurrent` 패키지의 동시성 컬렉션(앞서 정리한 `java.util.concurrent와 원자적 연산` 참고)이 채택하는 방식이다.
  - 이터레이터를 생성하는 시점에 원본 컬렉션을 복사(Snapshot)하거나, 애초에 구조가 변경되어도 기존 노드를 그대로 두고 새 노드로 교체하는 방식으로 동작해, 순회 도중 원본 컬렉션이 변경되어도 `ConcurrentModificationException`이 발생하지 않는다.
  - 예외는 발생하지 않지만, 순회 중인 이터레이터는 생성 시점의 스냅샷(또는 그 이전 상태)을 보고 있는 것이므로 순회 도중에 일어난 변경 사항이 그 순회 결과에는 반영되지 않을 수 있다는 한계가 있다.
- Ref.
<br><br><br>



## 람다식(Lambda Expression)
- 람다식(Lambda Expressions) 이란?
  - 람다식이란 프로그래밍 언어에서 사용되는 개념으로 익명 함수를 지칭하는 용어이다.
  - 메서드를 람다식으로 표현하면 메서드의 이름 없이 사용할 수 있게 되는데, 이 때문에 익명 함수라고도 불린다.
  - 람다식은 자바 8부터 사용 가능하며, 이로 인하여 자바에서도 함수형 프로그래밍이 가능하게 되었다.
- 장/단점
  - 장점
    - 코드를 간결하게 만들 수 있다.
    - 식에 개발자의 의도가 명확히 드러나기 때문에 가독성이 높아진다.
    - 메서드를 만드는 과정없이 한 번에 처리할 수 있기 때문에 생산성이 높아진다.
    - 병렬프로그래밍이 용이하다.
  - 단점
    - 람다식은 이름이 없어 선언한 자리에서만 쓰이므로, 그대로 두면 재사용할 수 없다. (변수에 담거나 메서드로 추출해 메서드 참조로 넘기면 재사용은 가능하다.)
    - 위와 같은 이유로 람다를 무분별하게 인라인으로만 쓰면, 비슷한 로직이 여러 곳에 중복되기 쉽다.
    - 스택 트레이스에 의미 있는 메서드 이름 대신 `lambda$...` 형태로 찍혀 디버깅이 상대적으로 어렵다.
    - 람다 본문이 길어지면 오히려 가독성이 떨어지므로, 길어질 경우 메서드로 추출해 메서드 참조로 전달하는 것이 좋다.
- 예제코드
  - ``` java
    interface SquareIF {
        int square(int num);
    }
    
    public class LambdaSample {
    
        public static void main(String[] args) {
    
            /*
             *  추상 메서드를 하나만 갖는 인터페이스를 자바 8부터는 함수형 인터페이스라고 하며,
             *  이런 함수형 인터페이스만을 람다식으로 표현 가능하다.
             */
            SquareIF sif1 = (int a) -> {
                return a * a;
            };
            System.out.println(sif1.square(1)); // 1
    
    
            /*
             *  1. 매개변수의 타입을 추론할 수 있는 경우에는 타입을 생략할 수 있다.
             *     - Square(int num)를 통해 a가 int일 수 밖에 없으므로 int를 생략할 수 있다.
             *     - (int a)가 (a)로 변경되었다.
             */
            SquareIF sif2 = (a) -> {
               return a * a;
            };
            System.out.println(sif2.square(2)); // 4
    
    
            /*
             *  2. 매개변수가 하나인 경우는 소괄호를 생략할 수 있다.
             *     - 1번 규칙에 의해 (a)로 변경되었으며, 매개변수가 1개이기 때문에 소괄호도 생략 가능하여 a가 되었다.
             */
            SquareIF sif3 = a -> {
                return a * a;
            };
            System.out.println(sif3.square(3)); // 9
    
    
            /*
             *  3. 함수의 몸체가 하나의 명령문만 있을 경우, 중괄호도 생략가능하다. 단, return구문은 생략해야한다.
             */
            SquareIF sif4 = a -> a * a;
            System.out.println(sif4.square(4)); // 16
    
        }
    }
    ``` 
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/130)
<br><br><br>



## 함수형 인터페이스
- 함수형 인터페이스란?
  - 함수형 인터페이스(functional interface)는 추상메서드가 1개만 정의된 인터페이스를 통칭하여 일컫는다.
  - 함수형 인터페이스의 목적은 자바에서 람다 표현식을 이용해 함수형 프로그래밍을 구현하기 위함이다.
  - 함수형 인터페이스를 표현하기 위하여 @FunctionalInterface 어노테이션을 사용할 수 있다. 해당 어노테이션을 붙여주면 두 개 이상의 메서드 선언 시 컴파일 오류를 발생시켜 개발자의 실수를 줄일 수 있다.
  - 자주 사용할 것 같은 람다 함수 형태를 함수형 인터페이스 표준 API로 미리 만들어 제공해준다.
- 종류
  - Consumer
    - 한 개의 입력을 받아서 결과를 반환하지 않는 함수를 정의한다.
    - void accept(T t) 메서드를 가지며, 이 메서드는 매개변수 T를 받아서 아무런 결과도 반환하지 않는다.
    - 주로 입력값을 이용한 연산이나 출력 등의 동작에 사용된다.
  - Supplier
    - 입력 없이 결과를 반환하는 함수를 정의한다.
    - T get() 메서드를 가지며, 이 메서드는 아무런 매개변수를 받지 않고 결과 T를 반환한다.
    - 파라미터 없이 특정 결과를 생성하는데 사용된다.
  - Function
    - 한 개의 입력을 받아서 결과를 매핑하여 반환하는 함수를 정의한다.
    - R apply(T t) 메서드를 가지며, 이 메서드는 매개변수 T를 받아서 R타입의 결과를 반환한다.
    - 주로 T 타입의 객체를 받아 다른 형태 R로 변환하는데 사용된다.
  - Predicate
    - 한 개의 입력을 받아서 boolean 결과를 반환하는 함수를 정의한다.
    - boolean test(T t) 메서드를 가지며, 이 메서드는 매개변수 T를 받아서 boolean 결과를 반환한다.
    - 주로 객체를 조건에 따른 필터링이 필요할 때 사용한다.
- Ref.
[< Hyun / Log >](https://hstory0208.tistory.com/entry/Java-%ED%95%A8%EC%88%98%ED%98%95-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EB%9E%80-%ED%99%9C%EC%9A%A9-%EB%B0%A9%EB%B2%95%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90)
<br><br><br>



## 스트림 API(Stream API)
- 스트림 API(Stream API) 란?
  - Java 8에서 추가된 기능으로써 배열 또는 컬렉션 등을 함수형 프로그래밍 기법으로 처리할 수 있도록 도와주는 API이다.
- 스트림 API(Stream API)의 특징
  - 원본 데이터를 변경하지 않는다.
  - 컬렉션과 달리 재사용이 불가하여 단 1번만 사용할 수 있다.
  - 내부 반복을 통해 작업을 처리한다.
  - parallelStream() 메서드를 통한 병렬처리를 지원한다.
- 스트림 API(Stream API)의 연산
  - 생성
  - 중간 연산(Intermediate Operation)
    - filter()
      - 스트림 요소마다 조건문을 만족하는 요소로 구성된 스트림을 반환
    - distinct()
      - 스트림 요소들의 중복을 제거한 스트림을 반환
    - map()
      - 스트림의 각 요소마다 수행할 연산을 구현할 때 사용
    - flatMap()
      - 각 요소를 여러 요소(스트림)로 펼친 뒤 하나로 이어붙여, 중첩 구조를 평탄화한 스트림을 생성 (예: `[[1,2],[3,4]]` → `[1,2,3,4]`). 요소를 1:1로 변환하는 map과 달리 1:N으로 펼친다는 점이 핵심이다.
    - limit()
      - 인덱스가 아니라 **개수** 기준으로, 앞에서부터 인자로 전달된 개수만큼의 요소만 남긴 스트림을 생성 (예: `limit(3)`은 앞 3개)
    - skip()
      - 인덱스가 아니라 **개수** 기준으로, 앞에서부터 인자로 전달된 개수만큼의 요소를 건너뛴 나머지로 스트림을 생성 (예: `skip(2)`는 앞 2개를 버린다)
    - sorted()
      - 스트림 요소를 정렬하는 method로 기본적으로 오름차순으로 정렬
    - peek()
      - 결과 스트림의 요소를 사용해 추가로 동작을 수행 
  - 최종 연산(Terminal Operation)
    - forEach()
      - 스트림의 요소들을 순환하면서 반복해서 처리해야 하는 경우 사용
    - reduce()
      - map과 비슷하게 동작하지만 개별연산이 아니라 누적연산이 이루어진다는 차이 존재
    - findFirst()
      - 스트림에서 지정한 첫 번째 요소를 찾는 메서드
    - findAny()
      - 스트림에서 조건을 만족하는 임의의 요소 하나를 반환하는 메서드로, 반드시 첫 번째 요소라는 보장은 없다.
      - 병렬 스트림(parallelStream())에서는 순서 보장을 포기하는 대신 성능 이득을 얻을 수 있어, 순서가 중요하지 않다면 findFirst()보다 유리하다.
    - anyMatch()
      - 스트림의 요소 중 특정 조건을 만족하는 요소가 하나라도 있는지 검사
    - allMatch()
      - 스트림의 요소 중 특정 조건을 모두 만족하는지 검사
    - noneMatch()
      - 스트림의 요소 중 특정 조건을 만족하는 요소가 하나도 없는지 검사
    - count()
      - 스트림의 원소들로부터 전체 개수 구하기 위한 메서드
    - min() / max()
      - 스트림의 원소들로부터 최솟값 / 최댓값을 구하기 위한 메서드
    - sum() / average()
      - 스트림 원소들의 합계 / 평균을 구하는 메서드로, `Stream<T>`가 아닌 IntStream, LongStream, DoubleStream과 같은 기본형 특화 스트림에만 존재한다. (예: `Stream<Integer>`.sum()은 컴파일 에러이며, mapToInt() 등으로 변환 후 사용해야 한다.)
    - collect()
      - 스트림의 결과를 모으기 위한 메서드
  - 샘플코드 : [StreamSample](https://github.com/1992choi/java/blob/master/src/basic/stream/StreamSample.java), [중간 연산](https://github.com/1992choi/java/blob/master/src/basic/stream/IntermediateOperation.java), [최종 연산](https://github.com/1992choi/java/blob/master/src/basic/stream/TerminalOperation.java), [collect](https://github.com/1992choi/java/blob/master/src/basic/stream/CollectEx.java)
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/135)
<br><br><br>



## try / catch / finally
- try-catch-finally 기본 구조
  - try 블록에는 예외가 발생할 가능성이 있는 코드를 작성하고, catch 블록에는 특정 예외 타입이 발생했을 때 처리할 로직을 작성하며, finally 블록에는 예외 발생 여부와 상관없이 항상 실행되어야 하는 정리(cleanup) 코드를 작성한다.
  - 하나의 try 블록에 여러 개의 catch 블록을 연결하는 멀티 catch가 가능하며, 이 경우 위에서부터 순서대로 예외 타입을 검사하기 때문에 더 구체적인 예외를 먼저, 더 포괄적인 예외(Exception 등)를 나중에 작성해야 한다.
  - Java 7부터는 `catch (IOException | SQLException e)`처럼 하나의 catch 블록에서 여러 예외 타입을 `|`로 묶어 함께 처리할 수도 있다.
- finally 블록의 특징
  - finally는 try 블록이 정상적으로 종료되든, catch 블록에서 예외를 처리했든, 심지어 catch에서 잡지 못한(선언되지 않은) 예외가 발생하여 메서드 밖으로 예외가 전파되는 상황이든 관계없이 항상 실행된다.
  - 단, `System.exit()`으로 JVM이 강제 종료되거나, try/catch 블록을 실행하던 스레드 자체가 강제로 종료되는 경우에는 finally도 실행되지 않을 수 있다.
  - try나 catch 블록에서 return을 사용해도, return으로 값을 반환하기 직전에 finally 블록이 먼저 실행된다. (단, finally 블록 안에서도 return을 사용하면 try/catch의 반환값을 덮어써버리므로, finally에서의 return은 지양해야 한다.)
- Try-with-resources란?
  - Java 7부터 제공되는 문법으로, `AutoCloseable` 인터페이스를 구현한 자원(파일, 소켓, DB 커넥션 등)을 try 괄호 안에서 선언하면 try 블록이 종료될 때(정상 종료든 예외 발생이든) 해당 자원의 `close()` 메서드를 컴파일러가 자동으로 호출해준다.
  - ``` java
    // 기존 방식 - finally에서 직접 close()를 호출해야 한다.
    FileInputStream fis = null;
    try {
        fis = new FileInputStream("file.txt");
        // ...
    } catch (IOException e) {
        // ...
    } finally {
        if (fis != null) {
            try {
                fis.close();
            } catch (IOException e) {
                // ignore
            }
        }
    }

    // Try-with-resources 방식
    try (FileInputStream fis = new FileInputStream("file.txt")) {
        // ...
    } catch (IOException e) {
        // ...
    }
    ```
  - 여러 개의 자원을 선언한 경우, 자원이 닫히는 순서는 선언한 순서의 역순이다. (마지막에 선언한 자원부터 먼저 close된다.)
- Try-with-resources를 통한 자원 해제의 장점
  - 리소스 누수 방지
    - 실수로 finally에 close() 작성을 누락하는 실수를 막아준다.
  - 가독성 향상
    - close()를 직접 호출하는 코드가 없어 코드가 더 간결하고 읽기 쉬워진다.
  - 스코프 범위 한정
    - 리소스로 사용되는 변수의 스코프가 try 블록으로만 한정되어 코드 유지보수가 더 쉬워진다.
  - 조금 더 빠른 자원해제
    - 기존 방식 : catch 이후 자원 반납
    - Try-with-resources : try 블럭이 끝남과 동시에 반납 후 catch 구문 실행
<br><br><br>



## Checked Exception과 Unchecked Exception
- Checked Exception과 Unchecked Exception
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/569aa4c7-5107-4345-86b5-3902fce637c9)
  - Checked Exception
    - 확인시점 : Compile 시점
    - 처리여부 : 반드시 예외 처리 필요
    - 롤백여부 : 예외 발생 시, Rollback 수행 안함
  - Unchecked Exception
    - 확인시점 : Runtime 시점
    - 처리여부 : 명시적으로 하지 않아도 무관
    - 롤백여부 : 예외 발생 시, Rollback 수행
  - ※ 위 롤백여부는 Java 언어 자체의 특성이 아니라, Spring @Transactional의 기본 정책(Unchecked/Error는 롤백, Checked는 커밋)이다. Java 언어 차원에서는 Checked/Unchecked 예외가 롤백 여부를 결정하지 않는다.
- Checked Exception 문제점
  - Checked Exception은 반드시 예외를 처리한다는 특성 때문에 Exception을 던지게(throw)되면, 계층 간 종속이 발생할 수 있다.
  - 만약 아래의 그림과 같이 사용중인 JDBC를 JPA로 변경한다고 가정했을 때, 종속된 모든 계층을 수정해야 하는 상황이 발생한다.
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/afeccd8d-ee1d-4c9b-8d00-ca099595cb17)
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/59b48da0-1c3f-4107-bf91-d39df636f39f)
  - 해결방안
    - Checked Exception을 Unchecked Exception으로 전환한다.
    - ``` java
      static class Repository {
          public void call() {
              try {
                  runSQL();
              } catch (SQLException e) {
                  /*
                      Checked Exception인 SQLException 대신에 
                      Unchecked Exception인 RuntimeSQLException 던진다.
                   */    
                  throw new RuntimeSQLException(e);
              }
          }
      
          private void runSQL() throws SQLException {
              // SQL 수행 중 오류가 발생했다고 가정.
              throw new SQLException("ex");
          }
      
      }
      
      // RuntimeSQLException은 RuntimeException을 상속받았으므로 Unchecked Exception이 된다.
      static class RuntimeSQLException extends RuntimeException {
          public RuntimeSQLException(Throwable cause) {
              super(cause);
          }
      }
      ```
- Ref.
[Caffeine Overflow](https://caffeineoverflow.tistory.com/138)
<br><br><br>



## 자바 스레드와 OS 스레드의 관계
- 자바의 Thread(플랫폼 스레드)와 OS 스레드의 매핑
  - 자바의 `Thread` 클래스로 만드는 스레드(흔히 "플랫폼 스레드"라 부른다)는 OS가 제공하는 커널 레벨 스레드와 1:1로 매핑된다. 즉 자바 스레드 1개가 곧 OS 스레드 1개이며, 둘은 생성부터 종료까지 같은 스레드를 가리킨다.
  - `thread.start()`를 호출하면 JVM이 내부적으로 OS에 스레드 생성을 요청하는 시스템 콜(리눅스 기준 `pthread_create` 등)을 수행하고, 커널이 실제 스레드(커널 자료구조 + 스택 메모리)를 만들어준다. 이후 이 스레드를 언제, 어떤 CPU 코어에서 실행할지는 전적으로 OS 스케줄러가 결정하며 JVM은 개입하지 않는다.
  - 멀티코어 환경에서 자바 스레드가 실제로 "병렬로" 실행되는 이유도 여기에 있다. 각 자바 스레드가 그대로 OS 스레드이기 때문에, OS 스케줄러가 서로 다른 코어에 각 스레드를 배치하면 진짜로 동시에 실행된다.
  - 프로세스/스레드 자체의 OS 레벨 구조(메모리 영역, Context Switching 비용 등)는 `05-os.md`의 "프로세스 vs 스레드" 항목에서 이미 깊게 정리했으므로, 여기서는 자바 입장에서 알아둬야 할 내용만 다룬다.
- 스레드 생성이 "비싼" 이유 (구체적으로)
  - 시스템 콜 비용 : `new Thread().start()`마다 커널 모드로 전환되는 시스템 콜이 발생하고, 커널은 해당 스레드를 관리하기 위한 제어 구조를 새로 만들어 등록해야 한다.
  - 스택 메모리 할당 : OS는 스레드마다 독립된 스택을 할당하는데, 기본 크기가 보통 512KB~1MB 수준이다(`-Xss` 옵션으로 조절 가능). 스레드를 수천 개 만들면 이 스택 메모리만으로도 수 GB를 소비할 수 있다.
  - 이 두 비용 때문에 요청마다 `new Thread()`를 생성하는 방식은 스레드 수가 늘어날수록 메모리 고갈과 생성 지연으로 이어지기 쉽다. 극단적으로 스레드를 계속 생성하면 `OutOfMemoryError: unable to create new native thread`가 발생할 수 있는데, 이는 Heap 부족이 아니라 OS가 더 이상 새 네이티브 스레드(+ 스택)를 위한 자원을 내줄 수 없는 상황임을 의미한다.
- Java의 `Thread.State` vs OS의 스레드 상태
  - 자바는 `Thread.State`로 NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED 6가지 상태를 노출하지만, 이는 OS 스케줄러가 실제로 관리하는 상태(New/Ready/Running/Waiting/Terminated)와 1:1로 대응하지 않는다.
  - 특히 자바의 `RUNNABLE`은 "OS 입장에서 Ready(실행 대기 중)"와 "Running(실제로 CPU에서 실행 중)"을 구분하지 않고 하나로 합쳐서 보여준다. 즉 어떤 스레드가 RUNNABLE이라고 해서 지금 이 순간 CPU에서 실제로 돌고 있다는 뜻은 아니며, "스케줄러가 CPU를 주면 바로 실행될 수 있는 상태"라는 뜻일 뿐이다. 실제로 어느 코어에서 실행 중인지는 JVM이 알지도, 관여하지도 않는다.
  - BLOCKED는 `synchronized` 락을 기다리는 상태, WAITING/TIMED_WAITING은 `Object.wait()`, `Thread.join()`, `LockSupport.park()` 등으로 스레드 스스로 대기하는 상태인데, 둘 다 OS 레벨에서는 결국 커널의 Waiting(Blocked) 상태로 내려간다. 자바의 세분화된 상태는 "왜 대기하는지(락 때문인지, 스스로 기다리는 것인지)"를 애플리케이션 관점에서 더 구체적으로 보여주기 위한 것이다.
- 데몬 스레드(Daemon Thread)와 JVM 종료
  - JVM 프로세스는 실행 중인 모든 "유저 스레드(non-daemon)"가 종료되어야 비로소 프로세스 자체가 종료된다. 메인 스레드가 끝나도 다른 유저 스레드가 살아있으면 JVM은 종료되지 않는다.
  - `thread.setDaemon(true)`로 지정한 데몬 스레드는 이 종료 조건에서 제외된다. 유저 스레드가 모두 끝나면, 데몬 스레드가 작업 중이더라도 JVM은 그 스레드를 강제로 끝내고 즉시 종료해버린다. (GC 스레드가 대표적인 데몬 스레드다.)
  - 반드시 끝까지 완료되어야 하는 작업(파일 쓰기, DB 커밋 등)을 데몬 스레드에서 수행하면, JVM 종료 시점에 작업이 끝나기 전에 강제로 중단될 수 있어 위험하다.
- 스레드 우선순위(Priority)의 한계
  - `Thread.setPriority()`로 1~10 사이의 우선순위를 줄 수 있지만, 이는 OS 스케줄러에게 전달하는 "힌트"일 뿐 실제 스케줄링을 강제하지 않는다. OS마다 우선순위를 해석하고 반영하는 방식이 달라, 특정 플랫폼에서는 거의 무시되기도 한다. 따라서 우선순위로 실행 순서를 보장하려는 설계는 지양해야 한다.
- 결국 플랫폼 스레드의 한계와 다음 단계
  - 플랫폼 스레드는 "생성 비용이 크고, OS 스레드 자원(메모리, 스케줄링 슬롯)을 그대로 소비한다"는 근본적인 한계가 있어 요청이 많아질수록 무한정 늘릴 수 없다. 그래서 실무에서는 스레드를 미리 만들어두고 재사용하는 스레드 풀(`ExecutorService`, 아래 항목 참고)을 사용한다.
  - Java 21부터는 이 한계 자체를 다른 방식으로 우회하는 가상 스레드(Virtual Thread)가 등장했다. 다수의 가상 스레드를 소수의 OS 스레드 위에 JVM이 자체적으로 올려(마운트) 스케줄링함으로써, OS 스레드를 거의 만들지 않고도 수백만 개의 동시 작업을 처리할 수 있게 해준다. 자세한 내용은 아래 "가상 스레드(Virtual Thread)" 항목에서 정리한다.
- Ref.
<br><br><br>



## 스레드
- 스레드란?
  - 프로세스 내에서 동시에 실행되는 독립적인 실행 단위를 뜻한다. 하나의 프로세스는 최소 1개(메인 스레드)의 스레드를 가지며, 필요에 따라 여러 개의 스레드를 추가로 생성해 작업을 병렬로 처리할 수 있다.
- 스레드의 장점
  - 프로세스 내의 Stack 영역을 제외한 Code/Data/Heap 메모리를 공유하기 때문에 통신 부담이 적어, 여러 프로세스로 작업을 나누는 것보다 자원 효율이 높고 Context Switching 비용도 더 적다.
  - 이로 인해 시스템 처리량이 증가하고 프로그램의 응답 시간이 단축되는 효과를 얻을 수 있다.
- start()와 run()의 차이
  - `thread.start()`를 호출하면 JVM이 OS에 새로운 스레드 생성을 요청하고, 그 새로 생성된 스레드가 `run()` 메서드를 실행한다. 즉 `start()`는 "새 스레드를 만들어서 실행해라"는 의미이다.
  - `thread.run()`을 직접 호출하면 새로운 스레드가 생성되지 않고, `run()`이 단순한 메서드 호출로 취급되어 지금 이 코드를 실행하고 있는 스레드(보통 메인 스레드) 안에서 그대로 순차 실행된다. 의도한 멀티스레드 동작과 전혀 다르게, 동기적으로 실행되어버리는 흔한 실수 포인트다.
- 스레드를 만드는 3가지 방법과 비교
  - ① `Thread` 클래스를 상속해서 `run()`을 오버라이딩하는 방법
    - 구현은 간단하지만, 자바는 단일 상속만 지원하기 때문에 이미 다른 클래스를 상속해야 하는 경우에는 사용할 수 없다. 또한 "실행 수단(스레드)"과 "실행할 작업(비즈니스 로직)"이 하나의 클래스에 강하게 결합된다.
  - ② `Runnable` 인터페이스를 구현해서 `Thread`에 넘기는 방법
    - 인터페이스를 구현하는 방식이라 다른 클래스를 상속하고 있어도 자유롭게 사용할 수 있고, "무엇을 실행할지(Runnable)"와 "어떻게 실행할지(Thread, 또는 스레드 풀)"가 분리되어 같은 작업(Runnable)을 여러 스레드로 실행하거나 `ExecutorService`(아래 항목 참고)에 그대로 제출할 수 있다. 이런 이유로 Thread 상속보다 Runnable 구현이 더 권장된다.
    - 단점은 `run()`의 반환형이 `void`라 작업의 결과값을 직접 반환할 수 없고, 체크 예외(Checked Exception)도 던질 수 없어 내부에서 직접 처리해야 한다.
  - ③ `Callable<V>` 인터페이스를 구현해서 `ExecutorService`에 제출하는 방법
    - `Runnable`과 달리 `call()` 메서드가 결과값(V)을 반환할 수 있고, 체크 예외도 그대로 던질 수 있다. `ExecutorService.submit()`에 제출하면 `Future<V>`를 반환받아, 작업이 끝난 뒤 `future.get()`으로 결과를 꺼내올 수 있다. (`future.get()`은 결과가 준비될 때까지 호출한 스레드를 블로킹한다.)
    - 비동기로 처리한 작업의 결과값이 필요한 경우(예: 여러 외부 API를 동시에 호출해 결과를 모두 모아야 하는 경우)에 적합하다.
- 자주 쓰는 Thread 메서드
  - `join()` : 호출한 스레드가, 대상 스레드의 작업이 끝날 때까지 대기하도록 만든다. (예: `t1.join()`을 메인 스레드에서 호출하면, t1이 끝나기 전까지 메인 스레드는 다음 코드로 넘어가지 않는다.)
  - `interrupt()` : 대상 스레드에게 "작업을 중단해달라"는 인터럽트 신호를 보낸다. `sleep()`, `wait()`, `join()` 등으로 대기 중인 스레드는 즉시 `InterruptedException`을 던지며 깨어나지만, 한창 실행 중인 스레드는 자동으로 멈추지 않으므로 스레드 내부에서 주기적으로 `Thread.interrupted()`(또는 `isInterrupted()`)를 확인해 스스로 종료 로직을 수행해야 한다.
  - `sleep(ms)` : 현재 스레드를 지정한 시간 동안 일시 정지시킨다. 락을 보유하고 있어도 해제하지 않는다는 점이 `wait()`(락을 해제하고 대기)과의 중요한 차이다.
- 예제코드
  - ``` java
    // ① Thread 상속
    static class MyThread extends Thread {
        public void run() {
            System.out.println("Thread 상속으로 실행");
        }
    }

    // ② Runnable 구현
    static class MyRunnable implements Runnable {
        public void run() {
            System.out.println("Runnable 구현으로 실행");
        }
    }

    // ③ Callable 구현 (결과값 반환)
    static class MyCallable implements Callable<Integer> {
        public Integer call() {
            return 42;
        }
    }

    public static void main(String[] args) throws Exception {
        new MyThread().start();
        new Thread(new MyRunnable()).start();

        ExecutorService executor = Executors.newSingleThreadExecutor();
        Future<Integer> future = executor.submit(new MyCallable());
        System.out.println("결과: " + future.get()); // 결과: 42
        executor.shutdown();
    }
    ```
- Ref.
[wnajsldkf.log](https://velog.io/@wnajsldkf/Java%EC%9D%98-Thread%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90)
<br><br><br>



## 스레드 가시성
- 가시성(Visibility)이란?
  - 스레드 환경에서 각각의 스레드가 공유자원에 대해서 모두 같은 상태를 바라보고 있는 것을 의미한다.
- 가시성 문제
  - 공유하는 변수에 연산이 일어날 때 CPU를 점유하고 동작하는데, 이 때 main memory에만 존재하는 것이 아니라 CPU cache에도 공유하는 자원에 대한 데이터가 들어있다.
    - ![image](https://github.com/user-attachments/assets/7be992e1-badf-48d4-bda9-ce10412f109f)
      - CPU cache와 Main Memory에 저장된 값이 다를 때, 일어날 수 있는 이슈.
  - 이 때 CPU cache를 읽어오는데, 언제 main memory에 옮겨갈 지 모르기 때문에 여러 thread가 동시에 읽음 연산과 쓰기 연산을 한다면 main memory에서 cache로 데이터를 옮기는 과정에서 다른 thread가 연산을 진행하여 결국 데이터 불일치 문제가 생기는 것이다.
  - 이런 불일치 문제를 Thread 가시성 이슈라고 하며 자바에서는 volatile 키워드를 통해 해결할 수 있다.
    - volatile 키워드는 가시성 이슈를 해결할 수 있지만, 동시성 이슈를 해결할 수는 없다.
- Ref.
[Nick_Choi](https://whitehartlane.tistory.com/33)
<br><br><br>



## 멀티스레드와 Thread Safety
- 멀티스레드란?
  - 멀티스레드는 하나의 프로세스 내부에서 여러 개의 스레드가 동시에 실행되는 것이다.
  - 멀티스레드를 사용하면 시스템의 처리량이 향상되고 자원 소모가 줄어들어 자연스럽게 프로그램의 응답 시간이 단축된다는 장점을 가지고 있다.
- Thread Safety란?
  - 다수의 스레드가 공유 자원에 접근해도 프로그램이 문제 없이 동작하는 것을 의미한다.
- Thread Safety한 구현
  - Synchronized 키워드 사용
  - Volatile 키워드 사용
  - ThreadLocal 사용
  - Atomic Object 사용
  - Synchronized Collections 사용
  - Concurrent Collections 사용
- 각 방법의 적용 범위와 선택 기준 (무엇을 언제 쓰는가)
  - 동시성 문제는 크게 **가시성**(한 스레드의 변경이 다른 스레드에게 보이지 않는 문제)과 **원자성**(읽고-수정하고-쓰는 과정 중간에 다른 스레드가 끼어드는 문제) 두 가지로 나뉘는데, 각 방법이 해결해주는 범위가 다르다는 점이 핵심이다.
  - `volatile` : **가시성만** 보장한다. 항상 메인 메모리에서 읽고 쓰도록 강제하지만, `count++` 같은 복합 연산의 원자성은 보장하지 못한다. 하나의 스레드만 쓰고 나머지는 읽기만 하는 플래그 변수(예: 종료 신호)에 적합하다.
  - `synchronized` : **가시성과 원자성을 모두** 보장한다. 다만 임계 영역에 한 번에 하나의 스레드만 진입할 수 있어 락 경합이 발생하면 처리량이 떨어진다.
  - `Atomic` 클래스(AtomicInteger 등) : CAS(Compare-And-Swap)라는 하드웨어 수준의 원자적 연산을 이용해, 락을 걸지 않고도 원자성과 가시성을 함께 보장한다. 값 하나를 여러 스레드가 증가/감소시키는 카운터 같은 상황에서 `synchronized`보다 효율적이다. (단, 경합이 극심하면 CAS 실패 후 재시도가 반복되어 오히려 불리할 수 있다.)
  - `ThreadLocal` : 공유 자체를 피하는 접근이다. 스레드마다 별도의 값을 갖게 하여 경합을 원천적으로 없앤다. 단, 스레드 풀 환경에서는 스레드가 재사용되므로 작업이 끝날 때 `remove()`로 값을 비워주지 않으면 다음 작업에 이전 값이 남아 데이터가 섞이거나 메모리 누수가 발생한다.
  - `Collections.synchronizedXxx()` vs `ConcurrentHashMap` : 전자는 컬렉션 전체에 락을 거는 래퍼라 동시성이 낮고, 순회(iteration) 시에는 호출하는 쪽에서 직접 동기화해야 한다. 후자는 버킷 단위의 세밀한 락과 락 없는 읽기를 제공해 동시성이 훨씬 높으므로, 멀티스레드 환경의 Map에는 `ConcurrentHashMap`을 쓰는 것이 기본이다.
  - 가장 좋은 전략은 애초에 **공유 가변 상태를 만들지 않는 것**이다. 불변 객체로 설계하거나 지역 변수만 사용하면 동기화 자체가 필요 없다. 위 수단들은 공유가 불가피할 때의 차선책이다.
- Ref.
[mangoo.log](https://velog.io/@mangoo/java-thread-safety),
[jammmm](https://jammdev.tistory.com/191),
[eckrin.log](https://eckrin.tistory.com/173)
<br><br><br>



## ThreadLocal
- ThreadLocal이란?
  - 각 스레드마다 독립적인 저장 공간을 제공하는 클래스로, 여러 스레드가 동시에 접근하더라도 서로 다른 값을 저장하고 조회할 수 있게 해준다.
  - 여러 스레드가 하나의 변수를 공유하는 것이 아니라 스레드별로 각자의 값을 가지므로, 별도의 동기화 없이도 Thread Safety를 확보할 수 있다.
- 동작 원리
  - 실제로는 각 Thread 객체가 내부적으로 `ThreadLocalMap`이라는 필드를 가지고 있으며, ThreadLocal 인스턴스를 key로, 저장한 값을 value로 하여 현재 스레드의 ThreadLocalMap에 값을 저장한다.
  - 따라서 동일한 ThreadLocal 변수를 여러 스레드에서 `get()`/`set()`해도, 실제로는 각자의 스레드가 가진 ThreadLocalMap에 접근하는 것이므로 서로 값에 영향을 주지 않는다.
- 사용 예시
  - ``` java
    public class ThreadLocalExample {
        private static final ThreadLocal<Integer> threadLocal = ThreadLocal.withInitial(() -> 0);

        public static void increment() {
            threadLocal.set(threadLocal.get() + 1);
        }

        public static int get() {
            return threadLocal.get();
        }
    }
    ```
  - 스프링에서 요청(Request) 하나의 생명주기 동안 유지되어야 하는 정보(예: `RequestContextHolder`를 통한 트랜잭션/인증 정보 보관, MDC를 통한 로그 추적 ID 관리)를 다룰 때 자주 활용된다.
- 사용 시 주의사항 (메모리 누수 위험)
  - WAS의 스레드는 요청마다 새로 생성되는 것이 아니라 스레드 풀에서 재사용되는 경우가 많다.
  - 요청 처리가 끝난 후 `remove()`를 호출하여 ThreadLocal에 저장된 값을 명시적으로 제거하지 않으면, 스레드가 풀로 반환되어 재사용될 때도 이전 요청에서 저장한 값이 ThreadLocalMap에 그대로 남아있게 된다.
  - 이로 인해 다른 요청에서 의도치 않게 이전 데이터를 읽어오는 문제가 발생하거나, 스레드가 스레드 풀에 계속 유지되는 동안 참조가 해제되지 않아 메모리 누수로 이어질 수 있다.
  - 따라서 ThreadLocal을 사용한 뒤에는 반드시 `finally` 블록 등에서 `remove()`를 호출하여 정리해주어야 한다.
- Ref.
<br><br><br>



## JVM
- JVM이란
  - Java로 개발한 프로그램을 컴파일하여 만들어지는 바이트코드를 실행시키기 위한 가상머신이다.
  - Java와 OS사이에서 중개자 역할을 하여, OS의 종류와 무관하게 동일한 동작을 보장한다.
  - 메모리 관리 및 Garbage Collection을 수행한다.
  - Stack 기반의 가상머신이다.
- JVM 구성
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/d24ea6ce-6f74-4da1-b6d5-3a931e0e7df7)
    - 클래스 로더(Class Loader)
      - JVM 내로 클래스 파일(*.class)을 로드하고, 링크를 통해 배치하는 작업을 수행하는 모듈이다.
    - Runtime Data Area
      - 프로그램을 수행하기 위해 OS에서 할당받은 메모리 공간.
    - Method Area
      - 클래스에 대한 정보와 클래스 변수(static variable)가 저장되는 영역이다.
    - Heap
      - new 키워드를 통해 생성된 인스턴스의 정보, Array와 같이 동적으로 생성된 데이터가 저장되는 영역이다.
    - JVM Stack
      - 메서드가 호출되면, 메서드의 지역 변수와 매개변수가 저장되는 영역이다.
    - PC Register
      - Thread가 시작될 때 생성되며 생성될 때마다 생성되는 공간으로, 스레드마다 하나씩 존재한다.
      - Thread가 어떤 부분을 어떤 명령으로 실행해야할 지에 대한 기록을 하는 부분으로 현재 수행 중인 JVM 명령의 주소를 갖는다.
    - Native Stack
      - JAVA가 아닌 다른 언어로 작성된 코드를 위한 공간이다.
      - Java Native Interface(JNI)를 통해 호출되는, C/C++ 등으로 작성되어 컴파일된 네이티브(기계어) 코드의 실행을 위한 공간이다. 바이트코드가 아닌 네이티브 머신 코드를 다룬다.
    - 실행 엔진(Execution Engine)
      - 클래스를 실행시키는 역할이다.
      - 자바 바이트 코드(*.class)는 기계가 바로 수행할 수 있는 언어보다는 비교적 인간이 보기 편한 형태로 기술된 것이다. 그래서 실행 엔진은 이와 같은 바이트 코드를 실제로 JVM 내부에서 기계가 실행할 수 있는 형태로 변경한다.
    - Garbage Collector
      - 더이상 사용되지 않는 인스턴스를 찾아 메모리에서 삭제하는 역할을 한다.
- 실행과정
  1. 프로그램이 실행되면 JVM은 OS로부터 메모리를 할당 받는다.
  2. 컴파일러가 소스코드(.java)를 읽어 바이트코드(.class)로 변환시킨다.
  3. 클래스 로더를 통해 class파일들을 JVM에 로딩시킨다.
  4. 실행 엔진을 통해 로딩된 class파일들을 해석한다.
  5. 해석된 바이트코드는 Runtime Data Areas에 배치된 후 실행된다. 
- Ref.
[jomminii](https://doozi0316.tistory.com/entry/1%EC%A3%BC%EC%B0%A8-JVM%EC%9D%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%9E%90%EB%B0%94-%EC%BD%94%EB%93%9C%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B2%83%EC%9D%B8%EA%B0%80),
[doozi](https://velog.io/@jomminii/whiteship-java-01-what-is-jvm)
<br><br><br>



## 자바의 메모리 구조
- JVM 런타임 데이터 영역(Runtime Data Area)
  - JVM이 프로그램을 실행하기 위해 사용하는 메모리 영역으로, 크게 5가지로 나뉜다.
  - 이 중 **메서드 영역과 힙 영역은 모든 스레드가 공유**하고, **PC Register·스택 영역·네이티브 메서드 스택은 스레드마다 하나씩** 생성된다. 이 구분이 "왜 지역 변수는 동기화가 필요 없고, 인스턴스 필드는 필요한가"의 근거가 된다.
- 메서드 영역(Method Area)
  - 클래스에 대한 정보(클래스명, 부모 클래스, 메서드·필드 정보), 클래스 변수(static variable), 런타임 상수 풀(Runtime Constant Pool)이 저장되는 영역이다.
  - 클래스 로더가 클래스를 로딩하는 시점에 이곳에 정보가 적재되며, 모든 스레드에서 공유된다.
  - Java 7까지는 이 영역이 Heap 내부의 PermGen(Permanent Generation)으로 구현되어 고정 크기 제약이 있었고 `OutOfMemoryError: PermGen space`가 자주 발생했다. Java 8부터는 Metaspace로 대체되면서 Heap이 아닌 **네이티브 메모리**에 할당되고, 기본적으로 상한 없이 필요에 따라 자동 확장된다. (`-XX:MaxMetaspaceSize`로 제한 가능)
- 힙 영역(Heap)
  - `new` 키워드로 생성된 인스턴스, 배열 등 동적으로 생성된 객체가 저장되는 영역으로, 모든 스레드가 공유하며 GC의 주 대상이 되는 공간이다.
  - Young Generation(Eden, Survivor)과 Old Generation으로 나뉘어 관리된다. (아래 GC 항목 참고)
- 스택 영역(Stack)
  - 메서드가 호출될 때마다 스택 프레임(Stack Frame)이 쌓이며, 그 안에 지역 변수·매개변수·연산 중간 결과·메서드 반환 주소가 저장된다. 메서드가 종료되면 해당 프레임이 즉시 제거된다.
  - 지역 변수가 참조 타입인 경우, 실제 객체는 Heap에 저장되고 스택에는 그 객체를 가리키는 참조값(주소)만 저장된다.
  - 스레드마다 독립적으로 생성되므로 지역 변수는 애초에 스레드 간에 공유되지 않아 동기화가 필요 없다.
- PC Register(Program Counter Register)
  - 현재 실행 중인 JVM 명령어의 주소를 저장하는 영역으로, 스레드마다 하나씩 존재한다. 덕분에 Context Switching으로 스레드가 교체된 뒤에도 각 스레드가 중단된 지점부터 정확히 실행을 재개할 수 있다.
- 네이티브 메서드 스택(Native Method Stack)
  - 자바가 아닌 C/C++ 등으로 작성된 네이티브 코드(JNI를 통해 호출되는 코드)를 실행할 때 사용되는 스택으로, 역시 스레드마다 하나씩 존재한다.
- 영역별로 발생하는 메모리 에러 구분
  - `OutOfMemoryError: Java heap space` : Heap이 가득 찬 경우. 객체를 과도하게 생성했거나, 더 이상 쓰지 않는 객체를 정적 컬렉션·캐시가 계속 참조해 GC 대상이 되지 못하는 메모리 누수가 원인인 경우가 많다.
  - `OutOfMemoryError: Metaspace` : 클래스 메타데이터가 과도하게 적재된 경우. 런타임에 클래스를 많이 생성하는 환경(프록시 생성, 리플렉션 기반 프레임워크)이나 클래스 로더 누수가 원인이 된다.
  - `StackOverflowError` : 스택 영역의 한계를 넘은 경우. 종료 조건이 없는 재귀 호출이 대표적인 원인이며, `-Xss`로 스레드별 스택 크기를 조절할 수 있다.
  - 즉 같은 "메모리 부족"처럼 보여도 어느 영역에서 터졌는지에 따라 원인과 해결 방향이 완전히 달라지므로, 에러 메시지의 영역 이름을 먼저 확인해야 한다.
- Ref.
[내가 보려고 만든 개발 (Tech) blog](https://lucas-owner.tistory.com/38)
<br><br><br>



## GC
- GC(Garbage Collection) 란?
  - JVM의 메모리 영역에서 더 이상 참조하지 않는 데이터를 JVM이 자동으로 정리를 해주는 것을 뜻한다.
  - 주로 동적 메모리 영역인 Heap 영역을 대상으로 동작한다.
  - GC가 실행되면 stop-the-world가 발생한다.
    - `stop-the-world란 GC를 실행하기 위해 JVM이 모든 애플리케이션 실행을 멈추는 것을 말한다.`
- GC는 무엇을 쓰레기로 판단하는가? (GC Root와 Reachability)
  - GC는 "참조 카운트가 0인 객체"를 찾는 방식이 아니라, **GC Root로부터 참조를 따라가며 도달할 수 있는지(Reachability)** 를 기준으로 판단한다. 도달 가능하면 reachable(살아있는 객체), 도달할 수 없으면 unreachable(수거 대상)로 본다.
  - GC Root가 되는 것들 : 실행 중인 스레드의 스택에 있는 지역 변수와 매개변수, 클래스의 static 변수, JNI 참조, 그리고 모니터 락을 보유한 객체 등 "밖에서 확실히 사용 중이라고 볼 수 있는 시작점"들이다.
  - 참조 카운팅 방식을 쓰지 않는 이유는 **순환 참조** 때문이다. A와 B가 서로만 참조하고 외부에서는 아무도 둘을 참조하지 않는 경우, 참조 카운트는 1씩 남아있어 수거되지 않지만 Reachability 기준으로는 GC Root에서 도달할 수 없으므로 정상적으로 수거된다.
  - 이 때문에 "사용이 끝났는데도 static 컬렉션이나 캐시, 등록해둔 리스너가 객체를 계속 참조하고 있는" 상황이 메모리 누수가 된다. 논리적으로는 안 쓰는 객체인데 GC Root에서 도달 가능하므로 GC가 수거하지 않는 것이다. (아래 `참조 유형(Strong, Soft, Weak, Phantom)과 메모리 누수` 항목 참고)
- JVM Heap 메모리 구성
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/005dc2f5-884b-4b80-9216-90072bdf1fef)
  - Young Generation
    - 새롭게 객체가 생성되는 영역이다.
    - 대부분의 객체는 unreachable 상태가 되기 때문에 Young 영역에서 사라진다.
    - Young 영역에서 사라질 때를 Minor GC라 한다.
  - Old Generation
    - Young 영역에서 생존한 객체가 이 영역으로 이동된다.
    - Young 영역보다 크게 할당되고, 적은 GC가 발생한다.
    - Major GC라 한다. (Full GC는 Young, Old 전체 영역에 대한 GC)
- GC의 동작원리
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/297b7d1a-e8b8-4fb2-90ee-c82ea1a204c0)
    - 객체가 생성되면 Eden 영역에 위치하게 된다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/fb765809-ccf5-4651-8de0-f09a03e3b185)
    - Eden영역이 가득차게 되면 Minor GC가 발생하여 참조가 없는 객체는 삭제되고, 참조 중인 객체는 Survivor 영역으로 이동한다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/49564f31-3a34-4919-831b-e2f17af1d4d1)
    - Survivor 영역이 가득차게 되면 Minor GC가 발생하여 참조가 없는 객체는 삭제되고, 참조 중인 객체는 다른 Survivor 영역으로 이동한다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/0547519e-ff1f-4e4c-b37a-a3e8c2d4f56f)
    - Survivor영역에서의 GC과정을 반복 하며, 계속 참조 중인 객체는 Old Generation으로 이동한다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/c119c549-515b-41c5-a1b2-6b74bbbc2ca5)
    - Eden 영역에서 Survivor 영역으로 이동 할 때 객체가 남아있는 영역보다 큰 경우 Old Generation으로 이동한다.
- GC의 종류
  - Serial GC
    - 가장 단순한 방식의 GC로써, 싱글 스레드로 동작한다.
    - 싱글 스레드로 동작하여 느리고, 그만큼 Stop The World 시간이 다른 GC에 비해 길다.
  - Parallel GC
    - Java 8의 default GC이다.
    - Young 영역의 GC를 멀티 스레드 방식을 사용하기 때문에, Serial GC에 비해 상대적으로 Stop The World 가 짧다.
  - Parallel Old GC
    - Parallel GC는 Young 영역에 대해서만 멀티 스레드 방식을 사용했다면, Parallel Old GC는 Old 영역까지 멀티스레드 방식을 사용한다.
  - CMS(Concurrent Mark Sweep) GC
    - Stop The World로 Java Application이 멈추는 현상을 줄이고자 만든 GC이다.
    - 접근가능한(Reachable) 객체를 한번에 찾지 않고 나눠서 찾는 방식을 사용한다.
    - 단, 메모리 단편화와 높은 CPU 사용량 문제로 JDK 9에서 deprecated되고 **JDK 14에서 완전히 제거**되었다. 현재 JDK에서는 `-XX:+UseConcMarkSweepGC` 옵션 자체가 인식되지 않으므로, 이력으로만 알아두면 된다.
  - G1(Garbage First) GC
    - Java 9+ 의 default GC이다.
    - 전체 Heap에 대해서 탐색하지 않고 부분적으로 Region 단위로 탐색하여, 각각의 Region에만 GC가 발생한다.
    - Heap을 동일한 크기의 Region으로 나누고, 쓰레기가 가장 많은(= 회수 효율이 높은) Region부터 수집하기 때문에 "Garbage First"라는 이름이 붙었다. 목표 최대 정지 시간(`-XX:MaxGCPauseMillis`)을 설정하면 그 범위를 지키려고 수집 범위를 조절한다.
  - ZGC / Shenandoah
    - 수십 GB~수 TB 규모의 Heap에서도 정지 시간을 수 밀리초 이하로 억제하는 것을 목표로 설계된 저지연(Low-Latency) GC다. 객체를 옮기는 작업(Compaction)까지 애플리케이션 스레드와 병행해 수행하는 것이 핵심이다.
    - ZGC는 JDK 15에서 정식화되었고, JDK 21부터는 세대 구분을 도입한 Generational ZGC가 추가되었다. 정지 시간이 중요한 서비스에서 G1의 대안으로 검토된다.
- Ref.
[Naver D2](https://d2.naver.com/helloworld/1329),
[오리엔탈킴의 대충 IT 지식과 일상](https://kim-oriental.tistory.com/48),
[DannyJae](https://jhyonhyon.tistory.com/20)
<br><br><br>



## HashMap 충돌
- HashMap 특징 및 동작원리
  - HashMap은 KEY - VALUE가 1:1로 매핑되는 자료구조이다.
  - 위와 같은 특성으로 인하여 삽입, 삭제, 검색이 평균적으로 O(1) 시간복잡도를 갖는다.
  - HashMap의 내부구조는 배열로 되어있으며, 배열의 인덱스는 hashCode()를 그대로 사용하지 않고 상위 비트를 하위 비트에 섞는 스프레딩 연산(`h ^ (h >>> 16)`)을 거친 값을, 2의 거듭제곱으로 유지되는 테이블 크기 n에서 1을 뺀 값과 비트 AND 연산(`(n - 1) & hash`)하여 산출한다.
  - 하지만 동일 값이 발생하여 해시충돌이 일어날 수 있으며, 이를 방지하기 위한 방법에는 Open Addressing 방식과 Separate Chaining 방식이 있는데 자바에서는 Separate Chaining 방식을 채택했다.
- Open Addressing
  - Open addressing 방식에도 여러가지 구현 방식이 존재한다.
  - 다양한 방식 중 가장 간단한 Linear probing 방식을 예로 들자면, 충돌이 일어났을 경우 빈 버킷이 나올 때까지 순차적으로 다음 인덱스를 탐색한다.
- Separate Chaining
  - 동일 index로 인해서 충돌이 발생하면 그 index가 가리키고 있는 Linked list에 노드를 추가하여 값을 추가한다.
  - JDK 1.8부터는 하나의 버킷에 쌓인 노드가 8개(TREEIFY_THRESHOLD)를 넘어서면 Linked List를 Red-Black Tree로 전환(treeify)해, 충돌이 극심한 최악의 경우에도 탐색 성능을 O(n)이 아닌 O(log n)으로 보장한다.
  - 반대로 트리가 작아지면 다시 Linked List로 되돌린다(untreeify). 단 `UNTREEIFY_THRESHOLD`(6)는 **리사이징 과정에서 트리가 둘로 쪼개질 때**(`split()`) 쪼개진 쪽의 노드 수가 6개 이하인지를 판단하는 데 쓰인다. 평범한 `remove()`로 노드가 줄어드는 경우에는 개수가 아니라 트리의 **모양**(루트의 자식이 비었는지 등)을 보고 역트리화를 결정한다. 즉 "삭제로 6개가 되면 즉시 리스트로 돌아간다"는 설명은 정확하지 않다.
  - 전환 임계치를 8과 6으로 다르게 둔 이유는, 7 근처에서 삽입·삭제가 반복될 때 트리화와 역트리화가 계속 번갈아 일어나는 것을 방지하기 위해서다.
  - 단, 트리로 전환되려면 테이블 크기가 최소 64(MIN_TREEIFY_CAPACITY) 이상이어야 하며, 그보다 작으면 트리화 대신 테이블을 resize한다. 테이블이 작아서 생긴 충돌은 트리화보다 확장으로 푸는 것이 낫기 때문이다.
- 리사이징(Resize)과 Load Factor
  - HashMap은 기본 capacity 16, load factor 0.75로 생성되며, 저장된 엔트리 수가 `capacity × load factor`(16 × 0.75 = 12)를 넘어서는 순간 테이블 크기를 2배로 확장하고 기존 엔트리를 재배치(rehash)한다.
  - load factor가 0.75인 이유는 공간과 시간의 절충점이기 때문이다. 값이 작으면 충돌은 줄지만 테이블이 빨리 커져 메모리를 낭비하고, 값이 크면 메모리는 아끼지만 충돌이 잦아져 조회 성능이 떨어진다.
  - Java 8부터는 재배치 시 모든 키의 해시를 다시 계산하지 않는다. 테이블 크기가 2배가 되면 각 엔트리는 **원래 인덱스에 그대로 남거나, `원래 인덱스 + 기존 테이블 크기` 위치로만** 이동하므로, 해시값의 특정 비트(`hash & oldCapacity`) 하나만 검사해 둘 중 어디로 갈지 판단한다.
  - 저장할 데이터 양을 대략 알고 있다면 생성자에 초기 capacity를 넘겨 resize 자체를 줄이는 것이 좋다. resize는 전체 엔트리를 재배치하는 비용이 큰 연산이기 때문이다.
- HashMap vs Hashtable vs ConcurrentHashMap
  - HashMap : 동기화를 지원하지 않아 단일 스레드 환경에서 가장 빠르다. null 키와 null 값을 허용한다.
  - Hashtable : 모든 메서드에 `synchronized`가 걸려 있어 thread-safe하지만, 메서드 호출마다 테이블 전체에 락이 걸려 동시성이 떨어진다. null 키/값을 허용하지 않으며 현재는 레거시로 취급된다.
  - ConcurrentHashMap : 테이블 전체가 아니라 버킷(노드) 단위로만 락을 잡고, 읽기 연산은 대부분 락 없이 수행되도록 설계되어 멀티스레드 환경에서 Hashtable보다 훨씬 높은 동시성을 제공한다. 멀티스레드 환경에서 Map이 필요하다면 사실상의 표준 선택지다. 역시 null 키/값은 허용하지 않는다.
- Ref.
[JuHyeong.dev](https://dkswnkk.tistory.com/679)
<br><br><br>



## non-static 멤버와 static 멤버 차이
- non-static 멤버(인스턴스 멤버)
  - 멤버는 객체(인스턴스)마다 별도로 존재하며, 객체가 생성될 때(Heap 영역에) 함께 생성된다.
  - 객체마다 독립적인 값을 가지므로 다른 인스턴스와 공유되지 않으며, 객체가 더 이상 참조되지 않아 GC에 의해 소멸되면 그 멤버도 함께 사라진다.
- static 멤버(클래스 멤버)
  - 멤버는 인스턴스별로 생성되는 것이 아니라, 클래스가 클래스 로더에 의해 처음 로딩되는 시점에 메모리의 Static(Method Area/Metaspace) 영역에 단 하나만 생성된다.
  - 특정 인스턴스에 속한 데이터가 아니라 클래스 자체에 속하므로, 객체를 생성하지 않고도 `클래스명.멤버명`으로 접근할 수 있고, 같은 클래스의 모든 인스턴스가 이 하나의 공간을 공유한다.
- 왜 static 메서드에서는 non-static(인스턴스) 멤버에 직접 접근할 수 없는가?
  - static 메서드는 클래스가 로딩되는 시점에 이미 메모리에 존재하여 호출할 수 있는 반면, 인스턴스 멤버는 `new`로 객체가 생성되어야 비로소 존재한다.
  - 즉 static 메서드가 호출되는 시점에는 어떤 인스턴스에 접근해야 하는지(`this`가 무엇인지)가 아직 정해져 있지 않을 수 있으므로, 컴파일러는 static 컨텍스트에서 인스턴스 멤버로의 직접 접근을 컴파일 에러로 막는다.
  - 반대로 인스턴스 메서드(non-static)는 `this`(호출한 객체에 대한 암묵적 참조)를 가지고 있기 때문에, 인스턴스 메서드 안에서는 이미 존재가 보장된 static 멤버에 얼마든지 접근할 수 있다.
- 예제코드
  ``` java
  public class Counter {
      private static int totalCount = 0; // static 멤버: 모든 인스턴스가 공유
      private int id;                    // non-static 멤버: 인스턴스마다 별도 존재

      public Counter() {
          totalCount++;        // 인스턴스 메서드(생성자)에서는 static 멤버 접근 가능
          this.id = totalCount;
      }

      public static int getTotalCount() {
          return totalCount;   // static 멤버 접근은 가능
          // return id;        // 컴파일 에러: non-static 멤버 id는 어떤 인스턴스의 것인지 알 수 없음
      }
  }
  ```
- static 멤버 남용 시 주의할 점
  - static 변수는 클래스 로딩부터 애플리케이션 종료(또는 클래스 언로딩)까지 메모리에 유지되므로, 불필요하게 큰 객체를 static 변수에 계속 담아두면 메모리 누수로 이어질 수 있다.
  - 모든 인스턴스가 하나의 공간을 공유하기 때문에, 멀티스레드 환경에서 static 변수를 여러 스레드가 동시에 수정하면 동시성 문제(Race Condition)가 발생할 수 있어 동기화가 필요하다.
- Ref.
[Break Out of Your Comfort Zone](https://sujinhope.github.io/2021/03/03/Java-%ED%81%B4%EB%9E%98%EC%8A%A4%EB%B3%80%EC%88%98,-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%B3%80%EC%88%98-%EC%B0%A8%EC%9D%B4(Static%EB%B3%80%EC%88%98%EC%99%80-Non-Static%EB%B3%80%EC%88%98).html)
<br><br><br>



## 직렬화와 역직렬화
- 직렬화와 역직렬화
  - 직렬화(serialize)란 자바 언어에서 사용되는 Object 또는 Data를 다른 컴퓨터의 자바 시스템에서도 사용할 수 있도록 바이트 스트림 형태의 연속적인 데이터로 변환하는 포맷 변환 기술을 일컫는다.
  - 그 반대 개념인 역직렬화(Deserialize)는 바이트로 변환된 데이터를 원래대로 자바 시스템의 Object 또는 Data로 변환하는 기술이다.
- 직렬화 사용처
  - 서블릿 세션(Servlet Session)
    - 단순히 세션을 서블릿 메모리 위에서 운용한다면 직렬화를 필요로 하지 않지만, 만일 세션 데이터를 저장하거나 공유가 필요할 때는 직렬화를 이용할 수 있다.
    - 세션 데이터를 데이터베이스에 저장할 때 사용된다.
    - 톰캣의 세션 클러스터링을 통해 각 서버 간의 데이터를 공유할 수 있다.
  - 캐시(Cache)
    - 데이터베이스로부터 조회한 객체 데이터를 다른 모듈에서도 필요할 때 재차 DB를 조회하는 것이 아닌 객체를 직렬화하여 메모리나 외부 파일에 저장해 두었다가 역직렬화하여 사용하는 캐시 데이터로써 이용이 가능하다.
  - 자바 RMI(Remote Method Invocation)
    - 자바 RMI는 원격 시스템 간의 메시지 교환을 위해서 사용하는 자바에서 지원하는 기술이다.
    - 이 메세지에 객체 데이터를 직렬화하여 송신하는 것이다.
    - 최근에는 소켓을 이용하기 때문에 안쓰이는 기술이다.
- 직렬화 사용법
  - Serializable 인터페이스
    - 우선 객체를 직렬화하기 위해선 java.io.Serializable 인터페이스를 implements 해야 된다. 그렇지 않으면 NotSerializableException 런타임 예외가 발생된다.
  - ObjectOutputStream / ObjectInputStream 클래스
    - 직렬화(스트림에 객체를 출력) 에는 ObjectOutputStream을 사용한다.
    - 역직렬화(스트림으로부터 객체를 입력)에는 ObjectInputStream을 사용한다.
- 자바 직렬화 버전 관리
  - SerialVersionUID
    - Serializable 인터페이스를 구현하는 모든 직렬화된 클래스는 serialVersionUID(이하 SUID) 이라는 고유 식별번호를 부여 받는다.
    - 이 식별 ID는 클래스를 직렬화, 역직렬화 과정에서 동일한 특성을 갖는지 확인하는데 사용된다.
    - 클래스 내부 구성이 수정될 경우, 기존에 직렬화한 SUID와 현재 클래스의 SUID 버전이 다르기 때문에 이를 인지하고 InvalidClassException 예외를 발생시켜 값 불일치 되는 현상을 미연에 방지할 수 있다.
    - 위와 같은 특징으로 인해 클래스에 조그만한 변경사항이라도 있으면, 모든 사용자에게 재배포를 해야하는 애로사항이 있지만, serialVersionUID를 직접 명시해주어 클래스 버전을 수동으로 관리하게되면 이를 해결할 수 있다.
- Ref.
[인파](https://inpa.tistory.com/entry/JAVA-%E2%98%95-%EC%A7%81%EB%A0%AC%ED%99%94Serializable-%EC%99%84%EB%B2%BD-%EB%A7%88%EC%8A%A4%ED%84%B0%ED%95%98%EA%B8%B0)
<br><br><br>



## 리플렉션(Reflection)
- 리플렉션이란?
  - 구체적인 클래스 타입을 알지 못하더라도 그 클래스의 메서드, 타입, 변수들에 접근할 수 있도록 해주는 자바 API이다.
  - 컴파일 시간이 아닌 실행시간에 동적으로 클래스의 정보를 추출할 수 있는 프로그래밍 기법이다.
- 리플렉션의 사용용도
  - 리플렉션은 프레임워크나 라이브러리에서 주로 사용된다.   
    프레임워크나 라이브러리에서는 들어오는 클래스의 정보를 모르기 때문이다.   
    코드를 작성한 개발자는 당연히 내가 작성한 클래스의 정보를 알 수 있지만, 프레임워크 입장에서 보면 모르는게 당연하다.   
    이때, 리플렉션을 통해 런타임 시 클래스의 정보를 얻고 이를 기반으로 하여 프레임워크나 라이브러리가 지원하는 기능을 수행하는 것이다.   
    스프링의 주요 기능인 DI도 리플렉션의 원리가 들어있다.
- 리플렉션의 사용예시
  - 메서드를 직접 호출할 경우, 기능이 추가되면 조건식을 추가하기 위해 매번 코드를 변경해야한다는 단점이 있지만, 리플렉션을 사용할 경우 이러한 단점을 극복할 수 있다.
  - ``` java
    import java.lang.reflect.Method;
    
    public class ReflectionEx {
    
        public static void main(String[] args) throws Exception {
            Theme theme = new Theme();
            String userSelectTheme = "Blue";
    
            // 직접 호출하는 경우 : 항목이 추가될 때마다 코드 변경이 필요하다.
            if ("Blue".equals(userSelectTheme)) {
                theme.changeBlue(); // 파란 테마로 변경
            } else if ("Red".equals(userSelectTheme)) {
                theme.changeRed(); // 빨간 테마로 변경
            }
    
            // Reflection을 사용하는 경우 : 클래스나 메서드 정보를 동적으로 변경할 수 있다는 장점이 있다.
            //                          '직접 호출하는 경우'와 다르게 메서드를 실행하는 로직을 공통으로 만들 수 있다.
            Class clazz = Class.forName("basic.reflection.Theme");
            Method method = clazz.getMethod("change" + userSelectTheme);
            method.invoke(theme); // 파란 테마로 변경
        }
    
    }
    
    class Theme {
        public void changeBlue() {
            System.out.println("파란 테마로 변경");
        }
    
        public void changeRed() {
            System.out.println("빨간 테마로 변경");
        }
    }
    ```
- 리플렉션의 장단점
  - 장점
    - 유연성과 확장성
      - 구체적인 클래스를 알지 못해도 동적으로 클래스를 만들어서 의존 관계를 맺어줄 수 있다.
      - 개발 규모가 큰 스프링인 경우, 리플렉션을 이용한 Dynamic proxy를 통해서 @Autowired, @Service, @Controller, @Repository와 같은 DI 어노테이션을 활용할 수 있다.
    - 접근 제어자에 상관없이 테스트 가능
      - 접근 제어자가 private이더라도 얼마든지 접근해서 조작할 수 있다.
  - 단점
    - 캡슐화 저해
      - private한 데이터에도 접근이 가능하기 때문에 캡슐화가 깨질 위험성이 존재한다.
    - 성능
      - 런타임에 클래스를 분석하므로 속도가 느리다.
    - 컴파일 시 타입 체크가 불가능
      - 컴파일 시점이 아닌 런타임 시점에 에러가 발생하기 때문에 주의가 필요하다.
- Ref.
[영암사는 승경이네](https://tlatmsrud.tistory.com/112)
<br><br><br>



## equals()와 hashCode()
- equals()
  - 두 참조 변수의 값이 같은지 다른지에 대한 동등 여부를 비교할 때 사용하는 메서드이다.
  - 객체 비교에 있어서 equals() 메서드는 기본적으로 == 비교인 객체 주소를 비교한다.
  - 즉, 값이 같은 두 개의 객체를 equals()로 비교하면, 값이 같더라도 주소 비교이기 때문에 false를 반환한다.
  - 객체의 값을 기준으로 동등 비교를 하기 원한다면 equals()를 오버라이딩하여 주소 비교가 아닌 필드값을 비교하도록 변경해야한다.
  - [샘플코드](https://github.com/1992choi/java/blob/master/src/basic/clazz/object/EqualsEx.java)
- hashCode()
  - 재정의하지 않으면 각 인스턴스를 구별하기 위한 정수값을 JVM이 만들어 반환한다. 흔히 "객체의 주소값 기반"이라고 설명되지만 이는 정확하지 않다. HotSpot의 기본 구현은 주소를 쓰지 않고 난수(스레드별 PRNG)로 값을 만들어 **객체 헤더에 캐싱**해두고 이후 같은 값을 돌려준다. (주소 기반이었다면 GC로 객체가 이동할 때 해시코드가 바뀌어, "같은 객체는 항상 같은 해시코드"라는 계약을 지킬 수 없다.)
  - 해시코드는 int 범위(32비트)로 한정되어 있어 서로 다른 객체라도 같은 해시 코드를 가질 수 있다(해시 충돌). Object.hashCode()의 계약상으로도 서로 다른 객체가 동일한 해시코드를 가지는 것을 금지하지 않는다.
  - [샘플코드](https://github.com/1992choi/java/blob/master/src/basic/clazz/object/HashCodeEx.java)
- equals()와 hashCode() 재정의의 필요성
  - 앞서 equals()를 재정의하면 값이 같은 객체는 동등한 객체로 판단되는 것을 확인할 수 있었다.
  - 하지만 equals() 재정의로는 부족하며, hashCode()도 같이 재정의가 필요하다.
  - 그 이유는 Collection은 객체가 논리적으로 같은지 비교할 때 아래 그림과 같은 과정을 거치기 때문이다.
  - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/4925f518-7bd6-42d1-a2f6-0e061bd179e2)
  - 위의 과정을 기반으로 볼 때 equals()만 재정의하게 된다면, 값이 동일한 두 객체를 Set에 담을 경우, 중복제거가 되어 1개만 적재되기를 기대하겠지만 실제로는 2개의 객체가 모두 적재되는 상황이 발생할 것이다. 이는 hashCode가 다르기 때문에 서로 다른 객체로 판단되기 때문이다.
  - [샘플코드](https://github.com/1992choi/java/blob/master/src/basic/clazz/object/EqualsAndHashCodeEx.java)
- Ref.
[인파](https://inpa.tistory.com/entry/JAVA-%E2%98%95-equals-hashCode-%EB%A9%94%EC%84%9C%EB%93%9C-%EA%B0%9C%EB%85%90-%ED%99%9C%EC%9A%A9-%ED%8C%8C%ED%97%A4%EC%B9%98%EA%B8%B0)
<br><br><br>



## Call by Value와 Call by Reference
- Call by Value
  - 값에 의한 호출을 의미한다.
  - 전달받은 값을 복사하여 처리하기 때문에 전달받은 값을 변경하여도 원본의 값은 변경되지 않는다.
- Call by Reference
  - 참조에 의한 호출을 의미한다.
  - 변수 자체(메모리 위치)를 넘기기 때문에, 전달받은 쪽에서 값을 변경하면 원본 변수도 같이 변경된다. C++의 참조자(`&`)가 대표적이다.
- 자바에서는?
  - Java는 오직 Call by Value로만 동작한다.
  - 원시 타입이면 값 자체가 복사되고, 참조 타입이면 **객체를 가리키는 참조값(주소)이 복사**되어 전달된다. 즉 복사되는 대상이 다를 뿐, "복사해서 넘긴다"는 점은 동일하다.
- "객체를 넘기면 원본이 바뀌던데, 그러면 Call by Reference 아닌가?"
  - 객체의 **필드를 변경**하면 호출한 쪽에도 반영된다. 복사된 참조값이지만 원본과 **같은 객체**를 가리키고 있기 때문이다.
  - 하지만 매개변수에 **새로운 객체를 재할당**하면 호출한 쪽에는 전혀 반영되지 않는다. 재할당은 "복사본 참조값"이 가리키는 대상만 바꿀 뿐, 호출한 쪽의 변수가 가리키는 대상은 그대로이기 때문이다.
  - 만약 진짜 Call by Reference였다면 재할당도 원본에 반영되어야 한다. 반영되지 않는다는 사실이 자바가 Call by Value임을 보여주는 결정적인 근거다.
- 예제코드
  ``` java
  static class User {
      String name;
      User(String name) { this.name = name; }
  }

  static void changeField(User user) {
      user.name = "변경됨";      // 같은 객체를 가리키므로 원본에 반영된다
  }

  static void reassign(User user) {
      user = new User("새 객체"); // 복사된 참조값만 바뀌므로 원본에는 반영되지 않는다
  }

  public static void main(String[] args) {
      User user = new User("원본");

      changeField(user);
      System.out.println(user.name); // 변경됨

      reassign(user);
      System.out.println(user.name); // 변경됨  (← "새 객체"가 아니다)
  }
  ```
- 자바가 Call by Value만 채택한 이유
  - 개발자가 메모리 주소를 직접 다루지 못하게 하여, 포인터 연산으로 인한 메모리 오염이나 의도치 않은 원본 변수 변경을 원천적으로 차단하기 위해서다. 이는 GC가 객체의 생명주기를 안전하게 관리할 수 있는 전제이기도 하다.
- Ref.
[그릿 속의 해빗](https://loosie.tistory.com/486),
[뱀귤 블로그](https://bcp0109.tistory.com/360)
<br><br><br>



## 얕은 복사(Shallow Copy)와 깊은 복사(Deep Copy)
- 객체 복사가 필요한 이유
  - 자바에서 객체 변수를 다른 변수에 대입하면 객체 자체가 복사되는 것이 아니라 객체를 가리키는 참조(주소)만 복사된다.
  - 따라서 복사된 변수를 통해 객체의 상태를 변경하면, 원본 변수가 가리키는 객체도 함께 변경되어버리는 문제가 발생할 수 있다. 이를 피하기 위해 객체 자체를 별도로 복제하는 것이 얕은 복사와 깊은 복사이다.
- 얕은 복사(Shallow Copy)
  - 객체의 필드 값을 그대로 복사하되, 필드가 참조 타입(다른 객체에 대한 참조)일 경우에는 그 참조값(주소)만 복사하는 방식이다.
  - 즉 기본 타입 필드는 값 자체가 복사되어 독립적이지만, 참조 타입 필드는 원본과 복사본이 같은 객체를 함께 가리키게 된다.
  - 따라서 복사본에서 참조 타입 필드가 가리키는 객체의 내부 상태를 변경하면, 원본 객체에도 그 변경 사항이 그대로 반영된다.
  - Java의 `Object.clone()` 기본 구현이 얕은 복사에 해당한다.
- 깊은 복사(Deep Copy)
  - 객체의 필드 값을 복사할 때, 참조 타입 필드가 가리키는 객체까지 재귀적으로 새로 생성하여 복사하는 방식이다.
  - 복사본과 원본이 내부의 참조 타입 필드까지 완전히 독립적인 객체를 가지게 되므로, 복사본을 변경해도 원본에는 전혀 영향을 주지 않는다.
  - 자바는 깊은 복사를 언어 차원에서 기본 제공하지 않으므로, 개발자가 직접 참조 타입 필드마다 새로운 객체를 생성하는 로직을 작성하거나, 직렬화(Serialization)를 이용해 객체를 통째로 바이트로 변환했다가 복원하는 방식, 또는 라이브러리(Gson, Jackson 등으로 JSON 변환 후 역변환)를 활용하는 방식 등을 사용한다.
- 예시
  - ``` java
    class Address {
        String city;
        Address(String city) { this.city = city; }
    }

    class Person implements Cloneable {
        String name;
        Address address;

        Person(String name, Address address) {
            this.name = name;
            this.address = address;
        }

        // 얕은 복사
        @Override
        protected Object clone() throws CloneNotSupportedException {
            return super.clone();
        }

        // 깊은 복사
        public Person deepCopy() {
            return new Person(this.name, new Address(this.address.city));
        }
    }
    ```
  - ``` java
    Person original = new Person("Kim", new Address("Seoul"));

    Person shallowCopied = (Person) original.clone();
    shallowCopied.address.city = "Busan";
    System.out.println(original.address.city); // "Busan" - 원본도 함께 변경됨

    Person deepCopied = original.deepCopy();
    deepCopied.address.city = "Incheon";
    System.out.println(original.address.city); // "Busan" - 원본은 영향 없음 (깊은 복사이므로)
    ```
- 언제 깊은 복사가 필요한가?
  - 원본 객체의 상태를 보존해야 하는 상황(예: Undo 기능 구현, 특정 시점의 데이터 스냅샷 보관)에서 복사본을 자유롭게 변경해도 원본에 영향이 없어야 할 때 깊은 복사가 필요하다.
  - 반대로 단순히 참조를 여러 곳에서 공유해도 무방하거나, 필드가 모두 불변(Immutable) 객체로만 구성된 경우에는 얕은 복사만으로도 충분하며 굳이 깊은 복사로 인한 성능 비용을 감수할 필요가 없다.
- Ref.
<br><br><br>



## 블로킹과 논블로킹, 동기와 비동기
- Blocking(블로킹)과 Non-blocking(논블로킹)
  - 블로킹과 논블로킹은 A 함수가 B 함수를 호출했을 때, 제어권을 어떻게 처리하느냐에 따라 달라진다.
  - 블로킹
    - 블로킹은 A 함수가 B 함수를 호출하면, 제어권을 A가 호출한 B 함수에 넘겨준다.
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/a4dd1457-5b09-44b9-bbf9-4962fc82f302)
      - A함수가 B함수를 호출하면 B에게 제어권을 넘긴다.
      - 제어권을 넘겨받은 B는 함수를 실행한다.
      - A는 B에게 제어권을 넘겨주었기 때문에 함수 실행을 잠시 멈춘다.
      - B함수는 실행이 끝나면 자신을 호출한 A에게 제어권을 돌려준다.
  - 논블로킹
    - 논블로킹은 A함수가 B함수를 호출해도 제어권은 그대로 자신이 가지고 있는다.
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/6eebf1c0-99db-4550-a7a8-63827ba5aaa0)
     - A함수가 B함수를 호출하면, B 함수는 실행되지만, 제어권은 A 함수가 그대로 가지고 있는다.
     - A함수는 계속 제어권을 가지고 있기 때문에 B함수를 호출한 이후에도 자신의 코드를 계속 실행한다.
- Synchronous(동기)와 Asynchronous(비동기)
  - 동기와 비동기의 차이는 호출되는 함수의 작업 완료 여부를 신경쓰는지의 여부의 차이이다.
  - 동기
    - 함수 A가 함수 B를 호출한 뒤, 함수 B의 리턴값을 계속 확인하면서 신경쓰는 것이 동기이다.
  - 비동기
    - 함수 A가 함수 B를 호출할 때 콜백 함수를 함께 전달해서, 함수 B의 작업이 완료되면 함께 보낸 콜백 함수를 실행한다.
    - 함수 A는 함수 B를 호출한 후로 함수 B의 작업 완료 여부에는 신경쓰지 않는다.
- 블로킹과 논블로킹, 동기와 비동기
  - Sync-Blocking
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/763a2cbd-eb90-450d-bcf5-d6fa41d5fb0b)
    - 함수 A는 함수 B의 리턴값을 필요로 한다(=동기).
    - 함수 A는 제어권을 함수 B에게 넘겨주고, 함수 B가 실행을 완료하여 리턴값과 제어권을 돌려줄때까지 기다린다(=블로킹).
  - Sync-Nonblocking
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/bbce3cca-c3a9-4e83-a467-6cd981214f87)
    - A 함수는 B 함수를 호출한다. 이 때 A 함수는 B 함수에게 제어권을 주지 않고, 자신의 코드를 계속 실행한다(=논블로킹).
    - A 함수는 B 함수의 리턴값이 필요하기 때문에, 중간중간 B 함수에게 함수 실행을 완료했는지 물어본다(=동기).
  - Async-Nonblocking
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/550cec44-39f8-42fb-a7ea-bb273f66288d)
    - A 함수는 B 함수를 호출한다. 이 때 제어권을 B 함수에 주지 않고, 자신이 계속 가지고 있는다.(=논블로킹)
    - A 함수는 B 함수를 호출한 이후에도 멈추지 않고 자신의 코드를 계속 실행한다.
    - B 함수는 자신의 작업이 끝나면 A 함수가 준 콜백 함수를 실행한다(=비동기).
  - Async-blocking
    - ![image](https://github.com/1992choi/today-i-learned/assets/27760576/94018b89-dc17-4b48-bf74-35e08462fd47)
    - 거의 사용되지 않는 방식이다.
    - A 함수는 B 함수의 리턴값에 신경쓰지 않고, 콜백함수를 보낸다(비동기).
    - B 함수의 작업에 관심없음에도 불구하고, A 함수는 B 함수에게 제어권을 넘긴다(블로킹).
    - 비동기이지만 A 함수는 제어권을 넘겨줬기 때문에 B 함수의 작업이 끝날 때까지 기다려야 한다.
- Ref.
[유진](https://velog.io/@nittre/%EB%B8%94%EB%A1%9C%ED%82%B9-Vs.-%EB%85%BC%EB%B8%94%EB%A1%9C%ED%82%B9-%EB%8F%99%EA%B8%B0-Vs.-%EB%B9%84%EB%8F%99%EA%B8%B0)
<br><br><br>



## 자바 어노테이션(Annotation)
- 어노테이션이란?
  - 자바에서 어노테이션은 사전적 의미로 주석이라는 뜻을 가지고 있다.
  - 자바에서 어노테이션은 소스코드에 추가해서 사용할 수 있는 메타 데이터의 일종이다.
  - 어노테이션은 보통 골뱅이(@) 기호를 앞에 붙여서 사용하며, JDK1.5 버전 이상부터 사용 가능하다.
- 어노테이션의 역할
  - 코드에 대한 문서화 기능을 제공한다.
  - 컴파일러에게 정보를 제공한다.
  - 런타임 시 동작을 제어한다.
  - 코드 생성을 위한 정보를 제공한다.
- 어노테이션의 종류
  - 어노테이션은 크게 Built-in 어노테이션, Meta 어노테이션, Custom 어노테이션으로 나뉜다.
  - Built-in 어노테이션
    - 이미 JAVA에 내장되어있는 컴파일러를 위한 어노테이션이다.
      - @Override
        - 메서드 앞에 붙임으로서 현재 메서드가 수퍼클래스의 메서드를 재정의 했음을 컴파일러에게 명시하고, 재정의 시 메서드명의 오탈자를 막아준다.
      - @Deprecated
        - 더 이상 사용하지 말아야 할 메서드를 표시한다.
      - @SuppressWarnings
        - 컴파일러가 주는 경고 메세지를 프로그래머가 의도적으로 무시하고자 할 때 사용한다.
        - 개발자가 경고 내용을 알고 있다는 가정하에 컴파일 로그로 인하여 지저분해진 로그에서 중요한 로그를 놓칠 수 있기에 사용하기도 한다.
      - @FunctionalInterface
        - 컴파일러에게 함수형 인터페이스라는 것을 알려 입력 실수를 방지한다.
      - ※ @NonNull은 java.lang 표준(JDK 내장) 어노테이션이 아니라 Lombok, Spring(org.springframework.lang.NonNull), JSR-305(javax.annotation) 등 외부 라이브러리에서 제공하는 어노테이션이다. 참고로 파라미터로 Null을 넣지 못하게 경고하는 의미로 사용되며, 라이브러리에 따라 IDE나 정적 분석 도구가 경고를 표시해준다.
  - Meta 어노테이션
    - 어노테이션 정의시에 사용되는 어노테이션으로 어노테이션을 위한 어노테이션이라고 할 수 있다.
      - @Target
        - 어노테이션이 적용되는 대상을 지정한다.
        - 여러 대상을 지정해야 할 때 { }로 묶어서 사용한다.
        - 클래스, 필드, 생성자, 메서드 등 적용 대상을 지정할 수 있다.
      - @Retention
        - 어노테이션의 유지기간(라이프사이클)을 지정하기 위해 사용한다.
        - 3가지 정책이 존재한다.
          - SOURCE
            - 소스파일에만 존재하는 어노테이션.
            - 컴파일 타임에 컴파일러에 의해 삭제된다.
          - CLASS
            - 클래스 파일에는 존재하지만, 실질적으로 런타임까지 유지되진 않는다.
            - 클래스 파일에는 포함되지만, 런타임 전 사라지기 때문에 리플렉션으로 어노테이션을 참조 할 수 없다.
            - 정책의 default 값이다.
          - RUNTIME
            - 클래스 파일에 존재하며, 런타임의 종료 시점까지 유지된다.
      - @Documented
        - 어노테이션에 대한 정보가 javadoc으로 작성한 문서에 포함 되도록 할 때 사용하는 어노테이션.
      - @Inherited
        - 어노테이션을 자식 클래스에게도 붙이기 위해(상속) 사용하는 어노테이션.
        - 해당 어노테이션을 부모클래스에 붙이면 자식클래스에서도 이 어노테이션이 붙은 것과 같이 인식된다.
  - Custom 어노테이션
    - 사용자가 개발의 편의를 위해 정의하는 어노테이션이다.
    - 어노테이션은 특별한 종류의 인터페이스이며, 일반 인터페이스와 타입 구분을 위해 @를 앞에 붙여 선언한다.
    - ``` java
      @Target(ElementType.TYPE)
      @Retention(RetentionPolicy.RUNTIME)
      @Documented
      public @interface MyAnnotation {
          String value() default "";
      }
      ```
- Ref.
[algml0703](https://mihee0703.tistory.com/207),
[A6K 개발노트](https://hbase.tistory.com/169),
[eia51.log](https://velog.io/@eia51/Annotation-%EC%99%84%EC%A0%84-%EC%A0%95%EB%B3%B5%EA%B8%B0)
<br><br><br>



## 상속과 합성
- 상속(Inheritance)과 합성(Composition)
  - 상속과 합성은 객체지향 프로그래밍에서 가장 널리 사용되는 코드 재사용 기법이다.
  - 상속
    - 상속이란 부모 클래스의 기능을 자식 클래스에서 재사용할 수 있도록 물려주는 것을 말한다.
    - 코드의 중복을 줄이고, 재사용성을 높이기 위해 자바에서 사용하는 기능이다.
    - is-a 관계
  - 합성
    - 합성이란 기능을 가진 객체 여러개를 묶어서 조합한 것을 말한다.
    - 상속에 의해 코드를 재사용하는 것 대신, 객체의 기능을 호출하는 방식을 통해 코드를 재사용하는 것이다.
    - has-a 관계
- 상속의 문제점
  - 결합도가 높아짐
    - 부모 클래스와 자식 클래스의 관계가 컴파일 시점에 결정되어 결합도가 높아진다.
  - 불필요한 기능 상속
    - 부모 클래스에 메서드를 추가했을 때, 자식 클래스에는 적합하지 않는 메서드가 상속되는 문제가 발생할 수 있다.
  - 부모 클래스의 기능 변경에 의한 자식 클래스의 영향도
    - 부모 클래스의 기능을 자식 클래스에서 그대로 사용하고 있는 경우, 부모의 기능이 변경되면 자식 클래스에도 영향을 미친다.
    - 부모 클래스의 메서드를 재정의하였는데 해당 메서드의 매개변수나 리턴타입이 변경된 경우, 자식 클래스에서 대응하여 변경을 해줘야한다.
  - 단일 상속의 한계
    - 자바에서는 클래스 다중 상속을 허용하지 않는다.
    - 만약 이미 상속 중인데 추가 상속이 필요하다면, 클래스를 다시 나누어서 구성해야하는데 결국 클래스 폭발로 이어지게 된다.
- 합성을 사용해야하는 이유
  - 상속 관계는 변경이 불가능하지만(컴파일 타임), 합성 관계는 실행 시점에 동적으로 변경할 수 있다(런타임).
  - 구현에 대한 의존성을 인터페이스에 대한 의존성으로 변경하여 결합도를 낮출 수 있다.
  - 단일 상속 문제가 해소된다.
- Ref.
[Manta Ray's](https://mantaray.tistory.com/69)
<br><br><br>



## synchronized 키워드와 모니터 락
- synchronized란?
  - 자바에서 임계 영역(Critical Section)에 하나의 스레드만 접근할 수 있도록 보장해주는 동기화 키워드이다.
  - 메서드 전체 또는 특정 코드 블록에 적용할 수 있다.
- 모니터 락(Monitor Lock)
  - 자바의 모든 객체는 내부적으로 모니터(Monitor)라는 동기화 도구를 하나씩 가지고 있다.
  - synchronized가 적용된 영역에 스레드가 진입하려면 해당 객체의 모니터 락을 획득해야 하며, 이미 다른 스레드가 락을 보유하고 있다면 락이 반납될 때까지 대기(Blocked)한다.
  - 락을 보유한 스레드가 synchronized 블록/메서드를 빠져나가면 자동으로 락이 반납된다.
- 적용 방식
  - 인스턴스 메서드에 적용
    - `public synchronized void method() { ... }`
    - 해당 인스턴스(this) 객체의 모니터 락을 사용한다. 인스턴스가 다르면 서로 다른 락이므로 동시에 접근할 수 있다.
  - 정적(static) 메서드에 적용
    - `public static synchronized void method() { ... }`
    - 인스턴스가 아닌 클래스(Class 객체) 자체의 모니터 락을 사용한다. 따라서 인스턴스가 여러 개여도 하나의 락을 공유한다.
  - 특정 블록에 적용
    - `synchronized (lockObject) { ... }`
    - 메서드 전체가 아닌 필요한 코드 블록만 동기화하여, 락이 걸리는 범위를 최소화할 수 있다.
- synchronized의 특징
  - synchronized는 상호 배제(Mutual Exclusion)뿐만 아니라, 락을 해제하는 시점에 변경된 값을 메인 메모리에 반영하고, 락을 획득하는 시점에 메인 메모리의 최신 값을 읽어오도록 보장하기 때문에 가시성(Visibility) 문제도 함께 해결해준다.
  - 하지만 락을 획득하지 못한 스레드는 계속 대기해야 하므로, 과도하게 사용할 경우 성능 저하나 데드락의 원인이 될 수 있다.
- Ref.
<br><br><br>



## Optional
- Optional이란?
  - Java 8부터 제공되는 클래스로, null이 될 수 있는 값을 감싸는 컨테이너 객체이다.
  - null을 직접 다루면서 발생하는 NullPointerException을 방지하고, 값이 없을 수 있다는 것을 코드(메서드 반환 타입)로 명시적으로 표현하기 위해 사용한다.
- 주요 메서드
  - `Optional.of(value)` : 값이 확실히 null이 아닐 때 Optional 객체를 생성한다. null을 전달하면 NullPointerException이 발생한다.
  - `Optional.ofNullable(value)` : 값이 null일 수도 있을 때 사용하며, null이면 빈 Optional을 생성한다.
  - `Optional.empty()` : 빈 Optional 객체를 생성한다.
  - `isPresent()` / `isEmpty()` : 값이 존재하는지 / 존재하지 않는지 여부를 반환한다.
  - `get()` : 값을 꺼내며, 값이 없을 경우 NoSuchElementException이 발생한다.
  - `orElse(default)` : 값이 없을 경우 기본값을 반환한다.
  - `orElseGet(Supplier)` : 값이 없을 경우 Supplier를 통해 대체값을 생성해서 반환한다. (orElse와 달리 값이 존재하면 Supplier가 실행되지 않는다.)
  - `orElseThrow(Supplier)` : 값이 없을 경우 지정한 예외를 발생시킨다.
  - `map(Function)` / `filter(Predicate)` : 값이 존재할 때만 함수를 적용하여 새로운 Optional을 반환한다.
- 예제코드
  ``` java
  Optional<String> optional = Optional.ofNullable(findNameById(1L));

  String name = optional
          .filter(n -> !n.isBlank())
          .map(String::toUpperCase)
          .orElseThrow(() -> new IllegalArgumentException("이름이 존재하지 않습니다."));
  ```
- 사용 시 주의사항
  - Optional은 메서드의 반환값으로 사용하기 위해 설계된 것으로, 필드나 메서드의 파라미터 타입으로 사용하는 것은 권장되지 않는다.
  - get()으로 값을 꺼내기 전에는 반드시 isPresent() 등으로 값의 존재 여부를 확인해야 하며, 그렇지 않으면 null 체크를 Optional 체크로 바꾼 것에 불과하다.
  - Optional 필드를 직렬화(Serializable)할 경우 문제가 발생할 수 있어 권장되지 않는다.
- Ref.
<br><br><br>



## ExecutorService와 스레드 풀
- 스레드 풀(Thread Pool)이 필요한 이유
  - 스레드는 생성하고 소멸시키는 데 상당한 비용(운영체제 자원 할당, 컨텍스트 스위칭 등)이 발생한다.
  - 요청이 들어올 때마다 매번 새로운 스레드를 생성한다면, 대량의 요청이 몰릴 경우 스레드 생성 비용으로 인해 성능이 저하되고, 무분별하게 생성된 스레드가 시스템 자원을 고갈시켜 OutOfMemoryError로 이어질 수 있다.
  - 스레드 풀은 미리 일정 개수의 스레드를 생성해두고 재사용함으로써, 매번 스레드를 생성/소멸하는 비용을 줄이고 동시에 실행되는 스레드 수를 제한하여 시스템 자원을 보호한다.
- ExecutorService란?
  - 자바에서 스레드 풀을 생성하고 관리할 수 있도록 제공하는 인터페이스로, `java.util.concurrent` 패키지에 포함되어 있다.
  - 작업을 스레드 생성/실행 방법과 분리하여, 개발자는 `Runnable`이나 `Callable` 형태로 작업을 제출(submit)하기만 하면 되고, 실제 스레드 관리는 ExecutorService가 담당한다.
- Executors가 제공하는 주요 스레드 풀 종류
  - `newFixedThreadPool(int n)` : 고정된 개수(n개)의 스레드로 구성된 풀. 스레드 수가 고정되어 있어 부하가 일정한 서버 애플리케이션에 적합하다.
  - `newCachedThreadPool()` : 필요할 때마다 스레드를 생성하고, 60초 이상 유휴 상태인 스레드는 회수하는 풀. 짧은 비동기 작업이 많을 때 적합하지만, 대량의 요청이 몰리면 스레드가 무한정 늘어날 수 있다.
  - `newSingleThreadExecutor()` : 단 하나의 스레드로 작업을 순차적으로 처리하는 풀. 작업의 실행 순서 보장이 필요할 때 사용한다.
  - `newScheduledThreadPool(int n)` : 지연 실행이나 주기적인 실행이 필요한 작업을 처리하는 풀.
  - 다만 `Executors`의 팩토리 메서드들은 내부적으로 무제한 큐(`LinkedBlockingQueue`)를 사용하는 경우가 많아, 대량의 작업이 몰리면 큐에 작업이 계속 쌓여 메모리를 과도하게 사용할 위험이 있다. 이 때문에 실무에서는 `ThreadPoolExecutor`를 직접 생성해 큐 용량과 거부 정책(RejectedExecutionHandler)을 명시적으로 제어하는 것이 권장된다.
- ThreadPoolExecutor의 핵심 파라미터
  - `corePoolSize` : 스레드 풀에서 기본적으로 유지하는 스레드 수.
  - `maximumPoolSize` : 스레드 풀이 늘어날 수 있는 최대 스레드 수.
  - `keepAliveTime` : corePoolSize를 초과하여 생성된 유휴 스레드가 종료되기까지 대기하는 시간.
  - `workQueue` : 스레드가 모두 작업 중일 때, 대기 중인 작업을 저장하는 큐.
  - `RejectedExecutionHandler` : 큐도 가득 차고 maximumPoolSize만큼 스레드도 모두 사용 중일 때, 새로운 작업을 어떻게 처리할지 결정하는 정책이다. (예: 예외 발생, 호출한 스레드에서 직접 실행, 가장 오래된 작업 폐기 등)
- 사용 예시
  - ``` java
    ExecutorService executorService = Executors.newFixedThreadPool(4);

    executorService.submit(() -> {
        System.out.println("작업 실행: " + Thread.currentThread().getName());
    });

    executorService.shutdown(); // 진행 중인 작업은 마무리하고, 새로운 작업은 받지 않는다.
    ```
  - `shutdown()`은 이미 제출된 작업은 완료될 때까지 기다리지만, `shutdownNow()`는 실행 중인 작업을 즉시 중단시키려 시도하고 아직 시작하지 않은 작업 목록을 반환한다.
- CompletableFuture와의 관계
  - `CompletableFuture.supplyAsync()`, `thenApplyAsync()` 등 Async가 붙은 메서드에 별도의 Executor를 지정하지 않으면, 기본적으로 `ForkJoinPool.commonPool()`을 공유해서 사용한다.
  - 여러 비동기 작업이 하나의 공용 스레드 풀을 함께 사용하면, 하나의 무거운 작업이 다른 작업의 처리를 지연시킬 수 있으므로 운영 환경에서는 용도에 맞는 별도의 ExecutorService를 만들어 명시적으로 전달하는 것이 권장된다.
- Ref.
<br><br><br>



## CompletableFuture
- CompletableFuture란?
  - Java 8부터 제공되는 비동기 프로그래밍을 위한 클래스로, 기존 Future의 한계를 보완한 클래스이다.
  - 비동기 작업의 결과를 조합하거나, 작업이 완료되었을 때 후속 작업을 연결(콜백)할 수 있다.
- 기존 Future와의 차이
  - Future는 비동기 작업의 결과를 가져오려면 get()을 호출해서 블로킹 방식으로 기다려야 하며, 작업 완료 시 콜백을 등록하거나 여러 비동기 작업을 조합하는 기능을 제공하지 않는다.
  - CompletableFuture는 작업이 완료되었을 때 실행할 콜백을 등록할 수 있고(non-blocking), 여러 비동기 작업을 순차적으로 연결하거나 병렬로 조합하는 것이 가능하다.
- 주요 메서드
  - `supplyAsync(Supplier)` : 반환값이 있는 비동기 작업을 실행한다.
  - `runAsync(Runnable)` : 반환값이 없는 비동기 작업을 실행한다.
  - `thenApply(Function)` : 이전 작업의 결과를 받아 변환한 값을 반환한다. (동기적으로 이어붙임, 콜백 스레드에서 실행)
  - `thenAccept(Consumer)` : 이전 작업의 결과를 받아 소비만 하고 값을 반환하지 않는다.
  - `thenCompose(Function)` : 이전 작업의 결과를 이용해 또 다른 CompletableFuture를 반환하는 작업을 이어붙인다. (flatMap과 유사)
  - `thenCombine(CompletableFuture, BiFunction)` : 서로 독립적인 두 개의 비동기 작업 결과를 조합한다.
  - `exceptionally(Function)` : 작업 도중 예외가 발생했을 때 처리할 로직을 등록한다.
  - `join()` : 결과를 기다렸다가 반환한다. (get()과 달리 체크 예외를 던지지 않고 CompletionException으로 래핑해서 던진다.)
- 예제코드
  ``` java
  CompletableFuture<String> future = CompletableFuture
          .supplyAsync(() -> "Hello")
          .thenApply(s -> s + " World")
          .exceptionally(ex -> "Error: " + ex.getMessage());

  System.out.println(future.join()); // Hello World
  ```
- 스레드 풀
  - Async가 붙지 않은 메서드(thenApply 등)는 기본적으로 이전 단계를 실행한 스레드에서 그대로 실행된다.
  - Async가 붙은 메서드(thenApplyAsync 등)는 별도의 스레드(기본적으로 ForkJoinPool.commonPool())에서 실행되며, Executor를 직접 지정할 수도 있다.
- Ref.
<br><br><br>



## Enum(열거형)
- Enum이란?
  - 서로 관련 있는 상수(constant)들의 집합을 하나의 타입으로 정의할 수 있는 특수한 클래스이다. `enum` 키워드로 선언한다.
  - 내부적으로는 컴파일 시점에 `java.lang.Enum`을 상속하는 클래스로 변환되며, 각 열거 상수는 해당 Enum 타입의 유일한 인스턴스(싱글톤)이다.
- 일반 상수(static final int)와의 차이
  - 단순 int 상수는 타입 안전성이 없어, 전혀 다른 의미를 가진 정수값을 실수로 전달해도 컴파일 에러가 발생하지 않는다.
  - Enum은 하나의 타입으로 취급되기 때문에, 정의되지 않은 값은 할당할 수 없어 컴파일 시점에 오류를 잡을 수 있다(타입 안전성, Type-Safety).
- 예제코드
  ``` java
  public enum DayOfWeek {
      MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
  }

  DayOfWeek day = DayOfWeek.MONDAY;

  switch (day) {
      case MONDAY -> System.out.println("월요일");
      default -> System.out.println("기타 요일");
  }
  ```
- 필드와 메서드를 가지는 Enum
  - Enum도 일반 클래스처럼 필드, 생성자, 메서드를 가질 수 있으며, 상수마다 필드 값을 다르게 초기화할 수 있다.
  - ``` java
    public enum Fruit {
        APPLE(1000), BANANA(2000);

        private final int price;

        Fruit(int price) {
            this.price = price;
        }

        public int getPrice() {
            return price;
        }
    }
    ```
  - 상수마다 다른 동작이 필요하다면, 추상 메서드를 선언하고 각 상수에서 이를 구현하는 방식(Constant-Specific Method Implementation)으로도 사용할 수 있다.
- 주요 메서드
  - `values()` : 정의된 모든 상수를 배열로 반환한다.
  - `valueOf(String)` : 문자열과 일치하는 상수를 반환하며, 일치하는 상수가 없으면 IllegalArgumentException이 발생한다.
  - `ordinal()` : 상수가 정의된 순서(0부터 시작)를 반환한다.
  - `name()` : 상수의 이름을 문자열로 반환한다.
- EnumMap과 EnumSet
  - 일반 HashMap/HashSet 대신 Enum 전용으로 제공되는 컬렉션으로, 내부적으로 배열을 사용하기 때문에 성능과 메모리 효율이 더 좋다.
- Ref.
<br><br><br>



## 불변 객체(Immutable Object)
- 불변 객체란?
  - 객체가 생성된 이후에는 내부 상태(필드 값)를 변경할 수 없는 객체를 의미한다. 값을 바꾸려면 기존 객체를 수정하는 것이 아니라, 변경된 값을 가진 새로운 객체를 생성해야 한다.
  - String, Integer 등 Wrapper 클래스, LocalDate/LocalDateTime 등이 대표적인 불변 객체이다.
- 불변 객체를 만드는 방법
  - 클래스를 `final`로 선언하여 상속을 막는다. (하위 클래스에서 가변 동작을 추가하는 것을 방지)
  - 모든 필드를 `private final`로 선언한다.
  - Setter를 제공하지 않고, 값 변경이 필요한 경우 변경된 값을 가진 새로운 객체를 반환하는 메서드를 제공한다.
  - 필드가 배열이나 컬렉션, 다른 가변 객체를 참조한다면, 생성자와 Getter에서 방어적 복사(Defensive Copy)를 수행해 외부에서 내부 상태를 변경할 수 없도록 한다.
- 예제코드
  ``` java
  public final class Point {
      private final int x;
      private final int y;

      public Point(int x, int y) {
          this.x = x;
          this.y = y;
      }

      public Point withX(int newX) { // 값 변경이 필요하면 새 객체를 반환
          return new Point(newX, this.y);
      }
  }
  ```
- 불변 객체의 장점
  - Thread-Safe : 상태가 변하지 않으므로 여러 스레드가 동시에 접근해도 별도의 동기화 없이 안전하게 공유할 수 있다.
  - 예측 가능성 : 객체가 생성된 이후 상태가 바뀌지 않으므로, 어디서 값이 바뀌었는지 추적할 필요가 없어 디버깅이 쉽다.
  - 캐싱과 재사용에 유리하며, HashMap의 key처럼 값이 바뀌면 안 되는 용도로도 안전하게 사용할 수 있다.
  - 실패 원자성(Failure Atomicity) : 생성 중 예외가 발생해도 기존 객체 상태에는 영향이 없어 일관성이 깨지지 않는다.
- 단점
  - 값이 바뀔 때마다 새로운 객체를 생성해야 하므로, 변경이 매우 빈번한 경우에는 메모리 사용량과 GC 부담이 늘어날 수 있다.
- Ref.
<br><br><br>



## 중첩 클래스와 내부 클래스(Nested Class, Inner Class)
- 중첩 클래스(Nested Class)란?
  - 클래스 내부에 선언된 클래스를 의미하며, 관련된 클래스를 논리적으로 그룹화하고 캡슐화를 강화하기 위해 사용한다.
  - 정적 여부에 따라 static nested class와 (non-static) inner class로 나뉜다.
- 정적 중첩 클래스(Static Nested Class)
  - `static` 키워드가 붙은 중첩 클래스로, 외부 클래스의 인스턴스 없이도 생성할 수 있다. (`Outer.Inner`)
  - 외부 클래스의 인스턴스 멤버에는 접근할 수 없고, static 멤버에만 접근할 수 있다.
  - 예: `Map.Entry`, 빌더 패턴에서 사용하는 정적 Builder 클래스 등.
- 내부 클래스(Inner Class)
  - static이 붙지 않은 중첩 클래스로, 바깥 클래스의 인스턴스에 종속된다. 내부 클래스를 생성하려면 먼저 바깥 클래스의 인스턴스가 필요하다. (`outer.new Inner()`)
  - 바깥 클래스의 인스턴스 멤버(필드, 메서드)에 자유롭게 접근할 수 있는데, 내부적으로 바깥 인스턴스에 대한 참조를 암묵적으로 가지고 있기 때문이다.
  - 이 암묵적 참조 때문에 내부 클래스 인스턴스가 바깥 클래스 인스턴스보다 오래 살아있으면 메모리 누수로 이어질 수 있다.
- 지역 클래스(Local Class)
  - 메서드나 블록 내부에서 선언되는 클래스로, 선언된 블록 안에서만 사용할 수 있다.
- 익명 클래스(Anonymous Class)
  - 이름 없이 클래스를 선언하면서 동시에 인스턴스를 생성하는 방식으로, 주로 인터페이스나 추상 클래스를 즉석에서 구현할 때 사용한다.
  - ``` java
    Runnable runnable = new Runnable() {
        @Override
        public void run() {
            System.out.println("실행");
        }
    };
    ```
  - Java 8 이후로는 함수형 인터페이스를 구현하는 익명 클래스는 람다식으로 대체되는 경우가 많다.
- Ref.
<br><br><br>



## Comparable과 Comparator
- Comparable이란?
  - 객체 자신의 기본적인 정렬 기준(자연 순서, Natural Ordering)을 정의하기 위한 인터페이스로, `compareTo(T o)` 메서드를 구현한다.
  - 정렬 기준을 클래스 자체에 구현하므로, 하나의 클래스는 하나의 정렬 기준만 가질 수 있다.
  - ``` java
    public class Member implements Comparable<Member> {
        private int age;

        @Override
        public int compareTo(Member other) {
            return Integer.compare(this.age, other.age); // 나이 기준 오름차순
        }
    }
    ```
- Comparator란?
  - 클래스 외부에서 별도의 정렬 기준을 정의하기 위한 인터페이스로, `compare(T o1, T o2)` 메서드를 구현한다.
  - 하나의 클래스에 대해 여러 가지 정렬 기준을 자유롭게 만들어 상황에 맞게 사용할 수 있다.
  - ``` java
    Comparator<Member> byName = Comparator.comparing(Member::getName);
    Comparator<Member> byAgeDesc = Comparator.comparing(Member::getAge).reversed();
    Comparator<Member> byAgeThenName = Comparator.comparing(Member::getAge).thenComparing(Member::getName);

    members.sort(byAgeThenName);
    ```
- compareTo / compare의 반환값
  - 음수 : 첫 번째 객체가 더 작음 / 0 : 같음 / 양수 : 첫 번째 객체가 더 큼. 반환값의 절대적인 크기는 의미가 없고 부호만 의미를 가진다.
- Comparable vs Comparator
  - Comparable은 `java.lang` 패키지, Comparator는 `java.util` 패키지에 속한다.
  - Comparable은 정렬 기준을 클래스 내부에 직접 구현해야 하므로 이미 작성된 클래스(외부 라이브러리 클래스 등)에는 적용하기 어렵지만, Comparator는 외부에서 정의하므로 기존 클래스에도 자유롭게 다양한 정렬 기준을 적용할 수 있다.
- Ref.
<br><br><br>



## 제네릭의 타입 소거(Type Erasure)와 와일드카드
- 타입 소거(Type Erasure)란?
  - 제네릭은 컴파일 시점에만 타입 검사를 수행하고, 컴파일이 끝나면 바이트코드에서는 제네릭 타입 정보가 제거(소거)되어 raw type으로 변환된다.
  - 예를 들어 `List<String>`과 `List<Integer>`는 컴파일 후에는 모두 `List`로 동일하게 처리되며, 런타임에는 어떤 타입으로 선언되었는지 알 수 없다.
  - 자바 5 이전부터 존재하던 코드(제네릭이 없던 레거시 코드)와의 하위 호환성을 유지하기 위해 이런 방식으로 설계되었다.
- 타입 소거로 인한 제약
  - 런타임에 타입 정보가 없으므로 `new T()`처럼 제네릭 타입 파라미터로 인스턴스를 직접 생성할 수 없고, `instanceof T` 같은 검사도 할 수 없다.
  - 제네릭 타입의 배열(`new T[10]`)도 직접 생성할 수 없다.
- 와일드카드(Wildcard)란?
  - 제네릭 타입 파라미터의 구체적인 타입을 알 수 없거나, 특정 범위의 타입을 허용하고 싶을 때 `?`를 사용하는 문법이다.
- Upper Bounded Wildcard (`? extends T`)
  - T 또는 T의 하위 타입만 허용한다. 해당 타입의 값을 꺼내서 사용(읽기, Producer)하는 데 적합하다.
  - 리스트에 값을 추가(쓰기)하는 것은 제한되는데, 실제로 어떤 하위 타입이 들어 있는지 알 수 없어 타입 안전성이 깨질 수 있기 때문이다.
- Lower Bounded Wildcard (`? super T`)
  - T 또는 T의 상위 타입만 허용한다. 해당 타입의 값을 리스트에 추가(쓰기, Consumer)하는 데 적합하다.
- PECS 원칙(Producer-Extends, Consumer-Super)
  - 데이터를 꺼내서 사용(생산자 역할)한다면 `extends`를, 데이터를 넣는(소비자 역할) 용도라면 `super`를 사용하라는 가이드라인이다.
  - ``` java
    void copy(List<? extends Number> src, List<? super Number> dest) {
        for (Number n : src) { // src는 읽기(Producer)만 가능
            dest.add(n);       // dest는 쓰기(Consumer)만 가능
        }
    }
    ```
- Ref.
<br><br><br>



## 자바 컴파일 과정과 클래스 로더(Class Loader)
- 자바 프로그램 실행 과정
  - 1. 개발자가 작성한 `.java` 소스 파일을 `javac` 컴파일러가 컴파일하여, JVM이 이해할 수 있는 바이트코드(`.class` 파일)로 변환한다.
  - 2. 클래스 로더가 `.class` 파일을 읽어 JVM의 메모리(Runtime Data Area)에 적재한다.
  - 3. 실행 엔진(Execution Engine)이 적재된 바이트코드를 인터프리터 또는 JIT 컴파일러를 통해 실제 기계어로 변환하여 실행한다.
- 클래스 로더(Class Loader)의 종류
  - Bootstrap Class Loader : JVM 구동 시 가장 먼저 동작하며, `java.lang` 등 JDK의 핵심 클래스를 로딩한다. 네이티브 코드로 구현되어 있다.
  - Platform(Extension) Class Loader : 확장 라이브러리를 로딩한다.
  - Application(System) Class Loader : 애플리케이션의 classpath에 있는 클래스를 로딩한다. 개발자가 작성한 대부분의 클래스는 이 로더가 담당한다.
  - 사용자 정의 클래스 로더 : `ClassLoader`를 상속해 직접 구현할 수 있으며, 특정 경로나 네트워크에서 클래스를 동적으로 로딩할 때 사용한다. (예: 플러그인 시스템, Tomcat의 웹 애플리케이션별 클래스 로더)
- 클래스 로더 위임 모델(Parent Delegation Model)
  - 클래스 로더가 클래스를 로딩할 때, 먼저 자신이 직접 로딩하지 않고 부모 클래스 로더에게 위임하여 부모가 먼저 로딩을 시도하고, 부모가 찾지 못한 경우에만 자신이 로딩하는 방식이다.
  - 이 방식을 통해 `java.lang.String` 같은 핵심 클래스를 사용자가 임의로 재정의해서 덮어쓰는 것을 방지하여 보안성과 일관성을 확보할 수 있다.
- 클래스 로딩 단계
  - Loading : 클래스 파일을 읽어 메모리에 적재한다.
  - Linking : Verify(바이트코드 유효성 검증) → Prepare(static 변수를 위한 메모리 할당 및 기본값 초기화) → Resolve(심볼릭 레퍼런스를 실제 메모리 참조로 변환, 선택적) 단계로 구성된다.
  - Initialization : static 변수에 실제 값을 할당하고, static 초기화 블록을 실행한다.
  - 클래스는 처음 실제로 사용되는 시점에 로딩되는 지연 로딩(Lazy Loading) 방식을 따른다.
- Ref.
<br><br><br>



## 참조 유형(Strong, Soft, Weak, Phantom)과 메모리 누수
- 강한 참조(Strong Reference)
  - 일반적으로 사용하는 참조 방식이다. (`Object obj = new Object();`) 해당 객체를 가리키는 강한 참조가 하나라도 남아있으면, GC는 절대 해당 객체를 수거하지 않는다.
- 소프트 참조(Soft Reference)
  - `SoftReference`로 감싼 객체는, 강한 참조가 없어진 이후에도 메모리가 충분하면 바로 수거되지 않고 유지된다. 메모리가 부족해지는 시점에 GC가 회수 대상으로 삼는다.
  - 캐시처럼 "가능하면 유지하되, 메모리가 부족하면 비워도 되는" 용도에 적합하다.
- 약한 참조(Weak Reference)
  - `WeakReference`로 감싼 객체는, 강한 참조가 없어지면 다음 GC 사이클에서 메모리 상태와 무관하게 바로 수거 대상이 된다.
  - `WeakHashMap`은 key를 약한 참조로 보관하여, 외부에서 key를 더 이상 참조하지 않으면 해당 엔트리가 자동으로 제거된다.
- 팬텀 참조(Phantom Reference)
  - `PhantomReference`로 감싼 객체는 GC가 "수거해도 된다"고 판단한 이후에도 메모리에서 바로 제거되지 않고 큐에 등록되며, `get()`은 항상 null을 반환한다. 객체가 실제로 사라지기 직전 시점을 알 수 있어 자원 정리 용도로 쓰인다.
  - 과거에는 이 자리에서 `finalize()`가 함께 언급되었지만, `finalize()`는 호출 시점을 보장할 수 없고 성능·보안 문제가 있어 Java 9에서 deprecated, Java 18에서 제거 예정(deprecated for removal)으로 지정되었다. 현재는 `try-with-resources`나 `java.lang.ref.Cleaner`를 사용하는 것이 권장된다.
  - 객체가 실제로 메모리에서 제거되기 직전에 추가적인 정리 작업(리소스 해제 등)을 수행하기 위해 `ReferenceQueue`와 함께 사용된다.
- 자바에서 메모리 누수가 발생하는 대표적인 사례
  - Static 컬렉션에 객체를 계속 추가만 하고 제거하지 않는 경우 : static 필드는 애플리케이션 종료 전까지 GC Root로 간주되어, 참조된 객체가 계속 수거되지 않는다.
  - ThreadLocal을 사용 후 `remove()`하지 않는 경우 : 특히 스레드 풀 환경에서는 스레드가 재사용되므로, 이전 요청에서 설정한 값이 계속 남아 메모리를 차지하거나 다음 요청에 영향을 줄 수 있다.
  - 리스너, 콜백 등을 등록만 하고 해제하지 않는 경우 : 등록된 객체를 외부에서 계속 강한 참조로 들고 있어 GC가 수거하지 못한다.
  - 이런 상황에서 WeakReference(또는 WeakHashMap)를 활용하면, 외부에서 더 이상 사용하지 않는 객체가 자동으로 GC 대상이 되도록 할 수 있다.
- Ref.
<br><br><br>



## java.util.concurrent와 원자적 연산(Atomic, CAS)
- java.util.concurrent 패키지 개요
  - 멀티스레드 환경에서 안전하고 효율적으로 동시성을 다루기 위해 Java 5부터 제공되는 패키지이다.
  - 동시성 컬렉션(ConcurrentHashMap, CopyOnWriteArrayList 등), 원자적 변수(Atomic 클래스), 명시적 락(ReentrantLock 등), 동기화 도구(CountDownLatch, Semaphore 등), 실행 프레임워크(ExecutorService)를 포함한다.
- CAS(Compare-And-Swap)란?
  - "현재 메모리의 값이 내가 예상한 값(expected)과 같다면, 새로운 값(new)으로 교체한다"는 동작을 하나의 원자적인 CPU 명령어로 수행하는 방식이다.
  - synchronized처럼 락을 걸어 다른 스레드를 블로킹하는 대신, 값을 비교하고 교체하는 과정이 실패하면 재시도하는 방식(낙관적 락, Optimistic Lock)으로 동작해 락 없이도(Lock-Free) 동시성을 보장할 수 있다.
- Atomic 클래스
  - `AtomicInteger`, `AtomicLong`, `AtomicReference` 등은 내부적으로 CAS 연산을 이용해 해당 값에 대한 연산(증가, 비교 후 교체 등)의 원자성을 보장한다.
  - ``` java
    AtomicInteger counter = new AtomicInteger(0);

    counter.incrementAndGet();      // 원자적으로 1 증가 후 값 반환
    counter.compareAndSet(1, 10);   // 현재 값이 1이면 10으로 교체
    ```
  - synchronized를 사용한 동기화보다 가벼운 경우가 많은데, 스레드가 대기(블로킹)하지 않고 CPU 연산만으로 처리되기 때문이다. 단, 경쟁(Contention)이 매우 심한 환경에서는 계속되는 재시도 때문에 오히려 성능이 저하될 수 있다.
- CAS의 한계 - ABA 문제
  - 어떤 스레드가 값을 A → B → A로 변경했다면, 다른 스레드 입장에서는 값이 여전히 A이기 때문에 중간에 변경이 있었다는 사실을 알아채지 못하고 CAS가 성공해버리는 문제이다.
  - `AtomicStampedReference`는 값과 함께 버전(스탬프)을 같이 비교함으로써, 값이 같아도 버전이 다르면 변경이 있었음을 감지해 ABA 문제를 해결한다.
- Ref.
<br><br><br>



## 가상 스레드(Virtual Thread)
- 가상 스레드란?
  - Java 21에서 정식으로 도입된(Project Loom) 경량 스레드로, JVM이 자체적으로 관리하며 운영체제 스레드(플랫폼 스레드)보다 훨씬 적은 비용으로 생성하고 실행할 수 있다.
  - 수백만 개 단위로 생성해도 큰 부담이 없을 정도로 가벼워, 요청마다 스레드를 하나씩 할당하는 전통적인 방식(Thread-per-Request)을 그대로 유지하면서도 높은 처리량을 얻을 수 있도록 해준다.
- 플랫폼 스레드와의 관계 (M:N 스케줄링)
  - 기존 플랫폼 스레드(Platform Thread)는 OS 스레드와 1:1로 매핑되어, 스레드를 많이 생성하면 OS 자원과 컨텍스트 스위칭 비용이 급격히 커진다.
  - 가상 스레드는 소수의 플랫폼 스레드(캐리어 스레드, Carrier Thread) 위에서 다수의 가상 스레드가 번갈아 실행되는 M:N 구조를 가진다.
  - 가상 스레드가 블로킹 I/O 작업(네트워크, 파일 등)을 만나면, 캐리어 스레드를 점유한 채로 대기하는 것이 아니라 캐리어 스레드에서 내려오고(Unmount), 캐리어 스레드는 다른 가상 스레드를 실행할 수 있게 된다. I/O가 완료되면 가상 스레드는 어딘가의 캐리어 스레드에 다시 마운트되어 이어서 실행된다.
- 사용 방법
  - ``` java
    Thread.ofVirtual().start(() -> System.out.println("virtual thread"));

    try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
        executor.submit(() -> doWork());
    }
    ```
  - 기존 코드를 블로킹 스타일로 그대로 작성해도, 가상 스레드 위에서 실행하면 WebFlux 같은 리액티브 프로그래밍 없이도 높은 동시성을 얻을 수 있다는 것이 핵심 장점이다.
- 주의사항 - Pinning
  - 모든 블로킹이 Unmount로 이어지는 것은 아니다. JDK 21 기준으로 다음 두 경우에는 가상 스레드가 캐리어 스레드에서 내려오지 못하고 그대로 점유(Pinning)하게 되어 가상 스레드의 이점이 사라진다.
    - `synchronized` 블록/메서드 안에서 블로킹 작업을 수행하는 경우
    - 네이티브 메서드(JNI)나 Foreign Function 호출을 실행하는 경우
  - 따라서 JDK 21에서는 `synchronized` 대신 `ReentrantLock` 같은 `java.util.concurrent.locks` 기반의 락을 사용하는 것이 권장되었고, `-Djdk.tracePinnedThreads` 옵션으로 고정이 발생하는 지점을 추적할 수 있다.
  - 이 중 `synchronized`로 인한 Pinning 문제는 **JDK 24에서 해소**되어, 해당 버전 이상에서는 `synchronized` 안에서 블로킹해도 가상 스레드가 정상적으로 Unmount된다.
  - CPU 바운드(연산 집약적) 작업에는 가상 스레드가 플랫폼 스레드 대비 큰 이점이 없으며, 주로 I/O 바운드(대기 시간이 긴) 작업에 효과적이다.
- Ref.
<br><br><br>



## Record와 Sealed Class
- Record란?
  - Java 16부터 정식으로 제공되는 기능으로, 데이터를 담는 불변 객체를 간결하게 선언할 수 있도록 해준다.
  - 필드(컴포넌트)를 선언하면, 생성자, 각 필드에 대한 접근자(단 `getX()`가 아닌 `x()` 형태), `equals()`, `hashCode()`, `toString()`을 컴파일러가 자동으로 생성해준다.
  - ``` java
    public record Point(int x, int y) {}

    Point p = new Point(1, 2);
    System.out.println(p.x());    // 1
    System.out.println(p);        // Point[x=1, y=2]
    ```
  - 모든 필드가 `private final`로 선언되며, 별도의 Setter를 제공하지 않아 본질적으로 불변 객체이다. 컴팩트 생성자(Compact Constructor)를 통해 생성 시점에 유효성 검증이나 값 보정을 할 수 있다.
  - DTO, 값 객체(Value Object)처럼 데이터 전달이 목적인 클래스를 작성할 때 보일러플레이트 코드를 크게 줄여준다.
- Sealed Class란?
  - Java 17부터 정식으로 제공되는 기능으로, 클래스나 인터페이스를 상속/구현할 수 있는 하위 타입을 `permits` 키워드로 명시적으로 제한한다.
  - ``` java
    public sealed interface Shape permits Circle, Square {}

    public final class Circle implements Shape { }
    public final class Square implements Shape { }
    ```
  - 허용된 하위 타입은 `final`, `sealed`(다시 하위 타입을 제한), `non-sealed`(제한을 풀어 자유롭게 상속 허용) 중 하나로 선언되어야 한다.
  - 기존에는 상속을 막으려면 `final`을 쓰거나, 아예 확장을 자유롭게 허용하는 방법뿐이었는데, Sealed Class는 "정해진 몇 가지 타입으로만 확장을 허용"하는 중간 지점을 제공한다.
- Record, Sealed Class와 패턴 매칭의 결합
  - 하위 타입이 `permits`로 명확히 제한되어 있기 때문에, `switch` 표현식에서 모든 하위 타입을 다루면 별도의 `default` 분기 없이도 컴파일러가 완전성(Exhaustiveness)을 검증해줄 수 있다.
  - Record는 Record 패턴(Java 21)을 통해 `case Circle(var radius)`처럼 필드를 바로 분해(Destructuring)해서 꺼내 쓸 수 있다.
- Ref.
<br><br><br>



## 자바 버전별 주요 변화 (Java 8 / 11 / 17 / 21)
- Java 8 (2014, LTS)
  - 람다식(Lambda Expression)과 함수형 인터페이스를 도입하여 함수형 프로그래밍 스타일을 지원하기 시작했다.
  - 스트림 API(Stream API)를 통해 컬렉션 데이터를 선언형으로 처리할 수 있게 되었다.
  - `Optional`을 도입해 null을 다루는 방식을 개선했고, 인터페이스에 `default`/`static` 메서드를 추가할 수 있게 되었다.
  - 기존 `Date`, `Calendar`의 문제(가변 객체, 스레드 불안전, 복잡한 API)를 개선한 `java.time` 패키지(LocalDate, LocalDateTime 등)가 추가되었다.
- Java 11 (2018, LTS)
  - `var`를 이용한 지역 변수 타입 추론(Java 10에서 도입)이 안정적으로 자리잡았다.
  - 표준 HTTP Client API가 추가되어, 외부 라이브러리 없이도 비동기 HTTP 통신이 가능해졌다.
  - String에 `isBlank()`, `strip()`, `repeat()` 등 편의 메서드가 추가되었다.
  - `java` 명령어로 별도 컴파일 없이 단일 소스 파일을 바로 실행할 수 있게 되었다.
- Java 17 (2021, LTS)
  - Sealed Class가 정식으로 도입되어 클래스 상속 범위를 제한할 수 있게 되었다.
  - Record(Java 16에서 정식 도입)를 이용해 불변 데이터 클래스를 간결하게 선언할 수 있게 되었다.
  - 텍스트 블록(Text Block, Java 15에서 정식 도입)으로 여러 줄의 문자열(JSON, SQL 등)을 가독성 있게 작성할 수 있게 되었다.
  - switch 표현식에 대한 패턴 매칭(Pattern Matching for switch)이 Preview로 제공되기 시작했다.
- Java 21 (2023, LTS)
  - 가상 스레드(Virtual Thread)가 정식으로 도입되어, 적은 비용으로 대량의 동시 작업을 처리할 수 있게 되었다.
  - switch에 대한 패턴 매칭과 Record 패턴이 정식으로 도입되어, 타입에 따른 분기 처리와 Record 필드 분해를 간결하게 표현할 수 있게 되었다.
  - 구조화된 동시성(Structured Concurrency)이 Preview로 제공되어, 여러 하위 작업을 하나의 단위로 묶어 생명주기를 관리할 수 있게 되었다.
  - 순차 컬렉션(Sequenced Collection) API가 추가되어, 순서가 있는 컬렉션에서 첫/마지막 원소 접근 및 역순 뷰를 일관된 방식으로 제공한다.
- Ref.
<br><br><br>
