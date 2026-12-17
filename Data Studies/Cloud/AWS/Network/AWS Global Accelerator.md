---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-23
tiempo-repaso: 10min
prioridad: alta
---

# AWS Global Accelerator

> [!abstract] Objetivo
> Entender qué hace **AWS Global Accelerator** (**2 direcciones IP Anycast estáticas** sobre la red global privada de AWS) y cómo diferenciarlo de **Amazon CloudFront** y **Amazon Route 53** (*Q51*).

---

## ⚙️ ¿Qué es AWS Global Accelerator?

- Servicio de red que mejora el rendimiento y la disponibilidad de aplicaciones globales enrutando el tráfico de los usuarios a través de la **red global privada de AWS** (en lugar del Internet público lleno de saltos).
- Proporciona **dos direcciones IP Anycast estáticas** que actúan como **punto de entrada fijo** hacia endpoints (ALB, NLB, EC2, Elastic IPs) en **una o varias Regiones de AWS**.
- Ofrece **failover automático instantáneo** entre regiones sanas sin depender de la caché DNS del cliente.
- Funciona con tráfico **TCP y UDP** (ideal para gaming, VoIP, IoT, finanzas o apps no cacheables que requieren IP fija).

---

## ⚠️ No confundir: Global Accelerator vs. CloudFront vs. Route 53

| Servicio | Qué hace | Protocolo / Tráfico | Palabra clave del examen |
| :--- | :--- | :--- | :--- |
| **AWS Global Accelerator** | Da **2 IPs Anycast estáticas** como punto de entrada fijo y lleva el tráfico por la red privada de AWS hasta tu Región más cercana. | TCP / UDP (tráfico dinámico/no cacheable) | **"static Anycast IP addresses"**, **"fixed entry point across Regions"**, tráfico no HTTP (gaming/VoIP) |
| **[[Amazon CloudFront]]** | **CDN**: **cachea** contenido (web, imágenes, vídeo) en Edge Locations cerca del usuario. | HTTP / HTTPS (contenido cacheable y dinámico) | **"Content Delivery Network (CDN)"**, **"cache content at edge locations"**, vídeo/web estático |
| **[[Amazon Route 53]]** | **DNS gestionado**: traduce nombres de dominio (`ejemplo.com`) a IPs y enruta por políticas DNS (latencia, geolocalización, failover). | DNS | **"DNS service"**, **"register domain names"**, **"translate domain names to IP addresses"** |

---

## 🎴 Flashcards

¿Qué servicio de AWS proporciona direcciones IP Anycast estáticas que actúan como punto de entrada fijo hacia endpoints en una o más Regiones?::AWS Global Accelerator, que además enruta el tráfico a través de la red global privada de AWS. #aws #clf-c02 #card

¿Cuál es la diferencia clave entre AWS Global Accelerator y Amazon CloudFront?::CloudFront es una CDN que cachea contenido HTTP/HTTPS en Edge Locations; Global Accelerator NO cachea contenido, sino que ofrece 2 IPs Anycast estáticas y acelera tráfico TCP/UDP hacia tus endpoints regionales por la red privada de AWS. #aws #clf-c02 #card

¿Por qué AWS Global Accelerator no es lo mismo que Amazon Route 53?::Route 53 es un servicio DNS (resuelve nombres de dominio y depende de cachés DNS/TTL); Global Accelerator ofrece 2 IPs Anycast estáticas fijas con failover inmediato a nivel de red. #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **¿Qué servicio de AWS proporciona direcciones IP Anycast estáticas que sirven como punto de entrada fijo para endpoints de aplicaciones en una o más Regiones de AWS?**
   - A) Elastic Load Balancing
   - B) Amazon CloudFront
   - C) AWS Global Accelerator
   - D) Amazon Route 53

> [!success]- Ver respuesta
> **C.** Siempre que veas **"static Anycast IP addresses"** o **"fixed entry point across one or more Regions"**, es **AWS Global Accelerator**.

---

## 🔗 Conexiones
- [[Amazon CloudFront]]
- [[Amazon Route 53]]
- [[Infraestructura Global (Regiones, AZs y Edge Locations)]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
