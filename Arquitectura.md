---

## 🏗️ Arquitectura del Proyecto

El proyecto sigue una arquitectura basada en separación de responsabilidades entre estructura, estilos y lógica, permitiendo un código organizado, mantenible y escalable.

### 📂 Estructura de Carpetas

/mokepon
│
├── index.html
├── style.css
├── /js
│ └── mokepon.js
├── /assets
│ └── imágenes del juego


---

### ⚙️ Organización del Código

**HTML (index.html)**  
Define la estructura de la aplicación y las diferentes secciones del juego:
- Selección de mascota  
- Vista del mapa  
- Sección de combate  

**CSS (style.css)**  
Encargado del diseño visual:
- Layout de tarjetas  
- Estilos de botones  
- Responsive básico  

**JavaScript (mokepon.js)**  
Contiene toda la lógica del juego:
- Inicialización (`iniciarJuego`)  
- Manejo de eventos (`addEventListener`)  
- Renderizado dinámico del DOM  
- Lógica de combate  
- Gestión de estado del juego  

---

### 🔄 Flujo de la Aplicación

1. El usuario selecciona una mascota  
2. Se oculta la vista inicial y se muestra el mapa  
3. Se generan dinámicamente los ataques  
4. El usuario selecciona ataques  
5. El sistema genera ataques del enemigo  
6. Se comparan resultados y se actualiza el estado  
7. Se muestra el resultado final  

---

### 🧠 Gestión de Estado

El estado del juego se maneja mediante variables globales:

- `mascotaJugador`  
- `ataqueJugador` (array)  
- `ataqueEnemigo` (array)  
- `victoriasJugador`  
- `victoriasEnemigo`  

Esto permite controlar el flujo del juego sin necesidad de frameworks.

---

### 🎯 Enfoque de Arquitectura

- Separación por responsabilidades (HTML, CSS, JS)  
- Manipulación directa del DOM  
- Lógica centralizada en un solo archivo JS  
- Enfoque procedural con apoyo de programación orientada a objetos  

---

### 🔮 Escalabilidad

El proyecto puede evolucionar hacia una arquitectura más robusta:

- Modularización del código (ES Modules)  
- Separación en múltiples archivos JS  
- Integración con backend (Node.js)  
- Manejo de estado más estructurado  
