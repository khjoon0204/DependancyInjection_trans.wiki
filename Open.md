Open/ClosedPrinciple "객체지향프로그래밍에서 open/closed principle 은 '소프트웨어 엔티티(classes, modules, functions, etc.)는 extension에는 열려있어야 하고 modification에는 닫혀있어야한다'고 말한다; 즉, 엔티티는 소스코드를 바꾸지 않고 확장할 수 있어야 한다. open/closed principle 이름은 두가지 방법으로 써왔다. 두 방법 다 generalizations(상속 또는 delegate 함수들)을 사용해 딜레마를 해결한다, 하지만 목적, 기술, 결과는 다르다. Open-closed원리는 객체지향설계에서 다섯가지 SOLID 원리들 중 하나이다. 

### Meyer's open/closed principle 
Bertrand Meyer 는 그의 1988년 책 Object Oriented Software Construction 에서 open/closed principle 이라는 단어를 처음 쓴 것으로 유명합니다. 
* 모듈은 확장이 가능하면 열려있다고 합니다. 예를들어, 데이터 structures 에 필드들을 추가할 수 있어야 하고, 가지고 있어야 하고, 새로운 함수들을 추가할 수 있어야 합니다.
* 다른 모듈에서 사용할 수 있다면 닫혀있다고 합니다. 모듈이 잘 정의되어있고 충분한 설명이 되어있다고 여깁니다(정보 은닉이 되어있는 인터페이스)
Meyer가 집필하던 때에는 필드나 펑션을 라이브러리에 추가할 때 라이브러리에 의존하는 어떤 프로그램이든 변화가 불가피했습니다. 이런 딜레마에 대한  Meyer의 해결책은 객체지향의 상속 개념과 연관이 있습니다(정확히는, 상속 구현): 컴파일되거나 라이브러리에 있거나 baselined, 그리고 클라이언트 클래스가 사용할 때에는, 클래스는 닫혀있습니다. 하지만 또 어떤 새로운 클래스의 부모 클래스로 사용한다던가, 새로운 기능을 추가할 때에는 열려있습니다. 상속받는 클래스를 정의할 때에 원형클래스에 어떠한 변경이 있을 필요가 없고, 클라이언트를 방해할 필요도 없습니다.

### Polymorphic open/closed principle
1990년에는 open/closed principle 가 추상인터페이스를 사용하는 참조를 재정의 하는 것으로 유명했습니다, 인터페이스에 대한 구현은 바뀔 수 있고, 여러개의 구현들이 있을 수 있고, [polymorphically](polymorphically "프로그래밍 언어와 타입 이론에서 polymorphism 은 다른 타입 엔티티로의 인터페이스 던가 여러가지 타입을 위한 하나의 심볼이다.") 하게 서로 대체도 되었습니다.
Meyer가 사용한 것과는 반대로, 추상 베이스 클래스로 부터의 상속을 사용합니다. 인터페이스는 상속을 받아 재사용할 수 있지만 구현능ㄹ 정의할 필요는 없습니다.







