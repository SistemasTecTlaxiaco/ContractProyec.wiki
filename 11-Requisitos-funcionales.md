1. **Formulario de Registro**
   - **RF-REG-01:** El sistema debe proporcionar un formulario de registro con los siguientes campos obligatorios:
     - Nombre completo
     - Identificación
     - País
     - Estado
     - Ciudad
     - Comprobante de domicilio
     - Cuenta bancaria 
     - Correo electrónico
     - Contraseña
     - Confirmación de contraseña
     - Rol de usuario (vendedor o comprador)
     - Información adicional según el rol:
       - Para **vendedores**: experiencia profesional, habilidades, y área de especialización.
       - Para **compradores**: nombre de la empresa y sector en el que opera.
   - **RF-REG-02:** El sistema debe verificar que todos los campos obligatorios están completos antes de permitir el envío del formulario.

2. **Validación de Información**
   - **RF-REG-03:** El sistema debe verificar que el correo electrónico proporcionado tiene un formato válido.
   - **RF-REG-04:** El sistema debe validar que la contraseña cumpla con los requisitos de seguridad (por ejemplo, mínimo 8 caracteres, incluyendo mayúsculas, minúsculas y números).
   - **RF-REG-05:** El sistema debe verificar que la contraseña y la confirmación de contraseña coinciden.

3. **Verificación de Duplicidad**
   - **RF-REG-06:** El sistema debe comprobar que el correo electrónico ingresado no esté registrado previamente en la plataforma.
   - **RF-REG-07:** Si el correo electrónico ya existe, el sistema debe mostrar un mensaje indicando que el usuario ya está registrado y ofrecer una opción para recuperar la contraseña.

4. **Verificación de Correo Electrónico**
   - **RF-REG-08:** Tras completar el formulario, el sistema debe enviar un correo de verificación al usuario con un enlace de activación.
   - **RF-REG-09:** El sistema debe activar la cuenta solo después de que el usuario haga clic en el enlace de verificación en su correo electrónico.
   - **RF-REG-10:** Si el enlace de activación no se utiliza en un periodo determinado (por ejemplo, 24 horas), el registro debe quedar inactivo, y el usuario deberá registrarse nuevamente.

5. **Inicio de Sesión Automático después de Activación**
   - **RF-REG-11:** Después de verificar el correo electrónico, el sistema debe redirigir al usuario a la página de inicio de sesión y permitirle acceder con sus credenciales.

6. **Mensajes de Éxito y Error**
   - **RF-REG-12:** El sistema debe mostrar mensajes de éxito cuando el registro sea exitoso y mensajes de error claros en caso de que algún campo no cumpla con los requisitos.
