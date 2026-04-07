# Urban Routes - QA Testing Project (Sprint 3)

## 📋 Descripción
Este proyecto culmina el proceso de aseguramiento de calidad para **Urban Routes** con el **Sprint 3**. En esta fase se realizaron pruebas integrales de extremo a extremo (E2E), enfocándose en los flujos más críticos para el negocio: la gestión de métodos de pago, la validación de licencias de conducir y la funcionalidad del botón de reserva bajo distintos escenarios de usuario.

## 🛠️ Herramientas y Metodología
* **Entornos de Prueba:** Google Chrome (800x600) y Firefox (1920x1080) para validar adaptabilidad.
* **Tipos de Prueba:** UI/UX Testing, Pruebas Funcionales, Validación de Formularios y Flujos de Regresión.
* **Documentación:** Listas de comprobación (Checklists) y suites de Casos de Prueba (Test Cases).
* **Técnicas:** Verificación de estados de botones (habilitado/deshabilitado) y validación de campos obligatorios.

## 🗂️ Contenido del Repositorio
* **Listas de Comprobación de Diseño:** Validación visual de tarifas (Lujo, Automóvil compartido), visualización de vehículos y elementos de la interfaz.
* **Validación de Pagos:** Pruebas específicas para el formulario "Agregar tarjeta", incluyendo longitud de dígitos y códigos de seguridad (CVV).
* **Flujos de Reserva:** Casos de prueba para el botón "Reservar" y la ventana de confirmación "Automóvil reservado".
* **Lógica de Alquiler:** Verificación del comportamiento del sistema al cancelar viajes o resetear formularios.

## 🧪 Cobertura de Pruebas
1.  **Módulo de Pagos:** Validación estricta de 12 dígitos para tarjetas y 2 dígitos para CVV, asegurando que solo datos válidos sean procesados.
2.  **Interfaz de Usuario:** Comprobación de anclaje de botones, ortografía en descripciones de vehículos y visibilidad de imágenes.
3.  **Flujo Crítico (Reserva):** Verificación de que el sistema bloquee la reserva si faltan documentos (Licencia) o métodos de pago.
4.  **Cross-Browser:** Ejecución de pruebas en diferentes resoluciones y navegadores para identificar discrepancias de visualización.

## 🚀 Conclusiones del Ciclo
El análisis detallado permitió identificar puntos de mejora esenciales en la experiencia de usuario y la integridad de los datos, fundamentales para garantizar que la aplicación sea robusta y confiable en un entorno real.

---
*Proyecto de certificación en QA Engineering - Enfoque en pruebas de regresión y validación final.*
