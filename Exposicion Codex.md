# Cómo funciona OpenAI Codex por debajo

Básicamente, **Codex** es el motor y el entorno de desarrollo con IA de OpenAI que hace que herramientas como ChatGPT o las extensiones de tu editor te escriban, revisen y ejecuten código cuando se lo pides. No es magia: es un modelo de lenguaje entrenado a conciencia con toneladas de código real para entender la lógica de programación.

Aquí va un resumen rápido de cómo funciona la movida por dentro y cómo se usa en el día a día:

### 1. El entrenamiento (De dónde saca la info)
A diferencia de un chat normal que lee libros o Wikipedia, a los modelos de Codex les metieron gigas y gigas de repositorios públicos (Python, Java, JS, C#, etc.). 
- **¿Qué aprende?** No solo aprende la sintaxis (dónde va un punto y coma o cómo se declara un `ArrayList`), sino patrones de lógica. Sabe qué suele venir después de abrir un `try-catch` o cómo se monta una petición `fetch` típica.

### 2. Tokenización (Cómo lee el código)
El modelo no lee letras ni palabras como nosotros, lee **tokens** (trozos de texto). 
- Su tokenizador está optimizado para programación: agrupa tabulaciones y palabras clave frecuentes en un solo token, lo que le permite entender archivos y bloques de código mucho más largos de golpe sin gastar memoria a lo tonto.

### 3. ¿En qué lenguajes y tecnologías suele trabajar mejor?
Aunque entiende casi cualquier lenguaje, rinde muchísimo mejor en los que tienen más código público en internet:
- **El rey absoluto es Python:** Como el mundo de la IA y el backend ligero se mueve en Python, aquí va sobrado.
- **Desarrollo Web:** JavaScript, TypeScript, HTML, CSS, React, Node.js, PHP... lo clava para montar vistas o endpoints.
- **Backend y bases de datos:** Java, C#, SQL (MySQL, PostgreSQL) y XML.
- **Scripting y terminal:** Bash, PowerShell o archivos de configuración tipo Docker y YAML.

### 4. Paso a paso: ¿Qué hace si le pides un cambio en Odoo?
Para verlo claro, imagina que en las prácticas te piden: *"Añade un campo 'Fecha de caducidad del lote' en la ficha de producto de Odoo y muéstralo en la vista"*. Si usas Codex conectado a tu proyecto, hace esto por detrás:

1. **Explora el contexto del módulo:** Lee la estructura de carpetas de tu módulo custom (`models/`, `views/`, `__manifest__.py`) para ver qué versión de Odoo usas y cómo están nombradas las cosas.
2. **Toca el modelo en Python (`models/product_template.py`):** Localiza la clase que hereda de `product.template` y añade el campo nuevo (por ejemplo, `expiration_date = fields.Date(string="Fecha de caducidad")`).
3. **Actualiza la vista en XML (`views/product_views.xml`):** Busca la herencia de la vista formulario (`xpath`) y mete la etiqueta `<field name="expiration_date"/>` en el sitio lógico de la ficha.
4. **Revisa dependencias y permisos:** Comprueba si hace falta tocar el `__manifest__.py` o el archivo de seguridad (`ir.model.access.csv`) si hubiera creado un modelo nuevo.
5. **Te presenta el *diff* (los cambios):** Te enseña en verde lo que ha añadido y en rojo lo que ha quitado para que tú le des el visto bueno antes de actualizar el módulo en Odoo.

### 5. ¿Dónde se suele hacer el código con Codex?
- **En tu IDE favorito:** Como extensión dentro de editores tipo VS Code o JetBrains, viendo tus archivos abiertos en tiempo real.
- **En la terminal (Codex CLI):** Lo ejecutas directo desde la consola de tu proyecto para que lea carpetas, edite ficheros y lance tests.
- **En la app o web de ChatGPT:** Tiene su entorno de Codex pensado para delegarle tareas de programación enteras sobre un repositorio.

### 6. ¿Qué puedes hacer con Codex y para qué se usa?
- **Picado rápido y repetitivo:** Montar CRUDs, consultas SQL, validaciones con regex o pasar un JSON gigante a clases en segundos.
- **Cazar bugs y hacer refactor:** Pasarle un error que no entiendes (el típico *traceback* infinito de Odoo o Java) para que te diga dónde falla o pedirle que limpie un código espagueti.
- **Tests y documentación:** Generar pruebas unitarias o comentar funciones que dejaste a medias.
- **Entender proyectos ajenos:** Entrar a un repositorio nuevo y preguntarle qué hace cada carpeta o cómo se conectan las clases.

### 7. Lo bueno y lo malo (La realidad del día a día)
- **Lo bueno:** Te multiplica la velocidad. Entiende muy bien la intención de lo que quieres hacer si le das buen contexto.
- **Lo malo (Alucinaciones):** Como funciona por probabilidad, a veces se inventa librerías que no existen, mezcla sintaxis de una versión antigua de un framework con una nueva o te cuela algún fallo si no te fijas. Siempre hay que revisar lo que suelta.

### 8. Preguntas comunes
- **¿Me va a quitar el trabajo como programador?** No, pero un programador que sepa usarlo bien sí va a ir mucho más rápido que uno que no. Al final hace falta alguien que entienda qué pide el cliente, diseñe la arquitectura y revise que el código no rompa nada.
- **¿Es gratis?** Viene incluido dentro de los planes de ChatGPT (con límites básicos en cuentas gratuitas y más margen en planes de pago), o pagando por uso mediante API si lo conectas por tu cuenta.
- **¿Es seguro meterle el código de mi empresa?** Depende de la configuración y del plan que use la empresa (los planes de empresa no usan tu código para entrenar modelos públicos), pero nunca deberías pegar contraseñas, tokens ni claves de base de datos en claro.

### 9. Mi experiencia real en las prácticas (y conclusión)
Ahora mismo estoy haciendo las prácticas en una empresa que se llama **Las Reinas del Biberón** y ahí es donde te das cuenta de cómo va esto en el mundo real. Aunque Codex te pueda sacar el trabajo súper rápido y parezca que te lo hace todo, tienes que saber perfectamente qué está haciendo cada línea que te genera.

- **Conclusión:** No puedes dedicarte a copiar y pegar todo lo que te suelta la IA sin mirarlo. Si luego algo peta en producción, falla una herencia en XML o tu tutor te pregunta cómo funciona una parte del proyecto, tienes que saber defenderlo y arreglarlo tú. Codex es un copiloto brutal para ir más rápido, pero el que lleva el volante (y el que se come el marrón si falla) sigues siendo tú.
