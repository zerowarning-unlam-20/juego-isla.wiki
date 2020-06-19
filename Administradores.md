# Manager
Contendrá el manejo del juego y administración de datos y entren y salgan del mismo. También tendrá un manejador de palabras similares para dar comandos al jugador.

## Game
Contiene todas las ubicaciones y los datos del jugador para el mapa que se haya cargado. Al cargar el mapa o "juego" esta clase vinculará las ubicaciones con sus respectivos accesos por como vienen de la fuente en formato json.

## GameManager
Centro de control del juego, de aquí se recibiran mensajes para el jugador y se recibirán los mensajes con respecto a las distintas entidades del juego. Tiene un historial de mensajes recibidos y los mensajes se separarán en tres tipos: Historia, evento y personaje.

## WordManager
Básicamente es una lista de verbos vinculados al sinónimo correspondiente, para hacer más facil la búsqueda de comandos del jugador. 
