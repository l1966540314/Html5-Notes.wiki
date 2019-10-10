### 表格
```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
	</head>
	<body>
		<form action="" method="">
			号码
			<input type="text" />
			<br />
			密码
			<input type="password" />
			<br />
			<input type="submit" value="登录" />
			<input type="reset" />
			<input type="button" value="忘记密码" />
			<button>注册</button>
		</form>
	</body>
</html>

```

### 表格练习

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
	</head>
	<body>
		<form>
		<table border="1" cellspacing="0" align="center">
			<tr align="center" height="50">
				<td rowspan="4" width="150" align="center">总体信息</td>
				<td colspan="2">用户注册</td>
			</tr>
			
			<tr >
				<td height="50" width="100" align="right">用户名:</td>
				<td width="250" align="left">
					<input type="text" value="填写用户名"  />
				</td>
			</tr height="50">
			
			<tr height="50">
				<td height="50" width="100" align="right">密码:</td>
				<td width="250" align="left">
					<input type="password"/>
				</td>
			</tr height="50">
			
			<tr>
				<td colspan="2" height="50">
					<div align="center">
						<input type="submit" />
						&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
						<input type="reset" />
					</div>
				</td>
			</tr>
		</table>
		</form>
	</body>
</html>

```
### 样式style的使用

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
<!--内部样式-->		
		<style type="text/css">
			p{
				color: #a65421;
			}
		</style>
	</head>
	<body>
<!--行内样式-->
		<h1 style="color: #45e461;">静夜思</h1>
		<p>床前明月光</p>
		<p>疑是地上霜</p>
		<p>举头望明月</p>
		<p>低头思故乡</p>
	</body>
</html>

```
### 外部链接css

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		
		<style type="text/css">
			/*p{
				color: #a65421;
			}*/
			
			@import url("css/css.css");
			
		</style>
		
		<!--<link href="css/css.css" rel="stylesheet" type="text/css" />-->
	</head>
	
	<body>
		<h1 style="color: #45e461;">静夜思</h1>
		<p>床前明月光</p>
		<p>疑是地上霜</p>
		<p>举头望明月</p>
		<p>低头思故乡</p>
	</body>
	<!--<div></div>-->
</html>


p{
	color: red;
}
```

### 标签
```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style>
			*{
				margin: 0;
				padding: 0;
			}
			div.box{
				color: red;
			}#box2{
				color: yellow;
			}.bg{
				background-color: blue;
			}.line3{
				color: green;
			}#lin4{
				color: goldenrod;
			}
		</style>
	</head>
	<body>
		<div class="box">床前明月光</div>
		<div id="box2" class="bg">疑是地上霜</div>
		<div class="line3 bg">举头望明月</div>
		<div id="lin4">低头思故乡</div>
		<dl>
			<dt>图片</dt>
			<dd>GIF搞笑</dd>
		</dl>
	</body>
</html>

```
