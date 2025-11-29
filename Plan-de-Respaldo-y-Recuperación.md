# Resumen:  — New Style Web & Mobile

**Documento:** `Plan de Respaldo y Recuperación.docx`  
**Proyecto:** New Style (e-commerce + futura app móvil)  
**Fecha:** 21 de septiembre de 2025  
**Versión:** 1.0  

## Objetivos Principales
- Garantizar **continuidad del negocio** ante cualquier fallo  
- Minimizar pérdida de datos y tiempo de inactividad  
- Establecer procesos claros, probados y documentados de respaldo y recuperación  

## Alcance
- Base de datos (usuarios, productos, pedidos, transacciones)  
- Archivos de configuración del servidor y aplicación  
- Contenido estático (imágenes, facturas PDF, recursos)  
- Infraestructura completa (servidores web, API, balanceadores futuros)  

## Estrategia de Respaldo
| Tipo                | Frecuencia         | Método                    | Retención          |
|---------------------|--------------------|---------------------------|--------------------|
| Incremental         | Diario (02:00 a.m.)| Cambios desde último backup| 7 días             |
| Completo (Full)     | Semanal (domingo)  | Copia total               | 1 mes              |
| Mensual             | 1º de cada mes     | Copia completa + logs     | 6 meses            |
| En caliente (Hot)   | Continuo           | Replicación de logs       | —                  |

**Ubicaciones de almacenamiento (3-2-1 rule):**
1. Servidor local (recuperación rápida)  
2. Nube principal (AWS S3 / Google Cloud / Azure)  
3. Copia offsite en región geográfica diferente  

## Objetivos de Recuperación (RPO / RTO)
| Métrica                     | Valor objetivo          | Valor real (última prueba) |
|-----------------------------|-------------------------|----------------------------|
| **RPO** (pérdida máxima de datos) | ≤ 15 minutos        | < 10 minutos               |
| **RTO** (tiempo máximo fuera de servicio) | ≤ 2 horas           | 1 h 45 min                 |

## Medidas de Seguridad
- Cifrado AES-256 en todos los respaldos  
- Acceso restringido + MFA  
- Pruebas de restauración **trimestrales obligatorias**  
- Registro automático de todos los eventos  

## Responsables
| Rol                      | Responsable principal     |
|--------------------------|---------------------------|
| Administrador de BD      | Daniel Acosta             |
| Administrador de Sistemas| Diomedes Muñoz            |
| Seguridad y Cumplimiento | Daniel Riaño              |
| Gerente TI / Activación  | Instructor o líder del proyecto |

## Flujo de Recuperación ante Desastre (Ejemplo: Pérdida total de BD)
1. Identificar último respaldo válido  
2. Restaurar backup **completo**  
3. Aplicar backups **diferenciales** (si existen)  
4. Aplicar logs de transacciones en orden hasta el momento del fallo  
5. Reapuntar aplicación al servidor restaurado  
6. Ejecutar pruebas de humo (login, pedido, reporte)  
7. Habilitar servicio y notificar  

## Comunicación en Caso de Incidente
| Audiencia          | Canal                | Tiempo máximo |
|--------------------|----------------------|---------------|
| Equipo TI          | Slack + Correo       | Inmediato     |
| Áreas de negocio   | Correo + Reunión     | < 30 min      |
| Clientes           | Banner web + correo  | Solo si > 2 h |

## Calendario de Pruebas
| Actividad                        | Frecuencia     | Última prueba   | Próxima prueba |
|----------------------------------|----------------|-----------------|----------------|
| Restauración completa en entorno aislado | Cada 3 meses | 15/08/2025      | **15/11/2025** |
| Revisión y actualización del plan| Anual o tras cambios | Septiembre 2025 | Septiembre 2026 |

**Estado actual:** Plan aprobado y en vigencia. Listo para aplicarse tras el Go-Live del 15/12/2025 y la migración final a PostgreSQL.