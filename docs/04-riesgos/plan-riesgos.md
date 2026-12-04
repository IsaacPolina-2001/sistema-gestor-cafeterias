# Análisis y Plan de Riesgos

**Proyecto:** Sistema Gestor de Cafeterías  
**Autor:** Sofía Torres (Inspector de Pruebas)  
**Fase:** Inicio (Inception)

---

## 1. Matriz de Identificación y Evaluación de Riesgos

| ID       | Categoría         | Descripción del Riesgo                                                                                                        | Probabilidad | Impacto | Nivel       |
| :------- | :---------------- | :---------------------------------------------------------------------------------------------------------------------------- | :----------- | :------ | :---------- |
| **R-01** | Alcance / Negocio | Solicitud de nuevas funcionalidades a mitad del desarrollo (ej. facturación o delivery) que retrasen la entrega de 4 semanas. | Media        | Alto    | **Crítico** |
| **R-02** | Técnico           | Desincronización en el descuento de inventario cuando dos cajeros venden el último insumo al mismo segundo.                   | Media        | Alto    | **Crítico** |
| **R-03** | Operativo         | Resistencia al cambio o errores de captura del personal de caja y barra durante horas pico por falta de familiaridad.         | Alta         | Medio   | **Alto**    |
| **R-04** | Técnico / Red     | Caída temporal de la conexión a internet en la cafetería que impida registrar pedidos en la nube.                             | Baja         | Alto    | **Medio**   |
| **R-05** | Legal / Seguridad | Acceso no autorizado de cajeros o baristas a reportes financieros confidenciales o modificación de precios.                   | Baja         | Alto    | **Medio**   |

---

## 2. Estrategias de Mitigación y Contingencia

- **Para R-01 (Corrupción de alcance):** Congelar el Listado Maestro de Requerimientos al cierre de la Fase de Inicio. Cualquier cambio nuevo se documentará para una versión 2.0 posterior a la Semana 4.
- **Para R-02 (Concurrencia en inventario):** Implementar transacciones atómicas en la base de datos (ACID) al confirmar cada venta para garantizar integridad de stock.
- **Para R-03 (Curva de aprendizaje):** Diseñar una interfaz POS minimalista con botones grandes y realizar una sesión de prueba piloto de 30 minutos con el personal en la Iteración 4.
- **Para R-04 (Pérdida de conectividad):** Optimizar el peso de las peticiones HTTP para que el sistema opere fluidamente incluso con datos móviles compartidos como respaldo.
- **Para R-05 (Control de accesos):** Implementar middleware de autenticación con validación estricta de roles (RBAC) en cada ruta del backend.
