# Título del Proyecto

Aplicación web (entrega de curso): Sistema sencillo de gestión de transacciones y envíos de dinero (HTML/CSS/JS).

## Descripción

Esta entrega corresponde a un trabajo académico para un curso. El proyecto es una pequeña aplicación web estática que simula operaciones básicas de banca/transferencias: inicio de sesión, depósito, envío de dinero y visualización de transacciones.

## Objetivo

- Presentar una interfaz básica para gestionar transacciones.
- Demostrar uso de HTML, CSS y JavaScript para interactividad en el cliente.

## Estructura del proyecto

- **Archivos HTML**: `index.html`, `login.html`, `deposit.html`, `sendmoney.html`, `transactions.html`, `prueba.html`.
- **Assets**: `assets/css/style.css` (estilos), `assets/js/deposit.js`, `assets/js/sendmoney.js`, `assets/js/transactions.js` (scripts), `assets/img/` (imágenes).

## Descripción de las páginas

- `login.html`: Formulario de acceso (simulado).
- `index.html`: Página principal / dashboard.
- `deposit.html`: Interfaz para simular depósitos.
- `sendmoney.html`: Formulario para enviar dinero entre cuentas.
- `transactions.html`: Listado de transacciones realizadas.
- `prueba.html`: Página auxiliar para pruebas y demostraciones.

## Requisitos

- Navegador moderno (Chrome, Edge, Firefox).
- No requiere backend — puede abrirse directamente en el navegador o servir con un servidor HTTP estático.

## Cómo ejecutar

1. Abrir `index.html` directamente en el navegador (modo local) o usar un servidor estático.

Ejemplo usando Python 3 (desde la raíz del proyecto):

```bash
python -m http.server 8000
# luego abrir http://localhost:8000 en el navegador
```

O usando `npx` con `http-server`:

```bash
npx http-server -p 8000
```

## Notas de uso

- Las funcionalidades (login, depósitos, envíos) están simuladas en el cliente con JavaScript y no persisten en un servidor.
- Revisar `assets/js/` para ver la lógica asociada a cada página.

## Criterios de evaluación (sugeridos para el docente)

- Correcta separación de archivos (HTML/CSS/JS).
- Interactividad mínima implementada en JavaScript.
- Claridad de la interfaz y facilidad de navegación.

## Datos del autor (rellenar)

- Nombre: ________________________

## Repositorio / Enlace a GitHub

- URL: [Repositorio del proyecto](https://github.com/NelsonRamirezC/054-3-g2-abp-m2)

## Observaciones finales

Este proyecto es una entrega académica destinada a demostrar conocimientos básicos de desarrollo web del lado del cliente. Para ampliaciones futuras se sugiere integrar un backend para persistencia, autenticación real y manejo seguro de transacciones.
