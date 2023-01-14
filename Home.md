Welcome to the ProyectoPruebajs wiki!<br>
</br>
<strong>Este código es un ejemplo de un temporizador con alarma. Utiliza varias variables para obtener elementos del DOM ( por ejemplo
, alarm, panel, turnOff) y configurarlos con JavaScript.
La función showCountDown() se encarga de restar un segundo al contador en pantalla cada vez que se ejecuta y comprueba
si el contador llega a cero. Si es así, se detiene el temporizador, se muestran algunos elementos en la pantalla y se detiene la alarma.
La función abort.addEventListener("click,...) se activa cuando se hace clic en el botón "abort" y detiene la alarma y el contador.
La función mute.addEventListener("click",...) se activa cuando se hace clic en el botón "mute" y activa o desactiva el sonido de la 
alarma.
En resumen, este código crea un temporizador con alarma que se activa al hacer clic en el botón "activate", cuenta hacía atrás desde 9 
segundos y muestra el tiempo restante en pantalla, tiene un botón "abort" para detener la alarma y el temporizador, y un botón "restart"
 para reiniciar el temporizador y la alarma.
También tiene un botón "mute" para silenciar la alarma.</strong>
<br><strong>
Aquí hay un resumen de lo que el código hace:</br><br>

Declara varias variables para almacenar elementos de la página como el botón "Activar", la caja que se abre y cierra, el panel de conteo regresivo y el botón de "abortar" y "detonar".</br><br>
Define una función para contar hacia atrás el tiempo restante.</br><br>
Agrega un evento de clic a la caja para abrirla y cerrarla.</br><br>
Agrega un evento de clic al botón "Activar" para activar el conteo regresivo y reproducir el sonido de alarma.</br><br>
Agrega un evento de clic al botón "Abortar" para detener el conteo regresivo y detener el sonido de alarma.</br><br>
Agrega un evento de clic al botón "Recargar" para recargar la página.</br><br>
Agrega un evento de clic al botón "Mute" para silenciar el sonido de alarma.</br><br>
En general, este código JavaScript maneja la funcionalidad de la página, como la activación del botón "Activar" y el conteo regresivo, la apertura y cierre de la caja y la acción de "abortar" y "recargar" la página. También maneja el sonido de alarma y la acción de silenciarlo. En conjunto con el código HTML y CSS, estos tres códigos crean una página web interactiva con una interfaz de usuario específica y una serie de efectos visuales y sonoros.</br></strong>