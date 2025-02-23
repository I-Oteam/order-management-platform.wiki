
# QueryDSL이란

DSL이란 Domain Specific Language의 약자로, QueryDSL은 **쿼리생성에 특화된 프레임워크**를 뜻합니다.

# QueryDSL을 사용하는 이유

1. 자바 코드로 쿼리를 작성함으로 컴파일 시점에 에러를 잡을 수 있습니다.
2. 복잡한 동적 쿼리를 쉽게 다룰 수 있습니다.

# QueryDSL 동작 방식
![image](https://github.com/user-attachments/assets/8a73443f-11a9-4eb1-b962-9a89fac60452)

# QueryDSL 설정

build.gradle에 추가

```java
//Querydsl 추가
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    annotationProcessor "com.querydsl:querydsl-apt:${dependencyManagement.importedProperties['querydsl.version']}:jakarta"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api"
```

# QueryDSL 적용 예시

```java
@Override
	public Page<Order> searchOrderByUserAndCondition(UUID userId,
		OrderByUserSearchCondition condition,
		Pageable pageable) {

		OrderSpecifier[] orderSpecifiers = createOrderSpecifiers(pageable.getSort());

		// 1. 페이지네이션 + 조건에 맞는 order Id 조회
		List<UUID> orderIds = queryFactory
			.select(order.orderId)
			.from(order)
			.where(
				order.user.userId.eq(userId), //사용자의 주문만 조회
				byUserSearch(condition)
			)
			.orderBy(orderSpecifiers)
			.offset(pageable.getOffset())
			.limit(pageable.getPageSize())
			.fetch();

		if (orderIds.isEmpty()) {
			return new PageImpl<>(Collections.emptyList(), pageable, 0);
		}

		// 2. 주문 ID 기반으로 페치조인 조회
		List<Order> orders = queryFactory
			.selectFrom(order).distinct()
			.leftJoin(order.orderMenus, orderMenu).fetchJoin()
			.leftJoin(orderMenu.menu).fetchJoin()
			.leftJoin(order.restaurant).fetchJoin()
			.where(
				order.orderId.in(orderIds)
			)
			.orderBy(orderSpecifiers)
			.fetch();

		// 3. 카운트 쿼리
		JPAQuery<Long> countQuery = queryFactory
			.select(order.count())
			.from(order)
			.where(
				order.user.userId.eq(userId),
				byUserSearch(condition)
			);

		return PageableExecutionUtils.getPage(orders, pageable, () -> countQuery.fetchOne());
	}

```