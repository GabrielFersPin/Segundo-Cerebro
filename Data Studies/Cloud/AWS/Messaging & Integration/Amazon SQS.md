---
created: 2026-09-07
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: creciendo
nivel-comprension: parcial
proxima-revision: 2026-12-22
ultima-revision: 2026-09-07
veces-revisado: 0
tiempo-repaso: 10min
resultado-repaso: ""
intervalo-dias: 7
prioridad: alta
innerlevel_card_id: "obsidian-area-messaging-integration-2026-11-30"
innerlevel_last_sync: 2026-11-30
---

# Amazon SQS (Simple Queue Service)

> [!info] Contexto captura
> **Fecha**: 2026-09-07 13:16
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> Amazon SQS (Simple Queue Service) es un servicio de colas de mensajes que permite desacoplar aplicaciones y procesar tareas de forma asíncrona.


### 🎯 Detalles / Contenido

Funcionamiento básico:

> Productor → cola SQS → consumidor

Ejemplo:

1. Una aplicación recibe un pedido.
2. Envía un mensaje a SQS.
3. Un worker o una Lambda lee el mensaje.
4. Procesa el pedido.
5. El mensaje se elimina de la cola.

Ventajas:

- Evita que los servicios tengan que estar disponibles al mismo tiempo.
- Absorbe picos de tráfico.
- Permite reintentos si el procesamiento falla.
- Ayuda a desacoplar componentes.
- Puede enviar mensajes fallidos a una Dead-Letter Queue (DLQ).

Tipos principales:

- Standard Queue: alto rendimiento, pero puede entregar mensajes duplicados o fuera de orden.
- FIFO Queue: conserva el orden y evita duplicados dentro de ciertas condiciones, aunque ofrece menor capacidad que Standard.

Comparación rápida (Clave Examen CLF-C02 — Q12 y Q48):

- **SQS (Cola punto a punto / Pull):** el servicio **por excelencia para desacoplar una aplicación monolítica legacy** en componentes independientes que se comunican asíncronamente (los mensajes esperan en la cola hasta ser procesados).
- **[[Amazon SNS]] (Pub/Sub / Push):** difunde notificaciones/eventos simultáneamente a múltiples suscriptores (fan-out, SMS, email, webhooks).
- **[[AWS EventBridge]] (Event Bus):** enruta eventos basados en reglas entre servicios AWS, apps SaaS y eventos personalizados (arquitecturas orientadas a eventos, no una cola de búfer para desacoplar un monolito).
- **AWS Step Functions:** orquesta flujos de trabajo (máquinas de estado) paso a paso.

> [!warning] Best Practice de arquitectura en AWS (Q48)
> Una buena práctica fundamental al construir aplicaciones en AWS es **desacoplar los componentes (loose coupling)** mediante colas (SQS) o APIs para que puedan escalar, actualizarse y fallar de forma independiente sin provocar fallos en cascada.


---

## 🔑 Keywords / Conceptos clave

`AWS`, `SQS`, `Messaging`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después

---

## 🎴 Flashcards

¿Qué servicio de AWS se usa por excelencia para desacoplar los componentes de una aplicación monolítica legacy?::Amazon SQS (Simple Queue Service), porque permite que cada componente envíe y reciba mensajes de forma independiente y asíncrona a través de una cola gestionada. #aws #sqs #clf-c02 #card

¿Qué diferencia hay entre Amazon SQS, Amazon SNS y AWS EventBridge?::SQS es una cola de mensajes para desacoplar productores y consumidores (pull); SNS es pub/sub (push a múltiples suscriptores); EventBridge es un bus de eventos que enruta eventos según reglas entre AWS y apps SaaS. #aws #clf-c02 #card

¿Por qué desacoplar componentes (loose coupling) es una buena práctica clave al construir apps en AWS?::Porque permite que cada componente escale, se actualice o falle de manera independiente sin provocar fallos en cascada en toda la aplicación. #aws #clf-c02 #card

## 🧪 Autoevaluación rápida (CLF-C02)

1. **Una organización tiene una aplicación legacy diseñada con arquitectura monolítica. ¿Qué servicio de AWS sirve para desacoplar sus componentes?**
   - A) Amazon EventBridge
   - B) Amazon SNS
   - C) Amazon SQS
   - D) AWS Step Functions

> [!success]- Ver respuesta
> **C.** Siempre que el enunciado hable de **desacoplar una aplicación monolítica / componentes mediante mensajería asíncrona**, la respuesta estándar de AWS es **Amazon SQS**.

> 💡 **Formato recomendado**:
> - Inline: `¿Pregunta?::Respuesta #tags`
> - Reversa: `Término:::Definición #tags`
> - Cloze: `Texto con ==palabra== oculta`
---

## ❓ Preguntas / Dudas pendientes

- [ ]
- [ ]

---

## 🧩 Conexiones potenciales

<!-- ¿Con qué otros temas se relaciona? Escribe rápido, ya harás los links después -->

-
-

---

## ✅ Checklist procesamiento

- [ ] Revisar y expandir contenido
- [ ] Crear flashcards si es necesario
- [ ] Hacer ejercicios relacionados
- [ ] Conectar con otras notas ([[]])
- [ ] Actualizar nivel de comprensión
- [ ] Mover a vault definitivo / Cambiar status a 🌿

---

## 💭 Notas adicionales / Ideas rápidas

<!-- Zona libre para cualquier cosa que quieras capturar rápido -->

SQS es una cola que permite enviar tareas entre servicios de forma segura, asíncrona y desacoplada.


---

## 📋 Metadata resumen

| Campo | Valor |
|-------|-------|
| Capturado | 2026-09-07 13:16 |
| Área/Tema | `= this.area` |
| Estado | `= this.status` |
| Prioridad | `= this.prioridad` |
| Revisión | `= this.proxima-revision` |
| Nivel de comprensión | `= this.nivel-comprension` |

---

#pendiente-procesar #captura-rapida


## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con una alternativa
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[ ]] — Se relaciona porque...
