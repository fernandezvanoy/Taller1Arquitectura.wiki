# Actividad 2 "Antojos EAFIT"

Al analizar y observar la página web **"Antojos EAFIT"** creada en la materia de Proyecto 1, se pueden mencionar distintos aspectos a mejorar y otros destacables siguiendo los parámetros de calidad vistos en clase.  

El proyecto consta de **4 aplicaciones principales**, en las que se dividen las funciones de la página:  
- `cuentas`  
- `guía`  
- `negocios`  
- `RegistroEmprendedores`

---

## 1. Cuentas
La aplicación **cuentas** gestiona el registro y autenticación de usuarios de forma funcional y segura.  

- **Aspectos positivos**:  
  - Formularios claros.  
  - Contraseñas hasheadas.  

- **Aspectos a mejorar**:  
  - Accesibilidad.  
  - Validación de contraseñas.  
  - Manejo de errores.  
  - Mejorar el `serializer`, ya que actualmente expone la contraseña.  

> Todo esto contribuiría a mejorar la **usabilidad, seguridad y compatibilidad** de la aplicación.

---

## 2. Guía
La aplicación **guía** es la más sencilla del proyecto, ya que solo muestra una sección informativa básica.  

- **Aspectos a mejorar**:  
  - Crear una guía detallada para los usuarios, explicando claramente el funcionamiento de la página.  

Esto incrementaría la **usabilidad** de forma significativa.

---

## 3. Negocios
La aplicación **negocios** gestiona y muestra información sobre categorías, productos y emprendedores.  

- **Funciones principales**:  
  - Navegar por el catálogo completo de productos.  
  - Consultar detalles de un producto específico.  
  - Ver la información de cada emprendedor.  
  - Filtrar productos por categoría.  

- **Aspectos destacables**:  
  - Uso de un **proxy model** para reutilizar el modelo `Product` de la app *RegistroEmprendedores*, evitando duplicación de tablas y garantizando consistencia de datos.  
  - Buena **compatibilidad y mantenibilidad**, con vistas y modelos organizados de forma clara y escalable.  
  - Alta **usabilidad**, gracias a las rutas bien definidas.  

- **Aspectos a mejorar**:  
  - **Rendimiento**: optimizar consultas con más uso de `select_related` o `prefetch_related`.  
  - **Seguridad**: reforzar validación de entradas para prevenir abusos en los filtros.  

---

## 4. RegistroEmprendedores
La aplicación **RegistroEmprendedores** es la principal en cuanto a la gestión de emprendimientos.  

- **Funciones principales**:  
  - Registrar negocios y añadir productos.  
  - Administrar emprendimientos de forma sencilla.  
  - Formularios personalizados para emprendedores y productos.  
  - Uso de **Cloudinary** para una presentación visual atractiva.  
  - Funcionalidades completas de **CRUD** (crear, listar, editar y eliminar).  

- **Aspectos positivos**:  
  - Garantiza mantenibilidad y escalabilidad.  

- **Aspectos a mejorar**:  
  - **Seguridad**:  
    - Validación más estricta en categorías.  
    - Control de permisos (actualmente cualquier usuario puede crear, editar o eliminar cualquier emprendimiento o producto).  

---

## Análisis General
En términos generales, lo más notorio es la necesidad de mejorar en:  

- **Compatibilidad**:  
  - La página es responsiva solo en algunos aspectos, funcionando principalmente en computadores.  
  - Dado que el público objetivo son estudiantes universitarios, la falta de soporte completo para dispositivos móviles es un gran problema.  

- **Seguridad**:  
  - La página no es totalmente funcional, ya que los emprendimientos no están vinculados a los usuarios en la base de datos.  
  - Esto es **crítico** para evitar que un usuario edite negocios ajenos.  

---
