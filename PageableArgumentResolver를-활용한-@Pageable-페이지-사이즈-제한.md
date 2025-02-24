

프로젝트의 요구사항 중에  페이지 사이즈를 10, 30, 50으로 제한하고 지정한 사이즈 외에 다른 사이즈가 입력될 경우 기본값인 10으로 페이징하는 항목이 있었습니다.

처음에는 각 도메인에서 페이지 사이즈 제한 메서드를 작성하여 적용을 진행하고 있었습니다.

그러던 중 ArgumentResolver에 대해 알게되었고, 그 중에서도 PageableArgumentResolver를 활용하여 페이지 사이즈 제한을 적용하였습니다.

# HandlerMethodArgumentResolver 란?



Spring MVC에서 컨트롤러 메서드 호출 전에 요청 파라미터를 변환하는 역할을 합니다.

- `@RequestParam`, `@ModelAttribute`, `@RequestBody`

![0845a59d-553d-4261-b784-6c3d2242063d](https://github.com/user-attachments/assets/8752b72a-726e-4a6a-88c6-8ceb3e5edff6)

### Handler Method Argument Resolver 동작 과정

1. DispatcherServlet → **HandlerAdapter**
2. **HandlerAdapter**
    1. **`Request Mapping Handler Adapter**(HadlerAdapter의 구현체)` 가 Controller 실행 전에 
    **`Handler Method Argument Resolver`**를 사용하여 **요청 파라미터 변환**
3. **`Handler Method Argument Resolver`**는 요청 파라미터를 변환하여 **`Handler Adapter`**로 반환
4. **`Handler Adapter`**는 이 값들을 가지고 Controller 메서드 호출

# PageableHandlerMethodArgumentResolver 란?


Pageable에 대한 요청 파라미터를 변환하는 역할을 합니다.

따라서 필요한 부분을 오버라이드하여 기능을 구현하면 `@Pageable` 어노테이션 사용을 유지하면서 제한 조건을 설정할 수 있습니다.

PageableArgumentResolver를 활용하여 페이지 사이즈 제한을 하게되면 **2가지 장점**이 있습니다.

<aside>

1. 비효율적인 코드 작성을 줄일 수 있습니다. 
(각 도메인 별 작업, 중복 코드 작성)
2. 유지보수가 용이합니다.
    1. 페이징 제한 조건이 변경/추가되더라도 하나의 파일만 수정하면 됩니다.
</aside>

**— HandlerMethodArgumentResolver를 implements**

- 모든 로직을 직접 구현해야 함
- 파라미터 파싱, 변환, 검증을 처음부터 작성
- 정렬(Sort) 처리도 직접 구현 필요
- 더 유연하게 커스터마이징 가능

**— PageableHandlerMethodArgumentResolver를 extends**

- Spring Data에서 제공하는 기본 구현체 활용
- 페이징, 정렬 관련 기본 기능 모두 제공
- 필요한 부분만 오버라이드해서 수정
- 더 간단하고 안전한 구현

현재 프로젝트는 이미 Pageable 어노테이션을 사용하여 코드 작성이 상당 부분 진행중이었으며, 

요구되는 제한 사항도 간단한 조건이었기에 유연한 커스터마이징보다는 간단하고 안전한 구현에 초점을 맞추었습니다.

## 코드 작성
**— As is**
```
private int validatePageSize(int pageSize) {
	if (Set.of(10, 30, 50).contains(pageSize))
		return pageSize;
	throw new CustomApiException(BaseException.INVALID_PAGESIZE);
}
```

**— To be**
```
public class CustomPageableArgumentResolver extends PageableHandlerMethodArgumentResolver {

	private static final Set<Integer> ALLOWED_PAGE_SIZES = Set.of(10, 30, 50); // 사이즈 제한
	private static final int DEFAULT_PAGE_SIZE = 10; // 기본값

	@Override
	public Pageable resolveArgument(MethodParameter methodParameter,
		ModelAndViewContainer mavContainer,
		NativeWebRequest webRequest,
		WebDataBinderFactory binderFactory) {

		Pageable pageable = super.resolveArgument(methodParameter, mavContainer, webRequest, binderFactory);

		int pageSize = pageable.getPageSize();

		// 요청된 페이지 사이즈가 허용된 값이 아닐 경우 기본값으로 설정
		if (!ALLOWED_PAGE_SIZES.contains(pageSize)) {
			return PageRequest.of(pageable.getPageNumber(), DEFAULT_PAGE_SIZE, pageable.getSort());
		}

		return pageable;
	}
}
```


## 적용 결과

**— As is**
![image](https://github.com/user-attachments/assets/8f8f6ee2-9070-48a8-a151-a85fcc514d83)

- 정해둔 페이지 외에 다른 페이지가 들어오면 exception을 반환하도록 예외처리를 진행했습니다.


**— To be**  

![image 1](https://github.com/user-attachments/assets/e801d183-a213-4c13-a452-70c8117679b2)

![image 2](https://github.com/user-attachments/assets/2cf05cae-9243-47e0-8f2b-5db6b75c5982)

예외처리 코드없이도 정해두지 않은 값은 기본값인 5로 변환되어 요청 파라미터로 전달됩니다.

(테스트를 위해 기본값을 작게 설정한 상태입니다.)


---

### 주의할 점

코드 작성 중에 PageableHandlerMethodArgumentResolver와 PageableArgumentResolver가 있는 것을 보았습니다.

PageableArgumentResolver 의 경우 Spring 3.x 쯤 사용되던 레거시 클래스로 현재 Deprecated 된 상태이므로 헷갈리지 않게 주의해야 합니다.