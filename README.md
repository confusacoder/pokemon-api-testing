# ⚡️ Pokémon API de Pruebas (Generación I Mock)

## 📌 Propósito del Proyecto

Esta es una **API de prueba (Mock API) basada en JSON Server** que simula una Pokédex simple para la Generación I. Contiene datos detallados de los **151 Pokémon originales**.

Es una herramienta ideal para:
* **Desarrollo Frontend:** Permite probar la integración y el manejo de datos asíncronos en aplicaciones cliente.
* **Testing y QA:** Excelente para practicar peticiones HTTP (CRUD), filtros y validación de respuestas con herramientas como Postman o Insomnia.

## 🛠️ Requisitos e Instalación

Para ejecutar la API en tu máquina local:

### 1. Requisitos
* **Node.js** (v16+ recomendado)
* **npm** (Gestor de paquetes de Node)
* Un cliente HTTP (Postman, Insomnia o cURL).

### 2. Pasos para Iniciar

1.  **Clonar el repositorio:**
    ```bash
    git clone [URL_DE_TU_REPOSITORIO]
    cd pokemon-api-testing
    ```

2.  **Instalar el servidor de prueba:**
    ```bash
    npm install
    ```

3.  **Iniciar la API (Modo Watch):**
    ```bash
    npm run start:api
    ```

El servidor estará activo y funcionando en **`http://localhost:3000`**. Los cambios de `POST`, `PUT` y `DELETE` se guardarán en el archivo `db.json` localmente.

---

## 2. Guía de Endpoints (Rutas de la API)

La API expone una única colección principal: `/pokemons`.

### A. Operaciones CRUD en `/pokemons`

| Método | Endpoint de Ejemplo | Descripción |
| :--- | :--- | :--- |
| **GET** | `/pokemons` | **Leer:** Obtiene la lista completa de los 151 Pokémon. |
| **GET** | `/pokemons/25` | **Leer:** Obtiene los detalles de Pikachu (ID 25). |
| **POST** | `/pokemons` | **Crear:** Añade un nuevo Pokémon (requiere JSON en el Body). Respuesta: **201 Created**. |
| **PATCH** | `/pokemons/4` | **Actualizar Parcial:** Modifica solo el `hp` de Charmander (ID 4) (envía solo el campo modificado en el Body). |
| **PUT** | `/pokemons/4` | **Reemplazar:** Reemplaza **completamente** la entrada de Charmander con un nuevo objeto (simula una evolución). |
| **DELETE**| `/pokemons/129` | **Eliminar:** Borra a Magikarp (ID 129) de la base de datos de prueba. |

### B. Ejemplos de Filtros Avanzados (Query Parameters)

Utiliza estos filtros para búsquedas y pruebas más específicas:

| Propósito | Método | URL de Ejemplo |
| :--- | :--- | :--- |
| **Filtro por Tipo** | `GET` | `/pokemons?tipo=Fuego` |
| **Filtrar por Ataque Mínimo** | `GET` | `/pokemons?ataque_gte=100` |
| **Filtrar Múltiples Criterios** | `GET` | `/pokemons?tipo=Eléctrico&hp_lte=50` |
| **Ordenar (Ataque)** | `GET` | `/pokemons?_sort=ataque&_order=desc` |
| **Paginación (Límite y Salto)** | `GET` | `/pokemons?_limit=10&_page=2` |

---

## 3. Archivos del Repositorio

| Archivo | Contenido | Propósito |
| :--- | :--- | :--- |
| **`db.json`** | Datos de los 151 Pokémon de Generación I. | Es la "base de datos" del Mock API. |
| **`package.json`** | Dependencia de `json-server` y el script de inicio. | Define las dependencias del proyecto. |
| **`.gitignore`** | Lista de archivos a ignorar (como `/node_modules`). | Mantiene el repositorio limpio y liviano. |

## 🌟 Licencia y Colaboración

### Licencia
Este proyecto está bajo la **Licencia MIT**. Siéntete libre de usar el código y los datos de prueba en tus proyectos.

### Contribución
¡Si deseas mejorar la API, corregir datos o añadir funcionalidades de testing, eres bienvenido! Utiliza el flujo de **Fork -> Branch -> Pull Request**.