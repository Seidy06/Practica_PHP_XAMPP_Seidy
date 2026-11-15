<!-- local-development:start -->
## Desarrollo local

Consulta [RUNNING.md](RUNNING.md) para ubicar cada componente, abrirlo en su IDE, compilarlo y conocer las comprobaciones realizadas y los requisitos pendientes.
<!-- local-development:end -->

Seidy Oporta Rodriguez

Practica XAMPP PHP MYSQL
Utilizar xampp y phpmyadmin

- Servidor web (Apache/XAMPP)
- Extensión mysqli de PHP habilitada

## Estructura de la Base de Datos

Crear una base de datos llamada `tienda` con la siguiente tabla:

```sql
CREATE DATABASE tienda;
USE tienda;

CREATE TABLE productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    adquirido BOOLEAN DEFAULT 0
);
```

Crea la base de datos usando el script SQL proporcionado arriba
Configura las credenciales de la base de datos en `index.php` si es necesario (por defecto usa):
   - Host: 127.0.0.1
   - Usuario: root
   - Contraseña: (vacía)
   - Base de datos: tienda

## Uso

1. Accede a la aplicación a través de tu navegador web:
   ```
   http://localhost/tienda
   ```

Luego agrega produdctos mediante el formulario
Y agregalos como adquirido
