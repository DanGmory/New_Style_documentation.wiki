# ⚙️ Backend / API

El backend de **New Style** está desarrollado en **Node.js con Express**.

## 📍 Endpoints principales

| Método | Ruta | Descripción |
|--------|------|--------------|
| GET | `/api_v1/products` | Lista de productos |
| GET | `/api_v1/products/:id` | Producto por ID |
| POST | `/api_v1/orders` | Crear nueva orden |
| POST | `/api_v1/users/login` | Autenticación de usuario |

## 🔐 Seguridad
- Middleware para validación JWT.
- Cifrado de contraseñas con bcrypt.
- Control de roles en rutas administrativas.
