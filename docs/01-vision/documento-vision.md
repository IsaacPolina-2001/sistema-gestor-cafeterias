# Documento Visión

**Proyecto:** Sistema Gestor de Cafeterías  
**Versión:** 1.0 (Fase de Inicio)  
**Autor:** Ana López (Analista)

---

## 1. Planteamiento del Problema

- **El problema de:** La gestión manual de pedidos en barra, control empírico de insumos y cálculo manual de cortes de caja diarios en cafeterías locales.
- **Afecta a:** Administradores, cajeros, baristas y clientes finales.
- **El impacto de esto es:** Tiempos de espera prolongados en horas pico, errores en la preparación de bebidas personalizadas, desabasto inesperado de insumos críticos (café en grano, leche, jarabes) y descuadres financieros al cierre del día.
- **Una solución exitosa sería:** Un sistema web centralizado que agilice la toma de pedidos en Punto de Venta (POS), envíe comandas en tiempo real a barra, descuente automáticamente los insumos del inventario por receta y genere reportes de ventas al instante.

---

## 2. Perfil de los Interesados (Stakeholders) y Usuarios

| Perfil                    | Tipo                 | Descripción y Necesidades Principales                                                                                        |
| :------------------------ | :------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **Administrador / Dueño** | Interesado / Usuario | Requiere visibilidad en tiempo real de las ventas, control de costos, gestión del menú y alertas de inventario bajo.         |
| **Cajero**                | Usuario Final        | Necesita una interfaz rápida e intuitiva para registrar pedidos, aplicar personalizaciones (tipo de leche, tamaño) y cobrar. |
| **Barista**               | Usuario Final        | Requiere visualizar una cola clara de comandas pendientes en orden de llegada con sus especificaciones exactas.              |
| **Cliente**               | Interesado Indirecto | Espera recibir su pedido de forma rápida, sin errores en su orden y con un comprobante claro.                                |

---

## 3. Alcance del Producto (Características Principales)

Para el horizonte de desarrollo de **4 semanas**, el sistema incluirá las siguientes capacidades esenciales (MVP):

1. **Gestión de Catálogo y Recetas:** Alta, edición y baja de productos (bebidas y alimentos) vinculando los insumos que consume cada uno.
2. **Punto de Venta (POS):** Toma rápida de pedidos, cálculo automático de totales, registro de método de pago (efectivo/tarjeta) y generación de ticket.
3. **Monitor de Comandas (Barra):** Pantalla de visualización en tiempo real para que el barista marque pedidos como "En preparación" o "Listo".
4. **Control de Inventario de Insumos:** Descuento automático de stock al confirmar una venta y alertas visuales cuando un insumo llegue a su nivel mínimo.
5. **Reportes y Corte de Caja:** Resumen diario de ventas totales, productos más vendidos y arqueo de caja por turno.

### Exclusiones del Alcance (Fuera de estas 4 semanas)

- App móvil nativa para pedidos a domicilio de clientes externos.
- Integración directa con terminales bancarias físicas (el cobro con tarjeta se registrará manualmente como método de pago).
- Facturación electrónica automatizada (CFDI).
