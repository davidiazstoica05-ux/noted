# Noted: alcance del MVP

26 dic 2026 · Davi

Noted es una PWA para seguir un plan de lectura por bloques temáticos, sin plazos, y guardar una reflexión al terminar cada libro. Cada usuario tiene su cuenta y solo ve sus propios datos.

## Objetivo del MVP

El MVP estará listo cuando Davi pueda leer un libro entero usando solo la app: empezarlo, terminarlo, responder a su pregunta, recibir una repregunta de la IA y elegir el siguiente.

Tres ideas guían el alcance:

- **Sin límite de tiempo.** El orden de un bloque es una sugerencia. Ningún libro aparece como atrasado.
- **La IA ayuda, no decide.** Repregunta y propone bloques, pero todo lo que genera se puede editar o descartar.
- **La app sirve sin la IA.** Si el proveedor falla, se puede seguir leyendo, registrando y reflexionando.

## Conceptos y estados

- **Bloque:** grupo ordenado de lecturas sobre un mismo tema.
- **Lectura:** lo que se lee de un autor. Puede ser un libro entero, unos capítulos o varios textos cortos.
- **Pregunta:** la que acompaña a cada lectura desde que se crea.
- **Reflexión:** la respuesta a esa pregunta.
- **Repregunta:** una única pregunta de la IA basada en la reflexión.

El estado de la lectura decide qué botones se ven:

| Estado | Botones | Qué ocurre |
| --- | --- | --- |
| Pendiente | Comenzar a leer | Se muestra con un candado visual. Al pulsar, pasa a Leyendo y guarda la fecha de inicio |
| Leyendo | Pausado, Terminado, Abandonado, Aún con él | «Aún con él» no cambia el estado: reinicia el contador del aviso |
| Pausado | Reanudar, Abandonado | Los días en pausa no cuentan en las métricas |
| Abandonado | Retomar | Vuelve a Leyendo. El tiempo abandonado no cuenta en las métricas |
| Terminado | Ver o escribir la reflexión, Deshacer | Guarda la fecha de fin y muestra la pregunta. «Deshacer» lo devuelve a Leyendo, borra la fecha de fin y conserva la reflexión |

## Historias de usuario

Son trece historias. Cada historia es una rebanada, tiene su issue y su rama (decisión 8). Una historia se da por terminada cuando se cumplen todos sus checks.

### HU-01. Registrarme, entrar y salir

Como lector, quiero registrarme e iniciar sesión, para que mis lecturas y reflexiones sean solo mías.

- [ ] Puedo registrarme con un código de invitación, iniciar sesión y cerrarla
- [ ] La contraseña se guarda cifrada con hash, nunca en texto plano
- [ ] Sin sesión solo se puede acceder al registro y al inicio de sesión
- [ ] No puedo ver ni modificar datos de otro usuario, aunque conozca su identificador
- [ ] La sesión se renueva sola mientras uso la app

### HU-02. Ver mi lectura actual

Como lector, quiero ver al abrir la app el libro que estoy leyendo, para continuar sin buscarlo.

- [ ] Se abre en la última lectura en curso con la que interactué
- [ ] Si no hay ninguna en curso, muestra la siguiente pendiente del bloque
- [ ] Se ven el título, el autor, el bloque, el estado y qué hay que leer
- [ ] Si no hay lecturas pendientes, ofrece crear o generar un bloque

### HU-03. Crear y editar bloques y lecturas

Como lector, quiero crear y editar mis bloques y lecturas, para decidir qué leo.

- [ ] Puedo crear y editar bloques y lecturas
- [ ] Puedo indicar qué parte leer, las páginas y la pregunta

### HU-04. Comenzar y terminar una lectura

Como lector, quiero comenzar y terminar un libro con un botón, para llevar el registro sin rellenar formularios.

- [ ] Puedo tener varias lecturas en curso a la vez
- [ ] Las fechas de inicio y fin se guardan solas y se pueden editar
- [ ] No se admite una fecha de fin anterior a la de inicio

### HU-05. Moverme por los bloques

Como lector, quiero deslizar entre los libros de un bloque y cambiar de bloque, para ver qué viene después.

- [ ] Al deslizar paso a la lectura siguiente o anterior del bloque
- [ ] Un botón permite cambiar de bloque
- [ ] Las lecturas pendientes muestran un candado y «Comenzar a leer»
- [ ] Puedo comenzar cualquiera, aunque no sea la siguiente

### HU-06. Pausar, abandonar, retomar y deshacer

Como lector, quiero pausar, abandonar y retomar un libro, y deshacer un «Terminado», para que el estado refleje lo que de verdad hago.

- [ ] Los botones visibles son los de la tabla de estados
- [ ] Puedo pausar una lectura en curso y reanudarla
- [ ] Puedo abandonar una lectura y retomarla, y vuelve a Leyendo
- [ ] «Aún con él» no cambia el estado y guarda su fecha
- [ ] «Deshacer» devuelve una lectura terminada a Leyendo, sin fecha de fin y con la reflexión intacta
- [ ] No se admite ninguna transición que la tabla de estados no prevé

### HU-07. Reflexionar al terminar

Como lector, quiero recibir la pregunta del libro al terminarlo, para escribir lo que me ha hecho pensar.

- [ ] La pregunta aparece al pulsar «Terminado»
- [ ] Puedo dejar la reflexión pendiente y escribirla otro día
- [ ] Puedo editar una reflexión ya guardada
- [ ] Puedo consultar todas mis reflexiones

### HU-08. Reordenar y borrar

Como lector, quiero reordenar y borrar mis bloques, lecturas y reflexiones, para mantener mi biblioteca como yo quiero.

- [ ] Puedo borrar bloques y lecturas
- [ ] Puedo cambiar el orden de las lecturas
- [ ] Borrar algo con reflexiones pide confirmación
- [ ] Puedo borrar una reflexión sin borrar la lectura

### HU-09. Consultar mis métricas

Como lector, quiero ver mi ritmo de lectura, para conocer mis hábitos.

- [ ] Muestra las páginas al día, los días por lectura y el ritmo por bloque
- [ ] El dato por autor aparece a partir de dos lecturas suyas terminadas
- [ ] Los días en pausa o abandonado no cuentan
- [ ] Las lecturas sin páginas no entran en el cálculo de páginas al día

### HU-10. Recibir un aviso si llevo tiempo con un libro

Como lector, quiero que la app me pregunte si sigo con un libro, para mantener el registro al día.

- [ ] El aviso sale tras 7 días desde el inicio o desde el último «Aún con él»
- [ ] Al abrirlo llego a la pantalla de esa lectura, con sus cuatro botones
- [ ] No hay avisos de lecturas pausadas, abandonadas o terminadas

### HU-11. Recibir una repregunta de la IA

Como lector, quiero que la IA me pregunte sobre lo que he escrito, para ir un paso más allá.

- [ ] Se genera una sola repregunta por reflexión
- [ ] Tiene en cuenta la reflexión actual y las anteriores
- [ ] Responderla es opcional
- [ ] Si la IA falla, la reflexión queda guardada y puedo reintentarlo

### HU-12. Generar un bloque con IA

Como lector, quiero que la IA me proponga un bloque nuevo, para descubrir lecturas relacionadas con lo que ya he leído.

- [ ] Un botón genera el bloque, con un tema opcional
- [ ] La propuesta tiene de 3 a 6 lecturas, cada una con su motivo y su pregunta
- [ ] Llega como borrador: puedo editarlo, aprobarlo o descartarlo
- [ ] Se comprueba en un catálogo que cada libro existe, y se avisa si no aparece

### HU-13. Gestionar los códigos de invitación

Como administrador, quiero crear, ver y revocar códigos de invitación, para controlar quién entra en la app.

- [ ] Un administrador puede crear códigos de invitación
- [ ] Un administrador ve sus códigos y si ya se han usado
- [ ] Un administrador puede revocar un código que no se ha usado
- [ ] Un lector no puede ver ni gestionar códigos
- [ ] Un administrador gestiona códigos, pero no puede ver ni modificar las lecturas ni las reflexiones de otros usuarios

### Historia → issue

| Historia | Issue | Depende de |
| --- | --- | --- |
| T0. Esqueleto (tarea técnica, no es historia) | #2 | Nada |
| HU-01 | #3 | T0 |
| HU-02 | #4 | HU-01 |
| HU-03 | #5 | HU-02 |
| HU-04 | #6 | HU-03 |
| HU-05 | #7 | HU-03, HU-04 |
| HU-06 | #8 | HU-04, HU-07 (la tabla de estados incluye «Ver o escribir la reflexión») |
| HU-07 | #9 | HU-04 |
| HU-08 | #10 | HU-03, HU-07 |
| HU-09 | #11 | HU-06 |
| HU-10 | #12 | HU-06 |
| HU-11 | #13 | HU-07 |
| HU-12 | #14 | HU-02, HU-03 |
| HU-13 | #15 | HU-01 |

El check de la HU-02 «ofrece crear o generar un bloque» solo ofrece crear hasta que la HU-12 (fase 8) añade el botón de generar. Por eso la fase 7 puede cerrarse con ese check a medias.

## Fuera del MVP

- Recuperar la contraseña por correo, entrar con Google, cambiar la contraseña y borrar la cuenta.
- Conversaciones largas con la IA: solo hay una repregunta.
- Importar archivos de Excel. La cuenta de Davi arranca con la lectura de Marx, sus fechas, su pregunta y su reflexión.
- Funciones sociales, como compartir reflexiones o seguir a otros lectores.
- Leer los libros dentro de la app.

## Decisiones abiertas

El frontend, el backend y la base de datos se eligen en la fase 4. La autenticación con JWT entra en el MVP, sea cual sea el backend.

| Decisión | Se decide en |
| --- | --- |
| Aviso como notificación push o solo dentro de la app | Fase 4, Arquitectura |
| Proveedor de IA: potente razonando sobre ideas, con precio y privacidad aceptables | Fase 4, Arquitectura |
| Duración de la sesión y dónde se guardan los tokens | Fase 4, Arquitectura |
| Catálogo para comprobar que los libros existen | Fase 4, Arquitectura |

## Reparto del trabajo

- **Davi:** modelo de datos, backend, integración con la IA y lógica del frontend (estado, servicios, llamadas a la API y validaciones).
- **Claude:** plantillas, estilos, componentes visuales, configuración y despliegue. En la parte de Davi, guía y revisa.
- **Regla común:** nada escrito por Claude se integra hasta que Davi sepa explicarlo con sus palabras.

## Fases

Cada fase empieza cuando Davi aprueba la anterior.

| Fase | Se cierra cuando |
| --- | --- |
| 1. Alcance | Este documento está aprobado |
| 2. Repositorio y herramientas | Claude Code conoce el proyecto y respeta el reparto del trabajo |
| 3. Datos | El modelo cubre todas las historias |
| 4. Arquitectura | Cada decisión tiene su porqué escrito |
| 5. Diseño visual | El prototipo en Figma está aprobado |
| 6. Esqueleto | La lectura de Marx se ve en el iPhone, con la app desplegada |
| 7. Desarrollo | Se cumplen los checks de HU-01 a HU-10 y HU-13 |
| 8. IA | Se cumplen los checks de HU-11 y HU-12 con casos reales |
| 9. Cierre | Davi ha leído un libro entero usando la app |
