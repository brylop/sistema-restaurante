# 🍴 Sistema de Restaurante (POS)

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-build-646CFF?logo=vite&logoColor=white)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

Punto de venta (**POS**) y sistema de gestión para restaurantes: toma de pedidos por mesa,
pantalla de cocina, reservas, control de inventario por ingredientes y reportes. Construido
con **Laravel** y frontend con **Vite**.

## ✨ Características

- **Punto de venta (POS)** — toma de pedidos, descuentos, propinas y registro de ventas.
- **Gestión de mesas y áreas** — distribución de mesas con posición/coordenadas y por área.
- **Pantalla de cocina (KDS)** — visualización de comandas para preparación.
- **Reservas** — gestión de reservaciones de mesas.
- **Productos y categorías** — catálogo con código de barras e ingredientes por producto.
- **Inventario** — control de stock con bitácora de movimientos (`inventory_logs`).
- **Clientes** — registro de clientes asociados a las órdenes.
- **Caja y gastos** — control de ventas, pagos y gastos.
- **Reportes** — reportes del negocio.
- **Usuarios y roles** — autenticación y control de acceso por roles.
- **Configuración** — parámetros generales del sistema.

## 🛠️ Tecnologías

- **Framework:** Laravel (PHP)
- **Base de datos:** MySQL
- **Frontend / build:** Vite, Blade
- **Autenticación:** Laravel (sesiones, roles)

## 📋 Requisitos

- PHP 8.2 o superior
- Composer
- MySQL 8.x
- Node.js 18+ y npm

## 🚀 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/brylop/sistema-restaurante.git
   cd sistema-restaurante
   ```

2. **Instalar dependencias**
   ```bash
   composer install
   npm install
   ```

3. **Configurar el entorno**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Edita `.env` con los datos de tu base de datos (`DB_DATABASE=restaurante_db`, etc.).

4. **Preparar la base de datos**
   - Crea la base de datos y ejecuta las migraciones:
     ```bash
     php artisan migrate
     ```
   - O importa el archivo [`bk_basededatos.sql`](bk_basededatos.sql) incluido.

5. **Compilar assets e iniciar**
   ```bash
   npm run build      # o: npm run dev
   php artisan serve
   ```
   La aplicación queda disponible en `http://127.0.0.1:8000/`.

## 🔑 Credenciales de demostración

| Usuario             | Contraseña   |
|---------------------|--------------|
| `admin@admin.com`   | `Xvito2013$` |

> Credenciales correspondientes a los datos de ejemplo. Cámbialas antes de cualquier uso real.

## 📂 Estructura del proyecto

```
restaurante/
├── app/Http/Controllers/   # Pos, Kitchen, Table, Reservation, Sale, Product...
├── database/migrations/    # Esquema de la BD (orders, products, tables, reservations...)
├── resources/views/        # Vistas Blade
├── routes/web.php          # Rutas de la aplicación
├── public/                 # Punto de entrada público
└── .env.example            # Plantilla de variables de entorno
```

## 📸 Capturas

_Próximamente._

## 👤 Autor

**Brayan Lopez** — [github.com/brylop](https://github.com/brylop)

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
