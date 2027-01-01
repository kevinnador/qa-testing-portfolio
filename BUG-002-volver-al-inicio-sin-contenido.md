# BUG-002: El botón "Volver al inicio" lleva a una página sin contenido

| Campo | Detalle |
|---|---|
| **ID** | BUG-002 |
| **Severidad** | Baja |
| **Prioridad** | Media |
| **Estado** | Abierto |
| **Caso de prueba** | CP-004 |
| **Entorno** | Windows 11 64-bit · Opera GX, canal Early Access (core 142.0.6098.68, Chromium 159.0.8154.108) · https://pagina-react-l1pc67npe-kevinnadors-projects.vercel.app |
| **Fecha** | `[FECHA DE DETECCIÓN]` |
| **Reportado por** | Kevin Nador |

## Precondiciones

La API de productos responde correctamente.

## Pasos para reproducir

1. Ir a `/productos/99999`.
2. Verificar el mensaje "El producto no existe".
3. Hacer clic en "Volver al inicio".

## Resultado esperado

Se muestra la página de inicio (`/inicio`).

## Resultado obtenido

Se navega a `/` y la página queda sin contenido principal.

## Impacto

La navegación se interrumpe. El usuario puede continuar usando el menú.

## Evidencia

`[PEGAR CAPTURA AQUÍ: ../evidencias/coffeecraft/BUG-002.png]`

`[PEGAR ENLACE AL VIDEO: ../evidencias/coffeecraft/BUG-002.mp4]`
