# CrediYa — Sistema de gestión de préstamos

Aplicación de consola en Java para administrar clientes, empleados, préstamos, abonos y reportes de cartera.

## Funcionalidades

- Registro y consulta de clientes y empleados.
- Creación de préstamos y seguimiento de pagos y saldos.
- Reportes de préstamos activos o vencidos y cartera pendiente.
- Validación de datos y reglas de negocio.
- Persistencia en archivos de texto y conexión opcional a MySQL.

## Tecnologías

- Java
- Maven
- JDBC y MySQL opcional
- Archivos de texto

## Ejecución

Desde la carpeta `CrediYa`, donde está `pom.xml`:

```bash
mvn compile exec:java
```

MySQL es opcional. Configura las credenciales localmente y no publiques contraseñas ni datos personales.
