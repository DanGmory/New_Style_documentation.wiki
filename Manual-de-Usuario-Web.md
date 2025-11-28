- **Usuario cliente** (público general)  
- **Administrador** (panel de gestión interno)

## Funcionalidades para Usuario Cliente

### 1. Registro e Inicio de Sesión
- Desde el **Landing Page** → Icono de perfil → Formulario de registro/login
- Registro: Nombre | Correo | Contraseña
- Login: Correo + Contraseña → Redirige al Landing Page autenticado

### 2. Navegación Principal
| Sección             | Acción                                           | Resultado                                      |
|---------------------|--------------------------------------------------|------------------------------------------------|
| Blog de Moda        | Botón “Blog de Modas”                            | Página de solo lectura con artículos e imágenes |
| Productos           | Botón “Productos”                                | Catálogo general                               |
| Categorías          | Seleccionar categoría                            | Listado filtrado de productos                  |
| Producto específico | Clic en cualquier producto                       | Ficha detallada + botón “Añadir al carrito”    |
| Carrito             | Icono del carrito (en cualquier página)         | Resumen del pedido: imagen, nombre, cantidad, precio, subtotal, IVA, total |
| Continuar pedido    | Botón “Continuar con el pedido”                  | Próximos pasos de checkout (pendiente)         |
| Marcas              | Botón “Marcas”                                   | Galería de marcas disponibles                  |

### 3. Mi Perfil (usuario logueado)
- Desde Landing Page → Perfil → “Mi Perfil”
- Formulario editable:
  - Nombre completo
  - Apellidos
  - Teléfono
  - Tipo y número de documento
  - Foto de perfil (subir archivo)
  - Correo electrónico
- Botón **Guardar** actualiza la información

## Funcionalidades para Administrador (Dashboard)

Acceso exclusivo mediante credenciales de rol administrador.

### 1. Gestión de Usuarios
- Listado con: ID | Nombre | Email | Rol | Estado | Acciones (Ver | Editar | Eliminar)
- Crear nuevo usuario: Nombre | Email | Contraseña | Rol | Estado | Empresa (opcional)

### 2. Gestión de Productos
- Listado con: ID | Nombre | Cantidad | Categoría | Precio | Marca | Color | Talla | Tipo | Imagen | Acciones
- Formulario “Agregar nuevo producto”:
  - Nombre | Cantidad | Categoría | Descripción | Precio | Imagen
- Acciones: Ver | Editar | Eliminar

### 3. Gestión de Roles
- Listado: ID | Nombre del rol | Acciones (Ver | Editar | Eliminar)
- Crear/editar rol: solo campo “Nombre del rol”

### 4. Gestión de Perfiles
- Sección para crear, editar, ver y eliminar perfiles de usuario (detalles pendientes de completar)

[Documento](https://docs.google.com/document/d/1iBgFsb84T_s3Fd1JIxXyCaBm1RBAxp3X/edit?usp=drive_link&ouid=104972620906924971489&rtpof=true&sd=true)