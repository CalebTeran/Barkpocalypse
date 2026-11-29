# Software Requirements Specification (SRS)
## Propósito y alcance
Especificar el software del MVP: juego Unity 2D para Android y Web, con ciclo de aldea, selección de etapa, combate, recompensas y retorno a la aldea.

## Requisitos funcionales iniciales
### Plataforma
- **FR-PLAT-001:** permitir generar build Android.
- **FR-PLAT-002:** permitir generar build Web.
- **FR-PLAT-003:** compartir la lógica principal entre plataformas.

### Jugador
- **FR-PLY-001:** permitir controlar el movimiento del héroe en combate.
- **FR-PLY-002:** ofrecer joystick virtual en Android.
- **FR-PLY-003:** ofrecer control por teclado en Web.

### Combate
- **FR-COM-001:** seleccionar automáticamente un enemigo válido.
- **FR-COM-002:** priorizar inicialmente el enemigo válido más cercano.
- **FR-COM-003:** permitir infligir y recibir daño.
- **FR-COM-004:** excluir combatientes muertos de nuevos objetivos.

### Enemigos y etapas
- **FR-ENM-001:** incluir enemigos de la facción de palomas.
- **FR-WAV-001:** permitir jugar etapas de combate.
- **FR-WAV-002:** incluir un encuentro de jefe regional.

### Mejoras
- **FR-UPG-001:** obtener experiencia durante el combate.
- **FR-UPG-002:** presentar opciones al alcanzar umbral de nivel.
- **FR-UPG-003:** permitir seleccionar una mejora.

### Inventario
- **FR-EQ-001:** consultar inventario.
- **FR-EQ-002:** equipar y retirar objetos en los espacios aprobados.

### Economía
- **FR-ECO-001:** registrar recursos persistentes.
- **FR-ECO-002:** entregar recompensas al completar etapa según configuración.

### Aldea y campaña
- **FR-TOWN-001:** regresar a la aldea desde campaña.
- **FR-TOWN-002:** incluir plaza/casa principal y una zona recuperable.
- **FR-TOWN-003:** incluir interacciones básicas de casa de héroes y herrería según alcance aprobado.

### Guardado
- **FR-SAVE-001:** guardar progreso localmente.
- **FR-SAVE-002:** versionar el esquema de guardado.
- **FR-SAVE-003:** usar IDs estables para datos persistentes.

## Requisitos no funcionales iniciales
- **NFR-001:** no duplicar lógica principal por plataforma sin justificación.
- **NFR-002:** hacer configurables los sistemas principales cuando sea apropiado.
- **NFR-003:** gestionar errores de guardado sin sobrescribir silenciosamente datos válidos.
- **NFR-004:** adaptar UI a relaciones de aspecto objetivo.
- **NFR-005:** mantener estructura que permita probar sistemas aisladamente.

FPS, dispositivos mínimos, memoria, tiempos de carga y navegadores objetivo están pendientes de medición y aprobación.

## Reglas de negocio
- **BR-001:** MVP de un jugador.
- **BR-002:** guardado local.
- **BR-003:** sin cuentas, multijugador, PvP, anuncios ni compras reales.
- **BR-004:** funciones futuras requieren aprobación de cambio de alcance.
