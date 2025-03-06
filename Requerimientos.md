# Requerimientos del Sistema de Gestión para Club Deportivo

---

## Gestión de Usuarios

**RQ-01: Registro de estudiantes**  
- La aplicación debe permitir el registro de nuevos estudiantes mediante un formulario que incluya los siguientes datos:  
  - Nombre y apellido  
  - Fecha de nacimiento  
  - Documento de identidad  
  - Información de contacto (teléfono, correo electrónico)  
  - Dirección  
  - Información médica relevante (opcional)  
  - Datos del acudiente (en caso de menores de edad)  
- La información debe almacenarse de forma segura en la base de datos.

**RQ-02: Agrupación automática por edades**  
- El sistema debe calcular automáticamente la edad del estudiante con base en la fecha de nacimiento y asignarlo a un grupo de edad predefinido (ejemplo: 5-7 años, 8-10 años, 11-13 años, etc.).  
- Los grupos deben permitir ajustes manuales por parte de los administradores.

---

## Control de Asistencia

**RQ-03: Registro de asistencia**  
- Permitir a los entrenadores registrar la asistencia de los estudiantes a las actividades diarias mediante una interfaz fácil de usar.  
- Opción para marcar asistencia como "Presente", "Ausente" o "Justificada".  
- Permitir que los administradores accedan a la asistencia en tiempo real.

**RQ-04: Consulta del historial de asistencia**  
- Los administradores y entrenadores deben poder consultar el historial de asistencia de cada estudiante en cualquier momento.  
- La interfaz debe permitir filtros por fecha, grupo de edad y nombre del estudiante.

**RQ-16: Generación de reportes de asistencia**  
- El sistema debe generar informes detallados sobre la asistencia diaria de los estudiantes, incluyendo:
  - Listado de estudiantes presentes y ausentes.
  - Historial de asistencia individual y grupal.
  - Porcentaje de asistencia por estudiante y grupo de edad.
  - Exportación de reportes en formatos PDF y Excel.

---

## Gestión de Pagos

**RQ-05: Registro de pagos de cuotas**  
- Permitir que los administradores registren los pagos de cuotas mensuales de cada estudiante.  
- Incluir la fecha de pago, monto pagado y método de pago (efectivo, transferencia, tarjeta, etc.).  
- Generar comprobantes de pago digitales.

**RQ-06: Notificaciones de pagos pendientes**  
- Enviar notificaciones automáticas a los administradores y estudiantes sobre cuotas no pagadas o pendientes.  
- Configurar alertas por correo electrónico o notificaciones en la aplicación cuando una cuota esté próxima a vencer o haya vencido.

**RQ-07: Historial de pagos**  
- Mostrar un historial completo de los pagos realizados y pendientes para cada estudiante.  
- Permitir la consulta del estado financiero individual.

**RQ-08: Informes financieros**  
- Generar informes detallados sobre el estado financiero del club, incluyendo:
  - Ingresos por concepto de cuotas mensuales.
  - Listado de pagos pendientes.
  - Estadísticas de cumplimiento de pagos.
  - Exportación de informes en PDF y Excel.

**RQ-17: Estadísticas de pagos**  
- Crear estadísticas sobre los pagos realizados por los estudiantes, tanto globales como individuales.  
- Visualización de gráficos de tendencias de pago mensuales y anuales.

---

## Gestión de Entrenamientos

**RQ-09: Creación y programación de entrenamientos**  
- Los entrenadores deben poder crear y programar entrenamientos con la siguiente información:
  - Nombre del entrenamiento
  - Descripción
  - Fecha y hora
  - Grupo de edad asignado
  - Lugar de entrenamiento

**RQ-10: Asignación automática de entrenamientos**  
- Los estudiantes deben ser asignados automáticamente a los entrenamientos programados según su grupo de edad y nivel de habilidad.  
- Permitir ajustes manuales por parte de los administradores y entrenadores.

**RQ-11: Registro de participación en entrenamientos**  
- Permitir a los entrenadores registrar la participación de cada estudiante en los entrenamientos programados.  
- Registrar asistencia y desempeño en cada sesión.

---

## Interfaz y Usabilidad

**RQ-12: Facilidad de uso**  
- La aplicación debe ser intuitiva y fácil de usar para todos los perfiles de usuario: administradores, entrenadores y estudiantes.  
- Debe contar con un diseño accesible y optimizado para dispositivos móviles y escritorio.

**RQ-13: Organización de la información**  
- La información clave (asistencia, pagos y programación de entrenamientos) debe estar claramente visible y organizada en el panel principal.

**RQ-14: Perfiles de usuario y permisos**  
- El sistema debe permitir diferentes perfiles de usuario con permisos diferenciados:
  - **Administrador:** Gestión total del sistema, incluyendo registros, pagos, asistencia y reportes.
  - **Entrenador:** Gestión de entrenamientos y registro de asistencia de estudiantes.
  - **Estudiante:** Acceso a su propio historial de asistencia, pagos y entrenamientos programados.

**RQ-15: Acceso a información personal**  
- Los estudiantes deben poder consultar su propio historial de asistencia, pagos y entrenamientos desde su perfil en la aplicación.

---

## Resumen

El sistema debe garantizar un control eficiente del club deportivo, automatizando procesos clave como la gestión de asistencia, pagos y entrenamientos. Debe ser fácil de usar, accesible desde cualquier dispositivo y contar con notificaciones automáticas y reportes detallados para mejorar la administración del club.
