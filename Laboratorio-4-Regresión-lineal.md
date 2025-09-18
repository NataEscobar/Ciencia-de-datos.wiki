<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Taller de Correlación y Regresión Lineal en Elecciones</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 40px;
      line-height: 1.6;
      color: #333;
    }
    h1, h2, h3 {
      color: #003366;
    }
    code {
      background-color: #f4f4f4;
      padding: 2px 6px;
      border-radius: 3px;
      font-family: monospace;
    }
    pre {
      background-color: #f4f4f4;
      padding: 12px;
      border-radius: 5px;
      overflow-x: auto;
    }
    ul {
      margin-bottom: 20px;
    }
  </style>
</head>
<body>

<h1>Taller de Correlación y Regresión Lineal en Elecciones</h1>

<h2>Contexto</h2>
<p>
Una encuesta ficticia fue aplicada a 500 personas en un municipio, con el fin de estudiar factores que podrían estar relacionados con la intención de voto por el Partido A.
</p>

<p><strong>Variables recolectadas:</strong></p>
<ul>
  <li>Edad (años)</li>
  <li>Ingreso mensual (en dólares)</li>
  <li>Interés político (escala de 1 = nada interesado a 5 = muy interesado)</li>
  <li>Uso de redes sociales (horas promedio al día)</li>
  <li>Confianza en instituciones (escala de 1 a 10)</li>
  <li>Intención de voto por el Partido A (0–100%, variable dependiente)</li>
</ul>

<hr>

<h2>1. Generación de la base de datos</h2>
<p>Ejecute el siguiente código en R para crear la base de datos:</p>

<pre><code class="r">
# ============================================================
# BASE DE DATOS FICTICIA SOBRE ELECCIONES
# ============================================================
set.seed(123)
n <- 500

datos <- data.frame(
  edad = round(rnorm(n, mean = 40, sd = 12)),
  ingreso = round(rnorm(n, mean = 1500, sd = 500), 0),
  interes_politico = round(runif(n, 1, 5)),
  uso_redes = round(rnorm(n, mean = 3, sd = 1)),
  confianza_instituciones = round(runif(n, 1, 10), 0)
)

# Variable dependiente: intención de voto (0–100%)
datos$intencion_voto <- with(datos,
                             round(50 + 8*interes_politico +
                                   5*uso_redes - 0.3*edad +
                                   rnorm(n, mean = 0, sd = 10), 1))

# Forzar a estar entre 0 y 100
datos$intencion_voto[datos$intencion_voto < 0] <- 0
datos$intencion_voto[datos$intencion_voto > 100] <- 100

head(datos)
</code></pre>

<hr>

<h2>2. Correlación</h2>
<ol>
  <li>Calcule la <strong>matriz de correlación</strong> entre:
    <ul>
      <li>intención de voto</li>
      <li>interés político</li>
      <li>uso de redes sociales</li>
      <li>confianza en instituciones</li>
    </ul>
  </li>
  <li>Elabore un <strong>gráfico de correlación</strong>.</li>
</ol>

<p><strong>Preguntas guía:</strong></p>
<ul>
  <li>¿Qué variable se relaciona más fuertemente con la intención de voto?</li>
  <li>¿El signo de la correlación es positivo o negativo?</li>
</ul>

<hr>

<h2>3. Regresión lineal simple</h2>
<p>Estime un modelo donde la intención de voto dependa <strong>solo de interés político</strong>.</p>

<p><strong>Preguntas guía:</strong></p>
<ul>
  <li>¿Qué significa el coeficiente estimado de interés político?</li>
  <li>¿Cómo interpretar el intercepto?</li>
  <li>¿Qué nos dice el R² de este modelo?</li>
</ul>

<hr>

<h2>4. Regresión lineal múltiple</h2>
<p>Estime un modelo donde la intención de voto dependa de:</p>
<ul>
  <li>interés político</li>
  <li>uso de redes sociales</li>
  <li>edad</li>
</ul>

<p><strong>Preguntas guía:</strong></p>
<ul>
  <li>¿Qué variables tienen mayor efecto en la intención de voto?</li>
  <li>¿El efecto de la edad es positivo o negativo? ¿Por qué tendría sentido?</li>
  <li>¿Cuál modelo explica mejor la intención de voto: el simple o el múltiple? (compare R²)</li>
</ul>

<hr>

<h2>5. Verificación de supuestos</h2>
<p>Revise gráficamente los 4 supuestos de regresión:</p>
<ol>
  <li><strong>Linealidad</strong>: residuos vs valores ajustados.</li>
  <li><strong>Normalidad</strong>: histograma, QQ plot, prueba de Shapiro-Wilk.</li>
  <li><strong>Homoscedasticidad</strong>: gráfico de residuos estandarizados o prueba Breusch–Pagan.</li>
  <li><strong>Independencia</strong>: gráfico de residuos en el tiempo o prueba Durbin–Watson.</li>
</ol>

<p><strong>Extra:</strong></p>
<ul>
  <li>Calcule <strong>VIF</strong> para verificar multicolinealidad.</li>
  <li>Use <strong>Distancia de Cook</strong> y <strong>residuos estandarizados</strong> para revisar observaciones influyentes.</li>
</ul>

<hr>

<h2>6. Reflexión final</h2>
<ol>
  <li>¿Qué precauciones se deben tener al interpretar los coeficientes en una regresión lineal?
