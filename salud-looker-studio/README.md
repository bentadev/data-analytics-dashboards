# 🏥 OSPeCon – Tablero de Control para la Gestión de Salud

![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Data Warehouse](https://img.shields.io/badge/Data%20Warehouse-6B7280?logo=databricks&logoColor=white)

Tablero interactivo en **Looker Studio** respaldado por consultas **SQL (MySQL)** y un **Modelo Dimensional (Data Warehouse)** diseñado bajo metodología Kimball para el seguimiento operativo de centros de atención médica, turnos, recetas digitales y afiliados.

Proyecto académico grupal desarrollado para la materia **Análisis y Exploración de Datos** de la Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial (**IFTS Nº33**).

---

## 🎯 Objetivo del Proyecto

Transformar una base de datos transaccional normalizada en un modelo analítico eficiente que permita monitorear el cumplimiento de metas operativas de la obra social (simulando el caso de **OSPeCon**):
* **Meta Turnos:** Reducir en un **40%** el tiempo de espera promedio inicial (de 30,0 días a menos de 18 días).
* **Meta Recetas:** Digitalizar el **100%** de las recetas emitidas mediante validación por código QR.

---

## 🏗️ Arquitectura y Modelado de Datos (Metodología Kimball)

Para optimizar las consultas analíticas sin sobrecargar el sistema transaccional, se diseñó un esquema de **Constelación de Hechos** con dimensiones conformadas:

* **Tablas de Hechos (`FACT`):**
  * `FACT_TURNOS`: Granularidad por turno solicitado (métricas: `cantidad_turnos`, `dias_espera`).
  * `FACT_DETALLE_RECETA`: Granularidad por medicamento recetado (métricas: `cantidad_medicamento`, `dias_validacion_retiro`, `es_validada_qr`).
* **Dimensiones Conformadas (`DIM`):** `DIM_FECHA`, `DIM_AFILIADOS`, `DIM_MEDICOS`, `DIM_CENTRO_ATENCION`, `DIM_ESTADO` y `DIM_CANAL`.

*(Nota: Se aplicaron criterios de protección de datos personales en cumplimiento con la Ley N° 25.326, omitiendo información sensible en las dimensiones).*

---

## 📊 Estructura del Dashboard (5 Páginas)

1. **Visión General:** Resumen ejecutivo de KPIs principales, evolución de adopción digital y distribución geográfica de turnos (6 sedes en el país).
2. **Turnos y Esperas:** Análisis de demoras por rango semanal, volumen por día de la semana y canales de solicitud (App móvil, Web, Telefónico, Presencial).
3. **Sedes y Médicos:** Carga operativa por centro de atención, especialidades y tiempos de espera por área médica.
4. **Recetas y Medicamentos:** Control de emisión de recetas, tasa de validación QR y medicamentos más solicitados.
5. **Afiliados y Ausentismo:** Altas de nuevos afiliados por empresa empleadora y tasas de asistencia, cancelación y ausentismo.

---

## 💡 Principales Hallazgos e Indicadores

* **Reducción de espera superada:** El tiempo promedio de espera bajó de 30,0 a **14,45 días**, logrando una **reducción real del 51,83%** (superando la meta del 40%).
* **Adopción digital en crecimiento:** El uso de canales digitales para sacar turnos creció del **23,33%** en febrero al **85,0%** en octubre.
* **Digitalización de recetas:** Se alcanzó un **85,81%** de recetas validadas mediante QR sobre el total emitido (liderado por Oftalmología con un 96%).
* **Concentración de demanda:** La sede de **CABA** concentra el mayor volumen operativo (588 turnos), y los **lunes** representan el día pico de atención semanal.

---

## 🔗 Ver el dashboard

- 🌐 [Abrir en Looker Studio](https://datastudio.google.com/reporting/436d9771-f5bd-4a58-85e5-0e81d2ac7f9f)
- 📄 [PDF del dashboard](./dashboard.pdf)

---

## ⚠️ Nota sobre los Datos

Los datos utilizados corresponden a un **escenario simulado con fines estrictamente académicos**. No contienen información real ni confidencial de afiliados o instituciones de salud.
