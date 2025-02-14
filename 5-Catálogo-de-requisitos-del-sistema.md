
### 5.1 Requisitos de almacenamiento de información.

| **RI-01** | Almacenamiento de información de usuarios |
| --- | --- |
| **Versión** | 1.0 (07/11/2024) |
| **Autores** | • Evelyn Santiago Victoria (Departamento de Seguridad) |
| **Fuentes** | • Documentación de políticas de privacidad (Plataforma Blockchain) |
| **Objetivos asociados** | OBJ-01: Asegurar la identidad y confiabilidad de los participantes |
| **Requisitos asociados** | RF-01: Autenticación en Blockchain |
| **Descripción** | El sistema deberá almacenar la información correspondiente a la identidad de los usuarios registrados. En concreto: |
| **Datos específicos** | Nombre de usuario, clave pública de autenticación, historial de transacciones. |
| **Intervalo temporal** | Sólo presente |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En desarrollo |
| **Estabilidad** | Alta |
| **Comentarios** | Se utilizará cifrado para proteger la información personal de los usuarios. |

---

| **RI-02** | Almacenamiento de proyectos y servicios publicados |
| --- | --- |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | • Nancy Olivera Santiago  (Departamento de Desarrollo) |
| **Fuentes** | • Documentación interna de la plataforma |
| **Objetivos asociados** | OBJ-02: Transparencia en la oferta de servicios y proyectos |
| **Requisitos asociados** | RF-02: Publicación de proyectos y servicios |
| **Descripción** | El sistema deberá almacenar la información correspondiente a los proyectos y servicios ofrecidos por los profesionales. En concreto: |
| **Datos específicos** | Descripción del proyecto, categoría, duración estimada, costo, requisitos técnicos. |
| **Intervalo temporal** | Pasado y presente |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estado** | Pendiente |
| **Estabilidad** | Alta |
| **Comentarios** | La información de proyectos antiguos quedará almacenada para referencia histórica. |

---

| **RI-03** | Almacenamiento de transacciones y pagos |
| --- | --- |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | • Kevin Andrew Osorio Aparicio (Departamento de Finanzas) |
| **Fuentes** | • Manual de auditoría financiera (Plataforma Blockchain) |
| **Objetivos asociados** | OBJ-03: Seguridad y transparencia en las transacciones |
| **Requisitos asociados** | RF-05: Gestión de pagos y transacciones seguras |
| **Descripción** | El sistema deberá almacenar la información correspondiente a las transacciones financieras realizadas en la plataforma. En concreto: |
| **Datos específicos** | Monto de la transacción, moneda o token utilizado, fechas de pago y liberación de fondos, identificadores de contratos inteligentes asociados. |
| **Intervalo temporal** | Pasado y presente |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estado** | En revisión |
| **Estabilidad** | Media |
| **Comentarios** | Los datos serán usados para auditorías y verificación de cumplimiento en pagos. |


### 5.2 Requisitos funcionales

| **RF-01** | Registro y autenticación en Blockchain |
| --- | --- |
| **Versión** | v1.0 (2025-02-07) |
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
| **Versión** | v1.0 (2025-02-07) |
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


 #### 5.2.1 Diagramas de casos de uso

![Relaciones entre casos de uso](https://github.com/user-attachments/assets/b6ef0392-3bc5-419d-b1b2-33af01e7c11e)
![Organización de casos de uso](https://github.com/user-attachments/assets/23540a55-5c98-4c8d-95b6-0a8a51f5238c)
![Gestion del proyecto](https://github.com/user-attachments/assets/fbfa0cd5-740b-4885-a774-9277ba6b0d8c)
![Diagrama de Casos de Uso](https://github.com/user-attachments/assets/4013f297-834e-4dd4-9f4b-f62b24ace661)


 #### 5.2.2 Definición de actores
| **ACT-01** | Empresa |
| --- | --- |
| **Versión** | 1.0 (07/11/2024) |
| **Autores** | • Santiago Victoria Evelyn  (Departamento de Análisis) |
| **Fuentes** | • Documentación interna (Plataforma Blockchain) |
| **Descripción** | Este actor representa a una empresa que busca contratar servicios o comprar proyectos. |
| **Comentarios** | Las empresas pueden navegar por los proyectos, negociar términos y verificar entregas antes de liberar el pago. |

---

| **ACT-02** | Profesional |
| --- | --- |
| **Versión** | 1.0 (07/11/2024) |
| **Autores** | • Kevin Andrew Osorio Aparicio (Departamento de Análisis) |
| **Fuentes** | • Requisitos de usuarios (Plataforma Blockchain) |
| **Descripción** | Este actor representa a un profesional que ofrece sus servicios o proyectos a las empresas. |
| **Comentarios** | Los profesionales pueden publicar sus servicios, negociar contratos y recibir pagos mediante contratos inteligentes. |

---

| **ACT-03** | Administrador de la Plataforma |
| --- | --- |
| **Versión** | 1.0 (07/11/2024) |
| **Autores** | •Nancy Olivera Santiago  (Departamento de Soporte) |
| **Fuentes** | • Manual de administración (Plataforma Blockchain) |
| **Descripción** | Este actor representa al administrador que supervisa el correcto funcionamiento de la plataforma. |
| **Comentarios** | El administrador tiene permisos para realizar tareas de mantenimiento, resolver disputas y verificar la integridad del sistema. |

 #### 5.2.3 Casos de uso del sistema

### CU–01: Alta Proyecto

| **Campo**                  | **Descripción** |
|----------------------------|-----------------|
| **Identificador y Nombre** | CU–001 Subir Proyecto |
| **Versión**                | 2.0 (30/10/2024) |
| **Autores**                | Kevin Andrew Osorio Aparicio |
| **Fuentes**                | Documentación del proyecto, Web 3.0 |
| **Objetivos asociados**    | OBJ–01 Permitir la publicación de proyectos por los profesionales en la blockchain |
| **Requisitos asociados**   | RF–001 Alta proyecto mediante NFT |
| **Descripción**            | Proceso mediante el cual el profesional sube un proyecto a la plataforma, convirtiéndolo en un NFT (Token No Fungible) para garantizar su autenticidad y propiedad. |
| **Precondición**           | El profesional debe tener una wallet digital y haber validado su identidad mediante KYC (Know Your Customer). |
| **Secuencia**              | 1. Profesional accede a la opción de subir proyecto. <br> 2. Completa los detalles del proyecto y lo tokeniza como NFT. <br> 3. La plataforma guarda el proyecto en la blockchain. <br> 4. El NFT es emitido y asociado a la wallet del profesional. |
| **Postcondición**          | El proyecto queda visible para las empresas en la plataforma y su propiedad está registrada en la blockchain. |

---

### CU–02: Comprar Proyecto 

| **Campo**                  | **Descripción** |
|----------------------------|-----------------|
| **Identificador y Nombre** | CU–003 Comprar Proyecto |
| **Versión**                | 2.0 (30/10/2024) |
| **Autores**                | Santiago Victoria Evelyn  |
| **Fuentes**                | Documentación del proyecto, Web 3.0 |
| **Objetivos asociados**    | OBJ–03 Permitir la compra de proyectos publicados mediante contratos inteligentes y criptomonedas |
| **Requisitos asociados**   | RF–003 Compra de proyecto mediante contrato inteligente y tokens |
| **Descripción**            | La empresa selecciona y compra un proyecto usando contratos inteligentes y pagando con tokens o criptomonedas. La propiedad del NFT se transfiere automáticamente a la wallet de la empresa. |
| **Precondición**           | La empresa debe tener una wallet digital con fondos suficientes y haber validado su identidad mediante KYC. |
| **Secuencia**              | 1. Empresa selecciona proyecto. <br> 2. Confirma la compra y activa el contrato inteligente. <br> 3. El pago se realiza en tokens o criptomonedas. <br> 4. El NFT del proyecto se transfiere a la wallet de la empresa. |
| **Postcondición**          | El proyecto es adquirido, el contrato se ejecuta y la propiedad del NFT se transfiere a la empresa. |

---

### CU–03: Verificación de Identidad (Web 3.0)

| **Campo**                  | **Descripción** |
|----------------------------|-----------------|
| **Identificador y Nombre** | CU–004 Verificación de Identidad |
| **Versión**                | 2.0 (30/10/2024) |
| **Autores**                | Kevin Andrew Osorio Aparicio |
| **Fuentes**                | Documentación del proyecto, Web 3.0 |
| **Objetivos asociados**    | OBJ–04 Garantizar la autenticidad de profesionales y empresas mediante blockchain |
| **Requisitos asociados**   | RF–004 Verificación de identidad mediante KYC y blockchain |
| **Descripción**            | Proceso mediante el cual profesionales y empresas verifican su identidad utilizando KYC y registrando su información en la blockchain para garantizar transparencia y seguridad. |
| **Precondición**           | El usuario (profesional o empresa) debe tener una wallet digital y proporcionar documentación válida. |
| **Secuencia**              | 1. Usuario accede a la opción de verificación de identidad. <br> 2. Sube documentación requerida (KYC). <br> 3. La plataforma valida la información y la registra en la blockchain. <br> 4. Se emite un token de verificación asociado a la wallet del usuario. |
| **Postcondición**          | El usuario queda verificado y puede acceder a funcionalidades avanzadas de la plataforma. |

---

### CU–04: Recompensas y Reputación

| **Campo**                  | **Descripción** |
|----------------------------|-----------------|
| **Identificador y Nombre** | CU–005 Recompensas y Reputación |
| **Versión**                | 2.0 (30/10/2024) |
| **Autores**                | Kevin Andrew Osorio Aparicio |
| **Fuentes**                | Documentación del proyecto, Web 3.0 |
| **Objetivos asociados**    | OBJ–05 Incentivar la participación y calidad de proyectos mediante tokens y reputación en blockchain |
| **Requisitos asociados**   | RF–005 Sistema de recompensas y reputación basado en tokens |
| **Descripción**            | Los profesionales y empresas reciben tokens como recompensa por actividades en la plataforma (subir proyectos, comprar, reseñas positivas). La reputación se registra en la blockchain. |
| **Precondición**           | El usuario debe estar verificado y tener una wallet digital. |
| **Secuencia**              | 1. Usuario realiza una acción (subir proyecto, comprar, reseñar). <br> 2. La plataforma valida la acción y emite tokens de recompensa. <br> 3. La reputación del usuario se actualiza en la blockchain. |
| **Postcondición**          | El usuario recibe tokens y su reputación queda registrada en la blockchain. |

---

### CU–05: Gestión de Contratos Inteligentes 

| **Campo**                  | **Descripción** |
|----------------------------|-----------------|
| **Identificador y Nombre** | CU–006 Gestión de Contratos Inteligentes |
| **Versión**                | 2.0 (30/10/2024) |
| **Autores**                | Santiago Victoria Evelyn |
| **Fuentes**                | Documentación del proyecto, Web 3.0 |
| **Objetivos asociados**    | OBJ–06 Automatizar transacciones y acuerdos mediante contratos inteligentes |
| **Requisitos asociados**   | RF–006 Implementación de contratos inteligentes |
| **Descripción**            | La plataforma utiliza contratos inteligentes para gestionar transacciones, acuerdos y pagos entre profesionales y empresas de manera automatizada y segura. |
| **Precondición**           | Las partes involucradas deben tener wallets digitales y estar verificadas. |
| **Secuencia**              | 1. Las partes acuerdan términos y condiciones. <br> 2. Se crea un contrato inteligente en la blockchain. <br> 3. El contrato se ejecuta automáticamente al cumplirse las condiciones. |
| **Postcondición**          | La transacción se completa y se registra en la blockchain. |

---

### 5.3 Requisitos No Funcionales

| **RNF-01** | Seguridad de la información en Blockchain |
| --- | --- |
| **Descripción** | La plataforma debe asegurar la confidencialidad, integridad y disponibilidad de los datos de los usuarios utilizando tecnología blockchain. Toda la información relacionada con identidades, proyectos, y transacciones debe estar encriptada para evitar accesos no autorizados y mitigar riesgos de fraude o suplantación de identidad. |
| **Criterios de evaluación** | La encriptación de datos debe cumplir con el estándar AES-256 y la autenticación debe seguir un protocolo de múltiples factores. Pruebas de seguridad deben realizarse periódicamente para asegurar la solidez de la plataforma ante posibles vulnerabilidades. |
| **Importancia** | Crítica |
| **Urgencia** | Alta |
| **Estabilidad** | Alta |
| **Comentarios** | La seguridad en blockchain es crucial para mantener la confianza de los usuarios en la plataforma. |

---

| **RNF-02** | Rendimiento y velocidad de respuesta |
| --- | --- |
| **Descripción** | La plataforma debe ser capaz de procesar las solicitudes de los usuarios (registro, autenticación, publicación de proyectos, búsqueda, creación de contratos) en menos de 5 segundos, incluso en condiciones de alta demanda. |
| **Criterios de evaluación** | Las pruebas de carga deben demostrar que el sistema puede manejar hasta 10,000 usuarios simultáneos sin degradación en el rendimiento. Los tiempos de respuesta en cada operación deben ser menores a 5 segundos. |
| **Importancia** | Alta |
| **Urgencia** | Media |
| **Estabilidad** | Media |
| **Comentarios** | Un rendimiento alto es necesario para garantizar una experiencia de usuario satisfactoria, especialmente en transacciones con contratos inteligentes. |

---

| **RNF-03** | Escalabilidad |
| --- | --- |
| **Descripción** | La plataforma debe poder escalar horizontal y verticalmente para soportar el crecimiento de usuarios y transacciones en el tiempo. Debe permitir la adición de nuevos servidores y el aumento de capacidad en la infraestructura de blockchain sin interrupciones. |
| **Criterios de evaluación** | La infraestructura debe soportar una duplicación de usuarios y proyectos en un período de 1 año sin afectación en el rendimiento. |
| **Importancia** | Alta |
| **Urgencia** | Baja |
| **Estabilidad** | Alta |
| **Comentarios** | La escalabilidad es esencial para permitir el crecimiento continuo de la plataforma sin la necesidad de rediseñar la arquitectura. |

---

| **RNF-04** | Disponibilidad y tolerancia a fallos |
| --- | --- |
| **Descripción** | La plataforma debe garantizar una disponibilidad mínima del 99.9% y debe contar con mecanismos de recuperación ante fallos para evitar interrupciones en el servicio. Esto incluye el uso de redundancia en servidores y almacenamiento en blockchain distribuido. |
| **Criterios de evaluación** | Pruebas de resiliencia y redundancia deben demostrar que el sistema puede soportar fallos en hasta un 20% de los nodos sin interrupción del servicio. |
| **Importancia** | Alta |
| **Urgencia** | Alta |
| **Estabilidad** | Media |
| **Comentarios** | La alta disponibilidad asegura que los usuarios puedan acceder al sistema en cualquier momento sin interrupciones, lo cual es esencial en una plataforma basada en blockchain. |

---

| **RNF-05** | Usabilidad y accesibilidad |
| --- | --- |
| **Descripción** | La interfaz de usuario debe ser intuitiva y accesible, permitiendo que los usuarios realicen las principales acciones (registro, publicación de proyectos, búsqueda, negociación) con facilidad. La plataforma debe cumplir con las pautas de accesibilidad WCAG 2.1 para asegurar el acceso a usuarios con discapacidades. |
| **Criterios de evaluación** | Las pruebas de usabilidad deben mostrar que el 90% de los usuarios pueden completar una tarea básica en menos de 3 minutos, y debe cumplir con los estándares AA de accesibilidad. |
| **Importancia** | Media |
| **Urgencia** | Media |
| **Estabilidad** | Alta |
| **Comentarios** | Una alta usabilidad y accesibilidad fomentan la satisfacción del usuario y permiten la inclusión de una mayor cantidad de participantes en la plataforma. |

---

| **RNF-06** | Mantenimiento y actualizaciones automáticas |
| --- | --- |
| **Descripción** | La plataforma debe permitir la implementación de actualizaciones y parches sin interrupciones en el servicio. Los procesos de mantenimiento deben ejecutarse de manera programada y ser transparentes para los usuarios. |
| **Criterios de evaluación** | Las actualizaciones deben realizarse sin interrupciones visibles para los usuarios y deben completarse en menos de 5 minutos. |
| **Importancia** | Media |
| **Urgencia** | Baja |
| **Estabilidad** | Media |
| **Comentarios** | Las actualizaciones constantes aseguran que la plataforma esté libre de errores y al día con las últimas mejoras de seguridad. |

---

| **RNF-07** | Interoperabilidad con otros sistemas de blockchain |
| --- | --- |
| **Descripción** | La plataforma debe ser capaz de interoperar con otras redes de blockchain para permitir la migración de datos o la integración de servicios adicionales si es necesario. Esto permitirá mayor flexibilidad y alcance para los usuarios que utilizan otras plataformas de blockchain. |
| **Criterios de evaluación** | La plataforma debe ser compatible con al menos 2 redes de blockchain adicionales y poder realizar migraciones de datos sin pérdida de información. |
| **Importancia** | Media |
| **Urgencia** | Baja |
| **Estabilidad** | Media |
| **Comentarios** | La interoperabilidad mejora la flexibilidad de la plataforma, permitiendo su integración en ecosistemas de blockchain más amplios. |



