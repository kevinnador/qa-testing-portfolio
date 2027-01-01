# Casos de prueba: CoffeeCraft

**Entorno:** Windows 11 64-bit · Opera GX, canal Early Access (core 142.0.6098.68, Chromium 159.0.8154.108) · https://pagina-react-l1pc67npe-kevinnadors-projects.vercel.app
**Fecha de ejecución:** `[FECHA]`
**Ejecutado por:** Kevin Nador

## Resumen

| ID | Título | Tipo | Estado | Bug |
|---|---|---|---|---|
| CP-001 | Inicio de sesión como administrador | Positivo | Pendiente | - |
| CP-002 | Agregar dos veces un producto al carrito | Positivo | Pendiente | - |
| CP-003 | Acceso de un invitado al panel de administración | Negativo | Fallido | BUG-001 |
| CP-004 | Volver al inicio desde un producto inexistente | Negativo | Fallido | BUG-002 |
| CP-005 | Recargar el carrito con la sesión iniciada | Borde | Fallido | BUG-003 |

**Estados posibles:** Pendiente, Aprobado, Fallido, Bloqueado.

## Casos

### CP-001: Inicio de sesión como administrador

| Campo | Detalle |
|---|---|
| **Precondiciones** | No hay ninguna sesión iniciada. |
| **Pasos** | 1. Ir a `/login`.<br>2. Ingresar usuario y contraseña.<br>3. Hacer clic en "Entrar". |
| **Datos de prueba** | Usuario: `admin`. Contraseña: `1234`. |
| **Resultado esperado** | Se inicia la sesión, se muestra la página del carrito y aparece la opción "ADMIN" en el menú. |
| **Resultado obtenido** | `[COMPLETAR AL EJECUTAR]` |
| **Estado** | Pendiente |

### CP-002: Agregar dos veces un producto al carrito

| Campo | Detalle |
|---|---|
| **Precondiciones** | Sesión iniciada y carrito vacío. |
| **Pasos** | 1. Ir a `/inicio`.<br>2. Hacer clic en "Agregar" en un producto.<br>3. Esperar a que el botón vuelva a decir "Agregar" y hacer clic otra vez.<br>4. Abrir el carrito. |
| **Datos de prueba** | Producto: `[NOMBRE Y PRECIO]`. |
| **Resultado esperado** | El producto aparece una sola vez, con cantidad 2, y el total es el doble del precio unitario. |
| **Resultado obtenido** | `[COMPLETAR AL EJECUTAR]` |
| **Estado** | Pendiente |

### CP-003: Acceso de un invitado al panel de administración

| Campo | Detalle |
|---|---|
| **Precondiciones** | No hay ninguna sesión iniciada. |
| **Pasos** | 1. Ir a `/login`.<br>2. Ingresar como invitado.<br>3. Escribir `/admin` al final de la URL y presionar Enter. |
| **Datos de prueba** | Usuario: `invitado`. Contraseña: `abc`. |
| **Resultado esperado** | El sistema impide el acceso y redirige al carrito. |
| **Resultado obtenido** | Se muestra el panel "Gestión de Productos", con las opciones para agregar, editar y eliminar. |
| **Estado** | Fallido (BUG-001) |

### CP-004: Volver al inicio desde un producto inexistente

| Campo | Detalle |
|---|---|
| **Precondiciones** | La API de productos responde correctamente. |
| **Pasos** | 1. Ir a `/productos/99999`.<br>2. Verificar el mensaje "El producto no existe".<br>3. Hacer clic en "Volver al inicio". |
| **Datos de prueba** | ID de producto: `99999`. |
| **Resultado esperado** | Se muestra la página de inicio. |
| **Resultado obtenido** | Se navega a `/` y la página queda sin contenido principal. |
| **Estado** | Fallido (BUG-002) |

### CP-005: Recargar el carrito con la sesión iniciada

| Campo | Detalle |
|---|---|
| **Precondiciones** | Sesión iniciada. |
| **Pasos** | 1. Ir a `/carrito`.<br>2. Recargar la página (F5). |
| **Datos de prueba** | Usuario: `invitado`. Contraseña: `abc`. |
| **Resultado esperado** | Se mantiene la sesión y se sigue mostrando el carrito. |
| **Resultado obtenido** | La aplicación redirige a la pantalla de inicio de sesión. |
| **Estado** | Fallido (BUG-003) |

## Plantilla

### CP-XXX: [Título]

| Campo | Detalle |
|---|---|
| **Precondiciones** | |
| **Pasos** | 1.<br>2. |
| **Datos de prueba** | |
| **Resultado esperado** | |
| **Resultado obtenido** | |
| **Estado** | Pendiente |
