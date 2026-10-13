---
area: Infraestructura
cards-deck: Nube::Docker
created: 2025-11-20
modified: 2026-09-30
nivel-comprension: 💡
dias-para-revision: 25
status: 🌿 Creciendo
tiempo-repaso: 5min
tipo_nota: tecnica
ultima-revision: 2026-09-30
veces-revisado: 4
tiempo-estimado: 20min
proxima-revision: 2026-12-09
resultado-repaso: correcto
intervalo-dias: 70
prioridad: media
innerlevel_card_id: obsidian-data-studies-cloud-docker-docker-md-2026-09-21
innerlevel_last_sync: 2026-09-21
---
# 🐳 DOCKER

**Plataforma de Contenedores**

## ¿Qué es?
- Plataforma para desarrollar, enviar y ejecutar aplicaciones en contenedores
- Aísla aplicaciones del sistema host
- "Funciona en mi máquina" → "Funciona en todas las máquinas"
- Ligero comparado con VMs (comparte kernel del OS)
- ![[Pasted image 20260814100325.png]]

## Conceptos Core
- **Imagen**: Plantilla inmutable (como una clase)
- **Contenedor**: Instancia ejecutable de una imagen (como un objeto)
- **Dockerfile**: Receta para crear una imagen
- **Docker Hub**: Registro público de imágenes
- **Volume**: Almacenamiento persistente
- **Network**: Comunicación entre contenedores

## Filosofía
- Un proceso por contenedor
- Inmutabilidad (reconstruir, no parchear)
- Contenedores son efímeros
- Configuration as Code (Dockerfile)

## Diferencia con VMs
```
VM: Hardware → Hypervisor → [SO + App] + [SO + App]
Docker: Hardware → OS → Docker Engine → [App] + [App]
```

**Ventaja**: Más ligero, arranca en segundos

## 🎴 Flashcards

¿Qué es Docker?::Es una plataforma para desarrollar, enviar y ejecutar aplicaciones en contenedores, aislando la app del sistema host. #card 

¿Qué es una imagen en Docker?::Es una plantilla inmutable que define cómo debe ejecutarse una aplicación. #card 

¿Qué es un contenedor?::Es la instancia ejecutable de una imagen; es como un objeto creado a partir de una clase. #card 

¿Qué es un Dockerfile?::Es la receta que define cómo crear una imagen Docker. #card 

¿Qué es Docker Hub?::Es el registro público donde se almacenan y comparten imágenes de contenedores. #card 

¿Qué es un volume en Docker?::Es un almacenamiento persistente para datos que deben sobrevivir a la vida del contenedor. #card 

¿Qué es una red en Docker?::Es la capa que permite la comunicación entre contenedores y entre estos y el exterior. #card 

¿Cuál es la diferencia principal entre un contenedor y una VM?::Los contenedores comparten el kernel del sistema operativo y son más ligeros; las VMs virtualizan hardware y requieren un SO completo. #card 

¿Qué significa “un proceso por contenedor”?::Cada contenedor debe ejecutar normalmente un único proceso principal, manteniendo aislamiento y simplicidad. #card 

¿Qué es la inmutabilidad en Docker?::Las imágenes no se modifican y, si cambias algo, se reconstruyen; no se parchean en producción. #card 

¿Qué quiere decir “Configuration as Code” en Docker?::La configuración de la aplicación se define en un Dockerfile, lo que hace la ejecución reproducible. #card 

¿Por qué Docker es más ligero que una VM?::Porque comparte el kernel del host y no necesita virtualizar hardware ni un SO completo para cada instancia.#card 

¿Qué ventaja principal tiene Docker sobre un entorno tradicional?::Permite que la app “funcione igual en todas las máquinas” y arranca mucho más rápido.#card 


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
- Docker permite empaquetar una aplicación junto con sus dependencias y configuraciones en una imagen, para ejecutarla dentro de contenedores de forma aislada y reproducible. Los contenedores utilizan el kernel del sistema operativo anfitrión, por lo que no necesitan una máquina virtual completa, aunque sí utilizan el hardware y los recursos de la máquina.
