---
layout: post
title: "[MySQL] SQL 배치 작업 하기"
date: 2017-02-03
tags: [프로그래밍]
excerpt: "MySQL, 배치 작업"
---

리눅스에서는 cron 이라는 좋은 툴이 있으니 넘어가고  
윈도우에서 MySQL 배치 작업을 하는 방법을 소개합니다.

MySQL 윈도우 버전을 설치하면 MySQL Command Line Tool이 같이 설치됩니다.  
이 툴을 사용하여 배치 작업을 할 예정인데요.  
배치 작업을 위해 두 개의 파일이 필요합니다.

- bat 확장자를 가진 배치 파일
- 실행될 SQL 이 저장된 파일

**1. bat 파일 만들기** (예: MYSQL\_BATCH.bat)

우선 bat 파일을 하나 만들고 다음과 같이 코딩합니다.

```batch
C:\PROGRA~1\MySQL\MYSQLS~1.1\bin\mysql.exe -u아이디 -p패스워드 < runsql.sql
```

(MySQL 설치 위치는 설치 환경에 따라 다를 수 있습니다!)  
bat 파일을 저장합니다.

**2. SQL 파일 만들기** (예: runsql.sql)

runsql.sql 파일에 실행할 대상의 SQL 들을 정리해서 입력합니다.

**3. 테스트**

미리 작성한 SQL 문을 테스트합니다.

**4. 예약 설정**

마지막으로 윈도우 제어판에 가서 예약을 설정합니다.  
이때 처음 작성한 bat 파일을 원하는 시간에 동작하도록 설정하면  
사용자가 원하는 시간에 실행되는 배치 작업이 완성됩니다.
