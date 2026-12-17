---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-22
tiempo-repaso: 15min
prioridad: alta
---

# Elastic Load Balancing (ELB) y AWS Elastic Beanstalk

> [!abstract] Objetivo
> Conocer los **4 tipos oficiales de balanceadores de Elastic Load Balancing (ELB)** y dominar el papel de **AWS Elastic Beanstalk** junto a **AWS CloudFormation** para acelerar el despliegue de aplicaciones (*Q32, Q63*).

---

## ⚖️ 1. Elastic Load Balancing (ELB)

**Elastic Load Balancing (ELB)** distribuye automáticamente el tráfico entrante entre múltiples destinos (instancias EC2, contenedores, IPs, funciones Lambda) en una o varias **Availability Zones**, aumentando la disponibilidad y tolerancia a fallos.

### Los 4 tipos oficiales de ELB (¡memorizar los nombres exactos!)

| Tipo de ELB | Capa OSI | Protocolos | Caso de uso principal |
| :--- | :---: | :--- | :--- |
| **Application Load Balancer (ALB)** | Capa 7 (Aplicación) | HTTP / HTTPS | Aplicaciones web modernas, microservicios, contenedores, enrutamiento basado en ruta/host (ej. `/api`, `/img`). |
| **Network Load Balancer (NLB)** | Capa 4 (Transporte) | TCP / UDP / TLS | Rendimiento extremo, millones de peticiones/seg, latencia ultrabaja e IP estática por AZ. |
| **Gateway Load Balancer (GWLB)** | Capa 3 (Red) | IP (GENEVE) | Desplegar y escalar appliances virtuales de red/seguridad de terceros (firewalls, IDS/IPS). |
| **Classic Load Balancer (CLB)** | Capa 4 y 7 (Legacy) | HTTP / HTTPS / TCP | Generación anterior (aún aparece como respuesta oficial en preguntas de CLF-C02 sobre tipos de ELB). |

> [!warning] Trampa de examen (Q32)
> En preguntas de *"¿Qué tipos de balanceadores existen en ELB?"*, solo son válidos los nombres oficiales (**Application**, **Network**, **Gateway**, **Classic**). Descarta nombres inventados como *"Public load balancers with Application Auto Scaling"* o productos de terceros como *"F5 Big-IP"*.

---

## 🌱 2. AWS Elastic Beanstalk (PaaS) vs. AWS CloudFormation (IaC)

Ambos son **herramientas de automatización de AWS que reducen el time-to-market** y ayudan a desplegar aplicaciones más rápido *(Q63)*, pero funcionan a niveles distintos:

| Característica | **AWS Elastic Beanstalk** | **[[AWS CloudFormation]]** |
| :--- | :--- | :--- |
| **Nivel de abstracción** | **PaaS (Platform as a Service)**: solo **subes tu código** y AWS gestiona automáticamente EC2, ELB, Auto Scaling, monitorización y despliegues. | **IaC (Infrastructure as Code)**: escribes plantillas **YAML/JSON** declarativas para aprovisionar *cualquier* recurso AWS de forma repetible y versionada. |
| **Ideal para...** | Desarrolladores que quieren desplegar una web/API (Java, Python, Node.js, .NET, Docker) **rápido sin gestionar infraestructura**. | Equipos DevOps/arquitectos que necesitan **control total y replicabilidad** de toda la infraestructura como código. |
| **Coste** | El servicio Beanstalk es **gratuito** (solo pagas los recursos subyacentes como EC2/RDS). | El servicio CloudFormation es **gratuito** (solo pagas los recursos creados). |

> [!warning] No confundir con AWS Migration Hub (Q63)
> **AWS Migration Hub** sirve para *rastrear el progreso de migraciones* de servidores on-premises hacia AWS, **no** es una herramienta de automatización para desplegar aplicaciones más rápido.

---

## 🎴 Flashcards

¿Cuáles son los 4 tipos oficiales de balanceadores en Elastic Load Balancing (ELB)?::Application Load Balancer (ALB, Capa 7), Network Load Balancer (NLB, Capa 4), Gateway Load Balancer (GWLB, Capa 3) y Classic Load Balancer (legacy). #aws #clf-c02 #card

¿Qué diferencia hay entre Application Load Balancer (ALB) y Network Load Balancer (NLB)?::ALB opera en Capa 7 (HTTP/HTTPS, enrutamiento inteligente por ruta/host); NLB opera en Capa 4 (TCP/UDP) para rendimiento extremo y latencia ultrabaja. #aws #clf-c02 #card

¿Qué hace AWS Elastic Beanstalk?::Es un servicio PaaS que abstrae la infraestructura para que los desarrolladores desplieguen aplicaciones web subiendo solo su código, mientras AWS gestiona aprovisionamiento, balanceo de carga, autoescalado y monitorización. #aws #clf-c02 #card

¿Qué DOS herramientas de automatización de AWS aceleran el despliegue de aplicaciones y reducen el time-to-market?::AWS Elastic Beanstalk (subir código sin gestionar infraestructura) y AWS CloudFormation (Infraestructura como Código con plantillas versionables). #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **¿Cuáles DOS son tipos de balanceadores disponibles en Elastic Load Balancing (ELB)?**
   - A) Application Load Balancers
   - B) F5 Big-IP Load Balancers
   - C) Public load balancers with Application Auto Scaling
   - D) Classic Load Balancers

> [!success]- Ver respuesta
> **A y D.** Los 4 tipos oficiales de ELB son Application, Network, Gateway y Classic.

2. **Una empresa de desarrollo quiere reducir el time-to-market desplegando sus aplicaciones más rápido mediante automatización en AWS. ¿Qué DOS herramientas debe elegir?**
   - A) AWS Elastic Beanstalk
   - B) AWS Migration Hub
   - C) AWS CloudFormation
   - D) Amazon Macie

> [!success]- Ver respuesta
> **A y C.** **Elastic Beanstalk** (despliegue gestionado subiendo código) y **CloudFormation** (plantillas IaC automatizadas).

---

## 🔗 Conexiones
- [[AWS CloudFormation]]
- [[Amazon EC2 (Elastic Compute Cloud)]]
- [[Infraestructura Global (Regiones, AZs y Edge Locations)]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
