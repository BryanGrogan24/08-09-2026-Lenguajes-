# Ejercicios con Prolog

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

Base de hechos sobre personajes, misiones y objetos. Las reglas calculan valores acumulados mediante recursión.

## Equipo de trabajo

- [Bryan Grogan](https://github.com/BryanGrogan24)

## Capturas / Demo

![Ejercicios con Prolog · vista principal](docs/screenshots/main.png)

**Demostración propuesta.** La salida esperada es 120 y 180. Consultar también `xp_acumulada(0, X).` para verificar el caso base.

## Funcionalidad

- [x] Consultar inventarios y requisitos de misión. [Commit 17fee02](https://github.com/BryanGrogan24/08-09-2026-Lenguajes-/commit/17fee02ff7217d942837a7e047e93719c381e839)
- [x] Resolver factorial y experiencia acumulada con casos base. [Commit 17fee02](https://github.com/BryanGrogan24/08-09-2026-Lenguajes-/commit/17fee02ff7217d942837a7e047e93719c381e839)

## Tecnologías

`SWI-Prolog` | `Programación lógica`

## Ejecución

Con Git instalado y acceso al repositorio, partir de un directorio nuevo.

```bash
git clone https://github.com/BryanGrogan24/08-09-2026-Lenguajes-.git proyecto
cd proyecto
```

Instalar SWI-Prolog y ejecutar desde la raíz:
```bash
swipl -s clase2.pl -g "factorial(5,R),writeln(R),xp_acumulada(3,T),writeln(T)" -t halt
```


## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 3 |
| Issues / PRs fusionados | 0 / 1 |
| Cobertura de pruebas | Sin porcentaje verificado |
| Última actualización | 2026-09-15 |

Corte del 17 de diciembre de 2026 sobre [`main` · e49209a](https://github.com/BryanGrogan24/08-09-2026-Lenguajes-/commit/e49209a39858bfdc949487fdac968acdc3a3b11b). El recuento incluye los commits alcanzables desde esa revisión, incluidos los del equipo. Las incidencias y los PR corresponden al repositorio completo.

## Reflexión y Aprendizajes

**Habilidad y conceptos aplicados.** La regla recursiva reduce N hasta cero y reconstruye el resultado al volver. Para tres misiones suma 30, 60 y 90. A diferencia de la unificación, `is` necesita que la expresión aritmética de la derecha ya esté instanciada.

**Qué funcionó bien.** Un caso base explícito y una reducción de una unidad permiten explicar cada paso de la suma.

**Qué se podría mejorar.** Añadir pruebas plunit para valores negativos, cero y argumentos sin instanciar.
