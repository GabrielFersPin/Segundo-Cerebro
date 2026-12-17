---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-18
tiempo-repaso: 20min
prioridad: alta
---

# AWS CAF, Estrategias de Migración (7 Rs) y Disaster Recovery

> [!abstract] Objetivo
> Dominar el **AWS Cloud Adoption Framework (CAF)** (6 perspectivas y 4 beneficios), las **7 Rs de migración** y las **4 estrategias de Disaster Recovery (DR)**, que agruparon 6 fallos en el primer simulacro CLF-C02.

---

## 🧭 1. AWS Cloud Adoption Framework (AWS CAF)

Marco de AWS para ayudar a las organizaciones a planificar y priorizar su **transformación hacia la nube** (personas, procesos y tecnología).

### Las 6 Perspectivas del AWS CAF
Se dividen en **3 de Negocio** y **3 Técnicas**:

| Grupo | Perspectiva | Enfoque principal |
| :--- | :--- | :--- |
| **Negocio** | **Business** | Estrategia de negocio, casos de uso, ROI y transformación digital |
| **Negocio** | **People** | Cultura, capacitación (skills), gestión del cambio y liderazgo |
| **Negocio** | **Governance** | Gestión de riesgos, finanzas (FinOps), cumplimiento y portafolio |
| **Técnica** | **Platform** | Arquitectura de plataforma, datos y modernización de apps |
| **Técnica** | **Security** | Confidencialidad, integridad y disponibilidad de datos/cargas |
| **Técnica** | **Operations** | Operar y mantener servicios cloud cumpliendo SLAs |

### Los 4 Beneficios de negocio del AWS CAF
1. **Reduced business risk** (reducción del riesgo de negocio: mayor fiabilidad, rendimiento y seguridad).
2. **Improved ESG performance** (mejor desempeño ambiental, social y de gobernanza / menor huella de carbono).
3. **Increased revenue** (mayores ingresos al lanzar productos más rápido).
4. **Increased operational efficiency** (mayor eficiencia operativa y productividad).

> [!warning] Trampa clásica de examen: AWS CAF vs. Well-Architected Framework
> - **AWS CAF** = **6 Perspectivas** → guía **organizacional/estratégica** para *adoptar y transformar* la empresa hacia la nube.
> - **[[Well-Architected Framework]]** = **6 Pilares** → guía **técnica/arquitectónica** para *diseñar y evaluar cargas de trabajo* en AWS.
> - Además, desconfía siempre de opciones absolutas como *"cumplimiento inmediato de todas las regulaciones"* o *"eliminación total de vulnerabilidades"*: AWS **nunca** promete eso.

---

## 🚀 2. Las 7 Estrategias de Migración (7 Rs)

| Estrategia | Apodo / Idea clave | Cuándo se usa en el examen |
| :--- | :--- | :--- |
| **1. Rehost** | **Lift-and-shift** | Mover servidores/apps "tal cual" a AWS (ej. a EC2) sin modificar código ni arquitectura. Rápido. |
| **2. Replatform** | **Lift, tinker, and shift** | Migrar haciendo optimizaciones puntuales en la nube sin cambiar la arquitectura central (ej. mover BD self-managed a **RDS** sin reescribir la app). |
| **3. Refactor / Re-architect** | **Reescribir / Modernizar** | Rediseñar la aplicación para aprovechar capacidades cloud-native (ej. microservicios, serverless, **cambiar motor de base de datos** o arquitectura). |
| **4. Repurchase** | **Drop and shop (SaaS)** | Reemplazar una aplicación propia/legacy por un producto comercial **SaaS** (ej. CRM local → Salesforce). |
| **5. Relocate** | **Mover a nivel hipervisor** | Mover infraestructura virtualizada (ej. VMware Cloud on AWS o Kubernetes) sin comprar hardware ni reescribir apps. |
| **6. Retain** | **Mantener on-prem (Revisit)** | **No migrar todavía** (ej. por dependencias de compliance sin resolver, latencia crítica o software que se retirará pronto). |
| **7. Retire** | **Apagar / Descomisionar** | Eliminar servidores o aplicaciones que **ya no se usan** para ahorrar costes y reducir el alcance de migración. |

> [!tip] Regla mnemotécnica rápida para no inventar Rs
> Las 7 Rs oficiales son: **Rehost, Replatform, Refactor, Repurchase, Relocate, Retain, Retire**.
> Palabras como *Redistribute*, *Revalidate* o *Reconfigure* **NO existen** en las 7 Rs.

---

## 🛡️ 3. Estrategias de Disaster Recovery (DR)

Ordenadas de **menor coste y mayor tiempo de recuperación (RTO/RPO más altos)** a **mayor coste y recuperación casi instantánea**:

| Estrategia | Cómo funciona | Coste | Tiempo de recuperación (RTO) |
| :--- | :--- | :---: | :---: |
| **1. Backup & Restore** | Solo guardas backups (ej. en S3). Si hay desastre, aprovisionas la infraestructura desde cero y restauras datos. **No hay nada corriendo en espera.** | 💲 Muy bajo | 🐢 El más largo (horas) |
| **2. Pilot Light** | Solo la capa crítica de datos (BD) está replicada/encendida en modo mínimo; el cómputo está apagado hasta el fallo. | 💲💲 Bajo-Medio | 🚶 Decenas de minutos |
| **3. Warm Standby** | Una versión a escala reducida pero **completamente funcional** corre siempre en la región secundaria; se escala al fallar. | 💲💲💲 Medio-Alto | 🏃 Minutos |
| **4. Multi-site Active-Active** | La app corre a **escala completa en dos o más regiones simultáneamente**, sirviendo tráfico real en ambas. | 💲💲💲💲 Muy alto | ⚡ Casi cero (tiempo real) |

---

## 🎴 Flashcards

¿Qué diferencia hay entre AWS CAF y AWS Well-Architected Framework?::AWS CAF tiene 6 perspectivas enfocadas en la transformación organizacional para adoptar la nube; Well-Architected tiene 6 pilares técnicos para diseñar y operar arquitecturas en AWS. #aws #clf-c02 #card

¿Cuáles son las 6 perspectivas del AWS CAF?::Business, People, Governance (negocio) y Platform, Security, Operations (técnicas). #aws #clf-c02 #card

¿Cuáles son los 4 beneficios de adopción cloud según el AWS CAF?::Reduced business risk, improved ESG performance, increased revenue e increased operational efficiency. #aws #clf-c02 #card

¿Cuáles son las 7 Rs de migración de AWS?::Rehost, Replatform, Refactor, Repurchase, Relocate, Retain y Retire. #aws #clf-c02 #card

En las 7 Rs, ¿qué estrategia corresponde a lift-and-shift, a pasar a SaaS, a apagar servidores sin uso y a no migrar por compliance?::Lift-and-shift = Rehost; SaaS = Repurchase; servidores sin uso = Retire; no migrar aún por compliance = Retain. #aws #clf-c02 #card

¿Qué estrategia de Disaster Recovery tiene el menor coste y el mayor tiempo de recuperación (RTO) y por qué?::Backup and Restore, porque no mantiene infraestructura en espera (standby) en la ubicación secundaria; todo se aprovisiona y restaura tras el desastre. #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **Una empresa tiene aplicaciones que no puede migrar aún por dependencias de compliance sin resolver, y 150 servidores antiguos que ya nadie usa. ¿Qué dos estrategias aplica?**
   - A) Relocate y Rehost
   - B) Retain y Retire
   - C) Repurchase y Refactor

> [!success]- Ver respuesta
> **B.** **Retain** = mantener on-premises por dependencias/compliance sin resolver; **Retire** = descomisionar/apagar servidores en desuso.

2. **¿Qué estrategia de DR ofrece el menor coste continuo a cambio del mayor tiempo de recuperación (RTO) al no mantener servidores en standby?**
   - A) Multi-site active-active
   - B) Warm standby
   - C) Pilot light
   - D) Backup and restore

> [!success]- Ver respuesta
> **D.** Backup and restore no mantiene infraestructura corriendo en la región secundaria, por lo que cuesta lo mínimo pero tarda más en recuperarse.

3. **¿Qué marco de AWS agrupa su guía en seis perspectivas (Business, People, Governance, Platform, Security, Operations)?**
   - A) AWS Well-Architected Framework
   - B) AWS Cloud Adoption Framework (AWS CAF)
   - C) AWS Shared Responsibility Model

> [!success]- Ver respuesta
> **B.** 6 **perspectivas** = AWS CAF. (6 **pilares** = Well-Architected Framework).

---

## 🔗 Conexiones
- [[Well-Architected Framework]]
- [[AWS Database Migration Service]]
- [[AWS Schema Conversion Tool]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
