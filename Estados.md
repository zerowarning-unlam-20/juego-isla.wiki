Estados que un jugador y entidad pueden tener en el transcurso de un juego, los disponibles son 4: 2 del jugador (Normal & Lost), uno del npc (NPCNormal) y un último que tienen en común(Dead). 

## State
Interfaz que contiene todos los métodos en común entre todos los estados de una entidad.
## Dead
Estado en el que ni un jugador ni un NPC pueden interactuar entre sí. Solamente tienen un mensaje para decir que están muertos.
## Lost
La entidad que esté perdida podrá hacer cualquier cosa menos cambiar de ubicación y saber en que ubicación está.
## Normal
Puede hacer lo que quiera dentro del marco de la interfaz.
## NPCNormal
Limitaciones para el npc, hay métodos que no utiliza y otros que se implementan de manera distinta.

# Métodos
Estos métodos se aplican ya sabiendo cual es el estado del parámetro de antemano gracias a la interfaz ActionCommand. Por la cantidad de parámetros pueden haber tres estados, que lo recibido sea nulo, parcialmente nulo o completo. A partir de ahora se hablará nombrando las clases con su nombre original del juego.
## Open
```
public boolean open(GameObject object);
```
Este método actualmente recibe gameObjects de tipo Access, realizara un Access.open(item) y segun el retorno se enviará un mensaje al gameManager.
## Unlock
```
public boolean unlock(GameObject toUnlock, Item key);
```
Como open, unlock trabajará con los items que sean de tipo Unlockable. como segundo parámetro recibirá únicamente un ítem que sea de tipo llave. 
## Look
```
public boolean look(GameObject object);
```
Mientras que sea un objeto válido siempre se va a poder ver.
## Go to
```
public boolean goTo(Location location);
```
Mientras que la ubicación sea válida y se encuentre en character.getLocation().getAccesses().get(location.name.toLower()) Siempre va a funcionar, a menos que el acceso se encuentre bloqueado.
Como las ubicaciones son fijas, el jugador llamará a game para conseguir la ubicación deseada y se verificará que sea valida al momento de pedir un Access.
_Hay un hashMap de access cuyo string es el nombre de la ubicación a la que se dirige_
## Grab
```
public boolean grab(Item item, Item content);
```
El primer parámetro es al que se le presta atención por ahora.
Ejemplo: Quiero agarrar agua de una catarata. Después de pasar por ActionCommand va a llegar un Item catarata como parámetro. Pero no sólo llega catarata, también llega el Item agua para aclarar que esa catarata es un dispenser de items (Mas específico, una Source).
## Drink
```
public State drink(Item item);
```
Por ahora solo saca el contenido de un Container (anteriormente llamado SingleContainer, F por Container original).
Recibe un Container como parámetro y lo consume.
## Give
```
public boolean give(Item item, GameObject gameObject);
```
Todavía no le dimos uso a esto, pero bueno, ya va a tener, algún día jajajaj.
## Look around
```
public boolean lookAround();
```
Ver alrededor es como lo descrito arriba, hace un barrido de todas las entidades que puede. De algunas saca detalles y de otras no.
## Look inventory
```
public boolean lookInventory();
```
Idem lookAround, nada mas que con el inventario.
## Hit
```
public boolean hit(Item item, GameObject gameObject);
```
Golpear, se puede golpear a lo que quieras que mientras sea golpeable va a funcionar. Le envias un objeto de tipo Attack a la entidad que lo reciba. Attack tiene como propiedades el tipo de ataque, valor del daño y de quien viene.
>## Tipo de daño
>* Blunt (Bate de beisbol?) 
>* Hack (Ponele que hacha)
>* Slash (Ponele que espada)
>* Shot (Una pistola)
## Heal
```
public void heal(Double points);
```
Todavia no se aplicó, por las dudas quedó.
## Attack
```
public boolean attack(Weapon weapon, GameObject target);
```
Como dicen los parámetros se necesitan un arma y un objetivo, si el objetivo o el arma no son válidos no se hace nada. Si el objetivo no se puede golpear tampoco lo hará.
## Recieve attack
```
public State recieveAttack(Attack attack);
```
Se recibe un objeto ataque que tiene daño, de donde proviene y el tipo de daño.
## Talk
Enviar mensajes(Muy probablemente de una palabra, no lo necesitábamos para el juego original pero quedaba copado).
```
public boolean talk(Entity other, String message);
```
## Listen
Es un método para recibir los mensajes de talk. En el caso del NPC va a responder con algun mensaje predefinido en el HashMap<String,String> chat
```
public boolean listen(Entity other, String message);
```
## Use
Es eso, usar un ítem. Todo Item que sea usable va a poder aplicar esto. Hay un efecto de resultado dependiendo del ítem.
```
public boolean use(Item item);
```
## Read
Para leer un libro o algo que tenga esa propiedad hay que estar en una location que tenga el parámetro visible en verdadero.
```
public boolean read(Item item);
```
## Create
Todavía no fue utilizado, y no se ve de mucha utilidad.
```
public boolean create(Item item);
```
## Inspect
Sirve para planos y cajas, caso de blueprint para crear algo y caja para recibir todo lo que haya dentro.
```
public boolean inspect(Item item);
```
## Look state
Un acceso directo a ver como está el jugador, hace un get de estado y vida.
```
public void lookState();
```