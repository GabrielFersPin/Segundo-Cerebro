---
created: 2026-10-13
modified: 2026-11-03
area: AWS / Desarrollo
tipo_nota: captura_rapida
status: 🌿 Creciendo
nivel-comprension: 💡
proxima-revision: 2027-01-12
ultima-revision: 2026-11-03
veces-revisado: 2
tiempo-repaso: 5min
tipo-captura: concepto
origen: Aprendizaje AWS
flashcards:
  q-29kb:
    nid: 1791888089028
    hash: 6mu2m9iy
    sync: 3q93w46f
  q-4hb3:
    nid: 1791888089074
    hash: 32fmxmcf
    sync: z9x7jyk4
  q-8kyt:
    nid: 1791888089094
    hash: kp2h487k
    sync: bnqsn7xc
  q-aets:
    nid: 1791888089125
    hash: fpkiczp5
    sync: bnkzipdt
  q-nnd4:
    nid: 1791888089143
    hash: msbxzirj
    sync: ug3dmgc3
  q-2xux:
    nid: 1791888089174
    hash: xtti8trz
    sync: q7kfdhgk
  q-kkxm:
    nid: 1791888089193
    hash: aeua7r2x
    sync: rs5gswcg
  q-6xhu:
    nid: 1791888089224
    hash: gm52nyed
    sync: afgvsia8
intervalo-dias: 70
resultado-repaso: correcto
tiempo-estimado: 20min
innerlevel_card_id: obsidian-area-aws-desarrollo-2026-10-29
innerlevel_last_sync: 2026-10-29
---
****
# SSH Keys

> [!info] Contexto captura
> **Fecha**: 2026-10-13
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> Las SSH Keys permiten autenticarse contra un servidor mediante criptografía asimétrica, sin enviar una contraseña durante la conexión.

### 🎯 Detalles / Contenido

Un par de claves SSH contiene:

- **Clave privada**: permanece en el equipo del usuario. Nunca debe compartirse ni subirse a Git.
- **Clave pública**: se instala en el servidor o servicio al que queremos acceder.

La conexión funciona porque el servidor usa la clave pública para comprobar una prueba firmada con la clave privada. La clave privada no necesita salir del equipo del usuario.

## Crear un par de claves

Actualmente se suele utilizar Ed25519:

```bash
ssh-keygen -t ed25519 -C "tu-correo@example.com"
```

El comando crea normalmente:

```text
~/.ssh/id_ed25519       # clave privada
~/.ssh/id_ed25519.pub   # clave pública
```

Es recomendable proteger la clave privada con una passphrase. Sus permisos deben impedir que otros usuarios del sistema puedan leerla:

```bash
chmod 600 ~/.ssh/id_ed25519
```

## Conectarse a una instancia EC2

En EC2, el **key pair** se selecciona al lanzar la instancia. La clave pública se configura en la instancia y el usuario conserva el archivo privado autorizado para conectarse.

```bash
ssh -i ~/.ssh/mi-keypair.pem ec2-user@<public-dns-or-ip>
```

El usuario depende de la imagen utilizada, por ejemplo `ec2-user` para Amazon Linux o `ubuntu` para Ubuntu. Además, el [[Security Groups]] debe permitir tráfico TCP en el puerto 22 desde una fuente restringida, preferiblemente la IP o red que realmente necesite acceder.

La instancia debe tener conectividad de red mediante su [[Amazon VPC (Virtual Private Cloud)]], subred y rutas apropiadas. Un puerto 22 permitido en el Security Group no garantiza por sí solo que la instancia sea accesible.

## Usar un agente SSH

Un agente puede mantener temporalmente la clave desbloqueada para no introducir la passphrase en cada conexión:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh -T git@github.com
```

El agente no sustituye la protección de la clave privada. Debe utilizarse con cuidado, especialmente en equipos compartidos.

## Relación con AWS y desarrollo

- [[Amazon EC2 (Elastic Compute Cloud)]]: utiliza key pairs para el acceso inicial por SSH.
- [[Security Groups]]: controla si el puerto 22 puede recibir conexiones.
- [[Amazon VPC (Virtual Private Cloud)]]: proporciona la red donde vive la instancia.
- [[AWS CloudFormation]]: puede declarar instancias y key pair names como infraestructura, pero no debe contener claves privadas.
- [[Boto3]]: permite automatizar recursos EC2, aunque la autenticación de AWS mediante Boto3 usa credenciales o roles de AWS, no una clave SSH.
- [[Git_Sistema_Control_Versiones]]: una clave SSH también puede autenticar operaciones Git contra un repositorio remoto.
- [[HTTP]]: SSH no es HTTP; normalmente utiliza TCP y el puerto 22, mientras que HTTP utiliza otros puertos y protocolos de aplicación.

## 🔑 Keywords / Conceptos clave

`SSH`, `clave pública`, `clave privada`, `key pair`, `ssh-keygen`, `ssh-agent`, `EC2`, `puerto 22`, `Security Group`

> [!note] Para RAG
> SSH autentica usuarios mediante un par de claves asimétricas. En EC2, la clave pública se asocia a la instancia y la clave privada permite conectarse; el Security Group debe permitir el puerto 22 desde una fuente controlada.

## 🎴 Flashcards

¿Cuál es la diferencia entre una clave SSH pública y una privada?::La clave pública se comparte con el servidor; la clave privada permanece protegida en el equipo del usuario y demuestra su identidad.
^q-29kb

¿Qué archivo no debe compartirse ni subirse a Git?::La clave privada SSH, por ejemplo `~/.ssh/id_ed25519` o un archivo `.pem` de EC2.
^q-4hb3

¿Para qué sirve `ssh-keygen`?::Para generar un par de claves SSH, normalmente una clave privada y su clave pública asociada.
^q-8kyt

¿Qué permite el parámetro `-i` en el comando `ssh`?::Indicar el archivo de identidad, es decir, la clave privada que se utilizará para autenticarse.
^q-aets

¿Qué relación existe entre un key pair de EC2 y SSH?::EC2 instala o registra la clave pública del key pair en la instancia y el usuario utiliza la clave privada correspondiente para conectarse por SSH.
^q-nnd4

¿Qué debe permitir un Security Group para una conexión SSH?::Tráfico TCP entrante en el puerto 22 desde una fuente restringida y necesaria.
^q-2xux

¿Para qué sirve `ssh-agent`?::Para mantener temporalmente una clave desbloqueada y evitar introducir su passphrase en cada conexión.
^q-kkxm

SSH utiliza criptografía ==asimétrica== con una clave pública y una clave privada. #ssh #seguridad
^q-6xhu

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Cómo se configura `~/.ssh/config` para usar nombres cortos y distintas claves?
- [ ] ¿Cuál es la diferencia entre una clave SSH para EC2 y una credencial de AWS para Boto3?

## 🧩 Conexiones potenciales

- [[Amazon EC2 (Elastic Compute Cloud)]]
- [[Security Groups]]
- [[Amazon VPC (Virtual Private Cloud)]]
- [[AWS CloudFormation]]
- [[Boto3]]
- [[Git_Sistema_Control_Versiones]]
- [[HTTP]]

## ✅ Checklist procesamiento

- [x] Revisar y expandir contenido
- [x] Crear flashcards si es necesario
- [ ] Hacer un ejercicio generando una clave de prueba
- [x] Conectar con otras notas
- [ ] Actualizar nivel de comprensión

## 💭 Notas adicionales / Ideas rápidas

No se deben incluir claves privadas reales en esta nota. Los ejemplos usan nombres y rutas ficticias.

Tags: #aws #ssh #seguridad #ec2 #redes #desarrollo #captura-rapida


---

## 🚧 Plan de Mejora / Tareas Pendientes

Define las tareas que te ayudarán a subir tu `nivel-comprension` en la próxima revisión. Usa los tags: `#mejora-concepto`, `#mejora-practica`, `#mejora-analogia`.

- [ ] Tarea para aclarar una duda de concepto. Usa #mejora-concepto
- [ ] Tarea para implementar un ejercicio práctico. Usa #mejora-practica
- [ ] Tarea para crear una analogía o diagrama. Usa #mejora-analogia
