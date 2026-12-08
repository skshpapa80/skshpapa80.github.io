---
layout: post
title: "[PHP] 코드이그니터(CodeIgniter) - RSS읽기"
date: 2020-04-03
tags: [프로그래밍]
excerpt: "PHP, CodeIgniter"
---

웹사이트를 운영하다 보면 다른 사이트의 RSS 피드를 가져와 최신 게시물이나 뉴스를 표시해야 할 때가 있습니다. 예전에 CodeIgniter 기반 홈페이지를 만들면서 사용했던 RSS 파싱 소스를 정리해 보았습니다.

이 글에서는 PHP의 cURL을 이용해 RSS 데이터를 가져오고, SimpleXMLElement로 XML을 파싱하여 원하는 정보를 추출하는 방법을 소개합니다.

## RSS 데이터 읽어오기

RSS 피드는 XML 형식으로 제공되므로 먼저 RSS 주소에 접속하여 XML 데이터를 받아와야 합니다.

PHP에서는 cURL을 이용하면 쉽게 원격 데이터를 가져올 수 있습니다.

![예전 블로그의 RSS 내용](/assets/images/rss.png)

### 주요 처리 과정

1.  cURL로 RSS XML 데이터 수신
2.  XML 네임스페이스 문제 처리
3.  SimpleXMLElement 객체 생성
4.  RSS 또는 Atom 형식 구분
5.  게시물 정보(title, description, link 등) 추출
6.  배열에 저장

### Controller 예제

```php
$this->load->helper('html');
$this->load->helper('text');

$feed = array();
$channel_data = array();

$ch = curl_init();
curl_setopt($ch, CURLOPT_HEADER, 0);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_URL, "RSS주소");

// USER AGENT가 없으면 차단하는 사이트가 있음
curl_setopt($ch, CURLOPT_USERAGENT, $_SERVER['HTTP_USER_AGENT']);

$xmldata = curl_exec($ch);
curl_close($ch);

// content:encoded 태그 처리
$xmldata = str_replace("<content:encoded>", "<contentEncoded>", $xmldata);
$xmldata = str_replace("</content:encoded>", "</contentEncoded>", $xmldata);

$xml = new SimpleXmlElement($xmldata);

if ($xml->channel)
{
    // RSS 형식
    $channel_data['title'] = $xml->channel->title;
    $channel_data['description'] = $xml->channel->description;

    foreach ($xml->channel->item as $item)
    {
        $data = array();

        $data['id'] = (string)$item->id;
        $data['title'] = (string)$item->title;
        $data['description'] = (string)$item->contentEncoded;

        if ($data['description'] == "")
        {
            $data['description'] = (string)$item->description;
        }

        $data['pubDate'] = (string)$item->pubDate;
        $data['link'] = (string)$item->link;

        $dc = $item->children('http://purl.org/dc/elements/1.1/');
        $data['author'] = (string)$dc->creator;

        $feed[] = $data;
    }
}
else
{
    // Atom 형식
    $channel_data['title'] = $xml->title;
    $channel_data['description'] = $xml->subtitle;

    foreach ($xml->entry as $item)
    {
        $data = array();

        $data['id'] = (string)$item->id;
        $data['title'] = (string)$item->title;
        $data['description'] = (string)$item->contentEncoded;

        if ($data['description'] == "")
        {
            $data['description'] = (string)$item->description;
        }

        $data['pubDate'] = (string)$item->pubDate;
        $data['link'] = (string)$item->link['href'];

        $dc = $item->children('http://purl.org/dc/elements/1.1/');
        $data['author'] = (string)$dc->creator;

        $feed[] = $data;
    }
}
```

## 코드 설명

**1\. cURL을 이용한 RSS 수신**

```php
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_URL, "RSS주소");
```

지정한 RSS URL로 접속하여 XML 데이터를 문자열 형태로 받아옵니다.

일부 사이트는 User-Agent가 없으면 접근을 차단하기 때문에 다음과 같이 설정하는 것이 좋습니다.

```php
curl_setopt($ch, CURLOPT_USERAGENT, $_SERVER['HTTP_USER_AGENT']);
```

**2\. content:encoded 처리**

워드프레스 RSS 등에서는 본문 내용이 다음과 같은 형태로 제공되는 경우가 있습니다.

```xml
<content:encoded>
내용
</content:encoded>
```

SimpleXML에서 네임스페이스 처리가 번거로운 경우 다음처럼 태그명을 변경하여 쉽게 접근할 수 있습니다.

```php
$xmldata = str_replace("<content:encoded>", "<contentEncoded>", $xmldata);
$xmldata = str_replace("</content:encoded>", "</contentEncoded>", $xmldata);
```

3\. XML 파싱

```php
$xml = new SimpleXmlElement($xmldata);
```

SimpleXML 객체로 변환하면 RSS의 각 노드를 쉽게 접근할 수 있습니다.

**4\. RSS와 Atom 자동 구분**

RSS는 보통 channel > item 구조로 되어 있고,

```xml
<rss>
  <channel>
    <item>
```

Atom은 entry 구조를 사용합니다.

코드에서는 channel 존재 여부를 확인하여 자동으로 처리합니다.

```php
if ($xml->channel)
{
    // RSS
}
else
{
    // Atom
}
```

## View에서 출력하기

Controller에서 수집한 데이터를 화면에 표시하는 예제입니다.

```php
<?php
if(isset($feed))
{
    for($x=0;$x<=5;$x++)
    {
        $pubDate = date("Y-m-d", strtotime($feed[$x]['pubDate']));
        $title = character_limiter($feed[$x]['title'], 15);
?>
    <p>
        <a href="<?php echo $feed[$x]['link']; ?>">
            <?php echo $pubDate; ?>
            <?php echo $title; ?>
        </a>
    </p>
<?php
    }
}
?>
```

출력 예시

```text
2019-11-01 최신 PHP 소식
2019-10-30 CodeIgniter 활용법
2019-10-28 Laravel과 비교해보기
2019-10-25 RSS 피드 만들기
2019-10-22 웹 크롤링 기초
2019-10-20 서버 최적화 팁
```

#### 마무리

예전에는 포털 뉴스, 블로그, 워드프레스 사이트 등의 최신 글을 홈페이지 메인 화면에 노출하기 위해 RSS를 많이 활용했습니다. 최근에는 API 기반 연동이 많아졌지만, 여전히 RSS를 제공하는 사이트들이 많기 때문에 간단한 콘텐츠 수집이나 최신 글 표시 기능에는 매우 유용합니다.

특히 **cURL + SimpleXML 조합**만으로도 RSS와 Atom 피드를 모두 처리할 수 있으며, CodeIgniter에서도 별도 라이브러리 없이 쉽게 구현할 수 있습니다.

실무에서는 여기에 **캐싱(Cache) 처리**, **오류 처리**, **UTF-8 인코딩 검사**, **RSS 수집 주기 제한** 등을 추가하면 더욱 안정적으로 운영할 수 있습니다.
