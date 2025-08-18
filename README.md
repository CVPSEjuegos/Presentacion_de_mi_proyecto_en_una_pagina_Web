<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Presentación de mi Proyecto</title>
<style>
    body {
        font-family: Arial, sans-serif;
        margin: 0;
        padding: 0;
        background-color: #121212;
        color: white;
        scroll-behavior: smooth;
    }
    header {
        position: fixed;
        top: 0;
        width: 100%;
        background-color: #1e1e1e;
        padding: 10px 0;
        z-index: 1000;
    }
    nav {
        display: flex;
        justify-content: center;
        gap: 15px;
    }
    nav a {
        color: white;
        text-decoration: none;
        padding: 8px 12px;
        background-color: #ff0000;
        border-radius: 5px;
        transition: background 0.3s;
    }
    nav a:hover {
        background-color: #cc0000;
    }
    section {
        padding: 80px 20px;
        min-height: 100vh;
        margin: 20px auto;
        max-width: 1000px;
        border: 2px solid #333;  /* Cuadro alrededor de la sección */
        border-radius: 15px;
        background-color: #1e1e1e;
    }
    h1, h2, h3 {
        text-align: center;
        margin-bottom: 20px;
    }
    .inicio {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        height: 100vh;
        text-align: center;
    }
    button, .descargar {
        background-color: #ff0000;
        color: white;
        padding: 12px 25px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        font-size: 1.1em;
        text-decoration: none;
        display: inline-block;
        margin-top: 10px;
    }
    button:hover, .descargar:hover {
        background-color: #cc0000;
    }
    .contenido {
        max-width: 900px;
        margin: auto;
        text-align: justify;
    }
    .preview {
        width: 100%;
        max-width: 850px;
        border-radius: 8px;
        border: 1px solid #333;
        margin: 12px 0;
        display: block;
    }
    .btns {
        display: flex;
        gap: 12px;
        flex-wrap: wrap;
        justify-content: center;
    }
    .caja {
        background: #121212;
        padding: 20px;
        border-radius: 10px;
        margin: 20px 0;
        border: 1px solid #333;
    }
</style>
</head>
<body>

<!-- Menú -->
<header>
    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#general">General</a> <!-- Ahora aparece como segundo botón -->
        <a href="#semana1">Semana 1</a>
        <a href="#semana2">Semana 2</a>
        <a href="#semana3">Semana 3</a>
        <a href="#semana4">Semana 4</a>
    </nav>
</header>

<!-- Portada -->
<section id="inicio" class="inicio">
    <h1>Yosef Eliá Martinez Pascual</h1>
    <p>Fase final: Presentación en Página Web</p>
    <p><strong>Asesor AV:</strong> Angel Castorena Cabrera</p>
    <p><strong>Correo electrónico:</strong> 231303533@prepaenlinea-sep.edu.mx</p>
    <button onclick="document.getElementById('general').scrollIntoView()">Comenzar</button>
</section>

<!-- Nueva sección General (segunda sección) -->
<!-- Nueva sección General (segunda sección) -->
<section id="general">
    <h2>General: Manejo de la Basura</h2>
    <div class="contenido">
        <p>El manejo adecuado de la basura es crucial para la salud pública y la conservación del medio ambiente. 
        Una de las principales causas del problema es la falta de conciencia de las personas que tiran basura en lugares indebidos como ríos, coladeras y calles.</p>
        
        <h3>Causas</h3>
        <ul>
            <li>Falta de cultura ambiental.</li>
            <li>Basura arrojada en ríos, coladeras y calles.</li>
            <li>Poca participación ciudadana en la limpieza.</li>
        </ul>

        <h3>Soluciones</h3>
        <ul>
            <li><strong>Clasificación:</strong> Separar residuos orgánicos, reciclables y peligrosos.</li>
            <li><strong>Recolección eficiente:</strong> Implementar puntos de acopio estratégicos y transporte regular.</li>
            <li><strong>Educación ambiental:</strong> Crear campañas para fomentar el reciclaje y la reducción de residuos.</li>
            <li><strong>Reutilización y reciclaje:</strong> Incentivar el uso de materiales reciclados y la reutilización de objetos.</li>
        </ul>

        <h3>Conclusión</h3>
        <p>La implementación de estas acciones permite reducir el impacto ambiental, mejorar la limpieza urbana y 
        promover hábitos responsables entre la población. Si cada persona aporta con pequeñas acciones, como no tirar basura en la calle 
        o separar correctamente los desechos, lograremos un entorno más limpio y saludable.</p>

        <!-- Imagen relacionada -->
        <img src="C:\Users\seven\Downloads\ImajenPagina" 
             alt="Contaminación en el agua" class="preview">

        <button onclick="alert('¡Recuerda siempre clasificar y reducir la basura!')">¡Consejo rápido!</button>
    </div>
</section>


<!-- Semana 1 -->
<section id="semana1">
    <h2>Semana 1: Fase 1 y Fase 2</h2>
    <div class="contenido">
        <p><strong>Fase 1:</strong> Investigación inicial para definir el problema y sus causas, así como la recolección de datos relevantes que servirán como base del proyecto.</p>
        <p><strong>Fase 2:</strong> Establecimiento de objetivos claros y justificación del proyecto, alineado con las necesidades detectadas en el entorno.</p>
        <a href="https://drive.google.com/drive/folders/1638xvhhpOnorhQHaAx9uI3ypkPcN0A0i?usp=sharing" target="_blank" class="descargar">Descargar Semana 1</a>
    </div>
</section>

<!-- Semana 2 -->
<section id="semana2">
    <h2>Semana 2: Fase 3 y Fase 4</h2>
    <div class="contenido">
        <p><strong>Fase 3:</strong> Planificación detallada de los recursos humanos, materiales, tecnológicos y financieros necesarios para ejecutar el proyecto.</p>
        <p><strong>Fase 4:</strong> Creación del diagrama de Gantt para visualizar las tareas, asignaciones y tiempos de ejecución.</p>
        <a href="https://drive.google.com/drive/folders/12z2xX6qnWcT-NJUbUNWGHO8UoDULXAR6?usp=sharing" target="_blank" class="descargar">Descargar Semana 2</a>
    </div>
</section>

<!-- Semana 3 -->
<section id="semana3">
    <h2>Semana 3: Fase 5 y Fase 6</h2>
    <div class="contenido">
        <p><strong>Fase 5:</strong> Implementación de las tecnologías emergentes seleccionadas, evaluando su efectividad y compatibilidad con el proyecto.</p>
        <p><strong>Fase 6:</strong> Pruebas, retroalimentación y ajustes necesarios para garantizar que el proyecto cumpla con sus objetivos.</p>
        <a href="https://drive.google.com/drive/folders/1yZAMu1uR-CBioHipMgYoWg_-apmkCRDj?usp=sharing" target="_blank" class="descargar">Descargar Semana 3</a>

        <!-- Catálogo Unidad 3 -->
        <h3>Catálogo de Tecnologías Emergentes (Unidad 3)</h3>
        <div class="caja">
            <p><strong>Inteligencia Artificial (IA):</strong> Automatización de procesos, análisis de datos y asistentes virtuales.<br><em>Ventajas:</em> Ahorro de tiempo, eficiencia.<br><em>Desventajas:</em> Alto costo de implementación.</p>
            <p><strong>Blockchain:</strong> Seguridad y trazabilidad en registros digitales.<br><em>Ventajas:</em> Transparencia, descentralización.<br><em>Desventajas:</em> Consumo energético elevado.</p>
            <p><strong>Impresión 3D:</strong> Creación de prototipos rápidos y piezas personalizadas.<br><em>Ventajas:</em> Innovación, accesibilidad.<br><em>Desventajas:</em> Costo de materiales.</p>
            <p><strong>Realidad Aumentada (AR):</strong> Experiencias interactivas en educación y marketing.<br><em>Ventajas:</em> Atractivo visual.<br><em>Desventajas:</em> Requiere dispositivos compatibles.</p>
        </div>
        
    </div>
</section>

<!-- Semana 4 -->
<section id="semana4">
    <h2>Semana 4 - Fase final</h2>
    <div class="contenido">
        <p><strong>Fase final: Presentación de mi proyecto en una página Web</strong></p>
        <p>Durante los módulos 22 y 23 se implementó el uso de las tecnologías emergentes para mejorar los procesos de un proyecto que busca dar solución a un problema específico en mi entorno.</p>
        <p>Como cierre, se presenta este sitio web y un video explicativo en el que comparto la experiencia y resultados obtenidos.</p>
        <a href="https://drive.google.com/drive/folders/1II8sfYHEiaVahaYYeqcUqWWKxT8w3w7I?usp=sharing" target="_blank" class="descargar">Descargar Semana 4</a>

         <!-- Infografía Semana 3 -->
        <h3>Infografía: Diseño de páginas Web</h3>
        <div class="caja">
            <p><strong>Principios de diseño:</strong> Simplicidad, contraste, jerarquía visual.</p>
            <p><strong>Estructura básica:</strong> Encabezado, menú, secciones y pie de página.</p>
            <p><strong>Accesibilidad:</strong> Texto legible, uso de colores adecuados, compatibilidad con lectores de pantalla.</p>
            <p><strong>Responsive Design:</strong> Adaptación a móviles, tablets y computadoras.</p>
        </div>
    </div>
</section>

<!-- Referencias -->
<section id="semana4">
    <h2>Referencias</h2>
    <div class="contenido">
        <p><strong>1</strong></p>
        <p>https://sl.bing.net/hmKYABEUpzM</p>
        <p></p>
        
    </div>
</section>




</body>
</html>
