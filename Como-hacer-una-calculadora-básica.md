```html

<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Calculadora</title>
	<style>
		h2{
			margin: "10px auto";
			text-align:center;
		}
		body{
			background-color:#589AFF;
			color:white;
			font-family: Arial; "Times News Roman";
			font-size: 1.5em;
		}
		table{
			margin: 60px auto;
			width:500px;
			height:300;
			border:1px solid black;
			text-align:center;
		}
		td{
			border:1px solid black;
			width:50px;
			height:20px;
			padding:20px;
		}
		
		.numero{
			background-color:black;
			width:50px;
			height:20px;
			border:1px solid black;
		}
		
		.operacion{
			background-color:#CC7618;
			width: 50px;
			height:20px;
			border: 1px solid black;
		}
		.pantalla{
			background-color:gray;
		}
		
		.borrar{
			background-color:#B22613;
		}
		
	</style>
</head>
<body>
	<h2>Calculadora</h2>
	<!--Container start-->
	<div id= Container>
		<table>
			<tr>
				<td class= "borrar">c</td>
				<td class= "pantalla" colspan="3">pantalla</td>
			</tr>
			<tr>
				<td class="numero">9</td>
				<td class="numero">8</td>
				<td class="numero">7</td>
				<td class="operacion">+</td>
			</tr>
			<tr>
				<td class="numero">6</td>
				<td class="numero">5</td>
				<td class="numero">4</td>
				<td class="operacion">-</td>
			</tr>
			<tr>
				<td class="numero">3</td>
				<td class="numero">2</td>
				<td class="numero">1</td>
				<td class="operacion">/</td>
			</tr>
			<tr>
				<td class="numero">0</td>
				<td class="operacion">.</td>
				<td class="operacion">*</td>
				<td class="operacion">=</td>
			</tr>
			
		</table>
		
	</div>
	<!--Container end-->
	
</body>
</html>
```
[calculadora](http://indinet.es/codiad/workspace/tamara/ejercicios.html/calculadora%20tamara.html)