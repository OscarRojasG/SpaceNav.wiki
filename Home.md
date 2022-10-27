# SpaceNav

SpaceNav es un juego de Asteroides. A continuación se describirá en detalle el funcionamiento interno (por que no lo entiendo).

## Ignición

La ignición es gatillada en el método `SpaceNav.create()`. En este punto configura el `Screen` de la pantalla principal. Además se configura la fuente.

## Pantalla principal `PantallaMenu`

En pantalla menu, guardamos una referencia al juego `SpaceNav`, así como una referencia al `SpriteBatch` y al `ShapeRenderer` del juego. Ambos utilizados para dibujar elementos en pantalla

