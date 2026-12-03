# Semana 7 · Microinforme, fichas técnicas y revisión de sesgo

**Aprendiz:** Juan Daniel Paniagua · **Fuente:** `data/processed/semana5_seguimiento_transformado.csv` · **Corte:** 18/10/2026 · Datos ficticios

### Microinforme (≈ 250 palabras)

**Lectura técnica.** De las 19 filas recibidas en el CSV de la semana 5 (corte 18/10/2026), 11 cumplen las reglas de calidad y forman la base apta (cobertura del 57.89 %). En esa base, 8 registros están en seguimiento habitual (72.73 %), 2 en prioridad alta (18.18 %) y 1 en prioridad preventiva (9.09 %); la suma se comprobó con `assert`. La media del promedio de dos notas es 3.05 en prioridad alta y 4.29 en seguimiento habitual, pero esa diferencia es en buena parte efecto de cómo se construyó la categoría, que usa las mismas notas y la asistencia. Los grupos son muy pequeños (1, 2 y 8) y por ciudad hay grupos de un solo registro, así que no se pueden generalizar los resultados a toda la ficha ni sacar causas.

**Explicación no técnica.** De cada 11 registros que se pudieron revisar, 8 van bien según las reglas del ejercicio y 2 quedaron marcados para que el instructor los revise primero. Hay otros 8 registros que no se usaron porque tienen datos incompletos, fechas fuera del periodo o el mismo documento repetido con notas distintas. Por eso estos números no hablan de todo el grupo, y la marca de "prioridad" no es una calificación ni un diagnóstico de nadie.

**Cautela y siguiente acción.** Antes de tomar cualquier decisión, conviene corregir los 8 registros excluidos (en especial el documento repetido 1007 y las notas que faltan) y volver a calcular. Recomiendo mostrar siempre el gráfico de cobertura junto a los de prioridad y que cualquier acción sobre un aprendiz la decida el instructor revisando su caso.

### Fichas técnicas de las visualizaciones (Anexo A)

| Campo | G1 · Barras por prioridad | G2 · Puntos por prioridad | G3 · Barras interactivas por ciudad |
|---|---|---|---|
| **ID y versión** | G1 v1 · `semana7_matplotlib_prioridades.png` | G2 v1 · `semana7_seaborn_puntos.png` | G3 v1 · `semana7_plotly_ciudad.html` |
| **Pregunta** | ¿Cuántos registros aptos hay por prioridad? | ¿Cómo se distribuyen las notas en cada prioridad? | ¿Cuántos registros aptos hay por ciudad? |
| **Público** | Equipo académico e instructor | Público técnico (instructor, analistas) | Equipo académico; exploración en pantalla |
| **Archivo fuente y corte** | `semana5_seguimiento_transformado.csv`, 18/10/2026 | igual | igual |
| **Filas recibidas / base apta** | 19 / 11 | 19 / 11 | 19 / 11 |
| **Variables y categorías** | `prioridad_revision`: habitual, preventiva, alta | `promedio_dos_notas` (0–5) por `prioridad_revision` | `ciudad_reporte`: Medellín, Bello, Itagüí, Envigado, No reportada |
| **Numerador / denominador / unidad** | conteo por categoría / 11 / registros | cada punto es un registro; n = 8, 1 y 2 | conteo por ciudad / 11 / registros |
| **Biblioteca y salida** | Matplotlib → PNG | Seaborn → PNG | Plotly → HTML + CSV accesible |
| **Eje, escala y color** | Eje x desde 0; un solo color; valor escrito en cada barra | Eje y de 0 a 5.6 (escala completa, con espacio para el n); un solo color; n encima de cada grupo | Eje x desde 0; un solo color; valor escrito fuera de cada barra |
| **Tabla equivalente y texto alternativo** | `semana7_resumen_para_graficos.csv`; "De 11 registros aptos, 8 habitual, 2 alta y 1 preventiva" | Salida de `groupby` en el notebook; "Habitual: 8 notas entre 3.65 y 4.95; alta: 3.00 y 3.10; preventiva: 3.45" | `semana7_tabla_accesible_ciudad.csv`; "Medellín 4, Bello 3, Itagüí 2, Envigado 1, No reportada 1" |
| **Hallazgo comprobado** | 8 + 1 + 2 = 11 (assert) | Las notas de prioridad alta son las más bajas | Medellín aporta más registros; 1 sin ciudad |
| **Limitación** | Muestra pequeña y ficticia; no representa a la ficha | La prioridad se calculó con las mismas notas: no es causa; grupos de 1 y 2 | Grupos de 1 registro; "No reportada" es dato faltante, no un lugar |
| **Acción posible** | Mostrarlo junto al KPI de cobertura | Revisar caso por caso los 2 registros de prioridad alta (instructor) | Completar la ciudad faltante en la fuente |

### Matriz de revisión antes / después

| Elemento | Antes (engañoso) | Después (corregido) | Por qué importa |
|---|---|---|---|
| Título | "Aprendices en riesgo" | "Registros aptos por prioridad didáctica" | La prioridad es una regla del ejercicio, no un riesgo real, y se cuentan registros, no personas. |
| Denominador | 19 filas recibidas (los % suman 57.9 %) | 11 filas aptas (los % suman 100 %) | Las 8 filas excluidas no tienen prioridad válida; usarlas en el denominador baja todos los porcentajes. |
| Eje | Empieza en 4 % | Empieza en 0 % | Con el eje cortado, la barra "Preventiva" casi desaparece y las diferencias se ven más grandes de lo que son. |
| Etiquetas | Sin valores ni n | Conteo y porcentaje en cada barra, n = 11 | Se lee el dato exacto sin depender del largo de la barra. |
| Color | Tonos de rojo que asustan y codifican la categoría solo por color | Un solo color neutro; la categoría va en el texto | Evita alarmar y no depende del color para entender. |
| Fuente y corte | No aparecen | Nota con archivo, corte, n y "datos ficticios" | Permite rastrear de dónde salió el dato. |
