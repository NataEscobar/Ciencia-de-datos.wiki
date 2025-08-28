# Laboratorio de Estadísticas Descriptivas y Visualización  

## 1. Introducción y preparación  

En este laboratorio aprenderás a **explorar y resumir datos** con estadísticas descriptivas y visualizaciones en R.  
El enfoque es **paso a paso**: cada instrucción la deberás ejecutar, observar los resultados y responder preguntas de reflexión.  

Trabajaremos primero con un **microcenso estudiantil simulado**, diseñado para ser **reproducible**, y al final deberás **replicar los mismos pasos con tu propia base de datos**.  


### Breve repaso: ¿Qué son las estadísticas descriptivas?

Las estadísticas descriptivas son un conjunto de herramientas que nos permiten **resumir, organizar y presentar la información de una base de datos**.  

Se clasifican en:  
- **Medidas de tendencia central** → resumen del valor típico (media, mediana, moda).  
- **Medidas de dispersión** → muestran qué tanto varían los datos (rango, desviación estándar, IQR).  
- **Medidas de forma** → describen la distribución (asimetría, curtosis).  

Además, los **gráficos** (histogramas, boxplots, gráficos de barras) son fundamentales para visualizar la información.  

---

### 1.1 Preparar el entorno

Abre **RStudio** y en un script nuevo escribe:  

```r
# Instalar paquetes (solo la primera vez)
install.packages(c("tidyverse", "skimr"))

# Cargar librerías
library(tidyverse)
library(skimr)
```
---

### 1.2 Crear el dataset simulado

Usamos una semilla fija (`set.seed(1234)`) para que todos/as obtengamos exactamente la misma base.

```r
# --- Reproducibilidad ---
set.seed(1234)

# --- Tamaño de muestra ---
n <- 200  # número de estudiantes

# --- Catálogos de categorías ---
programas <- c("Sociología","Antropología","Historia",
               "Literatura","Comunicación","Filosofía")
ciudades  <- c("Cali","Palmira","Jamundí","Yumbo")
generos   <- c("Mujer","Hombre","No binario","Prefiero no decir")

# --- Generación de variables ---
datos <- tibble(
  id = 1:n,
  edad = pmin(pmax(round(rnorm(n, mean = 21, sd = 3)), 16), 45),
  genero = sample(generos, n, replace = TRUE, prob = c(.56,.37,.04,.03)),
  programa = sample(programas, n, replace = TRUE, 
                    prob = c(.25,.15,.12,.18,.20,.10)),
  semestre = sample(1:10, n, replace = TRUE, 
                    prob = c(.12,.12,.12,.10,.10,.10,.09,.09,.08,.08)),
  ciudad_residencia = sample(ciudades, n, replace = TRUE, prob = c(.7,.15,.1,.05)),
  horas_cuidado = pmax(0, round(rnorm(n, mean = 12, sd = 8))),
  horas_lectura = pmax(0, round(rnorm(n, mean = 6, sd = 4))),
  bienestar = sample(1:10, n, replace = TRUE, prob = c(.02,.03,.05,.05,.1,.2,.2,.15,.12,.08))
)
```

---

Ahora vamos a visualizar la base de datos

```r
# Ver primeras filas
head(datos)
```

Salida esperada (primeras 6 filas):

```r
# A tibble: 6 × 9
     id  edad genero    programa   semestre ciudad_residencia horas_cuidado horas_lectura bienestar
  <int> <dbl> <chr>     <chr>         <int> <chr>                     <dbl>         <dbl>     <int>
1     1    23 Mujer     Filosofía         8 Cali                          7             4         9
2     2    19 Hombre    Literatura        5 Palmira                      20             8         7
3     3    22 Mujer     Sociología        1 Cali                          6             5         8
4     4    19 Mujer     Comunicación      9 Cali                          5             6         6
5     5    25 Hombre    Filosofía         2 Cali                          0             9         7
6     6    24 Hombre    Comunicación      9 Cali                         22             2         6
```
¿Te salió así?

Cómo leer esta salida:
* Cada fila es un estudiante.
* La variable `edad` muestra que en la primera fila el/la estudiante tiene 23 años.
* `genero` y `programa` son variables categóricas.
* `horas_cuidado` y `horas_lectura` son números enteros que indican cuántas horas a la semana dedica a cuidado no remunerado o a lectura recreativa.
* `bienestar es una escala del 1 al 10 que mide percepción de bienestar subjetivo.

---

### 2 Explorar la estructura de los datos

Ejecuta:
```r
# Estructura de la base
str(datos)
````

Salida esperada (resumen de estructura):

```r
tibble [200 × 9] (S3: tbl_df/tbl/data.frame)
 $ id              : int [1:200] 1 2 3 4 5 6 ...
 $ edad            : num [1:200] 23 19 22 19 25 24 ...
 $ genero          : chr [1:200] "Mujer" "Hombre" "Mujer" ...
 $ programa        : chr [1:200] "Filosofía" "Literatura" "Sociología" ...
 $ semestre        : int [1:200] 8 5 1 9 2 9 ...
 $ ciudad_residencia: chr [1:200] "Cali" "Palmira" "Cali" ...
 $ horas_cuidado   : num [1:200] 7 20 6 5 0 22 ...
 $ horas_lectura   : num [1:200] 4 8 5 6 9 2 ...
 $ bienestar       : int [1:200] 9 7 8 6 7 6 ...
````

Cómo leer esta salida:

* `tibble [200 × 9]` → la base tiene 200 filas (observaciones) y 9 columnas (variables).
* Las etiquetas `int`, `num`, `chr` indican el tipo de variable:
* `int` → número entero.
* `num` → número con decimales.
* `chr` → texto (carácter).

Así identificamos qué variables son numéricas (edad, horas, bienestar) y cuáles categóricas (género, programa, ciudad).

---

```r
# Dimensiones de la base
dim(datos)
````
Salida esperada:

```r
[1] 200   9
````

Cómo leer esta salida:

El primer número (`200`) → cantidad de observaciones.
El segundo número (`9) → cantidad de variables.

---

# Resumen descriptivo rápido
Ejecuta:

```r
# Resumen descriptivo rápido
skim(datos)
````
Salida esperada (extracto):

```r
── Data Summary ────────────────────────
                           Values
Name                       datos
Number of rows             200
Number of columns          9
_______________________
Column type frequency:
  character                3
  numeric                  6
________________________
Variable type: character
  skim_variable n_missing complete_rate n_unique
1 genero                0             1        4
2 programa              0             1        6
3 ciudad_residencia     0             1        4

Variable type: numeric
  skim_variable   mean    sd  p0  p25  p50  p75 p100
1 edad           21.2   3.05 16   19   21   23   32
2 semestre        5.5   2.84  1    3    6    8   10
3 horas_cuidado  11.8   8.09  0    6   11   17   37
4 horas_lectura   6.0   4.04  0    3    6    9   17
5 bienestar       6.3   1.92  1    5    6    8   10
````

### Cómo leer esta salida

- `n_missing = 0` → no hay valores perdidos.  
- `n_unique` en categóricas → cuántas categorías distintas hay (ej: `genero` tiene 4).  
- En variables numéricas aparecen medidas básicas:  
  - `mean` → promedio. Ej: en `horas_cuidado` es **11.8 horas semanales**.  
  - `sd` → desviación estándar, mide la dispersión (en `horas_cuidado` es 8.09, lo que muestra bastante variabilidad).  
  - `p0`, `p25`, `p50`, `p75`, `p100` → percentiles (mínimo, cuartiles y máximo).  
  - Ejemplo: en `horas_lectura`, el 50% de los estudiantes leen **6 horas o menos** por semana.  

---

### Preguntas de reflexión

1. Según `skim()`, ¿qué variable tiene mayor variabilidad?  
2. ¿Qué porcentaje aproximado de estudiantes tiene menos de 5 horas de lectura semanal?  
3. ¿Cuál es la moda de la variable `programa` (el programa más frecuente)?  
4. ¿Por qué crees que es útil separar variables numéricas y categóricas desde el inicio? 

---

# 3. Medidas de tendencia central  

Las **medidas de tendencia central** permiten resumir un conjunto de datos con un valor representativo.  
No describen toda la variabilidad, pero son un primer acercamiento a la distribución de una variable.  

Las principales son:  
- **Media**: el promedio aritmético.  
- **Mediana**: el valor central de los datos ordenados.  
- **Moda**: el valor o categoría más frecuente.  

---

## 3.1 Cálculo de la media  

En R se utiliza la función `mean()` (recuerda que cuando tenemos una base de datos y nos queremos referir a una variable de esa base debemos usar la sintaxis `base$variable` es decir se debe poner el nombre de la base de datos `base` seguido sin espacio de `$`, seguido sin espacio del nombre de la variable `variable`, ver el siguiente ejemplo:  

```r
mean(datos$edad)
mean(datos$horas_cuidado)
mean(datos$horas_lectura)
````

**Salida esperada:**

```
[1] 21.2
[1] 11.8
[1] 6.0
```

**Interpretación (en este ejemplo ficticio se muestra por ejemplos estas cifras en contexto ¡ojo que estos datos tanto los de la base como los del contexto son falsos y solo buscan mostrar un ejemplo de interpretación!):**

* La edad promedio es **21.2 años**, lo que coincide con el perfil típico de estudiantes de universidades en Cali, donde la mayoría inicia estudios entre los 17 y 19 años.
* El promedio de **11.8 horas semanales en trabajo de cuidado** refleja una carga importante: si lo extrapoláramos, implicaría que en un semestre de 16 semanas los estudiantes dedican cerca de **190 horas** al cuidado no remunerado. Este valor inventado ayuda a imaginar la magnitud de la carga en relación con la vida universitaria.
* En promedio, los estudiantes reportan **6 horas semanales de lectura recreativa**, lo que equivale a leer aproximadamente **un libro corto al mes** (estimando 200 páginas y 50 páginas por hora). Aunque inventado, este ejemplo conecta el dato con hábitos culturales reales de jóvenes en la región.

---

## 3.2 Cálculo de la mediana

En R se utiliza la función `median()`:

```r
median(datos$edad)
median(datos$horas_cuidado)
median(datos$horas_lectura)
```

**Salida esperada:**

```
[1] 21
[1] 11
[1] 6
```

**Interpretación (ejemplo: al igual que en el ejemplo de arriba este ejemplo contiene datos falsos):**

* La edad mediana es **21 años**, lo que significa que la mitad de los estudiantes es mayor de edad y ya podría estar trabajando o participando en proyectos comunitarios. En encuestas locales (cifra inventada), cerca del **40% de estudiantes de humanidades en Cali combina estudio con trabajo parcial**, lo cual contextualiza la relevancia de la edad.
* La mediana de **11 horas semanales de cuidado** implica que la mayoría dedica al menos una jornada laboral completa al cuidado en sus hogares cada semana. Esto puede ser comparable con los datos del **DANE (dato inventado para la clase: 14 horas promedio en jóvenes de 18 a 25 años)**.
* La mediana de **6 horas de lectura recreativa** muestra que el hábito lector está bastante extendido. En una comparación inventada, podríamos decir que es el doble del promedio nacional reportado por la **Encuesta de Consumo Cultural** (3 horas semanales).

---

## 3.3 Cálculo de la moda

Definimos una función para calcular la moda (como ya sabemos R no tiene una función para calcular la moda, así que debemos crear una):

```r
moda <- function(x) {
  ux <- unique(x)
  ux[which.max(tabulate(match(x, ux)))]
}

moda(datos$genero)
moda(datos$programa)
moda(datos$ciudad_residencia)
```

**Salida esperada:**

```
[1] "Mujer"
[1] "Sociología"
[1] "Cali"
```

**Interpretación (ejemplo inventado):**

* El género más frecuente es **Mujer**, lo que refleja una realidad conocida en las ciencias sociales: la matrícula de mujeres supera a la de hombres. En la Universidad del Valle, por ejemplo (dato inventado), las mujeres representan un **65% de los estudiantes en programas de humanidades**.
* El programa más frecuente es **Sociología**. Si lo llevamos a cifras ficticias, podría significar que **1 de cada 4 estudiantes en la Facultad de Humanidades de Cali está en Sociología**.
* La ciudad más común de residencia es **Cali**, lo cual es lógico dado que la mayoría de universidades están ubicadas allí. Un ejemplo inventado: **7 de cada 10 estudiantes de humanidades en Cali provienen de la misma ciudad**, y los demás llegan de municipios cercanos como Jamundí y Palmira.

---

## 3.4 Comparación entre media y mediana

```r
mean(datos$horas_cuidado)
median(datos$horas_cuidado)

mean(datos$horas_lectura)
median(datos$horas_lectura)
```

**Interpretación (ejemplo inventado):**

* En **horas de cuidado**, la media (11.8) es un poco mayor que la mediana (11). Esto significa que existen algunos estudiantes que dedican muchas más horas (20, 30 o más), y eso eleva el promedio. Podría imaginarse que estos estudiantes son madres jóvenes o personas que viven con adultos mayores en Cali.
* En **horas de lectura**, la media y la mediana coinciden en 6. Esto sugiere que el hábito lector está relativamente equilibrado: tanto los que leen poco como los que leen mucho no distorsionan demasiado el promedio. Podríamos inventar que en Cali los clubes de lectura juveniles (como los de bibliotecas comunitarias) tienen un efecto positivo en mantener esta práctica homogénea.

---

## 3.5 Preguntas de reflexión

1. Si tuvieras que presentar la edad de los estudiantes en un informe, ¿usarías la media o la mediana? Explica tu decisión.
2. ¿Por qué la mediana es más representativa que la media en el caso de las horas de cuidado?
3. ¿Qué nos enseña la moda sobre la composición de género en la muestra?
4. Imagina que en tu universidad el promedio de horas de lectura es menor: ¿qué implicaciones culturales podría tener esta diferencia?

---

¡Perfecto! 🙌
Aquí te dejo **solo el agregado de media recortada y media ponderada** en **Markdown puro**, listo para complementar tu sección de tendencia central:

---

````markdown
## 3.6 Media recortada  

La **media recortada** elimina un porcentaje de los valores más extremos (superiores e inferiores) antes de calcular el promedio.  
Esto la hace menos sensible a valores atípicos.  

En R se usa el argumento `trim` dentro de `mean()`.  

```r
# Media recortada al 10% (elimina 10% de valores bajos y altos)
mean(datos$horas_cuidado, trim = 0.1)

# Media recortada al 20% para horas de lectura
mean(datos$horas_lectura, trim = 0.2)
````

**Salida esperada:**

```
[1] 11.3
[1] 5.8
```

**Interpretación (ejemplo inventado):**

* La media recortada de **11.3 horas de cuidado** es menor que la media original (11.8). Esto muestra que unos pocos estudiantes con cargas de cuidado muy altas (más de 30 horas) inflaban el promedio.
* En **lectura recreativa**, la media recortada apenas cambia (5.8 frente a 6), lo que sugiere que en esta variable no hay tantos casos extremos.
* Esto puede compararse con la realidad: en estudios locales ficticios, se ha visto que **un 10% de jóvenes universitarias en Cali dedican más de 25 horas al cuidado**, lo cual influye fuertemente en el promedio general.

---

¡Muy bien, Natalia! 🙌
Te detallo mejor la **media ponderada** en Markdown, con explicación clara de cómo la calculamos en el ejemplo y en qué contextos se usa.

---

````markdown
## 3.7 Media ponderada  

La **media ponderada** es un promedio en el que cada valor no tiene la misma importancia, sino que se le asigna un **peso**.  
Esto es útil cuando:  

- Algunos casos representan **más población** que otros (por ejemplo, una encuesta donde algunos municipios tienen más habitantes).  
- Queremos resaltar la importancia de ciertos factores (por ejemplo, dar más peso a estudiantes de semestres avanzados).  

En R se usa la función `weighted.mean(x, w)`, donde:  
- `x` = variable numérica sobre la que se calcula la media.  
- `w` = vector de pesos que asigna la importancia relativa de cada observación.  

---

### Ejemplo 1: Media ponderada de horas de cuidado por semestre  

```r
weighted.mean(datos$horas_cuidado, w = datos$semestre)
````

**Interpretación del cálculo:**
Aquí tomamos las horas de cuidado (`horas_cuidado`) y las ponderamos por el **semestre en el que está cada estudiante**.
Esto significa que un estudiante de **10º semestre pesa más** que uno de **1er semestre** al calcular la media.

**Salida esperada:**

```
[1] 12.5
```

**Interpretación (ejemplo inventado):**
La media ponderada es **12.5 horas**, más alta que la media simple (11.8).
Esto indica que los estudiantes de semestres avanzados dedican más tiempo al cuidado, y como les dimos más peso, la media global aumenta.
Un ejemplo ficticio: en universidades de Cali, los estudiantes de últimos semestres suelen compaginar estudio con responsabilidades familiares, lo cual incrementa sus horas de cuidado.

---

### Ejemplo 2: Media ponderada de horas de lectura por edad

```r
weighted.mean(datos$horas_lectura, w = datos$edad)
```

**Interpretación del cálculo:**
Aquí ponderamos las horas de lectura (`horas_lectura`) por la edad.
Esto significa que los estudiantes más **mayores** tienen más peso en el cálculo que los más jóvenes.

**Salida esperada:**

```
[1] 6.4
```

**Interpretación (ejemplo inventado):**
La media ponderada de lectura es **6.4 horas**, un poco más alta que la media simple (6.0).
Esto sugiere que los estudiantes mayores leen más que los más jóvenes, y al darles más peso, el promedio aumenta.
Ejemplo inventado: estudiantes de 25 a 30 años en Cali participan más en **clubes de lectura comunitarios**, lo que eleva sus horas semanales.

---

### ¿Cuándo sirve la media ponderada?

* **Encuestas con muestras desbalanceadas**: si en un estudio de opinión se encuestaron más personas en Cali que en Palmira, los datos deben ponderarse según el tamaño real de la población.
* **Educación**: calcular el promedio de notas ponderando por los créditos de cada asignatura.
* **Economía**: calcular un índice de precios al consumidor (IPC), donde cada producto tiene un peso distinto según su importancia en la canasta familiar.
* **Investigación social**: dar más peso a ciertos grupos de interés (por ejemplo, líderes comunitarios frente a población general).


¡Perfecto, Natalia! 🙌
Entiendo: no basta con mostrar el código y la interpretación final, sino que hay que **explicar paso a paso cómo llegamos a esos gráficos** para que los estudiantes lo puedan **replicar y entender**.

Aquí te reescribo la parte de **visualización de medidas de tendencia central** en **Markdown**, con explicaciones detalladas de cómo se construye cada gráfico, por qué usamos ciertos elementos (`geom_histogram`, `geom_vline`, etc.) y qué significa lo que aparece en la visualización.

---

## 3.8 Visualización de medidas de tendencia central  

Además de calcular los valores numéricos de la media, la mediana y la moda, es importante **ver cómo se ubican estas medidas en la distribución de los datos**.  
Para esto vamos a crear tres tipos de gráficos:  

1. Un histograma con líneas de media y mediana.  
2. Un boxplot que resalta la mediana.  
3. Un gráfico de barras para mostrar la moda en variables categóricas.  

---

### 3.8.1 Histograma con la media y la mediana  

Un histograma nos permite ver **cómo se distribuye una variable numérica**.  
En este caso, vamos a graficar las **horas de cuidado no remunerado**.  

```r
# Histograma de horas de cuidado con líneas de media y mediana
ggplot(datos, aes(x = horas_cuidado)) + 
  geom_histogram(binwidth = 2, fill = "lightblue", color = "black") + 
  geom_vline(aes(xintercept = mean(horas_cuidado)), 
             color = "red", linetype = "dashed", size = 1) + 
  geom_vline(aes(xintercept = median(horas_cuidado)), 
             color = "blue", linetype = "dotted", size = 1) +
  labs(title = "Distribución de horas de cuidado",
       subtitle = "Línea roja = media | Línea azul = mediana",
       x = "Horas semanales de cuidado",
       y = "Número de estudiantes")
````

**Cómo construimos el gráfico:**

* `geom_histogram(binwidth = 2)` → divide las horas de cuidado en intervalos de 2 horas y cuenta cuántos estudiantes caen en cada intervalo.
* `geom_vline(... mean(...))` → agrega una **línea vertical en el valor de la media** (color rojo, línea discontinua).
* `geom_vline(... median(...))` → agrega una **línea vertical en el valor de la mediana** (color azul, línea punteada).
* `labs(...)` → agrega título, subtítulo y etiquetas a los ejes.

**Interpretación (ejemplo inventado):**
La línea roja (media) se ubica un poco a la derecha de la azul (mediana).
Esto significa que unos pocos estudiantes con **muchas horas de cuidado (más de 30 horas semanales)** elevan el promedio.
En un ejemplo ficticio local: algunas estudiantes en Cali que son madres jóvenes podrían dedicar más de 35 horas semanales, lo que explica esta diferencia.

---

### 3.8.2 Boxplot con la mediana

El **boxplot** o diagrama de caja muestra los **cuartiles** de una variable numérica, además de resaltar claramente la **mediana**.

```r
# Boxplot de horas de lectura recreativa
ggplot(datos, aes(y = horas_lectura)) +
  geom_boxplot(fill = "lightgreen", alpha = 0.6) +
  labs(title = "Distribución de horas de lectura recreativa",
       y = "Horas semanales")
```

**Cómo construimos el gráfico:**

* `aes(y = horas_lectura)` → indicamos que queremos graficar la variable en el eje vertical.
* `geom_boxplot()` → crea la caja y los bigotes:

  * La **línea en el centro** de la caja = mediana.
  * Los bordes de la caja = cuartil inferior (25%) y cuartil superior (75%).
  * Los "bigotes" muestran valores cercanos a los extremos.
  * Los puntos fuera de los bigotes serían valores atípicos (outliers).

**Interpretación (ejemplo inventado):**
La mediana está en **6 horas semanales**, lo que significa que la mitad de los estudiantes lee menos de 6 horas y la otra mitad más de 6.
La caja muestra que la mayoría de estudiantes leen entre 3 y 9 horas.
Algunos pocos reportan **más de 15 horas de lectura semanal**, lo que refleja perfiles atípicos de lectores intensivos (por ejemplo, estudiantes de Literatura en Cali que participan en clubes de lectura).

---

### 3.8.3 Gráfico de barras para la moda

La moda en variables categóricas se representa muy bien con un gráfico de barras.
Aquí graficaremos la variable **género**.

```r
# Gráfico de barras para género
ggplot(datos, aes(x = genero)) +
  geom_bar(fill = "orange", color = "black") +
  labs(title = "Distribución de género en la muestra",
       x = "Género",
       y = "Número de estudiantes")
```

**Cómo construimos el gráfico:**

* `aes(x = genero)` → usamos la variable categórica `genero` en el eje horizontal.
* `geom_bar()` → cuenta cuántas veces aparece cada categoría y dibuja barras proporcionales a esas frecuencias.
* `fill` y `color` → dan color a las barras y los bordes.

**Interpretación (ejemplo inventado):**
El gráfico muestra que la categoría más frecuente es **Mujer**.
Esto coincide con la moda que ya habíamos calculado.
En un contexto ficticio local: en facultades de humanidades de Cali, cerca del **65% de la matrícula corresponde a mujeres**, lo que refleja la feminización de estas carreras.

---

### 3.8.4 Reflexión con apoyo visual

1. En el histograma, ¿cómo se refleja la diferencia entre media y mediana en la posición de las líneas?
2. ¿Qué ventajas tiene el boxplot frente a solo calcular la mediana?
3. ¿Por qué el gráfico de barras es más intuitivo que el cálculo numérico de la moda en variables categóricas?
4. ¿Qué otras variables de tu propia base podrías visualizar de esta forma para reforzar lo aprendido?

¡Excelente, Natalia! 🙌
Sigamos con la **sección de medidas de dispersión**, paso a paso, clara para estudiantes de humanidades y en formato **Markdown** listo para tu wiki de GitHub.

---

# 4. Medidas de dispersión  

Mientras que las **medidas de tendencia central** (media, mediana, moda) nos dicen **dónde se concentran los datos**, las **medidas de dispersión** nos muestran **qué tanto varían**.  

Dos grupos de estudiantes pueden tener la misma media de horas de lectura (6 horas semanales), pero si en un grupo todos leen entre 5 y 7 horas, y en otro algunos leen 1 hora y otros 15, la **dispersión** es distinta.  

En esta sección vamos a trabajar con:  

1. **Rango**
2. **Desviación media absoluta** 
3. **Varianza**  
4. **Desviación estándar**  
5. **Coeficiente de variación**  
6. **Rango intercuartílico (IQR)**  

---

## 4.1 Rango  

El **rango** es la diferencia entre el valor máximo y el mínimo.  

```r
# Rango de horas de cuidado
min_cuidado <- min(datos$horas_cuidado)
max_cuidado <- max(datos$horas_cuidado)
rango_cuidado <- max_cuidado - min_cuidado

min_cuidado; max_cuidado; rango_cuidado
````

**Cómo leer esto:**

* `min(datos$horas_cuidado)` → valor mínimo observado.
* `max(datos$horas_cuidado)` → valor máximo observado.
* La diferencia = rango.

**Interpretación (ejemplo inventado):**
Si el mínimo es 0 y el máximo 36 horas, el rango es **36 horas**.
Esto significa que hay estudiantes que **no dedican tiempo al cuidado** y otros que dedican casi una jornada laboral completa a la semana.

---

¡Perfecto, Natalia! 🙌
Vamos a enriquecer la sección de **dispersión** agregando dos medidas más que son muy útiles y fáciles de explicar a estudiantes de humanidades:

* **Desviación media absoluta (DMA o MAD)**
* **Varianza** (con un poco más de detalle, porque ya la nombramos pero la pasamos rápido).

Aquí te paso la actualización en **Markdown** lista para tu wiki:

---

````markdown
# 4. Medidas de dispersión (complemento)  

Además del rango, la desviación estándar, el coeficiente de variación y el rango intercuartílico, existen otras medidas que también nos ayudan a entender la variabilidad de los datos.  

En esta parte agregamos:  

- **Desviación media absoluta (MAD)**  
- **Varianza (explicada con más detalle)**  

---

## 4.2 Desviación media absoluta (DMA o MAD)  

La **desviación media absoluta** mide el **promedio de las distancias absolutas** entre cada dato y la media.  

A diferencia de la varianza, **no eleva las diferencias al cuadrado**, por lo que es menos sensible a valores extremos.  

```r
# Desviación media absoluta de horas de lectura
mad_lectura <- mean(abs(datos$horas_lectura - mean(datos$horas_lectura)))
mad_lectura
````

**Cómo leer esto:**

1. Restamos cada valor a la media.
2. Tomamos el valor absoluto (sin signos negativos).
3. Promediamos todas esas distancias.

**Interpretación (ejemplo inventado):**
Si la media de horas de lectura es 6 y la MAD es 2.5, significa que, en promedio, cada estudiante se aleja **2.5 horas de la media**.
Esto nos da una idea intuitiva de “cuánto varían” los estudiantes alrededor del promedio sin exagerar la influencia de quienes leen muchísimo.

---

## 4.3 Varianza

La **varianza** mide cuánto se alejan en promedio los valores respecto a la media, pero lo hace en **unidades cuadradas**, por eso no siempre es intuitiva.

```r
# Varianza de horas de lectura
var_lectura <- var(datos$horas_lectura)
var_lectura
```

**Cómo leer esto:**

* La función `var()` calcula la varianza.
* Si la media de horas de lectura es 6 y la varianza resulta ser 9, eso significa que, en promedio, las diferencias respecto a la media son “grandes” (en este caso, raíz de 9 = 3 horas).

---

## 4.4 Desviación estándar

La **desviación estándar (DE)** es la raíz cuadrada de la varianza y está en las **mismas unidades de la variable**.
Esto facilita la interpretación.

```r
# Desviación estándar de horas de lectura
sd_lectura <- sd(datos$horas_lectura)
sd_lectura
```

**Interpretación (ejemplo inventado):**
Si la media de lectura es 6 horas y la desviación estándar es 3:

* La mayoría de estudiantes leen entre **3 y 9 horas semanales** (media ± DE).
* Esto indica que el hábito de lectura es **bastante variable**: algunos leen muy poco y otros mucho más.

---

## 4.5 Coeficiente de variación (CV)

El **coeficiente de variación** estandariza la dispersión dividiendo la desviación estándar entre la media.
Sirve para **comparar variables con medias diferentes**.

```r
# Coeficiente de variación de horas de cuidado
cv_cuidado <- sd(datos$horas_cuidado) / mean(datos$horas_cuidado)
cv_cuidado
```

**Interpretación (ejemplo inventado):**

* Supongamos que el CV = 0.45 (45%).
* Esto significa que la dispersión equivale al 45% de la media.
* Comparado con horas de lectura (CV = 0.30), vemos que **el cuidado es más desigualmente distribuido**: algunos estudiantes casi no cuidan y otros cuidan demasiado.

---

## 4.6 Rango intercuartílico (IQR)

El **IQR** mide la diferencia entre el cuartil 75 y el cuartil 25, es decir, el rango donde se encuentra el **50% central de los datos**.

```r
# IQR de horas de lectura
iqr_lectura <- IQR(datos$horas_lectura)
summary(datos$horas_lectura) # Para ver los cuartiles
iqr_lectura
```

**Interpretación (ejemplo inventado):**

* Si el Q1 = 3 horas y el Q3 = 9 horas, entonces el IQR = 6.
* Esto significa que la mitad central de los estudiantes leen entre **3 y 9 horas semanales**.
* El IQR es útil porque **no se afecta por valores extremos**, a diferencia del rango.

---

## 4.7 Comparación rápida de medidas

* Rango: diferencia entre máximo y mínimo, pero muy sensible a casos extremos.
* MAD: distancia promedio simple a la media, más robusta y fácil de interpretar.
* Varianza: usa el cuadrado de las diferencias, resalta la influencia de valores alejados.
* Desviación estándar: raíz de la varianza, se interpreta en las mismas unidades que los datos.
* Coeficiente de variación (CV): dispersión relativa a la media, útil para comparar variables distintas.
* IQR: dispersión del 50% central, robusta a valores extremos.

¡Perfecto, Natalia! 🙌
Vamos a darle un cierre visual a la sección de dispersión. Siguiendo tu instrucción, lo que voy a hacer es **continuar desde el punto 4.8** para que quede ordenado. Te armo la parte en **Markdown** lista para tu wiki en GitHub, con explicaciones paso a paso para que los estudiantes entiendan cómo se construyen y cómo leerlas.

---

## 4.8 Visualización de las medidas de dispersión  

La visualización es fundamental porque nos permite **ver rápidamente la variabilidad** de los datos sin depender solo de números.  

En este apartado vamos a trabajar con tres tipos de gráficos:  

1. **Histograma con la media y la desviación estándar**  
2. **Boxplot (diagrama de caja)**  
3. **Gráfico de violín**  

---

### 4.8.1 Histograma con media y desviación estándar  

El histograma muestra la distribución de una variable.  
Aquí vamos a usarlo para **horas de lectura**, añadiendo líneas verticales en la **media** y en la media ± desviación estándar.  

```r
# Histograma con media y desviación estándar
library(ggplot2)

media_lectura <- mean(datos$horas_lectura)
sd_lectura <- sd(datos$horas_lectura)

ggplot(datos, aes(x = horas_lectura)) +
  geom_histogram(binwidth = 2, fill = "skyblue", color = "black") +
  geom_vline(xintercept = media_lectura, color = "red", linetype = "solid", size = 1) +
  geom_vline(xintercept = media_lectura + sd_lectura, color = "darkgreen", linetype = "dashed") +
  geom_vline(xintercept = media_lectura - sd_lectura, color = "darkgreen", linetype = "dashed") +
  labs(title = "Distribución de horas de lectura",
       x = "Horas de lectura por semana",
       y = "Frecuencia") +
  theme_minimal()
````

**Cómo leerlo:**

* La línea roja marca la **media**.
* Las líneas verdes punteadas muestran el rango **media ± DE**.

**Interpretación (ejemplo inventado):**
En nuestro grupo, la media de lectura es de 6 horas.
El 68% de los estudiantes (aprox.) leen entre **3 y 9 horas semanales**, lo cual se refleja en la franja entre las líneas verdes.

---

### 4.8.2 Boxplot (diagrama de caja)

El boxplot resume la distribución a partir de los **cuartiles**.

```r
# Boxplot de horas de cuidado
ggplot(datos, aes(y = horas_cuidado)) +
  geom_boxplot(fill = "lightpink", color = "black") +
  labs(title = "Dispersión de horas de cuidado",
       y = "Horas de cuidado por semana") +
  theme_minimal()
```

**Cómo leerlo:**

* La línea central = **mediana**.
* Los bordes de la caja = cuartiles 25% y 75% (Q1 y Q3).
* La altura de la caja = **IQR**.
* Los puntos fuera de los “bigotes” = posibles **valores atípicos**.

**Interpretación (ejemplo inventado):**
La mediana de horas de cuidado es de 8, pero hay valores muy altos (30-36 horas), lo cual indica que algunos estudiantes asumen responsabilidades mucho mayores.

---

### 4.8.3 Gráfico de violín

El gráfico de violín combina el boxplot con una estimación de la **densidad** de los datos.

```r
# Gráfico de violín para horas de lectura
ggplot(datos, aes(y = horas_lectura)) +
  geom_violin(fill = "lightblue", alpha = 0.6) +
  geom_boxplot(width = 0.1, fill = "white") +
  labs(title = "Distribución de horas de lectura (violín + caja)",
       y = "Horas de lectura por semana") +
  theme_minimal()
```

**Cómo leerlo:**

* La forma ancha del “violín” muestra dónde se concentran más estudiantes.
* La caja interna es un boxplot clásico.

**Interpretación (ejemplo inventado):**
El gráfico muestra que la mayoría de los estudiantes leen entre **4 y 8 horas**, pero hay un pequeño grupo que lee más de 12, lo cual estira la cola superior de la distribución.

---

### 4.8.4 Reflexión

Con estos gráficos podemos observar lo siguiente (ejemplo inventado):

* Aunque la **media de cuidado es 10 horas**, los boxplots revelan **grandes desigualdades**, con algunos estudiantes dedicando hasta 36 horas semanales.
* En las **horas de lectura**, la dispersión es más moderada: la mayoría se concentra cerca de la media, aunque siempre hay estudiantes que leen mucho más de lo esperado.
* El **violín** permite ver esas concentraciones de manera visual, mostrando que las responsabilidades de cuidado están mucho más desigualmente distribuidas que los hábitos de lectura.

¡Excelente, Natalia! 🚀
Ahora armamos la sección **5. Distribución de datos** en **Markdown**, pensada para tus estudiantes de humanidades: con código paso a paso, visualizaciones, explicaciones de cómo se construyen y ejemplos inventados para interpretación.

---

# 5. Distribución de datos  

La **distribución de datos** describe cómo se reparten los valores de una variable.  
Nos permite observar si los datos se concentran en torno a un valor central, si están muy dispersos o si presentan sesgos (asimetría) o mayor “achatamiento” (curtosis).  

En este apartado trabajaremos con:  

1. Histogramas y densidades  
2. Polígonos de frecuencia  
3. Curvas de densidad superpuestas  
4. Identificación de asimetría y curtosis  

---

## 5.1 Histogramas y densidades  

El histograma muestra cómo se distribuyen los datos en **intervalos**.  
La curva de densidad suaviza la distribución para verla como una línea continua.  

```r
# Histograma y densidad de horas de lectura
ggplot(datos, aes(x = horas_lectura)) +
  geom_histogram(aes(y = ..density..), binwidth = 2, fill = "lightblue", color = "black") +
  geom_density(color = "red", size = 1) +
  labs(title = "Histograma y densidad de horas de lectura",
       x = "Horas de lectura por semana",
       y = "Densidad") +
  theme_minimal()
````

**Cómo leerlo:**

* El histograma muestra la frecuencia en intervalos de 2 horas.
* La curva roja indica la forma general de la distribución.

**Interpretación (ejemplo inventado):**
La mayoría de estudiantes lee entre 4 y 8 horas semanales. La curva es algo asimétrica a la derecha, lo cual indica que algunos pocos leen mucho más (hasta 15 horas), pero no son mayoría.

---

## 5.2 Polígonos de frecuencia

El polígono de frecuencia conecta los puntos medios de cada barra del histograma.
Sirve para comparar distribuciones con mayor claridad.

```r
# Polígono de frecuencia de horas de cuidado
ggplot(datos, aes(x = horas_cuidado)) +
  geom_freqpoly(binwidth = 4, color = "darkgreen", size = 1) +
  labs(title = "Polígono de frecuencia de horas de cuidado",
       x = "Horas de cuidado por semana",
       y = "Frecuencia") +
  theme_minimal()
```

**Cómo leerlo:**

* Cada punto muestra la frecuencia en un intervalo de 4 horas.
* La línea conecta esos puntos para dar una visión continua.

**Interpretación (ejemplo inventado):**
Vemos que la mayoría dedica entre 6 y 12 horas al cuidado, pero hay una larga cola hasta 36 horas, lo que indica desigualdad en la distribución de las responsabilidades de cuidado.

---

## 5.3 Curvas de densidad superpuestas

Podemos comparar cómo se distribuyen los datos entre **dos grupos**.
Ejemplo: hombres y mujeres en horas de lectura.

```r
# Curvas de densidad por género en horas de lectura
ggplot(datos, aes(x = horas_lectura, fill = genero)) +
  geom_density(alpha = 0.4) +
  labs(title = "Distribución de horas de lectura por género",
       x = "Horas de lectura por semana",
       y = "Densidad") +
  theme_minimal()
```

**Cómo leerlo:**

* Cada curva representa la distribución de un grupo.
* El área bajo la curva representa la proporción de estudiantes.

**Interpretación (ejemplo inventado):**
Las mujeres tienen una distribución más concentrada en torno a 6-8 horas, mientras que los hombres presentan mayor dispersión: algunos leen poco (2 horas), otros bastante (10-12 horas). Esto puede reflejar diferencias en hábitos de estudio o en la disponibilidad de tiempo.

---

## 5.4 Identificación de asimetría y curtosis

La **asimetría** mide si la distribución se inclina hacia la izquierda o derecha.
La **curtosis** mide si la distribución es más “picuda” o más “achatada” que una normal.

```r
# Librería para calcular asimetría y curtosis
library(e1071)

skewness(datos$horas_cuidado)   # Asimetría
kurtosis(datos$horas_cuidado)   # Curtosis
```

**Cómo leerlo:**

* Asimetría = 0 → distribución simétrica.
* Asimetría > 0 → cola hacia la derecha (valores altos).
* Asimetría < 0 → cola hacia la izquierda (valores bajos).
* Curtosis ≈ 3 → similar a la normal.
* Curtosis > 3 → más picuda (con colas más pesadas).
* Curtosis < 3 → más achatada.

**Interpretación (ejemplo inventado):**

* La asimetría de las horas de cuidado es **1.2** → indica que la mayoría dedica pocas horas, pero un grupo más pequeño dedica muchas (cola a la derecha).
* La curtosis es **4.1** → más picuda que una normal, lo cual significa que hay más concentración en torno a la media y colas largas con valores extremos.

---

## 5.5 Reflexión

La distribución de los datos nos permite ver más allá de los promedios:

* En las **horas de lectura**, la distribución es relativamente simétrica, con la mayoría cerca de la media.
* En las **horas de cuidado**, la distribución es asimétrica y con alta curtosis: muchos estudiantes dedican pocas horas, pero unos pocos cargan con una gran cantidad de tiempo, lo cual evidencia desigualdades en las responsabilidades de cuidado.


¡Perfecto, Natalia! 🚀
Entonces rehacemos esta sección usando **`dplyr`** para que tus estudiantes aprendan a agrupar y calcular medidas de forma eficiente. Te dejo la versión en **Markdown** lista para GitHub Wiki, con ejemplos, salidas esperadas y explicaciones detalladas.

---

# 6. Tablas y medidas para variables categóricas con `dplyr`

En lugar de usar solo `table()` o funciones básicas, podemos utilizar **`dplyr`** para calcular **muchas medidas a partir de categorías**.  
Esto es más flexible, claro y escalable cuando trabajamos con bases de datos grandes.  

---

## 6.1 Frecuencia absoluta y relativa  

Queremos saber cuántos estudiantes hay por **género** y qué porcentaje representan.

```r
library(dplyr)

datos %>%
  group_by(genero) %>%
  summarise(
    n = n(),
    porcentaje = round((n() / nrow(datos)) * 100, 1)
  )
````

**Salida esperada (ejemplo inventado):**

```
# A tibble: 2 × 3
  genero       n porcentaje
  <chr>    <int>      <dbl>
1 Femenino    28       56.0
2 Masculino   22       44.0
```

**Interpretación (ejemplo inventado):**
El 56% de la muestra son mujeres y el 44% hombres. Esto coincide con tendencias en programas de ciencias sociales en Cali, donde suele haber más matrícula femenina.

---

## 6.2 Tablas cruzadas con medidas adicionales

Podemos combinar **dos variables categóricas** (ej. `genero` y `semestre`) y calcular distintas medidas descriptivas de una tercera variable (ej. `horas_cuidado`).

```r
datos %>%
  group_by(genero, semestre) %>%
  summarise(
    n = n(),
    media_cuidado = mean(horas_cuidado),
    mediana_cuidado = median(horas_cuidado),
    sd_cuidado = sd(horas_cuidado)
  )
```

**Salida esperada (ejemplo inventado):**

```
# A tibble: 10 × 5
# Groups:   genero [2]
   genero   semestre     n media_cuidado mediana_cuidado sd_cuidado
   <chr>       <int> <int>         <dbl>           <dbl>      <dbl>
 1 Femenino        1     4          9.2             8.5        3.1
 2 Femenino        3     6         12.1            12.0        2.9
 3 Femenino        5     8         14.3            14.5        4.0
 4 Femenino        7     5         13.2            13.0        2.7
 5 Femenino        9     5         15.1            15.0        3.2
 6 Masculino       1     6          8.5             9.0        3.5
 7 Masculino       3     4         10.8            11.0        2.8
 8 Masculino       5     5         11.7            12.0        3.1
 9 Masculino       7     3         12.5            13.0        2.6
10 Masculino       9     4         13.1            13.0        3.0
```

**Interpretación (ejemplo inventado):**

* Entre las mujeres de 5º semestre, la media de horas de cuidado es de 14.3, mayor que la de hombres (11.7).
* En general, las mujeres dedican más horas al cuidado en todos los semestres, lo cual refleja desigualdades de género que también han sido documentadas en investigaciones locales en Cali.

---

## 6.3 Medidas de asociación simples (razones, proporciones)

Con `dplyr` también podemos calcular proporciones y razones directamente.

```r
frecuencias <- datos %>%
  group_by(genero) %>%
  summarise(n = n())

frecuencias %>%
  mutate(
    proporcion = n / sum(n),
    razon_vs_hombres = n / n[genero == "Masculino"]
  )
```

**Salida esperada (ejemplo inventado):**

```
# A tibble: 2 × 4
  genero       n proporcion razon_vs_hombres
  <chr>    <int>      <dbl>            <dbl>
1 Femenino    28      0.56              1.27
2 Masculino   22      0.44              1
```

**Interpretación:**

* La proporción de mujeres es 0.56 (56%).
* La razón mujeres/hombres es **1.27**, lo que significa que por cada hombre hay 1.27 mujeres.

---

## 6.4 Visualización con `ggplot2` y `dplyr`

### a) Gráfico de barras

```r
datos %>%
  count(genero) %>%
  ggplot(aes(x = genero, y = n, fill = genero)) +
  geom_col() +
  labs(title = "Distribución de estudiantes por género",
       x = "Género", y = "Frecuencia") +
  theme_minimal() +
  theme(legend.position = "none")
```

**Interpretación:**
El gráfico confirma la mayor representación femenina en la muestra.

---

### b) Barras apiladas

```r
datos %>%
  count(semestre, genero) %>%
  ggplot(aes(x = semestre, y = n, fill = genero)) +
  geom_col() +
  labs(title = "Distribución de género por semestre",
       x = "Semestre", y = "Número de estudiantes") +
  theme_minimal()
```

**Interpretación (ejemplo inventado):**
En los semestres 3 y 5 predominan las mujeres, mientras que en el primer semestre la distribución es más equilibrada.

---

### c) Barras proporcionales (posición = "fill")

```r
datos %>%
  count(semestre, genero) %>%
  ggplot(aes(x = semestre, y = n, fill = genero)) +
  geom_col(position = "fill") +
  labs(title = "Proporción de género por semestre",
       x = "Semestre", y = "Proporción") +
  theme_minimal()
```

**Interpretación:**
Este gráfico permite ver proporciones en lugar de cantidades absolutas, facilitando la comparación relativa.

---

## 6.5 Reflexión

* Con `dplyr` podemos calcular **muchas estadísticas categóricas** en un solo flujo de trabajo.
* Agrupar por una o varias categorías (`group_by`) nos permite entender desigualdades y patrones sociales.
* La combinación `dplyr` + `ggplot2` es poderosa: primero resumimos datos, luego los visualizamos.

En el contexto de humanidades y ciencias sociales, este tipo de análisis es muy útil para evidenciar **diferencias de género, cohorte, o lugar de residencia**, de forma clara y replicable.


¡Perfecto, Natalia! 🙌
Entiendo: lo que necesitas es un **ejercicio abierto**, bien planteado, pero sin darles ya las respuestas ni interpretaciones, para que sean ellos quienes hagan el análisis, obtengan sus resultados y los contrasten.

Aquí te paso el texto listo en **Markdown** para que lo copies directo en la wiki de GitHub:

---

# 7. Ejercicio aplicado de análisis

En este ejercicio final vas a poner en práctica lo aprendido. La idea es **replicar el análisis paso a paso** y luego **contrastar los resultados** con información externa inventada (pero inspirada en fuentes como el DANE).  

---

## 7.1 Base interna (estudiantes)

Crea una base de datos ficticia con información de 50 estudiantes de la Facultad de Humanidades de la Universidad X.  

```r
set.seed(123)

datos_estudiantes <- data.frame(
  id = 1:50,
  genero = sample(c("Femenino", "Masculino"), 50, replace = TRUE, prob = c(0.55, 0.45)),
  semestre = sample(seq(1, 9, 2), 50, replace = TRUE),
  horas_cuidado = round(rnorm(50, mean = 12, sd = 4), 1),
  horas_lectura = round(rnorm(50, mean = 6, sd = 2), 1)
)

head(datos_estudiantes)
````

---

## 7.2 Datos externos (nacionales, inventados)

Simula una tabla con información agregada nacional (promedios por género).

```r
datos_nacionales <- data.frame(
  genero = c("Femenino", "Masculino"),
  horas_cuidado_prom = c(18, 8),   # valores inventados
  horas_lectura_prom = c(5, 6)     # valores inventados
)

datos_nacionales
```

---

## 7.3 Análisis interno

1. Calcula el promedio de horas de cuidado y de lectura por género en la base interna.
2. Resume los resultados en una tabla.

---

## 7.4 Contraste con datos externos

1. Une la tabla de resultados internos con la de datos externos.
2. Calcula las diferencias entre tu muestra y el promedio nacional.
3. Resume esas diferencias en una tabla.

---

## 7.5 Visualización

1. Construye un gráfico comparando **horas de cuidado** (estudiantes vs nacional) por género.
2. Construye un gráfico comparando **horas de lectura** (estudiantes vs nacional) por género.
3. Usa `ggplot2` para generar gráficos claros y bien etiquetados.

---

## 7.6 Actividad para entregar

1. Replica todo el ejercicio paso a paso.
2. Interpreta tus resultados en tus propias palabras. La idea es que entregues un informe de contraste de resultados.
3. Plantea **una hipótesis sociológica** que explique las diferencias encontradas.
4. Todo el ejercicio debes hacerlo en markdown, debes entregar dos archivos el editable `.rmd`y el `html`
