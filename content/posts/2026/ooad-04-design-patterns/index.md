---
title: "OOAD 4편 | 사례로 구별하는 디자인 패턴 18가지"
description: "Java 예제로 디자인 패턴 18가지를 구별하고, 메모리 사용량을 줄이거나 알고리즘을 교체하는 설계 과정을 의사코드로 연습한다."
date: "2026-12-16"
keywords: "OOAD, 객체지향, 디자인 패턴"
---

[1편 설계와 아키텍처](/posts/ooad-01-architecture) · [2편 SOLID와 컴포넌트](/posts/ooad-02-solid-components) · [3편 데이터·UI·배포](/posts/ooad-03-system-design) · **4편 디자인 패턴**

커피에 우유를 넣을 때도, 서버에서 받은 이미지를 캐시에 보관할 때도 기존 객체를 다른 객체로 감쌀 수 있다. 그런데 커피 예제에는 Decorator가, 캐시 예제에는 Proxy가 등장한다. 두 클래스의 모양이 비슷한데 왜 이름이 다를까?

우유를 빼면 커피의 맛과 가격이 달라진다. 캐시를 비우면 같은 이미지를 얻는 데 시간이 더 걸릴 뿐이다. 이렇게 **패턴을 적용해서 무엇이 달라지는지** 생각하면 비슷한 구조를 구별하기 쉽다.

아래 Java 예제는 패턴별로 독립적이며, 핵심 동작에 집중할 수 있도록 보조 클래스와 import는 생략했다. 코드를 읽을 때는 **어떤 객체가 결정을 내리고, 어떤 객체가 그 결정을 넘기는지** 따라가 보자. 마지막 서술형 두 문제에서는 같은 구조를 짧은 의사코드로 옮겨 본다.

## 생성 패턴 5가지

생성 패턴은 객체를 만드는 과정에서 생기는 문제를 다룬다. 피자 가게가 지점을 하나 더 낼 때와 가구 매장에서 한 세트로 어울리는 제품을 고를 때는 생성하는 쪽의 고민이 다르다.

### Factory Method와 Abstract Factory

서울점과 부산점의 피자 재료가 다르더라도 주문을 받고, 피자를 굽고, 자르고, 포장하는 순서는 같다. 공통 주문 절차를 상위 클래스에 두고 그 안에서 `createPizza()`를 호출하자. 각 지점 클래스가 이 메서드를 재정의하면 어떤 피자를 만들지 지점이 결정한다. 이것이 **Factory Method**다.

생성 코드를 별도 클래스의 조건문 한곳에 모으는 Simple Factory와 혼동하기 쉽다. Factory Method를 알아볼 단서는 **하위 클래스가 생성 메서드를 재정의한다**는 점이다.

```java
abstract class PizzaStore {
    abstract Pizza createPizza();

    final Pizza orderPizza() {
        Pizza pizza = createPizza();
        pizza.bake();
        pizza.cut();
        pizza.box();
        return pizza;
    }
}

class SeoulStore extends PizzaStore {
    Pizza createPizza() { return new SeoulPizza(); }
}
```

가구 매장에서는 의자와 소파, 탁자가 모두 같은 스타일이어야 한다. 모던 가구 팩토리를 선택하면 세 제품이 모두 모던 스타일로 나온다. 빅토리안 스타일로 바꾸고 싶다면 팩토리를 교체한다. 이처럼 **서로 어울리는 제품군**을 생성하는 패턴이 **Abstract Factory**다. 새 스타일은 팩토리를 추가해 지원하기 쉽지만, 책장이라는 새 제품 종류를 추가하면 각 팩토리도 함께 바꿔야 한다.

```java
interface FurnitureFactory {
    Chair chair();
    Sofa sofa();
    Table table();
}

Room furnish(FurnitureFactory factory) {
    return new Room(factory.chair(), factory.sofa(), factory.table());
}
```

`furnish(new ModernFactory())`로 방을 꾸미다가 팩토리만 `VictorianFactory`로 바꾸면 세 제품이 함께 바뀐다.

### Builder, Prototype, Singleton

주문 옵션이 많아 생성자에 값을 열 개씩 넘기게 된다면 **Builder**를 떠올릴 수 있다. 크기를 정하고 도우와 토핑을 선택한 후 마지막에 `build()`로 완성한다. 어떤 인수가 무엇을 뜻하는지 읽기 쉽고, 같은 조립 절차로 구성이 다른 결과를 만들 수도 있다.

```java
Pizza pizza = new PizzaBuilder()
    .size("L")
    .dough("thin")
    .addTopping("olive")
    .build();
```

반대로 이미 모양과 색을 다 맞춰 놓은 슬라이드 도형을 하나 더 만들고 싶다면 **Prototype**이 어울린다. 선택한 도형에 복제를 요청하면 호출자가 원이나 사각형의 생성 방법을 일일이 알 필요가 없다. 내부에 수정 가능한 목록이 있다면 복제본과 원본이 그 목록까지 공유해도 되는지 확인해야 한다.

```java
interface Shape {
    Shape copy();
}

List<Shape> duplicate(List<Shape> selected) {
    List<Shape> copies = new ArrayList<>();
    for (Shape shape : selected) copies.add(shape.copy());
    return copies;
}
```

**Singleton**은 인스턴스를 하나로 제한하고 공통 접근점을 제공한다. 생성자를 외부에 공개하지 않고 정해진 경로로 같은 인스턴스를 돌려준다. 여러 스레드가 처음 접근할 때 각각 객체를 만들 수 있으므로 지연 초기화에는 주의가 필요하다. 생성 비용이 작고 반드시 쓰는 객체라면 클래스 초기화 시점에 미리 만드는 방법도 있다.

```java
final class Settings {
    private static final Settings INSTANCE = new Settings();

    private Settings() {}

    static Settings getInstance() { return INSTANCE; }
}
```

## 구조 패턴 7가지

### Adapter와 Facade는 무엇을 감추는가?

주식 앱은 XML을 넘기는데 새 분석 라이브러리는 JSON만 받는다. **Adapter**가 앱이 기대하는 `analyze(xml)`을 제공하고 내부에서 JSON으로 변환해 라이브러리를 호출하면 기존 앱의 호출 방식을 유지할 수 있다.

```java
interface StockAnalyzer {
    Report analyze(String xml);
}

record Adapter(JsonLibrary lib) implements StockAnalyzer {
    public Report analyze(String xml) {
        return lib.analyze(Converter.toJson(xml));
    }
}
```

이번에는 형식이 이미 맞지만 분석 전에 연결, 인증, 데이터 준비, 옵션 설정을 차례대로 해야 한다고 하자. **Facade**는 이 절차를 `makeReport()` 같은 간단한 진입점 뒤에 모은다. Adapter는 **호환성**을 해결하고 Facade는 **사용 절차**를 단순하게 만든다.

```java
Report makeReport(String symbol) {
    Session session = connect();
    session.login();
    Data data = session.fetch(symbol);
    return analyzer.run(data, defaultOptions());
}
```

### Decorator와 Proxy는 왜 객체를 감싸는가?

기본 커피에 우유와 휘핑을 추가하면 `휘핑(우유(커피))`처럼 표현할 수 있다. **Decorator**는 감싼 음료의 가격에 자기 옵션 가격을 더한다. 우유를 두 번 추가하는 주문까지 조합별 하위 클래스를 만들 필요가 없다.

```java
interface Drink { int cost(); }

record Milk(Drink base) implements Drink {
    public int cost() { return base.cost() + 500; }
}

Drink latte = new Milk(new Coffee());
Drink extraMilk = new Milk(latte);
```

기본 커피가 3,000원이라면 `latte.cost()`는 3,500원, `extraMilk.cost()`는 4,000원이다. 바깥쪽 우유 객체가 안쪽 음료에 가격을 먼저 묻기 때문이다.

**Proxy**는 실제 객체를 대신해 요청을 받고 원본에 접근할 시점을 결정한다. 이미지 캐시에 결과가 있으면 즉시 돌려주고 없을 때만 원격 저장소에 요청한다. 반복 요청은 줄어들지만 원본이 바뀌었을 때 캐시를 언제 갱신할지 정해야 한다.

```java
interface Images { Image get(String id); }

record ImageProxy(Images origin, Map<String, Image> cache)
        implements Images {
    public Image get(String id) {
        return cache.computeIfAbsent(id, origin::get);
    }
}
```

`computeIfAbsent`는 해당 키에 값이 없을 때만 `origin.get(id)`를 호출하고 결과를 저장한다.

### Bridge는 클래스의 조합을 줄인다

원과 사각형에 빨강과 파랑을 입힌다고 하자. 조합마다 클래스를 만들면 네 개가 필요하고, 여기에 초록을 추가하면 도형마다 새 클래스를 하나씩 더 만들어야 한다.

**Bridge**는 도형과 색을 독립적인 계층으로 나누고 도형이 색 객체를 참조하게 한다. 도형이 5종, 색이 4종이면 20개 조합을 5종의 도형 구현과 4종의 색 구현으로 표현할 수 있다. 조합의 수는 여전히 20개다. 줄어드는 것은 **조합을 표현하기 위해 직접 작성할 클래스 수**다.

```java
interface Color { void fill(String shape); }
interface Shape { void draw(); }

record Circle(Color color) implements Shape {
    public void draw() { color.fill("circle"); }
}

record Square(Color color) implements Shape {
    public void draw() { color.fill("square"); }
}
```

`new Circle(new Red())`와 `new Square(new Red())`는 같은 색 구현을 쓴다. 파란색이 필요하면 `Color`를 구현한 `Blue`를 추가하면 된다.

### Flyweight는 중복된 상태를 줄인다

화면에 눈송이 100만 개를 그린다고 하자. 각각의 위치와 속도는 다르지만 같은 이미지를 쓰는 눈송이가 많다. **Flyweight**는 여러 객체가 공유할 수 있는 내부 상태(Intrinsic State)와 개별적으로 달라지는 외부 상태(Extrinsic State)를 나눈다.

같은 종류의 눈송이는 변하지 않는 이미지와 색상을 공유한다. 위치와 속도는 각 눈송이가 따로 관리한다. 이미지가 한 장에 20KB이고 한 종류뿐이라면, 이미지 사본 100만 장에 들던 약 20GB를 한 장 분량으로 줄일 수 있다. 전체 메모리에는 각 눈송이의 좌표와 속도, 공유 객체를 가리키는 참조 공간이 여전히 필요하다.

```java
record Snowflake(int x, int y, int speed, Image image) {}

Image shared = loadImage("snow.png");
Snowflake a = new Snowflake(10, 20, 3, shared);
Snowflake b = new Snowflake(80, 50, 1, shared);
```

### Composite는 하나와 묶음을 같은 방식으로 다룬다

파일과 폴더에 모두 `size()`를 제공한다고 하자. 파일은 자기 크기를 돌려주고 폴더는 자식들의 `size()`를 더해 돌려준다. 자식이 또 다른 폴더여도 호출 방법은 같다. **Composite**는 트리의 말단 객체와 복합 객체를 공통 인터페이스로 다룬다.

```java
interface Entry { long size(); }

record File(long size) implements Entry {}

record Folder(List<Entry> children) implements Entry {
    public long size() {
        long sum = 0;
        for (Entry child : children) sum += child.size();
        return sum;
    }
}
```

Java의 `record File(long size)`는 `size()`를 자동으로 제공한다. 폴더는 자식이 파일인지 폴더인지 검사하지 않고 이 메서드를 호출한다.

## 행위 패턴 6가지

### Iterator와 Visitor

학생 성적을 배열에 저장하든 트리에 저장하든 평균을 계산하는 코드는 학생을 한 명씩 받아 점수를 더하면 된다. **Iterator**는 `hasNext()`와 `next()` 같은 연산으로 내부 자료구조를 드러내지 않고 순회하게 해 준다.

```java
Iterator<Student> it = students.iterator();
int total = 0, count = 0;
while (it.hasNext()) {
    total += it.next().score();
    count++;
}
if (count > 0) print((double) total / count);
```

도시 지도에 병원과 학교가 있고 종류마다 XML로 내보낼 항목이 다르다고 하자. 각 클래스에 내보내기 기능을 넣으면 JSON을 지원할 때도 두 클래스를 모두 수정해야 한다. **Visitor**는 객체 종류별 처리 방법을 방문자 한곳에 모은다. 각 객체는 `accept(visitor)`에서 `visitor.visit(this)`를 호출해 자기 타입에 맞는 처리를 맡긴다.

```java
interface Visitor {
    void visit(Hospital hospital);
    void visit(School school);
}

interface Node { void accept(Visitor v); }

class Hospital implements Node {
    public void accept(Visitor v) { v.visit(this); }
}

class School implements Node {
    public void accept(Visitor v) { v.visit(this); }
}
```

예를 들어 `Node` 변수에 병원이 들어 있다면 `node.accept(xmlVisitor)`는 `Hospital`의 `accept`로 들어간다. 그 안에서 `this`의 타입이 `Hospital`이므로 `visit(Hospital)`이 선택된다.

Iterator가 **어떻게 하나씩 꺼낼지**를 다룬다면 Visitor는 **꺼낸 객체의 종류에 따라 무엇을 할지**를 다룬다. Visitor에서는 내보내기 형식을 추가하기 쉽지만 새 지도 객체가 생기면 기존 방문자에도 그 타입의 처리 방법을 추가해야 한다.

### Observer와 Mediator

영상 채널을 구독하면 새 영상이 올라올 때마다 알림을 받는다. **Observer**에서는 발행자가 등록된 구독자들에게 이벤트를 알리고, 각 구독자가 그 소식을 어떻게 처리할지 결정한다. 이메일 전송과 로그 기록을 별도 구독자로 추가할 수 있다.

```java
interface Subscriber { void update(Video video); }

class Channel {
    private final Set<Subscriber> subs = new HashSet<>();

    void subscribe(Subscriber s) { subs.add(s); }
    void unsubscribe(Subscriber s) { subs.remove(s); }

    void publish(Video video) {
        for (Subscriber s : subs) s.update(video);
    }
}
```

회원 정보 화면에서는 체크박스를 선택하면 입력란이 나타나고, 입력이 끝나면 저장 버튼이 활성화된다. 각 컨트롤이 다른 컨트롤을 직접 조작하면 화면을 수정할 때 여러 곳을 고쳐야 한다. **Mediator**는 이런 상호작용 규칙을 중재자에 모은다. 체크박스는 선택됐다는 사실만 전달하고, 어떤 입력란과 버튼을 바꿀지는 중재자가 결정한다.

```java
record ProfileDialog(Checkbox box, Field field, Button save) {
    void onChange() {
        boolean checked = box.isChecked();
        field.setVisible(checked);
        save.setEnabled(checked && !field.isEmpty());
    }
}
```

체크박스와 입력란은 값이 바뀔 때 같은 `dialog.onChange()`를 호출한다. 두 컨트롤은 저장 버튼을 직접 참조하지 않는다.

둘 다 이벤트를 쓸 수 있다. 여러 구독자가 각자 반응하면 Observer, 한곳에서 여러 객체의 행동을 조율하면 Mediator에 가깝다.

### Strategy와 Template Method

내비게이션을 쓰다가 자동차에서 도보로 바꾸면 같은 출발지와 목적지로 다른 경로를 찾아야 한다. **Strategy**는 경로 탐색 알고리즘을 객체로 분리해 실행 중에도 교체할 수 있게 한다. 내비게이션은 현재 선택된 전략에 경로 계산을 맡긴다.

```java
interface Router {
    Route find(Point from, Point to);
}

class Navigator {
    private Router router;

    Navigator(Router router) { this.router = router; }
    void setRouter(Router next) { router = next; }

    Route route(Point a, Point b) {
        return router.find(a, b);
    }
}
```

`new Navigator(new CarRouter())`로 만든 내비게이션에 `setRouter(new WalkRouter())`를 호출하면 다음 경로부터 도보로 계산한다.

PDF, DOC, CSV 문서를 분석하는 프로그램에서는 파일을 열고, 내용을 추출하고, 분석한 뒤 보고서를 만드는 순서를 유지하고 싶다. **Template Method**는 상위 클래스에 이 순서를 정해 두고 형식마다 다른 열기와 추출 단계만 하위 클래스에서 재정의하게 한다.

```java
abstract class DocumentMiner {
    final Report process(String path) {
        Document doc = open(path);
        String text = extract(doc);
        return makeReport(analyze(text));
    }

    abstract Document open(String path);
    abstract String extract(Document doc);
}
```

첫 피자 예제로 돌아가 보자. `orderPizza()`가 전체 주문 순서를 고정한다는 점에서는 Template Method이고, 그 안에서 호출하는 `createPizza()`가 만들 제품을 하위 클래스에 맡긴다는 점에서는 Factory Method다. 한 설계 안에서 두 패턴이 서로 다른 문제를 해결할 수 있다.

## 예상문제

**1. 주문 절차는 상위 클래스가 유지하고 지점별 하위 클래스가 생성할 피자를 결정한다. 생성 책임을 맡기는 패턴은?**

① Builder\
② Abstract Factory\
③ Factory Method\
④ Prototype

**2. 스타일을 한 번 선택하면 서로 어울리는 의자, 소파, 탁자를 만들 수 있어야 한다. 가장 적합한 패턴은?**

① Abstract Factory\
② Singleton\
③ Builder\
④ Decorator

**3. 편집 중인 도형의 종류를 몰라도 현재 설정을 유지한 복사본을 만들고 싶다. 어떤 패턴이 적합한가?**

① Factory Method\
② Flyweight\
③ Composite\
④ Prototype

**4. 외부 라이브러리와 데이터 형식은 호환된다. 복잡한 초기화와 호출 순서를 하나의 간단한 함수로 제공하려 한다. 어떤 패턴인가?**

① Adapter\
② Facade\
③ Bridge\
④ Observer

**5. 음료를 주문할 때 선택한 옵션을 여러 겹 적용해 가격과 설명을 바꾼다. 적합한 패턴은?**

① Proxy\
② Composite\
③ Decorator\
④ Adapter

**6. 실제 서비스와 같은 인터페이스로 요청을 받되 이미 저장한 결과가 있으면 실제 호출을 생략한다. 주된 의도에 맞는 패턴은?**

① Proxy\
② Builder\
③ Facade\
④ Prototype

**7. 새 리모컨을 추가할 때 지원 기기마다 별도의 리모컨 클래스를 만들고 있다. 두 종류를 독립적으로 확장하려면?**

① Iterator\
② Singleton\
③ Visitor\
④ Bridge

**8. 파일과 폴더의 크기를 같은 연산으로 구하고 폴더는 자식에게 같은 연산을 요청한다. 어떤 패턴인가?**

① Flyweight\
② Composite\
③ Strategy\
④ Mediator

**9. 자료구조가 연결 리스트에서 트리로 바뀌어도 보고서가 동일한 방법으로 항목을 하나씩 읽게 하려 한다. 적합한 패턴은?**

① Iterator\
② Visitor\
③ Template Method\
④ Adapter

**10. 문서 저장 이벤트에 이메일 발송과 로그 기록을 각각 등록하거나 해제할 수 있다. 적합한 패턴은?**

① Mediator\
② Strategy\
③ Observer\
④ Proxy

**11. 객체 종류는 거의 바뀌지 않지만 종류별로 다르게 처리해야 하는 분석과 내보내기 기능이 자주 추가된다. 적합한 패턴은?**

① Builder\
② Visitor\
③ Iterator\
④ Bridge

**12. 문서 분석 순서는 상위 클래스에서 고정하고 파일 형식별로 일부 단계만 재정의한다. 적합한 패턴은?**

① Strategy\
② Factory Method\
③ Mediator\
④ Template Method

### 서술형 1

지도에 표시할 나무가 10만 그루다. 각 나무는 좌표 8바이트와 이미지 50KB를 가지며, 실제 이미지 종류는 5가지다. 현재는 모든 나무가 이미지 사본을 하나씩 갖는다. 1KB는 1,000바이트로 가정한다.

적합한 패턴을 고르고 공유할 상태와 개별로 둘 상태를 설명하시오. **같은 종류의 이미지를 한 번만 읽고 각 나무가 참조하는 과정**을 의사코드로 작성하시오. 이미지 데이터만 놓고 적용 전후의 메모리 사용량을 계산하시오.

### 서술형 2

내비게이션의 경로 탐색 메서드 안에 자동차, 도보, 대중교통 알고리즘이 긴 조건문으로 들어 있다. 사용자는 이동 중에도 교통수단을 바꿀 수 있고 다음 버전에는 자전거 경로를 추가해야 한다.

적합한 패턴을 고르고 **같은 내비게이션 객체에서 자동차 경로를 구한 뒤 자전거 경로로 전환하는 과정**을 의사코드로 작성하시오. 새 교통수단을 추가할 때 바뀌는 부분과 유지되는 부분을 설계 원칙에 연결해 설명하시오.

## 정답과 해설

1. **③** 하위 클래스가 어떤 제품을 생성할지 결정하는 부분이 Factory Method다.
2. **①** Abstract Factory는 선택한 제품군에 속하는 여러 종류의 제품을 일관되게 생성한다.
3. **④** Prototype은 이미 구성한 객체에 복제를 맡긴다.
4. **②** 복잡한 절차를 단순화하므로 Facade다. 호출 규격을 맞춰야 한다면 Adapter를 검토한다.
5. **③** Decorator는 감싼 대상에 새 동작을 더하고 여러 겹 조합할 수 있다.
6. **①** 원본에 실제로 접근할지 결정하는 캐싱 Proxy다.
7. **④** Bridge로 리모컨이 기기 인터페이스를 참조하게 하면 두 계층을 따로 확장할 수 있다.
8. **②** Composite에서는 개별 객체와 묶음에 같은 연산을 요청할 수 있다.
9. **①** 자료구조의 순회 방식을 Iterator 안에 숨긴다.
10. **③** 이벤트를 구독한 객체들이 독립적으로 반응하는 Observer다.
11. **②** Visitor를 추가하면 여러 객체에 걸친 새 연산을 한곳에 모을 수 있다.
12. **④** 전체 순서를 고정하고 일부 단계만 재정의하는 Template Method다.

### 서술형 1 예시 답안

**Flyweight**를 적용한다. 종류가 같으면 이미지도 같으므로 이미지는 공유하는 내부 상태로 두고, 나무마다 달라지는 좌표는 개별 외부 상태로 둔다. 이미지 보관소는 모든 나무가 함께 쓰도록 반복문 밖에서 한 번 만든다.

```
images ← 빈 맵

함수 getImage(kind)
    만약 kind가 images에 없으면
        images[kind] ← loadImage(kind)
    반환 images[kind]

각 (kind, x, y)에 대해
    image ← getImage(kind)
    trees.add(Tree(x, y, image))
```

첫 소나무를 만들 때만 이미지를 읽고 두 번째 소나무부터는 같은 이미지의 참조를 돌려준다. 보관소를 반복문 안에서 새로 만들면 매번 빈 상태가 되어 이 효과가 사라진다.

| 이미지 데이터 | 계산 | 사용량 |
|---|---|---|
| 적용 전 | 100,000그루 × 50KB | 5GB |
| 적용 후 | 5종 × 50KB | 250KB |

이미지에 쓰는 메모리는 기존의 **2만 분의 1**로 줄어든다. 좌표와 이미지 참조는 여전히 나무마다 필요하므로 전체 메모리의 감소 비율은 이보다 작다.

### 서술형 2 예시 답안

**Strategy**를 적용해 교통수단마다 다른 경로 탐색 알고리즘을 별도 객체로 분리한다. 내비게이션은 현재 선택한 전략의 `find`를 호출하고, 교통수단이 바뀌면 전략 객체만 교체한다.

```
인터페이스 Router
    find(start, end)

CarRouter는 Router를 구현
    find(a, b) → 자동차도로에서탐색(a, b)

BikeRouter는 Router를 구현
    find(a, b) → 자전거도로에서탐색(a, b)

클래스 Navigator(router)
    setRouter(next)
        router ← next
    route(a, b)
        반환 router.find(a, b)

nav ← Navigator(CarRouter())
carRoute ← nav.route(A, B)
nav.setRouter(BikeRouter())
bikeRoute ← nav.route(A, B)
```

자전거를 지원하려면 `BikeRouter`를 구현하고 교통수단 선택 목록에 등록한다. 기존 `Navigator.route`와 자동차 경로 계산 코드는 그대로 유지된다. 이렇게 기존 로직의 수정을 줄이면서 기능을 확장하는 것이 **개방·폐쇄 원칙**(OCP)에 맞는다. 교통수단별 탐색 규칙도 따로 테스트할 수 있다.
