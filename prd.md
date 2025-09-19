Product Requirements Document (PRD)
1. Objetivo
Crear una aplicación web sencilla en .NET Blazor para registrar asistentes a un webinario en vivo de 1 hora, simulando la consulta y almacenamiento de datos en un archivo JSON, sin backend.

2. Funcionalidades principales
Formulario de registro: Captura nombre y correo electrónico del asistente.
Listado de asistentes: Muestra los asistentes registrados, cargados y guardados en un archivo JSON simulado.
Exportación de datos: Permite descargar la lista en formato CSV.
Confirmación visual: Mensaje de confirmación tras el registro exitoso.
3. Requisitos técnicos
Frontend: .NET Blazor WebAssembly.
Persistencia: Simulación de almacenamiento y consulta de datos usando un archivo JSON local.
Despliegue: Ejecutable en navegador, sin necesidad de servidor backend.
4. Usuarios
Organizador: Acceso al listado y exportación.
Asistente: Acceso solo al formulario de registro.
5. Métricas de éxito
Número total de asistentes registrados.
Descarga exitosa del listado.
6. Restricciones
No se requiere autenticación.
Cumplimiento básico con protección de datos (no compartir información).
Interfaz simple y fácil de usar.
Los datos no se guardan en un servidor, solo en memoria o simulados en el navegador.