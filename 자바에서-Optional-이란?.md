# 자바에서 Optional 이란?
https://mangkyu.tistory.com/70

# 코드 예시
```
Optional<Member> result = memberRepository.findByName(member.getName());

        result.ifPresent(m -> {
           throw new IllegalStateException("이미 존재하는 회원입니다.");
        });

```
- Optional은 NullPointerException을 방지할 수 있도록 도와준다. 위 코드처럼, Optional에 멤버를 담는다는 개념으로, result 값이 있을 경우에 예외를 발생시킬 수 있다.

### 그런데 Optional을 바로 반환하는 것은 좋지 않은 방법이다. 이에 아래와 같은 코드를 권장한다.
```
memberRepository.findByName(member.getName())
                .ifPresent(m -> {
                    throw new IllegalStateException("이미 존재하는 회원입니다.");
                });
```