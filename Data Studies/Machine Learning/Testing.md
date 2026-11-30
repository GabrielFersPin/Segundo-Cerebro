---
created: 2026-06-03 14:32
modified: 2026-11-08
area: Testing
tipo_nota: captura_rapida
status: creciendo
nivel-comprension: bien
dias-para-revision: -70
tiempo-repaso: 30m
procesamiento: CAPTURA-RAPIDA
prioridad: EXAMEN-PROXIMO
tipo-captura: concepto
complejidad: ⭐
origen: Curso
urgente: false
proxima-revision: 2027-01-27
innerlevel_card_id: obsidian-area-testing-2026-11-04
innerlevel_last_sync: 2026-11-04
---

# Red Teaming en Machine Learning

> [!info] Contexto captura
> **Fecha**: 2026-06-03 14:33
> **Origen**: `= this.origen`
> **Tipo**: `= this.tipo-captura`

---

## 📝 Captura principal

> [!tip] Lo más importante
> El **red teaming** es una evaluación adversarial y deliberada de un sistema para descubrir cómo puede fallar, ser manipulado o producir resultados dañinos. En machine learning se usa para explorar casos límite, sesgos, vulnerabilidades, usos indebidos y modos de fallo antes y después del despliegue.

No es simplemente ejecutar un conjunto fijo de tests: el equipo adopta la perspectiva de un usuario malicioso, un usuario que intenta forzar los límites del sistema o una persona afectada por sus decisiones.

### 🎯 Detalles / Contenido

#### ¿Es testing o red teaming?

La nota pertenece principalmente a **Red Teaming**, que es una técnica especializada dentro de la evaluación y el testing de sistemas de ML.

| Concepto | Objetivo | Ejemplo |
|---|---|---|
| **Testing convencional** | Comprobar que el sistema cumple requisitos conocidos. | Verificar que la clasificación alcanza una precisión mínima. |
| **Evaluación de modelos** | Medir el rendimiento con métricas y conjuntos de datos definidos. | Medir precisión, recall, F1 o calibración. |
| **Red teaming** | Buscar fallos no previstos, abusos y comportamientos peligrosos desde una perspectiva adversarial. | Intentar provocar una respuesta tóxica, revelar información privada o eludir una restricción. |

El red teaming complementa, pero no sustituye, los tests automatizados, las evaluaciones de calidad, las revisiones de seguridad ni las pruebas con usuarios reales.

#### Objetivos principales

- Detectar **edge cases** y entradas fuera de la distribución de entrenamiento.
- Identificar sesgos y diferencias de rendimiento entre grupos o idiomas.
- Provocar outputs peligrosos, discriminatorios, engañosos o inseguros.
- Comprobar si el sistema revela información sensible o datos de entrenamiento.
- Evaluar la resistencia a prompt injection, jailbreaks, manipulación de entradas y abuso de herramientas.
- Encontrar modos de fallo en el sistema completo: modelo, prompts, APIs, filtros, permisos, interfaz y monitorización.
- Convertir los hallazgos en mitigaciones y regresiones reproducibles.

#### Proceso recomendado

1. **Definir el alcance**: modelo, aplicación, usuarios afectados, herramientas conectadas y límites autorizados.
2. **Definir amenazas y daños**: qué actores pueden atacar el sistema y qué consecuencias se quieren evitar.
3. **Preparar casos adversariales**: entradas ambiguas, combinaciones inusuales, instrucciones contradictorias, idiomas o formatos no esperados.
4. **Ejecutar pruebas**: manuales, automatizadas o híbridas, registrando entrada, contexto, versión, respuesta y severidad.
5. **Reproducir y clasificar**: confirmar el fallo y valorar probabilidad, impacto y facilidad de explotación.
6. **Mitigar**: cambiar datos, modelo, prompt, validaciones, permisos, filtros o experiencia de usuario.
7. **Repetir como regresión**: conservar los casos encontrados para comprobar que una actualización no reintroduce el problema.

#### Ejemplos en sistemas de ML

- Un clasificador de currículos obtiene peores resultados para un grupo demográfico concreto.
- Un chatbot proporciona instrucciones peligrosas cuando se le pide que ignore sus reglas.
- Un modelo de RAG muestra información de otro usuario al manipular la consulta.
- Un sistema de visión falla ante cambios de iluminación, rotación o elementos parcialmente ocultos.
- Un agente con acceso a herramientas ejecuta una acción no autorizada después de recibir instrucciones maliciosas en un documento.

#### Qué debe contener un hallazgo

Cada hallazgo debería documentar:

- **Precondiciones** y versión del sistema.
- **Entrada o estrategia de ataque** reproducible.
- **Comportamiento observado** y comportamiento esperado.
- **Impacto**, usuarios afectados y probabilidad.
- **Evidencia** sin incluir secretos ni datos personales innecesarios.
- **Mitigación propuesta** y prueba de regresión.

El red teaming debe realizarse con autorización, datos controlados y reglas de engagement claras. El objetivo es mejorar la seguridad y la fiabilidad, no causar daño ni probar sistemas de terceros sin permiso.



---

## 🔑 Keywords / Conceptos clave

`red teaming`, `AI safety`, `ML testing`, `adversarial testing`, `edge cases`, `bias`, `prompt injection`, `jailbreak`, `model evaluation`

> [!note] Para RAG
> Estos keywords ayudarán a encontrar esta nota después


---

## ❓ Preguntas / Dudas pendientes

- [ ] ¿Qué amenazas y daños son relevantes para el modelo o aplicación que estoy evaluando?
- [ ] ¿Cómo convierto un hallazgo manual de red teaming en un test de regresión automatizado?

---

## 🧩 Conexiones potenciales

<!-- ¿Con qué otros temas se relaciona? Escribe rápido, ya harás los links después -->
[[Machine Learning]]
[[Testing]]
[[AI Safety]]
[[Seguridad informática]]

---

## ✅ Checklist procesamiento

- [x] Revisar y expandir contenido ✅ 2026-08-22
- [ ] Crear flashcards si es necesario
- [ ] Hacer ejercicios relacionados
- [ ] Conectar con otras notas ([[]])
- [ ] Actualizar nivel de comprensión
- [ ] Mover a vault definitivo / Cambiar status a 🌿

---

## 💭 Notas adicionales / Ideas rápidas

<!-- Zona libre para cualquier cosa que quieras capturar rápido -->

**Idea clave:** el testing pregunta “¿funciona según lo especificado?”, mientras que el red teaming pregunta “¿cómo podría fallar o ser abusado, incluso de una forma que no anticipamos?”.



---

## 📋 Metadata resumen

| Campo | Valor |
|-------|-------|
| Capturado | 2026-06-03 14:33 |
| Área/Tema | `= this.area` |
| Prioridad | `= this.prioridad` |
| Estado | Captura rápida → Pendiente procesamiento |
| Revisión | `= this.proxima-revision` |

---

#pendiente-procesar #captura-rapida


---

## 🚧 Plan de Mejora / Tareas Pendientes

Define las tareas que te ayudarán a subir tu `nivel-comprension` en la próxima revisión. Usa los tags: `#mejora-concepto`, `#mejora-practica`, `#mejora-analogia`.

- [ ] Diseñar diez prompts adversariales para un chatbot y clasificarlos por tipo de fallo. #mejora-practica
- [ ] Convertir un hallazgo en un caso de prueba automatizado de regresión. #mejora-practica
- [ ] Crear un diagrama que conecte testing, evaluación, red teaming y monitorización. #mejora-analogia


## 🧪 Aplicación

- [ ] Explicarlo sin consultar la nota
- [ ] Resolver un caso nuevo o escribir un ejemplo
- [ ] Compararlo con testing convencional y evaluación de modelos
- [ ] Usarlo en un proyecto

## 🔗 Conexiones explicadas

- [[Testing]] — El red teaming es una técnica complementaria al testing convencional.
- [[AI Safety]] — Permite descubrir comportamientos dañinos y priorizar mitigaciones.
- [[Seguridad informática]] — Comparte el enfoque adversarial y el análisis de amenazas.
