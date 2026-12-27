# Guía de Cerámica Utilitaria · ARA 4938

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4938/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4938/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Cerámica Utilitaria logo">

**Guía interactiva de cerámica utilitaria con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de cerámica utilitaria con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso construible, no toda la habitación: quien llega aprende terminando un ensamble bien hecho, con la guía abierta junto al banco.
- Una taza es asa, borde y peso: tornea piezas de prueba, hornéalas, bebe en ellas una semana y ajusta la forma antes de esmaltar la tanda.
- El progreso es información, no presión: una semana de taller más lenta es un dato para el plan, y el tiempo de curado y el descanso de manos y ojos van antes que la prisa por la entrega.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, tus planos, tus fotos de la casa o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:49380> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (piezas de cerámica)** = `26.0`
- **Temas ya cubiertos** = `6.5`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `8.0`

Salidas:

- **Temas restantes**: `19.5`
- **Necesario por semana**: `2.44`
- **Proyección de cubiertos**: `14.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4938 demo
Functional Ceramics Guide
{"agent": "ara4938", "name": "Functional Ceramics Guide", "inputs": [26.0, 6.5, 1.0, 8.0], "result": [19.5, 2.44, 14.5, 25.0]}
$ ./bin/ara4938 calculate 26.0 6.5 1.0 8.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4938","port":49380}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus planos y fotos de la casa nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y los planos y fotos de la casa quedan solo en este dispositivo. Respeta los derechos de diseño; usa planos comerciales bajo su licencia. Estructura, electricidad y gas son trabajo de profesionales habilitados. Una taza es asa, borde y peso: tornea piezas de prueba, hornéalas, bebe en ellas una semana y ajusta la forma antes de esmaltar la tanda.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (49xx · Diseño, Objetos e Interiores).
