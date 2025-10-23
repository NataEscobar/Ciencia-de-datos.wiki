<html><head></head><body><p>Perfecto.<br>
Aquí tienes una <strong>versión del taller solo con la base y las instrucciones</strong> —sin código ni referencias a R—, ideal para entregar a estudiantes en GitHub o en clase.<br>
Está en formato <strong>Markdown (.md)</strong>, lista para subir directamente como <code inline="">README.md</code> o entregarla en PDF.</p>
<hr>
<h1>Taller: Explorando el lenguaje con TF-IDF, Wordfish y STM</h1>
<h2>Objetivo</h2>
<p>Comprender y comparar tres enfoques distintos de análisis de texto aplicados a un conjunto de opiniones sobre el teletrabajo:</p>
<ol>
<li>
<p><strong>TF-IDF:</strong> identificar palabras distintivas o relevantes en cada documento.</p>
</li>
<li>
<p><strong>Wordfish:</strong> ubicar los textos en una escala semántica (por ejemplo, más positiva o más crítica).</p>
</li>
<li>
<p><strong>STM (Structural Topic Model):</strong> descubrir los temas principales que aparecen en los textos sin etiquetarlos previamente.</p>
</li>
</ol>
<hr>
<h2>Contexto</h2>
<p>La base de datos contiene <strong>20 opiniones reales o simuladas</strong> de personas que relatan su experiencia con el teletrabajo.<br>
Algunas destacan sus beneficios, otras sus dificultades, y algunas expresan posiciones intermedias.</p>
<p>El objetivo del taller no es evaluar el contenido, sino <strong>aprender a interpretar resultados de análisis de texto</strong>.</p>
<hr>
<h2>Base de datos</h2>
<p>Guarda esta información como <code inline="">teletrabajo.csv</code> en la carpeta <code inline="">data/</code>.</p>
<pre><code class="language-csv">id,texto
1,"El teletrabajo me ha permitido equilibrar mejor mi vida personal y laboral."
2,"A veces es difícil concentrarse en casa, pero valoro la flexibilidad que ofrece."
3,"El exceso de reuniones virtuales genera fatiga y reduce la productividad."
4,"Trabajar desde casa me ahorra tiempo de transporte y mejora mi bienestar."
5,"Siento aislamiento, me hace falta el contacto con mis compañeros de oficina."
6,"Las herramientas digitales funcionan bien, pero la comunicación se volvió más impersonal."
7,"Me gustaría un modelo híbrido, que combine trabajo remoto con días presenciales."
8,"El teletrabajo facilita la inclusión de personas con movilidad reducida."
9,"En casa tengo distracciones constantes y menos apoyo técnico que en la oficina."
10,"He desarrollado más autonomía y organización gracias al teletrabajo."
11,"El trabajo remoto me ha permitido pasar más tiempo con mi familia sin afectar mis resultados."
12,"La conexión a internet no siempre es estable y eso afecta las reuniones virtuales."
13,"Siento que mi jefe espera más horas de conexión que cuando estaba en la oficina."
14,"El ambiente en casa es más relajado, pero también hay más interrupciones."
15,"Me preocupa que el teletrabajo aumente las desigualdades entre quienes tienen mejores recursos tecnológicos."
16,"Trabajar a distancia ha reducido los costos de transporte y alimentación."
17,"El teletrabajo requiere más disciplina personal y habilidades de autogestión."
18,"La comunicación entre equipos se ha vuelto más lenta y con más malentendidos."
19,"Aprecio poder manejar mis propios horarios y organizar mi jornada según mis ritmos."
20,"Extraño la interacción cotidiana con mis colegas, aunque reconozco los beneficios de trabajar desde casa."
</code></pre>
<hr>
<h2>Instrucciones del taller</h2>
<h3>Parte 1: TF-IDF</h3>
<ul>
<li>
<p>Identifica las <strong>palabras más distintivas</strong> en cada documento.</p>
</li>
<li>
<p>Analiza cuáles son específicas de cada opinión y no se repiten en el resto.</p>
</li>
<li>
<p>Reflexiona:</p>
<ul>
<li>
<p>¿Qué tipo de lenguaje usan las opiniones más positivas o más críticas?</p>
</li>
<li>
<p>¿Por qué es útil TF-IDF frente a una simple frecuencia de palabras?</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>Parte 2: Wordfish</h3>
<ul>
<li>
<p>Interpreta un gráfico donde los textos están ordenados en un eje de posiciones (θ).</p>
</li>
<li>
<p>Observa qué textos se ubican en los extremos:</p>
<ul>
<li>
<p>¿Qué los caracteriza?</p>
</li>
<li>
<p>¿Podría ese eje representar una dimensión de <em>satisfacción – insatisfacción</em> o <em>optimismo – preocupación</em>?</p>
</li>
</ul>
</li>
<li>
<p>Reflexiona:</p>
<ul>
<li>
<p>¿Qué aporta Wordfish que no se puede observar solo con TF-IDF?</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>Parte 3: STM (Modelado de temas)</h3>
<ul>
<li>
<p>Supón que el modelo STM detectó tres temas principales:</p>
<ol>
<li>
<p><strong>Bienestar y equilibrio personal</strong></p>
</li>
<li>
<p><strong>Desafíos tecnológicos y comunicación</strong></p>
</li>
<li>
<p><strong>Condiciones laborales y organización del trabajo</strong></p>
</li>
</ol>
</li>
<li>
<p>Observa los textos y decide cuál se relaciona más con cada tema.</p>
</li>
<li>
<p>Reflexiona:</p>
<ul>
<li>
<p>¿Qué proporción aproximada crees que tiene cada tema en el conjunto de textos?</p>
</li>
<li>
<p>¿Cuáles parecen más frecuentes o centrales en la conversación?</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Análisis final</h2>
<ol>
<li>
<p>Resume en una tabla tus observaciones principales:</p>
</li>
</ol>

Técnica | Qué permite observar | Hallazgo principal
-- | -- | --
TF-IDF |   |  
Wordfish |   |  
STM |   |  


<ol start="2">
<li>
<p>Escribe un párrafo final (5 líneas máximo):</p>
<blockquote>
<p>¿Qué aprendiste sobre cómo cada método analiza el lenguaje?<br>
¿Qué técnica te pareció más útil para este tipo de datos?</p>
</blockquote>
</li>
</ol>
<hr>
<h2>Entrega</h2>
<p>Sube al repositorio los siguientes archivos:</p>
<pre><code>/taller_texto/
├── data/
│   └── teletrabajo.csv
└── README.md  (este documento)
</code></pre>
<p>Los resultados, interpretaciones o gráficas se discutirán en clase.</p>
<hr>