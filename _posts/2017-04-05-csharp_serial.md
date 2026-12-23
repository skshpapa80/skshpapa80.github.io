---
layout: post
title: "[C#] SerialPort 사용하기"
date: 2017-04-05
tags: [프로그래밍]
excerpt: "C#, SerialPort"
---

SerialPort 를 사용할 일이 생겼는데  
C# 에서 간단히 처리 가능하네요.  
`using System.IO.Ports;` 를 추가하면  
SerialPort 클래스를 사용할 수 있습니다.

```csharp
private SerialPort ComPort = null; // ComPort 선언

ComPort = new SerialPort("COM1", 9600, Parity.None, 8, StopBits.One); // ComPort 객체 생성
ComPort.DataReceived += new SerialDataReceivedEventHandler(ComPort_DataReceived); // 데이터 받는 이벤트 연결
ComPort.Open(); // ComPort 오픈

// ComPort 데이터 받는 이벤트
void ComPort_DataReceived(object sender, SerialDataReceivedEventArgs e)
{
    string data = ComPort.ReadExisting(); // 데이터 받아오기
}

// ComPort 로 값 쓰기
ComPort.Write("1");

// ComPort 객체 닫기
if (ComPort.IsOpen)
{
    ComPort.Close();
}
```

SerialPort 클래스를 이용하면 ComPort 제어를 쉽게 할 수 있습니다.
