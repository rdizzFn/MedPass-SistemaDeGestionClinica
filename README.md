# MEDPASS - Sistema de Gestión de Reservas Médicas

## Problema

En muchos centros médicos, la gestión de reservas se realiza mediante llamadas, mensajes o registros manuales. Esto puede generar errores, duplicación de citas y problemas con los horarios disponibles de los médicos.

## Propósito

MedPass busca centralizar la gestión de pacientes, médicos, horarios, citas, historiales médicos y pagos en un solo sistema.

## Usuarios

El sistema está dirigido principalmente a:

- Administradores
- Recepcionistas
- Médicos

También está orientado a clínicas y consultorios médicos.

## Objetivo

Desarrollar un sistema que permita organizar pacientes y médicos, consultar horarios disponibles, registrar citas y facilitar la modificación o cancelación de reservas.

## Descripción general

MedPass está desarrollado utilizando C# y .NET Framework, con SQL Server para la gestión de la base de datos.

El sistema contempla diferentes roles:

- **Administrador:** gestión de usuarios y médicos.
- **Recepcionista:** gestión de pacientes, citas y pagos.
- **Médico:** consulta de citas, pacientes, horarios e historiales médicos.

## Integrantes

| **Integrante** | **Rol** |
|---|---|
| Rodrigo Castillo | Backend y Base de Datos |
| Andres Martinez | Frontend |

## Tecnologías

- C#
- Windows Forms
- .NET Framework 4.7.2
- SQL Server
- ADO.NET
- Visual Studio
- SQL Server Management Studio
- GitHub

## Funcionalidades del sistema

MedPass contempla los siguientes módulos:

- Inicio de sesión y control de acceso según el tipo de usuario.
- Gestión de pacientes.
- Gestión de médicos y especialidades.
- Registro y administración de citas médicas.
- Consulta de horarios de los médicos.
- Gestión de consultas e historiales clínicos.
- Derivación de pacientes.
- Administración de pagos.
- Gestión de perfiles de usuario.

> La disponibilidad y el alcance efectivo de cada operación deben comprobarse en la versión instalada. Consulta el informe QA para conocer el estado de validación.

## Estructura del repositorio

```text
PR2-2026-MEDPASS/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── database/
│   ├── BD_ReservasMedicas.sql
│   └── README.md
├── docs/
│   ├── equipo/
│   ├── planificacion/
│   ├── presentaciones/
│   ├── proyecto/
│   ├── APORTES_INDIVIDUALES.md
│   ├── ENGINEERING_REVIEW.md
│   ├── MANUAL_TECNICO_DESPLIEGUE.md
│   ├── MANUAL_USUARIO.md
│   ├── MEDPASS_Pitch_Defensa.pptx
│   ├── QA_ACCEPTANCE_REPORT.md
│   └── VIDEO_COMERCIAL.md
├── src/
│   ├── Presentaciones/
│   ├── Properties/
│   ├── Resources/
│   ├── ConexionBD.cs
│   ├── DiseñoReservasMedicas.csproj
│   └── Program.cs
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE
└── SECURITY.md
```

## Documentación

La documentación del proyecto se encuentra organizada en la carpeta `docs`.

### Documentación técnica y del proyecto

- [Visión y alcance](docs/proyecto/vision-y-alcance.md)
- [Requisitos funcionales y no funcionales](docs/proyecto/requisitos.md)
- [Arquitectura del sistema](docs/proyecto/arquitectura.md)
- [Modelo de datos](docs/proyecto/modelo-de-datos.md)
- [Informe del proyecto](docs/proyecto/Informe-Proyecto%20Final%20(1).pdf)
- [Flujograma](docs/proyecto/flujograma.pdf)
- [Engineering Review](docs/ENGINEERING_REVIEW.md) - revisión de diseño, código, persistencia y aspectos técnicos pendientes.

### Manuales e informes

- [Manual de usuario](docs/MANUAL_USUARIO.md) - guía de uso de los módulos y roles.
- [Manual técnico y de despliegue](docs/MANUAL_TECNICO_DESPLIEGUE.md) - estructura, configuración, base de datos y ejecución.
- [Informe de QA y aceptación](docs/QA_ACCEPTANCE_REPORT.md) - casos de prueba, resultados y evidencias.
- [Aportes individuales](docs/APORTES_INDIVIDUALES.md) - responsabilidades y evidencias de contribución.

### Presentación y video comercial

- [Presentación MedPass — Product Pitch & Technical Defense](docs/MEDPASS_Pitch_Defensa.pptx).
- [Documentación del video comercial](docs/VIDEO_COMERCIAL.md).
- [Ver video comercial en Google Drive](https://drive.google.com/file/d/1ANCw0W4O4WqaPJGNGkRdzJ05w0_LV89ONS/view?usp=sharing).

### Planificación y equipo

- [Planificación del proyecto](docs/planificacion/planificacion.md)
- [Cronograma Gantt](docs/planificacion/gantt.pdf)
- [Seguimiento del proyecto](docs/planificacion/seguimiento.md)
- [Integrantes y roles](docs/equipo/integrantes-y-roles.md)
- [Acuerdos de trabajo](docs/equipo/acuerdos-de-trabajo.md)

**Estado de validación:** el informe QA contiene casos pendientes de ejecución y registro de evidencias. Los comentarios de pruebas en GitHub no sustituyen la actualización de los resultados del informe. La documentación no representa una aprobación de pruebas todavía.

## Requisitos del entorno

Para ejecutar el sistema se requiere:

- Windows.
- Visual Studio con soporte para Windows Forms.
- .NET Framework 4.7.2.
- Microsoft SQL Server.
- SQL Server Management Studio (SSMS), para preparar y administrar la base de datos.

## Base de datos

El sistema utiliza SQL Server y una base de datos denominada `BD_ReservasMedicas`.

La aplicación utiliza ADO.NET para establecer la conexión y realizar operaciones con la base de datos.

La cadena de conexión se encuentra en `src/ConexionBD.cs` y debe corresponder a la instancia de SQL Server del equipo donde se ejecute el proyecto. La configuración local incluida en el código no es portable automáticamente a otros equipos.

Para más información sobre la preparación de la base de datos, consultar [database/README.md](database/README.md) y el [script SQL](database/BD_ReservasMedicas.sql).

## Instalación y ejecución desde el código fuente

### Preparación de la base de datos

1. Abrir SQL Server Management Studio.
2. Conectarse a una instancia de SQL Server.
3. Revisar y ejecutar el script `database/BD_ReservasMedicas.sql` en un entorno autorizado.
4. Verificar que se haya creado la base de datos `BD_ReservasMedicas`.

### Preparación del proyecto

1. Clonar o descargar este repositorio.
2. Abrir `src/DiseñoReservasMedicas.slnx` con una versión compatible de Visual Studio.
3. Restaurar los paquetes NuGet del proyecto.
4. Configurar la conexión a la instancia SQL Server correspondiente.
5. Compilar la solución.

### Ejecución

1. Verificar que SQL Server esté iniciado y que la base de datos esté disponible.
2. Ejecutar el proyecto desde Visual Studio mediante la opción **Iniciar**.

**Nota:** Si se utiliza una instancia diferente de SQL Server, será necesario adaptar la configuración de conexión. No publicar credenciales ni contraseñas en el repositorio.

## Distribución de la Release Candidate

La versión candidata **MedPass v1.0.0-rc.1** está disponible en GitHub Releases.

- [Descargar MedPass-RC1.zip](https://github.com/rdizzFn/PR2-2026-MEDPASS/releases/download/v1.0.0-rc.1/MedPass-RC1.zip)
- [Consultar la publicación v1.0.0-rc.1](https://github.com/rdizzFn/PR2-2026-MEDPASS/releases/tag/v1.0.0-rc.1)

### Ejecutar la versión distribuida

1. Descargar `MedPass-RC1.zip`.
2. Extraer el contenido completo del ZIP en una carpeta del equipo. No mover ni eliminar los archivos DLL o de configuración incluidos.
3. Abrir la carpeta extraída.
4. Ejecutar `DiseñoReservasMedicas.exe`.

### Requisitos y consideraciones

- Equipo con Windows.
- .NET Framework 4.7.2.
- La aplicación utiliza SQL Server y la base de datos `BD_ReservasMedicas`; la conexión debe estar configurada para el entorno donde se ejecutará.
- Se debe conservar junto al ejecutable el resto de los archivos incluidos en el paquete.

Esta versión es una **Release Candidate** destinada a pruebas. Su funcionamiento en otros equipos y entornos todavía requiere validación; la distribución del ejecutable no elimina la dependencia de SQL Server.

## Estado actual y próximos pasos

El repositorio contiene el código fuente, el script de base de datos, la documentación del proyecto, los manuales, el informe QA, la presentación y el material del video comercial. La versión publicada corresponde a `v1.0.0-rc.1`.

Pendientes de seguimiento:

- Ejecutar los casos de prueba del informe QA y adjuntar evidencias.
- Actualizar los resultados del QA con estados reales, sin marcar pruebas no ejecutadas como aprobadas.
- Revisar y cerrar los Issues cuando sus criterios se hayan cumplido.
- Incorporar capturas reales y actualizadas al manual de usuario.
- Validar la instalación, configuración de SQL Server y ejecución en un equipo distinto al de desarrollo.
