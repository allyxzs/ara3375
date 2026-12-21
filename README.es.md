# Matemática del dinero · Explorador · ARA 3375

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Explora presupuestos y cambio término a término: término n, suma acumulada, promedio y el siguiente.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Explora presupuestos y cambio término a término: término n, suma acumulada, promedio y el siguiente. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Escribe los tres primeros términos a mano antes de confiar en la fórmula.
- El promedio de una sucesión aritmética es el término del medio: verifícalo.
- Un paso negativo convierte el crecimiento en cuenta atrás; pruébalo.
- Escalar cada término escala la suma por el mismo factor.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33750> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Primer término** = `20.0`
- **Paso entre términos** = `1.0`
- **Cuántos términos** = `10.0`
- **Factor de escala** = `1.0`

Salidas:

- **Último término**: `29.0`
- **Suma de términos**: `245.0`
- **Término promedio**: `24.5`
- **Siguiente término**: `30.0`

```console
$ ./bin/ara3375 demo
Money Math Explorer
{"agent": "ara3375", "name": "Money Math Explorer", "inputs": [20.0, 1.0, 10.0, 1.0], "result": [29.0, 245.0, 24.5, 30.0]}
$ ./bin/ara3375 calculate 20.0 1.0 10.0 1.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3375","port":33750}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
