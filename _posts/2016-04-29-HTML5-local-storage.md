---
layout: post
title: "로컬 스토리지(Local Storage) 완벽 가이드"
date: 2016-04-29
tags: [프로그래밍]
excerpt: "HTML5"
---

### 웹 브라우저에 데이터를 영구 저장하는 방법
웹 애플리케이션을 개발하다 보면 사용자의 설정 정보, 최근 검색 기록, 장바구니 데이터 등 다양한 정보를 저장해야 하는 경우가 많습니다. 일반적으로 세션(Session)을 사용할 수 있지만 데이터 용량의 제한이 있거나 브라우저를 종료해도 데이터를 유지해야 할 때는 로컬 스토리지(Local Storage) 가 매우 유용한 선택지입니다.

이번 글에서는 로컬 스토리지의 개념부터 사용법, 활용 예제, 주의사항까지 자세히 알아보겠습니다.

### 로컬 스토리지(Local Storage)란?
로컬 스토리지는 HTML5에서 제공하는 웹 스토리지(Web Storage) API의 하나로, 웹 브라우저 내부에 데이터를 저장할 수 있는 기능입니다.

쿠키(Cookie)와 비슷한 역할을 하지만 다음과 같은 장점이 있습니다.

### 로컬 스토리지 특징

* 브라우저에 영구 저장 가능
* 브라우저를 종료해도 데이터 유지
* 서버로 전송되지 않아 네트워크 부담 감소
* 쿠키보다 큰 저장 공간 제공 (약 5MB~10MB)
* Key-Value 형태로 저장

예를 들어 사용자가 다크 모드를 선택했다면 다음 접속 시에도 다크 모드를 유지시킬 수 있습니다.

### 세션, 쿠키, 로컬 스토리지 비교
|구분|세션|쿠키|로컬 스토리지|
|---|---|---|---|
|저장 위치|서버|클라이언트|클라이언트|
|저장 용량|	서버 설정에 따라 다름|	약 4KB|	약 5~10MB|
|만료 여부|	세션 종료 시|	지정 가능|	직접 삭제 전까지 유지|
|서버 전송|	필요|	매 요청마다 전송|	전송 안 됨|
|사용 목적|	로그인 정보|	인증, 추적|	설정값, 캐시 데이터|

### 로컬 스토리지 데이터 저장하기
기본적인 사용 방법은 매우 간단합니다.

```javascript
// 데이터 저장
localStorage.setItem('A', 'AAA');
localStorage.setItem('B', 'BBB');
```

크롬 개발자 도구(F12)를 열고

```text
Application 
 └ Storage 
   └ Local Storage
```

메뉴를 확인하면 저장된 데이터를 볼 수 있습니다.

### 저장된 데이터 불러오기
저장된 값은 Key를 이용하여 읽어올 수 있습니다.

```javascript
var A = localStorage.getItem('A');

console.log(A);
```

### 데이터 수정하기
같은 Key로 다시 저장하면 기존 데이터가 덮어쓰기 됩니다.

```javascript
localStorage.setItem('A', 'HELLO');

console.log(localStorage.getItem('A'));
```

### 데이터 삭제하기
특정 데이터만 삭제할 수 있습니다.

```javascript
localStorage.removeItem('A');
//모든 데이터 삭제하기
localStorage.clear();
```

모든 로컬 스토리지 데이터가 제거됩니다.

주의로 동일한 도메인 내 저장된 모든 데이터가 삭제됩니다.

### 저장된 데이터 개수 확인

```javascript
console.log(localStorage.length);
```

### 키(Key) 확인하기

```javascript
console.log(localStorage.key(0));
```

인덱스를 통해 Key 이름을 확인할 수 있습니다.

예제

```javascript
for(let i = 0; i < localStorage.length; i++)
{
    console.log(localStorage.key(i));
}
```

### 객체(Object) 저장하기
초보 개발자들이 가장 많이 실수하는 부분입니다.

로컬 스토리지는 문자열(String)만 저장할 수 있기 때문에 객체를 그대로 저장하면 안 됩니다.

잘못된 예

```javascript
let user = {
    name: "홍길동",
    age: 30
};

localStorage.setItem("user", user);
```

올바른 예

```javascript
let user = {
    name: "홍길동",
    age: 30
};

localStorage.setItem(
    "user",
    JSON.stringify(user)
);
```

읽어 올 때

```javascript
let userData =
    JSON.parse(
        localStorage.getItem("user")
    );

console.log(userData.name);
```

### 배열(Array) 저장하기
배열 또한 JSON 형식으로 저장합니다.

```javascript
let fruits = [
    "Apple",
    "Banana",
    "Orange"
];

localStorage.setItem(
    "fruits",
    JSON.stringify(fruits)
);
```

불러 오기

```javascript
let fruits =
    JSON.parse(
        localStorage.getItem("fruits")
    );

console.log(fruits);
```

### 로컬 스토리지를 더욱 편리하게 사용하는 라이브러리
로컬 스토리지를 보다 효율적으로 관리하기 위한 다양한 라이브러리가 존재합니다.

대표적으로 basket.js 라이브러리가 있습니다.

GitHub Repository

[👉 basket.js GitHub](https://github.com/addyosmani/basket.js)

#### basket.js란?
basket.js는 자바스크립트 파일을 로컬 스토리지에 캐싱하여 웹사이트 성능을 향상시키는 라이브러리입니다.

#### 주요 기능

* JavaScript 파일 캐싱
* HTTP 요청 감소
* 페이지 로딩 속도 개선
* 버전 관리 지원
* 로컬 스토리지 기반 저장

#### 사용 예

```javascript
basket.require({
    url: 'app.js',
    key: 'app',
    execute: true
});
```

### 로컬 스토리지 사용 시 주의사항
#### 1. 민감한 정보 저장 금지

다음과 같은 정보는 저장하면 안 됩니다.

* 비밀번호
* JWT 토큰
* 주민등록번호
* 카드 정보
* 개인정보

브라우저 개발자 도구만 열면 누구나 확인 가능하기 때문입니다.

#### 2. 저장 용량 제한

브라우저마다 차이가 있지만 일반적으로 5MB~10MB 정도의 저장 공간을 제공합니다.

대용량 파일 저장에는 적합하지 않습니다.

#### 3. 문자열만 저장 가능

객체나 배열은 반드시 `JSON.stringify()`로 저장하고, 읽을 때는 `JSON.parse()`를 사용합니다.

### 마무리
로컬 스토리지는 웹 브라우저에 데이터를 영구적으로 저장할 수 있는 강력한 기능입니다. 세션보다 오래 데이터를 유지할 수 있으며, 쿠키보다 큰 저장 공간을 제공하여 사용자 설정, 최근 검색 기록, 장바구니 정보, 임시 캐시 등 다양한 기능 구현에 활용됩니다.

다만 민감한 정보를 저장하지 말고, 저장 용량 제한을 고려하여 사용하는 것이 중요합니다. 또한 객체와 배열을 저장할 때는 반드시 JSON.stringify()와 JSON.parse()를 활용해야 합니다.

웹 개발을 진행한다면 로컬 스토리지는 반드시 익혀야 하는 핵심 기술 중 하나이며, 적절하게 활용하면 사용자 경험(UX)과 애플리케이션 성능을 크게 향상시킬 수 있습니다. 🚀