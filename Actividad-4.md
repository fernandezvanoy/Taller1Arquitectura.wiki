# Aplicación de Patrón de Diseño en Python

En esta actividad se aplicó un **Patrón Creacional: Factory Method** para gestionar el almacenamiento de imágenes de los productos, continuando con lo realizado en la actividad 3.

Antes las vistas instanciaban directamente la clase de almacenamiento `CloudinaryStorage`, lo que generaba un acoplamiento fuerte entre la capa de vistas y la implementación concreta de almacenamiento.  

Para resolverlo se eligió el patrón **Factory Method**, ya que permite centralizar la creación de objetos y delegar al *Factory* la elección de qué clase concreta usar.

---

## Implementación

1. **Archivo `factory.py`**  
   - Se creó la clase `StorageFactory`.  
   - Su función es devolver la instancia adecuada de almacenamiento a partir de la configuración en `settings.py`.
<img width="672" height="209" alt="image" src="https://github.com/user-attachments/assets/973faae9-86aa-421c-9e66-174536e505cb" />


2. **Configuración**  
   - En `settings.py` se define qué clase de almacenamiento debe usarse (ej. `CloudinaryStorage`, `LocalStorage`, `S3Storage`).  
<img width="696" height="29" alt="image" src="https://github.com/user-attachments/assets/e0190583-8504-4906-9b53-0db958f81b6c" />


3. **Uso en las vistas (`views.py`)**  
   - En lugar de instanciar directamente `CloudinaryStorage`, las vistas solicitan la instancia a través de `StorageFactory`.  
   - Esto elimina la dependencia directa con la implementación.

<img width="594" height="133" alt="image" src="https://github.com/user-attachments/assets/b73725ba-195f-48a1-8a72-76c052b96cd3" />


---

## Ventajas

- Desacopla las vistas de las implementaciones de bajo nivel.  
- Facilita el cambio o ampliación del sistema de almacenamiento (ej. `LocalStorage`, `S3Storage`) sin modificar las vistas.  
- Mejora la extensibilidad y el cumplimiento del principio de **Inversión de Dependencias**.  

---

## Conclusión

El uso del patrón **Factory Method** en Python demostró cómo un patrón creacional puede mejorar la **flexibilidad** y **mantenibilidad** del proyecto. 
