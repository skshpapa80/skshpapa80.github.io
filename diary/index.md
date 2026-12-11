---
layout: page
title: 다이어리
description: "달력에서 날짜를 눌러 그날의 일기를 읽는 선경선향아빠의 다이어리. 2003년부터 이어진 일상 기록."
permalink: /diary/
---

 <style>
    /* 좌: 캘린더 / 우: 일기 (대략 50:50) */
    .diary-split-layout {
        display: flex;
        flex-direction: column;
        gap: 1.25rem;
        width: 100%;
        max-width: 1200px;
        margin: 0 auto;
    }

    @media (min-width: 768px) {
        .diary-split-layout {
            flex-direction: row;
            align-items: stretch;
            gap: 1.5rem;
        }
        .diary-split-layout > .calendar-container,
        .diary-split-layout > .diary-viewer {
            flex: 1 1 0;
            min-width: 0;
        }
    }

    /* 캘린더 컨테이너 */
    .calendar-container {
        width: 100%;
        margin: 0;
        border: 1px solid #e4e0d8;
        border-radius: 14px;
        padding: 20px;
        background-color: #fffdf9;
        box-shadow: none;
    }

    .calendar-header { 
        display: flex; 
        justify-content: space-between; 
        align-items: center; 
        margin-bottom: 20px; 
    }

    .calendar-grid { 
        display: grid; 
        grid-template-columns: repeat(7, 1fr); 
        gap: 10px;             /* 날짜 간격 넓힘 */
    }

    .day-header { 
        font-weight: bold; 
        text-align: center; 
        font-size: 0.9rem; 
        padding-bottom: 10px; 
        color: #77756d;
    }

    .day { 
        border: 1px solid #ece8e0; 
        aspect-ratio: 1 / 1;    /* 날짜 칸을 정사각형으로 유지 */
        display: flex; 
        align-items: center; 
        justify-content: center; 
        cursor: pointer; 
        position: relative; 
        font-size: 1rem;
        border-radius: 4px;
    }

    .day:hover { background-color: #f7e6da; }
    .today { background-color: #f7e6da; font-weight: bold; color: #c8602a; border: 1px solid #c8602a; }
    
    /* 일기 표시 영역 */
    .diary-viewer {
        width: 100%;
        margin: 0;
        padding: 20px;
        border: 1px solid #e4e0d8;
        border-radius: 14px;
        background-color: #fffdf9;
        box-shadow: none;
    }

    @media (max-width: 767px) {
        .diary-viewer {
            border-top: 3px solid #c8602a;
            padding-top: 20px;
        }
    }

    @media (min-width: 768px) {
        .diary-viewer {
            border-left: 3px solid #c8602a;
        }
    }

    .has-diary::after { 
        content: ''; 
        position: absolute; 
        bottom: 8px; 
        width: 6px; 
        height: 6px; 
        background: #c8602a; 
        border-radius: 50%; 
    }
</style>

<div class="about-lead">
    <p>2003년부터 틈틈이 남겨 온 짧은 일기를 달력에 모아 둔 곳이에요. 그날 있었던 일, 회사와 프로젝트 이야기, 두 딸과 보낸 하루 같은 소소한 기록들입니다.</p>
    <p>달력에서 점이 찍힌 날짜를 누르면 그날 쓴 일기가 나타나고, 위쪽 화살표로 달을 넘기며 지난 기록을 볼 수 있어요. 조금 더 긴 일상 이야기는 <a href="{{ '/archive/' | relative_url }}">아카이브</a>의 일상 글에서 볼 수 있어요.</p>
</div>

<div class="diary-split-layout">
    <div class="calendar-container">
        <div class="calendar-header">
            <button id="prevMonth"><</button>
            <h3 id="monthDisplay"></h3>
            <button id="nextMonth">></button>
        </div>
        <div class="calendar-grid" id="calendarGrid">
        </div>
    </div>

    <div class="diary-viewer" id="diaryViewer">
        <h4>날짜를 클릭하면 일기가 표시됩니다.</h4>
        <div id="diaryContent"></div>
    </div>
</div>

<script>
    let currentViewDate = new Date(); // 현재 보고 있는 날짜
    currentViewDate.setDate(1); // 월 이동 시 31일 등에서 달을 건너뛰지 않도록 1일로 고정
    let diaryData = {}; // JSON 데이터를 저장할 객체

    // 빌드 시점에 실제로 있는 월별 일기 파일 목록 (없는 달은 요청하지 않아 404가 나지 않음)
    const diaryFiles = new Set([
        {%- for f in site.static_files -%}
            {%- if f.path contains '/diary/diary_' and f.extname == '.json' -%}"{{ f.name }}",{%- endif -%}
        {%- endfor -%}
    ]);

    // 1. JSON 데이터 불러오기 (diary.json 파일이 같은 경로에 있어야 함)
    async function loadDiaryData() {

        const year = currentViewDate.getFullYear();
        // getMonth()는 0부터 시작하므로 +1 후 2자리 포맷팅
        const month = String(currentViewDate.getMonth() + 1).padStart(2, '0');
    
        // 파일명 생성 예: data/diary_2026_04.json
        const fileName = `diary_${year}_${month}.json`;

        diaryData = {};
        if (!diaryFiles.has(fileName)) {
            renderCalendar(); // 해당 월 일기 파일이 없으면 요청 없이 빈 캘린더만 그림
            return;
        }

        try {
            const response = await fetch(fileName);
            if (!response.ok) throw new Error('파일 없음'); // 해당 월 일기가 없으면 에러 던짐
            diaryData = await response.json();
            renderCalendar(); // 데이터 로드 후 캘린더 그리기
        } catch (error) {
            console.error("데이터 로드 실패:", error);
            renderCalendar(); // 실패해도 캘린더는 그림
        }
    }

    // 2. 캘린더 렌더링 함수
    function renderCalendar() {
        const grid = document.getElementById('calendarGrid');
        const monthDisplay = document.getElementById('monthDisplay');
        
        grid.innerHTML = ''; // 초기화
        
        const year = currentViewDate.getFullYear();
        const month = currentViewDate.getMonth();
        
        monthDisplay.innerText = `${year}년 ${month + 1}월`;

        // 요일 헤더 추가
        const days = ['일', '월', '화', '수', '목', '금', '토'];
        days.forEach(d => {
            const el = document.createElement('div');
            el.className = 'day-header';
            el.innerText = d;
            grid.appendChild(el);
        });

        // 날짜 계산
        const firstDay = new Date(year, month, 1).getDay();
        const lastDate = new Date(year, month + 1, 0).getDate();

        // 1일 앞의 빈칸 채우기
        for (let i = 0; i < firstDay; i++) {
            grid.appendChild(document.createElement('div'));
        }

        // 날짜 채우기
        for (let i = 1; i <= lastDate; i++) {
            const dayEl = document.createElement('div');
            dayEl.className = 'day';
            dayEl.innerText = i;

            // YYYY-MM-DD 형식 문자열 생성
            const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(i).padStart(2, '0')}`;

            // 오늘 날짜 표시
            const today = new Date();
            if (year === today.getFullYear() && month === today.getMonth() && i === today.getDate()) {
                dayEl.classList.add('today');
            }

            // 일기 데이터가 있는지 확인
            if (diaryData[dateStr]) {
                dayEl.classList.add('has-diary');
            }

            // 클릭 이벤트
            dayEl.onclick = () => showDiary(dateStr);
            grid.appendChild(dayEl);
        }

        //표시 일기 지우기
        const viewer = document.getElementById('diaryContent');
        viewer.innerHTML = ``;
    }

    // 3. 일기 표시 함수
    function showDiary(date) {
        const viewer = document.getElementById('diaryContent');
        if (diaryData[date]) {
            viewer.innerHTML = `
                <h3>${diaryData[date].title}</h3>
                <p>${diaryData[date].content}</p>
                ${diaryData[date].link ? `
                    <div style="margin-top: 15px; padding: 10px; background: #f8f9fa;">
                        🔗 관련 링크: <a href="${diaryData[date].link}">
                            ${diaryData[date].link}
                        </a>
                    </div>
                ` : ''}
            `;
        } else {
            viewer.innerHTML = `<p>${date}에 작성된 일기가 없습니다.</p>`;
        }
    }

    // 월 이동 버튼 이벤트
    document.getElementById('prevMonth').onclick = () => {
        currentViewDate.setMonth(currentViewDate.getMonth() - 1);
        loadDiaryData();
    };
    document.getElementById('nextMonth').onclick = () => {
        currentViewDate.setMonth(currentViewDate.getMonth() + 1);
        loadDiaryData();
    };

    // 최초 실행
    loadDiaryData();

</script> 

