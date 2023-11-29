미니프로젝 API 명세서

### BASE URL : https://api.hitit7mini.store

## 숙소(Accommodation)
* [`/api/accommodations` - 숙소 검색](숙소검색)
* [`/api/accommodations/{숙소 id}` - 숙소 단일 조회](숙소단일조회)
* [`/api/accommodations/{숙소 id}/roomtypes` - 숙소 객실 타입 조회](숙소객실타입조회)

## 객실 타입(RoomType)
* [`/api/roomtypes/{객실 타입 id}` - 객실 타입 단일 조회](객실타입단일조회)

## 회원(Member)
* [`/api/members/signup` - 회원가입](회원가입)
* [`/api/members/login` - 로그인](로그인)
* [`/api/members/mypage` - 회원 정보 조회](회원정보조회)
* [`/api/members/orders` - 회원 주문 내역 조회](회원주문내역조회)

## 장바구니(Cart)
* [`/api/carts` - 장바구니 담기](장바구니담기)
* [`/api/carts` - 장바구니 조회](장바구니조회)
* [`/api/carts/{장바구니 아이템 id}` - 장바구니 아이템 삭제](장바구니아이템삭제)
* [`/api/carts` - 장바구니 전체 삭제](장바구니전체삭제)

## 주문(Order)
* [`/api/orders` - 주문](주문)
* [`/api/orders/{주문 id}` - 주문 조회](주문조회)

## 공통 예외 응답 정리
* [공통 예외 응답](공통예외응답)

## 등록
* [`/api/accommodations` - 숙소 등록](숙소등록)
* [`/api/roomtypes` - 객실 타입 등록](객실타입등록)
