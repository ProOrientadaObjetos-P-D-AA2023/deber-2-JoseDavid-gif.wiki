# PROGRAMACION ORIENTADA A OBJETOS EN PYTHON 

## Consulta teórica/práctica de POO en Python

NOMBRE: José David Caraguay Armijos

MATERIA: Programación Orientada a Objetos

FECHA: 13-05-2023








![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0a/Python.svg/1200px-Python.svg.png)






## Clases
Las clases son estructuras de datos definidas por el usuario, las cuales pueden contener variables y métodos. Las clases son como un molde para crear objetos.
 
En python al igual que en java se usa palabra reservada class para definir una clase.
 
```python
class Asignatura:
    pass    # pass permite ejecutar el codigo sin error
```
 
Usamos ___init___ para inicializar los atributos de la clase y self para hacer referencia a los atributos de la clase.
 
 
```python
class Asignatura:
    def __init__(self, nombre, nota):
        self.nombre = nombre
        self.nota = nota
```
En conclusión, las clases son una herramienta fundamental en la programación orientada a objetos en Python. Las clases permiten definir la estructura y el comportamiento de los objetos, lo que facilita la creación de jerarquías de clases complejas y la reutilización de código. Las clases en Python son flexibles y poderosas, y permiten trabajar con objetos de manera eficiente y elegante.
 
 
## Métodos
Los métodos son acciones o funciones que puede realizar un objeto. Al igual que Python ofrece una serie de funciones «built-in», también pone a nuestra disposición un conjunto de métodos ya creados. Estos métodos dependen del tipo de objeto con el que estemos trabajando. En otras palabras, los métodos son acciones o comportamientos que los objetos pueden realizar.

```python
class MiClase:
    atributo_clase = "Valor del atributo de clase"

    def metodo_clase(cls):
        print("Este es un método de clase")
        print("Valor del atributo de clase:", cls.atributo_clase)
```
aqui un ejemplo de como implementar metodos en pyton:
```python
class Saludo:
    def saludar(self, nombre):
        print(f"Hola, {nombre}!")
```
En este ejemplo, definimos una clase llamada Saludo con un método llamado saludar. Este método toma un parámetro llamado nombre y lo utiliza para imprimir un saludo personalizado. Para utilizar esta clase, podríamos crear una instancia de Saludo y llamar al método saludar:
```python
saludo = Saludo()
saludo.saludar("Juan")
```
En resumen, los métodos son una herramienta importante en la programación orientada a objetos en Python, ya que permiten encapsular la lógica de una clase en funciones que pueden ser invocadas por objetos de esa clase. Los métodos permiten definir comportamientos específicos para cada instancia de una clase, lo que hace que la programación orientada a objetos en Python sea una herramienta muy poderosa para resolver problemas complejos.

 
## Objetos
En Python, un objeto es una instancia de una clase. Una clase define un tipo de objeto y especifica los atributos y métodos que ese objeto puede tener. Cuando se crea un objeto a partir de una clase, el objeto hereda todos los atributos y métodos de la clase.

Los objetos en Python tienen dos características principales: estado y comportamiento. El estado se refiere a las propiedades o atributos del objeto, mientras que el comportamiento se refiere a las acciones o métodos que el objeto puede realizar.En este ejemplo, definimos una clase llamada Persona con dos atributos: nombre y edad. También definimos un método llamado presentarse que imprime una presentación personalizada del objeto.

```python
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
    
    def presentarse(self):
        print(f"Hola, mi nombre es {self.nombre} y tengo {self.edad} años.")
```

En conclusión, los objetos son una parte fundamental de la programación orientada a objetos en Python y se utilizan para almacenar datos y realizar operaciones sobre esos datos. Los objetos se definen a través de una clase y pueden ser instanciados, modificados y destruidos dinámicamente en tiempo de ejecución. Python es un lenguaje flexible y poderoso para trabajar con objetos y es ampliamente utilizado en muchos campos, desde la ciencia de datos hasta la programación de juegos.

 
## Constructores
En Python, un constructor es un método especial que se llama automáticamente cuando se crea un objeto a partir de una clase. El constructor se utiliza para inicializar los atributos del objeto y realizar cualquier otra tarea necesaria para configurar el objeto.

En Python, el constructor se llama __init__() y se define como un método dentro de la clase. El método __init__() toma el objeto self como su primer argumento y luego toma cualquier otro argumento que se desee para inicializar los atributos del objeto.

En este ejemplo, creamos una clase Rectangulo con los atributos largo y ancho, y definimos un constructor que inicializa estos valores en los atributos de la instancia. También definimos un método area que calcula y devuelve el área del rectángulo. Creamos una instancia de la clase Rectangulo llamada rectangulo1 con un largo de 5 y un ancho de 10. Luego, llamamos al método area en rectangulo1 para calcular el área del rectángulo y obtenemos la salida correspondiente.

```python
class Rectangulo:
    def __init__(self, largo, ancho):
        self.largo = largo
        self.ancho = ancho
    
    def area(self):
        return self.largo * self.ancho

rectangulo1 = Rectangulo(5, 10)
print(rectangulo1.area())  # Salida: 50
```
En resumen, los constructores son métodos especiales en Python que se utilizan para inicializar los atributos de una instancia cuando se crea un objeto a partir de una clase. Los constructores pueden tomar argumentos y realizar cualquier operación necesaria para configurar la instancia de manera adecuada.


## toString
En Python, no existe un método toString() como tal, como en otros lenguajes de programación. En su lugar, Python utiliza el método __str__() para definir una representación en cadena de una instancia de una clase.

El método __str__() se llama automáticamente cuando se utiliza la función print() en una instancia de una clase, y debe devolver una cadena que represente la instancia de manera significativa.

ejemplo de cómo definir el método __str__() en una clase en Python:
En este ejemplo, se define la clase Persona con un constructor que inicializa los atributos nombre y edad. Además, se redefine el método __str__() para retornar una cadena de texto que representa la persona con su nombre y edad.
```python
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
    
    def __str__(self):
        return "Nombre: " + self.nombre + ", Edad: " + str(self.edad)

persona = Persona("Juan", 25)
print(persona)  # Salida: Nombre: Juan, Edad: 25
```


## Atributos
En Python, un atributo es una variable asociada a una instancia de una clase. Cada instancia de una clase puede tener sus propios valores para los atributos, que se definen en la clase.
Para definir atributos en Python, se pueden inicializar en el método constructor de la clase (__init__()) o en cualquier otro método de la clase. Además, los atributos pueden ser públicos o privados.

Aquí hay un ejemplo de cómo definir atributos en una clase en Python:
```python
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
        self._telefono = None
        self.__direccion = None
    
    def set_telefono(self, telefono):
        self._telefono = telefono
    
    def get_telefono(self):
        return self._telefono
    
    def set_direccion(self, direccion):
        self.__direccion = direccion
    
    def get_direccion(self):
        return self.__direccion
```
En resumen, en Python, los atributos son variables asociadas a una instancia de una clase, que se definen en la clase y pueden ser inicializados en el método constructor o en cualquier otro método de la clase. Los atributos pueden ser públicos, protegidos o privados, y se acceden y modifican mediante métodos específicos o mediante el acceso directo a través del objeto.

## Ejecutar, invocar, instanciar la clase creada mediante su objeto.  
Para ejecutar, invocar o instanciar una clase en Python, primero se debe definir la clase y luego crear una instancia de la misma. Una instancia de una clase es un objeto que contiene los atributos y métodos definidos en la clase.

Para crear una instancia de una clase en Python, se utiliza el operador new seguido del nombre de la clase y los argumentos necesarios para el método constructor (si los hay). En Python, sin embargo, no se utiliza el operador new, sino que se crea una instancia de una clase simplemente escribiendo el nombre de la clase seguido de los argumentos para el método constructor, entre paréntesis.
```python
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
    
    def presentarse(self):
        print(f"Hola, mi nombre es {self.nombre} y tengo {self.edad} años.")

# Crear una instancia de la clase Persona
persona1 = Persona("Juan", 25)

# Llamar al método presentarse() en la instancia de la clase Persona
persona1.presentarse()
```
En resumen, para crear una instancia de una clase en Python, se escribe el nombre de la clase seguido de los argumentos para el método constructor entre paréntesis. Una vez creada la instancia, se pueden llamar a los métodos y acceder a los atributos utilizando la notación de punto (.).

 
 
## Tabla comparativa


![tabla](https://github.com/ProOrientadaObjetos-P-D-AA2023/deber-2-JoseDavid-gif/assets/116086797/df225cab-2cd2-48df-9513-c2189270d5e2)


## Bibliografia
-González Duque, R. (2011). Python para todos.
-Montoro, A. F. (2013). Python 3 al descubierto. RC libros.
-Chazallet, S. (2016). Python 3: los fundamentos del lenguaje. Ediciones Eni.
-Bahit, E. (2020). Python para Principiantes: Edición 2020 (Vol. 1). EBRC Publisher.
-Challenger-Pérez, I., Díaz-Ricardo, Y., & Becerra-García, R. A. (2014). El lenguaje de programación Python. Ciencias Holguín, 20(2), 1-13.
-Rodríguez Guerrero, R., Vanegas, C. A., & Castang Montiel, G. (2020). Python a su alcance. Editorial Universidad Distrital Francisco José de Caldas.
-Challenger-Pérez, I., Díaz-Ricardo, Y., & Becerra-García, R. A. (2014). El lenguaje de programación Python. Ciencias Holguín, 20(2), 1-13.
-Guagliano, C. (2019). Programación en Python II: Programación orientada a objetos. RedUsers.

