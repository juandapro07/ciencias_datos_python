# Semana 6 · Fichas técnicas de KPI

**Aprendiz:** Juan Daniel Paniagua
**Fuente:** `data/processed/semana5_seguimiento_transformado.csv` · **Fecha de corte:** 18/10/2026
**Notebook:** `notebooks/semana_06_agrupacion_kpi.ipynb`

> Los umbrales de 3.5 y 80 % son supuestos didácticos, no criterios oficiales del SENA. Los datos son ficticios.

## KPI-01 · Cobertura analítica

| Campo | Detalle |
|---|---|
| Pregunta / propósito | ¿Qué parte de las filas recibidas se pudo analizar? |
| Fórmula y unidad | filas aptas / filas recibidas × 100 · % de filas |
| Numerador y denominador | 11 / 19 |
| Resultado | 57.89 % |
| Fuente y corte | CSV de la Semana 5, corte 18/10/2026 |
| Universo y exclusiones | Las 19 filas recibidas. Se excluyen 8: 2 por conflicto de identidad, 1 con fecha posterior al corte y 5 sin promedio de dos notas (algunas también sin asistencia o sin fecha). |
| Validación y responsable | `assert` de denominador = 19 y valor entre 0 y 100. Calcula: Juan Daniel Paniagua; valida: instructor. |
| Limitaciones | Cuenta filas, no personas (hay 18 documentos en 19 filas). |

## KPI-02 · Media de promedio de notas

| Campo | Detalle |
|---|---|
| Pregunta / propósito | ¿Cuál es la tendencia central de las notas en la base apta? |
| Fórmula y unidad | suma de `promedio_dos_notas` / registros aptos · puntos (escala 0 a 5) |
| Numerador y denominador | suma de los 11 promedios / 11 |
| Resultado | 3.99 puntos (mediana 4.10, desviación muestral 0.66) |
| Fuente y corte | CSV de la Semana 5, corte 18/10/2026 |
| Universo y exclusiones | 11 filas aptas: sin conflicto de identidad, sin fecha fuera de corte y con fecha, documento, promedio y asistencia. |
| Validación y responsable | `assert` de que la base apta tiene 11 filas y documentos únicos. Calcula: Juan Daniel Paniagua; valida: instructor. |
| Limitaciones | Describe solo la base apta, no a toda la ficha. Es sensible a valores extremos. |

## KPI-03 · Participación de prioridad alta

| Campo | Detalle |
|---|---|
| Pregunta / propósito | ¿Qué proporción de la base apta necesita revisión didáctica prioritaria? |
| Fórmula y unidad | filas con "Prioridad alta" / filas aptas × 100 · % de la base apta |
| Numerador y denominador | 2 / 11 |
| Resultado | 18.18 % |
| Fuente y corte | CSV de la Semana 5, corte 18/10/2026 |
| Universo y exclusiones | 11 filas aptas (mismas exclusiones del KPI-02). |
| Validación y responsable | `assert` de que las frecuencias suman 11 y los porcentajes 100 %. Calcula: Juan Daniel Paniagua; valida: instructor. |
| Limitaciones | La etiqueta usa umbrales didácticos. No sirve para señalar a un aprendiz ni para hablar de riesgo real de deserción. |

## KPI-04 (Reto C) · Completitud de notas

| Campo | Detalle |
|---|---|
| Pregunta / propósito | ¿Qué parte de las filas recibidas trae las dos notas? |
| Fórmula y unidad | filas con `nota_python` y `nota_datos` no nulas / filas recibidas × 100 · % de filas |
| Numerador y denominador | 14 / 19 |
| Resultado | 73.68 % |
| Fuente y corte | CSV de la Semana 5, corte 18/10/2026 |
| Universo y exclusiones | Las 19 filas recibidas, sin filtrar. |
| Validación y responsable | `assert` contra la bandera `notas_completas` de la Semana 5 y valor entre 0 y 100. Calcula: Juan Daniel Paniagua. |
| Limitaciones | Mide filas y no personas. Tener las dos notas no hace apta una fila. |
