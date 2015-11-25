```html

<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Calculadora</title>
    <style>
        h3{
            margin:"10px auto";
            text-align:center;
        }
        body{
            background-color:#FFF2D2;
            color:black;
            font-family: "Trebuchet MS",Arial,"Times New Roman";
            font-size:1.5em;
            }
        table{
            border: 1px solid #320782;
            border-spacing:10px;
            border-radius: 28px 28px 28px 28px;
            box-shadow: 10px 10px 20px #111245;
            margin:60px auto;
            padding:15px;
            width:500px;
            height:300px;
            background-color:#32C182;
            text-align:center;
        }
        td{
            border: 1px solid black;
            width:50px;
            height:20px;
            padding:10px;
            border-radius: 28px 28px 28px 28px;
            box-shadow: 5px 5px 10px #111245;
        }

        .numero{
            background-color:#9FFF0D;
            width:50px;
            height:20px;
            border: 1px solid black;
        }
        .operacion{
            background-color:#3D3FF2;
            width:50px;
            height:20px;
            border: 1px solid black;            
        }
        .pantalla{
            background-color:#27959C;
        }
        .borrar{
            background-color:#C00000;
        }
    </style>

</head>
<body>
    <h3>Calculadora</h3>
    <!--container start-->
    <div id="container">

    <table>
        <tr>
            <td class="borrar">c</td>
            <td class="pantalla" colspan="3">pantalla </td>

        </tr>
        <tr>
            <td class="numero">7</td>
            <td class="numero">8</td>
            <td class="numero">9</td>
            <td class="operacion">+</td>
        </tr>
        <tr>
            <td class="numero">4</td>
            <td class="numero">5</td>
            <td class="numero">6</td>
            <td class="operacion">-</td>
        </tr> 

        <tr>
            <td class="numero">1</td>
            <td class="numero">2</td>
            <td class="numero">3</td>
            <td class="operacion">*</td>
        </tr>

         <tr>
            <td class="numero">0</td>
            <td class="operacion">.</td>
            <td class="operacion">=</td>
            <td class="operacion">/</td>
        </tr>
    </table>  

    </div>
    <!--container end-->
</body>
</html>
```
**El resultado quedaría de la siguiente manera:**
[calculadora](http://indinet.es/codiad/workspace/tamara/ejercicios.html/calculadora_mayor%20estetica.html)