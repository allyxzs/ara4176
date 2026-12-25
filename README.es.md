# Organizador de Mascota Mayor · ARA 4176

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4176/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4176/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Mascota Mayor logo">

**Organizador de mascota mayor con fichas, registros, documentos y responsabilidades compartidas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Organizador de mascota mayor con fichas, registros, documentos y responsabilidades compartidas. La demo es sin conexión y determinista: misma entrada, misma salida, siempre.

- Un solo lugar para los registros vence a cinco chats dispersos: anota quién hace qué y guarda los originales bajo tu control.
- Los cambios de la edad merecen controles veterinarios regulares: apetito, peso, movilidad o conducta distintos en una mascota mayor son motivo para agendar una visita, no esperar.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, nunca una falla de cuidado.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu mascota o ti se envía a ningún lugar.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:41760> — inglés por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Registros para organizar** = `14.0`
- **Ya organizado** = `5.0`
- **Organizado por semana** = `2.0`
- **Semanas para terminar** = `6.0`

Salidas:

- **Registros restantes**: `9.0`
- **Necesario por semana**: `1.5`
- **Proyección de organizados**: `14.0`
- **Organizado hasta aquí (%)**: `35.71`

```console
$ ./bin/ara4176 demo
Senior Pet Care Organizer
{"agent": "ara4176", "name": "Senior Pet Care Organizer", "inputs": [14.0, 5.0, 2.0, 6.0], "result": [9.0, 1.5, 14.0, 35.71]}
$ ./bin/ara4176 calculate 14.0 5.0 2.0 6.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4176","port":41760}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (inglés por defecto, PT, ES, preferencia guardada en `localStorage`) va integrada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las pruebas fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Los datos de tu mascota y tuyos nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: no sustituye al veterinario y no da diagnóstico ni tratamiento. Las decisiones de salud son con tu veterinario; en una emergencia, busca atención veterinaria de inmediato. Los cambios de la edad merecen controles veterinarios regulares: apetito, peso, movilidad o conducta distintos en una mascota mayor son motivo para agendar una visita, no esperar.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (cálculo central con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, un diff del gráfico y una compilación limpia.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (41xx · Mascotas, Animales Domésticos y Cuidado Animal).
