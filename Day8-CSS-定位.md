### CSS 定位

   position : 
        static（默认）
        relative
        absolute
        fixed
        sticky

    relative：
        如果没有定位偏移量，对元素本身没有任何影响
 	    不使元素脱离文档流
	    不影响其他元素布局
	    left、top、right、bottom是相对于当前元素自身进行偏移的

    absolute：
        使元素完全脱离文档流
 	    使内联元素支持宽高 （让内联具备块特性）
	    使块元素默认宽根据内容决定（让块具备内联的特性）
	    如果有定位祖先元素相对于定位祖先元素发生偏移，没有定位祖先元素相对于整个文档发生偏移（绝对、相对、固定）

    fixed：
        使元素完全脱离文档流
        使内联元素支持宽高 （让内联具备块特性）
        使块元素默认宽根据内容决定（让块具备内联的特性）
        相对于整个浏览器窗口进行偏移，不受浏览器滚动条的影响

    sticky黏性定位：
	    在指定的位置，进行黏性操作。

    z-index定位层级。

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <style>
  /*   #box1{ width:100px; height:100px; background:red;}
    #box2{ width:100px; height:100px; background:blue; position: relative; left:100px; top:100px;}
    #box3{ width:100px; height:100px; background:yellow;} */

    /* #box1{ width:100px; height:100px; background:red; position: absolute;}
    #box2{ width:200px; height:200px; background:blue;} */

   /*  span{ width:100px; height:100px; background:red; position: absolute;}
    div{ background:red; position:absolute;} */
   /*  #box1{ width:300px; height:300px; border:1px black solid; margin:200px; position: relative;}
    #box2{ width:100px; height:100px; background:red; position: absolute; left:0; top: 0;} */
    /* body{ height:2000px;}
    div{ position: fixed; bottom:0; right:0;} */

   /*  body{ height:2000px;}
    #box1{ width:300px; height:300px; border:1px black solid; margin:200px; position: relative;}
    #box2{ width:100px; height:100px; background:red; position: fixed; left:0; top: 0;}  */

    /* body{ height:2000px;}
    div{ background:red; position: sticky; top:0;} */

  /*   #box1{ width:100px; height:100px; background:red; position: absolute; z-index:0;}
    #box2{ width:100px; height:100px; background:blue; position:absolute; left:50px; top:50px; z-index:-1;} */

    #parent{ width:100px; height:100px; border:1px black solid; position: absolute; z-index:-2;}
    #box1{ width:100px; height:100px; background:red; position: absolute; z-index:0;}
    #box2{ width:100px; height:100px; background:blue; position:absolute; left:50px; top:50px; z-index:-1;}
    </style>
</head>
<body>
    <!-- <div id="box1"></div>
    <div id="box2"></div>
    <div id="box3"></div> -->

    <!-- <div id="box1"></div>
    <div id="box2"></div> -->

    <!-- <span>这是一个内联的</span> -->
    <!-- <div>这是一个块</div> -->

   <!--  <div id="box1">
        <div id="box2"></div>
    </div> -->

    <!-- <div>这是一个块</div> -->

    <!-- <div id="box1">
        <div id="box2"></div>
    </div> -->

    <!-- <p>aaaaaa</p>
    <p>aaaaaa</p>
    <p>aaaaaa</p>
    <p>aaaaaa</p>
    <p>aaaaaa</p>
    <p>aaaaaa</p>
    <div>这是一个块</div>
    <p>bbbbbb</p>
    <p>bbbbbb</p>
    <p>bbbbbb</p>
    <p>bbbbbb</p>
    <p>bbbbbb</p>
    <p>bbbbbb</p> -->

   <!--  <div id="box1"></div>
    <div id="box2"></div> -->

    <div id="parent">
        <div id="box1"></div>
    </div>
    <div id="box2"></div>
</body>
</html>


```

### css圆角

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <style>
    /* #box{ width:200px; height:200px; background: red; border-radius: 100px; } */
    
   /*  #box{ width:300px; height:300px; background: red; border-radius: 50%; } */

  /*  #box{ width:300px; height:300px; background: red; border-radius: 10px 20px; } */

 /*  #box{ width:300px; height:300px; background: red; border-radius: 10px 20px 30px 40px; }  */

 /* #box{ width:300px; height:300px; background: red; border-radius: 20px / 40px; }  */

    #box{ width:300px; height:150px; background: red; border-radius: 150px 150px 0 0; } 
    </style>
</head>
<body>
    <div id="box"></div>
</body>
</html>

```