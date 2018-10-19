GoS  es un juego side scroller que es basicamente una caballero medieval montado en un grifo que se puede mover hacia cualquier direccion pero el escenario como los enmigos se mueven hacia la izquierda.Tambien el  grifo puede atacar a los enemigos para defenderse.Los enemigos cuentan con las siguientes caracteristicas:
* Nombre generado aleatoriamente.
* Velocidad de recarga de fuego (de 1 a 100)
* Edad (de 1 a 1000 años). No hay dos dragones con la misma edad por oleada.
* Resistencia (de 1 a 3): indica que tantos dispararon soportan antes de morir.
* Clase: comandante (solo 1 por oleada), capitanes (tienen grupos de dragones y capitanes
bajo su control) e infantería.
* Padre. Cada dragón tiene un padre (menos el primer dragon). Esto se asigna aleatoriamente
a la hora de crearlo. Un dragón no puede ser el padre de más de dos dragones. 

***

Los enemigos atacan en oleadas que se adaptan cuando uno de sus miembros son eliminados segun sean ordenandos mediante los siguientes metodos:
* Inicialmente aparecen en completo desorden, en un layout similar al de space invaders, pero
a lo interno no tienen ningún orden.
* Selection sort según edad (aleatoriamente de menor a mayor o viceversa).
* Insertion sort por velocidad (aleatoriamente de menor a mayor o viceversa).
* Quick Sort por edad (aleatoriamente de menor a mayor o viceversa).
* Arbol binario por familias. Visualmente se debe ver la alineación de los dragones como un
árbol. Si el padre de uno o más dragones mueren, se les busca un reemplazo.
* Árbol AVL por edades.
Como ultimo punto el juego funciona mediante internet 