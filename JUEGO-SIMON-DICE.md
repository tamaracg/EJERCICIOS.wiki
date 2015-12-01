# SIMON DICE...

```html
<!doctype html>
<html lang="es">
<head>
<!--meta charset para que nos coja todos los caracteres-->
	<meta charset="UTF-8">
	<title>Simon dice</title>
	<script src="https://code.jquery.com/jquery-1.11.3.min.js"></script>
	<script>
		$(document).ready(function(){
			$("#verde").click(function(){
			$("#verde").text("verde");
			$("verde").hide();
			
			})
		
		/*la etiqueta hide es para que no aparezca nada hasta que cliquemos en algo, de esa manera nos aparecera el contenido.*/
			$("#amarillo").click(function(){
			$("#amarillo").text("amarillo");
			$("amarillo").hide();
			})
			
			
			$("#rojo").click(function(){
			$("#rojo").text("rojo");
			$("rojo").hide();
			})
			
	
			$("#azul").click(function(){
			$("#azul").text("azul");
			$("azul").hide();
			})
		
			
		})
	
	</script>
	<style>
	
			/*borde de la caja y estos comentarios son en CSS border: 2px solid black;*/
			
			
			/*espacio entre el borde y la letra padding: 10px 40px;
			background-color:gray;*/
			
			
			/*para darle tamaño width: 400px;*/
			
			
			/*para cambiar el radio	border-radius: 20px 10px 10px 10px; */
		
			
			/*para que la hoja tambien se vea en firefox en versiones antiguas 	-moz-border-radius: 20px; */
		
		table{
			position:relative;
			border:30px solid black;
			width:400px;
			height:400px;
			text-align:center;
			bottom:-150px;
			left:450px;
			border-radius:20px;
			background-color: black;
			border-radius: 200px 200px 200px 200px;
			border-spacing:15px;
		}
		
		td{
			width:75px;
			height:20px;
			border:2px solid black;
		}
		
		#verde:hover{
			background-color:#04f915;
   		}
		
		#verde{
			background-color:#22e559;
			border-radius:100% 10px 10px 10px;
			border:8px solid black;
			border-top-color:#04f765;
  			border-right-color:green;   
   			border-bottom-color:#04f765;
   			border-left-color: #04f765;
			}
		
		#rojo:hover{
			background-color:#FF0000;
					}
		
	
		#rojo{
			background-color:#f4244e;
			border-radius: 10px 100% 10px 10px;
			border:8px solid black;
			border-top-color:#f93e3e;
  			 border-right-color:#f93e3e;   
   			 border-bottom-color:#f93e3e;
   			 border-left-color:red;
			}
		
		/*el 100%es para redondear mas las esquinas, dependiendo de cual quieras escoger.*/
		#amarillo:hover{
			background-color:#fff20a;
						}
		
		#amarillo{
			background-color:#f4ef53;
			border-radius: 10px 10px 10px 100%;
			border:8px solid black;
			border-top-color:#fcf68a ;
  			border-right-color:yellow;
   			border-bottom-color:#fcf68a;
   			border-left-color: #fcf68a;
				}
		
		#azul:hover{background-color:#3030f2;	
					}
		
		#azul{
			background-color:#2792f7;
			border-radius: 10px 10px 100% 10px;
			border:8px solid black;
			border-top-color:#2792f7;
			border-right-color:#2792f7;
			border-bottom-color:#2792f7;
			border-left-color:#2792f7;
			}
			
			/*para darle color a los bordes*/
			 border-top-color:#63b1f9 ;
  			 border-right-color:#63b1f9 ;   
   			 border-bottom-color:#63b1f9;
   			 border-left-color:blue;
		
	</style>
	
</head>
<body>

	<table>
		<tr>
		<td id="verde"></td>
		<td id="rojo"></td>
		</tr>
		
		<tr>
			<td id="amarillo"></td>
			<td id="azul"></td>
		</tr>
		
	</table>
	
	
</body>
</html>

[juego](http://indinet.es/codiad/workspace/tamara/ejercicios.html/Simon.html)

```