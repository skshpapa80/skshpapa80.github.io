---
layout: post
title: "[Python] 기초 소스"
date: 2017-08-03
tags: [프로그래밍]
excerpt: "Python"
---

### 1 프로그램의 기초 Hello 찍기

```python
#Hello Print
hello = "Hello"
print(hello)

a = 'Python'
print(a*2) # 실행결과 PythonPython
```

### 2 줄바꿈 없이 출력

```python
# print hello world
print("hello", end='') #줄바꿈 없이 출력 
print(" world")
```

### 3 if 문 공부 

```python
#if 문 공부 
a = 3
if a > 1:
    print('a > 1')
```

### 4 출력문 기초 

```python
print("=" * 50)
print("My Program")
print("=" * 50)
```

### 5 원면적 계산

반지름을 입력하면 원면적을 계산해주는 프로그램

```python
import math

print("-- 원 면적 계산 프로그램 --")
r = float(input(" 반지름 입력 : "))

cal = math.pi*r*r    #r*r==r**2
print("반지름 : ", r, ", 원면적 : ", cal)
```

### 6 삼각함수 구하기

상수를 입력하면 삼각함수를 구해주는 프로그램

```python
import math
print("-- 삼각함수 구하기 --")
degree = float(input(" 상수 입력 : "))
rad = math.pi * degree /180.0

print(" sin : ", math.sin(rad))
print(" cos : ", math.cos(rad))
print(" tan : ", math.tan(rad))
```

### 7 BMI 계산기

```python
print("-- BMI 계산기 --")
 
num1 = input("키를 입력하세요. : ")
num2 = input("몸무게를 입력하세요. : ")
 
key = int(num1) / 100 #m 환산된 키
weight = int(num2) #몸무게
 
key = key * key #bmi 식 의 키
bmi = weight / key
 
# bmi 결과 
if bmi <= 18.5:
  result = '저체중'
elif bmi > 18.5 and bmi <= 23:
  result = '정상'
elif bmi > 23 and bmi <= 25:
  result = '과체중'
elif bmi > 25 and bmi <= 30:
  result ='경도비만'
else:
  result = '중등비만'
 
# bmi 결과 출력
print("-- BMI 결과 :", result)
```

파이썬 공부하면서 만들었던 소스들
github 에서 관리 합니다.

[https://github.com/skshpapa80/python_study](https://github.com/skshpapa80/python_study)
