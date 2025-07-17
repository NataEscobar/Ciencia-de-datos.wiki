<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Taller 1 - Introducción a R</title>
</head>
<body style="font-family: Arial, sans-serif; line-height: 1.6;">

  <h1>🧪 Taller 1: Primeros pasos con R — Laboratorio aplicado</h1>

  <p><strong>Duración estimada:</strong> 1.5 a 2 horas</p>

  <h2>🎯 Objetivo</h2>
  <p>Fortalecer la familiaridad con RStudio mediante la creación de objetos, uso de funciones, manipulación de vectores y estructuras básicas de datos.</p>

  <h2>📋 Instrucciones</h2>
  <ol>
    <li>Crea un nuevo proyecto en RStudio llamado <strong>Taller_R_basico</strong>.</li>
    <li>Dentro del proyecto, crea una carpeta <code>scripts</code> y guarda tu archivo <code>taller1.R</code>.</li>
    <li>Comenta todo tu código: cada paso debe estar explicado.</li>
    <li>Guarda tu script y entrega según lo que indique tu docente.</li>
  </ol>

  <h2>🧷 Contexto del ejercicio</h2>
  <p>Estás trabajando en una consultora que recopila y analiza información de estudiantes. Tu tarea es simular una base de datos con sus características y analizarla usando R.</p>

  <h2>🧩 Ejercicios</h2>

  <h3>1. Objetos y operaciones básicas</h3>
  <ul>
    <li>Crea tres objetos: <code>anio_actual</code> (2025), <code>edad_promedio_estudiantes</code> (22.4), <code>numero_estudiantes</code> (125).</li>
    <li>Calcula:
      <ul>
        <li>cuántos años han pasado desde el 2000,</li>
        <li>la edad total sumada de todos los estudiantes.</li>
      </ul>
    </li>
  </ul>

 <h3>2. Vectores</h3>
  <ul>
    <li>Crea <code>notas_ana</code> con 5 notas entre 2.5 y 5.0.</li>
    <li>Crea <code>materias</code> y asigna los nombres al vector anterior.</li>
    <li>Calcula:
      <ul>
        <li>Promedio, mínimo y máximo,</li>
        <li>Materias con nota &gt; 4.0,</li>
        <li>Materias reprobadas (&lt; 3.0).</li>
      </ul>
    </li>
  </ul>

  <h3>3. Vectores aleatorios</h3>
  <ul>
    <li>Genera <code>notas_simuladas</code> con el comando <code>rnorm()<code># ## ###  (200 valores, media = 3.5, sd = 0.6, redondea a 1 decimal).</li>
    <li>Cuenta:
      <ul>
        <li>Notas &gt; 4.5,</li>
        <li>Notas &lt; 3.0.</li>
      </ul>
    </li>
    <li>Crea un histograma y guarda el gráfico.</li>
  </ul>

  <h3>4. Valores faltantes</h3>
  <ul>
    <li>Introduce 5 <code>NA</code> en <code>notas_simuladas</code>.</li>
    <li>Identifica su posición y calcula el promedio ignorándolos.</li>
    <li>Crea un nuevo vector sin <code>NA</code>.</li>
  </ul>

  <h3>5. Matrices, listas y data frames</h3>
  <ul>
    <li>Crea una matriz 5x3 con notas de 5 estudiantes en 3 materias. Asigna nombres a filas y columnas.</li>
    <li>Extrae:
      <ul>
        <li>Las notas de Pedro,</li>
        <li>La segunda columna completa,</li>
        <li>La nota de Laura en la primera materia.</li>
      </ul>
    </li>
    <li>Crea una lista <code>perfil_ana</code> con:
      <ul>
        <li>Nombre, edad, notas,</li>
        <li>Una función que calcule el promedio.</li>
      </ul>
    </li>
    <li>Crea un <code>data.frame</code> con 5 estudiantes, dos notas y promedio. Filtra los que tienen promedio &gt; 4.2.</li>
  </ul>

  <h3>6. Conversión de estructuras</h3>
  <ul>
    <li>Convierte el <code>data.frame</code> a matriz.</li>
    <li>Convierte una lista de vectores a <code>data.frame</code>.</li>
    <li>Describe los cambios con <code>str()</code>.</li>
  </ul>

  <h3>7. Buenas prácticas</h3>
  <ul>
    <li>Agrega al inicio del script:
      <ul>
        <li>Limpieza del entorno (<code>rm(list = ls())</code>),</li>
        <li>Asignación de directorio de trabajo (manual o con <code>here</code>),</li>
        <li>Encabezado con tu nombre y fecha.</li>
      </ul>
    </li>
  </ul>

  <h2>✅ Entregables</h2>
  <ul>
    <li>Script <code>taller1.R</code> completo y comentado.</li>
    <li>Archivo <code>.RData</code> o captura del entorno si usaste proyecto.</li>
    <li>Comentario final opcional sobre qué fue lo más difícil.</li>
  </ul>

</body>
</html>
