# Práctica 6 – Automatización de pruebas con GitHub Actions

Programa sencillo con las funciones `sumar(a, b)` y `esPar(numero)` y sus pruebas con el módulo integrado `node:test`.

## Cómo ejecutar las pruebas en local
```
npm test
```

## Integración continua
El flujo `.github/workflows/pruebas.yml` se ejecuta en cada `push`: descarga el repositorio, prepara Node.js 22 y ejecuta `npm test`.

Equipo Zenit · Ingeniería de Software · ITP
