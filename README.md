# Ciencia de Datos con Python - Semana 1

## Propósito
Preparar el ambiente de trabajo, comprender el ciclo de vida del dato y evaluar el valor de la información para apoyar la toma de decisiones informadas.

## Estructura del Proyecto
- `data/raw`: Datos originales sin modificar.
- `data/processed`: Datos limpios y procesados.
- `notebooks`: Cuadernos de análisis y ejercicios (`semana_01_contexto_ambiente.ipynb`).
- `outputs`: Archivos exportados, gráficos y reportes.
- `docs`: Documentación técnica, bitácora y entregables conceptuales.
- `scripts`: Código Python reutilizable.

## Buenas Prácticas
1. No modificar directamente los datos originales en `data/raw`.
2. Documentar cada decisión analítica en los cuadernos.
3. Proteger la privacidad de los datos personales.
4. Usar siempre rutas relativas.
5. Mantener los notebooks ordenados, explicados y comentados.

## Entregables de la Semana 1
- **Mapa Conceptual:** Disponible en `docs/mapa_conceptual.png`.
- **Análisis de Caso y Diagnóstico:** Desarrollado en el cuaderno `notebooks/semana_01_contexto_ambiente.ipynb`.
- **Script de Verificación del Ambiente:** Ejecutado en el cuaderno principal.

## Semana 6 · Agrupación, KPI y estadística descriptiva
- **Notebook:** `notebooks/semana_06_agrupacion_kpi.ipynb` (ejecutar en orden con *Restart & Run All*).
- **Fuente:** `data/processed/semana5_seguimiento_transformado.csv`, generado por el notebook de la Semana 5. No se modifica.
- **Fecha de corte de la fuente:** 18/10/2026.
- **Universo:** 19 filas recibidas (18 documentos distintos) y 11 filas aptas para el análisis. Se excluyen filas con conflicto de identidad, con fecha posterior al corte o sin fecha, documento, promedio de dos notas o asistencia.
- **Salidas en `outputs/`:** `semana6_agrupacion_programa.csv`, `semana6_crosstab.csv`, `semana6_tabla_dinamica.csv`, `semana6_kpis.csv` y los CSV de los retos (`semana6_reto_a_ciudad.csv`, `semana6_reto_b_ciudad_prioridad.csv`, `semana6_reto_c_kpi_completitud.csv`).
- **Fichas KPI:** `docs/semana6_fichas_kpi.md`.
- **Supuestos:** los umbrales de 3.5 (notas) y 80 % (asistencia) son didácticos, no criterios oficiales del SENA. Los datos son ficticios.
- **Limitación de muestra:** los resultados describen solo las 11 filas aptas. Hay grupos con 1 o 2 registros (por ejemplo, Ciencia de datos con Python tiene 1), así que no se deben comparar ni generalizar a toda la ficha ni usar para evaluar a un aprendiz.
## Semana 7 · Visualización y storytelling de datos
- **Notebook:** `notebooks/semana_07_visualizacion_storytelling.ipynb` (ejecutar con *Restart & Run All*).
- **Librerías:** pandas, numpy, matplotlib, seaborn y plotly (`python -m pip install matplotlib seaborn plotly`). Las versiones exactas se imprimen en la celda `VERSIONES` del notebook.
- **Fuente:** `data/processed/semana5_seguimiento_transformado.csv`, sin modificar. **Corte:** 18/10/2026.
- **Universo:** 19 filas recibidas y 11 aptas, con las mismas reglas de exclusión de la semana 6.
- **Figuras principales en `outputs/`:** `semana7_matplotlib_prioridades.png` (Matplotlib), `semana7_seaborn_puntos.png` (Seaborn) y `semana7_plotly_ciudad.html` (Plotly, con su tabla accesible `semana7_tabla_accesible_ciudad.csv`).
- **Retos:** cobertura del dato (`semana7_reto_a_cobertura.png/.csv`), ciudad × prioridad (`semana7_reto_b_ciudad_prioridad.png/.csv`), antes/después de un gráfico engañoso (`semana7_reto_c_antes_despues.png`) y comparación de escalas (`semana7_comparacion_escalas.png`).
- **Microinforme y fichas técnicas:** `docs/semana7_microinforme_fichas.md`.
- **Cautelas:** datos ficticios; la prioridad es una regla didáctica, no un diagnóstico. Los grupos son pequeños (1, 2 y 8 registros), así que los gráficos describen la base apta y no permiten generalizar ni hablar de causas. El gráfico con eje cortado solo es un contraejemplo.

## Semana 8 · Integración y reestructuración de datos
- **Notebook:** `notebooks/semana_08_integracion_reestructuracion.ipynb` (ejecutar con *Restart & Run All*; solo usa pandas y numpy).
- **Fuentes:** `data/processed/semana5_seguimiento_transformado.csv` (corte 18/10/2026) y tres CSV simulados del kit en `data/raw/`: `catalogo_fichas_simulado.csv`, `evidencias_simuladas_semana8.csv` y `seguimiento_periodo_b_simulado.csv` (corte 22/11/2026). Ninguna fuente se modifica.
- **Llaves y relaciones:** catálogo por `ficha` (N:1), evidencias por `documento + ficha` (1:N, agregadas antes de unir 1:1) y periodos apilados con la llave `documento + ficha + periodo`.
- **Controles:** 19 → 11 aptos; catálogo 11 filas; evidencias 24 recibidas, 1 ID repetido, 1 llave nula, 1 sin pareja y 21 vinculadas; prioridad 8/2/1 sin cambios; 14 filas en dos periodos; 22 filas en formato largo con vuelta a ancho verificada.
- **Salidas en `data/processed/`:** `seguimiento_con_catalogo.csv`, `auditoria_join_evidencias.csv`, `indicadores_integrados_por_aprendiz.csv`, `seguimiento_dos_periodos.csv`, `notas_formato_largo.csv` y `semana8_reto_c_sesgo_union.csv`.
- **Documentación en `docs/`:** `metadatos_fuentes.csv`, `diccionario_datos.md`, `bitacora_incidencias_semana8.csv` y `semana8_microinforme.md` (incluye la ficha del conjunto de datos abiertos).
- **Limitaciones:** datos simulados; solo 2 registros aparecen en los dos periodos, así que no hay trayectoria comparable. El conjunto de datos abiertos consultado (cupos SENA por tipo de población) es agregado y no se une con los registros ficticios.

## Semana 9 · Fechas, series temporales y tendencias
- **Notebook:** `notebooks/semana_09_series_temporales.ipynb` (ejecutar con *Restart & Run All*; usa pandas, numpy y matplotlib).
- **Fuentes:** mis salidas de la semana 8 en `data/processed/` (`auditoria_join_evidencias.csv`, 21 eventos con pareja; `indicadores_integrados_por_aprendiz.csv`, 11 registros aptos) y el complemento simulado `data/raw/eventos_complementarios_simulados_semana9.csv` (149 filas). Ninguna fuente se modifica.
- **Corte:** 22/11/2026. **Unidad:** eventos registrados (no aprendices ni entregas efectivas).
- **Auditoría de fechas:** 170 filas → 166 válidas; se excluyen 2 fechas imposibles, 1 vacía y 1 posterior al corte (`data/processed/auditoria_fechas_semana9.csv`).
- **Series:** diaria, semanal (`W-SUN`) y mensual (`MS`) en `data/processed/`; las tres suman 166. Noviembre está incompleto (22 días).
- **Regla de cambio relevante (didáctica):** |variación| ≥ 40 % y |diferencia| ≥ 5 eventos → 4 semanas marcadas.
- **Gráficos en `outputs/`:** `serie_semanal_aprendiz.png` (serie semanal con media móvil y semanas marcadas) y `semana9_eventos_por_fuente.png`.
- **Documentación en `docs/`:** `metadatos_temporales.csv`, `hallazgos_temporales_semana9.csv` y `semana9_microinforme.md`.
- **Limitaciones:** el pico de la semana del 11/10 coincide con los 14 eventos de la semana 8 que caen en esa semana (efecto de unir fuentes). `fecha_registro` no es la fecha real de entrega. Datos simulados; no se afirman causas.
