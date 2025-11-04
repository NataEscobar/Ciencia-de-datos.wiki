
<h1>Laboratorio 7. Opiniones sobre cambio climático – análisis de texto y dashboard</h1>

<h2> Objetivo</h2>

<p>
Analizar un conjunto de opiniones sobre cambio climático y consumo responsable utilizando técnicas básicas de análisis de texto, y presentar los resultados en un <strong>dashboard interactivo en R Markdown (flexdashboard)</strong>.
</p>

<p>
El propósito es combinar el procesamiento de texto, el análisis cuantitativo y la comunicación visual de resultados.
</p>

<p>El ejercicio se puede hacer en parejas.</p>

<hr>

<h2>Parte 1. Base de datos</h2>

<p>
Cada pareja debe construir un archivo llamado <strong><code>cambio_climatico.csv</code></strong> con al menos <strong>30 opiniones</strong> breves (pueden ser hasta 50) que encuentren en redes sociales sobre el cambio climático y el consumo responsable.
</p>

<p>La base puede incluir dos columnas:</p>

<table border="1" cellspacing="0" cellpadding="4">
  <thead>
    <tr>
      <th>Variable</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td>Identificador numérico del texto</td>
    </tr>
    <tr>
      <td><code>texto</code></td>
      <td>Opinión escrita</td>
    </tr>
  </tbody>
</table>

<p>Ejemplo:</p>

<pre><code>id,texto
1,"Intento reducir el uso de plástico, pero las grandes empresas deberían hacer más."
2,"El cambio climático me preocupa; por eso uso menos transporte particular."
3,"No creo que reciclar cambie algo si los gobiernos no toman decisiones fuertes."
4,"Los productos sostenibles son más caros, eso hace difícil consumir responsablemente."
</code></pre>

<p>Guarda el archivo en la carpeta <code>data/</code>.</p>

<hr>

<h2>Parte 2. Limpieza y exploración del texto</h2>

<p>Abre un nuevo script en R y carga los paquetes:</p>

<pre><code class="language-r">library(tidyverse)
library(tidytext)
library(tm)
library(wordcloud)
library(ggplot2)
</code></pre>

<p>Limpieza del texto, aquí les dejo una guía:</p>

<pre><code class="language-r">textos &lt;- read_csv("data/cambio_climatico.csv")

limpio &lt;- textos %&gt;%
  unnest_tokens(palabra, texto) %&gt;%      # separa las palabras
  anti_join(stop_words, by = c("palabra" = "word")) %&gt;%  # elimina stopwords
  count(palabra, sort = TRUE)
</code></pre>

<p>Visualización inicial:</p>

<pre><code class="language-r">wordcloud(words = limpio$palabra, freq = limpio$n, max.words = 80, colors = brewer.pal(8, "Dark2"))
</code></pre>

<p><strong> Pregunta:</strong> ¿Qué palabras son más frecuentes? ¿Qué te dicen sobre las preocupaciones de las personas?</p>

<hr>

<h2>Parte 3. TF-IDF</h2>

<p>Objetivo: identificar las palabras más distintivas en los textos. Aquí una guía:</p>

<pre><code class="language-r">tfidf &lt;- textos %&gt;%
  unnest_tokens(palabra, texto) %&gt;%
  anti_join(stop_words, by = c("palabra" = "word")) %&gt;%
  count(id, palabra, sort = TRUE) %&gt;%
  bind_tf_idf(palabra, id, n)

tfidf %&gt;%
  group_by(id) %&gt;%
  slice_max(tf_idf, n = 5) %&gt;%
  ggplot(aes(tf_idf, reorder_within(palabra, tf_idf, id), fill = id)) +
  geom_col(show.legend = FALSE) +
  facet_wrap(~id, scales = "free") +
  scale_y_reordered() +
  labs(title = "Palabras más distintivas por texto", x = "TF-IDF", y = "")
</code></pre>

<p><strong>Pregunta:</strong> ¿Qué tipo de palabras aparecen como más “propias” de ciertas opiniones?</p>

<hr>

<h2>Parte 4. Análisis de sentimientos</h2>

<p>Usa un diccionario de sentimientos (por ejemplo <code>bing</code> o <code>nrc</code>):</p>

<pre><code class="language-r">sentimientos &lt;- textos %&gt;%
  unnest_tokens(palabra, texto) %&gt;%
  inner_join(get_sentiments("bing")) %&gt;%
  count(id, sentiment) %&gt;%
  pivot_wider(names_from = sentiment, values_from = n, values_fill = 0) %&gt;%
  mutate(balance = positive - negative)

ggplot(sentimientos, aes(x = id, y = balance, fill = balance &gt; 0)) +
  geom_col(show.legend = FALSE) +
  labs(title = "Balance de sentimientos por texto", x = "Texto", y = "Balance (+/-)")
</code></pre>

<p><strong> Pregunta:</strong> ¿Predomina un tono optimista, crítico o mixto en las opiniones?</p>

<hr>

<h2>Parte 5. Modelado de temas (LDA / STM)</h2>

<p>Objetivo: identificar <strong>temas recurrentes</strong> en las opiniones.</p>

<pre><code class="language-r">library(topicmodels)

dtm &lt;- limpio %&gt;%
  cast_dtm(id, palabra, n)

modelo &lt;- LDA(dtm, k = 3, control = list(seed = 123))
temas &lt;- tidy(modelo, matrix = "beta")

temas %&gt;%
  group_by(topic) %&gt;%
  slice_max(beta, n = 10) %&gt;%
  ggplot(aes(beta, reorder_within(term, beta, topic), fill = factor(topic))) +
  geom_col(show.legend = FALSE) +
  facet_wrap(~topic, scales = "free") +
  scale_y_reordered() +
  labs(title = "Palabras más representativas por tema", x = "Importancia", y = "")
</code></pre>

<p><strong>Pregunta:</strong> ¿Qué nombres darías a los temas identificados?</p>

<hr>

<h2> Parte 6. Dashboard en R Markdown (flexdashboard)</h2>

<p>Ahora vas a crear un <strong>dashboard interactivo</strong> con los resultados anteriores.</p>

<p>Crea un nuevo archivo llamado:<br>
<code>dashboard_clima.Rmd</code>
</p>

<p>Agrega este encabezado YAML al inicio:</p>

<pre><code class="language-yaml">---
title: "Opiniones sobre cambio climático"
output: 
  flexdashboard::flex_dashboard:
    orientation: rows
    vertical_layout: fill
---
</code></pre>

<p><strong>Estructura sugerida:</strong></p>

<pre><code>Row {data-height=200}
-------------------------------------
### Resumen general
```{r}
valueBox(value = nrow(textos), caption = "Número de opiniones")
valueBox(value = length(unique(limpio$palabra)), caption = "Palabras únicas")
