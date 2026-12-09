**¿Qué le pregunté a la IA?**

1. ## ¿Cómo puedo hacer la parte de preguntas? ya que no sé cómo hacer que cuando uno le da click al '+' se despliegue la respuesta. ##

La IA me habló de 2 etiquetas: <details> y <summary>. Me dio un ejemplo de cómo usarlas y yo seguí el ejemplo. 


2. ## ¿Cómo descargo los íconos para ponerlos en la sección de servicios" ##

La IA me dijo que tenía que entra a la página "Lucide Icons" y me dio una serie de instruccciones que adjuntaré a continuación: 
'
1. Entra a Lucide Icons.
2. Busca un ícono, por ejemplo chart o message-circle.
3. Selecciónalo y pulsa Download SVG.
4. Guarda el archivo en tu proyecto, por ejemplo: assets/icons/analytics.svg. Si no existe la carpeta icons, créala dentro de assets.
5. En el HTML, úsalo así: <img src="./assets/icons/analytics.svg" alt="" class="icono">
 '

3. ## Preguntas pequeñas: ##

**- "cómo modifico un commit que no he pusheado?"**

'git commit --amend -m "Nuevo mensaje" '

**- "y cómo le doy una alinación al texto para que empiece como desde el mismo lugar? en los 3 servicios"**

Y con esa pregunta me explicó la siguientre selección, que es para seleccionar los <div> que son HIJOS DIRECTOS del elemento con la clase "servicios": 

.servicios > div {
text-align: left;
} 

4. ## "necesito reducir el tamaño de la imagen que acabo de agregar, qué me recomiendas? darle un tamaño fijo? es que luego, al final, debo hacer todo responsive" ##

' Te recomiendo limitar el ancho máximo en vez de fijar un tamaño que no pueda adaptarse. En tu HTML la imagen tiene id="personaProgramando", así que en styles.css puedes usar:

#personaProgramando {
    display: block;
    width: 100%;
    max-width: 400px;
    height: auto;
} ' 

me enseñó las propiedades:
display: block -> tratar a la imagen como un bloque 

width: 100% -> ocupe el 100% del tamaño del contenedor

max-width: 400px -> que no supere bajo ningún contexto este tamaño

height: auto -> altura acorde con el ancho, para que la imagen no se deforme

5. ## Tengo pensado en perdirle ayuda con el carrusel y con el responsive (Funcionalidades en proceso) ##


**¿La IA me dio respondió algo incorrecto?**
Realmente no, lo que sucedió es que se excedía un poco y me arrojaba cosas un más "complejas" que yo no entendía del todo. Sin embargo, fuera de eso, me ayudó mucho a complementar mi código. 
