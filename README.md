# LOMP

**LOMP** es un lenguaje de programación construido estrictamente desde cero, sin dependencias externas, sin librerías de terceros y sin utilizar ningún lenguaje de programación previo para su desarrollo.

Este proyecto abarca toda la cadena de herramientas (toolchain) necesaria para llevar el código desde la abstracción hasta el silicio, diseñando y construyendo nuestro propio ensamblador y compilador directamente mediante manipulación de bajo nivel (código máquina, binario y hexadecimal).

---

## Filosofía y Reglas del Proyecto

El objetivo principal de LOMP es comprender y dominar la arquitectura de computadoras y la creación de lenguajes en su forma más pura:

* **Cero Dependencias:** No se utilizan compiladores existentes (como GCC, Clang o LLVM), ni intérpretes, ni herramientas de generación de analizadores (como Lex/Yacc).
* **Bootstrap Manual:** Las herramientas base se escriben directamente inyectando instrucciones en formato hexadecimal y binario para la arquitectura objetivo.
* **Control Total:** Desde la gestión de memoria y registros hasta la generación de ejecutables nativos, cada byte está diseñado a mano.

---

## Arquitectura del Toolchain

El ecosistema de LOMP se divide en tres fases fundamentales de desarrollo:

1. **Núcleo Binario / Hexadecimal:** Creación de los primeros binarios ejecutables directamente mediante editores hexadecimales para sentar las bases del sistema.
2. **Ensamblador Nativo (`lasm`):** Un ensamblador propio capaz de traducir mnemónicos de bajo nivel a código máquina puro.
3. **Compilador LOMP (`lompc`):** El compilador oficial del lenguaje, escrito utilizando nuestras propias herramientas previas para alcanzar el *self-hosting* (autocompilación).

---

## Estructura del Repositorio

```text
LOMP/
├── bootstrap/      # Binarios iniciales y volcados hexadecimales hechos a mano
├── docs/           # Especificaciones de arquitectura, opcodes y sintaxis de LOMP
├── assembler/      # Código fuente y especificaciones del ensamblador propio
├── compiler/       # Diseño y construcción del compilador LOMP
└── README.md       # Documentación principal del proyecto
```

---

## Hoja de Ruta (Roadmap)

- [x] Inicialización del repositorio y definición de objetivos.
- [ ] Definición de la arquitectura objetivo y formato de ejecutable (ej. ELF / PE / Binario plano).
- [ ] Creación del primer generador binario en hexadecimal puro.
- [ ] Desarrollo del ensamblador nativo de LOMP.
- [ ] Definición de la gramática y sintaxis oficial de LOMP.
- [ ] Desarrollo de la primera versión del compilador (`lompc`).
- [ ] Lograr el *self-hosting* (compilar LOMP usando LOMP).

---

## Estado Actual

**Fase 0: Fundación.** El repositorio está listo y nos encontramos documentando las especificaciones de bajo nivel antes de escribir los primeros bytes del *bootstrap*.

---

## Licencia

Este proyecto se encuentra bajo la licencia [MIT](LICENSE).

