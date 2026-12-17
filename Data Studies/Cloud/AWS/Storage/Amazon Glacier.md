---
created: 2026-08-20
modified: 2026-12-17
area: Cloud
tipo_nota: captura_rapida
status: creciendo
nivel-comprension: parcial
proxima-revision: 2026-12-25
tiempo-repaso: 5min
prioridad: media
innerlevel_card_id: obsidian-area-cloud-2026-12-10
innerlevel_last_sync: 2026-12-10
---

# Amazon Glacier

> [!info] Contexto captura
> **Fecha**: 2026-08-20 13:45
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> Amazon Glacier es un servicio de almacenamiento en la nube para archivo (data archiving) pensado para guardar datos que rara vez se acceden.


### 🎯 Detalles / Contenido

Características típicas:

- muy bajo costo por GB (comparado con almacenamiento “caliente”),
- ideal para backups, archivos, cumplimiento y retención a largo plazo,
- recuperación puede ser más lenta (no está pensado para acceso frecuente).

> [!warning] Casos de uso exactos en el examen CLF-C02 *(Fallo Q33)*
> - ✅ **Sí sirve para:** **Active archives** (archivos retenidos por compliance o referencia histórica) y **Long-term analytic data** (datos analíticos a largo plazo guardados para futuros análisis).
> - ❌ **NO sirve para:** datos cacheados (*cached data*), registros activos de bases de datos (*active database records*) ni recursos dinámicos de webs (*dynamic website assets*).

---

## 🔑 Keywords / Conceptos clave

`AWS`, `Databases`, `Glacier`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después

---

## 🎴 Flashcards

¿Qué es Amazon Glacier?::Es un servicio de almacenamiento de archivos y backups en AWS pensado para datos accesados muy raramente. #aws #glacier #storage #card 

¿Para qué tipo de datos se usa Glacier?::Para backups, archivos históricos, cumplimiento y datos de retención a largo plazo que no necesitan acceso frecuente. #aws #glacier#card

¿Por qué Glacier suele ser más barato que un almacenamiento “caliente”?::Porque está optimizado para datos poco accesados y no está pensado para consultas frecuentes ni baja latencia. #aws #glacier#card

¿Cuál es la principal limitación de Glacier?::La recuperación suele ser más lenta que en almacenamiento de acceso frecuente. #aws #glacier#card

¿Glacier está pensado para acceso frecuente o para archivado?::Para archivado y datos de acceso infrecuente. #aws #glacier #card

¿Qué DOS tipos de datos son adecuados para Amazon S3 Glacier en el examen CLF-C02?::Long-term analytic data (datos analíticos a largo plazo) y Active archives (archivos históricos/compliance). No sirve para caché, BD activa ni assets web dinámicos. #aws #glacier #clf-c02 #card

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
| Capturado | 2026-08-20 13:45 |
| Área/Tema | `= this.area` |
| Estado | `= this.status` |
| Prioridad | `= this.prioridad` |
| Revisión | `= this.proxima-revision` |
| Nivel de comprensión | `= this.nivel-comprension` |

---

#pendiente-procesar #captura-rapida


---

## 🚧 Plan de Mejora / Tareas Pendientes

Define las tareas que te ayudarán a subir tu `nivel-comprension` en la próxima revisión. Usa los tags: `#mejora-concepto`, `#mejora-practica`, `#mejora-analogia`.

- [ ] Tarea para aclarar una duda de concepto. Usa #mejora-concepto
- [ ] Tarea para implementar un ejercicio práctico. Usa #mejora-practica
- [ ] Tarea para crear una analogía o diagrama. Usa #mejora-analogia


## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con una alternativa
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[ ]] — Se relaciona porque...
