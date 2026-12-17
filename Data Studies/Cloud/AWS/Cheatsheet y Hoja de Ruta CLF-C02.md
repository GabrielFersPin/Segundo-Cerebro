---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: parcial
proxima-revision: 2026-12-26
tiempo-repaso: 20min
prioridad: alta
---

# Cheatsheet y Hoja de Ruta — AWS Cloud Practitioner (CLF-C02)

> [!abstract] Objetivo
> Centro de control generado a partir del **Simulacro 1 (23/65 aciertos — 42 fallos)**. Contiene el **calendario escalonado de 10 días** integrado en tu [[Dashboard_General]] y las **tablas rápidas de palabras clave** para clavar el próximo simulacro por encima del 75–80%.

---

## 📅 Hoja de Ruta Escalonada (Integrada en `Dashboard_General`)

Cada día tu Dashboard te mostrará **2 notas (~20–30 min/día)**. Al terminar cada nota:
1. Haz las **flashcards** y el bloque de **autoevaluación** *sin mirar arriba*.
2. Ejecuta tu plantilla `Actualizar nivel de compreension` (`parcial` → 3 días si fallaste algo; `bien` → 7 días si lo clavaste).

| Día | Fecha | Notas programadas | Fallos que cubren |
| :---: | :---: | :--- | :--- |
| **1** | `2026-12-17` | [[Modelo de Responsabilidad Compartida y Compliance]] + [[Infraestructura Global (Regiones, AZs y Edge Locations)]] | Q4, Q25, Q28, Q39, Q45, Q50, Q52, Q60, Q64 |
| **2** | `2026-12-18` | [[AWS CAF, 7 Rs y Disaster Recovery]] + [[Ventajas y Desventajas de Adoptar la Computación en la Nube]] | Q10, Q19, Q24, Q29, Q42, Q46, Q49, Q59, Q65 |
| **3** | `2026-12-19` | [[Auditoría y Monitorización (CloudTrail, Config, CloudWatch, Health)]] + [[Well-Architected Framework]] | Q14, Q16, Q21, Q24, Q27 |
| **4** | `2026-12-20` | [[Identidad y Cifrado (IAM, MFA, Cognito, KMS, CloudHSM)]] + [[AWS WAF]] | Q18, Q34, Q41, Q43 |
| **5** | `2026-12-21` | [[AWS Billing, Pricing, Organizations y Support]] + [[Amazon EC2 (Elastic Compute Cloud)]] | Q2, Q5, Q17, Q40, Q45, Q53 |
| **6** | `2026-12-22` | [[Elastic Load Balancing (ELB) y Elastic Beanstalk]] + [[Amazon SQS]] | Q12, Q32, Q48, Q63 |
| **7** | `2026-12-23` | [[Amazon VPC (Virtual Private Cloud)]] + [[AWS Global Accelerator]] | Q8, Q51 |
| **8** | `2026-12-24` | [[Amazon CloudFront]] + [[AWS Site-to-Site VPN]] | Q44, Q55 |
| **9** | `2026-12-25` | [[Amazon Aurora]] + [[Amazon Redshift]] + [[Amazon Glacier]] | Q33, Q36, Q54 |
| **10** | `2026-12-26` | **Esta Cheatsheet** + **Mini-test intermedio (20–25 preguntas)** | Repaso integrador antes del simulacro de fin de mes |

---

## 🎯 Radar de Palabras Clave → Servicio Correcto (Tus 42 fallos)

### 🔐 Security & Compliance (13 fallos)
| Si el enunciado dice... | Respuesta exacta | NO confundir con... |
| :--- | :--- | :--- |
| *"Identify the user who made the API call (e.g. terminated EC2)"* | **AWS CloudTrail** | CloudWatch |
| *"Audit/evaluate resource setup, non-compliant accounts, notify when resource changes"* | **AWS Config** | Trusted Advisor |
| *"Compliance reports (PCI DSS, SOC) & AWS agreements on demand"* | **AWS Artifact** | AWS Config |
| *"Capture IP traffic reaching EC2 instances in a VPC"* | **VPC Flow Logs** | NACLs / Security Groups |
| *"Additional security above username and password"* | **AWS MFA** | AWS KMS |
| *"Generate & use own encryption keys on dedicated hardware"* | **AWS CloudHSM** | AWS KMS |
| *"Protect web apps from SQL injection / XSS"* | **AWS WAF** | Amazon Cognito / Shield |
| *"Mobile app login with Amazon, Apple, Facebook, Google"* | **Amazon Cognito** | AWS IAM |
| *"Learn about prohibited uses of AWS services"* | **AWS Acceptable Use Policy (AUP)** | SCPs / Artifact |
| *"Report AWS resources used for malicious purposes"* | **AWS Abuse Team** | AWS Support / Shield |
| *"Customer responsibility (Shared Responsibility Model)"* | **Data encryption** / **Patching EC2 Guest OS** | Destrucción discos / parchear red subyacente |
| *"AWS responsibility after migrating EC2 → Lambda"* | **Capacity management** + **OS maintenance** | Access control (sigue siendo cliente) |

### ☁️ Cloud Concepts (12 fallos)
| Si el enunciado dice... | Respuesta exacta | NO confundir con... |
| :--- | :--- | :--- |
| *"Framework with 6 perspectives for cloud transformation"* | **AWS Cloud Adoption Framework (AWS CAF)** | Well-Architected (6 pilares) |
| *"CAF benefits of cloud adoption"* | **Improved ESG** + **Reduced business risk** (+ revenue, + efficiency) | *"Immediate compliance with all"* ❌ |
| *"Migration: lift-and-shift / unused servers / SaaS / compliance blocks"* | **Rehost / Retire / Repurchase / Retain** (7 Rs) | *Redistribute / Revalidate* (no existen) ❌ |
| *"DR strategy: longest RTO + lowest cost + no standby running"* | **Backup and restore** | Multi-site active-active |
| *"Reliability change management steps (Well-Architected)"* | **AWS Config** (inventory) + **AWS CloudTrail** (API logs) | ACM / Service Limits |
| *"Underutilized on-premises resources"* | **Elasticity** | High availability |
| *"Reduce upfront cost / AWS advantages"* | **CapEx → OpEx** + **Stop guessing capacity** | *"Custom hardware"* ❌ |
| *"Best practice when building apps on AWS"* | **Decouple components** so they run independently | Physical security (es de AWS) |
| *"Multiple AZs advantages"* | **High availability** + **Prevent single point of failure (SPOF)** | Global reach / cross-region latency |

### ⚙️ Cloud Technology & Services (12 fallos)
| Si el enunciado dice... | Respuesta exacta | NO confundir con... |
| :--- | :--- | :--- |
| *"AZ vs Edge Locations"* | **AZ = isolated inside a Region; Edge = cities worldwide** | Edge dentro de AZ ❌ |
| *"Decouple legacy monolithic application"* | **Amazon SQS** | EventBridge |
| *"Current status of all AWS services in all Regions"* | **AWS Health Dashboard** | Service Catalog / CloudWatch |
| *"ELB load balancer types"* | **ALB, NLB, GWLB, Classic Load Balancer** | Nombres inventados / F5 |
| *"S3 Glacier suitable data types"* | **Long-term analytic data** + **Active archives** | Cache / BD activa / web dinámica |
| *"MySQL-compatible relational DB with auto-scaling"* | **Amazon Aurora** | RDS for SQL Server |
| *"Warehouse data in AWS Cloud"* | **Amazon Redshift** | Amazon RDS |
| *"CDN delivering data/video globally with low latency"* | **Amazon CloudFront** | AWS Direct Connect |
| *"Static Anycast IP addresses fixed entry point across Regions"* | **AWS Global Accelerator** | Route 53 / CloudFront |
| *"Extend on-premises data center to AWS network (Select 2)"* | **AWS Direct Connect** + **AWS VPN** | Route 53 / NAT Gateway |
| *"Automation tools to deploy applications faster (Select 2)"* | **AWS CloudFormation** + **AWS Elastic Beanstalk** | Migration Hub |

### 💳 Billing, Pricing & Support (5 fallos)
| Si el enunciado dice... | Respuesta exacta | NO confundir con... |
| :--- | :--- | :--- |
| *"EC2 BYOL (per-socket / per-core)"* | **Dedicated Hosts** | Dedicated Instances |
| *"Try third-party ecommerce solution before long-term"* | **AWS Marketplace** | AWS Service Catalog |
| *"Manage support cases programmatically"* | **AWS Support API** | Operations Support |
| *"Identify costs by department (Select 2)"* | **Tags on resources** + **Multiple AWS accounts** | Solo Consolidated Billing |
| *"Multiple standalone accounts → lower monthly bill"* | **AWS Organizations + Consolidated Billing** | Tiered-pricing manual |

---

## 🧠 3 Reglas de Oro para Preguntas *Select 2* y Distractores
1. **Desconfía de afirmaciones absolutas:** *"immediate compliance with all regulations"*, *"guaranteed elimination of all vulnerabilities"*, *"eliminates need to monitor"*, *"custom hardware for any spec"* → **siempre falsas**.
2. **Distingue *dentro de una Región* vs. *global*:** Multi-AZ = resiliencia/HA/sin SPOF en 1 Región. Multi-Región / CloudFront / Global Accelerator = alcance global y baja latencia mundial.
3. **Lee quién hace el trabajo (Responsabilidad Compartida):** físico/hardware/red base = AWS; datos/cifrado/IAM/SO en EC2 = Cliente; en Lambda, AWS absorbe SO y capacidad, pero el cliente mantiene acceso, código y datos.

---

## 📈 Registro de Simulacros

| Simulacro | Fecha | Aciertos | % | Notas clave |
| :--- | :---: | :---: | :---: | :--- |
| Simulacro 1 | 2026-12-17 | 23 / 65 | 35.4% | Línea base. Faltaban 9 temas clave en el vault + 10 fallos parciales en *Select 2*. |
| Mini-test intermedio | 2026-12-26 | — / 25 | — | Pendiente (al acabar la 1.ª vuelta). |
| Simulacro 2 | Fin de mes | — / 65 | — | Objetivo: **≥ 75% (49/65)**. |
