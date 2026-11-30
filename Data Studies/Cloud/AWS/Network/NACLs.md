---
area: "AWS / Redes"
tipo_nota: "captura_rapida"
status: "creciendo"
nivel-comprension: "dominado"
proxima-revision: 2026-11-10
tiempo-repaso: "5min"
created: 2026-10-13
modified: 2026-11-03
innerlevel_card_id: "obsidian-area-aws-redes-2026-11-30"
innerlevel_last_sync: 2026-11-30
---

# Network ACLs (NACLs)

> [!info] Contexto
> **Área**: AWS / Redes
> **Fecha**: 2026-10-13

---

## 📝 Captura principal

> [!tip] Lo más importante
> Una Network ACL (NACL) es un firewall opcional y stateless que controla el tráfico entrante y saliente de una subred dentro de una Amazon VPC.

### 🎯 Detalles / Contenido

Una NACL se asocia a una o varias subredes. Sus reglas pueden permitir o denegar tráfico según:

- Número de regla.
- Tipo de protocolo.
- Rango de IP de origen o destino.
- Puerto o rango de puertos.
- Dirección del tráfico: inbound u outbound.
- Acción: `ALLOW` o `DENY`.

Las reglas se evalúan en orden ascendente y se aplica la primera que coincide con el tráfico. Por eso conviene dejar números bajos para las reglas más específicas y reservar números altos para reglas generales.

## Stateless frente a stateful

NACLs son **stateless**: no recuerdan las conexiones. Si se permite una conexión entrante, también debe permitirse explícitamente el tráfico de respuesta en las reglas outbound. Lo mismo ocurre a la inversa.

Por ejemplo, para permitir una conexión TCP entrante a un servidor web, hay que considerar:

```text
Inbound: permitir TCP 443 desde los clientes
Outbound: permitir el tráfico de respuesta hacia los clientes
```

El rango de puertos efímeros del cliente puede ser necesario en las reglas de retorno, según el flujo y la configuración del sistema operativo.

## NACL por defecto y personalizada

- **Default NACL**: se crea con la VPC y permite todo el tráfico entrante y saliente mientras no se modifique.
- **Custom NACL**: comienza denegando el tráfico hasta que se añadan reglas `ALLOW` explícitas. Puede añadirse una regla `DENY` para bloquear un rango o puerto concreto.
- Existe una regla `*` implícita al final. Si ningún número de regla coincide, el tráfico se deniega.

Una NACL puede proporcionar una barrera adicional para una subred pública o privada, pero no sustituye a los Security Groups ni a una estrategia completa de seguridad.

## NACLs frente a Security Groups

| Característica | NACL | Security Group |
| --- | --- | --- |
| Alcance | Subred | Interfaz de red o instancia |
| Estado | Stateless | Stateful |
| Reglas | Permitir y denegar | Solo permitir |
| Orden | Primera regla coincidente | Se evalúan las reglas permitidas |
| Aplicación | Entrante y saliente | Entrante y saliente |
| Uso habitual | Bloqueos o controles a nivel de subred | Acceso normal a recursos concretos |

Una petición hacia una instancia debe superar ambas capas cuando las dos están configuradas: la NACL de la subred y el Security Group de la interfaz de red.

## Ejemplo conceptual

Supón una subred pública con un servidor web:

```text
NACL inbound:
100 ALLOW TCP 443 desde 0.0.0.0/0
110 DENY  TCP 22 desde 203.0.113.0/24

NACL outbound:
100 ALLOW TCP puertos efímeros hacia 0.0.0.0/0
```

El ejemplo permite HTTPS y bloquea SSH desde un rango concreto, pero en una configuración real también hay que definir correctamente las reglas de retorno y las reglas del Security Group.

## 🔑 Keywords / Conceptos clave

`NACL`, `Network ACL`, `VPC`, `subnet`, `stateless`, `ALLOW`, `DENY`, `reglas numeradas`, `puertos efímeros`, `Security Group`

> [!note] Para RAG
> Las NACLs son firewalls stateless asociados a subredes de una VPC. Permiten o deniegan tráfico inbound y outbound mediante reglas numeradas; a diferencia de Security Groups, requieren reglas explícitas para ambos sentidos.

## 🎴 Flashcards

¿Qué es una NACL?::Un firewall stateless asociado a una subred que controla el tráfico entrante y saliente de una VPC.

¿Cuál es el alcance de una NACL?::Una o varias subredes dentro de una VPC.

¿Qué significa que una NACL sea stateless?::Que no recuerda las conexiones; el tráfico de ida y vuelta debe permitirse explícitamente.

¿Qué acciones pueden tener las reglas de una NACL?::`ALLOW` o `DENY`.

¿Cómo se evalúan las reglas de una NACL?::En orden numérico ascendente y se aplica la primera regla que coincide.

¿Qué ocurre si ningún número de regla coincide con el tráfico?::Se aplica la regla `*` implícita y el tráfico se deniega.

¿Cuál es una diferencia importante entre NACLs y Security Groups?::Las NACLs operan a nivel de subred, son stateless y permiten reglas DENY; los Security Groups operan sobre interfaces o instancias, son stateful y solo permiten reglas ALLOW.

Una NACL controla el tráfico a nivel de ==subred==, mientras que un Security Group controla el acceso a nivel de recurso o interfaz de red. #aws #networking

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Qué puertos efímeros necesita permitir cada sistema operativo?
  - En una NACL (stateless), los puertos efímeros son obligatorios en las reglas *outbound* para permitir el retorno de paquetes al cliente. Rango Linux moderno: `32768–60999`; Windows Server: `49152–65535`; ALB / NAT Gateway y recomendación general en AWS: `1024–65535`.
- [ ] ¿Cómo se configura una NACL con AWS CLI o Boto3?
  - **AWS CLI:** `aws ec2 create-network-acl`, `create-network-acl-entry` (con `--rule-number`, `--protocol tcp`, `--cidr-block`, `--port-range`, `--rule-action allow/deny`, `--ingress` / `--egress`), y `replace-network-acl-association`.
  - **Boto3 (Python):** `ec2.create_network_acl(VpcId=...)` y `ec2.create_network_acl_entry(NetworkAclId=..., RuleNumber=..., Protocol='6', RuleAction='allow', Egress=False, CidrBlock='0.0.0.0/0', PortRange={'From': 443, 'To': 443})`.
- [ ] ¿En qué casos conviene bloquear con una NACL en lugar de modificar el Security Group?
  - **Reglas DENY explícitas:** Los Security Groups solo admiten reglas `ALLOW`. Para bloquear IPs atacantes o rangos CIDR comprometidos, es obligatorio usar una regla `DENY` prioritaria en la NACL.
  - **Defensa perimetral temprana:** Filtra el tráfico antes de que llegue a las interfaces de red (ENI) de las instancias, reduciendo consumo de CPU y evitando que el SO procese paquetes maliciosos.
  - **Gobernanza y SecOps:** Los equipos de infraestructura y seguridad fijan políticas a nivel de subred para prevenir aperturas accidentales en Security Groups gestionados por desarrolladores.
  - **Aislamiento / Cuarentena:** Bloqueo o aislamiento masivo e instantáneo de toda una subred ante un incidente.

## 🧩 Conexiones potenciales

- [[Amazon VPC (Virtual Private Cloud)]]
- [[Security Groups]]
- [[Cidr]]
- [[Firewall]]
- [[SSH Keys]]
- [[Amazon EC2 (Elastic Compute Cloud)]]
- [[Boto3]]
- [[AWS - Seguridad Compliance y Gobernanza]]

## ✅ Checklist procesamiento

- [x] Revisar y expandir contenido
- [x] Crear flashcards si es necesario
- [ ] Hacer un ejercicio comparando NACL y Security Group
- [x] Conectar con otras notas
- [x] Actualizar nivel de comprensión

## 💭 Notas adicionales / Ideas rápidas

Una NACL es una capa de control de red a nivel de subred. Para el acceso habitual a una instancia, normalmente se configura primero el Security Group y se utiliza la NACL como control adicional.

Tags: #aws #vpc #nacl #redes #seguridad #captura-rapida
