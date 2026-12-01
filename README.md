# Radiografía de la Contratación Pública en Colombia 2026 (SECOP II)

Análisis empírico sobre **890.783 procesos de contratación**, **999.762 contratos firmados** y **95.874 compras planeadas (PAA)** publicados en **SECOP II** durante 2026 (corte: 27 de noviembre de 2026).

> **Fuente y herramienta abierta de consulta:** Datos oficiales de Datos Abiertos Colombia (`datos.gov.co`, datasets `p6dx-8zbt`, `jbjy-vk9h` y `9sue-ezhx`) normalizados e indexados a diario por **[LicitUp](https://licitup.co)** — buscador en lenguaje natural, análisis de pliegos con IA y explorador del [Plan Anual de Adquisiciones (PAA)](https://licitup.co/paa).

---

## 5 Hallazgos Clave para Proveedores, PYMEs e Investigadores

### 1. El punto ciego de los COP 74,17 billones: 36% de los procesos sale sin código UNSPSC
Las alertas estándar del Estado dependen del clasificador de bienes y servicios **UNSPSC**. Sin embargo, de los **890.783 procesos** publicados en 2026 (por **COP 195,10 billones**), **320.888 procesos (36,02%)** fueron cargados con el clasificador vacío o `UNSPECIFIED`.
- Esos procesos invisibles para filtros UNSPSC suman **COP 74,17 billones**.
- En departamentos como **Boyacá (42,7%)**, **Norte de Santander (42,4%)**, **Valle del Cauca (41,5%)** y **Bolívar (40,4%)**, más de 4 de cada 10 procesos carecen de código UNSPSC válido.

### 2. Baja concurrencia real: casi la mitad de los procesos con ofertas recibe un único proponente
En el universo total con conteo de ofertas registrado en 2026 (**59.865 procesos**), **29.308 (48,96%) registraron 1 sola propuesta** (promedio general de **3,28**). Al excluir del total general la contratación directa con ofertas (`3.734`) y las solicitudes de información RFI (`9.619`), quedan **46.512 procesos con ofertas**, de los cuales **22.009 (47,32%) recibieron un único oferente** (y excluyendo también el régimen especial con ofertas, el indicador queda en **44,99%**: `18.733` de `41.640`):
- En **Selección Abreviada de Menor Cuantía** (la modalidad natural de las PYMEs), el **56,2%** tuvo un solo oferente.
- Incluso en **Licitación pública**, el **50,3%** recibió una única propuesta.

### 3. Participación MIPYME del 11,65% y casi cero anticipos
Sobre **999.762 contratos firmados en 2026** (**COP 123,26 billones** distribuidos entre **584.833 proveedores distintos**, dentro de un histórico indexado de más de **1,2 millones de contratos**):
- Solo **116.506 contratos (11,65%)** quedaron en manos de empresas registradas como **PYME** (**COP 26,79 billones**).
- Apenas el **0,06%** reporta pago adelantado/anticipo pactado, mientras que el **11,50%** contempla cláusula expresa de prórroga.

### 4. El mito de «regalar el precio»: el descuento medio adjudicado es de solo 5,24%
En los procesos adjudicados de 2026 con presupuesto oficial comparable, el descuento promedio entre la cuantía oficial y el valor adjudicado fue de **5,24%**, lo que sugiere que adjudicarse contratos en SECOP II no exige necesariamente competir a pérdida con bajas temerarias, sino detectar a tiempo las convocatorias y acreditar adecuadamente los requisitos habilitantes.

### 5. COP 47,59 billones anticipables en el Plan Anual de Adquisiciones (PAA)
El consolidado vigente del [Plan Anual de Adquisiciones en LicitUp](https://licitup.co/paa) reúne **95.874 compras planeadas** por **6.184 entidades estatales** (**COP 47,59 billones**), de las cuales **31.194 adquisiciones** tienen inicio estimado en el cierre de año en adelante.

---

## Competencia por Modalidad — Top 10 por Volumen (2026)

Tabla en CSV: [`modalidades-2026.csv`](./modalidades-2026.csv) *(Top 10 modalidades por volumen, que concentran 888.541 de los 890.783 procesos de 2026 y 59.160 de los 59.865 procesos con ofertas registradas). El «—» en la tabla (y `0` en el CSV) en Contratación régimen especial y Contratación directa indica que sus procesos con ofertas registradas se reportan en las filas «(con ofertas)» (4.872 y 3.734 respectivamente), no que esas modalidades no reciban ofertas.*

| Modalidad | Procesos 2026 | Con ofertas (>0) | Único oferente | % Único oferente | Promedio oferentes |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Contratación régimen especial | 461.914 | — | — | — | — |
| Contratación directa | 328.526 | — | — | — | — |
| Mínima cuantía | 34.121 | 28.842 | 12.508 | 43,4% | 3,19 |
| Selección Abreviada de Menor Cuantía | 21.999 | 6.414 | 3.604 | 56,2% | 2,87 |
| Solicitud de información a los Proveedores | 16.843 | 9.619 | 3.625 | 37,7% | 2,53 |
| Selección abreviada subasta inversa | 9.760 | 3.715 | 1.651 | 44,4% | 4,40 |
| Contratación régimen especial (con ofertas) | 5.871 | 4.872 | 3.276 | 67,2% | 1,98 |
| Contratación Directa (con ofertas) | 4.229 | 3.734 | 3.674 | 98,4% | 1,05 |
| Concurso de méritos abierto | 3.207 | 1.278 | 500 | 39,1% | 11,75 |
| Licitación pública | 2.071 | 686 | 345 | 50,3% | 4,31 |

---

## Radiografía Regional — Top 12 Departamentos (2026)

Tabla en CSV: [`departamentos-2026.csv`](./departamentos-2026.csv) *(Top 12 departamentos por volumen de procesos en 2026)* y consulta viva por territorio en **[Licitaciones por Departamento](https://licitup.co/licitaciones)** y **[Directorio de Entidades](https://licitup.co/entidades)**.

| Departamento | Procesos 2026 | Cuantía (Billones COP) | % Sin UNSPSC | % Único oferente | Prom. oferentes |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Distrito Capital de Bogotá | 140.811 | 86,63 | 34,8% | 29,2% | 5,22 |
| Antioquia | 109.944 | 26,51 | 32,4% | 58,0% | 2,69 |
| Valle del Cauca | 75.236 | 8,81 | 41,5% | 54,4% | 2,71 |
| Cundinamarca | 44.691 | 4,84 | 31,7% | 44,6% | 3,24 |
| Santander | 39.279 | 6,17 | 36,6% | 52,0% | 2,59 |
| Magdalena | 35.022 | 2,63 | 35,5% | 46,3% | 3,02 |
| Nariño | 30.515 | 2,38 | 32,4% | 32,5% | 4,55 |
| Bolívar | 29.746 | 4,65 | 40,4% | 46,4% | 3,92 |
| Norte de Santander | 26.787 | 5,70 | 42,4% | 58,9% | 2,05 |
| Boyacá | 26.768 | 2,81 | 42,7% | 67,6% | 2,00 |
| Atlántico | 24.693 | 5,76 | 36,1% | 46,1% | 3,18 |
| Tolima | 22.717 | 2,44 | 39,4% | 44,6% | 3,24 |

---

## Metodología y Reproducibilidad
- **Origen de datos:** Réplica incremental diaria contra la API SODA de `datos.gov.co` (Agencia Nacional de Contratación Pública — Colombia Compra Eficiente).
- **Cota de valores atípicos de digitación:** Para las sumatorias monetarias se excluyeron registros con cuantías individuales superiores a COP 5 billones producto de errores conocidos de digitación de entidades en SECOP II.
- **Consulta pública gratuita:** Puedes explorar procesos abiertos, historial de precios adjudicados y pliegos resumidos con IA en **[https://licitup.co](https://licitup.co)**.

## Licencia
Datos agregados bajo **CC BY 4.0** (citar como *LicitUp — Radiografía SECOP II 2026, https://licitup.co*).
