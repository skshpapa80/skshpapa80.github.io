---
layout: post
title: "ASP.NET 웹서비스 만들기 (WebForm)"
date: 2020-03-15
tags: [프로그래밍]
excerpt: "ASP.NET, WebForm"
---

### ASP.NET 웹서비스 만들기 #1

Visual Studio 에서 C# 언어로 ASP.NET 웹 응용 프로그램 만들기

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-1.png)

확인 버튼을 클릭하고  
Empty 및 Web Forms 선택

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-2.png)

프로젝트가 생성되면  
웹폼(Web Form) 추가 (test\_service.aspx)

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-3.png)

기본적으로 사용할 디자인 파일의 내용을  
모두 주석 처리합니다. HTML 을 보여줄 게 아니고 POST 로 데이터를 받아서 처리 후 값을 전달할 거라서요.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace TEST_WEB
{
    public partial class test_service : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            // POST 값 받기
            String value = Request.Form["VALUE"].ToString();

            // 값 처리
            Boolean chk = false;

            // 값 처리 성공하면 chk 에 true
            chk = true;

            if (chk == false)
            {
                Response.Write("NG");
            }
            else
            {
                Response.Write("OK");
            }
        }
    }
}
```

### 인증 페이지(auth\_service.aspx)를 만들어 봅시다.

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-4.png)

auth\_service.aspx 만든 후 저번처럼 디자인 소스는 모두 주석 처리합니다. (저는 보통 다 지웁니다.)

#### 인증 처리 방법

- 사용자 ID, 비밀번호를 POST 값으로 넘겨받습니다.
- DB 에 접속해서 T\_USER 테이블과 비교합니다.
- 맞으면 세션에 USER 정보를 넣고 아니면 NG로 리턴합니다.

사용자 ID, 비밀번호를 POST 값으로 넘겨받는 코드

```csharp
public partial class auth_service : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        Boolean chk_val = true;
        // POST 값 받기
        String USER_ID = "";
        String USER_PASSWORD = "";

        if (!String.IsNullOrEmpty(Request.Form["USER_ID"]))
        {
            USER_ID = Request.Form["USER_ID"].ToString();
        }

        if (!String.IsNullOrEmpty(Request.Form["USER_PASSWORD"]))
        {
            USER_PASSWORD = Request.Form["USER_PASSWORD"].ToString();
        }

        if (USER_ID == "" || USER_PASSWORD == "")
        {
            chk_val = false;
            Response.Write("NG");
        }

        if (chk_val == true)
        {
            // DB 접속 후 로그인 처리
        }
    }
}
```

DB 에 접속해서 T\_USER 테이블과 비교합니다.

#### DB 접속 설정

web.config 에 DB 접속 정보 추가

```xml
<configuration>
    <appSettings>
        <add key="DBConn" value="Password=1234;Persist Security Info=True;User ID=sa;Initial Catalog=TEST_DEV;Data Source=localhost" />
    </appSettings>
    <system.web>
        <compilation debug="true" targetFramework="4.5.1" />
        <httpRuntime targetFramework="4.5.1" />
    </system.web>
</configuration>
```

예제에 사용한 DB는 MSSQL Express 버전입니다.  
DB 접속 후 로그인 처리 코드

```csharp
// DB 접속 후 로그인 처리
String db_conn = _appSettings["DBConn"].ToString();
String Query = "SELECT USER_NAME FROM T_USER WHERE USER_ID = '" + USER_ID + "' AND USER_PASSWORD = '" + USER_PASSWORD + "' ";

SqlConnection mDBConn = new SqlConnection(db_conn);
mDBConn.Open(); // DB 접속

DataTable mDT = new DataTable();

SqlCommand mCmd = new SqlCommand(Query, mDBConn); // Query 실행
SqlDataAdapter mDA = new SqlDataAdapter(mCmd); // DataTable 채우기
mDA.Fill(mDT);

mDBConn.Close();
mDA.Dispose();

if (mDT.Rows.Count == 0)
{
    Response.Write("NG : 사용자 정보를 찾을 수 없습니다.");
}
else
{
    // 세션에 USER_ID, USER_NAME 저장
    Session["USER_ID"] = USER_ID;
    Session["USER_NAME"] = mDT.Rows[0]["USER_NAME"].ToString();

    Response.Write("OK : " + mDT.Rows[0]["USER_NAME"].ToString());
}
```

테이블 명은 T\_USER  
간단하게 DB 접속해서 쿼리 후 DataTable 에 담고  
정보가 있으면 OK 를 뿌리는 코드입니다.

그리고 세션에 저장하고요.

```csharp
// 세션에 USER_ID, USER_NAME 저장
Session["USER_ID"] = USER_ID;
Session["USER_NAME"] = mDT.Rows[0]["USER_NAME"].ToString();
```

web.config 에서 DB 접속 정보 가져오기

```csharp
private System.Collections.Specialized.NameValueCollection _appSettings = System.Web.Configuration.WebConfigurationManager.AppSettings;
```

### 로그인 TEST 하기

프로젝트 속성의 웹 부분에서  
사용할 포트를 지정하고 (저는 http://localhost:8081/)  
가상 디렉터리 만들기 버튼을 클릭합니다.

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-5.png)

그리고 실행하면

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-6.png)

아이디랑 패스워드를 POST 로 넘기지 않고 페이지만 호출했을 경우 NG라고 표시됩니다.  
우선 TEST 할 DB 정보를 준비합니다.

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-7.png)

POSTMAN 으로 테스트  
USER\_ID : test / USER\_PASSWORD : 1234  
웹서비스 TEST 할 때에는 POSTMAN을 주로 사용합니다.

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-8.png)

사용자 패스워드를 잘못 입력했을 때

![ASP.NET Web Service](/assets/images/ASP.NET-webservice-9.png)

이렇게 로그인 처리 페이지를 만들었습니다.

서비스 페이지 호출 시 세션 체크 추가  
사용자가 로그인했을 때에만 서비스 수행하도록 적용

```csharp
if (HttpContext.Current.Session["USER_ID"] == null)
{
    // 세션 정보 없음
    Response.Write("NG : 사용자 정보 없음");
    Response.End();
}

if (HttpContext.Current.Session["USER_ID"].ToString() == "")
{
    // 사용자 아이디 값 NULL
    Response.Write("NG : 사용자 정보 없음");
    Response.End();
}
```

data\_service.aspx 페이지 추가  
POST 로 TABLE\_NAME 을 넘겨서 테이블 정보를 JSON 으로 넘겨주는 페이지

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (HttpContext.Current.Session["USER_ID"] == null)
    {
        // 세션 정보 없음
        Response.Write("NG : 사용자 정보 없음");
        Response.End();
    }

    if (HttpContext.Current.Session["USER_ID"].ToString() == "")
    {
        // 사용자 아이디 값 NULL
        Response.Write("NG : 사용자 정보 없음");
        Response.End();
    }

    String TABLE_NAME = "";

    if (!String.IsNullOrEmpty(Request.Form["TABLE_NAME"]))
    {
        TABLE_NAME = Request.Form["TABLE_NAME"].ToString();
    }

    String db_conn = _appSettings["DBConn"].ToString();
    String Query = "SELECT * FROM " + TABLE_NAME;

    SqlConnection mDBConn = new SqlConnection(db_conn);
    mDBConn.Open(); // DB 접속

    DataTable mDT = new DataTable();

    SqlCommand mCmd = new SqlCommand(Query, mDBConn); // Query 실행

    SqlDataAdapter mDA = new SqlDataAdapter(mCmd); // DataTable 채우기
    mDA.Fill(mDT);

    mDBConn.Close();
    mDA.Dispose();

    if (mDT.Rows.Count == 0)
    {
        Response.Write("NG : 테이블에 데이터가 없습니다.");
    }
    else
    {
        // DATA Table json 으로 변환
        System.Web.Script.Serialization.JavaScriptSerializer serializer = new System.Web.Script.Serialization.JavaScriptSerializer();
        List<Dictionary<string, object>> rows = new List<Dictionary<string, object>>();
        Dictionary<string, object> row;
        foreach (DataRow dr in mDT.Rows)
        {
            row = new Dictionary<string, object>();
            foreach (DataColumn col in mDT.Columns)
            {
                row.Add(col.ColumnName, dr[col]);
            }
            rows.Add(row);
        }

        Response.Write(serializer.Serialize(rows));
    }
}
```

위 소스는 Table 명을 파라미터로 받아서 간단히 Select 하고  
그 DataTable 을 JSON 으로 Write 합니다.

이렇게 간단하게 만들어서 자주 사용했네요!!!
