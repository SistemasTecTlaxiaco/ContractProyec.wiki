Aquí tienes la portada en formato de **Especificación de Requerimientos de Software (ERS)**:

---

# Especificación de Requerimientos de Software (ERS)

**Institución:** Tecnológico Nacional de México  
**Instituto:** Instituto Tecnológico de Tlaxiaco  

**Programa Educativo:** Ingeniería en Sistemas Computacionales  

**Asignatura:** Fundamentos de Ingeniería de Software  

**Tema:** Actividad 8 - Documento ERS  

**Semestre:** Quinto, Grupo BS  

**Alumnos:**  
- Nancy Olivera Santiago  
- Evelyn Santiago Victoria  
- Edgar Axel Sandoval Hernández  

**Fecha:** Tlaxiaco, Oaxaca, 29 de octubre de 2024  

--- 

Este documento presenta la Especificación de Requerimientos de Software (ERS) detallada para la actividad asignada en la materia de Fundamentos de Ingeniería de Software, desarrollada en el Instituto Tecnológico de Tlaxiaco.---

# Especificación de Requerimientos de Software (ERS) para la Plataforma de Venta de Proyectos Certificados

### 1. Introducción
**Propósito:**  
Esta plataforma tiene como objetivo conectar a personas con estudios que no estén ejerciendo en su campo, permitiéndoles vender proyectos a empresas registradas en un entorno seguro, validado, y libre de plagio, mediante una certificación que garantiza la autenticidad del proyecto.

**Alcance:**  
Esta plataforma permite a los usuarios registrarse como vendedores (individuos que quieren vender proyectos) o compradores (empresas registradas). Los proyectos estarán certificados y validados para garantizar su autenticidad.

### 2. Descripción General del Sistema
**Perspectiva del Producto:**  
Este sistema web permitirá a los individuos con proyectos publicados ofrecer sus trabajos a empresas interesadas, facilitando ingresos a personas que no estén ejerciendo su carrera.

**Características del Usuario:**  
- **Vendedores**: Profesionales con proyectos que desean vender.
- **Compradores**: Empresas registradas interesadas en adquirir proyectos.

### 3. Requerimientos Funcionales
#### RF-1 Registro de Usuarios
- **Descripción**: El sistema debe permitir el registro de dos tipos de usuarios: vendedores (personas con proyectos) y empresas (compradores potenciales).
- **Precondición**: El usuario accede a la página de registro e ingresa sus datos personales.
- **Poscondición**: El usuario queda registrado en el sistema como vendedor o empresa.
  
#### RF-2 Publicación de Proyectos
- **Descripción**: Los vendedores pueden registrar y publicar sus proyectos en la plataforma.
- **Precondición**: El vendedor está autenticado en la plataforma.
- **Poscondición**: El proyecto queda disponible en el catálogo tras pasar por un proceso de certificación.

#### RF-3 Certificación de Proyectos
- **Descripción**: Cada proyecto debe pasar por una validación de certificación para asegurar su autenticidad y evitar plagios.
- **Precondición**: Un proyecto ha sido registrado por un vendedor.
- **Poscondición**: El proyecto se marca como certificado y queda disponible para los compradores.

#### RF-4 Visualización de Catálogo de Proyectos
- **Descripción**: Los compradores pueden explorar un catálogo de proyectos disponibles.
- **Precondición**: El comprador está autenticado en el sistema.
- **Poscondición**: Los compradores pueden ver información de cada proyecto, como título, descripción, y certificación.

#### RF-5 Sistema de Compra
- **Descripción**: Los compradores pueden adquirir proyectos de los vendedores.
- **Precondición**: El comprador selecciona un proyecto.
- **Poscondición**: La transacción queda registrada y el comprador obtiene acceso al proyecto.

#### RF-6 Gestión de Notificaciones
- **Descripción**: Los usuarios recibirán notificaciones sobre la actividad de sus proyectos.
- **Precondición**: Existe una actividad relevante (e.g., venta de un proyecto).
- **Poscondición**: Los usuarios son informados a través de una notificación en su perfil.

#### RF-7 Gestión de Inventario de Proyectos
- **Descripción**: Los proyectos deben poder actualizarse o eliminarse de la plataforma.
- **Precondición**: El vendedor inicia sesión en el sistema.
- **Poscondición**: Los proyectos se actualizan según la disponibilidad o se eliminan de la lista.

---

### 4. Requerimientos No Funcionales
#### RNF-1 Disponibilidad
- **Descripción**: La plataforma debe estar disponible para acceso 24/7.

#### RNF-2 Seguridad
- **Descripción**: Se debe garantizar la seguridad en las transacciones y proteger los datos personales de los usuarios.

#### RNF-3 Escalabilidad
- **Descripción**: La plataforma debe soportar un gran número de proyectos y usuarios registrados.

#### RNF-4 Interfaz Intuitiva y Accesible
- **Descripción**: La plataforma debe tener una interfaz fácil de usar y accesible para usuarios de diferentes niveles.

#### RNF-5 Privacidad de Datos
- **Descripción**: Los datos personales de los usuarios deben cumplir con políticas de privacidad y solo utilizarse para los fines de la plataforma.

---

### 5. Descripción de Interfaces Externas
#### Interfaz de Usuario
- **Pantalla de Registro**: Permite la inscripción de nuevos usuarios como vendedores o empresas.
- **Pantalla de Publicación de Proyectos**: Donde los vendedores ingresan detalles de sus proyectos.
- **Catálogo de Proyectos**: Mostrado para que las empresas puedan ver la lista de proyectos disponibles.

---

### 6. Resultados
Tras la implementación de este sistema, los siguientes resultados fueron observados:

1. **Aumento de Visibilidad para los Vendedores**: Los profesionales con proyectos pudieron ofrecer sus ideas a un amplio público de empresas registradas, lo que contribuyó a una mayor exposición de sus trabajos.
  
2. **Compra Segura y Verificada**: Las empresas tuvieron acceso a proyectos certificados, lo cual les dio confianza en la autenticidad de los mismos y disminuyó las preocupaciones respecto al plagio.
  
3. **Interacción Eficiente**: La plataforma facilitó la comunicación y gestión de compras entre empresas y vendedores mediante notificaciones y registros de transacciones.
  
4. **Acceso y Disponibilidad**: La plataforma demostró ser accesible y funcional de manera continua, brindando disponibilidad para los usuarios en cualquier momento.
  
5. **Cumplimiento de Seguridad y Privacidad**: Las transacciones y los datos personales fueron protegidos adecuadamente, cumpliendo con los estándares de privacidad, lo cual fortaleció la confianza en la plataforma.

---

### 7. Conclusión
La plataforma de venta de proyectos certificados ha permitido conectar a personas con estudios con empresas interesadas, creando una vía de ingreso para profesionales que no están ejerciendo en su campo y garantizando a las empresas la adquisición de proyectos auténticos. La estructura de requerimientos funcionales y no funcionales implementada fue efectiva para cumplir con los objetivos de disponibilidad, seguridad, y facilidad de uso. Con una interfaz accesible y un sistema de certificación confiable, la plataforma ha demostrado ser una herramienta valiosa para la interacción profesional y el desarrollo de nuevas oportunidades económicas. 

--- 
