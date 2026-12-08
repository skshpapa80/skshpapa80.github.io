---
layout: post
title: "[Delphi] 웹으로 파일 전송(POST) 하는 프로그램"
date: 2021-06-17
tags: [프로그래밍]
excerpt: "Delphi"
---

### 웹으로 파일 전송(POST) 하는 프로그램

예전에 홈페이지나 블로그에 파일을 전송하는 

프로그램을 만든 적이 있었는데 

그때 소스를 정리해서 올립니다. 

​

### 폴더 선택

폴더 선택 다이얼로그가 나와서 PC의 폴더를 

선택하는 코드(SelectDirectory 사용)

```pascal
const
    SELDIRHELP = 1000;
var
    Dir: String;
    OSVersionInfo: TOSVersionInfo;
begin
    // 폴더 선택
    // 작업 경로 설정
    Dir := CurPath;
    OSVersionInfo.dwOSVersionInfoSize := sizeof(TOSVersionInfo);
    GetVersionEx(OSVersionInfo);
    if OSVersionInfo.dwPlatformId = VER_PLATFORM_WIN32_NT then begin
        if SelectDirectory('폴더 찾아보기','',Dir) then begin
            if Dir[Length(Dir)] <> '\' then
                Dir := Dir + '\';
            CurPath := Dir;
            LoadFileList(CurPath);
        end;
    end
    else begin
        if SelectDirectory(Dir,[sdAllowCreate, sdPerformCreate, sdPrompt],SELDIRHELP) then begin
            if Dir[Length(Dir)] <> '\' then
                Dir := Dir + '\';
            CurPath := Dir;
            LoadFileList(CurPath);
        end;
    end;
```

### 선택된 폴더에서 파일 읽어 오기

폴더 내의 파일 목록을 읽어오기 위해

TSearchRec 사용

```pascal
procedure TfrmMain.LoadFileList(Path: String);
var
    SearchRec: TSearchRec;
    ListItem: TListItem;
begin
    if Path = '' then Exit;

    FileList.Clear;
    // 여기에서는 이미지라 *.jpg, *.* 하면 모든 파일을 가져옴
    if FindFirst(Path + '*.jpg',faAnyFile,SearchRec) = 0 then begin
        repeat
            FileList.Add(SearchRec.Name);
        Until (FindNext(SearchRec) <> 0);
        FindClose(SearchRec);
    end;
end;
```

### 웹페이지로 POST 전송하기

idHTTP를 사용하여 파일 목록의 파일들을 한 번에 전송

```pascal
var
    i : integer;
    DataStream : TidMultiPartFormDataStream;
    rs: TMemoryStream;
begin
    // 업로드

    ProgressBar1.Min := 0;
    ProgressBar1.Position := 0;
    ProgressBar1.Max := FileList.Count;

    for i := 0 to FileList.Count - 1 do begin
    //for i := 0 to 9 do begin

        try
            DataStream := TIdMultiPartFormDataStream.Create;
            rs := TMemoryStream.Create;

            IdHTTP1.Request.UserAgent := 'Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; rv:1.9.2.3) Gecko/20100401';
            idHTTP1.Request.ContentType := DataStream.RequestContentType;
            DataStream.AddFormField('title',ExtractFileName(FileList.Strings[i]));
            DataStream.AddFormField('tag','태그정보');

            // image_file 필드로 파일을 추가합니다.
            DataStream.AddFile('image_file',CurPath + FileList.Strings[i],'application/octet-stream');

                        DataStream.Position := 0;
            try
              IdHTTP1.Post('파일을 받은 웹 URL',DataStream,rs);
            finally
              //ShowMessage(PChar(rs.Memory));
            end;
        finally
           DataStream.Free;
           rs.Free;
        end;

        ProgressBar1.Position := ProgressBar1.Position + 1;
        Application.ProcessMessages;
        Sleep(1000);
    end;
    ShowMessage('전송 완료');
```

### 간단하게 idHTTP를 이용한 POST 전송

```pascal
// 전달할 인수 설정
argv := TStringlist.Create;
argv.Add('TrustSvc='+Send_XML);

//호출
ret := IdHTTP1.Post(url, argv);
``` 

파일을 포함하지 않고 그냥 
변수값을만 URL 로 POST 전송하는 간단한 방법 입니다. 

### idHTTP를 사용하여 페이지 소스 가져오기
```pascal
str := idHTTP.Get("가져올URL");
``` 

### idHTTP를 사용하여 URL 이미지 가져오기

```pascal
procedure TForm1.GetWebImage(AImageURL: String);
var
  ImageStream : TMemoryStream;
  HTTP        : TIdHTTP;
  JpgImage    : TJPEGImage;
begin
  if AImageURL = '' then Exit;
  
  ImageStream := TMemoryStream.Create;
  HTTP := TIdHTTP.Create(nil);
  try
     HTTP.Get(AImageURL, ImageStream);
     ImageStream.Position := 0;
     JpgImage := TJPEGImage.Create;
     try
        JpgImage.LoadFromStream(ImageStream);
        // 이미지를 표시할 컴포넌트
        Image1.Picture.Assign(JpgImage);
     finally
        JpgImage.Free;
     end;
  finally
     ImageStream.Free;
     HTTP.Free;
  end;
end;
```