# 📌 마이 페이지(회원 정보 수정)

### ✔️ 회원 정보 수정
- 본인 확인 비밀번호가 틀릴 시 정보를 수정할 수 없음

### 💻 code

<details>
  <summary>Member Controller.java</summary>

``` java
@RestController
@RequestMapping("/member-service")
public class MemberController {
	
	@Autowired
	private MemberService memberService;

        // 회원 정보 수정
	@PutMapping("/members/user/username")
	public ResponseEntity<?> updateMember(@RequestBody MemberRequest memberRequest){
		
		MemberDTO dto= MemberDTO.toMemberDTO(memberRequest);
		
		dto = memberService.updateMember(dto);
		
		MemberResponse memberResponse = dto.toMemberResponse();
		
		return ResponseEntity.status(HttpStatus.OK).body(memberResponse);
		
	}
}
```
</details>

<details>
  <summary>Member Service.java</summary>

``` java
@Service
public class MemberService {

	@Autowired
	private MemberRepository memberRepository;
	
	@Autowired
	private BCryptPasswordEncoder passwordEncoder;

	public MemberDTO updateMember(MemberDTO dto) {
		
		MemberEntity entity = memberRepository.findByUsername(dto.getUsername());
		
		if(!passwordEncoder.matches(dto.getPassword(), entity.getPassword())) {
			throw new RuntimeException("비밀번호가 다름.");
		}

		entity.setName(dto.getName());
		entity.setPhoneNumber(dto.getPhoneNumber());
		entity.setAddress(dto.getAddress());
		entity.setHeight(dto.getHeight());
		entity.setWeight(dto.getWeight());
		entity.setUpdateDate(new Date());
		entity = memberRepository.save(entity);
		
		dto.setId(null);
		dto.setPassword(null);
		
		dto = dto.toMemberDTO(entity);

		return dto;
	}
}
```
</details>

<details>
  <summary>Member Repository.java</summary>

``` java
public interface MemberRepository extends JpaRepository<MemberEntity, String> {

	MemberEntity findByUsername(String username);

}
```
</details>

### 📷 View

<details>
<summary> 회원 정보 수정 화면 </summary>

![회원 정보 수정](https://github.com/tj7051/usinsa-project-web/blob/main/usinsa-web%20screen/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80/%ED%9A%8C%EC%9B%90-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95.gif)
</details>

---

### ✔️ 비밀번호 수정
- 기존 비밀번호가 일치하는지 확인 후 일치하면 새 비밀번호로 변경 가능

### 💻 code

<details>
  <summary>Member Controller.java</summary>

``` java
@RestController
@RequestMapping("/member-service")
public class MemberController {
	
	@Autowired
	private MemberService memberService;

	// 비밀번호 수정
	@PutMapping("/members/user/password")
	public ResponseEntity<?> updatePassword(@RequestBody MemberRequest memberRequest) {

		MemberDTO memberDTO = MemberDTO.toMemberDTO(memberRequest);

		String password = memberDTO.getPassword();
		String password2 = memberDTO.getPassword2();

		if (!password.equals(password2)) {
			return ResponseEntity.badRequest().body("새 비밀번호 확인 오류");
		}

		try {
			memberDTO = memberService.updatePassword(memberRequest);
			MemberResponse memberResponse = memberDTO.toMemberResponse();
			return ResponseEntity.status(HttpStatus.OK).body(memberResponse);
		} catch (Exception e) {
			e.printStackTrace();
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body("비번 수정 실패");
		}

	}
}
```
</details>

<details>
  <summary>Member Service.java</summary>

``` java
@Service
public class MemberService {

	@Autowired
	private MemberRepository memberRepository;
	
	@Autowired
	private BCryptPasswordEncoder passwordEncoder;

	public MemberDTO updatePassword(MemberRequest memberRequest) {
		
		MemberDTO memberDTO = MemberDTO.toMemberDTO(memberRequest);
		
		MemberEntity entity = memberRepository.findByUsername(memberDTO.getUsername());

		if(!passwordEncoder.matches(memberDTO.getOrgPassword(), entity.getPassword())) {
			throw new RuntimeException("비밀번호 틀림");
		}
		
		entity.setPassword(passwordEncoder.encode(memberDTO.getPassword()));
		entity.setUpdateDate(new Date());

		entity = memberRepository.save(entity);

		memberDTO = memberDTO.toMemberDTO(entity);
		
		memberDTO.setId(null);
		memberDTO.setPassword(null);

		return memberDTO;
	
	}
}
```
</details>

<details>
  <summary>Member Repository.java</summary>

``` java
public interface MemberRepository extends JpaRepository<MemberEntity, String> {

	MemberEntity findByUsername(String username);

}
```
</details>

### 📷 View

<details>
<summary> 비밀번호 수정 화면 </summary>

![비밀번호 수정](https://github.com/tj7051/usinsa-project-web/blob/main/usinsa-web%20screen/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%88%98%EC%A0%95.gif)
</details>

---

### ✔️ 회원 탈퇴
- 비밀번호 확인 후 일치 시 회원 탈퇴 가능

### 💻 code

<details>
  <summary>Member Controller.java</summary>

``` java
@RestController
@RequestMapping("/member-service")
public class MemberController {
	
	@Autowired
	private MemberService memberService;

	// 회원 탈퇴
	@DeleteMapping("/members/delete")
	public ResponseEntity<?> deleteMember(@RequestBody MemberResponse memberResponse){
		Map<String, Object> map = new HashMap<>();
		
		if(memberResponse == null) {
			return ResponseEntity.status(HttpStatus.OK).body("해당회원은 존재하지않습니다.");
		}
		
		try {
			memberService.deleteMember(memberResponse);
			map.put("result", "삭제완료");
			return ResponseEntity.ok().body(map);
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			map.put("result", "삭제실패");
			return ResponseEntity.badRequest().body(map);
		}
		
	}
}
```
</details>

<details>
  <summary>Member Service.java</summary>

``` java
@Service
public class MemberService {

	@Autowired
	private MemberRepository memberRepository;

	public void deleteMember(MemberResponse memberResponse) {

		MemberEntity memberEntity = memberRepository.findByUsername(memberResponse.getUsername());
		
		memberRepository.delete(memberEntity);

	}
}
```
</details>

<details>
  <summary>Member Repository.java</summary>

``` java
public interface MemberRepository extends JpaRepository<MemberEntity, String> {

	MemberEntity findByUsername(String username);

}

```
</details>

### 📷 View

<details>
<summary> 회원 탈퇴 화면 </summary>

![회원 탈퇴](https://github.com/tj7051/usinsa-project-web/blob/main/usinsa-web%20screen/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80/%ED%9A%8C%EC%9B%90-%ED%83%88%ED%87%B4.gif)
</details>