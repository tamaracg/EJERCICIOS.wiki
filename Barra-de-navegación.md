[imagen](file:///C:/Users/tame/Desktop/tamara/menus.html)# Navegación # 
```html

<!DOCTYPE html>
<html lang="es">
<head>
  <title>Navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
  <style type="text/css">

  /*con este estilo le decimos que la pagina es mas larga y aparece la barra de subir y bajar de la derecha:start*/
  html,body{height:1500px;}
  /*con este estilo le decimos que la pagina es mas larga y aparece la barra de subir y bajar de la derecha:end*/

  #intro{background: url(purpalt.png) repeat; /*metemos una imagen de fondo que esta en la misma carpeta que tenemos nuestro archivo de la web*/
  		 padding:100px 15px 60px;
  		 color:#fff;}

  .texto-claro{color:#e9e6df;
  			   font-size: 1em;}		

  .tpad{padding-top: 22px}			    

 

  </style>




</head>

<body>

<!-- barra de navegacion:start (Botones para moviles y tablets)-->
<nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">
	<div class="navbar-header">

		<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
		
			<!--con estos span, cuando hacemos la pantalla pequeña sale un boton de menu a la derecha(como en los moviles) -->
			<span class="sr-only"></span>
			<span class="icon-bar"></span>
			<span class="icon-bar"></span>
			<span class="icon-bar"></span>
			<!-- Fin de los Span -->
		
		</button>
		
		<!-- con esto, cuando pinchemos al logo nos llevara a la pagina principal de la web:start -->	
		<a class="navbar-brand" href="index.html">Mi logo</a>
		<!-- con esto, cuando pinchemos al logo nos llevara a la pagina principal de la web:end -->

	</div>
	
	<!-- Añadir botones a la barra de navegacion:start (Cuantos mas li se pongan,mas botones habran) -->
	<div class="navbar-collapse collapse">
		<ul class="nav navbar-nav">
			<!-- esta clase es para que salga seleccionado el elemento:start -->
			<li class="active"><a href="index.html">Incio</a></li>
			<!--esta clase es para que salga seleccionado el elemento:end  -->
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
			<!-- Este sera para un boton despregable:start -->
			<li class=dropdown>
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Redes sociales <b class="caret"></b></a>
				<ul class="dropdown-menu">
					<li><a href="https://es-es.facebook.com/">Facebook</a></li>
					<li><a href="https://www.google.es">Google</a></li><!-- si en aref ponemos la direccion de la web cuando pinchemos nos llevara a ella -->
					<li><a href="https://twitter.com/?lang=es">Twitter</a></li>
				</ul>
			</li>
			<!-- Este sera para un boton desplegable:end -->
		
			<li class=dropdown>
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Bancos <b class="caret"></b></a>
				<ul class="dropdown-menu">
					<li><a href="https://www.bbva.es/particulares/index.jsp">BBVA</a></li>
					<li><a href="http://www.bankia.es/">Bankia</a></li>
					<li><a href="http://www.ruralvia.com/cms/estatico/rvia/grupo/ruralvia/es/particulares/index.html">Caja Rural</a></li>
				</ul>
			</li>


		</ul>

	</div>
	

</nav>
<!-- Añadir botones a la barra de navegacion:end -->

<!-- Intro:start -->
<div id="intro">
	<div class="container">
		<div class="row">
			<div class="col-xs-3">
				<img class="img-responsive tpad" src="moveMe.png"><!-- img responsive ajusta el tamaño de la foto al container -->
			</div>	
			<div class="col-xs-9">
				<h1>Muevete</h1>
				<p class="texto-claro">Lorem Ipsum es simplemente el texto de relleno de las imprentas y archivos de texto. Lorem Ipsum ha sido el texto de relleno estándar de las industrias desde el año 1500, cuando un impresor (N. del T. persona que se dedica a la imprenta) desconocido usó una galería de textos y los mezcló de tal manera que logró hacer un libro de textos especimen. No sólo sobrevivió 500 años, sino que tambien ingresó como texto de relleno en </p>
			</div>	
		</div>
	</div>
</div>
<!-- Intro:end -->

<!-- pie:star -->
<div class="container">
	<div class="row">
		<div class="col-xs-4">
			
		</div>
		<div class="col-xs-4">
			
		</div>
		<div class="col-xs-4">
		
		</div>

	</div>	
</div>
<!-- pie:end -->
</body>
</html>
```

La imagen quedaría:


[imagen]
(file:///C:/Users/tame/Desktop/tamara/menus.html)
