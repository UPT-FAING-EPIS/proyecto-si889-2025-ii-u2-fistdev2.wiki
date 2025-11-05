
# 📚 EvoLearn — Wiki Oficial

Bienvenido a la wiki de **EvoLearn**, la aplicación móvil diseñada para ayudarte a **organizar**, **resumir** y **aprender** mejor usando Inteligencia Artificial 🤖📘.

> **Objetivo:** Convertir PDFs en conocimiento útil mediante resúmenes inteligentes y quizzes interactivos.

---

[![Estado del Proyecto](https://img.shields.io/badge/Estado-MVP%20en%20Desarrollo-blue)](./Roadmap.md)
[![Plataforma](https://img.shields.io/badge/Plataforma-Android-green)](https://developer.android.com/)
[![Tecnología Principal](https://img.shields.io/badge/Frontend-Flutter-blue)](https://flutter.dev/)

## 🧠 ¿Qué es EvoLearn?

EvoLearn facilita el estudio permitiendo:

- Subir y organizar **PDFs** en directorios 🗂️
- Generar **resúmenes automáticos** (general o detallado) 📝
- Crear y responder **quizzes inteligentes** 🧩
- Reforzar memoria y comprensión antes de exámenes 🎯

EvoLearn está diseñada para **estudiantes** de cualquier nivel (universitario, escolar, formación continua) que:
1.  Manejan una gran cantidad de material de estudio en formato PDF.
2.  Enfrentan dificultades para repasar o realizar resúmenes de manera eficiente.
3.  Buscan métodos de autoevaluación activa para prepararse para exámenes o exposiciones.
---

## 📎 Secciones de la Wiki

| Página | Descripción |
|-------|-------------|
| 👉 [Instalación](./Instalacion.md) | Guía para instalar el frontend y backend |
| 🎮 [Manual de Usuario](./Manual-de-Usuario.md) | Cómo usar EvoLearn paso a paso |
| 🧩 [Arquitectura](./Arquitectura.md) | Tecnologías, módulos y estructura |
| 🔮 [Roadmap / Futuras Versiones](./Roadmap.md) | Evolución planeada y nuevas características |
| ❓ [FAQ](./FAQ.md) | Preguntas frecuentes |

---
## 🛠️ Stack Tecnológico (MVP)

EvoLearn se sustenta en tecnologías modernas que aseguran escalabilidad y rendimiento móvil:

| Componente | Tecnología Principal | Justificación |
| :--- | :--- | :--- |
| **Plataforma** | Android | Plataforma de destino principal definida por el proyecto. |
| **Frontend Móvil** | **Flutter (Dart)** | Permite un desarrollo rápido, multiplataforma y una interfaz de usuario fluida. |
| **Backend/API** | *(Definido por el equipo)* | Gestión de la lógica de negocio, autenticación y procesamiento de PDFs para la IA. |
| **Servicios Cloud** | Firebase (o similar) | Facilita la autenticación segura, el almacenamiento de archivos (Storage) y la base de datos (Firestore). |
| **Análisis** | Inteligencia Artificial (LLM) | Núcleo del valor del proyecto: procesamiento de lenguaje natural para resúmenes y quizzes. |

---
## 🔥 Flujo de Funcionalidades Clave

EvoLearn ofrece un ciclo de estudio activo y automatizado en una sola plataforma:

* **Autenticación y Organización:** Registro y Login seguro, seguido de la **Gestión de Directorios** para organizar tus PDFs.
* **Análisis Inteligente por IA:** Selecciona un PDF y genera instantáneamente un resumen (**general o detallado**), guardado automáticamente en formato **.md**.
* **Repaso Activo y Evaluación:** Convierte el archivo de resumen (`.md`) en un **quiz interactivo**. Responde y revisa las respuestas con su **justificación detallada** para asegurar el aprendizaje.

```mermaid
flowchart TD
A[Usuario Inicia Sesión] --> B{Pantalla Principal / Directorios};
B --> C[Subir PDF al Directorio Actual];
C --> D[Opción 'Analizar' PDF];
D --> E{Seleccionar: Resumen General o Detallado};
E --> F[IA Genera Resumen en Formato .md];
F --> G[Opción 'Generar Quiz'];
G --> H[Responder Quiz];
H --> I[Revisar Respuestas y Justificaciones];
I --> J[Refuerzo de la Comprensión];
```

---

## 💡 Contribuir

¡Agradecemos tu interés en mejorar EvoLearn!

Si deseas contribuir con código, reportar *bugs* o sugerir nuevas características, consulta la página [Guía de Contribución](./CONTRIBUTING.md).

¡Construyamos juntos el futuro del estudio! ✨
