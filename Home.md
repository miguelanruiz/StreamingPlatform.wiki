# StreamingPlatform
## _Ejercicio de implementación sobre TypeScript_

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)

z ![](RackMultipart20230523-1-c9lx73_html_aee28f194663e231.png)

**Contexto**

En este momento existe un auge de las plataformas digitales de generación de contenido, especialmente plataformas de streaming, donde personas comparten en tiempo real con una audiencia diferentes actividades.

Se quiere construir una aplicación que permita explorar todos los canales de todas las plataformas de streaming en un solo lugar.

Una plataforma tiene un nombre, un logo, una descripción y una empresa que la patrocina. Cada plataforma tiene un conjunto de canales. De cada canal se requiere su nombre, un banner, el nombre del streamer, y un espacio para agregar una descripción detallada.

Un streamer tiene un nickname, una descripción y una lista de redes sociales. Cada stream realizado por un streamer en un canal tiene una lista de categorías que facilitan la búsqueda. Las categorías se refieren a actividades que ocurren durante un stream como juegos; espacios en los que se realiza el stream (en estudio. o en un espacio abierto); y temas que se abordan (música, política) Las categorías tienen un nombre, una descripción y una imagen.

<p align="center">
  <img src="https://raw.githubusercontent.com/miguelanruiz/StreamingPlatform/master/UML.png" alt="Diagrama construido"/>
</p>

**Entregables**

Habrá tres entregas del proyecto así:

**Entrega 1 (primera sesión sincrónica de la semana 10)**

- Crear repositorio para el proyecto
- En la wiki del repositorio incluir un enlace al modelo conceptual que contiene clases, atributos, asociaciones y glosario de términos
- Subir a la actividad de Bloque Neón la dirección del repositorio

**Entrega 2 (segunda sesión sincrónica de la semana 10)**

- Clases en TypeScript con sus atributos y método constructor. Cada clase debe ir en un archivo individual
- Subir los cambios al repositorio

**Entrega 3 (tercera sesión sincrónica de la semana 10)**

- Implementar los siguientes métodos

1. Mostrar el listado de plataformas
2. Mostrar el detalle de una plataforma
3. Mostrar el listado de canales
4. Mostrar el detalle de un canal
5. Mostrar el listado de streamers
6. Ver el detalle de un streamer
7. Mostrar el listado de streams
8. Mostrar el detalle de un stream
9. Agregar una plataforma
10. Agregar un canal
11. Agregar un streamer
12. Agregar un stream
13. Agregar un canal a un streamer
14. Agregar un stream a un streamer

> Note: `RUN WITH NODE` is required node 18+.

```sh
cd MovieTheatre
npm i
tsc -w && node ./js/main.js
```

> Note: `RUN WITH BROWSER` is required lite-server.

```sh
cd MovieTheatre
npm i
npm run start
```

**Glosario**

<html>
<body>
<!--StartFragment-->

Clase | Descripción
-- | --
Empresa | Representa una empresa con muchas plataformas
Streamer | Representa un streamer que realiza transmisiones
Plataforma | Representa una plataforma de streaming
Canal | Representa un canal de una plataforma
Stream | Representa una transmisión realizada por un streamer
Categoria | Representa una categoría para clasificar los streams

<!--EndFragment-->
</body>
</html>