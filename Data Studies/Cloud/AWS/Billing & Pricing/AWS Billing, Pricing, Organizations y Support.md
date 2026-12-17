---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-21
tiempo-repaso: 20min
prioridad: alta
---

# AWS Billing, Pricing, Organizations y Support

> [!abstract] Objetivo
> Cubrir el dominio **Billing, Pricing & Support** del examen CLF-C02: reducción de costes con **AWS Organizations**, separación de costes por departamento (**Tags + Múltiples cuentas**), **AWS Marketplace vs. Service Catalog**, planes de soporte y **AWS Support API**.

---

## 🏢 1. AWS Organizations y Consolidated Billing

- **AWS Organizations** permite gestionar y gobernar múltiples cuentas de AWS de forma centralizada (agrupándolas en *Organizational Units - OUs* y aplicando *Service Control Policies - SCPs*).
- **Consolidated Billing (Facturación Consolidada):**
  - **Una sola factura** para todas las cuentas de la organización.
  - **Descuentos por volumen combinados (Volume / Tiered Discounts):** suma el uso de todas las cuentas independientes para alcanzar tramos más baratos (ej. transferencia de datos o S3).
  - Permite **compartir descuentos** de Reserved Instances y Savings Plans entre cuentas.

> [!tip] Pregunta típica de examen (Q53)
> *"Tienes varias cuentas independientes (standalone) y quieres bajar la factura mensual."*
> → **Añádelas a una AWS Organization y usa Consolidated Billing** para aprovechar descuentos por volumen agregados.

---

## 🏷️ 2. Cómo identificar y separar costes por departamento

Para asignar costes por departamento, proyecto o centro de costes existen **dos mecanismos principales** (y en preguntas *Select 2* suelen pedir ambos):

1. **Cost Allocation Tags (Etiquetas en recursos):** etiquetas `clave:valor` (ej. `Department:Marketing`) que se activan en Billing para filtrar y desglosar gastos en **AWS Cost Explorer** o **AWS Cost and Usage Report (CUR)**.
2. **Múltiples cuentas de AWS (Multi-account):** una cuenta por departamento crea **límites estrictos de facturación y seguridad**, separando limpiamente cada factura/consumo.

> [!warning] No confundir
> - **Consolidated Billing** *agrupa* el pago y da descuentos, pero lo que *identifica/separa* costes por departamento son los **Tags** y usar **múltiples cuentas**.

---

## 🛒 3. AWS Marketplace vs. AWS Service Catalog

| Servicio | Qué es | Cuándo elegirlo |
| :--- | :--- | :--- |
| **AWS Marketplace** | **Tienda digital** de software de **terceros** (ISVs) listos para desplegar en AWS, con **pruebas gratuitas (free trials)** y pago por uso. | *"Una empresa quiere probar una solución e-commerce o firewall de un tercero antes de comprometerse a largo plazo."* |
| **AWS Service Catalog** | Catálogo **interno** creado por tu equipo de TI con productos/plantillas aprobadas para que tus empleados desplieguen recursos cumpliendo políticas internas. | *"Controlar qué configuraciones aprobadas pueden lanzar los desarrolladores internamente."* |
| **AWS Partner Network (APN)** | Red global de socios consultores y tecnológicos que ayudan a construir o migrar en AWS (no es una tienda de pruebas software). | *"Buscar una consultora certificada para ayudarte a migrar."* |

---

## 🎧 4. Planes de Soporte de AWS y AWS Support API

| Plan | Coste | Tiempo respuesta máx. | Puntos clave de examen |
| :--- | :--- | :--- | :--- |
| **Basic** | Gratis | Solo cuenta/facturación | 7 checks básicos de Trusted Advisor, Health Dashboard, foros/docs. |
| **Developer** | Bajo | < 12h (sistema afectado) | Orientación por email en horario laboral (entornos no productivos). |
| **Business** | Medio | **< 1 hora** (prod caída) | **Acceso completo a Trusted Advisor** + **AWS Support API** + soporte 24/7 por teléfono/chat/email. |
| **Enterprise On-Ramp** | Alto | **< 30 min** (crítico negocio) | Pool de Technical Account Managers (TAMs). |
| **Enterprise** | Muy alto | **< 15 min** (crítico negocio) | **TAM dedicado**, Concierge Support Team, Infrastructure Event Management. |

### 🔌 AWS Support API
- Funcionalidad incluida desde el plan **Business** en adelante.
- Permite **crear, actualizar y resolver casos de soporte de forma programática** (integración con sistemas de tickets internos como Jira/ServiceNow o automatizaciones).
- También permite consultar resultados de Trusted Advisor vía API.

---

## 💻 5. Resumen rápido: EC2 Dedicated Hosts vs. Dedicated Instances (BYOL)

*(Ver detalle completo en [[Amazon EC2 (Elastic Compute Cloud)]])*
- **Dedicated Hosts:** servidor físico dedicado **con visibilidad de sockets y cores** → necesario para casi todos los escenarios **BYOL (Bring Your Own License)** por socket/core (Windows Server, SQL Server, Oracle).
- **Dedicated Instances:** hardware dedicado a un solo cliente, pero **sin visibilidad de sockets/cores ni control sobre el host físico**.

---

## 🎴 Flashcards

¿Cómo puedes reducir la factura mensual si tienes varias cuentas standalone de AWS?::Añadiéndolas a una AWS Organization y usando Consolidated Billing para combinar el uso y acceder a descuentos por volumen (tiered discounts). #aws #clf-c02 #card

¿Qué DOS estrategias ayudan a identificar y separar costes por departamento en AWS?::Usar etiquetas (Cost Allocation Tags) en los recursos y usar múltiples cuentas de AWS (una por departamento). #aws #clf-c02 #card

¿Qué servicio de AWS permite probar soluciones de software de terceros (ej. e-commerce) con free trials antes de usarlas a largo plazo?::AWS Marketplace (no confundir con AWS Service Catalog, que es un catálogo interno de plantillas aprobadas por tu empresa). #aws #clf-c02 #card

¿Qué herramienta de AWS Support permite crear y gestionar casos de soporte de forma programática?::AWS Support API (disponible desde el plan Business Support en adelante). #aws #clf-c02 #card

¿Qué opción de compra de EC2 soporta casi todos los escenarios BYOL (Bring Your Own License) por socket o core?::EC2 Dedicated Hosts, porque te da un servidor físico dedicado con visibilidad de sockets y cores (Dedicated Instances no da esa visibilidad). #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **Una empresa quiere probar una plataforma e-commerce de terceros antes de comprometerse a largo plazo. ¿Qué servicio usa?**
   - A) AWS Service Catalog
   - B) AWS Marketplace
   - C) AWS Partner Network (APN)
   - D) AWS Managed Services

> [!success]- Ver respuesta
> **B.** **AWS Marketplace** ofrece software de terceros con pruebas gratuitas y facturación flexible pay-as-you-go.

2. **¿Qué funcionalidad permite gestionar casos de soporte de AWS de forma programática e integrarlos con un sistema de tickets?**
   - A) AWS Operations Support
   - B) AWS Trusted Advisor
   - C) AWS Support API
   - D) AWS Health Dashboard

> [!success]- Ver respuesta
> **C.** **AWS Support API** permite crear, consultar y cerrar casos de soporte mediante código.

3. **¿Qué opción de EC2 debes elegir para licencias BYOL basadas en sockets o núcleos físicos?**
   - A) Reserved Instances
   - B) Dedicated Instances
   - C) Dedicated Hosts
   - D) On-Demand Instances

> [!success]- Ver respuesta
> **C.** Solo **Dedicated Hosts** proporciona visibilidad física de sockets y cores.

---

## 🔗 Conexiones
- [[Amazon EC2 (Elastic Compute Cloud)]]
- [[AWS Trusted Advisor]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
