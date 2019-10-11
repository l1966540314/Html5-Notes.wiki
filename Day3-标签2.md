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