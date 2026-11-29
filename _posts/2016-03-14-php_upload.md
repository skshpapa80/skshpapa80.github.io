---
layout: post
title: "PHP 파일 업로드 구현하기 (초보자용 예제)"
date: 2016-03-14
tags: [프로그래밍]
excerpt: "PHP"
---

웹사이트에서 사용자가 사진이나 문서를 업로드할 수 있도록 하는 기능은 매우 자주 사용됩니다. PHP에서는 $_FILES 배열과 move_uploaded_file() 함수를 이용하여 간단하게 파일 업로드를 구현할 수 있습니다.

이번 포스팅에서는 파일 업로드 입력 폼을 만들고, 서버에 파일을 저장하는 방법을 단계별로 알아보겠습니다.

### 파일 업로드 입력 폼 만들기 (input.php)

먼저 사용자가 파일을 선택할 수 있는 업로드 폼을 작성합니다.

```html
<form name="form_name" method="post" action="upload.php" encType="multipart/form-data">
<label>Photo</label> 
<input type="file" name="photofile" placeholder="Photo"> 
<button type="submit">업로드</button> 
</form>
```

### 주요 속성 설명

|속성	|설명|
|------|---|
|method="post"|파일 데이터 전송 시 반드시 POST 방식 사용|
|action="upload.php"|업로드 처리 페이지 지정|
|enctype="multipart/form-data"|파일 업로드 시 필수 속성|
|input type="file"|파일 선택 컨트롤 생성|

> 주의: 파일 업로드 기능을 사용할 때는 반드시 enctype="multipart/form-data"를 지정해야 합니다.

### 업로드 처리 페이지 작성하기 (upload.php)

사용자가 파일을 선택하고 업로드 버튼을 누르면 upload.php에서 파일을 받아 처리합니다.

```php
<?php

// 업로드 폴더 지정
$uploads_dir = '../file';

// 임시 파일명
$tmp_name = $_FILES["photofile"]["tmp_name"];

// 원본 파일명
$name = $_FILES["photofile"]["name"];

// 파일 크기
$file_size = $_FILES["photofile"]["size"];

// 파일 이동
if(move_uploaded_file($tmp_name, "$uploads_dir/$name"))
{
    echo "파일 업로드 성공";
}
else
{
    echo "파일 업로드 실패";
}

?>
```

### 코드 분석

#### 임시 파일 경로 얻기

```php
$tmp_name = $_FILES["photofile"]["tmp_name"];
```

사용자가 업로드한 파일은 먼저 PHP의 임시 폴더에 저장됩니다.

#### 업로드한 파일 이름 얻기

```php
$name = $_FILES["photofile"]["name"];
```

사용자가 선택한 원본 파일명을 가져옵니다.

#### 파일 크기 확인

```php
$file_size = $_FILES["photofile"]["size"];
```

업로드된 파일의 크기를 바이트(Byte) 단위로 가져옵니다.

#### 서버 폴더로 파일 이동

```php
move_uploaded_file($tmp_name, "$uploads_dir/$name")
```

임시 폴더에 저장된 파일을 실제 저장 폴더로 이동시키는 함수입니다.

### 업로드 전 반드시 확인할 사항

#### 업로드 폴더 생성

프로젝트 구조 예시

```text
project
│
├── input.php
├── upload.php
│
└── file
```

file 폴더가 존재하지 않으면 업로드가 실패합니다.

#### 폴더 쓰기 권한 확인

리눅스 서버의 경우 업로드 디렉터리에 쓰기 권한이 있어야 합니다.

```bash
chmod 755 file
```

### 보안 강화를 위한 개선 예제
실제 서비스에서는 동일한 파일명이 존재하거나 악성 파일 업로드 문제가 발생할 수 있습니다.

아래와 같이 파일명을 변경하여 저장하는 것이 좋습니다.

```php
<?php

$uploads_dir = '../file';

$tmp_name = $_FILES["photofile"]["tmp_name"];
$orig_name = $_FILES["photofile"]["name"];

$ext = pathinfo($orig_name, PATHINFO_EXTENSION);

$new_name = date("YmdHis") . "_" . uniqid() . "." . $ext;

if(move_uploaded_file($tmp_name, $uploads_dir . "/" . $new_name))
{
    echo "파일 업로드 성공";
}
else
{
    echo "파일 업로드 실패";
}

?>
```

### 마무리
PHP에서 파일 업로드 기능은 $_FILES 배열과 move_uploaded_file() 함수만으로도 손쉽게 구현할 수 있습니다.

핵심 순서는 다음과 같습니다.

1. 업로드 폼 작성
2. enctype="multipart/form-data" 설정
3. $_FILES로 파일 정보 가져오기
4. move_uploaded_file()로 실제 저장
5. 업로드 성공 여부 확인

실제 서비스에서는 파일 확장자 검사, 파일 크기 제한, 이미지 파일 여부 확인, 파일명 변경 등의 보안 기능을 반드시 추가하여 사용하는 것을 권장합니다.
