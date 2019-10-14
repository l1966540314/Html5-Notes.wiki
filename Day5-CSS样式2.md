### 边框

```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style>
			.box1{
				width: 500px;
				height: 100px;
				background: yellow;
				/*border-style: solid;*/
				/*border: #000 solid 10px;*/
				/*border-left: dashed 10px #356;*/
				/*border:dotted 10px #5a1;*/
				border: double 10px #a4f;
			}
		</style>
	</head>
	<body>
		<div class="box1">
			
		</div>
	</body>
</html>

```
### margin和padding
```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			*{padding:0; margin: 0;}
			.box{
				width:1000px; height: 200px;
				border: 4px solid red;
				/*padding:30px 60px 90px 120px;*/
				padding-left: 20px;
				background: pink;
				margin: 50px;
				float: left;
			}
			.box1{
				width:1000px; height: 200px;
				border: 4px solid red;
				/*padding:30px 60px 90px 120px;*/
				padding-left: 20px;
				background: blue;
				margin: 50px;
				float: left;
			}
			/*
			 padding:内边距（ 泡沫） 一个值表示四边  两个值表示上下  左右   三个值表示上  左右  下     四个值表示  上  右  下    左
			 方向值
			 padding-left  padding-right padding-top padding-bottom
			 
			 w(200宽不变)=w-左右的padding-左右的边框
			 h(200高不变)=h-上下的padding-上下的边框
			 
			 
			 margin:外边距    一个值表示四边  两个值表示上下  左右   三个值表示上  左右  下     四个值表示  上  右  下    左
			 方向值
			 margin-left  margin-right margin-top margin-bottom
			
			 左右相加，上下重合（取大值），如果有浮动，上下就变成了相加
			 
			 
			 区别
			 1，margin可以取负值  padding不可以
			 2,margin:0 auto 页面在浏览器里左右居中
			 
			 
			 
			 盒子本身大小 w=w-左右的padding-左右的border
			 总盒子大小  w=w-左右的padding-左右的margin-左右的边框
			 * */
		</style>
	</head>
	<body>
		<div class="box">内容</div>
		<div class="box1">内容</div>
	</body>
</html>

```

### 文本溢出和省略

```objc
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			.box{
				width: 300px; height: 300px; border: 2px solid red;
				overflow: hidden;	
				text-overflow:ellipsis;
				white-space: nowrap;
			}
			pre{
				white-space: pre-wrap;
			}
			
			/*
			 overflow:容器的溢出   hidden 隐藏; scroll滚动 auto自动（超出有滚动条，不超出则没有滚动条）
			 white-space: nowrap; 强制文本在一行
			 text-overflow:ellipsis;文本的溢出出现省略号
			 * */
		</style>
	</head>
	<body>
		<div class="box">   当地时间13                  日中午，习近平离开加德                满都启程回国。成千上万尼泊尔民众自发涌上街头，聚集在通往机场的道路两旁。他们有的挥舞中尼两国国旗，有的高举习近平主席和班达里总统照片以及“中尼友好万岁”的标语，有的吹奏尼泊尔民族乐器，还有的敲锣打鼓、欢歌曼舞，向习近平主席表达诚挚的敬意。
			当地时间13日中午，习近平离开加德满都启程回国。成千上万尼泊尔民众自发涌上街头，聚集在通往机场的道路两旁。他们有的挥舞中尼两国国旗，有的高举习近平主席和班达里总统照片以及“中尼友好万岁”的标语，有的吹奏尼泊尔民族乐器，还有的敲锣打鼓、欢歌曼舞，向习近平主席表达诚挚的敬意。
			当地时间13日中午，习近平离开加德满都启程回国。成千上万尼泊尔民众自发涌上街头，聚集在通往机场的道路两旁。他们有的挥舞中尼两国国旗，有的高举习近平主席和班达里总统照片以及“中尼友好万岁”的标语，有的吹奏尼泊尔民族乐器，还有的敲锣打鼓、欢歌曼舞，向习近平主席表达诚挚的敬意。
			当地时间13日中午，习近平离开加德满都启程回国。成千上万尼泊尔民众自发涌上街头，聚集在通往机场的道路两旁。他们有的挥舞中尼两国国旗，有的高举习近平主席和班达里总统照片以及“中尼友好万岁”的标语，有的吹奏尼泊尔民族乐器，还有的敲锣打鼓、欢歌曼舞，向习近平主席表达诚挚的敬意。
		</div>
		
		<pre>两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里两国国旗，有的高举习近平主席和班达里</pre>
	</body>
</html>

```

