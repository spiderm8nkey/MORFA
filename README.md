# MORFA
Zapato parametrico para todo tipo de usuario que personaliza y ajusta el modelo a través de una plataforma web.
## Acerca del proyecto
- **Grupo 07**
- Curso: Taller 4: Problema y concepto, DIS09221_C07, 2026-2
- Docentes: Carolina Pino y Felipe Roa
- Ayudante: Santiago Gaete
- Tema asignado: Calzado
- Lugar asignado: Barrio Victoria
### Integrantes
| Nombre | GitHub | Rol |
| :--- | :--- | :--- |
| Luna Cornejo | [usuario-github](https://github.com/lunacornejo-arch) | Diseño gráfico, dibujo de zapatos e investigación |
| Franco Moya | [usuario-github](https://github.com/spiderm8nkey/) | Investigación y modelo de negocio |
| Amanda Severino | [usuario-github](https://github.com/usuario-github) | Diseño gráfico e investigación |
| Maximiliano Tasso | [usuario-github](https://github.com/usuario-github) | Código y electronica |
## Concepto
**personalización**: Según el Diccionario de la lengua española (RAE) y también la perspectiva en la que como grupo adoptamos el concepto; Es la acción y el efecto de adaptar algo a las características, gustos, necesidades o comportamientos de una persona o grupo específico. 
El concepto "personalización" es la esencia de este proyecto, si no existe personalización este no existiria y no tendriamos forma de llegar al usuario ni el a nosotros.
### Descripción
Plataforma web que te permite personalizar y ajustar un zapato elegido por ti, para finalmente ser impreso en 3D
### Implementación
Cómo se usa, paso a paso, desde que la persona lo ve hasta que se va.
- **Input**: La personalización del zapato
- **Procesamiento**: Modifica los parámetros y lo personaliza 
- **Output**: El modelo final es enviado a imprimir
- **Input**: El zapato es impreso en filamento TPU
- **Procesamiento**: Se verifica que el zapato esté completamente terminado y se prepara para el envío 
- **Output**: El zapato es enviado a la casa del usuario
### Fundamentación
Queríamos crear un zapato accesible para todos, ya que entendemos que el mercado de zapatos tiene tallas estándar y no permite una personalización como tal, por esto creamos morfa, plataforma en la que puedes ajustar el zapato a tu talla, modificando el largo, ancho y alto de la horma, además de permitir una personalización de la plataforma, ya que se puede cambiar a gusto, tanto en altura como en estilo.
Creemos que esto ayuda a reducir la frustración de las personas a la hora de comprar zapatos.
### Persona Usuaria Objetivo
Va dirigido principalmente a un público alternativo en busca de zapatos cómodos.
## Contexto y problema
### Trabajo de campo
En barrio Victoria nos encontramos con un lugar atrapado en el tiempo, lleno de tiendas de zapatos con un estilo anticuado. En este lugar hablamos con los vendedores, los cuales nos contaron que llevaban años trabajando ahí y que ha sido su profesión de por vida, nos decían que el lugar está casi que botado, qué va poca gente a comprar y que existe poca producción chilena actualmente.
![trabajo de campo](./imagenes/campo.jpg)
### Problema u oportunidad
La poca producción chilena y la poca innovación de zapatos nacionales afecta a los vendedores del barrio. Esto se ve en la cantidad de locales que están cerrando y el poco público que tienen.
### Objetivos
Accesibilidad al modificar el zapato a tu talla
Crear zapatos con un estilo propio y modificable por sección
### Objetivos de Desarrollo Sostenible
- **[ODS 5: Igualdad de género](https://www.un.org/sustainabledevelopment/es/sustainable-development-goals/)**. Con la creación de zapatos unisex personalizables
- **[ODS 9: Industria, innovación e infraestructura ](https://www.un.org/sustainabledevelopment/es/sustainable-development-goals/)**. Debido a la innovación en la industria del calzado chilena
## Sistema
### Esquema general
Actores, componentes y relaciones, igual que en la ficha tabloide.
![esquema general](./imagenes/esquema-general.png)
### Esquema electrónico (si aplica)
![esquema electrónico](./imagenes/esquema-electronico.png)
### Bill of materials
Incluir también los materiales de fabricación y los equipos, como computador, cámara o proyector.
| Componente | Valor o modelo | Cantidad | Precio unitario | Subtotal | Link de compra |
| :--- | :--- | :---: | ---: | ---: | :--- |
| Filamento | TPU | 2 | $17.000 | $34.000 | https:// |
| Computador | Acer | 1 | $1.069.990 | $1.069.990 | https://www.falabella.com/falabella-cl/product/17070604/Notebook-Gamer-Aspire-5-Laptop-A515-58GM-56XX-1-15.6%22-Intel-Core-I5-32GB-Ram-512GB-SSD-Acer-RTX-2050/17070604 |
## Software
### Qué corre dónde
Dejar solo las filas que correspondan.
| Parte | Dónde corre | Lenguaje o herramienta | Archivo |
| :--- | :--- | :--- | :--- |
| Impresión 3D | Modelo Impresora | Arduino (C++) | [proyecto.ino](./entregables/codigo/proyecto/proyecto.ino) |
| Reconocimiento de imagen | computador | Python | [main.py](./entregables/codigo/main.py) |
| Interfaz | navegador | JS | [index.html](./entregables/codigo/index.html) |
### Dependencias
| Librería o programa | Versión | Para qué se usa |
| --- | --- | --- |
| ... | ... | ... |
### Diagrama de flujo
```mermaid
flowchart TD
    A([Inicio]) --> B[Preparar el sistema]
    B --> C{¿Hay interacción?}
    C -- Sí --> D[Responder]
    C -- No --> E[Esperar]
    D --> C
    E --> C
```
### Explicación del código
Elegir los 3 bloques más importantes. No pegar el código completo.
<!-- junto a las comillas, cambiar txt por el lenguaje: cpp, python, js, etc. -->
#### Bloque 1
```txt
fragmento de código
```
Qué hace y por qué está hecho así.
#### Bloque 2
```txt
fragmento de código
```
Qué hace y por qué está hecho así.
#### Bloque 3
```txt
fragmento de código
```
Qué hace y por qué está hecho así.
## Proceso
### Etapa inicial
Primero se pensó en una alfombra que haría contacto al ser pisada por varias personas, este se descartó ya que los profesores querían que hiciéramos calzado
Luego se pensó en un zapato para rave que encendiera luces en la plataforma, y que al estar en proximidad con otro zapato del mismo modelo las luces se sincronizaran, se descartó ya que los profesores lo encontraron poco innovador
Después se pensó en un zapato que enviara señal de ayuda a los contactos de emergencia, así poder ayudar a la gente en peligro, se descartó ya que era complicado incorporar una señal al zapato y a los profesores no les gustó
### Imágenes
|  |  |  |
| - | - | - |
| ![proceso](./imagenes/proceso00.jpg) | ![proceso](./imagenes/proceso01.jpg) | ![proceso](./imagenes/proceso02.jpg) |
| ![proceso](./imagenes/proceso03.jpg) | ![proceso](./imagenes/proceso04.jpg) | ![proceso](./imagenes/proceso05.jpg) |
## Resultado
Finalmente se creó una página web en la cual puedes personalizar el zapato a tu gusto y acomodarlo a tu pie a la perfección. Este resuelve el problema de la falta de innovación y producción chilena
| | |
| - | - |
| ![vista general](./imagenes/resultado00.jpg) | ![detalle](./imagenes/resultado01.jpg) |
| ![en uso](./imagenes/resultado02.jpg) | ![montaje](./imagenes/resultado03.jpg) |
## Conclusiones
La producción de zapatos en Chile se encuentra abandonado en el tiempo, quedándose con modelos antiguos, pero vimos como es posible innovar en esta área con ayuda de programas digitales, modernizando así la industria del calzado nacional
### Distancia entre premisa y resultado
En qué se parece y en qué se aleja el resultado de lo que planteamos al inicio.
### Cosas no conseguidas
Qué no se logró y por qué.
### Descubrimientos al trabajar
Qué aprendimos y qué haríamos a continuación.
## Uso de IA
Declarar todo uso de IA. El grupo debe poder explicar cada línea del código que entrega.
| Claude | Gratuita | Página Web | En un inicio se uso para crear la página web, pero esta se descarto y la página se hizo escribiendo el código en Visual studio |
| Gemini | Gratuita | Resumen de la investigación | Se uso para resumir parte de la investigación, está fue modificada y leída por los integrantes asegurando que la información sea certera |
### Prompts utilizados
#### Prompt 1
> acá va el prompt
### Código entregado por IA
- [archivo](./entregables/codigo/): qué líneas o funciones entregó la IA y qué les modificamos.
## Referentes y bibliografía
### Referentes
#### Nombre del referente
Schmitt, C. (2023). *Zellerfeld*. Página Web, lnternet. <https://enlace.cl>
Qué tomamos de este referente y en qué nos diferenciamos.
![referente](./imagenes/referente.png)
### Bibliografía
- Apellido, N. (año). *Título del texto*. Editorial.
