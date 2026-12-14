# Criterios, escala y análisis

Los criterios y la escala son fijos. El enfoque solo decide cuáles se aplican.

## Criterios

| Criterio | Pregunta | Qué mirar |
|---|---|---|
| Visual | ¿La jerarquía y la consistencia visual ayudan a usarlo? | Lo importante destaca; elementos iguales se ven y se comportan igual; nada compite con la acción principal. |
| Encontrar | ¿Se localiza por dónde empezar y cómo avanzar? | Punto de entrada claro, navegación, buscador, siguiente paso evidente. |
| Entender | ¿Se comprende el lenguaje y lo que va a pasar? | Textos sin jerga, etiquetas que anticipan el resultado, ayuda en el momento justo. |
| Completar | ¿Cuánto esfuerzo cuesta terminar la tarea? | Número de pasos y campos, datos que se piden de más, valores por defecto, atajos. |
| Recuperarse | ¿Se previenen los errores y se puede corregirlos? | Validación en línea, mensajes de error útiles, deshacer, confirmación en acciones destructivas. |
| Confiar | ¿Se informa a tiempo de costes, plazos, datos y estado? | Precio total antes del final, plazos, uso de datos, progreso y estado del proceso. |
| Accesibilidad | ¿Qué se cumple de WCAG 2.2 en lo que se puede comprobar? | Ver "Límites de accesibilidad". |
| Dispositivo | ¿Funciona igual de bien en móvil y escritorio? | Paridad de funciones, adaptación del diseño, tamaño de objetivos táctiles. |

## Escala

| Nota | Significado |
|---|---|
| 1 | No se puede completar |
| 2 | Se completa con mucha dificultad |
| 3 | Se completa con fricción |
| 4 | Fricción menor |
| 5 | Fluido |
| s/e | Sin evidencia: no se puntúa |

**Reglas:**

- Cada nota lleva su porqué en una frase concreta ("Pide crear cuenta antes de mostrar el precio"), no genérica ("Mejorable").
- Cada nota remite a una o más evidencias de la lista de fuentes.
- Una nota que no se apoya en nada observado empieza por su etiqueta ("Según el proveedor: …", "Inferido: …"), para que se distinga de lo visto.
- **Visual, Accesibilidad y Dispositivo exigen evidencia observada** (pantallas, capturas o producto). Con solo texto de ayuda, reseñas o páginas comerciales quedan `s/e`.
- No se hacen medias ni totales por competidor: la matriz compara por tarea y criterio, no declara ganador.

### Lectura de la escala en Accesibilidad

Mismos números; para este criterio, cada nota significa:

| Nota | Significado en Accesibilidad |
|---|---|
| 1 | Hay barreras que impiden usarlo |
| 2 | Hay barreras graves que lo dificultan mucho |
| 3 | Hay barreras que lo dificultan |
| 4 | Barreras menores |
| 5 | No se detectan barreras en lo comprobado |
| s/e | No se ha podido comprobar: requiere revisión manual |

## Límites de accesibilidad

Es una comprobación básica y comparativa, **no una auditoría ni una certificación de conformidad**.

- **Con capturas** solo se puede orientar sobre lo visible: contraste estimado, tamaño de los elementos y objetivos táctiles, presencia de etiquetas visibles en formularios, texto en imágenes, dependencia solo del color.
- **Con el producto abierto** se puede revisar además estructura de encabezados, textos alternativos y etiquetas en el código, si las herramientas del agente lo permiten.
- **Teclado, foco y lector de pantalla** requieren probar el producto con esas tecnologías. Si no se ha hecho, `s/e` y "requiere revisión manual".
- La frase de cada nota dice qué se comprobó y cómo ("Contraste estimado en captura").

## Enfoques

| Enfoque | Criterios que se aplican |
|---|---|
| Completo (por defecto) | Todos |
| Visual | Visual, Entender, Dispositivo |
| Funcional | Encontrar, Completar, Recuperarse |
| Contenido | Entender, Confiar |
| Accesibilidad | Accesibilidad, Dispositivo |

El enfoque también orienta dónde buscar: visual y accesibilidad priorizan pantallas y producto real; funcional prioriza recorridos completos; contenido prioriza textos, ayuda y páginas de precios.

## Modos

- **Rápido:** 2 competidores y 1 o 2 tareas.
- **A fondo:** hasta 4 competidores y las tareas acordadas en el plan.

## Preguntas de análisis

Responde a todas en la sección 03 Hallazgos del informe, con evidencia:

1. ¿Cuáles son las principales fortalezas de cada competidor?
2. ¿Qué tendencias se repiten, y son buenas o malas para el usuario?
3. ¿Alguien resuelve un problema común de forma singular?
4. ¿Qué huecos hay en información, contenido o funciones?
5. ¿Dónde puede destacar el producto propio?

Una tendencia no es buena por ser frecuente: dilo cuando un patrón repetido perjudica al usuario.

## Recomendaciones

Cada recomendación tiene:

- **Tipo:** adoptar (algo que funciona en otros), mejorar (una idea buena mal resuelta) o evitar (un patrón que perjudica).
- **Impacto:** alto, medio o bajo, según cuánto afecta a completar la tarea o a la confianza.
- **Esfuerzo:** alto, medio o bajo, estimado desde fuera. Dilo así: es una estimación sin conocer el sistema.
- **Prioridad propuesta**, que la persona puede cambiar:

| | Esfuerzo bajo | Esfuerzo medio | Esfuerzo alto |
|---|---|---|---|
| **Impacto alto** | Alta | Alta | Media |
| **Impacto medio** | Media | Media | Baja |
| **Impacto bajo** | Media | Baja | Baja |

- **Motivo:** una o dos frases que enlazan con las notas y evidencias.

Recomienda principios y patrones, no copiar pantallas concretas.

## Equivalencias en inglés

| Español | English |
|---|---|
| Visual | Visual |
| Encontrar | Find |
| Entender | Understand |
| Completar | Complete |
| Recuperarse | Recover |
| Confiar | Trust |
| Accesibilidad | Accessibility |
| Dispositivo | Device |
| No se puede completar | Cannot be completed |
| Se completa con mucha dificultad | Completed with great difficulty |
| Se completa con fricción | Completed with friction |
| Fricción menor | Minor friction |
| Fluido | Smooth |
| s/e — Sin evidencia | n/e — No evidence |
| Observado | Observed |
| Según el proveedor | Vendor claim |
| Según terceros | Third-party source |
| Según usuarios | User reports |
| Inferido | Inferred |
| Adoptar / Mejorar / Evitar | Adopt / Improve / Avoid |
| Alto / Medio / Bajo | High / Medium / Low |
| Rápido / A fondo | Quick / In-depth |
| Hay barreras que impiden usarlo | Barriers prevent use |
| Hay barreras graves que lo dificultan mucho | Severe barriers make it very hard |
| Hay barreras que lo dificultan | Barriers make it harder |
| Barreras menores | Minor barriers |
| No se detectan barreras en lo comprobado | No barriers found in what was checked |
| Requiere revisión manual | Needs manual review |
