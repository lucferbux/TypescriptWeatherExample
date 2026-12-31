# AGENTS.md · TypescriptWeatherExample

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

Ejemplo de clase: una app del tiempo en TypeScript con Webpack y Sass, sin framework.

## Estructura

- `src/networking`: llamada a la API
- `src/dom-manipulation`: pintado
- `src/mock/response.ts`: respuesta de ejemplo

## Comandos

```bash
npm ci
npm run dev
npm run build
```

## Reglas

- Es material docente: prima que se entienda. No refactorices ni cambies de librería sin que se pida.
- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.
