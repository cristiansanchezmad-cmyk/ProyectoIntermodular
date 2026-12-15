# Cómo funciona OpenAI Codex por debajo

Básicamente, **Codex** es el motor que hace que herramientas como GitHub Copilot o el propio ChatGPT te escriban código cuando se lo pides. No es magia, es un modelo de lenguaje (basado en GPT-3, pero vitaminado para programar) que ha sido entrenado específicamente con toneladas de código real.

Aquí va un resumen rápido de cómo funciona la movida por dentro:

### 1. El entrenamiento (De dónde saca la info)
A diferencia de un modelo normal que lee libros, noticias o Wikipedia, a Codex le metieron gigas y gigas de repositorios públicos de GitHub (Python, Java, JS, C#, etc.). 
- **¿Qué aprende?** No solo aprende la sintaxis (dónde va un punto y coma o cómo se declara un `ArrayList`), sino patrones de lógica. Sabe qué suele venir después de abrir un `try-catch` o cómo se estructura una petición `fetch` típica.

### 2. Tokenización (Cómo lee el código)
El modelo no lee letras ni palabras como nosotros, lee **tokens** (trozos de texto). 
- Lo guay de Codex es que su tokenizador está optimizado para programación. Por ejemplo, en un modelo normal, cuatro espacios de tabulación serían 4 tokens distintos, gastando memoria a lo tonto. Codex agrupa las tabulaciones y palabras clave frecuentes en un solo token, lo que le permite entender bloques de código mucho más largos de golpe.

### 3. Predicción probabilística (El autocompletado definitivo)
Cuando tú le pones un comentario tipo `// función para conectar a la base de datos en MySQL`, Codex hace lo siguiente:
1. Analiza el **contexto** (los archivos que tienes abiertos, tus imports, los nombres de tus variables).
2. Calcula estadísticamente cuál es el siguiente token más probable que debería ir ahí para resolver lo que pides.
3. Va generando código token a token a toda velocidad hasta que decide que la función ya está terminada.

### 4. Lo bueno y lo malo (La realidad del día a día)
- **Lo bueno:** Para picar código repetitivo (CRUDs, regex, consultas SQL básicas o pasar un JSON a una clase) te ahorra la vida. Entiende muy bien la intención de lo que quieres hacer si le das buen contexto.
- **Lo malo (Alucinaciones):** Como funciona por probabilidad y no "compila" el código en su cabeza antes de dártelo, a veces se inventa librerías que no existen, usa métodos deprecados o te mete un fallo de seguridad si no te fijas. Siempre hay que revisar lo que escupe.

### 5. Mi experiencia real en las prácticas (y la moraleja)
Ahora mismo estoy haciendo las prácticas en una empresa que se llama **Las Reinas del Biberón** y ahí es donde te das cuenta de cómo va esto en el mundo real. Aunque Codex te pueda sacar el trabajo súper rápido y parezca que te lo hace todo, tienes que saber perfectamente qué está haciendo cada línea que te genera.

- **La moraleja:** No puedes dedicarte a copiar y pegar todo lo que te suelta la IA sin mirarlo. Si luego algo peta en producción o tu tutor te pregunta cómo funciona una parte del proyecto, tienes que saber defenderlo y arreglarlo tú. Codex es un copiloto brutal para ir más rápido, pero el que lleva el volante (y el que se come el marrón si falla) sigues siendo tú.
