<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Carta Secreta</title>

<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:black;
    overflow:hidden;
}

/* Fondo con muchas fotos */
.fondo{
    position:fixed;
    width:100%;
    height:100%;
    display:grid;
    grid-template-columns: repeat(auto-fill, 150px);
    grid-auto-rows:150px;
    z-index:-1;
}

.fondo img{
    width:100%;
    height:100%;
    object-fit:cover;
    opacity:0.3;
}

/* Login */
#login{
    text-align:center;
    background:rgba(0,0,0,0.7);
    padding:40px;
    border-radius:15px;
    color:white;
}

/* Carta */
#carta{
    display:none;
    background:white;
    width:400px;
    padding:30px;
    border-radius:15px;
    box-shadow:0 0 30px crimson;
    text-align:center;
    animation: aparecer 1s ease;
}

@keyframes aparecer{
    from{transform:scale(0.5); opacity:0;}
    to{transform:scale(1); opacity:1;}
}

button{
    padding:10px 20px;
    margin-top:15px;
    background:crimson;
    color:white;
    border:none;
    cursor:pointer;
}

button:hover{
    background:black;
}
</style>

</head>
<body>

<!-- Fondo lleno de fotos -->
<div class="fondo">
    <img src="Fotos/foto 1.jpeg">
    <img src="Fotos/foto 2.jpeg">
    <img src="Fotos/foto 3.jpeg">
    <img src="Fotos/foto 4.jpeg">
    <img src="Fotos/foto 5.jpeg">
    <img src="Fotos/foto 6.jpeg">
    <img src="Fotos/foto 7.jpeg">
    <img src="Fotos/foto 8.jpeg">
    <img src="Fotos/foto 9.jpeg">
    <img src="Fotos/foto 10.jpeg">
    <img src="Fotos/foto 11.jpeg">
    <img src="Fotos/foto 12.jpeg">
    <img src="Fotos/foto 13.jpeg">
    <img src="Fotos/foto 14.jpeg">
    <img src="Fotos/foto 15.jpeg">
    <img src="Fotos/foto 16.jpeg">
    <img src="Fotos/foto 17.jpeg">
    <img src="Fotos/foto 18.jpeg">
    <img src="Fotos/foto 19.jpeg">
    <img src="Fotos/foto 1.jpeg">
    <img src="Fotos/foto 2.jpeg">
    <img src="Fotos/foto 3.jpeg">
    <img src="Fotos/foto 4.jpeg">
    <img src="Fotos/foto 5.jpeg">
    <img src="Fotos/foto 6.jpeg">
    <img src="Fotos/foto 7.jpeg">
    <img src="Fotos/foto 8.jpeg">
    <img src="Fotos/foto 9.jpeg">
    <img src="Fotos/foto 10.jpeg">
    <img src="Fotos/foto 11.jpeg">
    <img src="Fotos/foto 12.jpeg">
    <img src="Fotos/foto 13.jpeg">
    <img src="Fotos/foto 14.jpeg">
    <img src="Fotos/foto 15.jpeg">
    <img src="Fotos/foto 16.jpeg">
    <img src="Fotos/foto 17.jpeg">
    <img src="Fotos/foto 18.jpeg">
    <img src="Fotos/foto 19.jpeg">
    <img src="Fotos/foto 1.jpeg">
    <img src="Fotos/foto 2.jpeg">
    <img src="Fotos/foto 3.jpeg">
    <img src="Fotos/foto 4.jpeg">
    <img src="Fotos/foto 5.jpeg">
    <img src="Fotos/foto 6.jpeg">
    <img src="Fotos/foto 7.jpeg">
</div>

<!-- Pantalla de código -->
<div id="login">
    <h2>LA FECHA QUE COMENZO TODO</h2>
    <h2>(dia-mes-año)</h2>
    <input type="password" id="codigo" placeholder="Código">
    <br><br>
    <button onclick="verificar()">Abrir Carta</button>
    <p id="mensaje"></p>
</div>

<!-- Carta -->
<div id="carta">
    <h2>💌 MI AMOR!</h2>
    <p>
        FELIZ SAN VALENTIN AMOR!
        Gracias por pasar este día conmigo, gracias por todo lo que siempre haces por mi,
        gracias por siempre estar a mi lado y seguir alentandome, gracias gracias y millones de gracias amor! 
    </p>
    <p>
       Cada dia que pasamos juntos, no me puedo creer que tenga la suerte de tenerte en mi vida. Desde que te
       conoci, todo fue para adelanete porque vos estabas en ella.
       Y se que este año vamos a poder cumplir nuestra meta de poder vivir los cuatros juntos.
       Y seremos muy felices! 
    </p>
    <p>
        TE AMO MUCHISIMO MI AMOR!!
        Y VAMOS POR MUCHOS MAS SAN VALENTIN JUNTOS AMOR!!
    </p>
    <button onclick="cerrarCarta()">Cerrar</button>
</div>

<script>
function verificar(){
    var codigoCorrecto = "29-11-2022"; // Cambia el código aquí
    var codigoIngresado = document.getElementById("codigo").value;

    if(codigoIngresado === codigoCorrecto){
        document.getElementById("login").style.display="none";
        document.getElementById("carta").style.display="block";
    }else{
        document.getElementById("mensaje").innerHTML="❌ Código incorrecto";
    }
}

function cerrarCarta(){
    document.getElementById("carta").style.display="none";
    document.getElementById("login").style.display="block";
}
</script>

</body>
</html>
