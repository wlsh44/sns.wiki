성능 테스트를 하다가 좋아요를 하는데 tps가 계속 한 자리에 그치다가 vuser를 높이니까 아예 tps가 0을 찍으면서 성능 테스트가 멈춰버린 경우가 있었습니다.<br>
![image](https://github.com/wlsh44/sns/assets/49276666/5736bca7-f78d-421e-b180-f6034d19e8a4)

평소에는 잘 동작해서 문제가 없는 부분이었는데 갑자기 이런 증상을 보이기래 postman으로 테스트를 해봤더니 진짜로 응답이 오는데 2초가 넘게 걸렸습니다.
![image](https://github.com/wlsh44/sns/assets/49276666/52a6caaf-8093-4599-b937-a2a80410f36b)

그래서 sql 로그를 다시 키고 request를 보냈더니 이미 좋아요를 눌렀는지 확인하는 과정에서 다음과 같은 코드때문에 해당 포스트에 좋아요를 눌렀던 적이 있는 모든 멤버들을 조회하는 쿼리가 발생하게 되었습니다.

```java
//Post.java
public boolean isLikedBy(Member member) {
    return likes.stream().anyMatch(like -> like.hasMember(member));
}
```

비즈니스 로직을 도메인 내에 넣는다고 service 영역에서 JPA의 exists 쿼리를 안쓴다는게 이런 문제로 나타나게 되었습니다.<br>
좋아요 취소와 팔로우도 마찬가지로 비슷한 코드가 존재했기 때문에 모두 service 영역에서 체크하는 방식으로 수정을 하게 되었습니다.<br>
![image](https://github.com/wlsh44/sns/assets/49276666/4a2c008a-4b03-47ca-b223-e8020b72be42)
수정 후 좋아요를 누른 사람이 많은 상황에서도 정상적으로 성능 테스트가 이뤄지는 것을 볼 수 있었습니다.

