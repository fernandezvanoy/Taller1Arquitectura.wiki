# Sistema de Reseñas para Productos

---

## 1. Descripción de la Funcionalidad

Se implementó un **sistema de reseñas** para los productos del catálogo de **Antojos EAFIT**.  

La funcionalidad permite a los usuarios **autenticados**:

- Visualizar todas las reseñas existentes para un producto.  
- Crear nuevas reseñas indicando **calificación ** y **comentario **.   

> Esta funcionalidad mejora la interacción de los usuarios con los productos y brinda información adicional para otros clientes.

<img width="741" height="807" alt="image" src="https://github.com/user-attachments/assets/b5348b48-77f7-4ac6-a0ac-8058713a0456" />


---

## 2. Modelos

Se definieron los siguientes modelos en la app **reviews**:

- `Review` (modelo base)  
- `PositiveReview` (subclase de `Review`)  
- `NeutralReview` (subclase de `Review`)  
- `NegativeReview` (subclase de `Review`)  

Cada review está asociada a:  

- Un **usuario** (`AUTH_USER_MODEL`)  
- Un **producto** (`Product`)  

Todos los modelos heredan de `models.Model` y contienen los campos:

| Campo       | Tipo                                | Descripción                           |
|------------|------------------------------------|---------------------------------------|
| user       | ForeignKey a usuario               | Usuario que escribe la reseña         |
| product    | ForeignKey a producto              | Producto al que pertenece la reseña   |
| rating     | IntegerField                        | Calificación otorgada                  |
| comment    | TextField                           | Comentario del usuario                 |
| created_at | DateTimeField (`auto_now_add=True`) | Fecha de creación de la reseña         |

---

## 3. Patrón de Diseño Aplicado

Para la gestión de las reseñas se aplicó un **patrón de diseño de tipo Factory/Proxy**, separando la creación de las instancias según el tipo de reseña.

### factory.py
<img width="950" height="313" alt="image" src="https://github.com/user-attachments/assets/0c05e63d-1a4f-4225-8ecf-7d5973d0392f" />

### proxy.py
<img width="955" height="324" alt="image" src="https://github.com/user-attachments/assets/ec37ee85-88a7-4a80-8a94-43f6745478ed" />
