---
created: 2026-11-09
modified: 2026-11-09
area: AWS / Redes / Seguridad
tipo_nota: concepto
status: 🌱
nivel-comprension: ❓
proxima-revision: 2026-11-16
ultima-revision: ""
veces-revisado: 0
tiempo-repaso: ""
estado: pendiente
resultado-repaso: ""
intervalo-dias: 7
prioridad: "media"
tiempo-estimado: 10min
origen: Aprendizaje AWS
---

# Bastion Host

> [!info] Contexto
> Un Bastion Host es un servidor intermedio que permite acceder de forma
> controlada a recursos situados en redes privadas.

## 📝 Captura principal

> [!tip] Lo más importante
> El bastión actúa como una puerta de entrada controlada: se accede primero a
> él y, desde allí, se conecta con los servidores privados.

## 🎯 Arquitectura

```text
Ordenador del administrador
          │
          │ SSH
          ▼
 Bastion Host
 Subred pública
          │
          │ SSH / red privada
          ▼
 Servidor privado
```

En el laboratorio:

- `bastion` se encuentra en la red pública.
- `backend-privado` se encuentra en la red privada.
- El ordenador no puede acceder directamente al backend.
- El bastión sí puede alcanzar el backend por su red interna.

## 🔐 Acceso mediante ProxyJump

`ProxyJump` permite utilizar el bastión como salto intermedio:

```bash
ssh -p 2222 -J ec2-user@localhost:2222 ec2-user@10.0.2.50
```

La conexión se realiza en dos etapas:

1. El administrador se conecta al bastión.
2. SSH utiliza el bastión como proxy para llegar al servidor privado.

En AWS real, el acceso debería realizarse mediante claves SSH y no mediante la
contraseña utilizada por el simulador:

```bash
ssh -i lab-key.pem \
  -J ec2-user@bastion-public-ip \
  ec2-user@backend-private-ip
```

## 🧩 Relación con otros componentes

Un bastión no proporciona seguridad por sí solo. Forma parte de un diseño mayor:

- [[Amazon VPC (Virtual Private Cloud)]] proporciona la red aislada.
- [[Security Groups]] restringe quién puede acceder al bastión y al servidor
  privado.
- [[Amazon EC2 (Elastic Compute Cloud)]] proporciona las máquinas virtuales.
- [[SSH Keys]] proporciona la autenticación criptográfica.
- Las tablas de ruteo determinan si existe un camino hacia el servidor privado.

## 🧪 Aplicación en el laboratorio

### Acceso directo

Este acceso debe fallar porque el backend está en una red privada:

```bash
ssh -p 2222 ec2-user@10.0.2.50
```

### Acceso mediante bastión

Este acceso debe funcionar cuando el simulador está levantado:

```bash
ssh -p 2222 -J ec2-user@localhost:2222 ec2-user@10.0.2.50
```

Contraseña del simulador:

```text
password123
```

## ⚠️ Consideraciones de seguridad

En un entorno real:

- Restringir el puerto SSH a una IP o red administrativa conocida.
- Utilizar claves SSH protegidas con passphrase.
- No permitir contraseñas si no son necesarias.
- Mantener el sistema actualizado.
- Registrar y monitorizar los accesos.
- Considerar alternativas como AWS Systems Manager Session Manager para evitar
  exponer SSH públicamente.

El bastión reduce la superficie de exposición, pero se convierte en un recurso
crítico: si es comprometido, puede utilizarse para intentar alcanzar los
servidores privados.

## 🔑 Keywords / Conceptos clave

`AWS`, `Bastion Host`, `jump host`, `ProxyJump`, `SSH`, `subred pública`,
`subred privada`, `EC2`, `Security Groups`

> [!note] Para RAG
> Un Bastion Host es un servidor intermedio situado normalmente en una subred
> pública que permite administrar recursos privados sin exponerlos directamente
> a Internet.

## 🎴 Flashcards

¿Qué es un Bastion Host?::Un servidor intermedio que permite acceder de forma controlada a recursos situados en redes privadas. #aws #redes #card

¿Qué hace `ProxyJump`?::Utiliza un servidor intermedio como proxy para alcanzar un servidor privado mediante SSH. #ssh #card

¿Por qué no se expone directamente el backend a Internet?::Para reducir su superficie de ataque y permitir que solo se acceda desde un punto controlado. #seguridad #card

¿Qué componente controla el acceso al puerto SSH del bastión?::El Security Group asociado al bastión. #aws #security #card

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Cuándo conviene utilizar Session Manager en lugar de un bastión?
- [ ] ¿Cómo se configura `~/.ssh/config` para no escribir siempre `ProxyJump`?

## 🧩 Conexiones potenciales

- [[Amazon VPC (Virtual Private Cloud)]]
- [[Security Groups]]
- [[Amazon EC2 (Elastic Compute Cloud)]]
- [[SSH Keys]]
- [[02 - Subredes y tablas de ruteo]]
- [[05 - Bastion Host y ProxyJump]]

## ✅ Checklist procesamiento

- [ ] Revisar y expandir contenido
- [x] Crear flashcards
- [ ] Hacer el experimento del laboratorio
- [x] Conectar con otras notas
- [ ] Actualizar nivel de comprensión
- [ ] Mover a vault definitivo / Cambiar status a 🌿

## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Ejecutar un acceso mediante `ProxyJump`
- [ ] Dibujar la ruta desde el ordenador hasta el servidor privado
- [ ] Compararlo con AWS Systems Manager Session Manager

## 🔗 Conexiones explicadas

- [[Amazon VPC (Virtual Private Cloud)]] — define la red donde se ubican el
  bastión y los servidores privados.
- [[Security Groups]] — controla qué conexiones SSH puede recibir cada recurso.
- [[SSH Keys]] — permite autenticar al administrador sin compartir contraseñas.
- [[05 - Bastion Host y ProxyJump]] — aplica el concepto directamente en el
  simulador Docker del laboratorio.
