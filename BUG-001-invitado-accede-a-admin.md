# BUG-001: Un usuario invitado puede acceder al panel de administración

| Campo | Detalle |
|---|---|
| **ID** | BUG-001 |
| **Severidad** | Crítica |
| **Prioridad** | Alta |
| **Estado** | Abierto |
| **Caso de prueba** | CP-003 |
| **Entorno** | Windows 11 64-bit · Opera GX, canal Early Access (core 142.0.6098.68, Chromium 159.0.8154.108) · https://pagina-react-l1pc67npe-kevinnadors-projects.vercel.app |
| **Fecha** | `[FECHA DE DETECCIÓN]` |
| **Reportado por** | Kevin Nador |

## Precondiciones

No hay ninguna sesión iniciada.

## Pasos para reproducir

1. Ir a `/login`.
2. Ingresar con usuario `invitado` y contraseña `abc`.
3. Escribir `/admin` al final de la URL y presionar Enter.

## Resultado esperado

El sistema impide el acceso y redirige al carrito.

## Resultado obtenido

Se muestra el panel "Gestión de Productos", con las opciones para agregar, editar y eliminar.

## Impacto

Un usuario sin permisos accede a funciones reservadas para el administrador, que permiten modificar el catálogo.

## Evidencia

`[PEGAR CAPTURA AQUÍ: ../evidencias/coffeecraft/BUG-001.png]`

`[PEGAR ENLACE AL VIDEO: ../evidencias/coffeecraft/BUG-001.mp4]`
