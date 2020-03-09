최근 Dependency Injection(DI) 에 대한 특정한 생각이 생긴듯 합니다. 사람들은 하나의 데이터 접근을 다르게 바꿀 때만 좋다고 생각하는 듯 합니다. 조금만 파고들면 다음과 같은 얘기가 뒤에 있는 것을 알게됩니다.
> 다 좋은데, 이런 어플리케이션에서는 우리는 결코 [RDBMS의 이름]을 다른 것으로 바꾸지 못할 것이다

소프트웨어 미래에 대한 노력을 얘기하는 진부한 것들, 그런 것들을 만드는 자만심 외에도, 그러한 진술은 DI에 대한 좁은 견해를 드러낼 뿐이다, DI가 오직 데이터 접근 컴포넌트를 바꾸는 데만 목적이 있다고, 그리고 아마도 유닛 테스팅도.
이것들은 DI를 사용하는 이유와 연관이 있지만, 일부분일 뿐이다. 왜 우리가 DI를 쓰는지 다시 보자.
우리는 loose coupling 을 가능케 하려고 DI를 쓴다.
DI 는 끝의 수단일 뿐이다. 당신이 database를 바꾸려고 하지 않아도, 하나의 유닛테스트라도 작성하지 않을지라도 DI는 여전히 유지관리 가능한 코드베이스 형태의 이점을 준다. loose coupling 은 당신에게 더 나은 separation of concerns를 주고, [Open/Closed Principle](Open/ClosedPrinciple "객체지향프로그래밍에서 open/closed principle 은 '소프트웨어 엔티티(classes, modules, functions, etc.)는 extension에는 열려있어야 하고 modification에는 닫혀있어야한다'고 말한다; 즉, 엔티티는 소스코드를 바꾸지 않고 확장할 수 있어야 한다. open/closed principle 이름은 두가지 방법으로 써왔다. 두 방법 다 generalizations(상속 또는 delegate 함수들)을 사용해 딜레마를 해결한다, 하지만 목적, 기술, 결과는 다르다. Open-closed원리는 객체지향설계에서 다섯가지 SOLID 원리들 중 하나이다. ") 을 적용할 수 있게 해준다.