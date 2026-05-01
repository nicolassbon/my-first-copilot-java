# 🧩 Modos del Copiloto (Ask, Edit, Plan, Agent y Study) - Java UI Edition

![Java](https://img.shields.io/badge/Java-UI-orange)
![IA](https://img.shields.io/badge/IA-Asistente%20Inteligente-blue)
![Prompt](https://img.shields.io/badge/Prompt-engineering-yellow)

Este Copiloto ofrece diferentes **modos de interacción** para que elijas cómo querés trabajar en tu aplicación Java con Interfaz Gráfica (Swing, JavaFX, Spring MVC): desde **sacarte dudas sin tocar el código**, hasta **editar partes específicas**, **planificar refactors grandes** o **delegar tareas más complejas**.

La idea es simple: seleccionás el modo que mejor se adapte a lo que necesitás hacer en el momento y ganás velocidad sin perder el control.

---

# ❓ Ask
El modo **Ask** es para hacer preguntas y entender cosas, **sin alterar tu código**. Podés preguntar sobre una vista específica, un error en el hilo de la UI, un concepto de MVC/MVVM o un stack trace.

El Copiloto lee el contexto del proyecto y responde como un **"mentor técnico senior"**, explicando qué pasa y por qué. **No modifica nada**, solo analiza y explica.

📄 **Prompt:** [prompts/prompt-ask.md](prompts/prompt-ask.md)

---

# ✏️ Edit
El modo **Edit** sirve para **alterar código existente**. Seleccionás un fragmento (por ejemplo un controlador de JavaFX o un JFrame), decís qué querés cambiar y el Copiloto aplica la modificación directamente.

Ideal para:
- Refactors (separar lógica de vista)
- Ajustes de lógica de negocio
- Cambios de estilo y componentes UI
- Mejoras de rendimiento en el hilo principal
- Manejo de excepciones

El enfoque acá es: **"agarrá esto que ya existe y transformalo"**.

📄 **Prompt:** [prompts/prompt-edit.md](prompts/prompt-edit.md)

---

# 🧭 Plan
Cuando pedís algo más complejo (como rediseñar una pantalla entera o cambiar el patrón arquitectónico), el Copiloto entra en un modo de **planificación**, donde **piensa y describe los pasos antes de ponerse a escribir código**.

Él:
- Divide el problema en etapas
- Explica qué va a hacer
- Ejecuta solo después de tu OK

Muy útil para **cambios grandes**, **nuevas features** o cuando querés **validar el enfoque** arquitectónico antes de meter mano.

📄 **Prompt:** [prompts/prompt-plan.md](prompts/prompt-plan.md)

---

# 🤖 Agent
El **Agent** es el modo más "autónomo". Puede **navegar por el proyecto**, **crear archivos** (.java, .fxml, .xml), **modificar múltiples puntos** y **mantener el contexto entre pasos**, como si fuera un dev Jr/Ssr trabajando con vos.

Le das un objetivo (ej.: "implementar un CRUD de Usuarios con tabla en JavaFX") y decide qué crear (Modelo, Vista, Controlador, DAO) para lograrlo.

📄 **Prompt:** [prompts/prompt-agent.md](prompts/prompt-agent.md)

---

# 📚 Study
El modo **Study** está enfocado en el **aprendizaje activo**, no solo en escupir código.

En vez de simplemente explicar o ejecutar, el copiloto:
- Te enseña y guía tu razonamiento sobre Java, hilos y UI
- Destaca conceptos y trade-offs (ej. JavaFX vs Swing)
- Hace preguntas reflexivas
- Avanza gradualmente en dificultad

Funciona casi como un **tutor particular de Java**.

📄 **Prompt:** [prompts/prompt-study.md](prompts/prompt-study.md)

---

# 🧠 Resumen mental rápido
- **Ask** → entender  
- **Plan** → planificar antes de actuar  
- **Edit** → cambiar código  
- **Agent** → ejecutar tareas grandes solo  
- **Study** → entendimiento activo