# BUG-003: Al recargar el carrito con sesión iniciada se redirige al login

| Campo | Detalle |
|---|---|
| **ID** | BUG-003 |
| **Severidad** | Media |
| **Prioridad** | Alta |
| **Estado** | Abierto |
| **Caso de prueba** | CP-005 |
| **Entorno** | Windows 11 64-bit · Opera GX, canal Early Access (core 142.0.6098.68, Chromium 159.0.8154.108) · https://pagina-react-l1pc67npe-kevinnadors-projects.vercel.app |
| **Fecha** | `[FECHA DE DETECCIÓN]` |
| **Reportado por** | Kevin Nador |

## Precondiciones

Sesión iniciada como invitado.

## Pasos para reproducir

1. Ir a `/carrito`.
2. Recargar la página (F5).

## Resultado esperado

Se mantiene la sesión y se sigue mostrando el carrito.

## Resultado obtenido

La aplicación redirige a la pantalla de inicio de sesión.

## Impacto

El usuario pierde la pantalla en la que estaba y puede creer que se cerró su sesión.

## Evidencia

`[PEGAR CAPTURA AQUÍ: ../evidencias/coffeecraft/BUG-003.png]`

`[PEGAR ENLACE AL VIDEO: ../evidencias/coffeecraft/BUG-003.mp4]`
