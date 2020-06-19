### Tools
Esta sección tendra enumeradores, herramientas de entrada y salida y alguna que otra clase que tal vez no entraba en otros paquetes.

#### DamageType
Enumerador con los tipos de daño que puede causar algun evnto.
#### GameObjectDeserializer
Deserializador de JSON, permite que se descarguen los elementos de un juego correctamente.(Ampliar)
#### Gender
Género, aplicado por requerimiento en el idioma español. Este tendrá los valores que le sean compatible al objeto utilizado. Por ejemplo:
Género femenino
- La
- Una
- terminación a

#### IdManager
Sólamente un contador que tiene utilidad en ejecuciones de pruebas internas, en lo externo se le deberá asignar numeros manualmente (JSON)
#### ItemDeserializer
Deserializador de JSON, permite que se descarguen los elementos de un juego correctamente.(Ampliar)
#### ItemType
Tipo de item que esté en el mundo. Puede ser que el item utilizado no corresponda a una herencia en particular y se necesita sólamente como llave, entonces por ejemplo se puede decir que ese item (base) es de tipo llave.
#### MessageType
El tipo de mensaje es algo que se utiliza sólamente en gameManager para enviar y recibir mensajes dentro del juego. Estos harán que se escriba de distintas maneras los mismos.
#### NPCType
El tipo de npc está relacionado a cómo actuará ante un ataque una entidad:
- Agresivo
- Pasivo
- In (Algo...No me acuerdo el nombre pero que no hacia nada tampoco)

#### ObjectType
Tipo de objeto es algo muy util para el uso de JSON, cuando se lee cada elemento del archivo del mapa cada uno tiene un atributo, el cual corresponderá a una clase determinada. Con esto se podrán instanciar clases sin ningún problema.

#### WordBuilder
Carga del mapa o lista de verbos a utilizar por el jugador
#### WorldLoader
Carga del mapa del juego, incluídos NPCs y jugador.