# 🧾 Evaluación de Calidad – ISO/IEC 25010  
**Proyecto:** New Style – Tienda de ropa formal para caballero  
**Versión:** 2.0  
**Autor:** Equipo de desarrollo  
**Fecha:** Octubre 2025  

---

## 🧠 1. Descripción general del modelo

El modelo **ISO/IEC 25010** define las características que debe tener un producto de software de calidad.  
Se divide en ocho (8) características principales y sus respectivas subcaracterísticas.  
Su aplicación permite evaluar y mejorar la calidad del sitio web **New Style**.

---

## 🧩 2. Aplicación del modelo ISO/IEC 25010 al proyecto “New Style”

| **Característica** | **Subcaracterísticas** | **Aplicación en New Style** | **Evidencia o Indicador** |
|---------------------|------------------------|------------------------------|----------------------------|
| **1. Adecuación funcional (Funcionalidad)** | Completitud funcional, Corrección funcional, Pertinencia funcional | El sitio permite navegar el catálogo, gestionar carrito, registrar usuarios y realizar pagos. | Casos de prueba y validación de requisitos funcionales. |
| **2. Eficiencia del desempeño** | Comportamiento temporal, Utilización de recursos, Capacidad | Las páginas cargan rápido (<3s) y se optimizan imágenes y scripts. | Pruebas de rendimiento (Selenium). |
| **3. Compatibilidad** | Coexistencia, Interoperabilidad | Compatible con Chrome, Edge, Firefox y navegadores móviles. Integración estable con API REST y pasarela de pago. | Pruebas multiplataforma y logs de integración. |
| **4. Usabilidad** | Reconocibilidad, Aprendizaje, Operabilidad, Protección contra errores, Estética, Accesibilidad | Diseño limpio y elegante. Formularios con validación y mensajes de error claros. Interfaz responsiva. | Pruebas con usuarios, validación de accesibilidad. |
| **5. Fiabilidad (Confiabilidad)** | Madurez, Disponibilidad, Tolerancia a fallos, Recuperabilidad | Se mantiene la sesión activa, maneja errores de conexión y se realiza respaldo de base de datos. | Pruebas de estabilidad y logs de servidor. |
| **6. Seguridad** | Confidencialidad, Integridad, Autenticación, Autorización, No repudio | Uso de contraseñas cifradas, control de roles y validación de formularios. HTTPS en despliegue. | Auditorías con OWASP ZAP, pruebas de autenticación. |
| **7. Mantenibilidad** | Modularidad, Reusabilidad, Analizabilidad, Modificabilidad, Capacidad de prueba | Arquitectura MVC modular, controladores reutilizables y código documentado. | Revisión de código y versionado en GitHub. |
| **8. Portabilidad** | Adaptabilidad, Instalabilidad, Reemplazabilidad | Desplegable en distintos entornos (local, Render, Vercel). Instalación simple con Node.js y MySQL. | Pruebas de instalación en entornos distintos. |

---

## 📊 3. Resultados de evaluación

| **Característica** | **Nivel esperado** | **Nivel alcanzado** | **Observaciones** |
|---------------------|--------------------|----------------------|-------------------|
| Adecuación funcional | Alto | Alto | Cumple todos los casos de uso principales. |
| Eficiencia del desempeño | Alto | Medio | Requiere optimizar imágenes y scripts. |
| Compatibilidad | Alto | Alto | Correcta visualización en navegadores modernos. |
| Usabilidad | Alto | Alto | Interfaz moderna, estética y funcional. |
| Fiabilidad | Medio | Medio | Se recomienda mejorar tolerancia a fallos. |
| Seguridad | Alto | Medio | Implementar HTTPS y validaciones adicionales. |
| Mantenibilidad | Alto | Alto | Estructura de código modular y clara. |
| Portabilidad | Alto | Alto | Sin problemas al instalar en diferentes entornos. |

---

## 🧪 4. Instrumentos de evaluación utilizados

- **Pruebas funcionales:** validación de requisitos mediante casos de uso.  
- **Pruebas de rendimiento:** Selenium.  
- **Pruebas de compatibilidad:** navegadores y dispositivos móviles.  
- **Pruebas de usabilidad:** entrevistas con usuarios, pruebas A/B.  
- **Pruebas de seguridad:** OWASP ZAP, análisis de vulnerabilidades.  
- **Pruebas de mantenibilidad:** revisión de código y control de versiones.  

---

## 🧠 5. Conclusiones

El sistema **New Style** cumple con la mayoría de los criterios del modelo **ISO/IEC 25010**, destacándose en:

- **Usabilidad** (diseño intuitivo y responsivo).  
- **Compatibilidad** (funciona en múltiples entornos).  
- **Mantenibilidad** (código modular y reutilizable).

**Áreas por mejorar:**
- Seguridad avanzada (certificados HTTPS y sanitización de datos).  
- Rendimiento (optimización de recursos).  
- Pruebas adicionales de fiabilidad y disponibilidad.  

**Conclusión general:**  
> El sitio web *New Style* alcanza un nivel de calidad alto según el modelo ISO/IEC 25010, siendo un producto funcional, usable y mantenible, con potencial de mejora en seguridad y desempeño.

[Documento del modelo](https://docs.google.com/document/d/16CmhWUUZENzzJvJ1_VN_ehPl0iVor4fkeTsso4yWTkE/edit?usp=sharing)

[Formulario](https://docs.google.com/forms/d/1UVN8GA3O2PPTtuRFPoefqwisMwHbMCf8ZHXJBwCDoGA/edit#responses)


[Documento](https://docs.google.com/document/d/10gbmwB8PMgyYcvFUfvzSXLx5FZgxqEfsDW38Ct6FVGk/edit?usp=sharing)


[Diagrama](https://drive.google.com/file/d/1bpK2twg3HgfSjX1Cw_TEQE7kuJ5sVr37/view?usp=sharing)
---

**© 2025 – Equipo de desarrollo “New Style”**
