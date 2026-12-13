# Informe de QA y aceptación — MedPass

> **Estado general: evaluación en curso.** Este informe separa los hallazgos comprobados mediante revisión del repositorio de las pruebas que todavía requieren ejecutar la aplicación. No se declaran pruebas aprobadas sin evidencia de ejecución.

## 1. Objetivo

Documentar la revisión de calidad de MedPass, registrar los casos que deben ejecutarse, identificar bloqueos y establecer las condiciones necesarias para proponer una versión estable.

## 2. Alcance

- Inicio de sesión y control de acceso por roles.
- Registro y consulta de pacientes.
- Registro, consulta, modificación, reprogramación y cancelación de citas.
- Validación de disponibilidad médica.
- Registro y actualización de pagos.
- Consulta y gestión de historiales clínicos.
- Integridad de datos y transacciones SQL.
- Instalación y ejecución en otro equipo.
- Compilación, respaldo y restauración.

## 3. Estado de la revisión

Se revisaron los documentos y archivos disponibles en el repositorio. Esta revisión permite identificar configuración y riesgos documentados, pero no sustituye la ejecución de pruebas funcionales.

| Indicador | Estado |
|---|---:|
| Casos de prueba definidos | 19 |
| Aprobados con evidencia | 0 |
| Fallidos comprobados | 0 |
| Pendientes de ejecución | 18 |
| Bloqueados | 1 |

**Importante:** “Pendiente” no significa que la función haya fallado; significa que todavía no hay evidencia suficiente para declarar su resultado. “Bloqueado” indica que existe una condición que impide completar la prueba en el entorno previsto.

## 4. Entorno de pruebas

| Elemento | Información disponible |
|---|---|
| Versión candidata | `v1.0.0-rc.1` |
| Repositorio | `rdizzFn/PR2-2026-MEDPASS` |
| Sistema operativo | Windows; versión exacta por registrar |
| Framework objetivo | .NET Framework 4.7.2 |
| Motor de base de datos | SQL Server |
| Base de datos | `BD_ReservasMedicas` |
| Equipo de pruebas | Pendiente de registrar |
| Responsable y fecha de ejecución | Pendiente |

Utilizar exclusivamente datos ficticios. No incluir datos reales de pacientes en capturas, registros ni evidencias.

## 5. Casos de prueba

Convención: **P** = pendiente de ejecución; **A** = aprobado con evidencia; **F** = fallido con evidencia; **B** = bloqueado.

| ID | Caso | Resultado esperado | Resultado / observación actual | Estado |
|---|---|---|---|---|
| QA-01 | Abrir aplicación | Pantalla inicial sin excepción | Sin evidencia de ejecución registrada | P |
| QA-02 | Inicio de sesión válido | Abre el módulo autorizado | Sin evidencia de ejecución registrada | P |
| QA-03 | Contraseña incorrecta | Rechaza el acceso sin revelar información sensible | Sin evidencia de ejecución registrada | P |
| QA-04 | Acceso por roles | Cada rol accede solo a opciones autorizadas | Sin evidencia de ejecución registrada | P |
| QA-05 | Registrar paciente válido | Guarda y permite consultar | Sin evidencia de ejecución registrada | P |
| QA-06 | Formulario incompleto | Valida y no guarda datos inválidos | Sin evidencia de ejecución registrada | P |
| QA-07 | Cita con médico disponible | Registra y refleja la cita | Sin evidencia de ejecución registrada | P |
| QA-08 | Cita en horario no disponible | Impide una reserva incompatible | Sin evidencia de ejecución registrada | P |
| QA-09 | Cita duplicada | Evita duplicación según las reglas del sistema | Sin evidencia de ejecución registrada | P |
| QA-10 | Reprogramar cita | Actualiza fecha y hora consistentemente | Sin evidencia de ejecución registrada | P |
| QA-11 | Cancelar cita | Cambia el estado y conserva trazabilidad | Sin evidencia de ejecución registrada | P |
| QA-12 | Registrar pago | Guarda la relación y el estado correctos | Sin evidencia de ejecución registrada | P |
| QA-13 | Error en cita o pago | Evita escrituras parciales mediante transacción | Sin evidencia de ejecución registrada | P |
| QA-14 | Consultar historial autorizado | Muestra la información permitida | Sin evidencia de ejecución registrada | P |
| QA-15 | Consultar historial sin permiso | Deniega el acceso | Sin evidencia de ejecución registrada | P |
| QA-16 | Ejecutar en otro equipo | Abre y conecta con la configuración documentada | **Bloqueado:** la conexión identificada en `src/ConexionBD.cs` apunta al servidor local `DESKTOP-V08UIA0`; no se ha acreditado una configuración portable ni una prueba en otro equipo | B |
| QA-17 | Pérdida de conexión SQL | Informa el error sin exponer datos sensibles | Sin evidencia de ejecución registrada | P |
| QA-18 | Compilar versión Release | Compilación correcta | Sin evidencia de ejecución registrada para esta versión | P |
| QA-19 | Restaurar respaldo | Datos recuperados consistentes | Sin evidencia de ejecución registrada | P |

## 6. Hallazgos de revisión documental

| ID | Hallazgo | Impacto / acción recomendada |
|---|---|---|
| H-01 | La cadena de conexión documentada en `src/ConexionBD.cs` utiliza el nombre de un equipo concreto (`DESKTOP-V08UIA0`). | Configurar la conexión mediante un mecanismo externo o documentar cómo adaptarla al servidor de cada instalación. |
| H-02 | No se adjuntaron evidencias de ejecución para los 19 casos. | Incorporar capturas o registros de pruebas cuando se ejecuten. |
| H-03 | El informe no cuenta todavía con una aceptación final firmada. | Completar la evaluación y registrar la aprobación del equipo cuando corresponda. |

Estos hallazgos proceden de la revisión documental del repositorio. No deben interpretarse como resultados de pruebas ejecutadas.

## 7. Procedimiento para completar las pruebas

1. Preparar el entorno y utilizar datos ficticios.
2. Registrar la versión, el commit, el sistema operativo y el equipo utilizados.
3. Ejecutar cada caso y comparar el resultado con el esperado.
4. Guardar una captura o evidencia técnica sin datos sensibles.
5. Marcar **A**, **F** o **B**, según el resultado real.
6. Si se detecta un defecto, registrar o actualizar un Issue.
7. Después de corregirlo, repetir la prueba afectada y guardar la nueva evidencia.

Para reducir el esfuerzo inicial, se recomienda comenzar por un conjunto mínimo de pruebas esenciales: apertura de la aplicación, inicio de sesión válido e inválido, registro de paciente, registro de cita y compilación Release. El resto de los casos debe mantenerse pendiente hasta su ejecución.

## 8. Registro de defectos

| Issue | Descripción | Severidad | Estado | Commit de corrección |
|---|---|---|---|---|
| #1 | Realizar pruebas de los módulos del sistema | Por determinar tras las pruebas | Abierto | Pendiente |
| #2 | Probar el módulo de pacientes | Por determinar tras las pruebas | Abierto | Pendiente |

No marcar defectos como corregidos ni cerrar Issues sin comprobar la corrección.

## 9. Riesgos y limitaciones

Los siguientes aspectos requieren seguimiento y validación:

- Verificación completa de operaciones CRUD.
- Centralización de cadenas de conexión y eliminación de dependencias de nombres de equipos locales.
- Revisión del almacenamiento de contraseñas, incluyendo hash y salt.
- Refuerzo de autorización por roles.
- Prevención de citas duplicadas mediante validaciones, restricciones y transacciones.
- Respaldos y pruebas de restauración.
- Auditoría de operaciones.
- Protección de datos personales y clínicos.
- Pruebas con múltiples usuarios.
- Validación de instalación y ejecución en un equipo distinto al de desarrollo.

La ejecución en otro equipo no está garantizada mientras no se adapte y valide la conexión a SQL Server.

## 10. Criterios de aceptación

La versión podrá proponerse como estable cuando:

- Los flujos esenciales funcionen según los requisitos acordados.
- No existan defectos críticos o altos sin resolver.
- Las pruebas esenciales de seguridad y permisos estén aprobadas.
- La base de datos se cree y utilice correctamente.
- La aplicación se ejecute en el entorno objetivo documentado.
- Los resultados tengan evidencias reproducibles.
- Las limitaciones conocidas estén comunicadas y aceptadas por el equipo.

## 11. Resultado de aceptación

**Resultado actual: no evaluado.**

No se declara la versión aprobada ni rechazada: faltan ejecuciones y evidencias para emitir una conclusión de aceptación.

| Responsable | Rol | Aprobación | Fecha |
|---|---|---|---|
| Rodrigo Castillo | Backend y base de datos | Pendiente de evaluación | Pendiente |
| Andres Martinez | Frontend | Pendiente de evaluación | Pendiente |

## 12. Evidencias por adjuntar

- [ ] Inicio de sesión exitoso y fallido.
- [ ] Permisos por rol.
- [ ] Registro y consulta de paciente.
- [ ] Registro y consulta de cita.
- [ ] Disponibilidad y prevención de duplicados.
- [ ] Cancelación o reprogramación.
- [ ] Pago y consistencia transaccional.
- [ ] Acceso permitido y denegado al historial.
- [ ] Compilación Release.
- [ ] Ejecución en otro equipo.
- [ ] Respaldo y restauración.
- [ ] Issues y commits de defectos corregidos.

---

**Nota de transparencia:** este documento registra el estado disponible del repositorio al momento de su actualización. Los casos pendientes y bloqueados no se presentan como pruebas realizadas.