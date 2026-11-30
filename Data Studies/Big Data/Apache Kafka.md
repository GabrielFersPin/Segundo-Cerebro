---
created: 2026-11-30
modified: 2026-11-30
area: Big Data
tipo_nota: tecnica
status: 🌱 Semilla
nivel-comprension: ""
proxima-revision: 2026-12-07
ultima-revision: ""
veces-revisado: 0
tiempo-repaso: ""
resultado-repaso: ""
intervalo-dias: 7
prioridad: media
cards-deck: Big Data
tags: [big-data, kafka, streaming]
---

# Apache Kafka

> [!info] Contexto
> Apache Kafka es una plataforma distribuida para publicar, almacenar y procesar flujos de eventos. Se utiliza para integrar sistemas y mover datos en tiempo real o mediante procesamiento posterior.

---

## 📝 Captura principal

Una aplicación productora (**producer**) publica eventos en un **topic**. Kafka almacena esos eventos en particiones distribuidas entre varios **brokers**. Las aplicaciones consumidoras (**consumer**) leen los eventos y pueden avanzar a su propio ritmo.

```mermaid
flowchart LR
    P[Productores] --> T[Topic: pedidos]
    T --> P0[Partición 0]
    T --> P1[Partición 1]
    T --> P2[Partición 2]
    P0 --> C[Grupo de consumidores]
    P1 --> C
    P2 --> C
    C --> D[Servicios o almacenamiento]
```

### Conceptos clave

- **Evento**: registro que representa un hecho, normalmente con clave, valor y marca de tiempo.
- **Topic**: nombre lógico del flujo de eventos, por ejemplo `pedidos`.
- **Partición**: secuencia ordenada e inmutable de eventos. El orden está garantizado dentro de una partición, no entre todas las particiones de un topic.
- **Broker**: servidor Kafka que almacena particiones y atiende a productores y consumidores.
- **Replicación**: copias de una partición distribuidas entre brokers para tolerar fallos. Una réplica líder gestiona las lecturas y escrituras habituales.
- **Offset**: posición de un evento dentro de una partición. Cada consumidor mantiene su progreso mediante offsets.
- **Grupo de consumidores**: consumidores que colaboran para leer un topic. Dentro del mismo grupo, cada partición se asigna a un solo consumidor a la vez; grupos distintos pueden leer el mismo flujo independientemente.

Kafka conserva eventos según la política configurada (por tiempo o espacio), no simplemente hasta que un consumidor los lee. Por eso, un consumidor puede volver a leer eventos si reposiciona su offset y los datos siguen retenidos.

## ⚙️ Flujo habitual

1. Un productor publica un evento en un topic.
2. Kafka determina la partición; una clave puede mantener eventos relacionados en la misma partición.
3. El broker líder añade el evento al final de la partición y lo replica según la configuración.
4. Los consumidores del grupo leen las particiones asignadas y confirman su progreso guardando offsets.
5. Otros grupos pueden procesar el mismo topic con objetivos diferentes.

## 💻 Ejemplo de uso

En un sistema de pedidos, el servicio de ventas publica `PedidoCreado` en el topic `pedidos`. Los servicios de inventario, notificaciones y analítica pueden consumir ese evento de forma desacoplada. Si se usa el identificador del pedido como clave, sus eventos pueden quedar en la misma partición y conservar su orden relativo.

## 🔑 Cuándo resulta útil

- Integrar servicios sin que el productor tenga que llamar directamente a cada consumidor.
- Ingerir eventos de alto volumen y procesarlos de forma continua.
- Desacoplar la velocidad de producción de la velocidad de consumo.
- Reprocesar eventos retenidos para reconstruir resultados o alimentar un nuevo consumidor.

Kafka no sustituye automáticamente a una base de datos: está optimizado para flujos de eventos y su retención, mientras que las consultas y actualizaciones de estado suelen pertenecer a otros sistemas.

## 🎴 Flashcards

¿Qué es un topic en Kafka?::Un flujo lógico de eventos, dividido en una o más particiones. #card

¿Dónde garantiza Kafka el orden de los eventos?::Dentro de cada partición; no existe un orden global garantizado entre todas las particiones de un topic. #card

¿Qué representa un offset?::La posición de un evento dentro de una partición, usada por el consumidor para registrar su progreso. #card

¿Kafka elimina un evento cuando un consumidor lo lee?::No necesariamente. Los eventos se conservan según la política de retención configurada. #card

¿Cómo pueden varios servicios procesar el mismo topic independientemente?::Cada servicio puede consumirlo con un grupo de consumidores distinto y mantener sus propios offsets. #card

## 🧩 Conexiones potenciales

- [[Spark]]
- [[Data Lake]]
- [[Data Lakehouse]]

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Cómo se configuran la replicación y las garantías de entrega para un caso concreto?
- [ ] ¿Cuándo conviene usar Kafka frente a una cola tradicional o un servicio gestionado de streaming?

## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Dibujar el recorrido de un evento desde el productor hasta varios consumidores
- [ ] Comparar un topic con una cola que elimina mensajes al consumirlos
- [ ] Implementar un productor y un consumidor sencillos

## 🔗 Conexiones explicadas

- [[Spark]] — Puede consumir eventos de Kafka para ejecutar procesamiento distribuido.
- [[Data Lake]] — Puede recibir datos continuos publicados en Kafka.
- [[Data Lakehouse]] — Puede almacenar los eventos procesados en tablas analíticas.