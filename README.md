# Apuntes-Graficacion
Introducción a la Graficación por Computadora

La graficación por computadora es el área de la informática encargada de crear, manipular y representar imágenes digitales mediante algoritmos y técnicas matemáticas. Permite generar imágenes en dos y tres dimensiones que se utilizan en videojuegos, cine, arquitectura, simulación, diseño industrial, medicina y muchas otras áreas.

Se fundamenta en conceptos matemáticos como la geometría, el álgebra lineal, la trigonometría y el cálculo, los cuales permiten modelar objetos, transformarlos y representarlos visualmente en una pantalla.

# 1.1 Historia y evolución de la graficación por computadora

La graficación por computadora surge en la década de 1950 junto con el desarrollo de las primeras computadoras. En sus inicios se utilizaban pantallas vectoriales y los gráficos eran muy simples.

En 1963, Ivan Sutherland desarrolló Sketchpad, considerado el primer sistema interactivo de gráficos por computadora. Este sistema permitió dibujar directamente en una pantalla mediante una interfaz gráfica.

Durante las décadas de 1970 y 1980 se desarrollaron algoritmos fundamentales para el dibujo de líneas, relleno de polígonos y eliminación de superficies ocultas. También comenzaron a utilizarse gráficos generados por computadora en el cine.

En la década de 1990 se produjo un gran avance con el desarrollo de tarjetas gráficas (GPU) y motores gráficos para videojuegos, lo que permitió gráficos tridimensionales más realistas.

En la actualidad, la graficación por computadora incluye renderizado en tiempo real, realidad virtual, realidad aumentada, simulaciones avanzadas y técnicas de inteligencia artificial aplicadas al procesamiento de imágenes.

# 1.2 Áreas de aplicación

La graficación por computadora tiene múltiples aplicaciones:

Videojuegos: creación de entornos interactivos en dos y tres dimensiones.

Cine y animación: efectos especiales, personajes digitales y películas animadas.

Arquitectura e ingeniería: modelado de edificios, simulación estructural y visualización de proyectos.

Medicina: reconstrucción tridimensional de órganos y análisis de imágenes médicas.

Simulación: entrenamiento de pilotos, conductores y simulaciones industriales.

Diseño gráfico: creación de logotipos, ilustraciones y contenido visual digital.

# 1.3 Aspectos matemáticos de la graficación

La graficación por computadora depende en gran medida de las matemáticas.

Geometría: permite definir puntos, líneas, planos y sólidos en el espacio.

Álgebra lineal: utiliza vectores y matrices para realizar transformaciones como traslación, rotación y escalado de objetos.

Trigonometría: se emplea para generar movimientos circulares, calcular ángulos y trabajar con curvas.

Cálculo: se utiliza en modelos de iluminación, sombras, curvas paramétricas y superficies complejas.

Sin estos fundamentos matemáticos no sería posible representar objetos con precisión en un entorno digital.

# 1.4 Modelos del color: RGB, CMY, HSV y HSL

Los modelos de color permiten representar colores en sistemas digitales.

RGB (Red, Green, Blue): es un modelo aditivo basado en la mezcla de luz. Se utiliza en pantallas y dispositivos electrónicos. Los valores suelen ir de 0 a 255 por cada componente.

CMY (Cyan, Magenta, Yellow): es un modelo sustractivo utilizado en impresión. Funciona absorbiendo luz. Generalmente se usa la variante CMYK, donde la K representa el negro.

HSV (Hue, Saturation, Value): representa el color mediante tono, saturación y valor (brillo). Es más intuitivo para la edición visual.

HSL (Hue, Saturation, Lightness): similar a HSV, pero utiliza luminosidad en lugar de valor, lo que facilita el ajuste de claridad del color.

# 1.5 Representación y trazo de líneas y polígonos

Líneas: se representan matemáticamente mediante puntos iniciales y finales o ecuaciones paramétricas. Un algoritmo importante es el de Bresenham, que permite dibujar líneas usando cálculos eficientes.

Polígonos: están formados por una lista de vértices conectados por aristas. Son la base del modelado tridimensional. En el proceso de renderizado se realizan operaciones como relleno, cálculo de normales y eliminación de superficies ocultas.

Los polígonos son fundamentales en gráficos 3D, ya que los objetos complejos se construyen a partir de múltiples polígonos.

1.5 Formatos de imagen

Las imágenes digitales pueden almacenarse en distintos formatos, dependiendo del uso.

JPG: utiliza compresión con pérdida, ideal para fotografías.

PNG: utiliza compresión sin pérdida y permite transparencia.

GIF: soporta animaciones simples y está limitado a 256 colores.

BMP: formato sin compresión, genera archivos de gran tamaño.

TIFF: formato de alta calidad usado en impresión profesional.

Cada formato tiene ventajas y desventajas según la aplicación.

# 1.6 Procesamiento de mapas de bits

Un mapa de bits es una imagen formada por una matriz de píxeles. Cada píxel almacena información de color.

Por ejemplo, una imagen de 1920 por 1080 píxeles contiene más de dos millones de píxeles.

La profundidad de color determina cuántos colores puede representar una imagen. Por ejemplo, 8 bits permiten 256 colores, mientras que 24 bits permiten aproximadamente 16 millones de colores.

El procesamiento de mapas de bits incluye operaciones como aplicación de filtros, ajuste de brillo y contraste, detección de bordes, reducción de ruido y compresión.

Conclusión

La graficación por computadora es una disciplina que combina matemáticas, programación y diseño visual para generar imágenes digitales. Su evolución ha permitido avances significativos en múltiples áreas tecnológicas y continúa desarrollándose gracias a nuevas técnicas y mejoras en hardware y software.
