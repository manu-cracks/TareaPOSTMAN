# Pruebas de API Ecommerce con Postman

Repositorio correspondiente a la práctica del curso **IS-489: Pruebas y Aseguramiento de Calidad de Software** — Escuela Profesional de Ingeniería de Sistemas, Universidad Nacional de San Cristóbal de Huamanga (UNSCH).

## Descripción

Este trabajo consiste en el análisis de la documentación de la [API Ecommerce de Devs API Hub](https://devsapihub.com/docs/api-ecommerce) y la ejecución de pruebas funcionales a sus endpoints utilizando **Postman**. Se evaluaron las operaciones CRUD del catálogo de productos (listar, obtener por ID, filtrar por estilo, crear, actualizar y eliminar), registrando para cada una la URL, el método HTTP, los parámetros enviados, el código de estado recibido y la respuesta obtenida.

## Informe completo

El informe monográfico con el detalle de cada prueba, sus evidencias (capturas de Postman) y las conclusiones se encuentra disponible en Google Drive:

📄 **[Ver informe completo](https://drive.google.com/file/d/1NhmeD42w7_JvJzq0DWnXcFoT5TJsmmMn/view?usp=sharing)**

## Endpoints evaluados

| Endpoint | Método | Ruta |
|---|---|---|
| Listar productos | GET | `/api-ecommerce` |
| Obtener producto por ID | GET | `/api-ecommerce/product/:id` |
| Filtrar productos por estilo | GET | `/api-ecommerce/style/:style` |
| Crear producto | POST | `/api-ecommerce/product` |
| Actualizar producto | PUT | `/api-ecommerce/product/:id` |
| Eliminar producto | DELETE | `/api-ecommerce/product/:id` |

## Herramientas utilizadas

- [Postman](https://www.postman.com/)
- [API Ecommerce - Devs API Hub](https://devsapihub.com/docs/api-ecommerce)

## Autor

**Manuel Elias Yahve Ore Huasaja**
Curso: IS-489 — Docente: Ing. Lizbeth Jaico Quispe