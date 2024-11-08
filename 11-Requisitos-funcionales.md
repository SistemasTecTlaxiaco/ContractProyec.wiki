
---

| **RF-01** | Registro y autenticación en Blockchain |
| --- | --- |
| **Versión** | v1.0 (2024-11-07) |
| **Autores** | Equipo de desarrollo Blockchain |
| **Fuentes** | Documentación de seguridad en blockchain |
| **Objetivos asociados** | OBJ-1 <Asegurar la identidad y confiabilidad de los participantes> |
| **Requisitos asociados** | REQ-1 <Sistema de registro basado en blockchain> |
| **Descripción** | La plataforma debe permitir que los profesionales y empresas se registren y autentiquen mediante blockchain, garantizando la confiabilidad de los usuarios. Este proceso debe realizarse de manera segura, evitando la duplicación de identidad y permitiendo la trazabilidad de los usuarios dentro de la plataforma. |
| **Precondición** | El usuario debe contar con una cartera de criptomonedas compatible con la plataforma. |
| **Secuencia normal** |
| Paso | Acción |
| --- | --- |
| P1 | El usuario (profesional o empresa) selecciona la opción de "Registro". |
| P2 | La plataforma solicita al usuario datos básicos (nombre, correo electrónico) y verifica su identidad a través de blockchain. |
| P3 | El sistema autentica al usuario y almacena su identidad en la cadena de bloques. |
| **Postcondición** | El usuario queda registrado y autenticado en la plataforma. |
| **Excepciones** |
| Paso | Acción |
| --- | --- |
| E1 | Si la conexión a la red blockchain falla, el registro no se completa y se notifica al usuario. |
| **Rendimiento** | Tiempo de respuesta menor a 5 segundos. |
| **Frecuencia esperada** | A diario |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Activo |
| **Estabilidad** | Alta |
| **Comentarios** | La autenticación blockchain asegura transparencia y confianza entre usuarios. |

---

| **RF-02** | Publicación de proyectos y servicios |
| --- | --- |
| **Versión** | v1.0 (2024-11-07) |
| **Autores** | Equipo de desarrollo de plataforma |
| **Fuentes** | Documentación de especificaciones de la plataforma |
| **Objetivos asociados** | OBJ-2 <Permitir a los profesionales ofrecer servicios de manera transparente> |
| **Requisitos asociados** | REQ-2 <Formulario de publicación de proyectos en blockchain> |
| **Descripción** | Los profesionales deben poder publicar proyectos y servicios en la plataforma, detallando información como tipo de trabajo, duración estimada y costos. Estos datos deben almacenarse en la blockchain para garantizar transparencia y accesibilidad a los posibles clientes (empresas). |
| **Precondición** | El profesional debe estar autenticado y tener un perfil en la plataforma. |
| **Secuencia normal** |
| Paso | Acción |
| --- | --- |
| P1 | El profesional accede a su perfil y selecciona "Publicar Proyecto". |
| P2 | La plataforma solicita detalles del proyecto, incluyendo descripción, duración y costo estimado. |
| P3 | El sistema guarda la información en la blockchain y publica el proyecto en el listado. |
| **Postcondición** | El proyecto o servicio queda visible para todas las empresas en la plataforma. |
| **Excepciones** |
| Paso | Acción |
| --- | --- |
| E1 | Si el profesional no completa la información requerida, la publicación no se realiza. |
| **Rendimiento** | Tiempo de respuesta menor a 3 segundos. |
| **Frecuencia esperada** | Variable |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Activo |
| **Estabilidad** | Media |
| **Comentarios** | Este proceso facilita la visualización de proyectos sin intermediarios. |

---

| **RF-03** | Búsqueda y selección de proyectos por empresas |
| --- | --- |
| **Versión** | v1.0 (2024-11-07) |
| **Autores** | Equipo de desarrollo de plataforma |
| **Fuentes** | Documentación de usuario de la plataforma |
| **Objetivos asociados** | OBJ-3 <Permitir a las empresas buscar y seleccionar proyectos fácilmente> |
| **Requisitos asociados** | REQ-3 <Motor de búsqueda de proyectos> |
| **Descripción** | Las empresas deben poder navegar y buscar proyectos publicados por los profesionales en la plataforma, usando filtros por categoría, duración, costo y otras especificaciones. |
| **Precondición** | La empresa debe estar autenticada en la plataforma. |
| **Secuencia normal** |
| Paso | Acción |
| --- | --- |
| P1 | La empresa accede a la plataforma y selecciona "Buscar Proyectos". |
| P2 | La plataforma muestra un listado de proyectos, permitiendo aplicar filtros. |
| P3 | La empresa selecciona un proyecto y puede revisar los detalles publicados. |
| **Postcondición** | La empresa visualiza el proyecto deseado y puede proceder a la negociación. |
| **Excepciones** |
| Paso | Acción |
| --- | --- |
| E1 | Si no se encuentran proyectos con los filtros aplicados, se muestra un mensaje de "No hay resultados". |
| **Rendimiento** | Tiempo de respuesta menor a 3 segundos. |
| **Frecuencia esperada** | Variable |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estado** | Activo |
| **Estabilidad** | Alta |
| **Comentarios** | La búsqueda optimizada ayuda a conectar empresas con profesionales de manera rápida. |

---

| **RF-04** | Creación de contratos inteligentes para acuerdos de proyectos |
| --- | --- |
| **Versión** | v1.0 (2024-11-07) |
| **Autores** | Equipo de desarrollo de contratos inteligentes |
| **Fuentes** | Documentación de contratos inteligentes en blockchain |
| **Objetivos asociados** | OBJ-4 <Formalizar acuerdos de manera automática y segura> |
| **Requisitos asociados** | REQ-4 <Implementación de contratos inteligentes en proyectos> |
| **Descripción** | Cuando una empresa selecciona un proyecto, ambas partes pueden negociar términos específicos. Una vez acordado, el sistema generará un contrato inteligente que ejecutará los términos de manera automática, incluyendo la liberación de fondos tras la entrega exitosa del proyecto. |
| **Precondición** | Tanto la empresa como el profesional deben estar de acuerdo con los términos. |
| **Secuencia normal** |
| Paso | Acción |
| --- | --- |
| P1 | La empresa selecciona el proyecto y acuerda términos con el profesional. |
| P2 | La plataforma crea un contrato inteligente en la blockchain, con los términos acordados. |
| P3 | El contrato queda registrado y visible para ambas partes. |
| **Postcondición** | El contrato inteligente está activo y ejecutará los términos acordados automáticamente. |
| **Excepciones** |
| Paso | Acción |
| --- | --- |
| E1 | Si una de las partes rechaza los términos, el contrato no se crea. |
| **Rendimiento** | Tiempo de creación menor a 10 segundos. |
| **Frecuencia esperada** | A demanda |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | Activo |
| **Estabilidad** | Alta |
| **Comentarios** | La automatización de contratos mejora la seguridad y reduce la necesidad de intermediarios. |

