---
created: 2026-08-14
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: creciendo
nivel-comprension: parcial
proxima-revision: 2026-12-24
ultima-revision: 2026-09-01
veces-revisado: 1
tiempo-repaso: 10min
estado: pendiente
tiempo-estimado: 10min
resultado-repaso: ""
intervalo-dias: 7
prioridad: alta
---

# Amazon CloudFront

> [!info] Contexto captura
> **Fecha**: 2026-08-14 13:15
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> CloudFront is a CDN (Content Delivery Network) like an “in-between” layer that sits between your website/origin server and visitors. It has edge locations around the world, so when someone requests content, CloudFront can serve it from the nearest edge site (or fetch it from your origin only if it’s not cached yet). That makes delivery faster and reduces the load on your origin server


### 🎯 Detalles / Contenido

- **Servicio CDN (Content Delivery Network) global** de AWS: entrega datos, vídeo, aplicaciones y APIs a usuarios de todo el mundo con **baja latencia y altas velocidades** usando **Edge Locations**.
- Se integra de forma nativa con **[[AWS Shield]]** (protección DDoS) y **[[AWS WAF]]** (protección contra SQLi/XSS).

> [!warning] No confundir en el examen (Fallo Q44)
> - **Amazon CloudFront** = **CDN global** que entrega contenido/vídeo/apps desde Edge Locations a usuarios finales con baja latencia.
> - **[[AWS Direct Connect]]** = **conexión física privada dedicada** entre tu centro de datos on-premises y AWS (NO es una CDN).
> - **[[AWS Global Accelerator]]** = **2 IPs Anycast estáticas** sobre la red privada de AWS para tráfico TCP/UDP sin caché.

## 🧪 Autoevaluación rápida (CLF-C02)

1. **¿Qué servicio de AWS es una CDN que entrega de forma segura datos, vídeo y aplicaciones a usuarios globalmente con baja latencia y alta velocidad?**
   - A) AWS CloudFormation
   - B) Amazon CloudFront
   - C) Amazon Pinpoint
   - D) AWS Direct Connect

> [!success]- Ver respuesta
> **B.** **Amazon CloudFront** es la CDN global de AWS basada en Edge Locations. (Direct Connect es enlace privado físico on-prem → AWS).




---

## 🔑 Keywords / Conceptos clave

`AWS`, `CDN`, `CloudFront`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después

---

## 🎴 Flashcards

¿Qué es Amazon CloudFront?::Es una CDN de AWS que entrega contenido desde edge locations cercanas al usuario para reducir latencia y mejorar rendimiento. #aws #cloudfront #cdn

¿Por qué CloudFront mejora la velocidad de una web?::Porque cachea contenido en edge locations cercanas al usuario y evita servir todo desde la origin cada vez. #aws #cloudfront

¿Qué significa que CloudFront use edge locations?::Que hay servidores distribuidos geográficamente para atender peticiones desde la zona más cercana al usuario. #aws #cloudfront

¿Cuándo conviene usar CloudFront?::Cuando tienes contenido estático o dinámico que se entrega a muchos usuarios globalmente, como sitios web, videos o APIs públicas. #aws #cloudfront

¿Qué ventaja tiene respecto a servir contenido directamente desde el origen?::Reduce la carga del backend y mejora la experiencia del usuario al disminuir la latencia. #aws #cloudfront

¿Qué tipo de contenido suele entregarse con CloudFront?::HTML, CSS, JS, imágenes, archivos estáticos, video y contenido protegido o caché. #aws #cloudfront

¿Cuál es el papel del caché en CloudFront?::Guardar copias del contenido para responder peticiones futuras más rápido sin volver al origen. #aws #cloudfront

¿Para qué serviría CloudFront en un escenario real?::Un sitio de e-commerce con clientes en Europa, América y Asia puede servir imágenes y páginas desde el edge más cercano. #aws #cloudfront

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

- [[Cloud Computing]]
-

---

## ✅ Checklist procesamiento

- [ ] Revisar y expandir contenido
- [x] Crear flashcards si es necesario ✅ 2026-09-01
- [ ] Hacer ejercicios relacionados
- [x] Conectar con otras notas ([[]]) ✅ 2026-08-14
- [ ] Actualizar nivel de comprensión
- [ ] Mover a vault definitivo / Cambiar status a 🌿

---

## 💭 Notas adicionales / Ideas rápidas

<!-- Zona libre para cualquier cosa que quieras capturar rápido -->

Es un intermedio entre la backend y el frontend en que puede enviar información mucho más rápido por tener servidores en muchas partes del mundo y conectar directamente con la región del usuario.


---

## 📋 Metadata resumen

| Campo | Valor |
|-------|-------|
| Capturado | 2026-08-14 13:15 |
| Área/Tema | `= this.area` |
| Prioridad | `= this.prioridad` |
| Estado | Captura rápida → Pendiente procesamiento |
| Revisión | `= this.proxima-revision` |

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
