# Manual técnico y de despliegue — MedPass

> Estado: guía basada en la estructura y documentación del repositorio. Los pasos deben validarse en un equipo limpio antes de declarar la instalación reproducible.

## 1. Descripción
MedPass es una aplicación de escritorio desarrollada en C# con Windows Forms y .NET Framework 4.7.2. Utiliza SQL Server y ADO.NET para comunicarse con la base de datos.

## 2. Tecnologías y dependencias identificadas

| Tecnología | Uso |
|---|---|
| C# | Lenguaje principal |
| Windows Forms | Interfaz de escritorio |
| .NET Framework 4.7.2 | Plataforma |
| SQL Server | Persistencia |
| ADO.NET / System.Data.SqlClient | Acceso a datos |
| Entity Framework 6.4.4 | Dependencia declarada |
| GMap.NET.WindowsForms 1.7.5 | Mapas |
| Guna.UI2.WinForms 2.0.4.8 | Controles visuales |
| Newtonsoft.Json 13.0.1 | Procesamiento JSON |
| System.Data.SQLite 1.0.115.5 | Proveedor SQLite declarado |

Contrastar las versiones con el archivo de proyecto y paquetes incluidos. No todas las bibliotecas declaradas necesariamente participan en cada flujo.

## 3. Estructura principal
- src/: código fuente.
- src/Presentaciones/: formularios Windows Forms.
- src/ConexionBD.cs: clase de acceso a SQL Server.
- src/DiseñoReservasMedicas.csproj: configuración del proyecto.
- database/BD_ReservasMedicas.sql: script de creación de la base de datos.
- docs/: documentación.
- packages/: dependencias NuGet, si están incluidas en la revisión descargada.

## 4. Arquitectura
La aplicación se organiza en presentación, acceso a datos y persistencia.

    Usuario
      |
    Windows Forms
      |
    Formularios y lógica C#
      |
    ConexionBD.cs / ADO.NET
      |
    SQL Server
      |
    BD_ReservasMedicas

## 5. Acceso a datos
La clase ConexionBD contiene la cadena de conexión y métodos que utilizan SqlConnection y SqlCommand. En el código también se identifican SqlDataAdapter, SqlDataReader y DataTable.

Al modificar operaciones SQL:
- Utilizar parámetros para valores recibidos del usuario.
- Liberar conexiones y comandos mediante using.
- Manejar excepciones sin exponer detalles sensibles.
- Utilizar transacciones cuando varias escrituras deban confirmarse como una operación.
- Verificar permisos y reglas de negocio.

## 6. Base de datos
- Nombre: BD_ReservasMedicas.
- Motor: Microsoft SQL Server.
- Script: database/BD_ReservasMedicas.sql.

Las tablas documentadas incluyen TB_USUARIO, TB_RECEPCIONISTA, TB_MEDICO, TB_ESPECIALIDAD, TB_PACIENTE, TB_CITA, TB_CONSULTA, TB_DERIVACION, TB_HISTORIALCLINICO, TB_HORARIO_MEDICO, TB_PAGO y TB_TRATAMIENTO.

Consultar [Modelo de datos](proyecto/modelo-de-datos.md) para las relaciones y [Engineering Review](ENGINEERING_REVIEW.md) para la evaluación técnica.

## 7. Requisitos de desarrollo
- Windows.
- Visual Studio con soporte para Windows Forms de .NET Framework.
- Developer Pack / Targeting Pack de .NET Framework 4.7.2.
- SQL Server compatible con el script.
- Acceso al repositorio y sus dependencias.

## 8. Preparar la base de datos
1. Disponer de una instancia autorizada de SQL Server.
2. Conectarse mediante SQL Server Management Studio u otra herramienta compatible.
3. Abrir y revisar database/BD_ReservasMedicas.sql.
4. Ejecutar el script siguiendo su orden e instrucciones.
5. Confirmar que se creó BD_ReservasMedicas y que existen las tablas esperadas.
6. Configurar un usuario con permisos mínimos necesarios.

Ejecutar el script únicamente en una instancia de desarrollo o entorno autorizado. Revisar su contenido antes de ejecutarlo.

## 9. Configuración de conexión
src/ConexionBD.cs contiene actualmente una cadena local con el servidor DESKTOP-V08UIA0 y autenticación integrada de Windows. Esa configuración no es portable a otros equipos.

Antes del despliegue:
- Sustituir la dependencia del nombre de equipo por configuración externa adecuada.
- No guardar contraseñas ni credenciales privadas en el repositorio.
- Preferir autenticación administrada y permisos mínimos.
- Restringir el acceso SQL mediante red y firewall.
- Configurar cifrado de conexión cuando corresponda.
- No exponer SQL Server directamente a Internet.

La cadena definitiva depende del servidor y del método de autenticación habilitado. No incluir credenciales reales en este documento.

## 10. Restauración, compilación y ejecución
1. Clonar o descargar el repositorio.
2. Abrir la solución en Visual Studio.
3. Restaurar los paquetes NuGet declarados.
4. Comprobar que el proyecto apunta a .NET Framework 4.7.2.
5. Configurar la conexión a una base de datos de desarrollo.
6. Compilar en Debug.
7. Resolver errores y advertencias relevantes.
8. Ejecutar pruebas funcionales con datos ficticios.
9. Compilar en Release.
10. Probar los archivos de salida en un equipo distinto al de desarrollo.

La compilación correcta no demuestra por sí sola que la aplicación funcione en otro equipo: también deben verificarse runtime, bibliotecas, conectividad y configuración SQL Server.

## 11. Despliegue
La arquitectura contempla la aplicación Windows Forms en equipos clientes y una base de datos centralizada.

- Preparar servidor y base de datos.
- Configurar conectividad TCP/IP y reglas de firewall limitadas a clientes autorizados.
- Crear cuentas y permisos mínimos.
- Distribuir la versión Release y sus dependencias.
- Configurar la conexión sin incluir secretos en Git.
- Probar inicio de sesión y operaciones principales.
- Definir respaldos y procedimiento de restauración.
- Registrar la versión instalada.

Una carpeta de compilación o publicación no sustituye una prueba de instalación en equipo limpio.

## 12. Seguridad y mantenimiento
- Almacenar contraseñas mediante hash seguro con salt; nunca en texto plano.
- Aplicar autorización por rol en operaciones sensibles.
- Proteger historiales clínicos y datos personales.
- Registrar eventos relevantes sin guardar credenciales ni información clínica innecesaria.
- Realizar respaldos periódicos y probar su restauración.
- Mantener SQL Server y dependencias actualizados.
- Separar configuración de desarrollo y producción.
- Usar datos ficticios para pruebas y demostraciones.

## 13. Limitaciones conocidas
La Engineering Review registra pendientes sobre centralización de cadenas de conexión, almacenamiento seguro de contraseñas, permisos por rol, prevención de citas duplicadas, respaldos, auditoría y pruebas con múltiples usuarios. No deben considerarse resueltos sin evidencia técnica y funcional.

## 14. Documentos relacionados
- [Arquitectura](proyecto/arquitectura.md).
- [Modelo de datos](proyecto/modelo-de-datos.md).
- [Engineering Review](ENGINEERING_REVIEW.md).
- [Script SQL](../database/BD_ReservasMedicas.sql).
- [Manual de usuario](MANUAL_USUARIO.md).
- [Informe QA](QA_ACCEPTANCE_REPORT.md).
