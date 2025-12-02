# GitHub-html
# Auto detect text files and perform LF normalization
* text=auto
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cultura Griega</title>
    <link rel="stylesheet" href="css/estilos.css">
    <!-- Fuente de Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
</head>


<body>
    <!-- header -->
    <header>
        
        <div class="logo">
            <img src="images/Logo de Cultura Griega.png" alt="">
        </div>       
        <button class="menu-toggle">☰</button>
        <nav>
            <ul class="menu nav-menu">
                <li><a href="#">Inicio</a></li>

                <li class="has-submenu">
                    <a href="#">Turismo</a>
                    <ul class="submenu">
                        <li><a href="#">Playas</a></li>
                        <li><a href="#">Ciudades</a></li>
                        <li><a href="#">Museos</a></li>
                    </ul>
                </li>

                <li><a href="#">Gastronomía</a></li>
                <li><a href="#">Galería</a></li>
                <li><a href="#">Nosotros</a></li>
                <li><a href="#">Contacto</a></li>
            </ul>
        </nav>

        <div class="idioma">
            <select>
                <option value="es">Español</option>
                <option value="en">Inglés</option>
                <option value="el">Griego</option>
            </select>
        </div>
    </header>
        

    <h2 id="saludo">Cargando saludo...</h2>
    
    <script src="java/Mensaje.js"></script>
    

    <!-- Banner Principal -->
    <section class="banner">        
        <div class="banner-content">
            <h1>Bienvenido a Grecia: arquitectura y comida</h1>
            <a href="#" class="btn">Explora Grecia</a>
        </div>        
        <div class="slider">
            <div class="slider-content">
                <img src="images/paisaje-Grecia.jpg"/>
                <img src="images/paisaje-Grecia 2.jpg"/>
                <img src="images/paisaje-Grecia 3.jpg"/>
                <img src="images/Arquitectura griega.jpg"/>
                <img src="images/Arquitectura griega 2.jpg"/>
                <img src="images/Arquitectura griega 3.jpg"/>
            </div>
        </div>
    </section>
    <div class="slider-buttons">
        <button onclick="anterior()">⏪ Anterior</button>
        <button onclick="siguiente()">⏩ Siguiente</button>
    </div>
    
    <script src="java/sliderautomatico.js"></script>

    <!-- Sección de Destacados -->
    <section class="destacados">
        <h2>Descubre lo Mejor de Grecia</h2>
        <div class="tarjetas">
            <div class="tarjeta">
                <img src="images/Turismo en Grecia.jpg" alt="Turismo">
                <h3>Turismo</h3>
                <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Eius tempora impedit voluptas, enim aspernatur dignissimos, sed perferendis non nihil, repudiandae aliquid! Aut minus totam tempora nisi deserunt voluptatibus asperiores exercitationem?</p>
                <a href="#" class="btn">Más información</a>
            </div>
            <div class="tarjeta">
                <img src="images/Gastronomia griega.jpg" alt="Gastronomía Griega">
                <h3>Gastronomía Griega</h3>
                <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Eius tempora impedit voluptas, enim aspernatur dignissimos, sed perferendis non nihil, repudiandae aliquid! Aut minus totam tempora nisi deserunt voluptatibus asperiores exercitationem?</p>
                <a href="#" class="btn">Más información</a>
            </div>
            <div class="tarjeta">
                <img src="images/Tradiciones de Grecia.jpg" alt="Festivales y Tradiciones">
                <h3>Festivales y Tradiciones</h3>
                <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Eius tempora impedit voluptas, enim aspernatur dignissimos,sed perferendis non nihil, repudiandae aliquid! Aut minus totam tempora nisi deserunt voluptatibus asperiores exercitationem?</p>
                <a href="#" class="btn">Más información</a>
            </div>
            <div class="tarjeta">
                <img src="images/Historia griega.jpg" alt="Historia y Geografía">
                <h3>Historia y Geografía</h3>
                <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Eius tempora impedit voluptas, enim aspernatur dignissimos, sed perferendis non nihil, repudiandae aliquid! Aut minus totam tempora nisi deserunt voluptatibus asperiores exercitationem?</p>
                <a href="#" class="btn">Más información</a>
            </div>
        </div>
    </section>
    
    
    <section class="multimedia">
    <h2>Multimedia</h2>
    <div class="multimedia-content">
        <!-- Galería Fotográfica -->
        <div class="galeria">
            <h3>Galería Fotográfica</h3>
            <div class="galeria-imagenes">
                <img src="images/Foto 1.jpg" alt="Imagen 1">
                <img src="images/Foto 2.jpg" alt="Imagen 2">
                <img src="images/Foto 3.jpg" alt="Imagen 3">
                <img src="images/Foto 4.jpg" alt="Imagen 4">
            </div>
        </div>
    </div>
    </section>
    
    <!-- Footer -->
    <footer>
        <div class="logo-footer">
            <img src="images/Logo de Cultura Griega.png" alt="">
        </div>
        <div class="footer-links ul">
            <h4>Enlaces Rápidos</h4>
            <nav>
                <ul>
                    <li><a href="#">Turismo</a></li>
                    <li><a href="#">Cultura</a></li>
                    <li><a href="#">Contacto</a></li>
                </ul>
            </nav>
        </div>
        <div class="redes-sociales">
            <h4>Redes Sociales</h4>
            <ul>
                <li><a href="a"><img src="images/Facebook Icon.png" alt="Facebook"></a>Facebook</li>
                <li><a href="a"><img src="images/Instagram Icon.png" alt="Instagram"></a>Instagram</li>
                <li><a href="a"><img src="images/Youtube Icon.png" alt="Youtube"></a>Youtube</li>
            </ul>
        </div>
        <div class="contacto">
            <h4>Contacto</h4>
            <p>Email: info@conocegrecia.com</p>
            <p>Teléfono: +41 123 456 789</p>
        </div>
    </footer>
    <script src="java/menu.js"></script>
</body>
</html>



