 ## Objetivo General
Migrar **todos los datos críticos** (productos, categorías, clientes, pedidos, usuarios y detalles de compra) desde MySQL hacia PostgreSQL 15, garantizando:
- Integridad y consistencia de los datos
- Mínimo tiempo de inactividad del sitio web
- Escalabilidad y mejora de rendimiento con PostgreSQL

## Alcance
**Incluye:**
- Tablas principales del e-commerce: `productos`, `categorías`, `clientes`, `pedidos`, `usuarios`, `order_detail`, etc.

**Excluye:**
- Pedidos históricos > 5 años
- Usuarios inactivos

## Equipo Responsable
| Rol                        | Responsable             |
|----------------------------|-------------------------|
| DBA Líder                  | Daniel Acosta           |
| Ingeniero de Datos         | Diomedes Muñoz          |
| Desarrollador Backend      | Daniel Riaño            |

## Estrategia de Migración (ETL)
1. Inventario completo de tablas y relaciones MySQL
2. Creación de esquemas equivalentes en PostgreSQL
3. Migraciones de prueba (subset → full-load)
4. Limpieza y corrección de datos inconsistentes
5. Ejecución final + verificación inmediata post-Go-Live

## Herramientas Principales
- **pgloader** → Carga masiva inicial MySQL → PostgreSQL
- **Python** (pandas + psycopg2) → Transformaciones y validaciones
- **SQL nativo PostgreSQL** → Verificaciones de integridad

## Mapeo Principal de Tipos de Datos
| MySQL              | PostgreSQL            |
|--------------------|-----------------------|
| VARCHAR            | VARCHAR / TEXT        |
| INT                | BIGINT                |
| DATETIME           | TIMESTAMP             |
| TINYINT(1)         | BOOLEAN               |

## Plan de Limpieza y Validaciones
- Conteo de filas origen vs destino
- Suma total de ventas (validación monetaria)
- Verificación de relaciones (llaves foráneas)
- Normalización de texto, precios y datos duplicados

## Cronograma Resumido
- Pruebas en preproducción: noviembre 2025
- Migración final + Go-Live: **15/12/2025**
- Ventana de mantenimiento: < 4 horas

## Plan de Contingencia (Rollback)
1. Backup completo de PostgreSQL antes de carga final
2. Backup de MySQL (punto de restauración)
3. En caso de fallo crítico:  
   → Detener sitio  
   → Restaurar backup PostgreSQL previo  
   → Reapuntar aplicación a MySQL  
   → Comunicar incidente  
**Tiempo máximo de recuperación:** 4 horas

## Validaciones Post-Migración
```sql
SELECT COUNT(*) FROM product;
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM orders;
-- Verificación de relaciones FK
-- Pruebas funcionales: login, carrito, pago, etc.

## [Documento](uhttps://docs.google.com/document/d/1PKiJlZ70D6bRQIqN5SeUpvcIe4u4LBze/edit?usp=drive_link&ouid=104972620906924971489&rtpof=true&sd=truerl)