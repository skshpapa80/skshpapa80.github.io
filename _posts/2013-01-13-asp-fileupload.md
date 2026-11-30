---
layout: post
title: "[ASP] 사이트 갤럭시를 이용하여 파일 업로드"
date: 2013-01-13
tags: [프로그래밍]
excerpt: "ASP"
---

### 사이트갤럭시
사이트갤럭시를 이용하여 파일업로드 구현방법 소스

#### 업로드 페이지

```html
<form name="UploadForm" action="upload.asp" method="post" encType="multipart/form-data">
<input type='file' name='image1'>
</form>
```

#### 파일을 저장하는 페이지

```vb
Dim file_upload, fs, fsdir, upfile, filedir
'사이트갤럭시 생성
Set file_upload = Server.CreateObject("SiteGalaxyUpload.Form")
Set fs = CreateObject("Scripting.FileSystemObject")
' 저장할 경로 구하기
fsdir = server.mappath("\") & "\upload\"
'이미지 업로드
upfile = file_upload("image1")
If Len(upfile) > 0 Then
  filedir = file_upload("image1").filepath
  Image1 = mid(filedir, instrrev(filedir,"\")+1)
  file_upload("image1").saveas fsdir & Image1 
  Response.Write "파일 업로드 완료!"
Else
  Response.Write "파일 업로드 실패!"
End If
```
