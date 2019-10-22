### HTML 与 XHTML区别 ？

      DOCTYPE文档及编码
      元素大小写 
      属性布尔值
      属性引号
      图片的alt属性
      单标签写法
      双标签闭合

### 引用标签

    blockquote  :  引用大段的段落解释
    q  :  引用小段的短语解释
    abbr  :  缩写或首字母缩略词
    address  :  引用文档地址信息
    cite  :  引用著作的标题
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    <p>
        <abbr title="World Health Organization">WHO</abbr>成立于1948年。
    </p>
</body>
</html>
```

### iframe标签

    可以引入其他的html到当前html中显示。

    主要是利用iframe的属性进行样式的调节。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <style>
    iframe{ width:100%; height:700px;}
    </style>
</head>
<body>
   <!--  <iframe srcdoc="<h1>hello world</h1>" src="https://www.taobao.com" frameborder="0" scrolling="no" width="400" height="400"></iframe> -->
   <!-- <iframe src="https://www.taobao.com" frameborder="0" scrolling="no"></iframe> -->
   <iframe src="https://g.163.com/r?site=netease&affiliate=homepage&cat=homepage&type=logo450x40&location=1" frameborder="0" width="450" height="40"></iframe>
</body>
</html>
```
### map 与 area

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    <img src="./img/star.jpg" alt="" usemap="#star">
    <map name="star">
        <!-- <area shape="rect" coords="205 83 386 173" href="https://www.taobao.com" alt=""> -->
        <!-- <area shape="circ" coords="300 130 50" href="" alt=""> -->
        <area shape="poly" coords="305 99 233 156 256 250 172 197" href="" alt="">
    </map>
</body>
</html>
```