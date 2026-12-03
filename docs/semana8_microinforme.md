# Semana 8 · Microinforme, matriz de integración y datos abiertos

**Aprendiz:** Juan Daniel Paniagua · Datos simulados

## Microinforme

**Alcance.** Integré cuatro fuentes simuladas: el seguimiento de la semana 5 (19 filas, 11 aptas, corte 18/10/2026), un catálogo de 2 fichas, 24 eventos de evidencia y 3 registros de un periodo B. El objetivo era enriquecer el informe de la semana 7 sin cambiar el denominador de sus KPI.

**Resumen técnico.** El catálogo se unió con `validate="many_to_one"` y quedaron 11 filas. En evidencias encontré 1 ID repetido (EV-003), 1 evento sin documento (EV-901) y 1 evento sin pareja (EV-900, documento 9999); quedaron 21 eventos válidos, que agregué por `documento + ficha` antes de unir 1:1. La distribución de prioridad se mantuvo en 8 / 2 / 1, comprobada con `assert_series_equal`. Al apilar los periodos quedaron 14 filas con la llave compuesta única, y el paso de formato ancho a largo (22 filas) y de vuelta se verificó con `assert_allclose`. Además, el registro 1013 tiene un programa distinto al de su ficha en el catálogo.

**Riesgos y limitaciones.** Una unión directa con los eventos cambia los porcentajes (prioridad alta baja de 18.18 % a 9.52 %). Solo 2 registros aparecen en los dos periodos, así que no se puede hablar de evolución. Los datos son simulados y no se pueden cruzar con datos abiertos agregados.

**Para un público no técnico.** Junté la información de seguimiento con las fichas y las evidencias de entrega. Los 11 registros del informe siguen siendo los mismos y sus resultados no cambiaron. Encontré algunos errores en las evidencias (una repetida, una sin dueño y una de alguien que no está en la lista), que dejé por fuera y anoté para corregir.

**Recomendación para el tablero de la semana 7.** Agregar el número de evidencias por registro como dato aparte, siempre contando registros (11) y no eventos (21), y mostrar al lado una nota con las incidencias pendientes.

### Matriz de integración (Anexo A)

| Fuente A | Fuente B | Llave | Relación | Filas A | Filas después | No emparejadas | Decisión |
|---|---|---|---|---|---|---|---|
| Aptos (11) | Catálogo (2) | `ficha` | N:1 | 11 | 11 | 0 de A; 1 ficha de B (287999) | `left` + `validate="many_to_one"` |
| Evidencias válidas (22) | Aptos (11) | `documento` + `ficha` | N:1 desde evidencias | 22 | 22 | 1 (EV-900) | Auditoría con `indicator`; solo `both` sigue |
| Aptos (11) | Resumen de evidencias (11) | `documento` + `ficha` | 1:1 | 11 | 11 | 0 | Agregar antes de unir; `validate="one_to_one"` |
| Periodo A (11) | Periodo B (3) | `documento` + `ficha` + `periodo` | Apilado (`concat`) | 11 | 14 | No aplica | Llave compuesta verificada sin duplicados |

## Datos abiertos: *Cupos en formación profesional integral por tipo de población*

| Campo (Anexo B) | Lo que encontré |
|---|---|
| **Nombre y URI** | CUPOS EN FORMACIÓN PROFESIONAL INTEGRAL POR TIPO DE POBLACIÓN · https://www.datos.gov.co/w/2c7k-9iru |
| **Publicador / responsable** | Servicio Nacional de Aprendizaje – SENA (Bogotá D.C.); aprobado por MinTIC – Datos Abiertos |
| **Fecha de publicación y actualización** | Creado el 11/04/2021; datos actualizados por última vez el 14/03/2024; metadatos modificados el 18/05/2026 |
| **Fecha de consulta** | 03/12/2026 |
| **Granularidad y cobertura** | Una fila por ficha/curso en un periodo, con **conteos agregados** de aprendices por tipo de población y sexo. Unas 42.080 filas, todas del periodo 202402. Cobertura nacional por regional, centro, departamento y municipio |
| **Llaves y tipos** | `periodo` (número AAAAMM), `identificador_unico_ficha`, `codigo_centro`, `codigo_municipio_curso` (texto) |
| **Diccionario** | Columnas de ubicación (regional, centro, departamento, municipio), programa, modalidad, nivel y número de cursos, más columnas de aprendices masculino/femenino/total por población (desplazados, indígenas, discapacidad, jóvenes vulnerables, etc.) |
| **Licencia** | Creative Commons Atribución-CompartirIgual 4.0 (CC BY-SA 4.0) |
| **Calidad / limitaciones** | Es un corte de un solo periodo (2024-02) con datos acumulados del año; los datos no se actualizan desde marzo de 2024. Tiene categorías de población sensibles, aunque agregadas |
| **Transformaciones realizadas** | Ninguna: solo consulté la ficha y los metadatos, no lo descargué ni lo uní |

**¿Se puede unir con el caso por ficha o municipio?** No, y no lo hago. La unidad de observación es distinta: en el portal cada fila es un **conteo agregado de aprendices por ficha**, y en el caso cada fila es **un registro individual ficticio**. Además, las fichas del caso (287001, 287999) son inventadas: si alguna coincidiera con una ficha real sería casualidad, y el cruce le pegaría cifras reales a personas que no existen. Los periodos tampoco coinciden (2024-02 contra 2026). Por municipio pasa algo parecido: sumaría cupos de todo un municipio a una muestra de 11 registros simulados.

**En lenguaje claro:** el portal publica cuántos aprendices hay por curso y tipo de población en todo el país, sin datos de personas. Nuestro ejercicio usa 11 registros inventados. Son cosas distintas y mezclarlas daría números que parecen reales pero no significan nada.
