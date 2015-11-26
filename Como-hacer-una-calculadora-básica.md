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


**Y para que nos pueda realizar operaciones...**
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
			background-color:white;
			color:black;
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
			background-color:blue;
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
		#pantalla{
			background-color:#27959C;
		}
		
		.borrar{
			background-color:#B22613;
		}
		.igual{
			background-color:yellow;
		}
		
	</style>
	
	<script>
		//para que nos ponga todos los digitos menos la c
		var operacion="";
		function envia(digito){	
			operacion= operacion + digito;
			document.getElementById("pantalla").innerHTML=operacion;
		}
		
		//para que nos funcione el signo =
		function resolver(){
			document.getElementById("pantalla").innerHTML=eval(operacion);	
		}
		
		//para poder usar la c para borrar digitos
		function borrar(){
			operacion=operacion.slice(0,-1);
			document.getElementById("pantalla").innerHTML=operacion;	
		}
		
		
	</script>
</head>
<body>
	<h2>Calculadora</h2>
	<!--Container start-->
	<div id= Container>
		<table>
			<tr>
				<td  class= "borrar" onclick="borrar('c')">c</td>
				<td class id= "pantalla" colspan="3"></td>
			</tr>
			
			<tr>
				<td class="numero" onclick="envia(9)">9</td>
				<td class="numero" onclick="envia(8)">8</td>
				<td class="numero" onclick="envia(7)">7</td>
				<td class="operacion" onclick="envia ('+')">+</td>
			</tr>
			
			<tr>
				<td class="numero" onclick="envia(6)">6</td>
				<td class="numero" onclick="envia(5)">5</td>
				<td class="numero" onclick="envia(4)">4</td>
				<td class="operacion" onclick="envia('-')">-</td>
			</tr>
			
			<tr>
				<td class="numero" onclick="envia(3)">3</td>
				<td class="numero" onclick="envia(2)">2</td>
				<td class="numero" onclick="envia(1)">1</td>
				<td class="operacion" onclick="envia('/')">/</td>
			</tr>
			
			<tr>
				<td class="numero" onclick="envía(0)">0</td>
				<td class="operacion" onclick="envia('.')">.</td>
				<td class="operacion" onclick="envia('*')">*</td>
				<td class="igual" onclick="resolver()">=</td>
			</tr>
			
			<tr>
				<td class="operacion" onclick="envia('(')">(</td>
				<td class="operacion" onclick="envia(')')">)</td>
				<td class="operacion" onclick=</td>
				<td class="operacion" onclick=</td>
			</tr>
			
		</table>
		
	</div>
	<!--Container end-->
	
</body>
</html>
```
[CALCULADORA](http://indinet.es/codiad/workspace/tamara/ejercicios.html/calculadora%20tamara.html)
