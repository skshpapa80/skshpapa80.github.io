---
layout: post
title: "[PHP] 코드이그니터(CodeIgniter) - RSS읽기"
date: 2020-04-03
tags: [프로그래밍]
excerpt: "PHP, CodeIgniter"
---

### RSS 읽어오기

PHP 프레임워크인 코드이그니터(Codeigniter)에서 RSS정보를 읽어 오는 Controlor 소스입니다. 

curl을 사용하여 웹주소의 정보를 읽어오고 xml 데이터를 파싱하여 처리하는 소스를 소개합니다.

![예전 블로그의 RSS 내용](/assets/images/rss.png)

Curl, SimpleXmlElement, XML 처리코드

```php
$this->load->helper('html');
$this->load->helper('text');

$feed = array();
$channel_data = array();

$ch = curl_init();
curl_setopt($ch, CURLOPT_HEADER, 0);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_URL, "RSS주소");
// USER AGENT 가 없으면 못읽는 사이트가 있다
curl_setopt($ch, CURLOPT_USERAGENT, $_SERVER['HTTP_USER_AGENT']);
$xmldata = curl_exec($ch);
curl_close($ch);

// 내용을 못읽은 경우 해결
$xmldata = str_replace("<content:encoded>","<contentEncoded>",$xmldata);
$xmldata = str_replace("</content:encoded>","</contentEncoded>",$xmldata);

$xml = new SimpleXmlElement($xmldata);

if ($xml->channel)
{
    $channel_data['title'] = $xml->channel->title;
    $channel_data['description'] = $xml->channel->description;

    foreach ($xml->channel->item as $item)
    {
        $data = array();
        $data['id'] = (string)$item->id;
        $data['title'] = (string)$item->title;
        $data['description'] = (string)$item->contentEncoded;
        if($data['description'] == "")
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
     $channel_data['title'] = $xml->title;
    $channel_data['description'] = $xml->subtitle;

    foreach ($xml->entry as $item)
    {
        $data = array();
        $data['id'] = (string)$item->id;
        $data['title'] = (string)$item->title;
        $data['description'] = (string)$item->contentEncoded;
        if($data['description'] == "")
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

코드이그나이터4 에서는 

위코드중 아래 소스를 수정해야 합니다. 

```php
$xml = new SimpleXmlElement($xmldata); // 이코드 안되네요
$xml = simplexml_load_string($xmldata);
```

### View 소스

Controlor 에서 읽은 데이터를 표시하는 코드

```php
<?php
    if(isset($feed)) {
        for($x=0;$x<=5;$x++) {
            $pubDate = date("Y-m-d", strtotime($feed[$x]['pubDate']));
            $title = character_limiter($feed[$x]['title'], 15);
?>
    <p><a href="<?php echo $feed[$x]['link'];?>">
    <?php echo $pubDate;?> <?php echo $title?></a></p>
<?php
        }
    } ?>
```

예전에 홈페이지 만들때 사용하던 코드 입니다. 
