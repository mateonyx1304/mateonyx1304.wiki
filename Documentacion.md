---

## 📚 Documentación del Proyecto

### ▶️ Instalación y ejecución

1. Clonar el repositorio:

git clone https://github.com/mateonyx1304/mokepon-terminado

2. Acceder al proyecto:

cd mokepon-terminado/


3. Abrir el archivo en el navegador:

index.html


No requiere instalación de dependencias ni servidor.

---

### 🎮 Uso del Proyecto

1. Seleccionar una mascota  
2. Presionar el botón **Seleccionar**  
3. Visualizar el mapa del juego  
4. Elegir ataques disponibles  
5. Observar el resultado del combate  
6. Reiniciar el juego si se desea  

---

### ⚙️ Lógica Principal

- La selección de mascota define los ataques disponibles  
- Los ataques se almacenan en arrays para jugador y enemigo  
- El enemigo genera ataques de forma aleatoria  
- Se comparan los ataques en orden para determinar el resultado  
- Se contabilizan victorias y se muestra el resultado final  

---

### 🧩 Estructura del Código

**Funciones principales:**

- `iniciarJuego()` → inicializa la aplicación  
- `seleccionarMascotaJugador()` → gestiona la selección del usuario  
- `extraerAtaques()` → obtiene los ataques del personaje  
- `mostrarAtaques()` → renderiza los ataques en pantalla  
- `secuenciaAtaque()` → maneja la interacción del usuario  
- `ataqueAleatorioEnemigo()` → genera ataques del enemigo  
- `combate()` → lógica de comparación de ataques  
- `revisarVictorias()` → determina el resultado final  

---

### 🐞 Posibles Problemas y Soluciones

**El mapa aparece antes de seleccionar mascota**  
→ Verificar uso correcto de `style.display` y orden de ejecución  

**Se puede avanzar sin seleccionar mascota**  
→ Validar selección antes de cambiar de pantalla (`return`)  

**Elementos no se ocultan correctamente**  
→ Confirmar IDs correctos en HTML y uso de `display`  

---

### 🔧 Requisitos

- Navegador web moderno (Chrome, Edge, Firefox)  
- Conexión local (no requiere internet para ejecución)  

---

### 📌 Notas

Este proyecto está orientado a reforzar fundamentos de JavaScript, manipulación del DOM y lógica de programación aplicada a un entorno interactivo.