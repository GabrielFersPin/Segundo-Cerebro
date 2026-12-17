---
created: 2026-09-09
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-20
tiempo-repaso: 10min
prioridad: alta
innerlevel_card_id: "obsidian-area-security-governance-2026-11-30"
innerlevel_last_sync: 2026-11-30
---

# AWS WAF (Web Application Firewall)

> [!abstract] Objetivo
> Comprender cómo **AWS WAF** protege aplicaciones web en Capa 7 frente a exploits comunes como **SQL Injection** y **Cross-Site Scripting (XSS)**, y diferenciarlo de **AWS Shield**, **Amazon Cognito** y **Security Groups** (*Q34*).

---

## 📝 Idea Principal

> [!tip] Lo más importante
> **AWS WAF** es un **firewall de aplicaciones web (Capa 7 — HTTP/HTTPS)** que inspecciona y filtra peticiones web entrantes mediante reglas personalizadas o gestionadas para bloquear exploits como **SQL Injection (SQLi)**, **Cross-Site Scripting (XSS)**, bots maliciosos o bloqueos por IP/país.

---

## ⚙️ Detalles Clave para el Examen

- **Dónde se despliega (servicios soportados):**
  - [[Amazon CloudFront]]
  - Application Load Balancer (ALB)
  - Amazon API Gateway
  - AWS AppSync / Amazon Cognito User Pools
- **Qué bloquea:**
  - **SQL Injection (SQLi)** y **XSS (Cross-Site Scripting)**.
  - Tráfico de IPs específicas o geolocalización (geo-blocking).
  - Ataques de inundación HTTP (rate-based rules).
- **Web ACLs:** conjuntos de reglas (Allow / Block / Count) que evalúan cabeceras, cuerpo, URI o parámetros de las peticiones HTTP/HTTPS.

---

## ⚠️ No confundir en el examen *(Fallo Q34)*

| Servicio | Qué protege / Hace | Capa | Palabra clave del examen |
| :--- | :--- | :---: | :--- |
| **AWS WAF** | Filtra tráfico HTTP/HTTPS contra **SQL Injection, XSS y exploits de aplicación web**. | Capa 7 | *"SQL injection"*, *"XSS"*, *"web application exploits"*, *"filter HTTP/HTTPS"* |
| **[[AWS Shield]]** | Protege contra ataques **DDoS** (Standard gratis en todos los clientes; Advanced de pago con equipo SRT 24/7). | Capas 3, 4 y 7 | *"DDoS protection"* |
| **[[Identidad y Cifrado (IAM, MFA, Cognito, KMS, CloudHSM)|Amazon Cognito]]** | Gestiona **registro y login social** (Google, Apple, Facebook) de usuarios en apps web/móviles. **NO es un firewall.** | Identidad | *"mobile app sign-in"*, *"social identity providers"* |
| **[[Security Groups]] / [[NACLs]]** | Filtran tráfico por IP y puerto a nivel de instancia EC2 / subred VPC (no inspeccionan SQLi dentro de HTTP). | Capas 3 y 4 | *"stateful instance firewall"*, *"stateless subnet firewall"* |

---

## 🔑 Keywords / Conceptos clave

`AWS`, `WAF`, `SQL Injection`, `XSS`, `Web Application Firewall`, `Capa 7`

---

## 🎴 Flashcards

¿Qué servicio de AWS protege aplicaciones web frente a SQL Injection y Cross-Site Scripting (XSS)?::AWS WAF (Web Application Firewall), que inspecciona y filtra tráfico HTTP/HTTPS mediante reglas (Web ACLs). #aws #waf #clf-c02 #card

¿Cuál es la diferencia clave entre AWS WAF y AWS Shield?::AWS WAF filtra peticiones HTTP/HTTPS contra exploits de aplicación (SQLi, XSS, bots); AWS Shield protege contra ataques DDoS. #aws #waf #shield #clf-c02 #card

¿Sobre qué servicios principales se puede asociar AWS WAF?::Amazon CloudFront, Application Load Balancer (ALB), Amazon API Gateway y AWS AppSync. #aws #waf #clf-c02 #card

---

## 🧪 Autoevaluación rápida (CLF-C02)

1. **¿Qué servicio de AWS ayuda a proteger tus aplicaciones web contra SQL Injection y otras vulnerabilidades de código en peticiones HTTP/HTTPS?**
   - A) Amazon Cognito
   - B) AWS WAF
   - C) Amazon Aurora
   - D) AWS IAM

> [!success]- Ver respuesta
> **B.** **AWS WAF** inspecciona tráfico HTTP/HTTPS y bloquea ataques como SQL Injection y XSS. (Cognito es solo autenticación de usuarios).

---

## 🔗 Conexiones
- [[AWS Shield]]
- [[Amazon CloudFront]]
- [[Identidad y Cifrado (IAM, MFA, Cognito, KMS, CloudHSM)]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
