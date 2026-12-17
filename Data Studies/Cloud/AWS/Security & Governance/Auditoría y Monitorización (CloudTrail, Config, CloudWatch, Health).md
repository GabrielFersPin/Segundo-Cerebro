---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-19
tiempo-repaso: 15min
prioridad: alta
---

# Auditoría y Monitorización (CloudTrail, Config, CloudWatch y Health)

> [!abstract] Objetivo
> Separar de forma definitiva los 5 servicios de auditoría, monitorización, estado y buenas prácticas que más se confunden en el examen CLF-C02: **AWS CloudTrail**, **AWS Config**, **Amazon CloudWatch**, **AWS Health Dashboard** y **AWS Trusted Advisor**.

---

## 🧭 La Tabla Maestra (Clave para no fallar nunca más)

| Servicio | Pregunta que responde | Qué hace exactamente | Palabras clave del examen |
| :--- | :--- | :--- | :--- |
| **AWS CloudTrail** | **¿QUIÉN hizo QUÉ llamada API y CUÁNDO?** | Registra **todas las llamadas API y acciones de usuario/rol** en tu cuenta AWS (IP origen, usuario IAM, hora, recurso afectado). | *API calls*, *identify the user who terminated EC2*, *auditable log file*, *governance/audit* |
| **AWS Config** | **¿CÓMO ha cambiado la configuración de mis recursos y CUMPLEN mis reglas?** | Crea un **inventario continuo de recursos**, guarda el **historial de configuraciones**, evalúa **compliance contra reglas** y **notifica cuando un recurso cambia** o deja de cumplir. | *audit/evaluate resource setup*, *inventory of resources*, *non-compliant*, *notified when a resource changes* |
| **Amazon CloudWatch** | **¿CÓMO rinden mis recursos (CPU, memoria, logs, alarmas)?** | Recopila **métricas de rendimiento**, logs de aplicaciones/servidores y dispara **alarmas** (ej. escalar EC2 si CPU > 80%). | *metrics*, *CPU utilization*, *logs*, *alarms*, *dashboards de rendimiento* |
| **AWS Health Dashboard** | **¿ESTÁN CAÍDOS los servicios de AWS ahora mismo?** | Muestra el **estado operativo actual de todos los servicios de AWS en todas las Regiones** (Service Health) y alertas de eventos que afectan a tu cuenta (Account Health). | *current status of all AWS services in all Regions*, *service disruptions*, *scheduled maintenance* |
| **[[AWS Trusted Advisor]]** | **¿Qué BUENAS PRÁCTICAS de AWS debería mejorar?** | Analiza tu cuenta y da **recomendaciones** en 5 pilares: Costes, Rendimiento, Seguridad, Tolerancia a fallos y Límites de servicio. | *best practices*, *cost optimization checks*, *service limits*, *underutilized resources* |

---

## 🔍 Detalles clave que salieron en el simulacro

### 1. AWS CloudTrail vs. Amazon CloudWatch *(Q14)*
- Si alguien **termina una instancia EC2** y quieres saber **qué usuario IAM hizo esa llamada API** → **AWS CloudTrail** (NO CloudWatch).
- CloudWatch te diría que la instancia dejó de emitir métricas de CPU, pero **no quién pulsó el botón**.

### 2. AWS Config vs. AWS Trusted Advisor *(Q16)*
- **AWS Config**: audita y evalúa la configuración de **todos tus recursos a lo largo del tiempo**, detecta cuentas/recursos *non-compliant* frente a reglas y **notifica cuando un recurso cambia**.
- **AWS Trusted Advisor**: hace checks de *buenas prácticas* (coste, seguridad básica, cuotas), pero **no mantiene historial de cambios ni audita configuraciones de recursos de forma continua**.

### 3. Change Management en Well-Architected Reliability *(Q27)*
Según el pilar de **Reliability** del [[Well-Architected Framework]], dos pasos clave de gestión del cambio son:
1. Usar **AWS Config** para generar un **inventario de recursos** y rastrear cambios de configuración.
2. Usar **AWS CloudTrail** para registrar las **llamadas API** en un log auditable (análisis de causa raíz).

### 4. AWS Health Dashboard *(Q21)*
- Es el panel público y personalizado que muestra el **estado en tiempo real de todos los servicios de AWS en todas las Regiones**.
- No confundir con *AWS Service Catalog* (catálogo interno de productos TI) ni con *CloudWatch* (métricas de *tus* recursos).

---

## 🎴 Flashcards

¿Qué servicio identifica qué usuario IAM realizó la llamada API para terminar una instancia EC2?::AWS CloudTrail, porque registra todas las llamadas API (usuario/rol, IP origen, timestamp y acción). #aws #clf-c02 #card

¿Qué servicio audita la configuración de recursos AWS, genera un inventario, detecta recursos no conformes y notifica cuando cambia una configuración?::AWS Config (no confundir con Trusted Advisor ni con CloudTrail). #aws #clf-c02 #card

¿Qué diferencia principal existe entre Amazon CloudWatch y AWS CloudTrail?::CloudWatch monitoriza rendimiento, métricas (CPU, red), logs y alarmas; CloudTrail audita llamadas API y acciones de usuarios ("quién hizo qué"). #aws #clf-c02 #card

¿Qué servicio muestra el estado operativo actual de todos los servicios de AWS en todas las Regiones?::AWS Health Dashboard. #aws #clf-c02 #card

En el pilar Reliability del Well-Architected Framework, ¿qué DOS servicios apoyan la gestión del cambio (change management)?::AWS Config (inventario y seguimiento de configuraciones) y AWS CloudTrail (log auditable de llamadas API). #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **Una instancia EC2 fue terminada inesperadamente. ¿Qué servicio te dice qué usuario hizo la llamada API?**
   - A) Amazon CloudWatch
   - B) AWS CloudTrail
   - C) AWS X-Ray
   - D) AWS IAM

> [!success]- Ver respuesta
> **B.** **AWS CloudTrail** registra todas las llamadas API de la cuenta con usuario, IP y hora.

2. **Necesitas auditar regularmente la configuración de todos tus recursos AWS, identificar cuentas no conformes y recibir notificaciones cuando un recurso cambie. ¿Qué servicio usas?**
   - A) AWS Trusted Advisor
   - B) AWS Systems Manager
   - C) AWS Config
   - D) AWS Resource Access Manager

> [!success]- Ver respuesta
> **C.** **AWS Config** evalúa cumplimiento de configuraciones, mantiene historial y notifica cambios.

3. **¿Dónde verificas el estado actual de todos los servicios de AWS en todas las Regiones?**
   - A) AWS Service Catalog
   - B) AWS Health Dashboard
   - C) Amazon CloudWatch

> [!success]- Ver respuesta
> **B.** **AWS Health Dashboard** muestra el estado global en tiempo real de los servicios de AWS.

---

## 🔗 Conexiones
- [[AWS Trusted Advisor]]
- [[Well-Architected Framework]]
- [[Modelo de Responsabilidad Compartida y Compliance]]
- [[AWS - Seguridad Compliance y Gobernanza]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
