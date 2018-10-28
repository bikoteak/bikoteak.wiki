1. Crear un acceso directo al ejecutable de VisualFoxPro
2. Mover ese acceso directo a la carpeta de un determinado torneo (Andorra 2015 por ejemplo)
3. Modificar el acceso directo (botón derecho -> propiedades) para que la ruta de "Iniciar En" coincida con la ruta de la carpeta del torneo.
4. Doble clic en el acceso directo y se abre Visual Fox Pro con el programa cargado en esa ruta.

Desde el menú `PROCESO DE RONDAS` se hacen las operaciones normales en una ronda:

- `Listado emparejamiento`: Imprimir listado
- `Actualizar Resultados`: introducir resultados
- `Emparejar`: emparejar la siguiente ronda

Utilizando la opción de menú `FIN DE SESION`, se abre una consola a la derecha, en la que se pueden ejecutar comandos del Fox Pro para ver bases de datos, etc.

Por ejemplo, podemos hacer:

```xbase
USE jugadore
BROW
```

Y con eso, se nos abre la base de datos de jugadores.

O por ejemplo:

```xbase
USE torneo
BROW
```

Y con ese se abre la base de datos general de control del torneo (nombre del árbitro, rondas, etc).

```xbase
USE dirigido
BROW
```

Para emparejar determinados jugadores entre sí.

```xbase
USE ausencia
BROW
```

Para introducir byes (supongo)

Desde la consola para volver al programa hay que hacer lo siguiente:

```xbase
DO suizo00
```

En algunos momentos, sobre todo al intentar sacar listados, me sale un error de "no existe el archivo", sin embargo si le doy al botón "Pasar por alto" el archivo se siguien imprimiendo. Supongo que será problema de mi instalación de Fox Pro.

Para comenzar un torneo, hay que hacer:

`Inicio de torneo` -> `Comienzo del torneo`

Una vez que esté preparado desde `Inicio de torneo` -> `Modificación de jugadores` podemos dar de alta a jugadores. También se pueden dar de alta desde `Inicio de torneo` -> `Altas desde fichero`, pero no sé cómo funciona eso, habrá que meterle algún archivo específico, supongo que algún DBF con algún formato...

En modificación de jugadores tenemos 4 opciones en euskera:

1. Begiratze (Mirar)
2. Altak (Altas)
3. Aldaketak (Cambios)
4. Birrantolatu (Reorganizar -> Reordenar)

Desde ahí podemos dar de alta jugadores (con la opción 2)

Después en `Proceso de Rondas` -> `Ordenacion final` podemos hacer el ranking y empezar emparejando. Al emparejar la ronda 1 nos pregunta el color del 1, hay que introducir la inicial en euskera: `Z: Zuria / Blanco` `B: Beltza / Negro`

Después de emparejar, tenemos que grabar el emparejamiento con `Proceso de Rondas` -> `Actualizar emparejamiento`, si no hacemos esto no podremos introducir resultados.