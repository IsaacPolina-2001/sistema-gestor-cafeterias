# Bloc de Notas de Arquitectura (Bosquejo Inicial)

**Proyecto:** Sistema Gestor de Cafeterías  
**Autor:** Luis Ramírez (Arquitecto)

---

## 1. Decisiones Tecnológicas (Stack Propuesto)

Para cumplir con el tiempo de entrega de 4 semanas y garantizar responsividad en caja y barra, se define una arquitectura **Cliente-Servidor en 3 Capas**:

- **Capa de Presentación (Frontend):** React + Tailwind CSS (Single Page Application responsiva para monitores POS y tablets).
- **Capa de Lógica de Negocio (Backend):** Node.js con Express (API RESTful modular).
- **Capa de Datos:** PostgreSQL (garantiza transacciones ACID críticas para el control de inventario y ventas).
- **Control de Versiones:** Git y GitHub bajo flujo GitHub Flow (ramas por feature/doc + Pull Requests).

---

## 2. Diagrama de Componentes (Vista Lógica)

```text
+---------------------------------------------------------------+
|                    CAPA DE PRESENTACIÓN                       |
|   [ Módulo POS (Caja) ]  [ Monitor Barra ]  [ Panel Admin ]   |
+-------------------------------+-------------------------------+
                                | HTTPS / JSON (API REST)
+-------------------------------v-------------------------------+
|                  CAPA DE LÓGICA DE NEGOCIO                    |
|  [ Auth & Roles ]  [ Gestor Pedidos ]  [ Motor Inventario ]   |
+-------------------------------+-------------------------------+
                                | SQL / ORM
+-------------------------------v-------------------------------+
|                        CAPA DE DATOS                          |
|         [( Base de Datos Relacional: PostgreSQL )]            |
+---------------------------------------------------------------+
```

sistema-gestor-cafeterias/
├── docs/
│ ├── 01-vision/ # Documento Visión
│ ├── 02-plan-proyecto/ # Plan General e Iteraciones
│ ├── 03-requerimientos/ # Requerimientos y Casos de Uso
│ ├── 04-riesgos/ # Matriz y Plan de Riesgos
│ └── 05-arquitectura/ # Bloc de Notas de Arquitectura
├── src/
│ ├── backend/ # API REST, modelos y controladores
│ └── frontend/ # Interfaz web POS, Barra y Admin
└── README.md # Documentación principal del proyecto
