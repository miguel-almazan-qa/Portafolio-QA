# 🧪 Portafolio de QA Engineering | Miguel Ángel Almazán Marín

¡Hola! Soy **Miguel Ángel Almazán Marín**, **QA Engineer** e **Ingeniero en Sistemas Computacionales** con maestría en Administración de Negocios (MBA). Combino experiencia práctica en **aseguramiento de calidad de software (Web, Mobile y APIs)** con una trayectoria transferible de más de 15 años en auditoría de calidad (ISO 9001), análisis de datos y optimización de procesos.

Mi enfoque integra rigor analítico, pensamiento preventivo y documentación estructurada con herramientas modernas de **testing manual, validación de APIs y automatización**.

📫 **Contacto:** [LinkedIn](https://www.linkedin.com/in/miguel-angel-almazan-marin-qa) | 📧 miguel.almazan.qa@gmail.com

---

## 🚀 Acceso Rápido a Proyectos Destacados

| Proyecto | Enfoque de Testing | Stack Principal | Enlace Directo |
| :--- | :--- | :--- | :--- |
| **1. Urban Scooter (Proyecto Final)** | QA Integral (Web UI, Mobile APK, API REST & SQL) | Jira, Postman, DevTools, Android Studio, SQL, SSH | [Ver Evidencias y Matrices (Sheets)](https://docs.google.com/spreadsheets/d/1UZcQYMtE6Dtq2kpegKfac_5wJ0OfkbgA/edit?gid=367891036#gid=367891036) |
| **2. Urban Routes** | Automatización UI End-to-End (E2E) | Python, Selenium WebDriver, Pytest, POM | [Ver Repositorio en GitHub](https://github.com/miguel-almazan-qa/qa-project-Urban-Routes-es) |
| **3. Urban Grocers** | Automatización y Pruebas de API REST | Python, Pytest, Requests, Postman, JSON | [Ver Repositorio en GitHub](https://github.com/miguel-almazan-qa/qa-project-Urban-Grocers-app-es) |

---

## 🛠️ Stack Técnico y Herramientas
- **Automatización:** Python, Selenium WebDriver, Pytest, Page Object Model (POM)
- **APIs & Redes:** Postman, Requests, Charles Proxy, DevTools, JSON, XML/XSD
- **Bases de Datos & Servidores:** SQL (PostgreSQL), Terminal CLI, SSH
- **Testing & Gestión:** Pruebas Funcionales, Regresión, Exploratorias, Móviles (Android Studio / Dispositivos reales), Diseño de Casos de Prueba, Jira, Git/GitHub

---

## 📂 Detalle de Proyectos

### 1. 🛴 Aseguramiento de Calidad Integral (Web, Mobile & API) — Urban Scooter (Proyecto Final)
- **Contexto y objetivo:** Validar de principio a fin el ecosistema digital de *Urban Scooter* (plataforma web de alquiler de scooters eléctricos, aplicación móvil Android para repartidores y servicios back-end), asegurando el cumplimiento funcional, de diseño (Figma) y de reglas de negocio antes de su lanzamiento.
- **Mi contribución:** 
  - **Análisis y Diseño:** Elaboré el mapa mental de requerimientos y diseñé matrices de pruebas aplicando clases de equivalencia y valores límite para formularios web y flujos móviles.
  - **Testing Web & Mobile:** Ejecuté pruebas funcionales y de compatibilidad entre navegadores (Chrome/Opera) inspeccionando elementos y peticiones con **DevTools**; validé la aplicación móvil (`UrbanScooterESP.apk`) tanto en **Android Studio Emulator** como en **dispositivos físicos**, comprobando sincronización de estados, notificaciones push y comportamiento sin conexión.
  - **API, Servidor & Bases de Datos:** Validé endpoints REST (`POST`, `GET`, `PUT`, `DELETE`) para creación y seguimiento de pedidos/repartidores, me conecté al servidor vía **SSH** para auditar registros directamente en **SQL**.
  - **Gestión de Defectos:** Documenté y clasifiqué todos los hallazgos y defectos reproducibles en **Jira** con evidencia visual y pasos detallados.
- **Herramientas:** `Jira`, `Postman`, `DevTools`, `Charles Proxy`, `Android Studio Emulator`, `Dispositivos móviles físicos`, `SQL`, `CLI/SSH`, `Figma`, `JSON`.
- **Resultado / Evidencia:** Entrega aprobada con cobertura completa en 4 fases (Teoría/SQL, Web UI, Mobile APK y API Backend) y tableros de defectos documentados en Jira.
  - 👉 **[Ver Documentación de Casos de Prueba y Checklists (Google Sheets)](https://docs.google.com/spreadsheets/d/1UZcQYMtE6Dtq2kpegKfac_5wJ0OfkbgA/edit?gid=367891036#gid=367891036)**

---

### 2. 🤖 Automatización de Pruebas UI (E2E) — Urban Routes
- **Contexto y objetivo:** Validar los flujos críticos de usuario de extremo a extremo (E2E) en una aplicación web de solicitud de transporte y enrutamiento, reduciendo el tiempo de ejecución manual de pruebas de regresión.
- **Mi contribución:** Diseñé e implementé desde cero la suite de pruebas automatizadas aplicando el patrón de diseño **Page Object Model (POM)** para separar los localizadores de la lógica de prueba. Documenté la guía de instalación y ejecución en el `README.md`.
- **Enfoque técnico:** Estructuré componentes modulares y reutilizables, agregué comentarios claros para facilitar el mantenimiento futuro y aseguré esperas explícitas para evitar pruebas inestables (*flaky tests*).
- **Herramientas:** `Python`, `Selenium WebDriver`, `Pytest`, `Page Object Model`, `Git/GitHub`.
- **Resultado / Evidencia:** Suite automatizada estable con cobertura completa de escenarios E2E aprobada sin observaciones.
  - 👉 **[Ver repositorio y código del proyecto](https://github.com/miguel-almazan-qa/qa-project-Urban-Routes-es)**

---

### 3. 🔌 Automatización y Pruebas de API REST — Urban Grocers
- **Contexto y objetivo:** Verificar la estabilidad, manejo de errores y reglas de negocio del endpoint de creación de kits de productos (`POST /api/v1/kits`) en la API de *Urban Grocers*.
- **Mi contribución:** Desarrollé 9 casos de prueba automatizados cubriendo escenarios positivos y negativos (valores límite, caracteres especiales, espacios, ausencia de parámetros y validación estricta de tipos de datos `string` vs `number`).
- **Enfoque técnico:** Implementé la generación dinámica de usuarios y extracción de `authToken` para autenticación mediante encabezados `Bearer`, separando los *payloads* JSON, rutas y funciones HTTP en módulos independientes.
- **Herramientas:** `Python`, `Pytest`, `Requests`, `Postman`, `JSON`, `Git/GitHub`.
- **Resultado / Evidencia:** Validación automatizada de códigos de estado HTTP (`201 Created` y `400 Bad Request`) y documentación técnica completa.
  - 👉 **[Ver repositorio y código del proyecto](https://github.com/miguel-almazan-qa/qa-project-Urban-Grocers-app-es)**
* **Enfoque técnico:** Implementé la generación dinámica de usuarios y extracción de `authToken` para autenticación mediante encabezados `Bearer`, separando los *payloads* JSON, rutas y funciones HTTP en módulos independientes.
* **Herramientas:** `Python`, `Pytest`, `Requests`, `Postman`, `JSON`, `Git/GitHub`.
* **Resultado / Evidencia:** Validación automatizada de códigos de estado HTTP (`201 Created` y `400 Bad Request`) y documentación técnica completa.
  👉 **[Ver repositorio y código del proyecto](https://github.com/miguel-almazan-qa/qa-project-Urban-Grocers-app-es)**
