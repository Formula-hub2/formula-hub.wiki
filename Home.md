<h1 data-path-to-node="4">Documento del Proyecto: Formula-hub2</h1>

<h2 data-path-to-node="6">Información del Equipo</h2>
<ul data-path-to-node="7"><li><p data-path-to-node="7,0,0"><b>Curso Académico:</b> 2025 - 2026</p></li><li><p data-path-to-node="7,1,0"><b>Grupo:</b> 1 - Mañana</p></li><li><p data-path-to-node="7,2,0"><b>Nombre del Proyecto:</b> Formula-hub2</p></li><li><p data-path-to-node="7,2,0"><b>Asignatura:</b> Evolución y gestión de la configuración</p></li></ul>

Miembro (Apellidos, Nombre) | Implicación [1-10]
--- | ---
de Castro Mañas, Francisco | [1-10]
García Pérez, Jesús | [1-10]
Mateos Marín, Ángel | [1-10]
Murillo Gómez, Carolina | [1-10]
Recio Gil, Marta | [1-10]
Suárez Coronel, Celia | 10

<h2 data-path-to-node="6"> Enlaces de interes: </h2>

- [Repositorio de código](https://github.com/Formula-hub2/formula-hub)

- [Sistema desplegado](https://formula-hub-wbr4892.onrender.com)

<h2 data-path-to-node="6"> Enlaces a la documentación: </h2>

- [Documentación principal](https://github.com/Formula-hub2/formula-hub/tree/main/docs)


</ol><hr data-path-to-node="10">
<h2 data-path-to-node="11">1. Indicadores del Proyecto</h2>
<b>Enlaces a evidencias:</b>

- [Historial de commits](https://github.com/Formula-hub2/formula-hub/commits/trunk/)
- [Top commiters](https://github.com/Formula-hub2/formula-hub/pulse)

- Commits (trunk):
<p align="center">
  <img width="632" height="123" alt="image" src="https://github.com/user-attachments/assets/31fc06fd-1be9-486a-9ffe-c3db17002bd7" />
</p>

- Líneas de código (trunk):
<p align="center">
<img width="1092" height="191" alt="image" src="https://github.com/user-attachments/assets/5cc9d4a7-2926-46da-b520-91238c7a9f24" />
</p>

- Tests (trunk):
<p align="center">
<img width="455" height="138" alt="image" src="https://github.com/user-attachments/assets/dbdf2002-e79f-4b8f-b10a-32394a0386f7" />
</p>

- [Issues](https://github.com/orgs/Formula-hub2/projects/1/views/1)

<br>

Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item (Descripción breve) | Dificultad (H/M/L)
-- | -- | -- | -- | -- | -- | -- | --
de Castro Mañas, Francisco | HH | 19 | $\color{green}{+2021}$ $\color{red}{-1362}$ <b>= 659</b> | 23 | 3 | Add download counter for datasets | L
García Pérez, Jesús | HH | 15 | $\color{green}{+1480}$ $\color{red}{-250}$ <b>= 1230</b> | 15 | 5 | Two-factor authentication (2FA) | H
Mateos Marín, Ángel | HH | 9 | $\color{green}{+959}$ $\color{red}{-599}$ <b>= 360</b> | 5 | 4 | Rate limiting on login | L
Murillo Gómez, Carolina | HH | 14 | $\color{green}{+1434}$ $\color{red}{-212}$ <b>= 1222</b> | 9 | 4 | Active session management | H
Recio Gil, Marta | HH | 11 | $\color{green}{+906}$ $\color{red}{-106}$ <b>= 800</b> | 0 | 6 | Build my own dataset | M
Suárez Coronel, Celia | HH | 18 | $\color{green}{+2458}$ $\color{red}{-1112}$ <b>= 1346</b> | 4 | 5 | Download own dataset | M
TOTAL | tHH | 86 | $\color{green}{+9258}$ $\color{red}{-3641}$ <b>= 5617</b>| 90 | 18 | - | H(2) / M(2) / L(2)


</ol><hr data-path-to-node="10">
<h2 data-path-to-node="11">2. Integración con otros equipos</h2>

En un principio se iba a llevar a cabo la integración con el equipo formula-hub1, pero finalmente se ha decidido llevar a cabo de manera independiente.


</ol><hr data-path-to-node="10">
<h2 data-path-to-node="11">3. Resumen ejecutivo</h2>

El presente proyecto de ingeniería software se enmarca en el desarrollo y mejora de UVLHub, un repositorio diseñado para la gestión de modelos de características (Feature Models) en formato UVL (Universal Variability Language). El sistema original, desarrollado por DiversoLab bajo principios de Ciencia Abierta (Open Science) e integrado con Zenodo y flamapy, proporcionaba una base sólida para el almacenamiento de activos de variabilidad.

Sin embargo, para escalar la plataforma hacia un entorno de producción real y robusto, se identificaron carencias críticas en áreas de ciberseguridad, gestión de datasets y observabilidad del usuario. El objetivo fundamental de este equipo (Formula-Hub) ha sido transformar UVLHub desde un repositorio académico hacia una plataforma web segura, interactiva y centrada en el usuario, manteniendo su arquitectura basada en microservicios y contenedores Docker.

El desarrollo del trabajo se ha estructurado en torno a la rama trunk del repositorio, donde se han mergeado todas las ramas creadas para desarrollar código tanto "feature/" como "fix/", partiendo de un fork del proyecto original. Los objetivos estratégicos se dividieron en tres pilares fundamentales, asignados a los distintos miembros del equipo para garantizar un desarrollo modular y desacoplado:

- <b>Seguridad y Control de Acceso:</b> Mitigación de vulnerabilidades y fortalecimiento de la autenticación.

- <b>Gestión de Datos y Datasets:</b> Dotar al usuario de herramientas para crear, gestionar y descargar sus propios conjuntos de datos sin depender de administradores.

- <b>Experiencia de Usuario y Analítica:</b> Mejoras en la interfaz y métricas de uso (contadores y gestión de sesiones).

<br>
El desarrollo ha seguido una metodología ágil, evidenciada por un historial de commits constante y estructurado. A continuación, se detallan las implementaciones clave realizadas por el equipo, las cuales han requerido una comprensión profunda de la arquitectura del proyecto original y el flujo de peticiones HTTP del proyecto base:

<b>A. Incremento en la Seguridad</b>

Se han mejorado aspectos que hacen que la aplicación sea mucho más robusta.

- Autenticación de Doble Factor (2FA): Liderado por Jesús García Pérez, se implementó un sistema de 2FA. Esto eleva el nivel de seguridad cumpliendo con los estándares actuales de protección de identidad, asegurando que el acceso a cuentas con privilegios de modificación de modelos esté blindado ante filtraciones de contraseñas.

- Protección contra Fuerza Bruta (Rate Limiting): Desarrollado por Ángel Mateos Marín, se integró un mecanismo de limitación de tasa en el login. Esta funcionalidad protege la infraestructura contra ataques de denegación de servicio (DoS) y fuerza bruta, restringiendo el número de intentos de acceso permitidos por IP en un intervalo de tiempo determinado.

- Gestión de Sesiones Activas: Carolina Murillo Gómez desarrolló una funcionalidad para la gestión de sesiones. Esto permite a los usuarios visualizar dónde han iniciado sesión y revocar accesos sospechosos o antiguos, una característica esencial para la autoprotección del usuario.

<b>B. Gestión de Datasets</b>

El sistema original permitía la visualización, pero carecía de flujos de trabajo privados completos para el usuario final.

- Creación de Datasets Propios: Marta Recio Gil implementó la lógica necesaria para que los usuarios puedan construir ("Build") sus propios datasets dentro de la plataforma. Esto implicó modificar el modelo de datos para permitir colecciones personalizadas de modelos UVL.

- Descarga de Datasets Propios: Complementando lo anterior, Celia Suárez Coronel desarrolló la funcionalidad de descarga empaquetada de estos datasets personales. Esto cierra el ciclo de vida del dato, permitiendo al usuario subir, organizar y recuperar su trabajo en bloque, facilitando la portabilidad requerida para el intercambio de datos en la comunidad.

<b>C. Observabilidad y Métricas</b>

Se llevaron a cabo cambios para visualizar la medición del impacto.

- Contador de Descargas: Francisco de Castro Mañas implementó un sistema de métricas para contabilizar las descargas de los datasets. Esta funcionalidad es vital para los autores de los modelos, ya que les proporciona feedback real sobre la popularidad y utilidad de sus contribuciones.

<br>
El proyecto no solo se centró en añadir funcionalidades, sino en mantener la deuda técnica bajo control. Analizando el flujo de trabajo en el repositorio:

- <b>Refactorización:</b> En varios módulos se ha borrado un alto volumen de código original, haciendo así un esfuerzo consciente por limpiar código redundante y optimizar la base existente.

- <b>Testing:</b> Se ha mantenido una política de pruebas para asegurar que las nuevas funcionalidades implementadas funcionaran de manera correcta. Además, se han agregado tests a módulos ya existentes para mejorar la cobertura de los mismos.

- <b>Despliegue:</b> Se ha respetado la arquitectura basada en contenedores, asegurando que el proyecto siga siendo fácilmente desplegable en cualquier entorno que soporte Docker.

<br>
El resultado final es una versión de UVLHub significativamente más madura. Se ha logrado evolucionar el proyecto sin comprometer su estructura original y se ha personificado para el tema elegido (fórmula1).

Las métricas cuantitativas del repositorio reflejan un trabajo equilibrado entre los seis integrantes, cubriendo todo el espectro del desarrollo web: desde el backend (lógica de limitación de tasas y construcción de datasets) hasta el frontend y la experiencia de usuario (gestión de sesiones y visualización de contadores).

En conclusión, FormulaHub se presenta ahora como una plataforma robusta y evolucionada, lista para operar en entornos de producción. Se ha logrado transformar el repositorio base en un ecosistema más seguro y manejable, donde la integridad de los datos y la experiencia del usuario son la prioridad, cumpliendo con los exigentes objetivos técnicos de seguridad y escalabilidad definidos al inicio del desarrollo.

<br>
<h2 data-path-to-node="11">4. Descripción del sistema</h2>

El sistema desarrollado, FormulaHub, constituye una evolución tecnológica y funcional de la plataforma UVLHub. Originalmente concebido como un repositorio académico para modelos de variabilidad, el presente proyecto ha transformado dicha base en un ecosistema robusto y temático orientado a la gestión de activos de ingeniería en el dominio de la Fórmula 1.

El propósito fundamental de FormulaHub es proporcionar una plataforma centralizada y segura donde ingenieros y analistas puedan almacenar, versionar y distribuir modelos de características (Feature Models). El sistema no solo actúa como un almacén de archivos, sino que integra lógica de negocio para validar la semántica de los modelos (formato .uvl), asegurar la soberanía del dato y garantizar la preservación digital mediante integración con repositorios externos.

<br>
El desarrollo del sistema se ha estructurado en módulos que agrupan tanto la nueva lógica de negocio como las modificaciones arquitectónicas realizadas sobre el proyecto base. A continuación, se detallan las funcionalidades implementadas y la solución técnica adoptada para cada una.

<br>

Para profesionalizar la plataforma, se ha endurecido drásticamente el control de acceso y la gestión de sesiones, mitigando vulnerabilidades críticas del sistema original.

- <b>Two-factor authentication (2FA) #2:</b>

> - Funcionalidad: Se ha incorporado una capa de seguridad adicional basada en TOTP (Time-based One-Time Password). Los usuarios ahora pueden vincular aplicaciones de autenticación (Google Authenticator) escaneando un código QR generado por el sistema.

> - Implementación Técnica: Se modificó el modelo de User en la base de datos para almacenar la clave secreta (two_factor_secret) y el estado de activación. Se utilizó la librería pyotp para la generación y validación de tokens temporales. A nivel de controlador, se interceptó el flujo de login estándar (auth/routes.py) para redirigir a una nueva vista de verificación si el usuario tiene el 2FA habilitado, impidiendo el establecimiento de la sesión hasta la validación del segundo factor.

- <b>Active session management #1:</b>

> - Funcionalidad: Los usuarios disponen de un nuevo panel de control ("Active Sessions") donde pueden visualizar en tiempo real todos los dispositivos conectados a su cuenta (identificando navegador, IP y fecha) y revocar accesos sospechosos de forma remota.
> - Implementación Técnica: Se creó la entidad UserSession en el modelo de datos para persistir el estado de cada conexión. Se implementó un middleware de seguridad (ensure_session_is_valid) que se ejecuta antes de cada petición HTTP, verificando si la sesión sigue activa en la base de datos. Si el usuario revoca una sesión desde el panel, el registro se elimina y el middleware invalida inmediatamente la cookie de sesión del atacante o dispositivo antiguo.

<b>Rate limiting on login #5:</b>

> - Funcionalidad: El sistema bloquea temporalmente las direcciones IP que exceden un número determinado de intentos fallidos de inicio de sesión, protegiendo la infraestructura contra ataques de diccionario.

> - Implementación Técnica: Se integró la librería flask_limiter en los blueprints de autenticación. Se configuraron decoradores específicos (@limiter.limit) en las rutas críticas como /login y /signup, utilizando almacenamiento en memoria para el conteo de peticiones por ventana de tiempo.



El núcleo del sistema ha evolucionado para otorgar al usuario total autonomía sobre la gestión y agrupación de sus activos, superando la limitación de "solo lectura/subida simple" del proyecto anterior.

- <b>Build my own dataset #3:</b>

> - Funcionalidad: Se ha implementado un flujo de trabajo que permite a los usuarios seleccionar múltiples datasets existentes (propios o públicos) y fusionarlos en un nuevo dataset personalizado.

> - Implementación Técnica: Se desarrolló lógica compleja en ExploreService y DataSetService para realizar una clonación profunda (Deep Copy). Esto implica duplicar tanto los metadatos en base de datos (FMMetaData) como los archivos físicos en el sistema de ficheros, garantizando que el nuevo dataset sea una entidad independiente y que los cambios en el original no afecten a la copia.

- <b>Download own dataset #4:</b>

> - Funcionalidad: Los usuarios pueden descargar datasets completos con un solo clic, obteniendo un archivo ZIP con toda la estructura de modelos.

> - Implementación Técnica: Se implementó un servicio de streaming de archivos utilizando la librería zipfile de Python. El sistema recorre recursivamente el directorio del dataset en el servidor (uploads/user_X/dataset_Y), lo comprime al vuelo en un archivo temporal y lo sirve al cliente, optimizando el uso de memoria RAM.

- <b>Evolving uvlhub into a datatypehub #8:</b>

> - Implementación Técnica: Se refactorizó el modelo de datos utilizando herencia polimórfica en SQLAlchemy. Se creó una clase padre DataSet y clases hijas UVLDataSet (para modelos validados) y RawDataSet (para datos crudos). Esto dota a la arquitectura de flexibilidad para soportar futuros tipos de archivos (imágenes, CSVs, .pdfs) sin romper la compatibilidad existente.

- <b>Add download counter for datasets #6:</b>

> - Funcionalidad: Se visualiza públicamente el número de descargas de cada recurso para medir su popularidad.

> - Implementación Técnica: Se añadió el campo download_count al modelo DataSet y se creó la tabla DSDownloadRecord para registrar el historial detallado. La lógica del controlador de descarga se modificó para realizar una escritura atómica en base de datos tras cada descarga exitosa, controlando la duplicidad mediante cookies para evitar inflar las estadísticas artificialmente.

<br>

Arquitectónicamente, FormulaHub sigue un patrón Modelo-Vista-Controlador (MVC) desplegado sobre contenedores Docker. El sistema se ha diseñado para ser modular y desacoplado.

El sistema interactúa con ecosistemas externos para la validación y preservación de datos.

- <b>Zenodo y "Fakenodo" #7 (Entorno de Simulación):</b> El sistema se integra con la API de Zenodo para la publicación de datasets y obtención de DOIs. Sin embargo, para desacoplar el desarrollo de la disponibilidad de servicios externos y evitar "ensuciar" el entorno de producción de Zenodo durante las pruebas, se diseñó e implementó el servicio Fakenodo.

> - Arquitectura: Fakenodo es un microservicio HTTP ligero desplegado junto a la aplicación principal.

> - Comportamiento: Simula los endpoints críticos de la API de Zenodo (creación de depósitos, subida de archivos y publicación). Implementa la lógica de negocio real de Zenodo, como la generación de nuevos DOIs solo cuando cambian los archivos binarios, pero no cuando solo se editan metadatos.

> - Configuración: La aplicación permite conmutar entre el Zenodo real y el simulado mediante la variable de entorno FAKENODO_URL, facilitando un ciclo de CI/CD (Integración Continua) robusto y autónomo.

- <b>Flamapy:</b> Se mantiene la integración con el motor de análisis flamapy como librería interna para la validación sintáctica de los modelos .uvl subidos y su conversión a otros formatos estándar.

<br>
La persistencia se apoya en una base de datos relacional (MariaDB) gestionada mediante ORM. Los archivos físicos (.uvl) no se almacenan en la base de datos para no penalizar el rendimiento, sino que residen en volúmenes Docker persistentes, referenciados únicamente por su ruta relativa en la tabla Hubfile. Esta separación entre metadatos (SQL) y datos binarios (Filesystem) asegura la escalabilidad del almacenamiento.

<br>
<br>
<h2 data-path-to-node="11">5. Visión global del proceso de desarrollo</h2>

El desarrollo de FormulaHub se ha regido por una metodología de ingeniería del software ágil y disciplinada, priorizando la integración continua y la entrega rápida de valor. El equipo ha adoptado un flujo de trabajo optimizado que prescinde de la burocracia de las Pull Requests para fomentar una integración frecuente, apoyándose en una batería de pruebas automatizadas robusta que actúa como red de seguridad.

<h3 data-path-to-node="11">Metodología y Gestión del Ciclo de Vida</h3>

La gestión de tareas se ha centralizado en GitHub Projects, utilizando un tablero Kanban para visualizar el estado del desarrollo en tiempo real. Cada unidad de trabajo (ya sea una nueva funcionalidad, una corrección o una mejora técnica) nace como una Issue en el repositorio, lo que garantiza que todo cambio en el código tenga una motivación documentada y trazable.
<b>Estrategia de Ramificación (Branching Strategy)</b>
El equipo ha implementado una variante estricta de Trunk-Based Development adaptada para asegurar la estabilidad sin perder velocidad:
- <b>Rama trunk (Desarrollo):</b> Es el eje central del proyecto. Contiene el código integrado de todos los desarrolladores. Actúa como la "verdad única" del estado actual del desarrollo.
- <b>Ramas de Funcionalidad y Arreglo (Feature/Fix Branches):</b> Los desarrolladores no editan trunk directamente. Para cada tarea, se crea una rama local efímera desde trunk. El trabajo se realiza en aislamiento en esta rama.
- <b>Integración (Merge Local):</b> Una vez completada la tarea y verificada localmente, el desarrollador fusiona (merge) su rama de nuevo en trunk en su propia máquina y sube los cambios (push). No se utilizan Pull Requests; la responsabilidad de resolver conflictos y asegurar la calidad recae en el desarrollador antes de integrar.
- <b>Rama main (Producción):</b> Es la rama reservada para el código desplegable. Solo recibe actualizaciones mediante un merge desde trunk cuando el equipo decide liberar una versión estable.

<h3 data-path-to-node="11">Automatización y Calidad (CI/CD Pipeline)</h3>
Dado que la integración en trunk es directa, la calidad del software depende críticamente de la automatización. Hemos configurado GitHub Actions para ejecutar una serie de verificaciones obligatorias (pipelines) en cada interacción con el repositorio.

<b>A. Integración Continua (CI) en trunk</b>
Cada vez que un desarrollador realiza un git push origin trunk, se disparan automáticamente los siguientes flujos de trabajo para validar los cambios integrados:
- <b>Auditoría de Mensajes de Commit:</b> El workflow Commits Syntax Checker asegura la legibilidad del historial. Utiliza la acción webiny/action-conventional-commits para rechazar cualquier subida cuyos mensajes no sigan el estándar Conventional Commits (ej: feat:, fix:, chore:). Esto es vital para generar registros de cambios automáticos en el futuro.
- <b>Estandarización de Código (Linting):</b> El workflow Python Lint garantiza que el código de todos los miembros siga el mismo estilo. Se ejecuta sobre una matriz de versiones de Python (3.10, 3.11, 3.12) y utiliza:
> - <b>Flake8:</b> Para detectar errores de sintaxis y estilo (PEP 8).
> - <b>Black:</b> Para formatear el código automáticamente.
> - <b>Isort:</b> Para ordenar las importaciones alfabéticamente. Si este flujo falla, el código se considera "sucio" y debe corregirse inmediatamente.
- <b>Pruebas Automatizadas (Testing):</b> El workflow Pytest es la barrera de defensa principal. Levanta un entorno efímero con un contenedor de servicio MariaDB 12.0.2 para simular la base de datos de producción. A continuación, instala las dependencias y ejecuta la suite de pruebas con pytest, generando un informe de cobertura en XML. Este workflow se ejecuta tanto en trunk como en main para asegurar que nada se rompa en la promoción de código.
- <b>Análisis de Calidad (Codacy):</b> Tras una ejecución exitosa de los tests, el workflow Codacy Coverage Reporter recoge el informe de cobertura (coverage.xml) y lo envía a Codacy. Esto nos permite visualizar métricas de calidad y asegurar que la cobertura de pruebas no disminuya con el tiempo.

<b>B. Despliegue Continuo (CD) en main</b>
El despliegue a producción es un proceso totalmente automatizado que se activa exclusivamente cuando se promocionan cambios a la rama main.
- <b>Publicación de Imagen Docker:</b> El workflow Build and Push Docker Image se activa al detectar un push en main. Construye la imagen Docker del proyecto optimizada, se autentica en Docker Hub mediante secretos (DOCKER_USER, DOCKER_TOKEN) y publica la nueva versión etiquetada con el hash del commit y como latest.
- <b>Despliegue y Notificación (Webhook):</b> El workflow Deploy on Webhook orquesta la actualización del servicio en la nube (Render).
> - <b>Disparador Condicional:</b> Este flujo es inteligente; utiliza la directiva workflow_run para ejecutarse solo si los tests (Pytest) han pasado exitosamente en la rama main. Esto impide desplegar una versión rota aunque se haya hecho merge.
> - <b>Ejecución:</b> Realiza una llamada segura (curl) al Deploy Hook de Render para forzar la descarga de la nueva imagen Docker.
> - <b>Notificaciones:</b> Integra action-discord para enviar alertas en tiempo real al equipo: un mensaje de éxito ("🚀 Despliegue Iniciado!") o de error ("🚨 Error en Despliegue").

<br>
<h3 data-path-to-node="11">Entorno de Desarrollo y Herramientas</h3>
Para garantizar la paridad entre el entorno de desarrollo local y el entorno de integración remota, el equipo utiliza las siguientes herramientas:

- <b>Docker & Docker Compose:</b> Permiten levantar la aplicación y la base de datos MariaDB localmente bajo una arquitectura de contenedores, replicando exactamente la configuración utilizada en el CI y eliminando problemas de dependencias del sistema operativo.
- <b>Vagrant & Ansible:</b> Como alternativa a la contenedorización, se dispone de un entorno virtualizado completo (VM en VirtualBox). Este flujo utiliza Ansible para el provisionamiento automático de la infraestructura como código (IaC), encargándose de la instalación de MariaDB, Python 3.12, la gestión de variables de entorno y el despliegue de la aplicación Flask, simulando un servidor tradicional.
- <b>Visual Studio Code:</b> Editor de código utilizado, configurado con extensiones de Python y linters alineados con las reglas del repositorio para mantener la consistencia del código.
- <b>Git CLI:</b> Herramienta fundamental para la gestión de ramas y la resolución de conflictos durante el proceso de merge local.

<br>
<h3 data-path-to-node="11">Ejercicio de propuesta de cambio</h3>
A continuación, se presenta un ejercicio práctico que ilustra el ciclo completo de evolución del proyecto bajo nuestra metodología. Se describe paso a paso la implementación del cambio: "Aumentar el límite de intentos de inicio de sesión de 5 a 10".

<b>Paso 1: Gestión de la Configuración (Creación de Issue)</b>
Antes de tocar el código, formalizamos el requerimiento en GitHub Issues.
- Título: feat: Increase login attempt limit to 10
- Descripción: "Por petición de los usuarios, se debe relajar la política de seguridad de bloqueo de cuentas, aumentando el umbral de 5 a 10 intentos fallidos."
- Estado: Se mueve la tarjeta a la columna "Ready" en el tablero Kanban.

<b>Paso 2: Preparación del Entorno Local</b>
En nuestro terminal, aseguramos que partimos de la última versión estable de la rama troncal y creamos una rama para desarrollar el código a modificar.

<b>Paso 3: Modificación del Código y Tests</b>
Adaptamos el código de la funcionalidad y del test que lo prueba para realizar el cambio sugerido.
- Modificar la Lógica (app/modules/auth/repositories.py): Editamos la condición de bloqueo en el repositorio de usuarios.
- Actualizar el Test (app/modules/auth/tests/test_unit.py): Localizamos el test test_login_brute_force_limit. Actualmente itera 5 veces esperando un bloqueo. Lo cambiamos a 10.

<b>Paso 4: Verificación Local</b>
Es imperativo ejecutar los tests antes de integrar para asegurar que no introducimos errores en trunk.

<b>Paso 5: Confirmación de Cambios (Commit)</b>
Realizamos el commit asegurándonos de cumplir con Conventional Commits, ya que el CI lo validará.

<b>Paso 6: Integración en Trunk (Merge Local)</b>
Se cambia a la rama trunk y se ejecuta un merge origin "nombre_rama"

<b>Paso 7: Validación y Subida (Push)</b>
Subimos los cambios integrados al repositorio compartido.
Al hacer esto, GitHub Actions se activa automáticamente en la rama trunk. Se ejecutan en paralelo:
- CI_commits.yml: Verifica que el mensaje "feat: ..." es correcto.
- CI_lint.yml: Verifica que no hay errores de estilo.
- CI_pytest.yml: Ejecuta todos los tests del sistema.
Si todo sale en verde (✅), el cambio se considera desplegado en desarrollo.

<b>Paso 8: Despliegue a Producción</b>
Cuando decidimos que esta versión debe llegar a los usuarios finales, sincronizamos trunk con main.
Este push activa el pipeline de Despliegue Continuo:
- DockerHub: Construye y sube la nueva imagen.
- Webhook: Si los tests en main pasan, avisa a Render.
- Discord: Recibimos la notificación: "🚀 Despliegue Iniciado! Render ha recibido la orden de actualizar la versión en main.".

<br>
<h3 data-path-to-node="11">Conclusiones y trabajo futuro</h3>
El desarrollo de FormulaHub ha demostrado que la adopción de prácticas modernas de ingeniería del software, como Trunk-Based Development y la Integración Continua (CI), es viable y beneficiosa incluso en equipos pequeños con dedicación parcial.

<br>
Las principales conclusiones extraídas tras la finalización de esta etapa son:

- <b>Eficiencia del Flujo Ágil:</b> La decisión de eliminar las Pull Requests en favor de una integración directa en trunk ha agilizado el desarrollo, evitando cuellos de botella. Esto ha sido posible únicamente gracias a la disciplina del equipo y a la red de seguridad proporcionada por los tests automatizados (Pytest) y la validación de estilo.
- <b>Robustez de la Infraestructura Híbrida:</b> La implementación de un entorno dual (ofreciendo Docker para rapidez y Vagrant con Ansible para una simulación fiel de un servidor) supone alternativas muy efectivas para mitigar los posibles problemas de compatibilidad.
- <b>Automatización como Garantía de Calidad:</b> Delegar en GitHub Actions tareas repetitivas como el linting, la ejecución de pruebas y el despliegue y crear archivos de CI para verificar los commits de forma automática ha permitido al equipo centrar el tiempo disponible en la programación de funcionalidades y la lógica de negocio, reduciendo errores humanos en las entregas.

A continuación se señalan algunas funcionalidades que aportan valor directo a la gestión de los datasets y a la experiencia de la comunidad que podrían ser añadidas en un futuro.

- <b>Sistema de Valoración y Comentarios:</b> Permitir que los usuarios registrados puedan puntuar (sistema de estrellas) y comentar los datasets subidos por otros usuarios. Esto ayudará a identificar qué datasets son los más útiles o completos.
- <b>Perfiles de Usuario Públicos:</b> Crear una vista de perfil donde se pueda consultar el historial de contribuciones de un usuario (cuántos datasets ha subido, su valoración media), fomentando la participación activa en la plataforma.
- <b>Panel de Administración Básico:</b> Desarrollar una interfaz sencilla, accesible solo para usuarios con rol de administrador, para moderar el contenido (borrar datasets duplicados o inapropiados) y gestionar usuarios.

</div><div _ngcontent-ng-c3323941553="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></response-element></div></div>