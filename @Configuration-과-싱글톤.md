```Java
@Bean memberService -> new MemoryMemberRepository()
@Bean orderService -> new MemoryMemberRepository()
```
- MemoryMemberRepository 가 두번 생성된다 -> 싱글톤 깨지나?
- => 안깨진다. ConfigurationSingletonTest 확인
- 왜?
- => `@Configuration` 의 능력
- 순수한 클래스라면 `class hello.core.AppConfig` 로 출력되어야함 => 하지만 실제 출력은 `class hello.core.AppConfig$$EnhancerBySpringCGLIB$$6052b813`
- 스프링이 CGLIB라는 바이트코드 조작 라이브러리를 사용해서 AppConfig 클래스를 상속받은 임의의 다른 클래스를 만들고, 그 다음 클래스를 스프링 빈으로 등록한 것이다.
- 그 임의의 다른 클래스가 싱글토이 보장되도록 해준다.
- 아마도 다음과 같이 바이트 코드를 조작해서 작성되어 있을 것이다.
```Java
@Bean
public MemberRepository memberRepository() {

  if(memoryMemberRepository 가 이미 스프링 컨테이너에 등록되어 있으면?) {
    return 스프링 컨테이너에서 찾아서 반환;
  } else {
    기존 로직을 호출해서 MemoryMemberRepository를 생성하고 스프링 컨테이너에 등록
    return 반환
  }

}
```
- `@Bean` 이 붙은 메서드마다 이미 스프링 빈이 존재하면 존재하는 빈을 반환하고, 스프링 빈이 없으면 생성해서 스프링 빈으로 등록하고 반환하는 코드가 동적으로 만들어진다.
- 덕분에 싱글톤이 보장되는 것이다.

- `@Configuration` 이 없고 `@Bean` 만 있다면? => 싱글톤이 깨진다.
