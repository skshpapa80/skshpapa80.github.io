---
layout: post
title: "[Delphi] 스트링그리드 - 엑셀 파일 저장"
date: 2021-08-25
tags: [프로그래밍]
excerpt: "Delphi"
---

### 스트링그리드 - 엑셀 파일 저장

![stringgrid](/assets/images/stringgrid.png)

이번엔 스트링그리드의 내용을 엑셀파일로 저장하는 코드 입니다. 

위와 같은 화면의 예제 프로그램이며 저장 버튼을 구현합니다. 

```pascal
procedure TForm1.Button1Click(Sender: TObject);
begin
    with TSaveDialog.Create(self) do begin
        if Execute then begin
            // Excel 저장
            SaveXls(Filename);
        end;
    end;
end;
```

엑셀 저장 함수 

이번에도 Excel.Automation 을 사용합니다. 

아래 소스에서 khGrid1 은 스트링 그리드 입니다. 

```pascal
function TForm1.SaveXls(SaveName: String): Boolean;
var
    oXL, wb, Range: OleVariant;
    arrData: Variant;
    i, j: Integer;
begin
    Result := False;
    if SaveName = '' then Exit;

    // Data Area Make
    arrData := VarArrayCreate([1, khGrid1.RowCount, 1, khGrid1.ColCount], varVariant);

    // Data Binding
    for i := 1 to khGrid1.RowCount do
        for j := 1 to khGrid1.ColCount do
            arrData[i, j] := khGrid1.Cells[j-1, i-1];

    // Initial Excel
    try
        oXL := CreateOLEObject('Excel.Application');
    except
        Exit;
    end;

    oXL.Visible := False;
    oXL.DisplayAlerts := False;

    // Workbook add
    wb := oXL.Workbooks.Add;

    // Workbook Range Setting
    Range := wb.WorkSheets[1].Range[wb.WorkSheets[1].Cells[1, 1],
                                 wb.WorkSheets[1].Cells[khGrid1.RowCount, khGrid1.ColCount]];

    // Workbook Value Insert
    Range.Value := arrData;

    // Complete
    oXL.Workbooks[1].SaveAs(SaveName);
    oXL.WorkBooks.Close;
    oXL.Quit;
    oXL := unassigned;
    Result := True;
end;
```

저장후 엑셀파일로 열어 본 화면 

![excel](/assets/images/stringgrid_excel.png)


기능이 적어서 가벼운 그리드인 스트링그리드(TStringGrid)를 제어하는 법을 간단히 정리해 보았습니다.


### 1. 스트링 그리드 ROW 삭제
```pascal
var
  i: Integer;
begin
  // String Grid ROW 삭제
  for i := StringGrid5.Row to StringGrid5.RowCount - 2 do
    StringGrid5.Rows[i].Assign(StringGrid5.Rows[i + 1]);

  StringGrid5.RowCount := StringGrid5.RowCount - 1;
``` 

### 2. 컬럼 숨기기
```pascal
StringGrid5.Colwidths[3] := -1;
``` 

### 3. 그리드 중간에 빈ROW 삽입하기
```pascal
TStringGridMove = class(TStringGrid)
public
  procedure RowMoved(FromIndex, ToIndex: Longint);
end;

procedure TStringGridMove.RowMoved(FromIndex, ToIndex: Integer);
begin
  inherited;
end;

// 예제
TStringGridMove(StringGrid1).RowCount = TStringGridMove(StringGrid1).RowCount + 1
TStringGridMove(StringGrid1).RowMoved(TStringGridMove(StringGrid1).RowCount, 3);
```

