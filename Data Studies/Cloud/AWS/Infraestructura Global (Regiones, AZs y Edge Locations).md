---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-17
tiempo-repaso: 15min
prioridad: alta
---

# Infraestructura Global de AWS (Regiones, AZs y Edge Locations)

> [!abstract] Objetivo
> Distinguir con precisión qué es una **Región**, una **Zona de Disponibilidad (AZ)** y una **Edge Location**, y qué problema arquitectónico resuelve cada una en el examen AWS Cloud Practitioner (CLF-C02).

---

## ⚙️ Conceptos Clave

### 🌍 Región de AWS (AWS Region)
- Área geográfica física separada en el mundo (ej. `eu-west-1` Irlanda, `us-east-1` Virginia).
- Cada Región contiene **múltiples Zonas de Disponibilidad aisladas** (normalmente 3 o más).
- **Factores para elegir una Región** (muy preguntado):
  1. **Compliance / residencia de datos** (leyes locales).
  2. **Proximidad a los usuarios** (menor latencia).
  3. **Servicios disponibles** (no todos los servicios están en todas las regiones desde el día 1).
  4. **Precios** (varían por región).

### 🏢 Zona de Disponibilidad (Availability Zone — AZ)
- Uno o más **centros de datos físicos discretos** dentro de una Región, con **energía, refrigeración y red independientes**.
- Están separadas físicamente (para que un desastre local no tumbe a dos a la vez), pero conectadas entre sí mediante fibra privada de **muy baja latencia**.
- **¿Para qué sirven múltiples AZs?**
  - Construir arquitecturas **resilientes y de alta disponibilidad (High Availability)**.
  - **Eliminar puntos únicos de fallo (Single Point of Failure - SPOF)**.
- **Lo que NO hacen las AZs:**
  - ❌ NO dan alcance global ni baja latencia cross-region (para eso necesitas múltiples Regiones o Edge Locations).
  - ❌ NO reducen el coste total (desplegar en varias AZs suele costar más que en una sola AZ).
  - ❌ NO aumentan la capacidad de almacenamiento disponible en la región.

### ⚡ Edge Locations (Ubicaciones de Borde)
- Puntos de infraestructura **independientes de las Regiones y AZs**, distribuidos en **cientos de ciudades de todo el mundo** (hay muchas más Edge Locations que Regiones/AZs).
- Se usan principalmente con **[[Amazon CloudFront]]** (CDN) y **[[Amazon Route 53]]** para cachear contenido cerca del usuario final y entregar datos/vídeo con **mínima latencia global**.
- También existen **Regional Edge Caches** (cachés intermedias más grandes entre las Edge Locations y tu origen).

---

## ⚠️ No confundir en el examen

| Concepto | Dónde vive | Problema que resuelve | Trampa típica |
| :--- | :--- | :--- | :--- |
| **Región** | Área geográfica | Compliance, cercanía regional, aislamiento geográfico | Creer que replicar datos entre regiones es automático (tú lo configuras) |
| **Availability Zone (AZ)** | **Dentro de una Región** | **Alta disponibilidad, resiliencia, evitar SPOF** | Creer que sirve para "alcance global" o "baja latencia cross-region" |
| **Edge Location** | **En cientos de ciudades globales** (fuera de AZs) | **Entrega global con baja latencia** (caché CDN) | Creer que las Edge Locations están *dentro* de las AZs o viceversa |

> [!warning] Regla de oro CLF-C02
> - **Multi-AZ** = Alta disponibilidad / Tolerancia a fallos / Sin SPOF *(dentro de una Región)*.
> - **Multi-Region** o **Edge Locations (CloudFront)** = Alcance global / Baja latencia para usuarios en otros continentes.

---

## 🎴 Flashcards

¿Por qué cada Región de AWS contiene múltiples Availability Zones (AZs)?::Para permitir construir arquitecturas resilientes, altamente disponibles y sin puntos únicos de fallo (SPOF), ya que cada AZ tiene energía, refrigeración y red independientes. #aws #clf-c02 #card

¿Qué relación existe entre Availability Zones y Edge Locations?::Una AZ es una ubicación aislada dentro de una Región de AWS, mientras que las Edge Locations son puntos independientes repartidos en cientos de ciudades de todo el mundo para servir contenido con baja latencia. #aws #clf-c02 #card

¿Desplegar instancias EC2 en múltiples AZs reduce costes o da baja latencia global?::No. Aumenta la disponibilidad y evita un punto único de fallo (SPOF), pero no reduce costes ni proporciona alcance global cross-region. #aws #clf-c02 #card

¿Qué 4 factores determinan la elección de una Región de AWS?::Cumplimiento normativo (compliance), proximidad a usuarios (latencia), disponibilidad de servicios y costes. #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **¿Cuáles son DOS ventajas de desplegar instancias EC2 en múltiples Availability Zones?**
   - A) Reducir el coste operativo
   - B) Aumentar la disponibilidad de la aplicación
   - C) Servir a usuarios de otras regiones con baja latencia
   - D) Evitar un punto único de fallo (SPOF)

> [!success]- Ver respuesta
> **B y D.** Multi-AZ protege frente a fallos de un centro de datos (sin SPOF + mayor disponibilidad). No reduce costes ni sirve para baja latencia cross-region.

2. **¿Cuál afirmación es correcta sobre AZs y Edge Locations?**
   - A) Las Edge Locations se alojan dentro de distintas AZs en todo el mundo.
   - B) Una AZ es una ubicación aislada dentro de una Región, mientras que las Edge Locations están en múltiples ciudades del mundo.
   - C) Las AZs existen dentro de una Edge Location para entregar contenido rápido.

> [!success]- Ver respuesta
> **B.** Las Edge Locations son infraestructura separada repartida en cientos de ciudades globales (usada por CloudFront/Route 53); las AZs viven dentro de una Región.

---

## 🔗 Conexiones
- [[Amazon CloudFront]]
- [[Amazon VPC (Virtual Private Cloud)]]
- [[AWS Global Accelerator]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
