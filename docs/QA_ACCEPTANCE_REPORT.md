# QA & Acceptance Report — MedPass

> Estado: pendiente de ejecución y firma de pruebas de aceptación sobre la versión candidata/final. Este informe distingue las funciones descritas en el repositorio de los resultados que deben comprobarse.

## 1. Objetivo
Registrar pruebas funcionales y técnicas, comparar resultados esperados y obtenidos, documentar defectos y establecer limitaciones antes de publicar la versión estable.

## 2. Alcance
- Inicio de sesión y control de acceso por roles.
- Registro y consulta de pacientes.
- Registro, consulta, modificación, reprogramación y cancelación de citas.
- Validación de disponibilidad médica.
- Registro y actualización de pagos.
- Consulta y gestión de historiales clínicos.
- Integridad de datos y transacciones SQL.
- Instalación y ejecución en otro equipo.

## 3. Entorno de pruebas

| Elemento | Valor verificado |
|---|---|
| Versión / tag probado | Pendiente |
| Commit probado | Pendiente |
| Sistema operativo | Pendiente |
| .NET Framework | 4.7.2 objetivo; confirmar runtime instalado |
| SQL Server | Pendiente |
| Base de datos | BD_ReservasMedicas |
| Equipo | Pendiente |
| Responsable y fecha | Pendiente |

Utilizar datos ficticios. No incluir datos reales de pacientes.

## 4. Casos de prueba

Convención: P = pendiente; A = aprobado con evidencia; F = fallido; B = bloqueado.

| ID | Caso | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| QA-01 | Abrir aplicación | Pantalla inicial sin excepción | Pendiente | P |
| QA-02 | Inicio de sesión válido | Abre el módulo autorizado | Pendiente | P |
| QA-03 | Contraseña incorrecta | Rechaza acceso sin revelar información sensible | Pendiente | P |
| QA-04 | Acceso por roles | Cada rol accede solo a opciones autorizadas | Pendiente | P |
| QA-05 | Registrar paciente válido | Guarda y permite consultar | Pendiente | P |
| QA-06 | Formulario incompleto | Valida y no guarda datos inválidos | Pendiente | P |
| QA-07 | Cita con médico disponible | Registra y refleja la cita | Pendiente | P |
| QA-08 | Cita en horario no disponible | Impide la reserva incompatible | Pendiente | P |
| QA-09 | Cita duplicada | Evita duplicación según reglas del sistema | Pendiente | P |
| QA-10 | Reprogramar cita | Actualiza fecha/hora consistentemente | Pendiente | P |
| QA-11 | Cancelar cita | Cambia estado y conserva trazabilidad | Pendiente | P |
| QA-12 | Registrar pago | Guarda relación y estado correctos | Pendiente | P |
| QA-13 | Error en cita/pago | Evita escrituras parciales mediante transacción | Pendiente | P |
| QA-14 | Consultar historial autorizado | Muestra información permitida | Pendiente | P |
| QA-15 | Consultar historial sin permiso | Deniega acceso | Pendiente | P |
| QA-16 | Ejecutar en otro equipo | Abre y conecta con configuración documentada | Pendiente | P |
| QA-17 | Pérdida de conexión SQL | Informa error sin exponer datos sensibles | Pendiente | P |
| QA-18 | Compilar Release | Compilación correcta | Pendiente | P |
| QA-19 | Restaurar respaldo | Datos recuperados consistentes | Pendiente | P |

## 5. Procedimiento
1. Preparar entorno y datos ficticios.
2. Registrar versión y commit exactos.
3. Ejecutar los pasos del caso.
4. Anotar el resultado real.
5. Adjuntar captura o evidencia técnica sin datos sensibles.
6. Marcar A, F o B y explicar desviaciones.
7. Si falla, registrar un Issue y enlazarlo.
8. Repetir la prueba después de corregir el defecto.

## 6. Registro de defectos

| Issue | Descripción | Severidad | Estado | Commit de corrección |
|---|---|---|---|---|
| Pendiente | Completar durante pruebas | Pendiente | Pendiente | Pendiente |

No marcar defectos como corregidos sin repetir la prueba afectada.

## 7. Limitaciones y riesgos conocidos
La Engineering Review identifica aspectos que requieren seguimiento:
- Verificación completa de operaciones CRUD.
- Centralización de cadenas de conexión.
- Eliminación de dependencias de nombres de equipos locales.
- Hash y salt para contraseñas.
- Refuerzo de autorización por roles.
- Prevención de citas duplicadas mediante restricciones y transacciones.
- Respaldos y pruebas de restauración.
- Auditoría de operaciones.
- Protección de datos personales y clínicos.
- Pruebas con múltiples usuarios.

La cadena de conexión identificada en src/ConexionBD.cs utiliza el servidor local DESKTOP-V08UIA0. Por tanto, la ejecución en otro equipo no está garantizada hasta completar una prueba real de despliegue.

## 8. Criterios de aceptación
La versión podrá proponerse como estable cuando:
- Los flujos esenciales funcionen según los requisitos acordados.
- No existan defectos críticos o altos sin resolver.
- Las pruebas esenciales de seguridad y permisos estén aprobadas.
- La base de datos se cree y utilice correctamente.
- La aplicación se ejecute en el entorno objetivo documentado.
- Los resultados tengan evidencias reproducibles.
- Las limitaciones estén comunicadas y aceptadas por el equipo.

## 9. Resultado de aceptación
**Resultado actual: no evaluado.** Este informe no declara la aplicación aprobada porque todavía no se han incorporado resultados de ejecución ni evidencias de aceptación.

| Responsable | Rol | Aprobación | Fecha |
|---|---|---|---|
| Rodrigo Castillo | Backend y base de datos | Pendiente | Pendiente |
| Andres Martinez | Frontend | Pendiente | Pendiente |

## 10. Evidencias por adjuntar
- [ ] Inicio de sesión exitoso y fallido.
- [ ] Permisos por rol.
- [ ] Registro y consulta de paciente.
- [ ] Registro y consulta de cita.
- [ ] Disponibilidad y duplicados.
- [ ] Cancelación o reprogramación.
- [ ] Pago y consistencia transaccional.
- [ ] Acceso permitido y denegado al historial.
- [ ] Compilación Release.
- [ ] Ejecución en otro equipo.
- [ ] Respaldo y restauración.
- [ ] Issues y commits de defectos corregidos.
