# Webinar Attendees - Blazor WebAssembly (minimal)

Aplicación mínima para registrar asistentes a un webinario. No requiere backend; carga una lista inicial desde `wwwroot/attendees.json` y usa `localStorage` para persistencia durante la sesión.

Requisitos
- .NET 8 SDK (se puede intentar con .NET 7 pero el proyecto usa net8.0 target)

Ejecutar localmente

1. Abrir terminal en la carpeta del proyecto.
2. Ejecutar:

```powershell
dotnet run
```

La aplicación se abrirá en el navegador en la URL que indique la salida (por defecto https://localhost:5001).

Notas
- Los datos se mantienen en `localStorage` del navegador. Para resetear, abra DevTools -> Application -> Clear Storage -> Clear site data o ejecutar `localStorage.removeItem('attendees')` en la consola.
Aplicación para registro de asistentes a un evento.