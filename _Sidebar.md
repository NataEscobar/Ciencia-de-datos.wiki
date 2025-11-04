````markdown
# Laboratorio 7. Opiniones sobre cambio climático – análisis de texto y dashboard

## 🎯 Objetivo

Analizar un conjunto de opiniones sobre cambio climático y consumo responsable utilizando técnicas básicas de análisis de texto, y presentar los resultados en un **dashboard interactivo en R Markdown (flexdashboard)**.

El propósito es combinar el procesamiento de texto, el análisis cuantitativo y la comunicación visual de resultados.

El ejercicio se puede hacer en parejas.

---

## Parte 1. Base de datos

Cada pareja debe construir un archivo llamado **`cambio_climatico.csv`** con al menos **30 opiniones** breves (pueden ser hasta 50) que encuentren en redes sociales sobre el cambio climático y el consumo responsable.

La base puede incluir dos columnas:

| Variable | Descripción |
|-----------|--------------|
| `id` | Identificador numérico del texto |
| `texto` | Opinión escrita |

Ejemplo:

```text
id,texto
1,"Intento reducir el uso de plástico, pero las grandes empresas deberían hacer más."
2,"El cambio climático me preocupa; por eso uso menos transporte particular."
3,"No creo que reciclar cambie algo si los gobiernos no toman decisiones fuertes."
4,"Los productos sostenibles son más caros, eso hace difícil consumir responsablemente."
````

Guarda el archivo en la carpeta `data/`.

---

## Parte 2. Limpieza y exploración del texto

Abre un nuevo script en R y carga los paquetes:

```r
library(tidyverse)
library(tidytext)
library(tm)
library(wordcloud)
library(ggplot2)
```

Limpieza del texto, aquí les dejo una guía:

```r
textos <- read_csv("data/cambio_climatico.csv")

limpio <- textos %>%
  unnest_tokens(palabra, texto) %>%      # separa las palabras
  anti_join(stop_words, by = c("palabra" = "word")) %>%  # elimina stopwords
  count(palabra, sort = TRUE)
```

Visualización inicial:

```r
wordcloud(words = limpio$palabra, freq = limpio$n, max.words = 80, colors = brewer.pal(8, "Dark2"))
```

👉 *Pregunta:* ¿Qué palabras son más frecuentes? ¿Qué te dicen sobre las preocupaciones de las personas?

---

## Parte 3. TF-IDF

Objetivo: identificar las palabras más distintivas en los textos. Aquí una guía:

```r
tfidf <- textos %>%
  unnest_tokens(palabra, texto) %>%
  anti_join(stop_words, by = c("palabra" = "word")) %>%
  count(id, palabra, sort = TRUE) %>%
  bind_tf_idf(palabra, id, n)

tfidf %>%
  group_by(id) %>%
  slice_max(tf_idf, n = 5) %>%
  ggplot(aes(tf_idf, reorder_within(palabra, tf_idf, id), fill = id)) +
  geom_col(show.legend = FALSE) +
  facet_wrap(~id, scales = "free") +
  scale_y_reordered() +
  labs(title = "Palabras más distintivas por texto", x = "TF-IDF", y = "")
```

 *Pregunta:* ¿Qué tipo de palabras aparecen como más “propias” de ciertas opiniones?

---

## Parte 4. Análisis de sentimientos

Usa un diccionario de sentimientos (por ejemplo `bing` o `nrc`):

```r
sentimientos <- textos %>%
  unnest_tokens(palabra, texto) %>%
  inner_join(get_sentiments("bing")) %>%
  count(id, sentiment) %>%
  pivot_wider(names_from = sentiment, values_from = n, values_fill = 0) %>%
  mutate(balance = positive - negative)

ggplot(sentimientos, aes(x = id, y = balance, fill = balance > 0)) +
  geom_col(show.legend = FALSE) +
  labs(title = "Balance de sentimientos por texto", x = "Texto", y = "Balance (+/-)")
```

👉 *Pregunta:* ¿Predomina un tono optimista, crítico o mixto en las opiniones?

---

## Parte 5. Modelado de temas (LDA / STM)

Objetivo: identificar **temas recurrentes** en las opiniones.

```r
library(topicmodels)

dtm <- limpio %>%
  cast_dtm(id, palabra, n)

modelo <- LDA(dtm, k = 3, control = list(seed = 123))
temas <- tidy(modelo, matrix = "beta")

temas %>%
  group_by(topic) %>%
  slice_max(beta, n = 10) %>%
  ggplot(aes(beta, reorder_within(term, beta, topic), fill = factor(topic))) +
  geom_col(show.legend = FALSE) +
  facet_wrap(~topic, scales = "free") +
  scale_y_reordered() +
  labs(title = "Palabras más representativas por tema", x = "Importancia", y = "")
```

 *Pregunta:* ¿Qué nombres darías a los temas identificados?

---

## 📊 Parte 6. Dashboard en R Markdown (flexdashboard)

Ahora vas a crear un **dashboard interactivo** con los resultados anteriores.

Crea un nuevo archivo llamado:
`dashboard_clima.Rmd`

Agrega este encabezado YAML al inicio:

```yaml
---
title: "Opiniones sobre cambio climático"
output: 
  flexdashboard::flex_dashboard:
    orientation: rows
    vertical_layout: fill
---
```

Estructura sugerida:

````markdown
Row {data-height=200}
-------------------------------------
### Resumen general
```{r}
valueBox(value = nrow(textos), caption = "Número de opiniones")
valueBox(value = length(unique(limpio$palabra)), caption = "Palabras únicas")
````

### Palabras más frecuentes

```{r}
barplot(head(limpio$n, 15), names.arg = head(limpio$palabra, 15), las = 2)
```

---

## Row {data-height=400}

### TF-IDF

```{r}
# gráfico de TF-IDF (usa el código del paso anterior)
```

### Sentimientos

```{r}
# gráfico de balance de sentimientos
```

---

## Row {data-height=400}

### Temas (LDA)

```{r}
# gráfico de palabras por tema
```

### Conclusiones

> Las opiniones expresan principalmente preocupación y responsabilidad compartida entre individuos y empresas.
> El lenguaje es mayoritariamente crítico pero propositivo.

```

---

## Entregables

1. `cambio_climatico.csv`
2. Script de análisis (`analisis_texto.R` o `.Rmd`)
3. Dashboard (`dashboard_clima.Rmd` y `.html`)
4. Breve reflexión escrita (máx. 8 líneas) sobre lo aprendido.


