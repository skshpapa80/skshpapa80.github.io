---
layout: post
title: "PSP Homebrew – 한글출력, 이미지처리, 키입력 소스"
date: 2022-11-13
tags: [프로그래밍]
excerpt: "PSP"
---

<p align="center"><img src="/assets/images/psp-homebrew.png" alt="PSP"/></p>

PPSSPP에서 실행한 스크린샷

예전에 PSP 개발환경 포스트를 작성한 적이 있습니다. 그래서 예전에 작업했던 파일을 찾아서 샘플(?) 하나 정리해서 올립니다.

#### Homebrew 설명

-   한글 출력하는 부분
-   갤러그 이미지 그림 표시하는 부분
-   방향키 처리하는 부분이 구현되어 있습니다

#### PSP 개발 정보

개발환경

[https://skshpapa80.github.io/2013/03/07/psp-toolkit/](https://skshpapa80.github.io/2013/03/07/psp-toolkit/)

SDK 프로그래밍

[https://skshpapa80.github.io/2021/05/24/psp-sdk-uesd/](https://skshpapa80.github.io/2021/05/24/psp-sdk-uesd/)

#### 소스 컴파일 및 실행방법

1.  개발환경을 다운받고 pspdev 폴더에 압축을 풀고
2.  pspdev 폴더로 이동한 후 StartCmd.bat 실행한 후 소스 폴더로 이동(CD CMD) 그리고 make 명령어를 실행하면 빌드됩니다.
3.  make 가 성공하면 EBOOT.PBP 파일이 생기는데
4.  PPSSPP -> memstick 폴더 -> PSP -> GAME -> 폴더를 하나 생성한 후 EBOOT.PBP 파일을 복사해 넣고
5.  PPSSPP를 실행하면 홈브류에서 보입니다.

소스 재빌드하고 실행하는데 정말 편하네요 PPSSPP가 짱인듯

예전에 테스트할 때 빌드한 후 PSP에 옮겨서 실행해보고 안되면 다시 해보고 이걸 수도 없이 반복했는데요!!!

이제는 그럴 필요 없는 듯 ㅠ.ㅠ

소스는 C로 작성되어 있습니다.

airplane.h 파일이 이미지를 코드로 변환해 놓은 파일입니다.

#### 소스 링크

[https://github.com/skshpapa80/psp\_homebrew/tree/main/airplane](https://github.com/skshpapa80/psp_homebrew/tree/main/airplane)
