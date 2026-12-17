---
created: 2026-08-05
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: creciendo
nivel-comprension: parcial
proxima-revision: 2026-12-19
tiempo-repaso: 10min
prioridad: alta
---

# Well-Architected Framework — Los 6 pilares de buenas prácticas

> [!abstract] Objetivo
> Esta nota resume los seis pilares del Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization y Sustainability) con buenas prácticas, métricas clave y ejemplos prácticos para aplicar en arquitecturas cloud.

---

## 🎓 Contexto de Estudio

- **Área/Tema**: Nube / Arquitectura
- **Relevancia**: Guía para diseñar/criticar arquitecturas cloud (certificaciones, decisiones de diseño, revisiones operativas).
- **Dificultad percibida**: ⭐⭐⭐☆☆ Medio

---

## 📝 Definición

El Well-Architected Framework es un conjunto de principios, prácticas y herramientas para evaluar y mejorar cargas de trabajo en la nube. Originalmente definido por AWS, agrupa buenas prácticas en pilares que ayudan a minimizar riesgos, optimizar costes y mejorar sostenibilidad y rendimiento.

---

## ⚙️ Los 6 Pilares (resumen y buenas prácticas)

### 1) Operational Excellence (Excelencia Operacional)
- **Descripción**: Procedimientos, automatización y mejora continua para operar sistemas en producción.
- **Buenas prácticas**: definir runbooks, automatizar despliegues e infraestructuras (IaC), monitorizar SLOs y postmortems con acciones correctivas.
- **Métricas/Indicadores**: tasa de despliegues exitosos, MTTR, porcentaje de cambios automatizados.
- **Ejemplo**: pipelines CI/CD con pruebas automáticas y despliegue canario.

### 2) Security (Seguridad)
- **Descripción**: Proteger la confidencialidad, integridad y disponibilidad de los datos y servicios.
- **Buenas prácticas**: principio de menor privilegio, gestión de identidades (IAM), cifrado en tránsito y reposo, rotación de credenciales, detección y respuesta a incidentes.
- **Métricas/Indicadores**: número de hallazgos críticos, tiempo de detección, porcentaje de recursos con cifrado.
- **Ejemplo**: usar roles con permisos mínimos, escaneo de imágenes y WAF para APIs.

### 3) Reliability (Confiabilidad)
- **Descripción**: Capacidad de un sistema para recuperarse de fallos y continuar operando según lo esperado.
- **Buenas prácticas**: redundancia, failover automático, diseño sin punto único de fallo, pruebas de resiliencia (chaos engineering), backups y recuperación.
- **Métricas/Indicadores**: disponibilidad (SLA/SLO), RTO/RPO, tasa de fallos no planificados.
- **Ejemplo**: múltiples zonas de disponibilidad y health checks con autoscaling.

### 4) Performance Efficiency (Eficiencia de Rendimiento)
- **Descripción**: Uso eficiente de recursos para satisfacer requisitos de rendimiento.
- **Buenas prácticas**: elegir tipos de instancia adecuados, autoscaling basado en métricas relevantes, caching, arquitectura orientada a eventos y diseño serverless cuando conviene.
- **Métricas/Indicadores**: latencia p95/p99, utilización de CPU/memoria, coste por operación.
- **Ejemplo**: uso de CDN y caching en borde para reducir latencias globales.

### 5) Cost Optimization (Optimización de Costes)
- **Descripción**: Controlar y reducir costes sin sacrificar calidad de servicio.
- **Buenas prácticas**: dimensionamiento correcto, reservar capacidad cuando conviene, apagar entornos no usados, etiquetado para asignación de costes, optimizar almacenamiento y transferencias.
- **Métricas/Indicadores**: coste por entorno, coste por usuario/operación, porcentaje de recursos infrautilizados.
- **Ejemplo**: políticas automáticas que apagan entornos de desarrollo fuera de horario.

### 6) Sustainability (Sostenibilidad)
- **Descripción**: Minimizar impacto ambiental en el consumo energético asociado a cargas de trabajo en la nube.
- **Buenas prácticas**: optimizar uso de recursos, seleccionar regiones/servicios con huella energética menor, consolidación de cargas y elegir proveedores con energía renovable.
- **Métricas/Indicadores**: consumo energético estimado, eficiencia energética por operación, emisiones por unidad de trabajo.
- **Ejemplo**: consolidar jobs batch y ejecutar en ventanas con menor coste/huella energética.

---

## 💻 Ejemplo práctico — Checklist para revisión Well-Architected

- Preparación: inventario de recursos, etiquetas y owners.
- Operational: pipelines automáticos, runbooks y playbooks.
- Security: revisión IAM, cifrado, rotación de secrets, pruebas de pentest.
- Reliability: pruebas de failover, backups, RTO/RPO definidos.
- Performance: pruebas de carga p95/p99, caching, tuning infra.
- Cost: análisis coste por servicio, políticas de apagado y reservas.
- Sustainability: identificar cargas batch para consolidación y regiones eficientes.

```mermaid
flowchart TB
	A[Inventario & Etiquetado] --> B{Revisión por Pilares}
	B --> C[Operational]
	B --> D[Security]
	B --> E[Reliability]
	B --> F[Performance]
	B --> G[Cost]
	B --> H[Sustainability]
	C --> I[Acciones: IaC, CI/CD]
	D --> J[Acciones: IAM, Cifrado]
	E --> K[Acciones: Backups, Zonas]
	F --> L[Acciones: Cache, Autoscaling]
	G --> M[Acciones: Reservas, Policies]
	H --> N[Acciones: Consolidación]
```

---

## 💭 Reflexiones & Conexiones

- El marco es una herramienta de comunicación entre equipos (DevOps, seguridad, finanzas y producto).
- Priorizar mejoras según riesgo y coste: arreglar defectos críticos de seguridad y disponibilidad antes que microoptimizar costes.
- Integrar métricas en un dashboard para revisiones periódicas (SRE/CloudOps).

---

## ⚠️ Claves de examen CLF-C02 (Fallos Q24 y Q27)

### 1. Well-Architected Framework vs. AWS CAF
- **Well-Architected Framework** = **6 Pilares** técnicos para diseñar y evaluar cargas de trabajo en la nube.
- **[[AWS CAF, 7 Rs y Disaster Recovery|AWS Cloud Adoption Framework (CAF)]]** = **6 Perspectivas** (*Business, People, Governance, Platform, Security, Operations*) para guiar la transformación organizacional hacia la nube.

### 2. Pilar Reliability → Gestión del Cambio (Change Management)
Para lograr fiabilidad mediante *change management* en AWS, dos pasos oficiales son:
1. Usar **AWS Config** para generar un **inventario de recursos** y auditar cambios de configuración.
2. Usar **AWS CloudTrail** para registrar todas las **llamadas API** en un log auditable (clave para análisis de causa raíz).

*(No confundir con GuardDuty —detección de amenazas—, ACM —certificados SSL/TLS— ni Service Limits —cuotas—).*

---

## 🎴 Flashcards

¿Cuáles son los 6 pilares del Well-Architected Framework?::Operational Excellence; Security; Reliability; Performance Efficiency; Cost Optimization; Sustainability #aws #clf-c02 #card

¿Qué diferencia hay entre los 6 pilares del Well-Architected y las 6 perspectivas del AWS CAF?::Well-Architected (6 pilares) evalúa el diseño técnico de arquitecturas; AWS CAF (6 perspectivas) guía a la organización en su transformación y adopción de la nube. #aws #clf-c02 #card

Según Well-Architected (Reliability), ¿qué DOS servicios de AWS apoyan la gestión del cambio (change management)?::AWS Config (inventario y seguimiento de configuración) y AWS CloudTrail (registro auditable de llamadas API). #aws #clf-c02 #card

¿Qué mide MTTR?::Mean Time To Recovery — tiempo medio para recuperar un servicio tras un fallo #card

¿Qué práctica reduce latencia para usuarios globales?::Usar CDN y caching en el borde #card

## 🧪 Autoevaluación rápida (CLF-C02)

1. **Según el AWS Well-Architected Framework, ¿qué DOS acciones de gestión del cambio (change management) ayudan a lograr Reliability?**
   - A) Usar AWS Certificate Manager para aprobar recursos
   - B) Usar AWS Config para generar un inventario de recursos AWS
   - C) Usar AWS CloudTrail para registrar llamadas API en un log auditable
   - D) Usar service limits para impedir cambios de usuarios

> [!success]- Ver respuesta
> **B y C.** Config (inventario/cambios de configuración) y CloudTrail (log auditable de llamadas API).

---

## 📚 Referencias & Enlaces

- AWS Well-Architected Framework — https://aws.amazon.com/architecture/well-architected/
- Artículo sobre Sustainability en cloud — https://aws.amazon.com/es/what-is/sustainability/

---

## 📋 Metadata

- **Estado**: 🌿 Creciendo
- **Última revisión**: 2026-08-07
- **Próxima revisión**: 2026-08-14
- **Veces revisado**: 1
- **Nivel de comprensión**: 🤔 Entiendo parcialmente
- **Tiempo estimado de repaso**: 15min

> [!tip] Próximos pasos
> - Ejecutar la checklist en una revisión de arquitectura y generar acciones priorizadas.



## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con una alternativa
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[ ]] — Se relaciona porque...
