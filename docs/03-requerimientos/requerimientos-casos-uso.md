# Listado Maestro de Requerimientos y Casos de Uso Iniciales

**Proyecto:** Sistema Gestor de Cafeterías  
**Autor:** Ana López (Analista)

---

## 1. Requerimientos Funcionales (RF)

| ID        | Nombre                          | Descripción                                                                                                                 | Prioridad | Iteración Objetivo |
| :-------- | :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------- | :-------- | :----------------- |
| **RF-01** | Gestión de Usuarios y Roles     | El sistema debe permitir autenticar usuarios con roles diferenciados: Administrador, Cajero y Barista.                      | Alta      | Iteración 2        |
| **RF-02** | Administración de Menú          | El Administrador podrá registrar, modificar y desactivar productos con precio, categoría y receta asociada.                 | Alta      | Iteración 2        |
| **RF-03** | Registro de Pedidos (POS)       | El Cajero podrá seleccionar productos, especificar variantes (tamaño, tipo de leche, extras) y confirmar la orden.          | Crítica   | Iteración 3        |
| **RF-04** | Cola de Comandas en Barra       | El sistema mostrará los pedidos confirmados al Barista en orden cronológico para actualizar su estado (Pendiente -> Listo). | Crítica   | Iteración 3        |
| **RF-05** | Descuento Automático de Insumos | Al confirmar un pedido, el sistema restará del inventario las cantidades definidas en la receta del producto.               | Alta      | Iteración 3        |
| **RF-06** | Alertas de Stock Mínimo         | El sistema notificará al Administrador cuando la existencia de un insumo sea igual o inferior a su umbral mínimo.           | Media     | Iteración 3        |
| **RF-07** | Corte de Caja y Reportes        | El sistema generará un reporte consolidado de ventas por rango de fechas, método de pago y top de productos.                | Alta      | Iteración 4        |

---

## 2. Requerimientos No Funcionales (RNF)

| ID         | Categoría               | Especificación                                                                                             |
| :--------- | :---------------------- | :--------------------------------------------------------------------------------------------------------- |
| **RNF-01** | Usabilidad              | El registro de un pedido estándar en el POS no debe tomar más de 4 clics o 15 segundos.                    |
| **RNF-02** | Rendimiento             | La actualización de una nueva comanda en el monitor del barista debe reflejarse en menos de 2 segundos.    |
| **RNF-03** | Seguridad               | Las contraseñas deben almacenarse encriptadas (hash) y las rutas administrativas protegidas por rol.       |
| **RNF-04** | Disponibilidad / Diseño | La interfaz web debe ser responsiva, adaptable tanto a monitores táctiles de caja como a tablets en barra. |

---

## 3. Casos de Uso Iniciales (Trazabilidad)

| ID Caso de Uso | Nombre                          | Actor Principal | Requerimientos Asociados | Flujo Básico Resumido                                                                                           |
| :------------- | :------------------------------ | :-------------- | :----------------------- | :-------------------------------------------------------------------------------------------------------------- |
| **CU-01**      | Iniciar Sesión                  | Todos los roles | RF-01, RNF-03            | El usuario ingresa credenciales, el sistema valida su rol y redirige a su panel correspondiente.                |
| **CU-02**      | Gestionar Catálogo de Productos | Administrador   | RF-02                    | El administrador crea un producto, asigna precio y vincula los gramos/mililitros de insumos que consume.        |
| **CU-03**      | Registrar Venta en Caja         | Cajero          | RF-03, RF-05, RNF-01     | El cajero arma la orden, selecciona método de pago, confirma venta; el sistema descuenta stock y envía comanda. |
| **CU-04**      | Despachar Comanda               | Barista         | RF-04, RNF-02            | El barista visualiza el pedido en pantalla, prepara la bebida y marca la orden como "Lista".                    |
| **CU-05**      | Consultar Corte Diario          | Administrador   | RF-07                    | El administrador selecciona la fecha actual y obtiene el desglose de ingresos en efectivo, tarjeta y mermas.    |
