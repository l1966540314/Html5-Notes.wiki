### 伪类选择器,群组选择器,包含选择器,属性选择器

```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		
		<style type="text/css">
			a:link{
				color: violet;
			}
			a:visited{
				color: black;
			}
			a:hover{
				color: yellow;
			}
			a:active{
				color: blue;
			}
			
			.line1{
				background: tan;
			}
			.line2{
				background: chocolate;
			}
			.lin3{
				background: mediumturquoise;
			}
			.line1,.line2,.lin3{
				width: 100px;
				height: 60px;
			}
			.line1 ol li{
				color: deepskyblue;
			}
			.pag{
				color: brown;
			}
			[class = "pag"]{
				background: yellow;
			}
		</style>
	</head>
	<body>
		<a href="#">点我呀!</a>
		
		<div class="line1">
			<ol>
				<li>y</li>
				<li>e</li>
				<li>s</li>
			</ol>
		</div>
		
		<div class="line2">
			<p class="pag">属性标签</p>
		</div>
		
		<div class="lin3"></div>
	</body>
</html>

```

### float的使用

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title>
			
		</title>
		<style>
			div{
				width: 200px; height: 200px; float: left;
			}
			.line1{
				background: red;
			}
			.line2{
				background: green; height: 300px;
			}
			.line3{
				background: blue; 
			}
			.line4{background: yellow;}
			#content{width: 1000px; height: 500px; background: black;}
		</style>
	</head>
	<body>
		<div id="content">
			<div class="line1"></div>
			<div class="line2"></div>
			<div class="line3"></div>
			<div class="line4"></div>
		</div>
	</body>
</html>

```

### 标签优先级

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style>
			div div{
				width: 50px; height: 50px; background: red;
			}
			/*priority:0*/
			div{
				width: 200px; height: 50px; background: black; color: blueviolet;
			}
			/*priority:1*/
			p{
				color: yellow;
			}
			/*priority:2*/
			div p{
				color: chartreuse;
			}
			/*priority:10*/
			.line{
				color: red;
			}
			/*priority:11*/
			div .line{
				color: blueviolet;
			}
			/*priority:100*/
			#pline{
				/*priority:最高*/
				color: #D2691E !important;
			}
			/*priority:101*/
			div #pline{
				color: black;
			}
		</style>
	</head>
	<body>
		<div>
			<div></div>
			<p class="line" id="pline" style="color: blue;">hhh</p>
		</div>
	</body>
</html>

```