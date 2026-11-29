# Game Design Document (GDD)
**Estado:** diseño base. Los puntos indicados como pendientes requieren aprobación.

## 1. Concepto
Juego 2D cartoon, top-down, de supervivencia por oleadas y progresión RPG. Los perros son protagonistas; la facción antagonista está formada por gatos que manipulan a otras especies y están vinculados a la desaparición de los humanos.

## 2. Historia y mundo
Premisa de trabajo: los gatos manipulan animales y han secuestrado humanos, trasladándolos a otro planeta. Los humanos construyen pirámides y monumentos y veneran a los gatos como dioses. Los perros resisten, investigan y buscan rescatar a la humanidad.
**Pendiente:** cronología, personajes, motivaciones, tono, primer arco y presentación narrativa.

## 3. Experiencia y controles
El jugador controla libremente al héroe. Android utiliza joystick virtual; Web utiliza teclado (asignación pendiente). Los ataques seleccionan automáticamente un objetivo válido, inicialmente el enemigo más cercano.

## 4. Bucle principal
1. Preparar héroe en la aldea.
2. Seleccionar etapa en el mapa de campaña.
3. Entrar al combate y sobrevivir.
4. Obtener experiencia y elegir mejoras.
5. Completar o perder la etapa.
6. Recibir recompensas según reglas aprobadas.
7. Volver a la aldea y gestionar recursos/progresión.
8. Desbloquear contenido al recuperar territorios.

## 5. Combate
Movimiento libre, targeting automático y armas cuerpo a cuerpo/a distancia. El prototipo contempla una espada y un arma a distancia.
**Pendiente:** alcance, frecuencia de búsqueda, empates, línea de visión, daño, cooldowns, armadura, críticos, empuje y reglas de muerte.

## 6. Mejoras durante partida
Propuesta: al subir de nivel, presentar hasta tres opciones. Ejemplos temáticos: comida enlatada = salud; huesos = daño; suero = velocidad de ataque; piernas de pollo = movimiento. Valores, acumulación, rarezas y compatibilidad están pendientes.

## 7. Progresión persistente
Héroe, equipo, inventario, recursos, edificios, territorios y campaña.

## 8. Héroes y equipo
Primer héroe: Husky. Espacios propuestos: arma, collar, atuendo y zapatos. Clases adicionales, monturas y héroes múltiples son ideas futuras, no alcance MVP.

## 9. Enemigos
Primera facción: palomas. Propuesta de MVP: tres variantes normales y un jefe regional. Comportamientos y estadísticas pendientes.

## 10. Aldea y campaña
La aldea es el hub persistente. Plaza/casa principal como referencia. Recuperar territorios puede desbloquear edificios, recursos o contenido. Se contemplan casa de héroes y herrería; interacciones exactas pendientes.

## 11. Economía
Recursos conceptuales: huesos y croquetas. Fuentes, usos, costes, límites y recompensas pendientes.

## 12. Pantallas
Aldea, gestión de héroe, mapa de campaña, HUD de combate, selección de mejoras e inventario/herrería. Wireframes estructurales, no arte final.

## 13. Fuera del MVP
Cuentas, backend, nube, multijugador, PvP, anuncios, compras reales, varios héroes, monturas, segundo mundo, simulación de NPC, clanes y eventos online.

## 14. Preguntas abiertas
Consultar `08_AI_GOVERNANCE/OPEN_QUESTIONS.md`. Ningún agente debe inventar respuestas.
