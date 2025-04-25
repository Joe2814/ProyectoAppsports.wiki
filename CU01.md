## HU01  
Joseph Penagos edited this page on Apr 25 · 1 revision

### Identificación
| Campo         | Información           |
|---------------|-----------------------|
| Identificador | HU01                  |
| Nombre        | Registrar profesor    |

### Descripción
Como **profesor**, quiero registrarme en la aplicación proporcionando mi nombre, correo electrónico y contraseña (código de profesor) para poder acceder a las funcionalidades asignadas a mi rol.

### Criterios de aceptación
- El campo **Nombre** no debe estar vacío.  
- El campo **Correo electrónico** debe ser válido y único.  
- El campo **Contraseña (código de profesor)** debe cumplir requisitos mínimos de seguridad y formato.  
- Si el correo ya está registrado, se muestra un mensaje indicando que el profesor ya existe.  
- Al registrarse exitosamente, la información se almacena de forma segura en la base de datos.  
- El profesor recibe una confirmación de registro exitoso (por ejemplo, mensaje emergente o correo).  
- Tras el registro, se redirige al profesor a la pantalla de inicio de sesión o al dashboard correspondiente.  

### Mockups
N/A

### Autor
@Joseph Penagos

### Revisión: Registrar profesor

| Criterio       | Comentario                                                              | Realizado por      | Solucionado |
|----------------|-------------------------------------------------------------------------|--------------------|-------------|
| Independiente  | La historia puede implementarse sin depender de otras funcionalidades.   | @Joseph Penagos    | Sí/No       |
| Negociable     | Se pueden ajustar validaciones adicionales (por ejemplo, complejidad de contraseña). | @Joseph Penagos    | Sí/No       |
| Valiosa        | Permite que los profesores accedan al sistema, esencial para su rol.     | @Joseph Penagos    | Sí/No       |
| Estimable      | Está lo suficientemente detallada para estimar el esfuerzo de implementación. | @Joseph Penagos | Sí/No       |
| Pequeña        | Es una unidad de trabajo clara y acotada, implementable en un solo sprint. | @Joseph Penagos  | Sí/No       |
| Comprobable    | Puede probarse validando formatos, unicidad y el flujo completo de registro. | @Joseph Penagos | Sí/No       |
