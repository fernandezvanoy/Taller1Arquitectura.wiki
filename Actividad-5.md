# Patrones Aplicados en el Proyecto

---

## Patrón 1: Vistas CRUD con Class-Based Views (CBV)

En el proyecto, las operaciones básicas de **crear, editar, listar y eliminar emprendedores y productos** estaban implementadas con **vistas basadas en funciones (FBV)**.  
Aunque esto funcionaba, generaba **código repetido**, lo que dificultaba la **mantenibilidad** a largo plazo.  

Se aplicó el patrón de **Class-Based Views (CBV)** en Django.  
Por ejemplo, una vista que eliminaba productos fue reemplazada por una clase que utiliza la lógica ya provista por Django para formularios y consultas.

### Ejemplo de Implementación

Vista antes y después (ejemplo de `DeleteView`):  
<img width="807" height="514" alt="image" src="https://github.com/user-attachments/assets/61660079-4958-4d79-9ad1-eb99f7daa0cf" />

En `urls.py` simplemente se cambió la ruta:  
<img width="889" height="54" alt="image" src="https://github.com/user-attachments/assets/fe681b25-ecb0-441b-90ff-f63a56f3afae" />

### Beneficios Obtenidos
- ✅ **Menos código repetido**: las CBV de Django ya implementan la mayor parte de la lógica CRUD.  
- ✅ **Mayor mantenibilidad**: agregar o modificar un CRUD se hace más rápido.  
- ✅ **Extensibilidad**: si se necesita lógica adicional, se puede sobrescribir un método sin reescribir toda la vista.  

### Conclusión
El uso de **Class-Based Views (CBV)** aplica un patrón de diseño propio de Django para la capa de controladores, mejorando la organización del código y facilitando la implementación de operaciones CRUD.

---

## Patrón 2: Modelo Abstracto (Normalización en Django)

En el proyecto, varios modelos (`Entrepreneur` y `Product`) necesitaban campos comunes como **`created_at`** y **`updated_at`** para llevar control de la creación y actualización de registros.  

Inicialmente, estos campos no estaban estandarizados, lo que implicaba duplicación de código en cada modelo.  
Para resolverlo, se aplicó el patrón **Abstract Base Class** de Django, creando un modelo base reutilizable llamado **`TimeStampedModel`** en `models_base.py`.

### Ejemplo de Implementación

Definición del modelo abstracto:  
<img width="580" height="194" alt="image" src="https://github.com/user-attachments/assets/650bb0f1-bf62-44c5-9e87-59289808f775" />

Modificación de `Entrepreneur` y `Product` para heredar de `TimeStampedModel`:  
<img width="1004" height="796" alt="image" src="https://github.com/user-attachments/assets/ee031a0d-a619-4bab-8ab4-50ff2259060c" />

### Beneficios Obtenidos
- **Reutilización de código**: los campos se definen una sola vez y se heredan en múltiples modelos.  
- **Normalización**: todos los modelos que lo necesiten comparten la misma estructura temporal.  
- **Escalabilidad**: si en el futuro se agregan más campos comunes, basta con definirlos en el modelo abstracto.  
- **Mantenibilidad**: el código es más limpio y sigue buenas prácticas de diseño orientado a objetos.  

### Conclusión
El uso de un **modelo abstracto en Django** es un ejemplo claro del patrón de **Normalización en la capa de Modelos**, mejorando la organización de la base de datos y simplificando la evolución del proyecto a futuro.

---
