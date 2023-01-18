> A progressive Node.js framework for building efficient, reliable and scalable server-side applications. -- [NestJS](https://nestjs.com/)

## 장단점

### 장점

- 유명 기업에서 사용함: 프로덕트에서도 무리 없이 사용할 수 있으며 이슈가 빠르게 해결될 것으로 기대할 수 있음.
- 아키텍처가 강제됨: 균일한 코드 품질을 유지할 수 있음. [^1]
- 타입스크립트: 빠른 이터레이션

[^1]: https://docs.nestjs.com/#philosophy

### 의문

- Node.js가 백엔드 서비스에 적합한가?
  - 싱글스레드 이벤트 드리븐보다 더 나은 동시성 모델을 고를 수 있지 않을까? (BEAM VM 혹은 JVM)
- Service가 Injectable할 필요가 있는가?
- TODO: 써보면서 추가하기.

## 구조

```
./
├── src/
│  ├── app.controller.spec.ts
│  ├── app.controller.ts
│  ├── app.module.ts
│  ├── app.service.ts
│  └── main.ts
├── test/
│  ├── app.e2e-spec.ts
│  └── jest-e2e.json
├── nest-cli.json
├── package-lock.json
├── package.json
├── README.md
├── tsconfig.build.json
└── tsconfig.json
```

- module: controller, provider, middleware 등을 묶은 단위.
- controller: 요청을 받고 응답을 반환하는 엔드포인트.
- provider: `Injectable`한 클래스.
  - service: 비즈니스 로직을 표현하는 provider.
- middleware: controller가 요청을 처리하기 전에 실행되는 코드.
- spec: 유닛 테스트 코드
- e2e: end-to-end 테스트