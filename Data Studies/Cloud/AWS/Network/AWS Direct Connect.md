---
created: 2026-08-19
modified: 2026-09-21
area: Cloud
tipo_nota: captura_rapida
status: 🌿 Creciendo
estado: por procesar
nivel-comprension: 💡
proxima-revision: 2026-10-21
ultima-revision: 2026-09-21
veces-revisado: 2
tiempo-repaso: 5min
tiempo-estimado: 10min
resultado-repaso: correcto
intervalo-dias: 30
prioridad: media
innerlevel_card_id: obsidian-data-studies-cloud-aws-network-aws-direct-connect-md-2026-09-21
innerlevel_last_sync: 2026-09-21
---

# AWS Direct Connect

> [!info] Contexto captura
> **Fecha**: 2026-08-19 11:48
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> AWS Direct Connect es un servicio para conectar tu red on‑prem (tu oficina/data center) con AWS usando una conexión dedicada en vez de hacerlo solo por Internet.


### 🎯 Detalles / Contenido

En lugar de acceder a AWS a través de Internet, el tráfico utiliza una conexión física o lógica dedicada hacia una ubicación de Direct Connect.

Se utiliza, por ejemplo, para:

- Conectar un centro de datos local con una VPC.
- Acceder desde la red corporativa a EC2, RDS, S3 u otros servicios de AWS.
- Transferir grandes volúmenes de datos de forma más constante.
- Reducir la dependencia de Internet.
- Obtener menor latencia y mayor estabilidad que una conexión VPN por Internet.
- Crear arquitecturas híbridas entre on-premises y AWS.




---

## 🔑 Keywords / Conceptos clave

`AWS`, `Direct Connection`, `Red`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después

---

## 🎴 Flashcards

¿Para qué sirve AWS Direct Connect?::Conecta una red on-premises con AWS mediante una conexión dedicada, en lugar de usar Internet como ruta principal #AWS #Network #Cloud #card 

¿Qué ventaja principal ofrece Direct Connect frente a una conexión por Internet?::Reduce latencia, aumenta estabilidad y mejora el rendimiento para transferencias grandes o tráfico constante #AWS #Performance #Cloud #card 

¿En qué tipo de arquitectura se usa normalmente Direct Connect?::En arquitecturas híbridas, donde un centro de datos o red corporativa se conecta con servicios de AWS como una VPC #HybridCloud #AWS #card 

¿Qué tipo de tráfico usa Direct Connect?::Trafic mediante una conexión física o lógica dedicada hacia una ubicación de Direct Connect, no depende del Internet público #Networking #AWS #card 

¿Cuáles son ejemplos de servicios de AWS que se pueden acceder con Direct Connect?::EC2, RDS, S3 y otros servicios dentro de la nube, siempre que la red esté conectada a la VPC o a la infraestructura adecuada #AWS #Cloud #card 

¿Para qué sirve Direct Connect en un escenario de transferencia de datos?::Para mover grandes volúmenes de datos de forma más estable y constante, con menos variabilidad que una VPN por Internet #DataTransfer #AWS #card 

¿Qué problema reduce Direct Connect respecto a una VPN por Internet?::Reduce la dependencia de Internet y mejora la predictibilidad, la latencia y la estabilidad de la conexión #VPN #Networking #card 

¿Qué es la idea central de Direct Connect en una frase?::Es una conexión dedicada entre tu red local y AWS para crear un enlace híbrido más seguro y eficiente #AWS #Concepto #card 

> 💡 **Formato recomendado**:
> - Inline: `¿Pregunta?::Respuesta #tags`
> - Reversa: `Término:::Definición #tags`
> - Cloze: `Texto con ==palabra== oculta`
---

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Cuál es la diferencia de una conexión VPN para una conexión Direct Conect?
- [ ]

---

## 🧩 Conexiones potenciales

<!-- ¿Con qué otros temas se relaciona? Escribe rápido, ya harás los links después -->

- [[AWS Site-to-Site VPN]] Se conecta de manera más directa a un servicio o nuve on-premise sin necesidad de utilizar una red wifi.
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


Es una conexión rápida de una red on-premise a AWS con baja latencia.


---

## 📋 Metadata resumen

| Campo | Valor |
|-------|-------|
| Capturado | 2026-08-19 11:48 |
| Área/Tema | `= this.area` |
| Estado | `= this.estado` |
| Prioridad | `= this.prioridad` |
| Status | `= this.status` |
| Revisión | `= this.proxima-revision` |

---

#pendiente-procesar #captura-rapida


---

## 🚧 Plan de Mejora / Tareas Pendientes

Define las tareas que te ayudarán a subir tu `nivel-comprension` en la próxima revisión. Usa los tags: `#mejora-concepto`, `#mejora-practica`, `#mejora-analogia`.

- [ ] Tarea para aclarar una duda de concepto. Usa #mejora-concepto
- [ ] Tarea para implementar un ejercicio práctico. Usa #mejora-practica
- [ ] Tarea para crear una analogía o diagrama. Usa #mejora-analogia


## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con una alternativa
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[ ]] — Se relaciona porque...
