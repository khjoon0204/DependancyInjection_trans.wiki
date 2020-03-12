## Java 예제
Java 8 에서 소개된 메소드 참조 문법을 사용했다, Type::new 는 생성자 콜을 함수형 인터페이스로 정의된 함수로 바꾼다.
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
    // 버튼을 생성을 추상화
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
      
      // get the button factory for an appearance
      // 
      var factory = factory(randomAppearance);
      
      // use the factory to create the button
      var button = factory.createButton();
      button.paint();
    }
}
~~~
또한 주의할점은, 함수형 인터페이스 GUIFactory 를 선언하는 대신에 미리정의된 함수형 인터페이스 java.util.function.Supplier<Button> 를 사용할 수도 있다.