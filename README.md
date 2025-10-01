# inventory-ing-sw

Aplicación de inventario construida con Node.js, Express y MySQL.
Permite gestionar productos, realizar operaciones CRUD y obtener estadísticas del inventario.

## Requisitos

- Node.js >= 18
- MySQL >= 8
- npm

## Pasos para correr la aplicación

## Instalacion y dependencias

git clone <https://github.com/Jordii05/inventory-ing-sw.git>
cd inventory-ing-sw

### 1. Instalar dependencias

```bash
npm install

DB_HOST=localhost
DB_USER=usuario
DB_PASS=clave
DB_NAME=inventorydb
PORT=80

CREATE DATABASE IF NOT EXISTS inventory_db;

USE inventory_db;

CREATE TABLE IF NOT EXISTS products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

npm start
```
