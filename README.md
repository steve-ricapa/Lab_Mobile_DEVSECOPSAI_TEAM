# Prueba Técnica: React Native Mobile ChatGPT 🚀

## Descripción 📝

*Práctica diseñada y proporcionada por ****TxDxSecure****.* Esta prueba técnica está diseñada para evaluar tus habilidades en:

- 📱 Desarrollo móvil con **React Native** (preferentemente Expo).
- 🔄 Gestión de estado con **Hooks** y **Functional Components**.
- 🌐 Consumo de APIs externas usando **Axios**.
- 🎨 Diseño básico de interfaces móviles y manejo de errores.

El objetivo es crear una aplicación móvil de chat con el modelo **ChatGPT** de OpenAI. Para autenticarte, deberás introducir tu **OpenAI API Key** en la pantalla de inicio.

---

## Requisitos mínimos ✅

1. 📥 **Pantalla de Login / API Key**:

   - 🔑 Campo de texto para ingresar la **OpenAI API Key**.
   - 🔄 Botón “Entrar” que valide que el campo no esté vacío.
   - 💾 Guardar la clave en memoria (React Context, estado elevado o similar).

2. 💬 **Pantalla de Chat**:

   - 🗒️ Lista de mensajes (FlatList o equivalente).
   - 💭 Componentes de “burbuja” diferenciando mensajes de usuario y de ChatGPT.
   - ✍️ TextInput y botón “Enviar”.
   - 🚀 Al enviar un mensaje:
     - ⏳ Mostrar indicador de carga.
     - 🔗 Llamar a la API de OpenAI **Chat Completions** con Axios:
       ```js
       import axios from 'axios';

       const response = await axios.post(
         'https://api.openai.com/v1/chat/completions',
         {
           model: 'gpt-4',
           messages: [
             { role: 'system', content: 'You are a helpful assistant.' },
             ...chatHistory,
             { role: 'user', content: userInput },
           ],
         },
         {
           headers: {
             'Content-Type': 'application/json',
             Authorization: `Bearer ${openAiApiKey}`,
           },
         }
       );
       const botReply = response.data.choices[0].message.content;
       ```
     - ➕ Agregar la respuesta de ChatGPT al historial.

3. ⚠️ **Manejo de errores**:

   - 🚨 Mostrar un **Toast** o alerta si la API Key es inválida o hay error de red (capturando `error.response` de Axios).
   - 🔙 Permitir regresar a la pantalla de Login.

4. ✨ **Estilo y UX**:

   - 🎨 Diseño limpio y legible.
   - 📱 Compatibilidad en iOS y Android.
   - ⏳ Indicador de envío / carga.

5. 📦 **Componentes UI**:

   - Usa **React Native Paper** para los componentes visuales.

6. 🧭 **Navegación**:

   - Implementa un React Navigator de tu elección (por ejemplo, **React Navigation**) para gestionar las pantallas.

7. 🌳 **Control de versiones**:

   - Uso de **Git** para manejo de versiones.
   - Commits claros y descriptivos.
   - Flujo de trabajo ordenado en el repositorio (branching básico).

---

## Bonus (puntos extra) 🌟

- 💾 Persistir la API Key y el historial en **AsyncStorage**.
- 🌀 Implementar **streaming** de respuestas (`stream: true`) para mostrar texto carácter a carácter.
- 🌙 Soporte de **Dark Mode** o theming dinámico.
- 🧪 Pruebas con **Jest** y **React Native Testing Library**.
- 🛡️ Integración de **autenticación biométrica** (Face ID o huella) para acceso rápido y seguro.

---

## Instrucciones de instalación y ejecución 🔧

1. 📥 Clonar el repositorio:

   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd <NOMBRE_DEL_PROYECTO>
   ```

2. ⚙️ Instalar dependencias:

   ```bash
   npm install
   # o
   yarn install
   ```

3. ▶️ Iniciar la app:

   ```bash
   npm run start
   # o
   expo start
   ```

4. 📱 Escanear el código QR con **Expo Go** (iOS/Android) o usar un emulador.

---

## Estructura de carpetas sugerida 📂

```plaintext
src/
├── components/       # 📦 Burbuja de chat, Loader, etc.
├── contexts/         # 🔗 React Context para la API Key y chatHistory
├── screens/          # 🖥️ LoginScreen.js, ChatScreen.js
├── services/         # 🌐 axiosInstance.js
├── utils/            # 🛠️ helpers y validaciones
└── App.js            # 🚀 Punto de entrada
```

---

## Criterios de evaluación 🏆

| Apartado                             | Descripción                                                                             | Ponderación (%) |
| ------------------------------------ | --------------------------------------------------------------------------------------- | --------------- |
| **Funcionalidad 🔥**                 | Login con API Key y chat básico sin errores/crasheos. Manejo de carga y errores.        | 40              |
| **Calidad de Código 🧹**             | Estructura modular, nombres claros, uso apropiado de Hooks y Context.                   | 15              |
| **UI (Interfaz) 🎨**                 | Componentes bien diseñados, estilos coherentes (spacing, tipografía).                   | 15              |
| **UX (Experiencia) 🚀**              | Navegación fluida, indicadores de carga/errores, feedback inmediato.                    | 15              |
| **Rendimiento ⚡**                    | Listado optimizado con FlatList y keys, respuestas sin retrasos innecesarios.           | 5               |
| **Persistencia & Estado 💾 (Bonus)** | Uso de AsyncStorage para guardar API Key e historial, restauración del estado.          | 5               |
| **Testing & Calidad ✅ (Bonus)**      | Tests unitarios o de integración básicos (Jest / RN Testing Library). Cobertura mínima. | 5               |

¡Buena suerte y esperamos ver tu mejor versión de desarrollador móvil! 🎉

