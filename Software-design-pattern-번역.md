# Classification and list
디자인패턴은 문제종류에 따라 3가지 서브카테고리로 나눈다. [Creational patterns](Creational_patterns "Creational patterns") 은 제어하는 방식과 기준에 따라 객체를 생성합니다. [Structural patterns](Structural_patterns "Structural patterns") 는 서로다른 클래스와 객체들을 조직해 더 큰 구조로 만들고 새로운 기능을 제공합니다. 마지막으로, [behavioral patterns](behavioral_patterns "behavioral patterns") 는 객체들 사이에 주고받는 통신이 무엇이고 그 패턴에 관한 것입니다.

## Creational patterns
[Abstract factory](Abstract_factory "Abstract factory")
구체적인 클래스 지시없이 종속된 객체들 또는 관련된 것들families 을 생성하는 인터페이스를 제공한다.

[Builder](Builder "Builder")
복잡한 객체 생성 코드를 분리해서 생성과정을 같게 만든다

[Dependency Injection](Dependency_Injection "Dependency Injection")
객체를 직접 만드는 대신에 injector로 부터 객체를 받는 클래스

[Factory method](Factory_method "Factory method")
하나의 객체를 생성하는 인터페이스를 정의하고 서브클래스가 어떤 클래스를 인스턴스화할지 결정하도록 한다. 그리고 해제하게한다

[Lazy initialization](Lazy_initialization "Lazy initialization")
객체생성 지연 기술, 처음 불릴 때까지 값을 계산하거나 무거운 처리를 하는. 이 패턴은 GoF의 "virtual proxy" 범주에 있고, Proxy 패턴의 구현전략이다.







