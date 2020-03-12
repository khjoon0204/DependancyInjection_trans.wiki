abstract factory pattern 는 구체적인 클래스 지정없이 공통의 테마를 가진 factories 그룹을 캡슐화 하는 방법이다. 보통 사용할 때는, 클라이언트 소프트웨어는 추상팩토리의 구현부를 만들고 테마의 일부분인 구체적인 objects를 생성하는 generic 팩토리 interface를 사용한다. 클라이언트는 각각의 팩토리 내부의 구체적인 객체들을 알지못한다(또는 신경쓰지않는다), 왜냐하면 products의 generic 인터페이스만을 알기 때문이다. 이 패턴은 객체셋의 구현상세를 사용으로 부터 분리하고 객체구성에 의지한다, 객체 생성은 팩토리 인터페이스에 드러난 메소드에 구현된다.
한 예로 추상팩토리 클래스 DocumentCreator를 들 수 있다, createLetter()와 createResume()과 같은 생산품을 만드는 인터페이스를 제공한다. 이 시스템은 DocumentCreator 로 부터의 여러 버전을 가질것이다, FancyDocumentCreator 와 ModernDocumentCreator와 같은 클래스를, 각각에는 다른 createLetter(), createResume()에 대한 구현부를 갖는, FancyLetter 또는 ModernResume과 같은 객체를 생성하는. 생산품 각각은 클라이언트가 아는 Letter 또는 Resume과 같은 단순한 추상클래스에서 나온다. 클라이언트 코드는 DcumentCreator에 대한 정확한 instance를 얻는 것이고 그것의 factory methods 를 호출하는 것이다. 각각의 도출된 객체들은 같은 DocumentCreator로 부터 생성됐을 것이고 (분명 멋지거나 현대적인 객체일 것인)공통의 테마를 공유할 것이다. 클라이언트는 팩토리 구체적인 버전이 아닌 추상 Letter 또는 Resume 클래스를 처리하는 방법만을 알면된다.
factory는 objects are constructed 객체를 생성하는 코드에서 구체적인 클래스가 있는 위치입니다. 이 패턴을 쓰는 이유는 객체의 생성으로 부터 사용을 분리하고 구체적인 클래스에 의존하지 않고 관계된 객체 families를 생성하는 것입니다. base class 를 사용하는 코드를 바꾸지 않고 새로운 derived types이 나옵니다. 
이 패턴을 사용하면 상세한 구현도 서로바꿀 수 있습니다, 이 구현부를 사용하는 코드를 바꾸지않고, 심지어 런타임중에도. 그러나 이 패턴과 이와 유사한 design patterns 는 코드작성 초기에 추가 작업과 불필요한 복잡함을 낳을 수 있습니다. 게다가 higher levels 분리와 추상은 시스템을 더 디버그와 관리하기 어렵게 만들 수 있습니다.






## Java 예제
Java 8 에서 소개된 메소드 참조 문법을 사용했다, Type::new 는 생성자 콜을 함수형 인터페이스 형식의 함수로 바꾼다.
~~~
import java.util.List;
import java.util.Random;

// an existing hierarchy
interface Button {
    void paint();
}
class WinButton implements Button {
    @Override
    public void paint() {
        System.out.println("WinButton");
    }
}
class OSXButton implements Button {
    @Override
    public void paint() {
        System.out.println("OSXButton");
    }
}

public class AbstractFactoryExample {
    // 버튼 생성을 추상화
    @FunctionalInterface
    interface GUIFactory {
        public Button createButton();
    }
   
    class WinFactory implements GUIFactory {
        public Button createButton() {
            return new WinButton();
        }
    }

    class OSXFactory implements GUIFactory {
        public Button createButton() {
            return new OSXButton ();
        }
    }
  
    private static GUIFactory factory(String appearance) {
        switch(appearance) {
            case "osx":
                return new OSXFactory();
            case "win":
                return new WinFactory();
            default:
                throw new IllegalArgumentException("unknown " + appearance);
       }
    }
 
    public static void main(final String[] arguments) {
      // 단지 테스트용 코드 입니다, Abstract Factory pattern 과는 상관없습니다.
      var randomAppearance = List.of("osx", "win").get(new Random().nextInt(2));
      
      // appearance 에 맞는 button factory를 가져온다
      var factory = factory(randomAppearance);
      
      // 팩토리를 사용하여 버튼을 생성한다.
      var button = factory.createButton();
      button.paint();
    }
}
~~~
또한 함수형 인터페이스 GUIFactory 를 선언하는 대신에 미리정의된 함수형 인터페이스 java.util.function.Supplier<Button> 를 사용할 수도 있다.