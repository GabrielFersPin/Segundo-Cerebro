---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-20
tiempo-repaso: 15min
prioridad: alta
---

# Identidad y Cifrado (IAM, MFA, Cognito, KMS y CloudHSM)

> [!abstract] Objetivo
> Diferenciar claramente los servicios de **autenticación e identidad** (**IAM**, **MFA**, **Amazon Cognito**) y los servicios de **claves y cifrado** (**AWS KMS**, **AWS CloudHSM**, **AWS Secrets Manager**, **AWS Certificate Manager**).

---

## 🔐 1. Identidad y Autenticación: IAM vs. MFA vs. Amazon Cognito

| Servicio / Feature | Para qué sirve | Cuándo elegirlo en el examen |
| :--- | :--- | :--- |
| **AWS IAM** | Gestiona **usuarios, grupos, roles y permisos** para acceder a recursos de tu cuenta de AWS (empleados, desarrolladores, servicios internos). | Control de acceso a servicios AWS, principio de menor privilegio, roles para EC2/Lambda. **NO** es para millones de usuarios finales de tu app móvil. |
| **AWS MFA** (*Multi-Factor Authentication*) | **Capa adicional de seguridad** por encima del usuario y contraseña por defecto (pide un código único desde una app virtual o dispositivo hardware). | *"¿Qué característica añade un nivel extra de seguridad sobre la autenticación por usuario y contraseña?"* *(Q18)* |
| **Amazon Cognito** | Añade registro, inicio de sesión y **autenticación federada con proveedores sociales** (**Amazon, Apple, Facebook, Google**, SAML/OIDC) a **aplicaciones web y móviles** para usuarios finales. | *"Una app móvil quiere permitir login con Google, Facebook, Apple o Amazon."* *(Q43)* |

> [!warning] No confundir
> - **Usuarios de tu empresa/servicios accediendo a AWS** → **IAM** (o IAM Identity Center).
> - **Usuarios externos/clientes accediendo a tu app web o móvil (social login)** → **Amazon Cognito**.
> - **Cognito NO es un firewall web** (para bloquear SQL Injection/XSS es **[[AWS WAF]]**, *Q34*).

---

## 🔑 2. Cifrado, Claves, Secretos y Certificados: KMS vs. CloudHSM vs. Secrets Manager vs. ACM

| Servicio | Qué gestiona | Hardware / Tenencia | Cuándo elegirlo en el examen |
| :--- | :--- | :--- | :--- |
| **AWS KMS** (*Key Management Service*) | Servicio gestionado para crear y controlar **claves de cifrado** integradas con casi todos los servicios AWS (S3, EBS, RDS). | **Multi-tenant** (gestionado por AWS). | Cifrado estándar gestionado en AWS con integración nativa y auditoría en CloudTrail. |
| **AWS CloudHSM** | **Módulos de Seguridad Hardware (HSM) dedicados** en la nube donde tú generas y controlas tus propias claves de cifrado con custodia exclusiva. | **Single-tenant (hardware dedicado físico)** que solo tú controlas (FIPS 140-2 Nivel 3). | *"Generar y usar tus propias claves de cifrado en **hardware dedicado** en la nube de AWS"* *(Q41)* o requisitos regulatorios estrictos de custodia. |
| **[[AWS Secret Manager]]** | Almacena y **rota automáticamente secretos** (contraseñas de BD, API keys, credenciales). | Servicio gestionado. | Guardar y rotar credenciales de bases de datos RDS automáticamente sin hardcodearlas. |
| **AWS Certificate Manager (ACM)** | Aprovisiona, gestiona y renueva **certificados SSL/TLS** para HTTPS (en CloudFront, ALB, API Gateway). | Servicio gestionado. | *"Gestionar certificados SSL/TLS para tráfico HTTPS en tu web."* |

> [!tip] Regla rápida KMS vs. CloudHSM (Q41)
> Si el enunciado menciona **"dedicated hardware"** / **"single-tenant"** / **"full control over key generation on physical HSM"** → siempre es **AWS CloudHSM**, nunca KMS.

---

## 🎴 Flashcards

¿Qué característica de AWS añade una capa adicional de seguridad sobre el usuario y contraseña por defecto?::AWS MFA (Multi-Factor Authentication), que requiere un segundo factor (código de un dispositivo virtual o hardware). #aws #clf-c02 #card

¿Qué servicio de AWS permite a los usuarios de una app móvil autenticarse con sus cuentas de Google, Facebook, Apple o Amazon?::Amazon Cognito (mediante identidad federada con proveedores sociales). #aws #clf-c02 #card

¿Qué diferencia clave existe entre AWS KMS y AWS CloudHSM?::AWS KMS es un servicio gestionado multi-tenant para claves de cifrado; AWS CloudHSM proporciona hardware físico dedicado (single-tenant) donde el cliente genera y custodia exclusivamente sus propias claves. #aws #clf-c02 #card

¿Cuándo usar AWS IAM vs. Amazon Cognito?::IAM es para controlar accesos de tus equipos y servicios internos a recursos de AWS; Cognito es para gestionar millones de usuarios finales y login social/federado en tus aplicaciones web o móviles. #aws #clf-c02 #card

¿Para qué sirve AWS Certificate Manager (ACM) frente a AWS Secrets Manager?::ACM gestiona y renueva certificados SSL/TLS para HTTPS; Secrets Manager guarda y rota automáticamente contraseñas de bases de datos y API keys. #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **¿Qué servicio permite generar y usar tus propias claves de cifrado en hardware dedicado en la nube de AWS?**
   - A) AWS KMS
   - B) AWS CloudHSM
   - C) AWS Secrets Manager
   - D) AWS Certificate Manager

> [!success]- Ver respuesta
> **B.** La palabra clave **"dedicated hardware"** apunta siempre a **AWS CloudHSM**.

2. **Una empresa desarrolla una app móvil y quiere que los usuarios inicien sesión con Amazon, Apple, Facebook o Google. ¿Qué servicio debe usar?**
   - A) AWS IAM
   - B) AWS Directory Service
   - C) Amazon Cognito
   - D) Amazon GuardDuty

> [!success]- Ver respuesta
> **C.** **Amazon Cognito** gestiona identidades de usuarios finales y autenticación social federada.

3. **¿Qué característica proporciona un nivel adicional de seguridad por encima del mecanismo por defecto de usuario y contraseña?**
   - A) AWS KMS
   - B) AWS MFA
   - C) Email verification

> [!success]- Ver respuesta
> **B.** **AWS MFA** añade autenticación multifactor sobre usuario y contraseña.

---

## 🔗 Conexiones
- [[AWS - Seguridad Compliance y Gobernanza]]
- [[AWS Secret Manager]]
- [[AWS WAF]]
- [[Modelo de Responsabilidad Compartida y Compliance]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
