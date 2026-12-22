# Auditoría del Orden de Foco · ARA 3840

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Auditoría del Orden de Foco logo">

**Evaluador de accesibilidad en teclado y atajos con lista local e informe exportable.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Evaluador de accesibilidad en teclado y atajos con lista local e informe exportable. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Una lista es un punto de partida, no una auditoría profesional de accesibilidad: prueba con personas reales y tecnología de apoyo.
- Corrige primero las barreras críticas: un bloqueo puede excluir a alguien por completo.
- Registra el paso exacto donde aparece la barrera para poder verificar la corrección.
- La tasa de aprobación solo mejora cuando los mismos ítems se revisan tras la corrección.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:38400> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Ítems de la lista revisados** = `36.0`
- **Ítems aprobados** = `22.0`
- **Barreras críticas encontradas** = `3.0`
- **Minutos para corregir un ítem** = `23.0`

Salidas:

- **Tasa de aprobación (%)**: `61.11`
- **Ítems por corregir**: `14.0`
- **Tiempo estimado de corrección (min)**: `322.0`
- **Parte crítica de los fallos (%)**: `21.43`

```console
$ ./bin/ara3840 demo
Focus Order Audit
{"agent": "ara3840", "name": "Focus Order Audit", "inputs": [36.0, 22.0, 3.0, 23.0], "result": [61.11, 14.0, 322.0, 21.43]}
$ ./bin/ara3840 calculate 36.0 22.0 3.0 23.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3840","port":38400}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación y práctica, no auditoría profesional de accesibilidad ni consejo de salud: cada número lo escribes tú, la demo es determinista sin conexión y ninguna tecnología de apoyo, lector de pantalla, subtitulado o servicio de lengua de señas corre dentro de este agente. La accesibilidad real se verifica con personas con discapacidad usando su propia tecnología; los deberes legales (por ejemplo afirmaciones de conformidad WCAG o la ley local de accesibilidad) piden profesionales cualificados y fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
