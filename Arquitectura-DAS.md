## 1. Problema Actual (Antes del sistema)
- Gestión manual con Excel y correo electrónico  
- Duplicidad y pérdida de datos  
- Falta de trazabilidad en pedidos e inventario  
- Errores frecuentes en stock y usuarios  
- Baja productividad administrativa  

## 2. Solución Propuesta
Plataforma web centralizada, responsive y segura que automatiza 100 % de los procesos de venta, gestión de productos y usuarios.

**Beneficios clave:**
- Reducción ≥ 80 % en tiempos de procesamiento de órdenes  
- Disponibilidad ≥ 99.9 %  
- Reducción ≥ 95 % de errores de datos  

## 3. Objetivos
### General
Diseñar e implementar una plataforma web escalable que automatice gestión de usuarios, productos y órdenes con alta seguridad y rendimiento.

### Específicos
- Autenticación segura (JWT + bcrypt)
- CRUD completo de productos, perfiles y pedidos
- Generación automática de códigos de orden
- Arquitectura preparada para futuras ampliaciones

## 4. Estilo Arquitectónico
| Característica               | Tecnología / Patrón                              |
|------------------------------|--------------------------------------------------|
| **Estilo principal**         | Arquitectura en 3 capas + MVC                    |
| **Patrones adicionales**     | Repositorio, RESTful API                         |
| **Capa Presentación**        | HTML5, CSS3, JavaScript vanilla, Bootstrap 5    |
| **Capa Negocio (Backend)**   | Node.js + Express.js                             |
| **Capa Datos**               | MySQL (relacional) → migración final a PostgreSQL 15 |
| **Autenticación**            | JWT + bcryptjs                                   |

## 5. Actores del Sistema
| Actor          | Funcionalidades principales                                 |
|----------------|-------------------------------------------------------------|
| Cliente        | Registro, login, compra, gestión de perfil y pedidos        |
| Empresa        | Gestión de productos, monitoreo de órdenes                  |
| Administrador  | Gestión completa: usuarios, roles, productos, backup básico |

## 6. Tecnologías y Librerías (Stack Final)
```txt
Backend
├── Node.js
├── Express.js
├── mysql2 / pg (PostgreSQL)
├── jsonwebtoken (JWT)
├── bcryptjs
├── dotenv
├── cors
├── multer (subida de imágenes)
└── nodemon (dev)

Frontend
├── HTML5 + CSS3 + JavaScript (ES6+)
├── Bootstrap 5
├── Fetch API
└── CDN para recursos estáticos (opcional)
```
-[Documento](https://docs.google.com/document/d/1pVs_noTS6afHzjFkZQ5Nuni8AWQTUSrb/edit?usp=drive_link&ouid=104972620906924971489&rtpof=true&sd=true)