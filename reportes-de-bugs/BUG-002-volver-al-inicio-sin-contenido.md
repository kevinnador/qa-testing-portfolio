# BUG-002: El botón "Volver al inicio" lleva a una página sin contenido

| Campo | Detalle |
|---|---|
| **ID** | BUG-002 |
| **Severidad** | Baja |
| **Prioridad** | Media |
| **Estado** | Abierto |
| **Caso de prueba** | CP-004 |
| **Entorno** | Windows 11 64-bit · Opera GX, canal Early Access (core 142.0.6098.68, Chromium 159.0.8154.108) · https://pagina-react-l1pc67npe-kevinnadors-projects.vercel.app |
| **Fecha** | 01/01/2027 |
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


## Corrección

El botón "Volver al inicio" ahora navega a `/inicio` en lugar de `/`.

## Retest

- **Fecha:** 01/01/2027. Se agregó `vercel.json` y se repitieron los pasos: .|
- **Resultado:** Aprobado. El botón muestra la página de inicio.



https://github.com/user-attachments/assets/8f6ec97b-6e30-4646-9a22-e4081e9d307d


