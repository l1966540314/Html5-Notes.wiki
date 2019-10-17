### 按类型分类

 block : div、p、ul、li、h1 ...
            1. 独占一行
            2. 支持所有样式
            3. 不写宽的时候，跟父元素的宽相同
            4. 所占区域是一个矩形

        inline : span 、a、em、strong、img ...
            1. 挨在一起的
            2. 有些样式不支持，例如：width、height、margin、padding
            3. 不写宽的时候，宽度由内容决定
            4. 所占的区域不一定是矩形
            5. 内联标签之间会有空隙，原因：换行产生的

        inline-block : input、select ...
            1. 挨在一起，但是支持宽高

        注：布局一般用块标签，修饰文本一般用内联标签

### 按内容分类

[参考地址](https://html.spec.whatwg.org/multipage/dom.html)

Flow：流内容

![](https://raw.githubusercontent.com/l1966540314/Html5-Notes/master/img/F.png)

Metadata：元数据

![](https://raw.githubusercontent.com/l1966540314/Html5-Notes/master/img/M.png)

Sectioning：分区

![](https://raw.githubusercontent.com/l1966540314/Html5-Notes/master/img/S.png)

Heading：标题

![](https://raw.githubusercontent.com/l1966540314/Html5-Notes/master/img/H.png)

Phrasing：措辞

![](https://raw.githubusercontent.com/l1966540314/Html5-Notes/master/img/P.png)

Embedded：嵌入的

![](https://raw.githubusercontent.com/l1966540314/Html5-Notes/master/img/E.png)

Interactive：互动的

![](https://raw.githubusercontent.com/l1966540314/Html5-Notes/master/img/I.png)

### 按显示分

替换元素 :浏览器根据元素的标签和属性，来决定元素的具体显示内容。

            img、input ...

非替换元素 : 将内容直接告诉浏览器，将其显示出来。

            div、h1、p ...

### 箭头

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>

    <style type="text/css">
    div{
        width: 100px; height: 100px; background-color: red;
        /* 小手类型
        cursor: pointer; */
        /* 移动类型
        cursor: move; */
        /* 自定义 */
        cursor: url(img/cursor.ico),auto;
    }
    </style>
</head>
<body>
    <div>

    </div>
</body>
</html>
```