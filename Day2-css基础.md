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