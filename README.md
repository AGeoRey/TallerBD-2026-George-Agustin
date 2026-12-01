# Sistema de Control de Préstamos de Equipo Tecnológico

**Materia:** Taller de Base de Datos
**Proyecto Integrador Final — 2026**
**Alumno:** George Reyes Agustín
**Grupo:** TBD 08:00 - 09:00

---

## 1. Propósito de la Aplicación

Esta aplicación web centraliza el registro, seguimiento y control de los préstamos y devoluciones de equipo tecnológico del Departamento de Soporte y Servicios Tecnológicos.

El sistema atiende las necesidades operativas del departamento mediante:

- Control individual de equipos y visibilidad de su disponibilidad en tiempo real.
- Prevención de préstamos duplicados y bloqueo de entrega para dispositivos en mantenimiento o dados de baja.
- Registro completo de salidas, devoluciones, mantenimiento y cambios de condición sin perder el historial.
- Separación de permisos entre personal administrador y usuarios de solo consulta.

---

## 2. Tecnologías Utilizadas

- **Sistema operativo:** Linux (Debian 13, 64 bits)
- **Servidor web:** Apache
- **Backend:** PHP 8.4 (PDO)
- **Base de datos:** MariaDB 11.8.6
- **Frontend:** HTML5, CSS3 y JavaScript (sin frameworks externos)

---

## 3. Base de Datos

El archivo `base_datos.sql` ejecuta `USE db_inventario-10` directamente sobre la base asignada en el servidor, sin incluir `CREATE DATABASE`.

El modelo relacional cuenta con:

- Nueve tablas normalizadas.
- Llaves foráneas con `ON DELETE RESTRICT` y `ON UPDATE CASCADE`, para evitar borrados en cascada que destruyan el historial.
- Restricciones `UNIQUE` en catálogos e identificadores.
- Validaciones `CHECK` que mantienen la coherencia de fechas en préstamos y mantenimiento.

### 3.1 Descripción de Tablas

#### Catálogos

| Tabla | Descripción |
|---|---|
| `departamentos` | Áreas institucionales a las que pertenecen los solicitantes. |
| `categorias` | Tipos de equipo tecnológico. |
| `marcas` | Fabricantes de los dispositivos. |

#### Entidades principales

| Tabla | Descripción |
|---|---|
| `usuarios_app` | Credenciales del personal que accede al aplicativo web, con roles `Administrador` y `Consulta`. |
| `solicitantes` | Personal institucional que solicita equipos, identificado por su número institucional. |
| `equipos` | Registro individual de cada dispositivo mediante su clave única `id_inventario`. Su columna `condicion_actual` (`Disponible`, `Prestado`, `Mantenimiento`, `Baja`) regula qué operaciones admite cada equipo; el estado `Baja` permite retirarlo del inventario activo conservando todo su historial. |

#### Operaciones y auditoría

| Tabla | Descripción |
|---|---|
| `prestamos` | Registra cada entrega vinculando equipo, solicitante, usuario que entrega, usuario que recibe, fechas y observaciones de regreso. |
| `bitacora_mantenimiento` | Lleva el seguimiento de fallas reportadas y fechas de cierre técnico. |
| `historial_estados` | Guarda automáticamente cada cambio en la condición de los equipos. |

### 3.2 Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    DEPARTAMENTOS {
        int id_departamento PK
        varchar(100) nombre UK
    }
    CATEGORIAS {
        int id_categoria PK
        varchar(100) nombre UK
    }
    MARCAS {
        int id_marca PK
        varchar(100) nombre UK
    }
    USUARIOS_APP {
        int id_usuario PK
        varchar(50) username UK
        varchar(255) password_hash
        enum rol "Administrador, Consulta"
    }
    SOLICITANTES {
        int id_solicitante PK
        varchar(50) numero_institucional UK
        varchar(150) nombre
        int id_departamento FK
    }
    EQUIPOS {
        varchar(50) id_inventario PK
        varchar(200) descripcion
        int id_categoria FK
        int id_marca FK
        enum condicion_actual "Disponible, Prestado, Mantenimiento, Baja"
    }
    PRESTAMOS {
        int id_prestamo PK
        varchar(50) id_inventario FK
        int id_solicitante FK
        int id_usuario_entrega FK
        int id_usuario_recepcion FK "NULL"
        datetime fecha_prestamo
        datetime fecha_prevista_devolucion
        datetime fecha_recepcion "NULL"
        text condicion_regreso "NULL"
    }
    BITACORA_MANTENIMIENTO {
        int id_mantenimiento PK
        varchar(50) id_inventario FK
        datetime fecha_reporte
        text descripcion_falla
        datetime fecha_reparacion "NULL"
    }
    HISTORIAL_ESTADOS {
        int id_historial PK
        varchar(50) id_inventario FK
        varchar(20) estado_anterior "NULL"
        varchar(20) estado_nuevo "NULL"
        datetime fecha_cambio
    }

    DEPARTAMENTOS ||--o{ SOLICITANTES : "tiene"
    CATEGORIAS ||--o{ EQUIPOS : "clasifica"
    MARCAS ||--o{ EQUIPOS : "fabrica"
    EQUIPOS ||--o{ PRESTAMOS : "se presta en"
    SOLICITANTES ||--o{ PRESTAMOS : "solicita"
    USUARIOS_APP ||--o{ PRESTAMOS : "entrega (id_usuario_entrega)"
    USUARIOS_APP |o--o{ PRESTAMOS : "recibe (id_usuario_recepcion)"
    EQUIPOS ||--o{ BITACORA_MANTENIMIENTO : "registra fallas en"
    EQUIPOS ||--o{ HISTORIAL_ESTADOS : "genera cambios en"
```

### 3.3 Objetos Programables

Todos se definen con `CREATE OR REPLACE` al final de `base_datos.sql` y están integrados directamente al funcionamiento del sistema.

#### Trigger `trg_equipos_historial_estado`

- **Evento:** `AFTER UPDATE` en `equipos`.
- **Función:** cuando cambia `condicion_actual`, inserta un registro en `historial_estados` con el estado anterior, el estado nuevo y la fecha del cambio.
- **Cobertura:** préstamos, devoluciones, reportes o cierres de mantenimiento y bajas manuales, ejecutándose dentro de la misma transacción que el `UPDATE`.

#### Función almacenada `fn_formatear_retraso(p_fecha_prevista DATETIME)`

- **Función:** calcula el tiempo transcurrido desde la fecha prevista de devolución hasta `NOW()` y devuelve el retraso en texto legible (minutos, horas o días con horas restantes).
- **Uso:** se invoca desde el reporte de préstamos vencidos en `pages/consultas/disponibilidad.php`.

#### Procedimiento almacenado `sp_registrar_prestamo(...)`

- Valida que la fecha prevista no sea anterior a la de salida.
- Abre una transacción y bloquea la fila del equipo con `SELECT ... FOR UPDATE` para evitar entregas duplicadas.
- Verifica que el equipo siga `Disponible`, inserta el préstamo y cambia su estado a `Prestado`.
- Si ocurre algún error, un `EXIT HANDLER` revierte la operación con `ROLLBACK` y propaga el mensaje con `RESIGNAL`.
- Se llama desde `pages/prestamos/registrar.php`.

### 3.4 Datos Iniciales de Prueba

El script carga:

- Los dos usuarios del aplicativo y los catálogos base.
- Solicitantes y 12 equipos distribuidos en todos los estados, incluyendo unidades del mismo modelo con distinto `id_inventario`.
- Préstamos históricos, vigentes y vencidos, con fechas relativas a `NOW()`.
- Bitácora de mantenimiento e historial de estados.

También deja un registro sin uso en cada catálogo, un solicitante sin préstamos y dos equipos sin historial, para poder comprobar operaciones `DELETE` sin violar la integridad referencial.

---

## 4. Aplicación Web

### 4.1 Conexión, Sesiones y Control de Acceso

- **Acceso a datos** (`includes/config.php`, `includes/conexion.php`): conexión mediante PDO con `PDO::ATTR_EMULATE_PREPARES => false`, manejo de errores por excepciones, codificación `utf8mb4` y zona horaria de PHP ajustada a `America/Mexico_City`. Todas las consultas con datos de entrada son parametrizadas.
- **Autenticación y roles** (`pages/login.php`, `pages/logout.php`, `includes/auth.php`): las contraseñas se validan con `password_verify()` y al iniciar sesión se regenera el ID de sesión. Las vistas comparten plantilla mediante `includes/header.php` y `includes/footer.php`. El rol `Consulta` oculta los controles de escritura en la interfaz, y `requerirAdmin()` bloquea desde el servidor cualquier acceso directo o envío `POST` no autorizado.

**Cuentas iniciales de prueba**

| Rol | Usuario | Contraseña |
|---|---|---|
| Administrador | `admin` | `admin123` |
| Consulta | `consulta` | `consulta123` |

### 4.2 Módulos y Transacciones

- **Inicio** (`pages/inicio.php`): tarjetas con el conteo de equipos activos (excluyendo `Baja`) y tabla de préstamos activos con estado `Vigente` o `Vencido`.
- **Equipos** (`pages/equipos/`): listado con búsqueda y filtro por condición, formulario compartido de alta y edición (`registrar.php`) y baja física controlada. En edición solo se permite cambiar manualmente entre `Disponible` y `Baja`.
- **Solicitantes** (`pages/solicitantes/`): directorio filtrable por departamento o texto, alta, edición y eliminación controlada.
- **Préstamos y devoluciones** (`pages/prestamos/`):
  - Consulta de préstamos activos con filtro de vigencia.
  - Registro mediante `CALL sp_registrar_prestamo(...)`, capturando errores `SQLSTATE '45000'`.
  - Recepción en `devolucion.php` dentro de una transacción con `FOR UPDATE`: actualiza el préstamo, cambia el estado del equipo a `Disponible` o `Mantenimiento` y, si regresa con falla, abre automáticamente el reporte en `bitacora_mantenimiento`.
- **Mantenimiento** (`pages/mantenimiento/`):
  - Bandeja de revisiones abiertas y cerradas.
  - Reporte manual de fallas para equipos disponibles (`registrar.php`).
  - Cierre técnico (`finalizar.php`) para pasar el equipo a `Disponible` o `Baja`.
  - Ambas operaciones corren en transacciones con `FOR UPDATE`.
- **Consultas** (`pages/consultas/`):
  - `disponibilidad.php` reúne cuatro vistas con `JOIN`: listado general, disponibles, préstamos activos y préstamos vencidos (con `fn_formatear_retraso`).
  - `historial.php` consulta préstamos por equipo o por número institucional usando un `<datalist>` dinámico desde `js/app.js`; cuando se busca por equipo, muestra también la tabla de `historial_estados`.
- **Catálogos** (`pages/catalogos/catalogos.php`): alta, listado y eliminación de departamentos, categorías y marcas en una sola vista, accesible solo para administradores.

### 4.3 Consideraciones Generales

- Todas las operaciones de escritura aplican redirección Post-Redirect-Get (PRG).
- Los errores de MariaDB `1062` (duplicado) y `1451` (registro en uso) se traducen a mensajes claros en pantalla.
- La interfaz tiene diseño responsivo en `css/estilos.css` y menú lateral adaptable en `js/app.js` para pantallas móviles y de escritorio.

---

## 5. Estructura del Repositorio

```text
/
├── index.php
├── base_datos.sql
├── manual_instalacion.pdf
├── README.md
├── css/
│   └── estilos.css
├── includes/
│   ├── auth.php
│   ├── conexion.php
│   ├── config.php
│   ├── footer.php
│   └── header.php
├── js/
│   └── app.js
└── pages/
    ├── login.php
    ├── logout.php
    ├── inicio.php
    ├── catalogos/
    │   └── catalogos.php
    ├── consultas/
    │   ├── disponibilidad.php
    │   └── historial.php
    ├── equipos/
    │   ├── equipos.php
    │   └── registrar.php
    ├── mantenimiento/
    │   ├── finalizar.php
    │   ├── mantenimiento.php
    │   └── registrar.php
    ├── prestamos/
    │   ├── devolucion.php
    │   ├── prestamos.php
    │   └── registrar.php
    └── solicitantes/
        ├── registrar.php
        └── solicitantes.php
```

| Elemento | Descripción |
|---|---|
| `index.php` | Redirige al acceso del aplicativo (`pages/login.php`). |
| `includes/` | Credenciales de conexión, instancia PDO, control de sesión/roles y plantillas compartidas. |
| `pages/` | Módulos PHP organizados por área funcional. |
| `css/estilos.css` | Estilos generales y reglas responsivas. |
| `js/app.js` | Control del menú móvil y cambio dinámico del autocompletado en `historial.php`. |
| `base_datos.sql` | Script ejecutable con tablas, datos de prueba, trigger, función y procedimiento almacenado. |
| `manual_instalacion.pdf` | Guía paso a paso de instalación, despliegue por FTP y uso básico del sistema. |
| `README.md` | Documentación técnica del proyecto. |

---

## 6. Instalación y Despliegue

Las instrucciones detalladas sobre requisitos del servidor, importación de `base_datos.sql`, configuración de `includes/config.php`, publicación por FTP en Apache y recorrido de las operaciones principales se encuentran en el archivo `manual_instalacion.pdf`.