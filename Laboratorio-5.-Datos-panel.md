# Taller: Modelos de Datos Panel en R
### Análisis de la dinámica económica en el tiempo — Base “Grunfeld”

## 1. Objetivo

Aplicar los modelos de datos panel —Pooled OLS, Efectos Fijos (FE) y Efectos Aleatorios (RE)—  
para analizar relaciones económicas en el tiempo y entre unidades (empresas).

El propósito es comprender cómo se estiman e interpretan los modelos panel, cuándo usar cada enfoque  
y cómo decidir entre efectos fijos o aleatorios a partir del test de Hausman.

---

## 2. Base de datos

Utilice el conjunto **`Grunfeld`**, disponible en el paquete **`plm`** de R.  
Esta base contiene información de **10 empresas manufactureras de Estados Unidos** durante el período **1935–1954**.

**Variables incluidas:**
- `firm`: identificador de la empresa  
- `year`: año de la observación  
- `inv`: inversión real  
- `value`: valor de mercado de la empresa  
- `capital`: stock de capital  

Cada observación representa una combinación única de empresa–año.

---

## 3. Pregunta de investigación: esta es la pregunta de investigación, a partir de esta elija las variables y haga los modelos

¿Aumenta la inversión de las empresas cuando crece su valor de mercado, controlando por su capital físico?

---

## 4. Actividades

1. Cargue los paquetes necesarios y explore la base.  
   - Verifique las variables y sus tipos.  
   - Obtenga un resumen descriptivo de las variables principales.

2. Declare la base como **panel de datos**, indicando las variables de identificación (`firm` y `year`).  
   - Compruebe cuántas unidades (N) y períodos (T) hay.  
   - Verifique si el panel es balanceado.

3. Estime los siguientes modelos:  
   a. Modelo Pooled OLS  
   b. Modelo de Efectos Fijos (FE)  
   c. Modelo de Efectos Aleatorios (RE)

4. Compare los resultados obtenidos e interprete los coeficientes.  
   - ¿Cómo cambian los efectos entre modelos?  
   - ¿Qué interpretación económica se puede dar a los signos?

5. Aplique la **prueba de Hausman** para decidir cuál modelo es más apropiado.  
   - Reporte el estadístico, el valor p y la conclusión.

6. Realice la **descomposición de variación** para identificar qué proporción de la variación proviene  
   de los cambios dentro de las empresas (*within*) y qué proporción de las diferencias entre empresas (*between*).  
   - Interprete los resultados.

7. Estime los **errores robustos** para el modelo de efectos fijos.  
   - Analice si los coeficientes se mantienen significativos.

---

## 5. Preguntas para responder

1. ¿Qué diferencias observa entre los coeficientes del modelo Pooled y el de Efectos Fijos?  
2. ¿Qué implican los signos y magnitudes de las variables en su modelo respecto a la variable dependiente elegida?  
3. Según la prueba de Hausman, ¿cuál modelo debe utilizar? Explique su decisión.  
4. ¿La variación principal ocurre dentro o entre las empresas? ¿Qué significa esto para su análisis?  
5. ¿Cambian sus conclusiones al usar errores robustos?  
6. ¿Qué interpretación económica general puede dar al modelo final?

---

## 6. Resultado esperado

Al finalizar el taller, los estudiantes deberán ser capaces de:

- Declarar una base como panel (`pdata.frame`).  
- Estimar e interpretar modelos Pooled, FE y RE.  
- Aplicar la prueba de Hausman para elegir entre FE y RE.  
- Analizar la variación *within* y *between*.  
- Evaluar la robustez de los resultados frente a la heterocedasticidad.  
- Formular e interpretar su propia pregunta de investigación con la base `Grunfeld`.

---

## 7. Entrega

Cada estudiante debe entregar un archivo en formato `.Rmd` y `html` que incluya:

- Su pregunta de investigación.  
- El modelo estimado y los resultados principales.  
- La interpretación y respuestas a las preguntas del punto 5.

