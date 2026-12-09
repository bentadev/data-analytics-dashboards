# 🏥 Dashboard de Gestión de Salud (OSPeCon)

**Herramienta:** Looker Studio · **Motor:** MySQL · **Tipo:** Proyecto académico · **Datos:** simulados  
**Materia:** Análisis y exploración de datos (IFTS Nº33)

## 🎯 Objetivo
Monitorear **turnos médicos, recetas digitales con QR y afiliados** de una obra social (caso simulado OSPeCon), midiendo la reducción del tiempo de espera y la adopción de canales digitales.

## ❓ Preguntas que responde
- ¿Cuál es el tiempo promedio de espera para turnos y cuánto se redujo frente a la meta?
- ¿Cómo evoluciona el uso de canales digitales (App/Web) frente a la atención presencial?
- ¿Qué sedes y especialidades concentran mayor demanda y demoras?
- ¿Qué porcentaje de recetas se validan por QR y cuáles son los medicamentos más solicitados?
- ¿Cuál es la tasa de ausentismo y cómo crecen las altas de afiliados?

## 🔍 Qué muestra
- 📌 **Visión General:** KPIs principales contra meta, adopción digital y turnos por sede
- 📅 **Turnos y Esperas:** demoras por especialidad, evolución mensual y espera por canal
- 🏥 **Sedes y Médicos:** carga operativa por centro de atención y estado de turnos
- 💊 **Recetas y Medicamentos:** top 10 medicamentos, tiempos de retiro y validación QR
- 👥 **Afiliados y Ausentismo:** tasa de ausentismo, altas históricas y distribución por empresa

## 🗄️ Datos
Data Warehouse dimensional (**Metodología Kimball**) en **MySQL** con datos simulados.

## 🔗 Ver el dashboard y proyecto completo
- 📂 [Repositorio dedicado (SQL, diagramas y documentación)](https://github.com/bentadev/ospecon-healthcare-bi-dashboard)
- 🌐 [Abrir en Looker Studio](https://google.com)
- 📄 [PDF del dashboard](./dashboard.pdf)
