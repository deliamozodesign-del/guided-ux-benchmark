# Diapositivas del informe

El informe es una secuencia de diapositivas 16:9 (1920 × 1080). El mismo guion sirve para los tres formatos: HTML, PowerPoint y Figma. La plantilla HTML es `assets/plantilla-informe.html`.

## Formato de entrega

Pregunta el formato en el Briefing o anúncialo en el Plan. **HTML por defecto.**

| Formato | Cuándo | Cómo |
|---|---|---|
| HTML | Por defecto | Copia la plantilla, rellena los marcadores y guarda un único archivo. Se imprime a PDF con una diapositiva por página. |
| PowerPoint | Si lo piden y puedes crear archivos .pptx | Una diapositiva por cada una del guion, a 13,33 × 7,5 pulgadas (16:9). Gráficos como formas nativas, no como imágenes, para que se puedan editar. Mismos colores y tipografía. |
| Figma | Si lo piden y tienes conexión con Figma | Pon las diapositivas donde indique la persona (archivo o página). Si no indica ninguno, crea un archivo nuevo. Un marco de 1920 × 1080 por diapositiva, con el nombre «NN Título» (por ejemplo, «07 Mapa de notas»), en orden de izquierda a derecha. Usa auto layout y texto editable. |

Si el formato pedido no es posible con tus capacidades, dilo en una frase, entrega HTML y explica cómo llevarlo a PowerPoint o Figma (importar el PDF o las capturas de cada diapositiva). Si no puedes crear archivos, entrega el informe en Markdown con una sección por diapositiva, en el mismo orden.

## Sistema visual

- **Color:** blanco y negro, grises cálidos y **un único acento azul** (`#2f5bea`) solo para lo que hay que mirar primero: la nota en los gráficos, la caja «Lo que más destaca» y el cuadrante de prioridad alta.
- **Competidores:** cada uno tiene un avatar circular de color suave con su inicial en letra fina (como los avatares de Gmail). Se usa el mismo avatar en todo el informe. Colores en orden fijo: verde agua, rosa, arena, lila. El color nunca es la única pista: siempre va la inicial o el nombre.
- **Tipografía:** una sola sans serif. Títulos de diapositiva en negrita; portada y separadores en letra grande y fina. Nunca serifas.
- **Diseño:** la línea de sección arriba a la izquierda («—— 01 · RESULTADOS»). Las tarjetas ocupan el alto de la diapositiva y el contenido empieza arriba. Columnas únicas cuando hay espacio vertical.
- **Números:** siempre visibles junto al gráfico. Un gráfico debe entenderse de un vistazo; si hace falta explicarlo, cambia el rótulo, no añadas texto.
- **Emojis:** solo ✅ en «Aciertos» y ❌ en «Fallos».

## Guion

Cada diapositiva tiene una línea de sección, un título y un pie con «Producto · Benchmark de UX · NN/total».

| # | Diapositiva | Contenido |
|---|---|---|
| 1 | Portada (oscura) | Título del reto en dos líneas (la segunda en gris), reto, tipo de revisión (modo, enfoque, alcance, plataforma, fecha) y aviso de que es una revisión experta hecha por un agente. |
| 2 | La revisión en cifras | Cuatro tarjetas: competidores (lista con avatares), tareas (lista numerada), criterios usados (lista en una columna) y evidencias (número grande y retícula: un cuadrado por evidencia, en azul las observadas). |
| 3 | Tres conclusiones | Tres tarjetas con número, conclusión, una frase de apoyo y su dato visual (ver «Dato visual»). La primera, en oscuro. |
| 4 | Qué hacer primero | Las recomendaciones de prioridad alta (máximo 3): código, tipo, recomendación, impacto y esfuerzo, motivo. Pie: la prioridad es una propuesta. |
| 5 | ¿Cuánto se ha visto de verdad? | Una tarjeta por competidor: medidor semicircular con el % de evidencias observadas, la cuenta debajo («14 de 20 evidencias») y una fila de puntos por etiqueta de evidencia. Nivel de solidez: alta (60 % o más), media (35–60 %), baja (menos de 35 %). |
| 6 | Separador 01 Resultados | |
| 7 | Mapa de notas | Tabla criterio × competidor, agrupada por tarea. Cada celda: la nota y 5 puntos (rellenos en azul según la nota); `s/e` con rayado. Leyenda solo con los puntos y su significado. Al lado, «Lo que más destaca». Cada celda enlaza a su porqué del anexo. |
| 8 | Criterio a criterio | Un panel por tarea (máximo 2 por diapositiva). En cada fila de criterio, los avatares en su nota sobre una escala de 1 a 5 y una línea de la peor a la mejor. Si la distancia es de 3 puntos o más, la línea y el criterio van en azul. `s/e` a la derecha con la inicial. |
| 9 | Comparativa de funciones | Opcional. Funciones en filas y competidores en columnas alternas con fondo: ● lo ofrece, ○ no lo ofrece, `s/e`. Al lado, «Nadie lo ofrece». |
| 10 | Separador 02 Flujos | |
| 11 | Flujo comparado | Una diapositiva por momento clave de una tarea. Una columna por competidor: captura con números fuera de la pantalla unidos por una línea a su punto (relleno negro = funciona, contorno = falla) y, debajo, la lista agrupada en «Funciona» y «Falla» con su fuente. |
| 12 | Separador 03 Hallazgos | |
| 13 | Ficha de competidor | Una por competidor. Izquierda: avatar y nombre (tamaño medio, sin negrita fuerte), una frase de posicionamiento con dos o tres palabras clave en negrita, gráfico de notas por tarea (ver «Según el número de criterios») y una cita de usuario si la hay. Derecha: «✅ Aciertos» y «❌ Fallos» como listas numeradas simples, con su fuente; reparten el alto según cuántos puntos tiene cada una. |
| 14 | Tendencias y soluciones singulares | Tarjetas con etiqueta (tendencia buena, tendencia mala, solución singular), la proporción en grande («2/3»), «competidores lo hacen», los avatares de todos (en color quien lo hace, apagados y tachados quien no), el título y la evidencia. |
| 15 | Oportunidades | Fondo gris, tarjetas blancas con icono, título, explicación, dato visual y la recomendación relacionada o «Nueva». |
| 16 | Separador 04 Recomendaciones | |
| 17 | Impacto y esfuerzo | Matriz 3 × 3 con los códigos de recomendación; el cuadrante de prioridad alta en azul claro. Al lado, la lista de recomendaciones. |
| 18 | Todas las recomendaciones | Tabla: código, prioridad, tipo, recomendación, impacto, esfuerzo, motivo con fuentes. Pie: el esfuerzo es una estimación desde fuera. |
| 19 | Separador 05 Anexo | |
| 20 | Porqués | Una por competidor y tarea: criterio, nota (número, puntos y significado), por qué, etiqueta de evidencia y fuentes. |
| 21 | Fuentes | Tabla numerada: fuente con enlace, tipo, fecha de consulta y etiqueta. |
| 22 | Límites de esta revisión | Tarjetas: tipo de revisión, accesibilidad, lo que no se ha visto, capturas (incrustadas o enlazadas), Mobbin, contenido sospechoso ignorado. Pie con el método (NN/g). |

Si hay más de 2 tareas, divide el mapa de notas y «Criterio a criterio» en varias diapositivas de 2 tareas.

## Según el número de criterios

El enfoque decide cuántos criterios hay. Cada gráfico se adapta:

| Elemento | 1 criterio | 2 a 4 criterios | 5 o más |
|---|---|---|---|
| Notas de la ficha | La nota en grande con su barra de 5 segmentos, una por tarea | Filas horizontales: criterio, segmentos y nota | Barras verticales, una por criterio |
| Criterio a criterio | Se quita | Se mantiene, con menos filas | Se mantiene |
| Mapa de notas y anexo | Solo las filas de los criterios evaluados |||
| Tarjeta de criterios (diapositiva 2) | Solo los criterios usados, con su número real |||

## Dato visual

Cada conclusión y oportunidad lleva un dato que se entienda sin leer:

- **Una nota que compara competidores:** filas de avatar, nombre, barra de 5 segmentos y nota, ordenadas de peor a mejor. Rótulo: «Criterio · tarea N · nota de 1 a 5».
- **Cuántos lo hacen:** los avatares de todos los competidores, en color quien lo hace y apagados quien no. Rótulo: «2 de 3 competidores lo hacen» o «Ningún competidor lo ofrece».
- Nunca puntos anónimos ni escalas sin rótulo en los extremos.

## Accesibilidad del informe

- Contraste mínimo 4,5:1 en texto (el azul del acento con blanco da 5,5:1).
- Cada gráfico tiene `role="img"` y un `aria-label` con los datos en texto.
- El color nunca es la única pista: nota en número, inicial en el avatar, tachado en quien no lo hace.
- Las tablas llevan `caption`, `scope` en las cabeceras y enlaces desde cada nota a su porqué.
- Cada captura incrustada lleva texto alternativo con lo que muestra y por qué importa.

## Textos fijos en inglés

| Español | English |
|---|---|
| La revisión en cifras | The review in numbers |
| Tres conclusiones | Three takeaways |
| Qué hacer primero · prioridad alta | What to do first · high priority |
| ¿Cuánto se ha visto de verdad? | How much was actually seen? |
| Mapa de notas | Score map |
| Criterio a criterio · dónde está la distancia | Criterion by criterion · where the gap is |
| Comparativa de funciones | Feature comparison |
| Flujos comparados | Compared flows |
| Funciona / Falla | Works / Fails |
| Ficha / Aciertos / Fallos | Profile / Strengths / Weaknesses |
| Tendencia buena / mala · Solución singular | Good trend / Bad trend · Unique solution |
| competidores lo hacen / Ningún competidor lo ofrece | competitors do it / No competitor offers it |
| Oportunidades para … | Opportunities for … |
| Impacto y esfuerzo | Impact and effort |
| Lo que más destaca | What stands out most |
| Porqués / Fuentes / Límites de esta revisión | Rationale / Sources / Limits of this review |
| Solidez alta / media / baja | High / Medium / Low confidence |
