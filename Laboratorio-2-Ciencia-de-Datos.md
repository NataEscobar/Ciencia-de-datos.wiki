<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Taller: Hábitos Musicales Juveniles, Data Management</title>
</head>
<body style="font-family: Arial, sans-serif; line-height: 1.6; max-width: 900px; margin: auto;">

  <h1> Taller tipo laboratorio: <em>Explorando hábitos musicales juveniles con R</em></h1>

  <p><strong>Objetivo general:</strong> Aplicar operaciones de manipulación de datos (selección, filtrado, resumen, creación de variables, pivoteo) sobre una base simulada de consumo musical juvenil en América Latina, desarrollando competencias en el uso de <code>dplyr</code>, <code>tidyr</code> y <code>skimr</code>.</p>

  <p><strong>Duración estimada:</strong> 1.5–2 horas</p>
  <p><strong>Base de datos utilizada:</strong> <code>musica_jovenes</code></p>
  <p><strong>Tamaño muestral:</strong> 300 personas entre 15 y 25 años de 6 países de América Latina.</p>

  <h2>1. Generación de la base de datos</h2>
  <p><strong>Ejercicio 1.1:</strong> Ejecuta el siguiente bloque de código en R para crear la base de datos simulada:</p>

  <pre><code>library(tidyverse)
library(skimr)

set.seed(123)
n &lt;- 300
paises &lt;- c("Colombia", "México", "Argentina", "Chile", "Perú", "Brasil")
generos &lt;- c("Pop", "Reguetón", "Trap", "Rock", "K-Pop", "Indie")
artistas &lt;- c("Bad Bunny", "Karol G", "Feid", "Rosalía", "BTS", "Taylor Swift", "Bizarrap", "Rauw Alejandro")

musica_jovenes &lt;- tibble(
  id = 1:n,
  pais = sample(paises, n, replace = TRUE),
  edad = sample(15:25, n, replace = TRUE),
  genero_musical_favorito = sample(generos, n, replace = TRUE),
  artista_favorito = sample(artistas, n, replace = TRUE),
  horas_musica_semana = round(rnorm(n, mean = 15, sd = 5), 1),
  gasto_mensual_musica = round(rnorm(n, mean = 8, sd = 4), 1),
  uso_redes_para_musica = sample(c("Sí", "No"), n, replace = TRUE, prob = c(0.85, 0.15)),
  playlist_propia = sample(c("Sí", "No"), n, replace = TRUE, prob = c(0.7, 0.3))
)</code></pre>

  <p><strong>Ejercicio 1.2:</strong> Explora la base usando las funciones <code>glimpse()</code>, <code>skim()</code> y <code>View()</code> para familiarizarte con su estructura.</p>

  <h2> 2. Exploración descriptiva</h2>
  <p>Realiza los siguientes análisis básicos:</p>
  <ul>
    <li><strong>Ejercicio 2.1:</strong> Calcular la edad promedio, horas de música a la semana y gasto mensual en música.</li>
    <li><strong>Ejercicio 2.2:</strong> Identificar los 5 artistas favoritos más frecuentes.</li>
    <li><strong>Ejercicio 2.3:</strong> Comparar el gasto mensual entre quienes tienen playlist propia y quienes no.</li>
    <li><strong>Ejercicio 2.4:</strong> Determinar qué país registra más horas promedio de música por semana.</li>
  </ul>

  <h2> 3. Filtrado de observaciones</h2>
  <ul>
    <li><strong>Ejercicio 3.1:</strong> Crear una nueva base que contenga solo a personas de entre 18 y 22 años, que escuchen más de 20 horas de música a la semana y usen redes para música.</li>
    <li><strong>Ejercicio 3.2:</strong> Crear una base con personas de Brasil o Argentina que tengan como artista favorito a Karol G o Feid.</li>
  </ul>

  <h2> 4. Selección y ordenamiento</h2>
  <ul>
    <li><strong>Ejercicio 4.1:</strong> Crear un nuevo objeto con columnas seleccionadas que consideres relevantes (mínimo 4 variables).</li>
    <li><strong>Ejercicio 4.2:</strong> Ordenar la base por <code>gasto_mensual_musica</code> en orden descendente.</li>
    <li><strong>Ejercicio 4.3:</strong> Ordenar por <code>pais</code> y dentro de cada país por <code>edad</code> de menor a mayor.</li>
  </ul>

  <h2> 5. Creación de variables</h2>
  <ul>
    <li><strong>Ejercicio 5.1:</strong> Crear la variable categórica <code>intensidad_musical</code>:
      <ul>
        <li><code>"Alta"</code> si <code>horas_musica_semana</code> &gt; 20</li>
        <li><code>"Media"</code> si está entre 10 y 20 (inclusive)</li>
        <li><code>"Baja"</code> si es &lt; 10</li>
      </ul>
    </li>
    <li><strong>Ejercicio 5.2:</strong> Crear la variable binaria <code>gasto_alto</code> (1 si gasto mensual &gt; 10 USD, 0 si no).</li>
    <li><strong>Ejercicio 5.3:</strong> Crear la variable <code>fan_badbunny</code> (1 si artista favorito es "Bad Bunny", 0 si no).</li>
  </ul>

  <h2> 6. Resúmenes</h2>

  <h3>Ejercicio 6.1:</h3>
  <p>Calcular por país:</p>
  <ul>
    <li>Horas promedio de música por semana.</li>
    <li>Proporción de personas que usan redes sociales para música.</li>
  </ul>

  <h3>Ejercicio 6.2:</h3>
  <p>Agrupar por <code>genero_musical_favorito</code> y calcular:</p>
  <ul>
    <li>Edad promedio.</li>
    <li>Gasto mensual promedio en música.</li>
    <li>Proporción de personas con playlist propia.</li>
  </ul>

  <h3>Ejercicio 6.3:</h3>
  <p>Agrupar por <code>intensidad_musical</code> y calcular:</p>
  <ul>
    <li>Gasto mensual promedio.</li>
    <li>Porcentaje de fanáticos de Bad Bunny.</li>
  </ul>

  <h2> 7. Transformación de formato</h2>
  <ul>
    <li><strong>Ejercicio 7.1:</strong> Usar <code>pivot_longer()</code> para transformar la base desde formato ancho (wide) a largo (long), reorganizando columnas de género musical o redes sociales por país.</li>
  </ul>

  <h2> 8. Encadenamiento con pipes</h2>
  <ul>
    <li><strong>Ejercicio 8.1:</strong> Usar pipes para filtrar por país y calcular el gasto promedio y proporción con playlist propia.</li>
    <li><strong>Ejercicio 8.2:</strong> Calcular para cada país el porcentaje de fans de cada artista usando encadenamiento.</li>
  </ul>

  <h2> 9. Análisis libre</h2>
  <ul>
    <li><strong>Ejercicio 9.1:</strong> Explorar si tener playlist propia está asociado al género musical favorito.</li>
    <li><strong>Ejercicio 9.2:</strong> Comparar gasto mensual entre niveles de <code>intensidad_musical</code>.</li>
    <li><strong>Ejercicio 9.3:</strong> Plantear una hipótesis propia y probarla usando las herramientas aprendidas.</li>
  </ul>

<h2> 10. Cierre</h2>
<p><strong>Entrega final:</strong></p>
<ul>
  <li>Guarda y entrega un script en formato <code>.R</code> con tu nombre y la fecha en la parte superior del archivo como comentario.</li>
  <li>Incluye todos los objetos, transformaciones y análisis realizados durante el taller.</li>
  <li>Usa comentarios explicativos (<code>#</code>) para cada bloque de código que desarrolles.</li>
  <li>No es obligatorio incluir gráficos, pero puedes agregar visualizaciones si lo consideras útil para ilustrar tus hallazgos.</li>
  <li>El archivo debe estar limpio y ordenado, de forma que cualquier persona pueda entender tu proceso analítico.</li>
</ul>
<p><strong>Opcional:</strong> Si lo deseas, puedes adjuntar una breve reflexión (3–5 líneas) al final del script sobre lo que aprendiste o qué parte te pareció más interesante.</p>
