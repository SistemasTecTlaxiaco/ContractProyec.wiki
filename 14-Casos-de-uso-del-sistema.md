## CU01 - Registro de Usuario
   - **Descripción:** Permite que nuevos usuarios se registren en la plataforma como vendedores o compradores.
   - **Actores:** Usuario (vendedor o comprador)
   - **Flujo Principal:**
     1. El usuario ingresa su información personal y de perfil.
     2. El sistema verifica la duplicidad del correo electrónico.
     3. El sistema envía un correo de verificación al usuario.
     4. El usuario confirma su cuenta mediante el enlace de activación.
     5. El sistema activa la cuenta y permite el acceso.

## CU02 - Inicio de Sesión
   - **Descripción:** Permite que los usuarios registrados ingresen a la plataforma con su correo y contraseña.
   - **Actores:** Usuario (vendedor o comprador)
   - **Flujo Principal:**
     1. El usuario ingresa su correo electrónico y contraseña.
     2. El sistema verifica las credenciales.
     3. Si son correctas, el usuario accede a su cuenta.

## CU03 - Gestión de Perfil
   - **Descripción:** Permite a los usuarios editar su perfil, incluyendo información personal y de especialización.
   - **Actores:** Usuario (vendedor o comprador)
   - **Flujo Principal:**
     1. El usuario accede a su perfil.
     2. El sistema muestra la información actual.
     3. El usuario edita y guarda los cambios.
     4. El sistema actualiza la información en la base de datos.

## CU04 - Publicación de Proyecto
   - **Descripción:** Permite a los vendedores crear y publicar nuevos proyectos en la plataforma.
   - **Actores:** Vendedor
   - **Flujo Principal:**
     1. El vendedor selecciona la opción de crear un nuevo proyecto.
     2. Ingresa el título, descripción, área de especialización y sube el archivo del proyecto.
     3. El sistema verifica los datos y publica el proyecto.

## CU05 - Certificación de Proyecto
   - **Descripción:** Permite que el sistema o el administrador certifique los proyectos para asegurar su autenticidad.
   - **Actores:** Administrador
   - **Flujo Principal:**
     1. El administrador revisa el proyecto y su documentación.
     2. Si es aprobado, el sistema marca el proyecto como certificado.
     3. El sistema muestra el estado de certificación en el perfil del proyecto.

## CU06 - Búsqueda y Visualización de Proyectos
   - **Descripción:** Permite a los compradores buscar proyectos según área de especialización y otros criterios.
   - **Actores:** Comprador
   - **Flujo Principal:**
     1. El comprador utiliza el buscador para introducir criterios de búsqueda.
     2. El sistema filtra los proyectos y muestra los resultados.
     3. El comprador selecciona un proyecto para ver los detalles.

## CU07 - Adquisición de Proyecto
   - **Descripción:** Permite a los compradores adquirir un proyecto de un vendedor.
   - **Actores:** Comprador
   - **Flujo Principal:**
     1. El comprador selecciona el proyecto que desea adquirir.
     2. El sistema solicita confirmación de compra.
     3. El comprador realiza el pago a través del sistema.
     4. El sistema registra la transacción y habilita la descarga del proyecto.

## CU08 - Gestión de Transacciones
   - **Descripción:** Permite a los usuarios (compradores y vendedores) ver el historial de sus transacciones en la plataforma.
   - **Actores:** Usuario (vendedor o comprador)
   - **Flujo Principal:**
     1. El usuario accede a su historial de transacciones.
     2. El sistema muestra una lista de transacciones con detalles (fecha, monto, proyecto).
     3. El usuario selecciona una transacción para ver los detalles completos.

## CU09 - Recuperación de Contraseña
   - **Descripción:** Permite que los usuarios recuperen su contraseña en caso de olvidarla.
   - **Actores:** Usuario (vendedor o comprador)
   - **Flujo Principal:**
     1. El usuario selecciona la opción de recuperación de contraseña.
     2. El sistema envía un correo con un enlace de recuperación.
     3. El usuario sigue el enlace e ingresa una nueva contraseña.
     4. El sistema actualiza la contraseña.

## CU10 - Gestión de Usuarios
   - **Descripción:** Permite al administrador gestionar cuentas de usuarios en la plataforma.
   - **Actores:** Administrador
   - **Flujo Principal:**
     1. El administrador accede a la lista de usuarios.
     2. El sistema muestra una lista con opciones para ver, editar, suspender o eliminar usuarios.
     3. El administrador realiza la acción deseada, y el sistema aplica los cambios.

