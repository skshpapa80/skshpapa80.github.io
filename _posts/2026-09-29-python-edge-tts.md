---
layout: post
title: "Python edge-tts로 텍스트를 음성 파일(MP3)로 저장하기"
date: 2026-09-29
tags: [프로그래밍]
excerpt: "Python"
---

최근 AI 음성 기술이 발전하면서 텍스트를 자연스러운 음성으로 변환하는 TTS(Text To Speech) 기능을 다양한 프로젝트에 활용할 수 있게 되었습니다.

이번 글에서는 Microsoft Edge에서 사용하는 음성 엔진을 활용하는 **edge-tts** 라이브러리를 사용하여 입력한 문장을 MP3 파일로 저장하는 방법을 알아보겠습니다.

#### edge-tts란?

edge-tts는 Microsoft Edge의 온라인 음성 합성 서비스를 사용할 수 있도록 만든 Python 라이브러리입니다.

특징은 다음과 같습니다.

-   무료 사용 가능
-   다양한 언어 지원
-   자연스러운 음성 품질
-   MP3 파일 생성 가능
-   Python에서 간단하게 사용 가능

#### 개발 환경

본 강좌는 아래 환경에서 테스트했습니다.

-   Windows 11
-   Python 3.10 이상
-   edge-tts 최신 버전

#### edge-tts 설치

먼저 pip를 이용하여 edge-tts를 설치합니다.

```bash
pip install edge-tts
```

설치 확인

```bash
pip show edge-tts
```

#### 가장 간단한 예제

아래 코드는 문자열을 MP3 파일로 저장합니다.

```python
import asyncio
import edge_tts

TEXT = "안녕하세요. Python edge-tts 예제입니다."
VOICE = "ko-KR-SunHiNeural"

async def main():
    communicate = edge_tts.Communicate(TEXT, VOICE)
    await communicate.save("output.mp3")

asyncio.run(main())
```

```python
VOICE = "ko-KR-SunHiNeural"
```

한국어 여성 음성을 사용합니다.

대표적인 한국어 음성

<table data-ke-align="alignLeft" data-ke-style="style14"><tbody><tr><td>음성</td><td>설명</td></tr><tr><td>ko-KR-SunHiNeural</td><td>여성</td></tr><tr><td>ko-KR-InJoonNeural</td><td>남성</td></tr></tbody></table>

텍스트 설정

```python
TEXT = "안녕하세요. Python edge-tts 예제입니다."
```

음성으로 변환할 문장입니다.

MP3 저장

```python
await communicate.save("output.mp3")
```

생성된 음성을 MP3 형태로 저장합니다.

#### 사용자 입력을 받아 저장하기

프로그램 실행 후 사용자가 문장을 입력하면 MP3 파일로 저장되는 예제입니다.

```python
import asyncio
import edge_tts

VOICE = "ko-KR-SunHiNeural"

async def text_to_speech(text):
    communicate = edge_tts.Communicate(text, VOICE)
    await communicate.save("speech.mp3")

text = input("문장을 입력하세요 : ")

asyncio.run(text_to_speech(text))

print("음성 파일이 저장되었습니다.")
```

#### 파일 내용을 읽어 음성으로 저장하기

텍스트 파일의 내용을 읽어서 TTS를 생성할 수도 있습니다.

예제 텍스트 파일

```text
Sample.txt

파이썬으로 텍스트를 읽어 음성 파일로 만드는 예제입니다.
```

코드

```python
import asyncio
import edge_tts

VOICE = "ko-KR-SunHiNeural"

async def main():

    with open(
        "sample.txt",
        "r",
        encoding="utf-8"
    ) as f:
        text = f.read()

    communicate = edge_tts.Communicate(
        text,
        VOICE
    )

    await communicate.save(
        "sample.mp3"
    )

asyncio.run(main())
```

#### 음성 속도 조절

말하는 속도를 변경할 수 있습니다.

느리게 읽기

```python
communicate = edge_tts.Communicate(
    TEXT,
    VOICE,
    rate="-20%"
)
```

빠르게 읽기

```python
communicate = edge_tts.Communicate(
    TEXT,
    VOICE,
    rate="+30%"
)
```

음성 볼륨 조절

```python
communicate = edge_tts.Communicate(
    TEXT,
    VOICE,
    volume="+20%"
)
```

음성 높이(Pitch) 조절

```python
communicate = edge_tts.Communicate(
    TEXT,
    VOICE,
    pitch="+5Hz"
)
```

#### 실전 활용 사례

edge-tts는 다음과 같은 프로젝트에 활용할 수 있습니다.

-   유튜브 자동 나레이션
-   블로그 음성 제공
-   안내 방송 생성
-   AI 챗봇 음성 응답
-   학습용 음성 자료 제작
-   오디오북 생성
-   스마트 홈 음성 알림

#### 마무리

이번 글에서는 Python의 **edge-tts** 라이브러리를 이용해 텍스트를 MP3 음성 파일로 저장하는 방법을 알아보았습니다.

핵심은 단 세 단계입니다.

1.  edge-tts 설치
2.  텍스트 입력
3.  MP3 파일 저장

몇 줄의 코드만으로도 매우 자연스러운 음성 파일을 생성할 수 있기 때문에 자동화 프로젝트, 블로그 음성 서비스, 유튜브 나레이션 제작 등에 활용하기 좋습니다.

특히 Python 자동화와 함께 사용하면 **"텍스트 파일 → 음성 생성 → 동영상 제작"** 과 같은 AI 콘텐츠 제작 파이프라인을 쉽게 구축할 수 있습니다.
