# 설계 대비 API 구현율

1. 프로젝트 시작 전 API 문서
    - [(1) API 명세서](https://github.com/I-Oteam/order-management-platform/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EA%B3%84#api-%EB%AA%85%EC%84%B8%EC%84%9C)

2. 프로젝트 마감 시점 API 구현<br>
    - AiController.java<br>
    ├── POST APIs: 1<br>
    - CategoryController.java<br>
    ├── GET APIs: 2<br>
    ├── POST APIs: 1<br>
    ├── PATCH APIs: 1<br>
    └── DELETE APIs: 1<br>
    - MenuController.java<br>
    ├── GET APIs: 2<br>
    ├── POST APIs: 1<br>
    ├── PATCH APIs: 2<br>
    └── DELETE APIs: 1<br>
    - OrderController.java<br>
    ├── GET APIs: 4<br>
    ├── POST APIs: 1<br>
    ├── PATCH APIs: 1<br>
    └── DELETE APIs: 1<br>
    - PaymentController.java<br>
    ├── GET APIs: 4<br>
    ├── POST APIs: 1<br>
    ├── PATCH APIs: 1<br>
    └── DELETE APIs: 1<br>
    - RestaurantController.java<br>
    ├── GET APIs: 4<br>
    ├── POST APIs: 1<br>
    ├── PATCH APIs: 1<br>
    └── DELETE APIs: 1<br>
    - ReviewController.java<br>
    ├── GET APIs: 4<br>
    ├── POST APIs: 1<br>
    ├── PATCH APIs: 1<br>
    └── DELETE APIs: 1<br>
    - UserController.java<br>
    ├── GET APIs: 2<br>
    ├── POST APIs: 2<br>
    └── DELETE APIs: 1<br><br>
    ==========================<br>
    API Statistics<br>
    ==========================<br>
    - GET APIs: 22
    - POST APIs: 9
    - PATCH APIs: 7
    - DELETE APIs: 7
    - Total APIs: 45<br>
    ==========================

3. 구현률 계산

     **설계 vs. 구현 현황**

    | API 유형 | 설계 개수 | 구현 개수 | 구현률 (%) |
    | --- | --- | --- | --- |
    | GET | 22 | 22 | 100% |
    | POST | 9 | 9 | 100% |
    | PATCH | 7 | 7 | 100% |
    | DELETE | 7 | 7 | 100% |
    | **총합** | 45 | **45** | 100% |

    전체 구현률: 100%