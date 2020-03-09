최근 Dependency Injection(DI) 에 대한 특정한 생각이 생긴듯 합니다. 사람들은 하나의 데이터 접근을 다르게 바꿀 때만 좋다고 생각하는 듯 합니다. 조금만 파고들면 다음과 같은 얘기가 뒤에 있는 것을 알게됩니다.
> 다 좋은데, 이런 어플리케이션에서는 우리는 결코 [RDBMS의 이름]을 다른 것으로 바꾸지 못할 것이다

소프트웨어 미래에 대한 노력을 얘기하는 진부한 것들, 그런 것들을 만드는 자만심 외에도, 그러한 진술은 DI에 대한 좁은 견해를 드러낼 뿐이다, DI가 오직 데이터 접근 컴포넌트를 바꾸는 데만 목적이 있다고, 그리고 아마도 유닛 테스팅도.
이것들은 DI를 사용하는 이유와 연관이 있지만, 일부분일 뿐이다. 왜 우리가 DI를 쓰는지 다시 보자.
우리는 loose coupling 을 가능케 하려고 DI를 쓴다.
DI 는 끝의 수단일 뿐이다. 당신이 database를 바꾸려고 하지 않아도, 하나의 유닛테스트라도 작성하지 않을지라도 DI는 여전히 유지관리 가능한 코드베이스 형태의 이점을 준다. loose coupling 은 당신에게 더 나은 separation of concerns를 주고, [Open/Closed Principle](Open/ClosedPrinciple "객체지향프로그래밍에서 open/closed principle 은 '소프트웨어 엔티티(classes, modules, functions, etc.)는 extension에는 열려있어야 하고 modification에는 닫혀있어야한다'고 말한다; 즉, 엔티티는 소스코드를 바꾸지 않고 확장할 수 있어야 한다. open/closed principle 이름은 두가지 방법으로 써왔다. 두 방법 다 generalizations(상속 또는 delegate 함수들)을 사용해 딜레마를 해결한다, 하지만 목적, 기술, 결과는 다르다. Open-closed원리는 객체지향설계에서 다섯가지 SOLID 원리들 중 하나이다. ") 을 적용할 수 있게 해준다.
바로 예를 들어보자:
우리가 IEnumerable<string> 을 반환하는 TopSellers property가 포함된 PrécisViewModel 을 구현한다고 해보자. 그러기 위해서 우리는 데이터 접근 컴포넌트를 갖는다. ubiquitous Repsitory 패턴을 이용해서 IProductRepository를 정의해보자. 그러면 다음과 같을 것이다
~~~
public interface IProductRepository
{
    IEnumerable<Product> SelectTopSellers();
}
~~~
PrécisViewModel 을 다음과 같이 구현할 수 있다.
~~~
public class PrécisViewModel
{
    private readonly IProductRepository repository;
 
    public PrécisViewModel(IProductRepository repository)
    {
        if (repository == null)
        {
            throw new ArgumentNullException("repository");
        }
 
        this.repository = repository;
    }
 
    public IEnumerable<string> TopSellers
    {
        get
        {
            var topSellers = 
                this.repository.SelectTopSellers();
            return from p in topSellers
                   select p.Name;
        }
    }
}
~~~
여기서 특별한 점은 없다. 직접적인 생성자 주입방식이다.
우리는 이제 SQL Server 기반의 저장소를 사용할 수 있습니다.
~~~
var repository = new SqlProductRepository();
var vm = new PrécisViewModel(repository);
~~~
자 우리는 왜 loose coupling 을 해야만 하는 걸까요? 그렇게 많은 도움이 되지 않는데 말입니다.
진짜 이점은 아직 나오지 않았습니다, 추가할 것이 있을 때 좀 더 명확해질 것입니다. caching 을 해봅시다. SelectTopSellers 는 느립니다, 그래서 어딘가에서 caching 을 추가하는 것이 좋습니다.
어디에 캐시기능을 추가해야할까요? loose coupling 없이, 우리는 많든 적든 PrécisViewModel or SqlProductRepository 둘 중하나에 추가하게 되면 제약을 받을 것입니다. 양쪽 다 문제가 있습니다:
* 무엇보다 우리는 Single Responsibility Principle(SRP)를 양쪽 클래스에 위반하게 됩니다
* 만약 우리가 PrécisViewModel 에 캐싱을 구현하면 SelectTopSellers 의 다른 구매자들은 이익을 받지 못합니다.
* 만약 우리가 SqlProductRepository 에 캐싱을 구현하면 다른 IProductRepository 를 쓰는 것들은 이용하지 못합니다. 
이 post 의 전제는, SQL Server 외에 다른 데이터베이스를 사용하지 않는 것이기 때문에, SqlProductRepository 에 직접적으로 캐싱을 구현하는 것은 맞는 선택인것처럼 보이나, 여전히 SRP를 위반하고있고, 코드를 관리하기 더 어렵게 만듭니다.
더 나은 해결책은 아래와 같은 캐싱 [Decorator](Decorator "객체지향 프로그래밍에서, decorator pattern 은 개별객체에 추가할 수 있는 행위에 대한 design pattern 입니다, 개별객체는 동적으로 같은 클래스의 객체들에게 영향을 주지않는 객체입니다. decorator 패턴은 종종 Single Responsibility Principle 을 준수하는데 유용합니다, 그럼으로써 기능적으로 클래스들을 구분된 공간으로 분리합니다. decorator 패턴은 구조적으로 chain of responsibility pattern 과 거의 비슷합니다, 차이점은 클래스 중 하나가 요청을 처리하는 반면 decorator 는 모든 클래스가 요청을 처리합니다    ") 입니다:
~~~
public class CachingProductRepository : IProductRepository
{
    private readonly ICache cache;
    private readonly IProductRepository repository;
 
    public CachingProductRepository(
        IProductRepository repository, ICache cache)
    {
        if (repository == null)
        {
            throw new ArgumentNullException("repository");
        }
        if (cache == null)
        {
            throw new ArgumentNullException("cache");
        }
 
        this.cache = cache;
        this.repository = repository;
    }
 
    #region IProductRepository Members
 
    public IEnumerable<Product> SelectTopSellers()
    {
        return this.cache
            .Retrieve<IEnumerable<Product>>("topSellers",
                this.repository.SelectTopSellers);
    }
 
    #endregion
}
~~~
ICache 에 대한 정의입니다
~~~
public interface ICache
{
    T Retrieve<T>(string key, Func<T> readThrough);
}
~~~
중요한 점은 우리가 어떤 변경없이 제공한(SqlProductRepository 를 포함해서) IProductRepository를 CachingProductRepository 가 확장해서 사용하는 점입니다. 이렇게 함으로써, 우리는 OCP 와 SRP 를 만족시킵니다.
Just to drive home the point, SLA 준수를 위해 다양한 메소드의 시작 시간을 기록한다고 가정해봅시다. 우리는 또다른 Decorator 를 사용할 수 있습니다:
~~~
public class PerformanceMeasuringProductRepository : 
    IProductRepository
{
    private readonly IProductRepository repository;
    private readonly IStopwatch stopwatch;
 
    public PerformanceMeasuringProductRepository(
        IProductRepository repository, 
        IStopwatch stopwatch)
    {
        if (repository == null)
        {
            throw new ArgumentNullException("repository");
        }
        if (stopwatch == null)
        {
            throw new ArgumentNullException("stopwatch");
        }
 
        this.repository = repository;
        this.stopwatch = stopwatch;
    }
 
    #region IProductRepository Members
 
    public IEnumerable<Product> SelectTopSellers()
    {
        var timer = this.stopwatch
            .StartMeasuring("SelectTopSellers");
        var topSellers = 
            this.repository.SelectTopSellers();
        timer.StopMeasuring();
        return topSellers;
    }
 
    #endregion
}
~~~
우리는 다시 한 번, 새로운 기능을 사용함에, SqlProductRepository, CachingProductRepository 그 어느것도 수정하지 않았습니다. 같은 원칙을 따름으로써 보안과 측정 기능을 구현할 수 있습니다.
나는 이것이 loose coupling(그리고 DI)에 대한 모든것이라 본다. 우리가 data access components를 바꿀 수 있고, unit test 를 다양한 mocks (are very fortunate side effects) 사용하는 것은 매우 운이 좋은 경우이지만, loose coupling 은 그 자체로 가치가 있습니다, 더 관리하기 편한 코드를 작성할 수 있게 해주기 때문입니다.
우리는 모든 repository 를 엮는 DI Container 가 필요없습니다. 여기 [Pure DI](PureDI "")로 할 수 있습니다:
~~~
IProductRepository repository =
    new PerformanceMeasuringProductRepository(
        new CachingProductRepository(
            new SqlProductRepository(), new Cache()
            ),
        new RealStopwatch()
    );
var vm = new PrécisViewModel(repository);
~~~
다음에 당신의 팀의 누군가가 RDBMS선택은 필수기 때문에 DI가 필요없다고 한다면, 당신은 관계없다고 말하면 됩니다. 선택할 것은 DI 냐, 스파게티 코드냐 입니다.


