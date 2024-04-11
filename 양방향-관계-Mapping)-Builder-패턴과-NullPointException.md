## 1. 문제 정의

- Users ↔ Address 1:N 양방향 매핑 지정 후, Builder 패턴 사용하여 회원가입 진행 중
Users-Address List에 address 추가 시, Null Point Exception 발생

---

## 2. 사실 수집

- Builder 패턴 + DtoConverter 사용하여 초기화 진행
- 연관관계 편의 메서드 사용

---

## 3. 원인추론

- 양방향 매핑 구성 미흡
- DtoConverter 구성 미흡
- ?

---

## 4. 원인

- @Builder 사용할 경우, Class Type 기본값은 Null로 변경됨
- 즉, 초기화를 new ArrayList로 해주었지만, 실제로는 Null로 지정되어 Exception 발생!

**Users.class**

```java
@Entity
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Users extends BaseEntity implements UserDetails {
	~code~
	@OneToMany(mappedBy = "users", cascade = CascadeType.ALL, orphanRemoval = true)
	private List<Address> addresses = new ArrayList<>();
	**//해당부분 Builder 사용하여 ArrayList로 초기화 안됨!**

	//매핑 편의 메서드
	public void addAddress(Address address) {
        this.addresses.add(address); //Service 에서 호출 시, NullPointException 발생
    }
	~code~
}
```

---

## 5. 결과

- @Builder.Default Annotation 사용하여 new ArrayList<>();로 Default 지정 후, 해결

```java
@Entity
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Users extends BaseEntity implements UserDetails {
	~code~
	@OneToMany(mappedBy = "users", cascade = CascadeType.ALL, orphanRemoval = true)
	**@Builder.Default**
	private List<Address> addresses = new ArrayList<>();

	//매핑 편의 메서드
	public void addAddress(Address address) {
        this.addresses.add(address);
    }
	~code~
}
```

> [[https://velog.io/@shining_dr/Builder-패턴과-NullPointException](https://velog.io/@shining_dr/Builder-%ED%8C%A8%ED%84%B4%EA%B3%BC-NullPointException)](https://velog.io/@shining_dr/Builder-%ED%8C%A8%ED%84%B4%EA%B3%BC-NullPointException)
>