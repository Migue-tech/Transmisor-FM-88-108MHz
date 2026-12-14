# Transmisor FM para la banda comercial 88–108 MHz

Proyecto de la asignatura Electrónica de RF (Ingeniería Electrónica, Universidad del Quindío, 7.º semestre, 2025). Equipo de 3 personas; yo lideré el proyecto. Nota: 4,5 / 5,0.

## Diseño

El transmisor se construyó por etapas:

1. **Modulador y oscilador local** con el PLL NE564N (portadora de 50 MHz).
2. **Filtros RLC pasabanda** de segundo orden.
3. **Mezclador up-converter** con amplificador diferencial. Comprobación: 17 MHz + 25 MHz da una salida de 42 MHz.
4. **Amplificador clase C** sintonizado a 104 MHz.

Las etapas se midieron con osciloscopio y generador de señales, y el transmisor se probó con una radio FM.

## Contenido

| Archivo | Descripción |
| --- | --- |
| `docs/informe_proyecto.pdf` | Informe final |
| `docs/avance_proyecto.pdf` | Informe de avance |
| `docs/anteproyecto.pdf` | Anteproyecto |
| `docs/diagrama_bloques.png` | Diagrama de bloques del transmisor |
