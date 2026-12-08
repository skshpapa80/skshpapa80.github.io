---
layout: post
title: "[파이썬/프로젝트] 내 꿈은 건물주! Python으로 내 손으로 만드는 빌딩 관리 시스템 구축 가이드"
date: 2026-08-14
tags: [프로그래밍]
excerpt: "Python"
---

> "건물주는 못 되어도, 빌딩 관리 프로그램 정도는 내 손으로 만들 수 있잖아?"

누구나 한 번쯤 꿈꾸는 "건물주". 하지만 현실의 우리는 매일 코드를 짜는 개발자/엔지니어입니다. 그렇다면 우리만의 방식으로 꿈에 한 걸음 다가서 보면 어떨까요?

오늘부터 진행할 연재 강좌에서는 Python(파이썬)을 활용해 임대료 관리, 입주사 정보 등록, 공과금 계산까지 자동으로 처리해 주는 '스마트 빌딩 관리 시스템'을 직접 구축해 봅니다!

## 🛠️ 어떤 프로그램을 만들게 되나요?

이번 연재를 통해 함께 만들 프로그램의 핵심 기능은 다음과 같습니다.

-   **입주사 및 호수 관리 (CRUD)**: 건물 내 각 호실의 임대 상태와 입주사 정보 관리
-   **임대료 및 관리비 자동 계산**: 계절별 공과금, 사용량 기반 관리비 수식 계산
-   **수납 및 체납 현황 관리**: 이번 달 월세를 낸 곳과 안 낸 곳을 한눈에 확인
-   **월간 수익 리포트 출력**: 이번 달 총 임대 수익 visual 연출 및 텍스트/CSV 리포트 발행

## 🏗️ 전체 시스템 구조 맛보기

우리가 구축할 프로그램은 데이터 관리부터 UI/데이터 시각화까지 체계적으로 구성됩니다.

<table data-path-to-node="13" data-ke-align="alignLeft"><tbody><tr><td><b>구분</b></td><td><b>사용 기술 / 라이브러리</b></td><td><b>핵심 역할</b></td></tr></tbody><tbody><tr><td><span data-path-to-node="13,1,0,0"><b data-index-in-node="0" data-path-to-node="13,1,0,0">Data Logic</b></span></td><td><span data-path-to-node="13,1,1,0">Python DataClass, SQLite / Pandas</span></td><td><span data-path-to-node="13,1,2,0">입주사 데이터 구조화 및 DB 저장</span></td></tr><tr><td><span data-path-to-node="13,2,0,0"><b data-index-in-node="0" data-path-to-node="13,2,0,0">Business Logic</b></span></td><td><span data-path-to-node="13,2,1,0">Python OOP (Object-Oriented)</span></td><td><span data-path-to-node="13,2,2,0">임대료 계산, 체납 이자 산정, 계약 기간 관리</span></td></tr><tr><td><span data-path-to-node="13,3,0,0"><b data-index-in-node="0" data-path-to-node="13,3,0,0">User Interface</b></span></td><td><span data-path-to-node="13,3,1,0">Streamlit or PyQt / Tkinter</span></td><td><span data-path-to-node="13,3,2,0">대시보드 화면 구성 및 데이터 입력</span></td></tr></tbody></table>

## 💻 Step 1. 핵심 데이터 모델링 (Python Code)

가장 먼저 건물의 '호실(Room)'과 '입주사(Tenant)' 정보를 다룰 핵심 클래스를 정의합니다. Python의 dataclass를 사용하면 깔끔하게 객체를 정의할 수 있습니다.

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional

@dataclass
class Room:
    room_number: int         # 호수 (예: 101호)
    area_sqm: float          # 면적 (㎡)
    deposit: int             # 보증금 (원)
    monthly_rent: int        # 월세 (원)
    is_occupied: bool = False # 입주 여부
    tenant_name: Optional[str] = None # 입주사명

class BuildingManager:
    def __init__(self, name: str):
        self.name = name
        self.rooms: dict[int, Room] = {}

    def add_room(self, room: Room):
        self.rooms[room.room_number] = room
        print(f"✅ {room.room_number}호 등록이 완료되었습니다.")

    def calculate_total_expected_income(self) -> int:
        """입주된 방들의 총 월세 수입 계산"""
        return sum(r.monthly_rent for r in self.rooms.values() if r.is_occupied)

# 사용 예시
if __name__ == "__main__":
    my_building = BuildingManager("파이썬 타워")
    
    # 호실 정보 등록
    my_building.add_room(Room(101, 45.5, deposit=10000000, monthly_rent=850000, is_occupied=True, tenant_name="망고 소프트"))
    my_building.add_room(Room(102, 50.0, deposit=15000000, monthly_rent=1000000, is_occupied=False))

    print(f"💰 예상 월 임대 수익: {my_building.calculate_total_expected_income():,}원")
```

## 🚀 앞으로의 강좌 진행 순서

1.  **1편 (현재):** 프로젝트 개요 및 기본 데이터 구조(Class) 설계
2.  **2편:** SQLite 데이터베이스 연동으로 입주사 정보 영구 저장하기
3.  **3편:** Pandas를 활용한 월별 관리비/공과금 자동 계산 로직 작성
4.  **4편:** Streamlit을 활용해 10분 만에 근사한 웹 대시보드 화면 만들기

## 🎯 마치며

진짜 빌딩을 사는 그날까지! 코딩으로 먼저 내 빌딩 관리 시스템을 구축해 보시는 건 어떨까요? 다음 포스팅에서는 **SQLite를 연결하여 입주사 데이터를 안전하게 보관하는 방법**을 다뤄보겠습니다.

질문이나 추가하고 싶은 기능이 있다면 댓글로 언제든 남겨주세요! 😃
