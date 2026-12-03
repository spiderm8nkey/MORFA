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
| Luna Cornejo | [https://github.com/lunacornejo-arch](https://github.com/lunacornejo-arch) | Diseño gráfico, dibujo de zapatos e investigación |
| Franco Moya | [https://github.com/spiderm8nkey/](https://github.com/spiderm8nkey/) | Investigación y modelo de negocio |
| Amanda Severino | [https://github.com/amandita-kat](https://github.com/amandita-kat) | Diseño gráfico e investigación |
| Maximiliano Tasso | [https://github.com/maximilianotasso-gif](https://github.com/maximilianotasso-gif) | Código y electronica |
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
![Texto alternativo](mgi/tres.jpeg) ![Texto alternativo](mgi/cuatro.jpeg) ![Texto alternativo](mgi/cinco.jpeg)


### Problema u oportunidad
La poca producción chilena y la poca innovación de zapatos nacionales afecta a los vendedores del barrio. Esto se ve en la cantidad de locales que están cerrando y el poco público que tienen.
### Objetivos
Accesibilidad al modificar el zapato a tu talla
Crear zapatos con un estilo propio y modificable por sección
### Objetivos de Desarrollo Sostenible
- **[ODS 5: Igualdad de género](https://www.un.org/sustainabledevelopment/es/gender-equality/)**. Con la creación de zapatos unisex personalizables
- **[ODS 9: Industria, innovación e infraestructura ](https://www.un.org/sustainabledevelopment/es/infrastructure/)**. Debido a la innovación en la industria del calzado chilena
## Sistema
![Texto alternativo](mgi/unoo.png)

### Interfaz
El usuario ingresa a la pagina y se encuentra con imágenes y precios de los modelos disponibles. 
### Medición
Una vez seleccionado el modelo deseado se orienta al usuario en la medicion de sus parametros personales.
### Aplicación
Cuando el  usuario ya tiene sus parametros ideales procede a ajustar el modelo mediante la manipulacion de slider y a personalizar su apariencia.
### Realización
Una vez personalizado el calzado, se imprime y se despacha el produccto hasta el usuario.
![Texto alternativo](mgi/seis.png)
### Bill of materials
| Componente | Valor o modelo | Cantidad | Precio unitario | Subtotal | Link de compra |
| :--- | :--- | :---: | ---: | ---: | :--- |
| Filamento | TPU | 2 | $17.000 | $34.000 | https://www.todotoner.cl/impresoras/impresoras-3d/filamentos/tpu-1kg-verde-elegoo |
| Computador | Acer | 1 | $1.069.990 | $1.069.990 | https://www.falabella.com/falabella-cl/product/17070604/Notebook-Gamer-Aspire-5-Laptop-A515-58GM-56XX-1-15.6%22-Intel-Core-I5-32GB-Ram-512GB-SSD-Acer-RTX-2050/17070604 |
## Software
| Parte | Dónde corre | Lenguaje o herramienta | Archivo |
| :--- | :--- | :--- | :--- |
| Impresión 3D | Varias | Blender | .blend |
| Interfaz | navegador | HTML, CSS | index.html |
### Dependencias
| Blender  | 5.3  | Modelado 3D |


### Explicación del código

<!-- junto a las comillas, cambiar txt por el lenguaje: cpp, python, js, etc. -->
#### Bloque 1
```.js
/* Navegación */
header{position:sticky;top:0;z-index:50;height:var(--header);background:rgba(255,255,255,.92);backdrop-filter:blur(10px);display:grid;grid-template-columns:1fr auto 1fr;align-items:center;padding:0 clamp(16px,4vw,48px);transition:box-shadow .3s}
header.sombra{box-shadow:0 1px 0 #e4e1f0,0 8px 24px -16px rgba(49,46,92,.5)}
nav{display:flex;gap:clamp(18px,4vw,56px)}
nav.der{justify-content:flex-end}
nav.movil{display:none}
nav a{text-decoration:none;font-size:.95rem;font-weight:600;position:relative;padding:6px 0}
nav a::after{content:"";position:absolute;left:0;right:0;bottom:0;height:2px;background:var(--acento);transform:scaleX(0);transform-origin:left;transition:transform .25s}
nav a:hover::after,nav a[aria-current=true]::after{transform:scaleX(1)}
.logo{font-family:'Archivo',system-ui,sans-serif;font-stretch:125%;font-weight:900;font-size:clamp(1.5rem,3vw,2.1rem);text-decoration:none;letter-spacing:.01em}
.burger{display:none;background:none;border:0;padding:10px;cursor:pointer;justify-self:end}
.burger span{display:block;width:24px;height:2px;background:var(--tinta);margin:5px 0;transition:transform .25s,opacity .25s}
.burger[aria-expanded=true] span:nth-child(1){transform:translateY(7px) rotate(45deg)}
.burger[aria-expanded=true] span:nth-child(2){opacity:0}
.burger[aria-expanded=true] span:nth-child(3){transform:translateY(-7px) rotate(-45deg)}

```
Parte elemental del código, aquí se determina la tipografía y el sistema de navegación al momento de hacer scroll, parte esencial con gran impacto en la experiencia del usuario.
#### Bloque 2
```.js
/* Medidas */
#medidas{background:var(--lila);padding-bottom:clamp(32px,5vw,56px)}
#medidas .banda{padding-bottom:.4em}
.intro-med{max-width:56ch;margin:6px auto 0;padding:0 16px;text-align:center;color:#fff;font-size:1rem}
.pasos{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:20px;max-width:1240px;margin:clamp(20px,3vw,32px) auto 0;padding:0 clamp(16px,4vw,32px)}
.tarjeta{display:flex;flex-direction:column;text-align:left;font:inherit;color:inherit;background:#fff;border:0;padding:0;cursor:pointer;transition:transform .2s,box-shadow .2s}
.tarjeta:hover{transform:translateY(-4px);box-shadow:0 18px 30px -18px rgba(49,46,92,.75)}
.tarjeta .fig{position:relative;display:block;height:180px}
.tarjeta .fig img{position:absolute;inset:14px 14px 0;width:calc(100% - 28px);height:calc(100% - 14px);object-fit:contain}
.tarjeta .tx{display:flex;flex-direction:column;flex:1;padding:12px 20px 20px}
.tarjeta b{font-size:3.4rem;line-height:1;color:var(--acento)}
.tarjeta h3{margin:6px 0;font-size:1.05rem}
.tarjeta p{margin:0 0 16px;font-size:.93rem}
.tarjeta .mas{margin-top:auto;display:inline-flex;align-items:center;gap:8px;font-weight:600;font-size:.9rem;color:var(--acento)}
.tarjeta .mas::after{content:"+";display:grid;place-items:center;width:22px;height:22px;border-radius:50%;border:1.5px solid currentColor;font-weight:400;line-height:1}

```
Sector del código que distruye imágenes las cuales están destinadas a orientar al usuario con la medición de sus pies de forma clara y sintetizada.
#### Bloque 3
```.js
/* Catálogo */
.banda{margin:0;text-align:center;color:#fff;font-size:clamp(2.2rem,5vw,3.4rem);line-height:1;padding:.32em 0 .28em}
#coleccion .banda{background:var(--noche)}
.escena{position:relative;height:clamp(360px,48vw,470px);background:var(--ciruela);overflow:hidden}
.it{position:absolute;left:50%;top:6%;width:clamp(200px,34vw,380px);transition:transform .8s cubic-bezier(.3,.7,.2,1),opacity .8s}
.it::after{content:"";position:absolute;left:6%;right:6%;bottom:-4%;height:13%;background:#8978cf;opacity:.55;filter:blur(9px);border-radius:50%;z-index:-1}
.pie{position:absolute;left:0;right:0;bottom:16px;text-align:center}
.nombre{font-size:2rem;color:#fff;text-shadow:3px 3px 0 #7466B8;margin:0 0 6px}
.puntos{display:flex;justify-content:center;gap:8px}
.puntos button{width:11px;height:11px;border-radius:50%;border:0;padding:0;background:#fff;opacity:.5;cursor:pointer;transition:opacity .2s,transform .2s}
.puntos button[aria-current=true]{opacity:1;transform:scale(1.25)}
.sig{position:absolute;right:clamp(12px,3vw,36px);bottom:14px;background:none;border:0;cursor:pointer;padding:8px}
.sig svg{width:84px;height:14px;display:block;stroke:#312E5C;transition:transform .2s}
.sig:hover svg{transform:translateX(6px)}
```
En esta pare del código hay un carrusel de imágenes en sentido horizontal que tiene por finalidad presentar un catalogo de diseños personalizables al usuario. 
## Proceso
### Etapa inicial
Primero se pensó en una alfombra que haría contacto al ser pisada por varias personas, este se descartó ya que los profesores querían que hiciéramos calzado
Luego se pensó en un zapato para rave que encendiera luces en la plataforma, y que al estar en proximidad con otro zapato del mismo modelo las luces se sincronizaran, se descartó ya que los profesores lo encontraron poco innovador
Después se pensó en un zapato que enviara señal de ayuda a los contactos de emergencia, así poder ayudar a la gente en peligro, se descartó ya que era complicado incorporar una señal al zapato y a los profesores no les gustó
### Imágenes
|  |  |  |
| - | - | - |
| ![proceso](./mgi/dos.jpeg) |
## Resultado
Finalmente se creó una página web en la cual puedes personalizar el zapato a tu gusto y acomodarlo a tu pie a la perfección. Este resuelve el problema de la falta de innovación y producción chilena
| | |
| - | - |
| ![Texto alternativo](mgi/siete.png) | 
 - [file:///C:/Users/frrra/AppData/Local/Packages/5319275A.WhatsAppDesktop_cv1g1gvanyjgm/LocalState/sessions/E2315B0A570EC6E462BCFEFEDECC6A930282CC2C/transfers/2026-48/morfa_home%20(1).html](file:///C:/Users/frrra/AppData/Local/Packages/5319275A.WhatsAppDesktop_cv1g1gvanyjgm/LocalState/sessions/E2315B0A570EC6E462BCFEFEDECC6A930282CC2C/transfers/2026-48/morfa_home%20(1).html)

## Conclusiones
La producción de zapatos en Chile se encuentra abandonado en el tiempo, quedándose con modelos antiguos, pero vimos como es posible innovar en esta área con ayuda de programas digitales, modernizando así la industria del calzado nacional
### Distancia entre premisa y resultado
En un principio planteabamos como visibilizar el barrio victoria, la manufactura nacional y promover el producto nacional por sobre el importado. Finalmente se dejo de lado el querer visibilizar el barrio victoria, ya que notamos que fue la propia estructura orrganizacional de cada tienda dentro del barrio victoria la que los llevo a perder visibilidad ante el mercado actual, lo que nos llevo a crear un nuevo producto de calzado nacional utilizando tecnicas y tecnologia contemporaneas
### Cosas no conseguidas
Diseñar una pagina web para promover el barrio victoria fue una idea que termino completamente descartada debido a la poca variedad y alto costo de productos que abundan en el barrio victoria, notamos que el impacto de haberse llevado a cabo hubiese sido nulo debido a la gran competencia que hay en el mercado: el fast fashion.
### Descubrimientos al trabajar
La tecnología que se usa en chile para la producción de calzado nacional es bastante arcaica para la época y el personal que suele dedicarse al rubro es en general gente mayor, lo cual genera una brecha generacional entre la técnica moderna versus la tradicional. Una buena idea que se puede desprender de la investigación de este proyecto es la reparación entre dicha brecha generacional, creando nuevo sistemas y mecanismos de producción que no sean 100% digitales y tampoco 100% análogos, que optimicen el proceso de manufactura y que sean lo suficientemente intuitivos como para que alguien mayor se pueda adaptar y las nuevas generaciones se puedan interesar. 
## Uso de IA
- | Claude | Gratuita | Página Web | En un inicio se uso para crear la página web, pero esta se descarto y la página se hizo escribiendo el código en Visual studio |
- | Gemini | Gratuita | Resumen de la investigación | Se uso para resumir parte de la investigación, está fue modificada y leída por los integrantes asegurando que la información sea certera |
### Prompts utilizados
#### Prompt 1
> Para mi examen de taller, a mí y a mi grupo nos tocó calzado y tenemos que crear un calzado. Nuestra idea es que tenga un enfoque digital, que la construcción sea mayoritariamente digital https://ekimroyrp.github.io/251117_ShoeShaper/ https://github.com/ekimroyrp/251117_ShoeShaper algo como esto es el modelo de lo que queremos hacer, pero en vez de que cambie el noise, cambie el tamaño de la planta o de el alto del tacon por ejemplo.
### Código entregado por IA
- [Ver morfa_home.html](mgi/morfa_home%20.html) 
- [Ver sole_sys.html](mgi/sole_sys%20.html)
## Referentes y bibliografía
### Referentes
#### Nombre del referente
- Schmitt, C. (2023). *Zellerfeld*. Página Web, lnternet. <https://www.zellerfeld.com/>
En este referente nos apoyamos bastante en lo que es la base o "horma" digital a partir de la cual se empieza a modelar un calzado en 3D. Nos diferenciamos principalmente en el nivel de personalización que ofrecemos.
![Texto alternativo](mgi/ocho.png)

- 251117_ShoeShaper. (s. f.). https://ekimroyrp.github.io/251117_ShoeShaper/.
Nos fijamos bastante en su sistema de intervencion mediante la manipulación de slider pero nuestra gran diferencia es en la estética visual y que puntos del calzado personalizan nuestros sliders.
![Texto alternativo](mgi/nueve.png)
### Bibliografía
- Garfias Arze, H. (2019). Diseño chileno, ¿un patrimonio en peligro?. Base Diseño E Innovación, 5(4), 120-125. https://revistas.udd.cl/index.php/BDI/article/view/312.
  Propone rescatar el diseño mediante vicibilización.
- Peralta, O. M. (2021). El diseño como trampa en Chile. Cuadernos del Centro de Estudios en Diseño y Comunicación. Ensayos, (134), 175-185. https://dialnet.unirioja.es/servlet/articulo?codigo=8371855.
  Habla de historia y cultura en chile, el porque la sociedad actual valora mas el importado que el producto nacional.
- Concha Riveros, C. E. (2022). Vinculación entre el diseño y la artesanía en Chile: una mirada a través de la historia.
   procesos y  evolucion del diseño y la artesania en chile.
- Cerda Solanes, F. A., Labraña Fuentealba, M. P., & Sarmiento Ortiz, A. P. (2023). Desarrollo de calzado con diseños en tendencia y anatómico Last Ground.
https://repositorio.ugm.cl/bitstream/handle/20.500.12743/2548/ME.ICO%20%2830%29%202023.pdf?sequence=1&isAllowed=y
  proyecto que busca la produccion y venta de una zapatilla que prioriza la funcion por sobre la estetica em chile.
