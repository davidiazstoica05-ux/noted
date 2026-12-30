# Registro de decisiones

Cada decisión lleva su fecha, su motivo y lo que implica. Si una cambia, no se borra: se marca como sustituida y se añade la nueva.

## Tomadas

### 1. Un solo repositorio

- **Fecha:** 26/12/2026
- **Decisión:** frontend y backend viven en el mismo repositorio, en carpetas separadas.
- **Motivo:** hay una sola persona y casi todas las historias tocan ambos lados.
- **Implica:** el despliegue tendrá que distinguir qué carpeta ha cambiado. Los repositorios anteriores, `noted-backend` y `noted-frontend`, se archivan.

### 2. Una rama corta por historia

> Sustituida por la decisión 6 el 26/12/2026.

- **Fecha:** 26/12/2026
- **Decisión:** `main` y una rama por historia de usuario, con pull request.
- **Motivo:** Git Flow añade ramas que no aportan a un proyecto de una persona.
- **Implica:** `main` debe funcionar siempre.

### 3. Usuarios con JWT desde el MVP

- **Fecha:** 26/12/2026
- **Decisión:** cada usuario tiene su cuenta y la autenticación usa JWT.
- **Motivo:** añadir usuarios después obligaría a cambiar todas las tablas y consultas.
- **Implica:** cada operación comprueba que el dato pertenece a quien lo pide.

### 4. Registro con código de invitación

- **Fecha:** 26/12/2026
- **Decisión:** solo se puede registrar quien tenga un código.
- **Motivo:** cada llamada a la IA cuesta dinero y la app estará publicada en internet.
- **Implica:** hay que poder crear códigos.

### 5. Los avisos y métricas ignoran el tiempo parado

- **Fecha:** 26/12/2026
- **Decisión:** los días en pausa o abandonado no cuentan en las métricas, y esas lecturas no generan avisos.
- **Motivo:** las métricas deben reflejar el ritmo real de lectura.
- **Implica:** no basta con guardar la fecha de inicio y la de fin.

### 6. Una rama corta por rebanada vertical

> Sustituida por la decisión 8 el 30/12/2026.

- **Fecha:** 26/12/2026
- **Decisión:** cada issue es una rebanada vertical que atraviesa datos, backend, lógica del frontend y parte visual, y tiene su propia rama y su pull request. Una historia puede ocupar varias rebanadas. Sustituye a la decisión 2.
- **Motivo:** HU-03 y HU-06 son demasiado grandes para una rama corta. Una rebanada entrega algo que se puede usar y probar de principio a fin.
- **Implica:** cada rebanada tiene su issue, con su resultado, sus checks, sus tareas por capa, cómo probarla y de qué depende. `main` debe funcionar siempre. El formato de rama es `r04-comenzar-terminar`.

### 7. Dos roles: lector y administrador

- **Fecha:** 26/12/2026
- **Decisión:** hay dos roles. El lector usa su propia biblioteca. El administrador solo gestiona los códigos de invitación y nunca ve los datos de otros usuarios. La primera cuenta administradora no nace por el registro: se crea una sola vez, al preparar la app, directamente en los datos.
- **Motivo:** cada llamada a la IA cuesta dinero y hay que controlar quién entra (decisión 4), lo que exige ver y revocar códigos.
- **Implica:** cada operación comprueba el rol además del dueño del dato (decisión 3). La contraseña de la primera cuenta se lee de una variable de entorno, nunca del repositorio.

### 8. Una historia = una rebanada = una issue = una rama

- **Fecha:** 30/12/2026
- **Decisión:** cada historia de usuario es una rebanada vertical con su propia issue, su rama y su pull request. La única excepción es T0, el esqueleto: una tarea técnica que no es historia. Las historias se renumeran en el orden en que se construyen. Sustituye a la decisión 6.
- **Motivo:** repartir una historia en varias rebanadas dejaba checks repartidos o duplicados y obligaba a mantener dos numeraciones (HU y R). Con una sola, cada check tiene un único dueño.
- **Implica:** una historia se termina cuando se cumplen sus checks, que son los de su issue. `docs/alcance.md` lleva la tabla Historia → issue. El formato de rama es `hu04-comenzar-terminar` (`t0-esqueleto` para T0). Si una historia resulta demasiado grande para una rama corta, se divide la historia en el documento de alcance, no la issue.

## Pendientes

Todas se deciden en la fase 4:

- Frontend, backend y base de datos
- Proveedor y modelo de IA
- Avisos como notificación push o solo dentro de la app
- Duración de la sesión y dónde se guardan los tokens
- Catálogo para comprobar que los libros existen
- Hosting
