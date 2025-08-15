Descripción de nuevos endpoints
Nuevos Features (Semana 2)
✅ Type hints en todas las funciones
✅ Validación automática con Pydantic
✅ Endpoint POST para crear datos
✅ Parámetros de ruta (ejemplo: /products/{id})
✅ Búsqueda con parámetros query 


---

Ejemplo de uso de endpoint POST

**Python** con `requests`:  

```md
Ejemplo usando Python:

```python
import requests

url = "http://localhost:8000/products"
data = {
    "name": "Camiseta deportiva",
    "price": 1999,
    "available": True
}

response = requests.post(url, json=data)
print(response.json())

Reflexión
Cada cosa nueva puede mejorar la experiencia, pero también hay que cuidar que lo que ya funcionaba no se dañe.
La idea es crecer y mejorar sin perder lo bueno que ya tenemos.