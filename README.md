# Ejercicio Inngest

## 1. Introducción

En esta actividad, se tiene como objetivo implementar Inngest a una API ya desarrollada. En este caso se ha escogido una API que simula el funcionamiento de un restaurante y cada vez que se ocupa una mesa, se envía una notificación a un bot de Telegram.

## 2. Proceso

### 2.1 Crear el bot de Telegram

El primer paso es dirigirse a **Telegram** y abrir una conversación con **@BotFather**. Una vez en el chat, se debe enviar el comando **"/newbot"** y seguir los pasos que se indican en el chat para crear un nuevo bot. Al finalizar, nos dará un **token** que será necesario para poder interactuar con el bot (no lo muestro a propósito).

![Primera Imagen](./DOCUMENTACIÓN/images/2.png)

Una vez recuperado el token, se debe de recuperar el ID del chat y para ello se debe de enviar un mensaje al bot y luego hacer una petición a la siguiente URL:

**https://api.telegram.org/bot[TOKEN]/getUpdates**

![Segunda Imagen](./DOCUMENTACIÓN/images/4.png)

### 2.2 Instalar dependencias

Para la API se han instalado las siguientes dependencias (aparte de las que ya estaban instaladas):

* **dotenv**: Para gestionar variables de entorno.
* **inngest**: Gestión de eventos.
* **inngest-cli**: Para ejecutar Inngest en local.
* **telegraf**: Para interactuar con el bot de Telegram.
* **concurrently**: Para ejecutar múltiples comandos al mismo tiempo y en la misma terminal.

![Tercera Imagen](./DOCUMENTACIÓN/images/3.png)

### 2.3 Configurar variables de entorno

En el archivo **.env** se deben de configurar la siguientes variables de entorno:

**TELEGRAM_TOKEN**: Token del bot de Telegram.
**CHAT_ID**: ID del chat del bot de Telegram.

### 2.4 Implementación de Inngest

El primer paso es importar los nuevos módulos al principio del archivo **index.js**:

![Cuarta Imagen](./DOCUMENTACIÓN/images/5.png)

EL siguiente paso es crear las instancias de Inngest y Telegraf:

![Quinta Imagen](./DOCUMENTACIÓN/images/6.png)

Una vez creadas las dos instancias, se debe crear el método que se encargará de enviar la notificación a Telegram cuando una mesa se ocupe:

![Sexta Imagen](./DOCUMENTACIÓN/images/7.png)

Ya creado el método, se debe de crear el endpoint de Inngest para que Inngest detecte los eventos:

![Séptima Imagen](./DOCUMENTACIÓN/images/8.png)

Por último, se debe añadir el disparador del evento en el endpoint que se encarga de ocupar una mesa:

![Octava Imagen](./DOCUMENTACIÓN/images/9.png)

### 2.5 Ejecución y Prueba

Para ejecutar la API y Inngest en local, se debe ejecutar el siguiente comando:

**npm run dev** (configurado en el archivo **package.json**)

![Novena Imagen](./DOCUMENTACIÓN/images/10.png)

Una vez ejecutado el comando, se debe acceder al servidor de desarrollo de Inngest y en la sección **Apps** ya aparece nuestra aplicación y también se comprueba que detecta la función que envía mensajes al bot de Telegram.

**http://localhost:8288**

![Décima Imagen](./DOCUMENTACIÓN/images/11.png)

A continuación, se debe de ocupar una mesa para que se envíe la notificación a Telegram.

![Décima Imagen](./DOCUMENTACIÓN/images/12.png)

Ahora se debe de comprobar que se ha enviado la notificación a Telegram.

![Décima Imagen](./DOCUMENTACIÓN/images/13.png)

Por útlimo, se debe comprobar que el evento se ha ejecutado correctamente en la sección **Events** del servidor de desarrollo de Inngest.

![Décima Imagen](./DOCUMENTACIÓN/images/14.png)

## 3. Puesta en Marcha

Para poner en marcha la API e Inngest, el primer paso el ejecutar el comando **npm install** para instalar las dependencias.

El siguiente paso es configurar el archivo **.env** con las variables de entorno mencionadas anteriormente (también se puede utilizar el archivo **.env.example** como referencia).

Por último, se debe ejecutar el comando **npm run dev** para ejecutar la API y Inngest en local.