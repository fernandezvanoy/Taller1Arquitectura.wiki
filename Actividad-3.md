# Inversión de Dependencias

En esta actividad se aplicó el principio de **Inversión de Dependencias (DIP)** en el módulo de **gestión de imágenes de productos** del proyecto.  

Antes, el código dependía directamente de la librería **Cloudinary**, lo que generaba un **acoplamiento fuerte** y dificultaba reemplazar el proveedor de almacenamiento.

---

## Implementación: 
Se creo el archivo `storage.py` y se realizaron cambios en `views.py` en la aplicacion `RegistroEmprendedores` y también se hicieron cambios en el archivo `settings.py`.   

1. **Creación de la interfaz**  
   - Se creó `ImageStorageInterface`, donde se define el método genérico `upload()`.
<img width="465" height="113" alt="image" src="https://github.com/user-attachments/assets/7dfba200-a3cf-4e1d-8b78-6eccd404cc1a" />


2. **Clase de implementación**  
   - Se implementó la clase `CloudinaryStorage`, encargada de interactuar con la API de **Cloudinary**.  
<img width="655" height="139" alt="image" src="https://github.com/user-attachments/assets/4a84e15e-4f88-4d00-9023-36e59f8893f9" />


   - En el archivo `settings.py` se agregó el parámetro:  
     <img width="686" height="61" alt="image" src="https://github.com/user-attachments/assets/33de9f30-ee8f-4ced-b1f9-960bd3335dcb" />
     Esto permite especificar qué clase de almacenamiento utilizar.

3. **Uso en las vistas** (`views.py`)  
   - En lugar de importar directamente Cloudinary, se utiliza `import_string` para **cargar dinámicamente** la clase configurada.  
   - Se crea una instancia de `storage` basada en la interfaz.  
   - Ahora las vistas dependen de la **abstracción** y no de la implementación concreta.

<img width="580" height="63" alt="image" src="https://github.com/user-attachments/assets/a77f8666-cad7-4173-acde-cb4659aa24fa" />
<img width="580" height="89" alt="image" src="https://github.com/user-attachments/assets/434bcb0b-b8e5-4d0f-91b2-6a29a8e17ba0" />


---

## Beneficios del cambio

- ✅ El código queda **más flexible y desacoplado**, permitiendo cambiar el proveedor de almacenamiento sin modificar las vistas.  
- ✅ Se cumple el principio de **Inversión de Dependencias**, ya que el sistema depende de **abstracciones** y no de implementaciones específicas.  
- ✅ Se mejora la **mantenibilidad** y la **escalabilidad** del proyecto a futuro.  

---
