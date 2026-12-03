# Semana 9 · Microinforme y hallazgos temporales

**Aprendiz:** Juan Daniel Paniagua · Corte 22/11/2026 · Datos simulados

## Microinforme

**Lectura técnica.** Partí de los 21 eventos con pareja de la auditoría de la semana 8 y les sumé 149 eventos simulados; 4 se excluyeron por fecha (2 imposibles, 1 vacía y 1 posterior al corte), y quedaron 166 eventos válidos de 11 documentos entre el 31/08 y el 22/11/2026. Las series diaria, semanal y mensual suman 166. Con la regla didáctica (≥ 40 % y ≥ 5 eventos) se marcan 4 semanas; la mayor es la del 11/10 (+86.7 %), pero 14 de sus 28 eventos vienen de la fuente de la semana 8, que solo cubre del 3 al 14 de octubre. Noviembre está incompleto (22 días), así que su total no se puede comparar con el de octubre; por día baja de 2.87 a 1.68 eventos.

**Explicación no técnica.** Contamos cuántas veces se registró una evidencia cada semana. El número sube en septiembre y octubre y baja en noviembre, pero el salto más grande de octubre se debe en buena parte a que juntamos dos listas, y una de ellas tenía casi todos sus registros en esas fechas. Noviembre todavía no termina. Estos números cuentan registros, no personas, y no dicen si alguien aprende más o menos.

**Siguiente paso.** Antes de sacar conclusiones, conseguir el calendario de evidencias y la fecha de carga de cada registro, y volver a revisar cuando cierre noviembre.

## Hallazgos temporales (Anexo B)

| Periodo | KPI / variación | Hallazgo | Posible explicación (por validar) | Comprobación y límite |
|---|---|---|---|---|
| Semana que cierra el 11/10/2026 | Eventos semanales: 15 → 28 (+13; +86.7 %) | Mayor alza de la serie; cumple el doble umbral | 1) 14 de los 28 eventos vienen de la fuente S8, concentrada en esas fechas (efecto de unir fuentes). 2) Calendario de evaluación con varias entregas esa semana | Separar por fuente (hecho: sin S8 la semana pasa de 13 a 14). Falta el calendario de evidencias. Son eventos, no personas |
| Semana que cierra el 01/11/2026 | 22 → 12 (−10; −45.5 %) | Caída fuerte después de octubre | 1) Fin de un ciclo de entregas de octubre. 2) Festivo o semana con menos registro en la plataforma | Revisar calendario académico y registros de la plataforma; con 1 periodo no se puede hablar de tendencia |
| Noviembre (1–22) | 37 eventos en 22 días = 1.68 por día (octubre: 2.87) | Noviembre parece más bajo, pero está incompleto | Mes cortado por la fecha de corte; quedan 8 días sin observar | Comparar por día o esperar el mes completo; el total mensual de noviembre no es comparable |
| 15/11 y 22/11/2026 | 10 → 16 (+60 %) y 16 → 8 (−50 %) | Dos semanas seguidas marcadas en direcciones opuestas | Variación normal con conteos pequeños (con 8 a 16 eventos, unos pocos cambian mucho el %); posible carga tardía al final | Mirar la media móvil (12.7 → 11.3) además de la variación semanal; revisar fecha de carga vs fecha de registro |

## Ficha de análisis temporal (Anexo A)

| Campo | Registro |
|---|---|
| **Indicador, unidad y propósito** | Eventos de evidencia registrados por semana (unidad: eventos). Sirve para ver en qué semanas se registra más o menos actividad en la plataforma. |
| **Fuente y corte** | `auditoria_join_evidencias.csv` de la semana 8 (21 eventos con pareja) + `eventos_complementarios_simulados_semana9.csv` (145 válidos). Corte 22/11/2026. |
| **Unidad de observación y denominador** | Un evento con `fecha_registro` válida. Total 166 eventos de 11 documentos. Para la variación, el denominador es la semana anterior. |
| **Frecuencia y ventana móvil** | Semanal (`W-SUN`, cierre domingo); media móvil de 3 semanas con `min_periods=3`. También diaria (media de 7 días) y mensual. |
| **Periodo analizado** | 31/08/2026 al 22/11/2026: 12 semanas completas; noviembre incompleto (22 días). |
| **Cálculo y validación** | `resample().count()`; día = semana = mes = 166 (`assert`); ninguna fecha válida después del corte; `id_evidencia` único. |
| **Cambio detectado y umbral** | 4 semanas con \|variación\| ≥ 40 % y \|diferencia\| ≥ 5: 11/10, 01/11, 15/11 y 22/11. Umbral didáctico, no institucional. |
| **Hipótesis alternativas** | Unión de fuentes con fechas concentradas (S8 en octubre), calendario de evaluaciones, festivos, carga tardía o retroactiva, cambios en la forma de registrar. |
| **Limitaciones y verificación pendiente** | Eventos ≠ personas ≠ entregas. `fecha_registro` no es la fecha real de entrega. Datos simulados. Falta calendario académico y fecha de carga para comprobar las hipótesis. |

## Transferencia a una aplicación real (5.5)

**Endpoint propuesto:** `GET /api/seguimiento/eventos-semanales?ficha=287001&desde=2026-08-31&hasta=2026-11-22`

Respuesta (una fila por semana):
```json
[{"fecha_semana": "2026-10-11", "total_eventos": 28, "media_movil_3s": 18.0,
  "variacion_pct": 86.7, "diferencia": 13, "cambio_relevante": true,
  "documentos_distintos": 10, "fuente_corte": "2026-11-22"}]
```

**Validaciones antes de mostrar el dashboard:**
1. Que las fechas tengan formato reconocido y no sean imposibles; las que fallen van a una tabla de auditoría, no se borran.
2. Que ninguna fecha pase del corte y que se informe si la última semana o el último mes están incompletos.
3. Que `id_evidencia` sea único (sin eventos duplicados) y que cada evento tenga documento y ficha válidos.
4. Que la suma de la serie diaria, semanal y mensual sea igual al total de eventos válidos.
5. Que la media móvil no se muestre con menos de 3 semanas y que la variación sea nula cuando la semana anterior tiene 0.
6. Que el tablero diga "eventos registrados" y muestre aparte los documentos distintos, para no confundir eventos con aprendices.
