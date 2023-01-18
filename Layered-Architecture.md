자바 진영을 비롯해 업계 전반에 널리 쓰이는 소프트웨어 아키텍처. n-티어 아키텍처로도 알려져있다.

```mermaid
stateDiagram-v2
    [*] --> PresentationLayer: Some Requests
    PresentationLayer --> BusinessLayer
    BusinessLayer --> PersistenceLayer
    PersistenceLayer --> DatabaseLayer
    DatabaseLayer --> [*]
```

소프트웨어를 계층으로 구성한다. 각 요청은 반드시 순차적으로 계층을 통과해야한다. 중간에 건너뛸 수 없다.

### Presentation Layer

외부와 맞닿아있는 계층. 요청을 해석하고, 내부에서 처리한 응답을 외부의 요구에 맞게 돌려준다.

### Business Layer

실제로 필요한 처리를 한다.

### Database Layer

비즈니스 레이어에서 필요한 CRUD를 제공한다.

## 참고

- [Software Architecture Patterns](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch01.html), Mark Richards. 2015.