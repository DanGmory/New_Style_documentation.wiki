# 🧩 Modelo de Calidad del Proyecto

El modelo de calidad aplicado en **“New Style”** corresponde a **ISO/IEC 25010**, que evalúa el software según ocho características clave.

## 7.1 Descripción de características seleccionadas
| **Característica** | **Aplicación en New Style** |
|---------------------|-----------------------------|
| Funcionalidad | Cumplimiento de los requerimientos definidos (login, CRUD, pedidos). |
| Fiabilidad | Mantiene operación estable ante errores y recuperaciones. |
| Usabilidad | Interfaz amigable, accesible y comprensible. |
| Eficiencia | Optimización de tiempos de carga y respuesta. |
| Mantenibilidad | Código modular que facilita actualización. |
| Seguridad | Autenticación, cifrado y control de accesos. |
| Portabilidad | Ejecución en múltiples entornos y navegadores. |

## 7.2 Indicadores y métricas
| **Característica** | **Indicador** | **Métrica propuesta** |
|---------------------|---------------|-----------------------|
| Funcionalidad | % de RF implementados | ≥ 95 % |
| Fiabilidad | Tasa de fallos | ≤ 5 % |
| Usabilidad | Satisfacción del usuario | ≥ 4/5 |
| Eficiencia | Tiempo de respuesta | ≤ 2 s |
| Mantenibilidad | Tiempo de corrección | ≤ 4 h |
| Seguridad | Incidentes de acceso | 0 |
| Portabilidad | Compatibilidad | 100 % navegadores |

## 7.3 Métodos de verificación y validación
| **Método** | **Objetivo** | **Evidencias** |
|-------------|--------------|----------------|
| Pruebas funcionales | Validar RF 01–RF 63 | Casos ejecutados por módulo |
| Pruebas de rendimiento | Evaluar eficiencia | Lighthouse / GTmetrix |
| Pruebas de seguridad | Asegurar protección de datos | Validación JWT y bcrypt |
| Pruebas de usabilidad | Medir experiencia de usuario | Evaluación visual y de navegación |
| Revisión de código | Comprobar mantenibilidad | Auditoría técnica del repositorio |

---

📘 **Proyecto:** New Style – Tienda de ropa formal para caballero  
👨‍💻 **Autor:** Equipo de Desarrollo New Style  
🏫 **Formación:** SENA – Centro de Electricidad, Electrónica y Telecomunicaciones  
📅 **Fecha:** Octubre 2025  

🔗 [⬅️ Anterior: Referencias](Referencias) | [Siguiente ➡️ Responsabilidades](Responsabilidades)
