---
created: 2026-08-14
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-24
ultima-revision: ""
veces-revisado: 0
tiempo-repaso: 10min
estado: "pendiente"
resultado-repaso: ""
intervalo-dias: 7
prioridad: alta
---

# AWS Site-to-Site VPN

> [!info] Contexto captura
> **Fecha**: 2026-08-14 09:41
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> Site-to-Site VPN creates an ecnrypted network path between you on-premises network and your AWS Cloud network. This connection between your on-premises network and your AWS Cloud network uses the internet.


### 🎯 Detalles / Contenido

- **AWS Site-to-Site VPN** crea túneles **IPsec cifrados sobre el Internet público** para conectar tu centro de datos on-premises con tu [[Amazon VPC (Virtual Private Cloud)|VPC]] en AWS.
- **Rápido de configurar** (minutos/horas) y más económico que un enlace físico dedicado, aunque su ancho de banda y latencia dependen de Internet.

#### Los DOS servicios gestionados de AWS para extender un data center on-premises a la red de AWS *(Fallo Q55)*

| Servicio | Medio de conexión | Ventaja principal |
| :--- | :--- | :--- |
| **AWS VPN (Site-to-Site VPN)** | Túnel **cifrado sobre Internet público** | Rápido de aprovisionar, bajo coste, cifrado nativo |
| **[[AWS Direct Connect]]** | **Conexión física privada dedicada** (sin pasar por Internet) | Baja latencia consistente, gran ancho de banda, tráfico privado |

> [!warning] Trampa de examen (Q55)
> Para **extender un data center on-premises a la red de AWS**, los dos servicios son **AWS VPN** y **AWS Direct Connect**.
> - ❌ **Amazon Route 53** es un servicio **DNS** (no conecta redes on-prem con tu VPC).
> - ❌ **NAT Gateway** permite a instancias en subredes privadas salir a Internet (no extiende un data center on-prem).




---

## 🔑 Keywords / Conceptos clave

`AWS`, `VPN`, `Site-to-Site`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después

---

## 🎴 Flashcards

¿Qué DOS servicios gestionados de AWS permiten extender un centro de datos on-premises hacia la red de AWS?::AWS VPN (túnel cifrado por Internet) y AWS Direct Connect (conexión física privada dedicada). #aws #vpn #clf-c02 #card

¿Qué diferencia principal existe entre AWS Site-to-Site VPN y AWS Direct Connect?::Site-to-Site VPN usa túneles cifrados sobre Internet público (rápido y barato); Direct Connect usa una conexión física privada dedicada (menor latencia y rendimiento más consistente). #aws #vpn #clf-c02 #card

## 🧪 Autoevaluación rápida (CLF-C02)

1. **¿Qué DOS servicios gestionados de AWS pueden usarse para extender un centro de datos on-premises a la red de AWS?**
   - A) NAT Gateway
   - B) AWS VPN
   - C) Amazon Route 53
   - D) AWS Direct Connect

> [!success]- Ver respuesta
> **B y D.** **AWS VPN** (túnel cifrado por Internet) y **AWS Direct Connect** (enlace físico dedicado). Route 53 es DNS.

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

- [[AWS]]
-

---

## ✅ Checklist procesamiento

- [ ] Revisar y expandir contenido
- [ ] Crear flashcards si es necesario
- [ ] Hacer ejercicios relacionados
- [x] Conectar con otras notas ([[]]) ✅ 2026-08-14
- [ ] Actualizar nivel de comprensión
- [ ] Mover a vault definitivo / Cambiar status a 🌿

---

## 💭 Notas adicionales / Ideas rápidas

<!-- Zona libre para cualquier cosa que quieras capturar rápido -->

Es un servicio para conectar de forma segura entre tu y AWS


---

## 📋 Metadata resumen

| Campo | Valor |
|-------|-------|
| Capturado | 2026-08-14 09:41 |
| Área/Tema | `= this.area` |
| Prioridad | `= this.prioridad` |
| Estado | Captura rápida → Pendiente procesamiento |
| Revisión | `= this.proxima-revision` |

---

#pendiente-procesar #captura-rapida


## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con una alternativa
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[ ]] — Se relaciona porque...
