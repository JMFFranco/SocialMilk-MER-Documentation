# SocialMilk-MER-Documentation

Este repositorio contiene la documentación técnica del modelo de datos para **SocialMilk**, un sistema integral de gestión ganadera con capacidades sociales y de inteligencia artificial.

## ⚙️ Descripción del Proyecto

El archivo principal `Diccionario_de_datos_SocialMilk.html` ofrece una interfaz interactiva para explorar la estructura de la base de datos. Está diseñado para facilitar la comprensión de las entidades, sus atributos, tipos de datos y las relaciones de integridad referencial del sistema.

## 📂 Estructura de Módulos

El sistema está organizado en 7 módulos funcionales:

1. 👤 **Usuarios (USERS):**  
   - Tablas: `PROFILES`, `ROLES`, `TASKS`  
   - Consolida autenticación, perfiles operativos y agenda de tareas.

2. 🐄 **Ganadería (LIVESTOCK):**  
   - Tablas: `ANIMALS`, `PRODUCTION`, `SALES`, `INVENTORY_MOVEMENTS`  
   - Registro maestro de animales, ordeños, ventas y movimientos de inventario de leche.

3. 📱 **Social (SOCIAL):**  
   - Tablas: `POSTS`, `COMMENTS`, `LIKES`, `POST_MEDIA`  
   - Sistema de publicaciones, comentarios, reacciones y archivos multimedia.

4. 🤖 **IA (AI):**  
   - Tabla: `AI_INTERACTIONS`  
   - Historial de consultas y respuestas del asistente inteligente.

5. 📦 **Insumos (SUPPLIES):**  
   - Tablas: `SUPPLIES`, `SUPPLY_INVENTORY`, `SUPPLY_MOVEMENTS`  
   - Catálogo maestro de insumos, inventarios por propietario y bitácora de movimientos.

6. 🏥 **Sanidad (HEALTH):**  
   - Tablas: `HEALTH_RECORDS`, `HEALTH_EVENTS`  
   - Historial clínico de animales y agenda de eventos sanitarios programados.

7. 🔐 **Auditoría (AUDIT):**  
   - Tabla: `AUDIT_LOG`  
   - Registro inmutable de cambios en el sistema, con snapshots de datos previos y nuevos.

## 🛠️ Características del Diccionario Interactivo

- **Filtros Dinámicos:** Visualización por módulo.  
- **Vistas Detalladas:** Descripciones, tipos de datos y claves (PK/FK).  
- **Diagrama MER Integrado:** Pestaña para visualizar el modelo gráfico actualizado.  

## 📊 Entidades Principales

- **PROFILES:** Entidad central que consolida credenciales, datos personales y rol.  
- **ANIMALS:** Registro maestro de animales del hato.  
- **PRODUCTION / SALES:** Control de ordeños y ventas de leche.  
- **SUPPLIES / SUPPLY_INVENTORY:** Gestión de insumos y stock por propietario.  
- **POSTS / COMMENTS / LIKES:** Núcleo social de la plataforma.  
- **HEALTH_RECORDS / HEALTH_EVENTS:** Historial clínico y agenda veterinaria.  
- **AUDIT_LOG:** Bitácora de auditoría con trazabilidad completa.  

## 🚀 Cómo utilizarlo

1. Clona este repositorio.  
2. Asegúrate de tener los archivos `Diccionario_de_datos_SocialMilk.html` y `Diagrama_MER_SocialMilk_V2.svg` en la misma carpeta.  
3. Abre el archivo `.html` en tu navegador para explorar el diccionario interactivo.  
