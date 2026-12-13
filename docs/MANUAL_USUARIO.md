# Manual de usuario — MedPass

> Estado: guía inicial. Debe completarse con capturas tomadas de la versión final y verificarse durante la demostración.

## 1. Objetivo
MedPass es una aplicación de escritorio desarrollada con C# y Windows Forms para apoyar la gestión de usuarios, pacientes, citas médicas, pagos e información clínica.

## 2. Requisitos
- Equipo con Windows compatible con la aplicación.
- .NET Framework 4.7.2.
- Acceso a la instancia SQL Server configurada para MedPass.
- Base de datos BD_ReservasMedicas creada y disponible.
- Cuenta habilitada por el administrador.

La aplicación cliente requiere conexión con la base de datos configurada.

## 3. Inicio de la aplicación
1. Abrir el ejecutable de MedPass.
2. Esperar la pantalla de inicio de sesión.
3. Introducir las credenciales asignadas.
4. Seleccionar iniciar sesión.
5. Comprobar que se abra el módulo correspondiente al rol.

Si no se puede iniciar sesión, comprobar la disponibilidad de SQL Server, la existencia de la base de datos, la cadena de conexión y el estado de la cuenta. No compartir contraseñas en capturas ni incidencias.

**Captura pendiente:** pantalla real de inicio de sesión con datos ficticios y sin credenciales visibles.

## 4. Perfiles y funciones
MedPass contempla perfiles de administración, recepción y personal médico. Las opciones disponibles dependen de los permisos implementados y asignados a cada cuenta.

### 4.1. Administrador
Utiliza el módulo administrativo para gestionar las opciones habilitadas para su rol y supervisar la operación del sistema.

**Captura pendiente:** panel real de administración y descripción de las opciones comprobadas en la versión final.

### 4.2. Recepcionista
El módulo de recepción está orientado a tareas administrativas relacionadas con pacientes y citas, de acuerdo con los permisos asignados.

Flujo general que debe comprobarse:
1. Buscar o registrar al paciente.
2. Abrir el módulo de citas.
3. Seleccionar paciente, médico, especialidad y fecha/hora.
4. Completar el motivo y la información solicitada.
5. Confirmar el registro y verificar el resultado.
6. Consultar las citas programadas.

**Capturas pendientes:** formulario de pacientes, creación de citas y listado de citas.

### 4.3. Médico
El módulo médico reúne las opciones disponibles para consultar citas, pacientes e información clínica, según los permisos del usuario.

Consultar o modificar información clínica únicamente con una cuenta autorizada.

**Capturas pendientes:** citas del médico y pantallas clínicas, usando datos ficticios.

## 5. Gestión de citas
La documentación técnica del proyecto describe registro, consulta, modificación, reprogramación y cancelación de citas.
- Registrar: completar los datos y confirmar.
- Consultar: abrir el listado o panel de citas.
- Reprogramar: seleccionar la cita y modificar fecha u hora mediante la opción disponible.
- Cancelar: utilizar la acción correspondiente y comprobar el cambio de estado. La documentación describe una baja lógica para conservar el registro.
- Atender: utilizar la opción correspondiente cuando esté disponible para el rol médico.

No asumir que una operación se completó hasta que la aplicación confirme el resultado y los datos se reflejen correctamente.

## 6. Pagos e historial clínico
El sistema contempla registro y actualización de pagos asociados a citas, además de consulta y gestión de historiales clínicos. Estas funciones deben utilizarse únicamente con cuentas autorizadas.

**Capturas pendientes:** pagos e historial clínico con información ficticia.

## 7. Problemas frecuentes

| Problema | Comprobación |
|---|---|
| No abre la aplicación | Verificar Windows, .NET Framework 4.7.2 y archivos publicados. |
| No inicia sesión | Revisar credenciales, estado de cuenta y SQL Server. |
| Error de conexión | Verificar servidor, instancia, base de datos, permisos y red. |
| No aparecen registros | Confirmar filtros, datos existentes y permisos. |
| No permite una operación | Revisar campos obligatorios, validaciones y permisos del rol. |

Si continúa el problema, registrar el mensaje exacto y los pasos para reproducirlo. No adjuntar contraseñas ni datos reales de pacientes.

## 8. Uso responsable
- Utilizar cuentas personales autorizadas.
- No compartir credenciales.
- No consultar información clínica sin autorización.
- No usar datos reales de pacientes en demostraciones o capturas.
- Cerrar sesión al terminar.
- Reportar errores que comprometan confidencialidad o integridad.

## 9. Evidencias por incorporar
- [ ] Inicio de sesión.
- [ ] Panel de administración.
- [ ] Módulo de recepción.
- [ ] Registro y consulta de pacientes.
- [ ] Registro y consulta de citas.
- [ ] Cancelación o reprogramación.
- [ ] Módulo médico.
- [ ] Pagos.
- [ ] Historial clínico.

Las capturas deben corresponder a la versión final y no mostrar información personal o clínica real.
