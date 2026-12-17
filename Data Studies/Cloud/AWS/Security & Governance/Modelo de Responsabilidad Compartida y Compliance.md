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

# Modelo de Responsabilidad Compartida y Compliance (Artifact, AUP, Abuse)

> [!abstract] Objetivo
> Dominar el **AWS Shared Responsibility Model** (incluyendo el cambio de fronteras entre **EC2** y **Lambda**) y los recursos clave de compliance/abuso (**AWS Artifact**, **Acceptable Use Policy** y **AWS Abuse Team**), que representaron 6 fallos en el primer simulacro.

---

## 🤝 1. Modelo de Responsabilidad Compartida (Shared Responsibility Model)

> [!tip] Frase de oro del examen
> - **AWS** es responsable de la **Seguridad DE la nube** (*Security OF the Cloud*): todo lo físico y la infraestructura global.
> - **El Cliente** es responsable de la **Seguridad EN la nube** (*Security IN the Cloud*): sus datos, accesos, cifrado y lo que ejecuta arriba.

### Tabla de reparto (IaaS / EC2)

| Responsabilidad de AWS ("DE la nube") | Responsabilidad del Cliente ("EN la nube") |
| :--- | :--- |
| Seguridad física de centros de datos y controles de acceso físico | **Cifrado de datos** (en reposo y en tránsito) y gestión de claves/políticas |
| Gestión de riesgos ambientales (incendios, energía, climatización) | **Parcheo y actualización del SO invitado (Guest OS)** en **Amazon EC2** |
| **Destrucción segura de discos/dispositivos físicos** al retirarlos | Configuración de Security Groups, NACLs y firewall del SO |
| Parcheo de la infraestructura física, hipervisor y **red subyacente** | Control de acceso e identidades (**IAM**, MFA, roles, permisos) |
| Regiones, AZs y Edge Locations | Código de la aplicación y gestión/clasificación de datos |

### ⚡ Cómo cambia al migrar de EC2 (IaaS) a AWS Lambda (Serverless)
Al pasar de EC2 a un servicio abstracto/serverless como **[[AWS Lambda]]**, **AWS absorbe más responsabilidades operativas**:
- **Pasa a ser de AWS:**
  - ✅ **Mantenimiento y parcheo del Sistema Operativo (OS maintenance)** (ya no tienes acceso al SO).
  - ✅ **Gestión de capacidad y escalado (Capacity management)** automático.
- **SIGUE siendo del Cliente:**
  - 🔐 **Control de acceso** (políticas IAM, quién puede invocar la función).
  - 📦 **Gestión de datos y código de la aplicación**.

---

## 📜 2. Compliance, Uso Aceptable y Reporte de Abusos

Tres recursos distintos que se confunden muy fácil en el examen:

| Recurso / Equipo | Qué hace exactamente | Cuándo elegirlo en el examen |
| :--- | :--- | :--- |
| **AWS Artifact** | Portal autoservicio bajo demanda para descargar **reportes de compliance de AWS** (PCI DSS, SOC 1/2/3, ISO 27001) y firmar **acuerdos legales** (BAA de HIPAA, NDA). | *"Una tienda e-commerce procesará tarjetas de crédito y necesita reportes de compliance (PCI DSS/SOC) y acuerdos de AWS."* |
| **AWS Acceptable Use Policy (AUP)** | Documento que define los **usos prohibidos** de los servicios de AWS (spam, malware, ataques DDoS, contenido ilegal). | *"¿Dónde consulta un cliente qué usos están prohibidos en AWS?"* (No confundir con SCPs de Organizations). |
| **AWS Abuse Team** | Equipo dedicado a recibir reportes e investigar cuando **recursos o IPs de AWS están siendo usados con fines maliciosos** (spam, phishing, ataques). | *"¿A quién reportas que recursos de AWS se están usando para fines maliciosos?"* (No a AWS Support ni a AWS Shield). |

> [!warning] Trampas que ya te salieron
> - **AWS Artifact ≠ AWS Config**: Artifact te da **documentos/certificados de auditoría de AWS** (PCI, SOC); Config evalúa la **configuración de tus propios recursos**.
> - **Acceptable Use Policy ≠ SCPs**: AUP son las reglas legales de uso prohibido de AWS para todos los clientes; las SCPs (*Service Control Policies*) son políticas técnicas que *tú* pones en AWS Organizations para restringir permisos en tus cuentas.
> - **AWS Abuse Team ≠ AWS Support**: Reportar uso malicioso de recursos AWS siempre va al **AWS Abuse Team**.

---

## 🎴 Flashcards

Según el Modelo de Responsabilidad Compartida, ¿quién es responsable del cifrado de datos y del parcheo del SO en EC2?::El cliente (Seguridad EN la nube). AWS provee las herramientas (como KMS), pero el cliente decide cifrar, gestiona políticas y parchea el SO invitado de sus instancias EC2. #aws #clf-c02 #card

¿Quién es responsable de la destrucción segura de discos físicos y de parchear la infraestructura de red subyacente?::AWS (Seguridad DE la nube), junto con la seguridad física y la gestión de riesgos ambientales. #aws #clf-c02 #card

Al migrar una app de Amazon EC2 a AWS Lambda (serverless), ¿qué DOS tareas pasan a ser responsabilidad de AWS?::La gestión de capacidad (capacity management) y el mantenimiento del sistema operativo (operating system maintenance). El control de acceso, código y datos siguen siendo del cliente. #aws #clf-c02 #card

¿Qué servicio ofrece acceso bajo demanda a reportes de compliance de AWS (PCI DSS, SOC) y acuerdos (BAA)?::AWS Artifact. #aws #clf-c02 #card

¿Dónde consulta un cliente los usos prohibidos de los servicios de AWS y a quién debe reportar si detecta recursos AWS usándose con fines maliciosos?::Usos prohibidos = AWS Acceptable Use Policy (AUP); reportar uso malicioso = AWS Abuse Team. #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **Bajo el Modelo de Responsabilidad Compartida, ¿cuál es responsabilidad del CLIENTE?**
   - A) Destrucción segura de dispositivos de almacenamiento
   - B) Parcheo de la infraestructura de red subyacente
   - C) Cifrado de datos y parcheo del SO de instancias EC2
   - D) Gestión de riesgos ambientales

> [!success]- Ver respuesta
> **C.** A, B y D son hardware/instalaciones/infraestructura subyacente → siempre responsabilidad de **AWS**.

2. **Una empresa procesará datos de tarjetas de crédito y necesita reportes de compliance (PCI DSS, SOC) y acuerdos de AWS bajo demanda. ¿Qué servicio usa?**
   - A) AWS Config
   - B) AWS Artifact
   - C) AWS CloudTrail
   - D) AWS Certificate Manager

> [!success]- Ver respuesta
> **B.** **AWS Artifact** entrega reportes de compliance y acuerdos de AWS bajo demanda.

3. **¿A dónde debe acudir un usuario para (1) conocer usos prohibidos en AWS y (2) reportar que una IP de AWS está lanzando spam/ataques?**
   - A) (1) SCPs / (2) AWS Support
   - B) (1) AWS Acceptable Use Policy / (2) AWS Abuse Team
   - C) (1) AWS Artifact / (2) AWS Shield

> [!success]- Ver respuesta
> **B.** **AUP** define los usos prohibidos; el **AWS Abuse Team** investiga el uso malicioso de recursos AWS.

---

## 🔗 Conexiones
- [[AWS - Seguridad Compliance y Gobernanza]]
- [[Amazon EC2 (Elastic Compute Cloud)]]
- [[AWS Lambda]]
- [[Auditoría y Monitorización (CloudTrail, Config, CloudWatch, Health)]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
