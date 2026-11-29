# Arquitectura técnica
## Base prevista
Unity 2D, C#, Android y Web; un solo proyecto con adaptaciones específicas de plataforma.

## Principios
- Separar dominio, presentación, infraestructura y configuración.
- Mantener sistemas desacoplados cuando aporte valor.
- Evitar dependencias globales difíciles de probar.
- Separar definiciones estáticas de estado mutable.
- Evitar abstracciones prematuras.
- No introducir paquetes sin aprobación.

## Módulos conceptuales
Bootstrap, Player/Hero, Combat/Targeting/Damage, Enemies/AI, Waves/Stages, Upgrades, Inventory/Equipment, Economy/Rewards, Village/Campaign, Save, UI/Input y Audio/Effects.

## Decisiones pendientes
Versión Unity LTS, Input System, render pipeline, ScriptableObjects, framework de pruebas, escenas/carga, paquetes, configuración Web y hosting.
