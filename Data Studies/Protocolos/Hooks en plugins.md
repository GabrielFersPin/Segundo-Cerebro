---
created: 2026-10-14
modified: 2026-11-03
area: Desarrollo / Protocolos
tipo_nota: captura_rapida
status: 🌳 Maduro
nivel-comprension: ✅
proxima-revision: 2027-01-17
ultima-revision: 2026-11-03
veces-revisado: 1
tiempo-repaso: 15min
tipo-captura: concepto
origen: Aprendizaje de desarrollo
innerlevel_card_id: obsidian-area-desarrollo-protocolos-2026-10-29
innerlevel_last_sync: 2026-10-29
intervalo-dias: 75
resultado-repaso: correcto
tiempo-estimado: 10m
---

# Hooks en plugins

> [!info] Contexto captura
> **Fecha**: 2026-10-14
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> Un hook es un punto de extensión del ciclo de vida de una aplicación donde un plugin puede ejecutar lógica propia sin modificar directamente el código principal.

### 🎯 Detalles / Contenido

La aplicación anfitriona define eventos o momentos concretos, por ejemplo:

```text
Antes de iniciar → aplicación → después de iniciar
Antes de ejecutar una tarea → tarea → después de ejecutar la tarea
Antes de guardar → guardado → después de guardar
```

Un plugin registra una función para uno de esos momentos. Cuando el evento ocurre, la aplicación llama al hook:

```python
class Plugin:
    def on_start(self, application):
        print("Plugin iniciado")

    def before_task(self, task):
        return task
```

La aplicación podría ejecutar esos métodos durante su ciclo de vida:

```python
for plugin in plugins:
    plugin.on_start(application)

for plugin in plugins:
    task = plugin.before_task(task)

execute(task)
```

El plugin no controla completamente el flujo. La aplicación anfitriona decide cuándo invocar el hook, qué datos proporcionar y si el resultado puede modificar el comportamiento.

## Tipos de hooks

- **Before hooks**: se ejecutan antes de una operación y pueden validar o modificar la entrada.
- **After hooks**: se ejecutan después de la operación y pueden registrar resultados o liberar recursos.
- **Around hooks**: envuelven una operación y pueden ejecutar código antes y después de ella.
- **Error hooks**: reaccionan ante errores, registran información o transforman una excepción.

## Hooks frente a conceptos parecidos

| Concepto | Función |
| --- | --- |
| Hook de plugin | Punto de extensión dentro del ciclo de vida de una aplicación |
| Git hook | Script local que Git ejecuta ante eventos como commit o push |
| Webhook | Petición HTTP que un servicio envía a otro cuando ocurre un evento |
| React Hook | Función de React para utilizar estado y ciclo de vida en componentes |
| Callback | Función entregada a otra función para que la invoque después |

Todos pueden reaccionar a eventos, pero pertenecen a contextos distintos.

## Diseño seguro de hooks

Un sistema de plugins debe definir claramente:

- Qué hooks existen y en qué orden se ejecutan.
- Qué argumentos recibe cada hook.
- Si el plugin puede modificar los datos o solo observarlos.
- Cómo se gestionan errores y tiempos de ejecución.
- Qué permisos tiene el plugin.
- Cómo se evita que un plugin malicioso acceda a secretos o datos no autorizados.

Los hooks aportan flexibilidad, pero también pueden complicar el flujo de ejecución. Demasiados hooks o efectos secundarios ocultos dificultan probar y depurar la aplicación.

## 🔑 Keywords / Conceptos clave

`hook`, `plugin`, `ciclo de vida`, `punto de extensión`, `callback`, `before hook`, `after hook`, `webhook`, `Git hook`

> [!note] Para RAG
> Un hook de plugin es un punto controlado del ciclo de vida de una aplicación donde un plugin puede ejecutar lógica propia. Es una forma de extender el comportamiento sin modificar el núcleo de la aplicación.

## 🎴 Flashcards

¿Qué es un hook en un sistema de plugins?::Un punto de extensión del ciclo de vida donde la aplicación anfitriona invoca lógica proporcionada por un plugin.

¿Quién decide cuándo se ejecuta un hook?::La aplicación anfitriona, porque controla el ciclo de vida y define los eventos disponibles.

¿Qué diferencia hay entre un before hook y un after hook?::El before hook se ejecuta antes de una operación; el after hook se ejecuta después.

¿Qué es un around hook?::Un hook que envuelve una operación y permite ejecutar lógica antes y después de ella.

¿Un webhook y un hook de plugin son lo mismo?::No. Un webhook suele ser una petición HTTP entre servicios; un hook de plugin es un punto de extensión dentro del ciclo de vida de una aplicación.

Un plugin extiende una aplicación mediante ==puntos de extensión== definidos por la aplicación anfitriona. #plugins #hooks

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Cómo se registra un plugin de forma dinámica?
- [ ] ¿Cómo se aíslan los plugins para limitar sus permisos?
- [ ] ¿Cómo se ordenan varios plugins que utilizan el mismo hook?

## 🧩 Conexiones potenciales

- [[Git_Sistema_Control_Versiones]]
- [[FastMCP - Ejemplo de implementación]]
- [[FastMCP vs FastAPI]]
- [[MCP - Model Context Protocol]]
- [[CrewAI]]
- [[HTTP]]

## ✅ Checklist procesamiento

- [x] Revisar y expandir contenido
- [x] Crear flashcards si es necesario
- [ ] Hacer un ejercicio creando un plugin con `before_task`
- [x] Conectar con otras notas
- [ ] Actualizar nivel de comprensión

## 💭 Notas adicionales / Ideas rápidas

Los hooks son una forma de inversión de control: el plugin entrega funciones, pero la aplicación decide cuándo ejecutarlas.

Tags: #desarrollo #plugins #hooks #arquitectura #protocolos #captura-rapida
