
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

