---
cards-deck: Nube::Ventajas-Desventajas
tipo_nota: tecnica
area: Cloud
nivel-comprension: parcial
dias-para-revision: 9
ultima-revision: 2026-08-22
tiempo-repaso: 10min
status: creciendo
veces-revisado: 2
created: 2025-11-20
modified: 2026-12-17
tiempo-estimado: 10min
proxima-revision: 2026-12-18
resultado-repaso: ""
intervalo-dias: 7
prioridad: alta
---

# Ventajas y Desventajas de Adoptar la Computación en la Nube

> [!abstract] Objetivo
> Comprender de manera integral los beneficios y riesgos asociados con la adopción de la computación en la nube para tomar decisiones informadas y estratégicas sobre su implementación en organizaciones

---

## 🎓 Contexto Académico

**Asignatura/Curso**: Infraestructura y Servicios en la Nube
**Relevancia para**: Examen
**Dificultad percibida**: ⭐⭐☆☆☆

---

## 📝 Definición

La adopción de la computación en la nube representa un cambio pragmático en la gestión de recursos TI, ofreciendo beneficios significativos en términos de eficiencia, flexibilidad y escalabilidad, pero también presentando desafíos importantes en seguridad, dependencia tecnológica y cumplimiento normativo.

---

## ⚙️ Conceptos Clave

### 📌 Las 6 Ventajas Oficiales de AWS Cloud (Clave Examen CLF-C02)

> [!important] Examen CLF-C02 (Q10, Q49, Q59)
> Memoriza exactamente la redacción oficial de AWS para no caer en distractores:
> 1. **Cambiar gasto de capital (CapEx) por gasto variable/operativo (OpEx):** reemplaza grandes inversiones iniciales en hardware por costes variables menores según consumo real.
> 2. **Beneficiarse de economías de escala masivas:** AWS compra a escala global y traslada precios más bajos.
> 3. **Dejar de adivinar la capacidad (Stop guessing capacity):** escalas arriba o abajo bajo demanda sin sobreaprovisionar ni quedarte corto.
> 4. **Aumentar la velocidad y la agilidad:** nuevos recursos en minutos en vez de semanas.
> 5. **Dejar de gastar dinero en operar y mantener centros de datos:** foco en clientes y negocio, no en servidores.
> 6. **Alcance global en minutos (Go global in minutes):** desplegar en múltiples Regiones con pocos clics.

> [!warning] Concepto clave: ¿Cómo resolver recursos on-prem infrautilizados? → **Elasticidad (Elasticity)**
> - **Elasticidad:** capacidad de escalar recursos automáticamente **hacia arriba y hacia abajo** según la demanda real, pagando solo por lo que usas y eliminando capacidad ociosa *(no confundir con High Availability, que trata de seguir funcionando ante fallos)*.
> - **Trampas que AWS NUNCA promete:** ❌ *"hardware a medida para cualquier especificación"*, ❌ *"elimina la necesidad de monitorizar servidores/apps"*, ❌ *"gestiona todas las tareas de compliance/auditoría"*.

### 📌 Ventajas de la Computación en la Nube

**Tipo**: Framework de Beneficios

**Características**:
- Eficiencia en costos mediante modelo pay-per-use
- Eliminación de inversiones CAPEX en infraestructura física
- Escalabilidad dinámica según demanda

**Relacionado**: [[Modelos de Pago Cloud]] • [[Elasticidad Cloud]]

### 📌 Eficiencia en Costos y Recursos

**Tipo**: Ventaja económica

**Características**:
- Modelo de pago por uso: solo pagas lo que consumes
- Reducción de costos de capital (sin hardware costoso)
- Democratización tecnológica para PYMEs
- Escalabilidad vertical y horizontal según necesidad

**Relacionado**: [[CAPEX vs OPEX]]

### 📌 Flexibilidad y Movilidad

**Tipo**: Ventaja operacional

**Características**:
- Acceso desde cualquier dispositivo con internet
- Trabajo remoto y colaboración global
- Sincronización automática entre dispositivos
- Adaptación rápida a cambios del mercado

**Relacionado**: [[Trabajo Remoto]]

### 📌 Agilidad en Despliegue

**Tipo**: Ventaja técnica

**Características**:
- Implementación de servicios en minutos vs semanas/meses
- Entornos de desarrollo y pruebas ágiles
- Automatización de aprovisionamiento
- Ciclos de desarrollo más cortos

**Relacionado**: [[DevOps]]

### 📌 Desafíos de Seguridad y Privacidad

**Tipo**: Riesgo/Desventaja

**Características**:
- Datos sensibles en servidores compartidos externos
- Vulnerabilidad a ciberataques
- Responsabilidad compartida de seguridad
- Cumplimiento de regulaciones (GDPR, HIPAA)

**Relacionado**: [[Compliance Cloud]]

### 📌 Dependencia de Conectividad

**Tipo**: Riesgo operacional

**Características**:
- Requiere conexión a internet confiable y rápida
- Problemas en áreas con infraestructura limitada
- Impacto de interrupciones de conectividad
- Latencia en acceso a servicios

**Relacionado**: [[Disaster Recovery]] • [[Nube Híbrida]]

---

## 💻 Ejemplo Práctico

### Startup vs Empresa Tradicional

**Startup con Cloud:**
- Invierte $500/mes en servicios cloud
- Escala rápidamente según crecimiento
- No necesita equipo DevOps grande

**Empresa Tradicional sin Cloud:**
- Invierte $50,000 inicial en servidores
- Capacidad fija (sobre o infrautilizada)
- Equipo IT interno necesario

---

## 💭 Reflexiones & Conexiones

Las empresas tienen que evaluar las ventajas y desventajas de acuerdo a sus necesidades de demanda de los servicios y su infraestructura interna.

En mi caso con el proyecto de coworkings, usar cloud (Google Colab) me permitió entrenar modelos de ML sin invertir en GPUs locales, democratizando el acceso a la tecnología.

---

## 🎴 Flashcards

¿Cuáles son las 3 principales ventajas económicas de adoptar cloud computing?::1) Modelo de pago por uso (solo pagas lo que consumes), 2) Eliminación de inversiones CAPEX en hardware, 3) Reducción de costos de mantenimiento y personal IT #cloud #economia #ventajas

Dependencia de Conectividad en Cloud:::Riesgo operacional donde los servicios cloud requieren conexión a internet confiable. Interrupciones o baja calidad de conexión impactan directamente la disponibilidad de servicios y productividad #cloud #riesgos

¿Qué diferencia hay entre escalabilidad vertical y horizontal?::Escalabilidad vertical implica aumentar recursos en una sola máquina (más RAM/CPU), mientras que escalabilidad horizontal implica agregar más máquinas a la infraestructura #cloud #escalabilidad

¿Qué es el modelo de Responsabilidad Compartida en seguridad cloud?::Modelo donde el proveedor cloud es responsable de la seguridad DE la nube (infraestructura física, red, hypervisor) mientras el cliente es responsable de la seguridad EN la nube (datos, aplicaciones, configuraciones, accesos) #cloud #seguridad

¿Qué es el modelo pay-per-use en cloud?::Modelo de pago por uso que permite a las organizaciones convertir gastos CAPEX en gastos OPEX, mejorando la flexibilidad financiera. Solo pagas por los recursos que realmente consumes #cloud #economia

¿Cuáles son las principales desventajas de la nube?::1) Dependencia de internet, 2) Preocupaciones de seguridad y privacidad, 3) Vendor lock-in, 4) Cumplimiento de regulaciones, 5) Costos potencialmente impredecibles a largo plazo #cloud #desventajas

¿Por qué la nube democratiza la tecnología para PYMEs?::Permite acceso a infraestructura y servicios empresariales sin grandes inversiones iniciales, nivelando el campo de juego con empresas grandes #cloud #pymes #economia

CAPEX vs OPEX en cloud::CAPEX (gastos de capital): inversiones iniciales en hardware/software. OPEX (gastos operativos): pagos recurrentes por servicios. Cloud convierte CAPEX en OPEX #cloud #finanzas #card

¿Qué concepto de AWS Cloud resuelve mejor el problema de tener recursos on-premises infrautilizados?::La Elasticidad (Elasticity), porque permite escalar recursos arriba y abajo según la demanda real y pagar solo por lo usado (no High Availability). #aws #clf-c02 #card

¿Cómo reduce AWS los costes iniciales (upfront costs)?::Reemplazando grandes inversiones de capital (CapEx) por costes variables/operativos (OpEx) más bajos según consumo. #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (CLF-C02)

1. **Un usuario tiene servidores on-premises muy infrautilizados. ¿Qué concepto de AWS Cloud resuelve MEJOR este problema?**
   - A) High availability
   - B) Elasticity
   - C) Loose coupling
   - D) Security

> [!success]- Ver respuesta
> **B.** **Elasticity** ajusta la capacidad arriba y abajo según demanda real, evitando pagar por capacidad ociosa.

2. **¿Cuáles DOS son ventajas reales de usar AWS?**
   - A) Cambiar CapEx por OpEx (costes variables)
   - B) Proveer hardware personalizado para cualquier especificación
   - C) Eliminar la necesidad de adivinar capacidad de infraestructura
   - D) Eliminar la necesidad de monitorizar servidores y apps

> [!success]- Ver respuesta
> **A y C.** B y D son falsas: AWS usa infraestructura estandarizada y el cliente sigue monitorizando sus apps/EC2.

¿Qué ventajas ofrece cloud para trabajo remoto?::Acceso desde cualquier dispositivo con internet, sincronización automática, colaboración en tiempo real, y no depende de estar en la oficina #cloud #trabajo-remoto

¿Cuánto tarda implementar servicios en cloud vs infraestructura tradicional?::Cloud: minutos a horas. Infraestructura tradicional: semanas a meses (compra, instalación, configuración de hardware) #cloud #agilidad

---

**📊 Total de flashcards**: 10

> 🎯 **Para revisar**: Cmd/Ctrl+P → "Flashcards: Review flashcards"

---

## 📚 Referencias & Enlaces

**Enlaces internos**: [[Modelos Servicios]]
**Referencias externas**: [Cloud Economics](https://aws.amazon.com/economics/)
**Fuente**: Apuntes de clase - Infraestructura y Servicios en la Nube

---

## 📋 Metadata

- **Estado**: 🌿 Creciendo
- **Última revisión**: 2025-11-01
- **Próxima revisión**: 2025-11-08
- **Veces revisado**: 0
- **Nivel de comprensión**: ✅ Domino el concepto
- **Tiempo estimado de repaso**: 15min


## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con una alternativa
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[ ]] — Se relaciona porque...
