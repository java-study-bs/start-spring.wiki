## 주요 내용 기록
* 모든 테스트는 순서랑 상관없이 메소드별로 따로 동작할 수 있도록 설계를 해야 한다.
* 테스트를 작성할 때 순서를 의존적으로 설계하면 '절대' 안된다.
* 한 메소드의 테스트가 끝나고 나면 데이터를 clear 해주어야 한다. 
* @AfterEach를 사용해서 어떤 메소드의 동작이 끝날 때마다 데이터를 clear할 수 있도록 일종의 콜백 메소드를 만든다.

***
스토어에 있는 내용을 비운다.
```
public void clearStore(){
     store.clear();
    }
```

***

```
@AfterEach
    public void afterEach(){
        repository.clearStore();
    }
```

***
### 테스트 방법론 참고
http://clipsoft.co.kr/wp/blog/tddtest-driven-development-%EB%B0%A9%EB%B2%95%EB%A1%A0/