<div align="center">

<img src="src/main/resources/static/images/logo/safepet_kakao_icon.png" width="260" alt="SafePet 로고" />

# SafePet

**우리 아이 알레르기 성분을 피해서 고르는 안심 반려동물 쇼핑몰**

반려동물의 알레르기 정보를 등록해 두면, 위험 성분이 든 상품을 **상품 상세 · 장바구니 · 주문 단계에서 미리 경고**해 줍니다.

<img src="https://img.shields.io/badge/Java%2025-007396?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20Boot%204-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" />
<img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/KakaoPay%20API-FFCD00?style=flat-square&logo=kakao&logoColor=black" />

<a href="https://cdn.jsdelivr.net/gh/kim-seung-yeon-0/SafePet@main/docs/demo/SafePet-demo.mp4"><img src="https://img.shields.io/badge/▶_시연_영상-111827?style=for-the-badge" /></a>

<img src="docs/images/SafePet-demo.gif" width="100%" alt="SafePet 전체 시연" />

<sub>관리자 상품 등록 → 반려동물 알레르기 등록 → 검색 · 알레르기 경고 → 장바구니 → 카카오페이 주문 → 배송 상태 변경 → 리뷰 · 주문 취소 (8배속)</sub>

</div>

<br/>

## 📑 목차

1. [프로젝트 소개](#-프로젝트-소개)
2. [팀 구성과 역할](#-팀-구성과-역할)
3. [주요 기능](#-주요-기능)
4. [화면](#-화면)
5. [기술 스택](#-기술-스택)
6. [기술적으로 고민한 부분](#-기술적으로-고민한-부분)
7. [실행 방법](#-실행-방법)
8. [프로젝트 구조](#-프로젝트-구조)

---

## 🐾 프로젝트 소개

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.10.30 ~ 2026.12.07 |
| 인원 | 4명 (풀스택) |
| 형태 | KDT 「AI활용 풀스택 부트캠프」 팀 프로젝트 |

반려동물 사료나 간식을 살 때 보호자는 성분표를 하나하나 확인해야 합니다. 알레르기가 있는 아이라면 더 그렇습니다.
SafePet은 **반려동물별 알레르기 성분을 한 번 등록해 두면**, 쇼핑하는 동안 위험한 상품을 자동으로 알려 주는 쇼핑몰입니다.

---

## 👥 팀 구성과 역할

| 이름 | 담당 | 주요 기능 |
| :---: | --- | --- |
| **김승연** (팀장)<br/>[@kim-seung-yeon-0](https://github.com/kim-seung-yeon-0) | 주문 · 결제 · 리뷰 | 주문서 · 주문 생성 · 주문 내역과 상세 · 주문 취소, 카카오페이 테스트 결제, 배송 상태 관리, 리뷰, 관리자 주문 · 리뷰 관리 |
| **민하연**<br/>[@noeyhm](https://github.com/noeyhm) | 회원 | 회원가입 · 로그인(세션) · 비밀번호 암호화 · 마이페이지 · 회원정보 수정 |
| **소강민**<br/>[@destiny54155415](https://github.com/destiny54155415) | 상품 | 상품 · 카테고리 · 검색 · 상품 상세, 관리자 상품 등록 / 수정 / 삭제 |
| **노경빈**<br/>[@sohyun222222](https://github.com/sohyun222222) | 장바구니 · 찜 | 장바구니 담기 · 수량 변경 · 삭제 · 총금액 계산, 찜하기 / 찜 취소 |

> 팀장은 GitHub 저장소를 만들고, 기능별 브랜치 → Pull Request로 코드를 합치며 충돌을 정리했습니다.

---

## ✨ 주요 기능

| 구분 | 기능 |
| --- | --- |
| 🐶 **반려동물 · 알레르기** | 반려동물 등록(종류 · 이름 · 견종 · 생일 · 몸무게), 알레르기 성분 선택(소고기 · 닭고기 · 연어 등 복수 선택) |
| ⚠️ **알레르기 경고** | 상품 상세에서 장바구니 담기 · 바로 구매 시 경고, 장바구니에 주의 표시, 주문 직전 서버에서 한 번 더 확인 |
| 👤 **회원** | 회원가입 · 로그인 · 마이페이지 · 배송지 관리(카카오 우편번호 검색 · 기본 배송지) |
| 🛍 **상품** | 카테고리별 목록 · 검색 · 정렬 · 상품 상세 |
| 🛒 **장바구니 · 찜** | 담기 · 수량 변경 · 삭제 · 총금액 계산, 찜 목록 |
| 💳 **주문 · 결제** | 주문서 작성, **카카오페이 테스트 결제**(결제 준비 → 승인 → 취소 · 환불), 카드 · 네이버페이 · 토스페이는 모의 결제 |
| 🚚 **배송 상태** | 주문 접수 → 상품 준비 → 배송 중 → 배송 완료, 단계별 시각 기록 |
| ⭐ **리뷰** | 사진 리뷰 작성 · 수정 · 삭제, 별점 평균과 분포, 최신순 · 별점순 · 사진 리뷰 정렬과 페이징 |
| 🛠 **관리자** | 상품 관리, 주문 목록 · 상태별 조회 · 주문번호 검색, 배송 상태 변경, 관리자 취소, 리뷰 관리, 대시보드 |

---

## 🖼 화면

| 반려동물 알레르기 성분 등록 | 상품 상세 |
| :---: | :---: |
| <img src="docs/images/pet-allergy.jpg" width="380" alt="반려동물 알레르기 등록" /> | <img src="docs/images/product-detail.jpg" width="380" alt="상품 상세" /> |
| **알레르기 성분이 겹치면 경고** | **장바구니 알레르기 주의 표시** |
| <img src="docs/images/allergy-alert.jpg" width="380" alt="알레르기 경고" /> | <img src="docs/images/cart-warning.jpg" width="380" alt="장바구니 주의 표시" /> |
| **카카오페이 결제 후 주문 완료** | **관리자 주문 관리 · 대시보드** |
| <img src="docs/images/order-complete.jpg" width="380" alt="주문 완료" /> | <img src="docs/images/admin-orders.jpg" width="380" alt="관리자 주문 관리" /> |
| **리뷰 별점 평균 · 분포 · 정렬** | **주문 취소 · 카카오페이 환불** |
| <img src="docs/images/review-stats.jpg" width="380" alt="리뷰 별점 통계" /> | <img src="docs/images/order-cancel.jpg" width="380" alt="주문 취소" /> |

---

## 🧰 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Java 25, Spring Boot 4, Spring Data JPA, Spring Validation, Spring Security Crypto(비밀번호 암호화) |
| Frontend | Thymeleaf, HTML, CSS, JavaScript |
| Database | MySQL |
| 외부 API | 카카오페이 결제 API(테스트), 카카오 우편번호 서비스, 카카오맵 API (RestClient로 호출) |
| 협업 | Git, GitHub (기능별 브랜치 · Pull Request) |

---

## 💡 기술적으로 고민한 부분

> 주문 · 결제 · 리뷰 파트(김승연)에서 고민한 내용입니다.

### 1. 마지막 재고를 두 명이 동시에 주문하면?

- **문제**: 재고가 1개 남은 상품을 동시에 주문하면 둘 다 재고가 1개라고 읽고 성공해, 재고가 -1이 될 수 있었습니다.
- **해결**: 주문할 때 상품 행을 `PESSIMISTIC_WRITE`(비관적 락)로 잠그고 재고를 확인 · 차감했습니다. 여러 상품을 함께 주문할 때는 **상품 ID 오름차순**으로 잠가서, 서로를 기다리며 멈추는 교착 상태(데드락)를 막았습니다.
- **결과**: 마지막 재고는 한 명만 주문에 성공하고, 나머지는 "재고가 부족합니다" 안내를 받습니다.

### 2. 결제 도중 실패하거나 취소되면?

- 카카오페이 결제창으로 가기 전에 주문을 "결제 대기" 상태로 만들어 **재고를 먼저 확보**합니다.
- 결제를 취소하거나 실패하면 확보했던 재고를 되돌립니다.
- 환불 API 호출이 실패하면 트랜잭션을 롤백해, 주문과 재고가 어긋나지 않게 했습니다.

### 3. 주문 상태와 취소 규칙

- 주문 상태는 접수 → 준비 → 배송 → 완료 순서로 **한 단계씩만** 바뀝니다.
- 회원은 "주문 접수" 상태에서만, 관리자는 배송 시작 전까지만 취소할 수 있습니다.
- 주문 행에도 락을 걸어, 같은 주문을 두 번 취소해서 재고가 두 번 늘어나는 문제를 막았습니다.

### 4. 화면 값을 믿지 않기

- 결제 금액은 화면에서 받은 값이 아니라 **DB 가격으로 서버에서 다시 계산**합니다.
- 주문 처리 후 완료 페이지로 Redirect(PRG 패턴)해서, 새로고침해도 주문이 다시 생기지 않습니다.
- 재고 부족 같은 오류는 주문 · 리뷰 컨트롤러에만 적용한 `@ControllerAdvice`로 안내 화면을 보여줍니다. 다른 팀원 파트에 영향이 없도록 범위를 좁혔습니다.

### 5. 리뷰는 진짜 산 사람만

- 본인이 주문했고 **배송 완료된 상품**에만 리뷰를 쓸 수 있고(주문 상품과 1:1), 같은 상품에 두 번 쓸 수 없습니다.
- 리뷰 사진은 이미지 형식이면서 5MB 이하만 받고, 저장할 때 파일 이름을 새로 만들어 겹치지 않게 했습니다.

### 6. API 키는 Git에 올리지 않기

- 카카오 API 키는 `application-local.properties`로 분리하고 `.gitignore`에 넣었습니다. 대신 키 이름만 적은 예시 파일을 올려 두었습니다.

---

## ▶ 실행 방법

**필요한 것**: JDK 25, MySQL 8

```bash
# 1. 저장소 받기
git clone https://github.com/kim-seung-yeon-0/SafePet.git
cd SafePet

# 2. MySQL에 petshop 데이터베이스 만들기
mysql -u root -p -e "CREATE DATABASE petshop DEFAULT CHARACTER SET utf8mb4;"

# 3. 카카오 API 키 설정 (예시 파일을 복사해서 키 입력)
cp src/main/resources/application-local.properties.example src/main/resources/application-local.properties

# 4. 실행
./gradlew bootRun
```

- 실행 후 http://localhost:8080 으로 접속합니다.
- DB 접속 정보는 `src/main/resources/application.properties`에서 바꿀 수 있습니다.
- 테이블 구조는 [`src/db/petshop_db.sql`](src/db/petshop_db.sql)에 있습니다.

---

## 📁 프로젝트 구조

```
src/main/java/com/example/shopping_project
├── config        # 비밀번호 암호화, 리뷰 이미지 경로, 상품 초기 데이터
├── controller    # member · pet · address · product · cartitem · wishlist · order · review · support
├── dto
├── entity        # Member, Pet, Address, Product, Category, CartItem, Wishlist, Order, OrderItem, Review
├── repository
└── service       # OrderService(재고 락 · 결제 흐름), KakaoPayClient, ReviewService ...
src/main/resources
├── templates     # Thymeleaf 화면
└── static        # css · js · images
```
