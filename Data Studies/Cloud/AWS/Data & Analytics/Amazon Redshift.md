---
created: 2026-09-04
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: creciendo
nivel-comprension: parcial
proxima-revision: 2026-12-25
ultima-revision: 2026-09-04
veces-revisado: 0
tiempo-repaso: 10min
resultado-repaso: ""
intervalo-dias: 7
prioridad: alta
innerlevel_card_id: "obsidian-area-data-analytics-2026-11-30"
innerlevel_last_sync: 2026-11-30
---

# Amazon Redshift

> [!info] Contexto captura
> **Fecha**: 2026-09-04 14:45
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> Amazon Redshift es un servicio de data warehouse administrado de AWS, diseñado para analizar grandes volúmenes de datos mediante SQL.


### 🎯 Detalles / Contenido

<!-- Captura rápida del contenido sin preocuparte por formato perfecto -->

Se utiliza para:

- Consultar terabytes o petabytes de información.
- Combinar datos de distintas fuentes.
- Ejecutar informes y análisis complejos.
- Alimentar dashboards de herramientas como QuickSight.
- Crear procesos de inteligencia empresarial y analítica histórica.

A diferencia de Athena y RDS *(Clave Examen CLF-C02 — Q54)*:

- **Amazon Redshift (Data Warehouse / OLAP):** almacenamiento columnar gestionado para **data warehousing** y consultas analíticas SQL complejas sobre terabytes o petabytes.
- **[[Amazon RDS]] / [[Amazon Aurora]] (OLTP):** bases de datos relacionales para transacciones operativas del día a día (pedidos, usuarios), **NO** son data warehouses.
- **[[Amazon Athena]]:** consultas SQL serverless directamente sobre archivos en S3 pagando por datos escaneados.


---

## 🔑 Keywords / Conceptos clave

`AWS`, `Redshift`, `SQL`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después

---

## 🎴 Flashcards

¿Qué servicio de AWS está diseñado específicamente para Data Warehousing en la nube?::Amazon Redshift, un servicio de data warehouse gestionado para ejecutar consultas analíticas SQL complejas a escala de petabytes (OLAP). #aws #redshift #clf-c02 #card

¿Por qué NO elegir Amazon RDS cuando el enunciado pide un Data Warehouse?::Porque RDS está optimizado para cargas transaccionales (OLTP), mientras que Amazon Redshift está optimizado para Data Warehousing y analítica masiva (OLAP). #aws #redshift #clf-c02 #card

## 🧪 Autoevaluación rápida (CLF-C02)

1. **¿Qué servicio proporciona a un usuario la capacidad de hacer data warehousing en la nube de AWS?**
   - A) Amazon VPC
   - B) Amazon Redshift
   - C) Amazon EFS
   - D) Amazon RDS

> [!success]- Ver respuesta
> **B.** **Data warehouse** en AWS siempre equivale a **Amazon Redshift**.

> 💡 **Formato recomendado**:
> - Inline: `¿Pregunta?::Respuesta #tags`
> - Reversa: `Término:::Definición #tags`
> - Cloze: `Texto con ==palabra== oculta`
---

## ❓ Preguntas / Dudas pendientes

- [ ]
- [ ]

---

## 🧩 Conexiones potenciales

<!-- ¿Con qué otros temas se relaciona? Escribe rápido, ya harás los links después -->

-
-

---

## ✅ Checklist procesamiento

- [ ] Revisar y expandir contenido
- [ ] Crear flashcards si es necesario
- [ ] Hacer ejercicios relacionados
- [ ] Conectar con otras notas ([[]])
- [ ] Actualizar nivel de comprensión
- [ ] Mover a vault definitivo / Cambiar status a 🌿

---

## 💭 Notas adicionales / Ideas rápidas

<!-- Zona libre para cualquier cosa que quieras capturar rápido -->




---

## 📋 Metadata resumen

| Campo | Valor |
|-------|-------|
| Capturado | 2026-09-04 14:45 |
| Área/Tema | `= this.area` |
| Estado | `= this.status` |
| Prioridad | `= this.prioridad` |
| Revisión | `= this.proxima-revision` |
| Nivel de comprensión | `= this.nivel-comprension` |

---

#pendiente-procesar #captura-rapida


## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con una alternativa
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[ ]] — Se relaciona porque...
