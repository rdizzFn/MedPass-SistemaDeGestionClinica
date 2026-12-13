# Informe de aportes individuales — MedPass

## 1. Propósito
Este documento identifica responsabilidades y reúne enlaces verificables del historial de GitHub. Los roles describen la distribución de trabajo; los commits son evidencias de actividad registrada y no sustituyen la explicación individual.

Repositorio: [rdizzFn/PR2-2026-MEDPASS](https://github.com/rdizzFn/PR2-2026-MEDPASS).

## 2. Integrantes y responsabilidades

### Rodrigo Castillo — Backend y base de datos
Según la documentación del equipo, sus responsabilidades principales son:
- Desarrollar lógica del sistema.
- Implementar operaciones de acceso a datos.
- Diseñar y administrar la base de datos SQL Server.
- Implementar la comunicación C# y SQL Server.
- Apoyar integración y pruebas.

**Commits visibles en el historial:**
- [Incorporar código fuente de MedPass](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/b09aec0d8106bb4fbc226766a7135ce84262e63e).
- [Agregar script de creación de base de datos](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/c2435c8060556b61ef4a2413d0722e8d597aceec).
- [Documentar la base de datos](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/ba0ab5a2034661cb6e721302b232e07ffd1096cd).
- [Actualizar requisitos del sistema](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/1603693bfdbcc35a96f1e9889f8387f226c41334).
- [Actualizar y completar README](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/0cc7fa1dd359263c55659cce25eaa4dbe1386a83).
- [Ampliar Engineering Review](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/81da7ee791f7a5e6ec01e08e5f4eeb2c1a74970f).
- [Agregar instrucciones de descarga y ejecución de RC1](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/7eb88d391ca3ff9cc7894237b9e2fedaf5bebdce).

Para la defensa individual, explicar la estructura de la base de datos, operaciones SQL, conexión mediante ConexionBD.cs, validaciones y transacciones que puedan demostrarse en el código.

### Andres Martinez — Frontend

#### Responsabilidades principales

- Diseño y organización de interfaces gráficas.
- Implementación de formularios Windows Forms.
- Organización de elementos visuales y navegación.
- Integración de interfaces con backend.
- Participación en pruebas funcionales.
- Preparación y publicación de materiales para la presentación comercial.

#### Commits individuales verificados

Cuenta de GitHub: [dragon-51](https://github.com/dragon-51).

- [Registro como integrante del equipo](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/fbe64df236c0f671bb54aa85c5bd32defe2a5426).
- [Creación del Engineering Review](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/85a7219044311089cfc929a2ff2cdf4fbf96f2fb).
- [Actualización del Engineering Review](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/ba82406c52ef41e1d37a7eac550b5886dc3cbd93).
- [Modificación de la revisión técnica](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/7a7edf9d03ec18e8689d0b58b44964cf942b5c22).
- [Publicación de la presentación comercial](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/c114afd37b31f5cac4cbb1ccac38c8b4f923723d).
- [Incorporación del video comercial](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/1fabd347570eec849d549f32d8dd0347338195c9).
- [Actualización de la documentación del video](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/607974f1965c1bb58ae1f6253e525698b543129b).
- [Corrección final del enlace del video](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/d54e12d8b880485b5469bc2c7292b2e22c503179).

Total: ocho commits individuales verificados.

#### Formularios e interfaces

El proyecto utiliza Windows Forms para proporcionar interfaces gráficas destinadas a la gestión de pacientes, citas, médicos, horarios y pagos.

- [Código de los formularios](https://github.com/rdizzFn/PR2-2026-MEDPASS/tree/main/src/Presentaciones).
- [Commit de incorporación de formularios](https://github.com/rdizzFn/PR2-2026-MEDPASS/commit/342d5902bd9bcfc9bd4b918bf2ff7025a687c86e).

El commit de incorporación de formularios fue publicado desde la cuenta de Rodrigo Castillo como parte de la integración del proyecto. La autoría individual de cada formulario requiere evidencia adicional.

#### Pull Requests

Durante la revisión del repositorio no se encontraron Pull Requests abiertos ni cerrados. La integración del proyecto se realizó mediante commits directos.

- [Registro de Pull Requests](https://github.com/rdizzFn/PR2-2026-MEDPASS/pulls).

#### Issues atendidos

Se participó en las pruebas funcionales de los módulos del sistema y se documentaron los resultados mediante comentarios en GitHub.

- [Issue #1 — Pruebas de los módulos del sistema](https://github.com/rdizzFn/PR2-2026-MEDPASS/issues/1#issuecomment-7679142780).
- [Issue #2 — Pruebas del módulo de pacientes](https://github.com/rdizzFn/PR2-2026-MEDPASS/issues/2#issuecomment-7679155907).

El Issue #2 fue asignado directamente a la cuenta dragon-51.

#### Pruebas funcionales realizadas

- Inicio de sesión y navegación entre formularios.
- Consulta y visualización de pacientes.
- Registro de citas médicas.
- Reprogramación y cancelación de citas.
- Registro de pagos.
- Consulta de citas desde el panel médico.
- Derivación de pacientes.
- Configuración de horarios médicos.
- Comprobación de persistencia de citas en SQL Server.

Durante las pruebas se realizaron correcciones locales de configuración de conexión y validación de datos en controles ComboBox. Estas modificaciones no fueron publicadas en el repositorio remoto.

#### Capturas y evidencias de interfaces

Las interfaces revisadas durante las pruebas incluyen:

- Inicio de sesión.
- Menú principal.
- Módulo de pacientes.
- Registro de citas.
- Citas programadas.
- Módulo de pagos.
- Panel del médico.
- Configuración de horarios.

Documentación relacionada:

- [Manual de usuario](https://github.com/rdizzFn/PR2-2026-MEDPASS/blob/main/docs/MANUAL_USUARIO.md).
- [Informe QA](https://github.com/rdizzFn/PR2-2026-MEDPASS/blob/main/docs/QA_ACCEPTANCE_REPORT.md).

Las capturas originales de las pruebas constituyen evidencias complementarias de funcionamiento y deben adjuntarse al repositorio para su consulta.

#### Explicación de navegación e integración con backend

La interfaz gráfica de MEDPASS está desarrollada mediante Windows Forms y C#.

El usuario interactúa con botones, cuadros de texto, listas desplegables y tablas. Los eventos de los controles ejecutan métodos encargados de validar la información y realizar las operaciones correspondientes.

La comunicación con SQL Server se realiza mediante ADO.NET, utilizando conexiones y comandos SQL para consultar, registrar y actualizar información.

Los resultados obtenidos se presentan nuevamente en los formularios, permitiendo al usuario visualizar los registros y realizar operaciones según su rol.

Archivo de referencia:

- [ConexionBD.cs](https://github.com/rdizzFn/PR2-2026-MEDPASS/blob/main/src/ConexionBD.cs).

#### Presentación comercial

Se participó en la preparación y publicación de los materiales para la exposición final del proyecto.

- [Presentación comercial y defensa técnica](https://github.com/rdizzFn/PR2-2026-MEDPASS/blob/main/docs/MEDPASS_Pitch_Defensa.pptx).
- [Video comercial](https://github.com/rdizzFn/PR2-2026-MEDPASS/blob/main/docs/VIDEO_COMERCIAL.md).

#### Conclusión individual

Mi participación en MEDPASS estuvo orientada al frontend, las pruebas funcionales, la revisión técnica, la documentación y la preparación de materiales para la presentación final. Los aportes publicados se encuentran respaldados mediante commits y comentarios verificables en GitHub.

## 3. Evidencias compartidas
Ambos integrantes deben poder explicar:
- Objetivo y alcance de MedPass.
- Arquitectura general.
- Integración Windows Forms y SQL Server.
- Flujos principales.
- Decisiones técnicas y limitaciones.
- Pruebas ejecutadas y defectos corregidos.

## 4. Cómo obtener enlaces adicionales
1. Abrir la pestaña Commits del repositorio.
2. Revisar los commits por autor.
3. Abrir cada commit relacionado con el trabajo realizado.
4. Copiar el enlace permanente.
5. Relacionarlo con funcionalidad, Issue o archivo.
6. Verificar que el cambio represente el aporte declarado.

Enlaces útiles:
- [Historial de commits](https://github.com/rdizzFn/PR2-2026-MEDPASS/commits/main/).
- [Issues](https://github.com/rdizzFn/PR2-2026-MEDPASS/issues).
- [Pull requests](https://github.com/rdizzFn/PR2-2026-MEDPASS/pulls).
- [Integrantes y roles](equipo/integrantes-y-roles.md).

## 5. Declaración individual
Cada integrante debe revisar este informe, completar sus aportes y estar preparado para explicar personalmente el código, decisiones y evidencias que se le atribuyen. Los enlaces incluidos son referencias del historial consultado; no implican por sí solos que cada integrante haya realizado todas las tareas descritas en su rol.
