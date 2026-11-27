# Vista de prueba · Calendario de Adviento 2026

Esta es la **versión de prueba** del [Calendario de Adviento 2026](https://github.com/ABSanxd/christmas-calendar).

Es exactamente la misma aplicación, pero con la **simulación de fecha activada**:
puedes abrir cualquier día antes de que llegue el Adviento y recorrerlo todo.

> ### ➡️ [Abre la vista de prueba](https://absanxd.github.io/christmas-calendar-preview/)
>
> **https://absanxd.github.io/christmas-calendar-preview/**

## Cómo usarla

Añade el parámetro `fecha` a la URL con el día que quieras ver:

```
https://absanxd.github.io/christmas-calendar-preview/?fecha=2026-12-13   # Gaudete
https://absanxd.github.io/christmas-calendar-preview/?fecha=2026-12-24   # Nochebuena
https://absanxd.github.io/christmas-calendar-preview/?fecha=2026-11-29   # primer domingo
```

Si entras **sin** el parámetro, se comporta como el calendario normal: se abre
un día por día según la fecha real.

## El calendario de verdad

Este repositorio es solo una vista de prueba. El calendario que se usa durante
el Adviento está aquí:

**https://absanxd.github.io/christmas-calendar/**

## Nota técnica

La diferencia entre los dos está en una bandera de compilación:

| Build | Comando | Simulación de fecha |
| --- | --- | --- |
| Calendario real | `npm run build` | No (se elimina al compilar) |
| Vista de prueba | `npm run build:demo` | Sí (`VITE_ALLOW_DATE_SIMULATION=true`) |

Cuando termine el Adviento, este repositorio se puede borrar sin tocar nada del
calendario principal.

## Cómo actualizarlo

Desde el repositorio principal:

```bash
node scripts/sync-preview.mjs <carpeta-de-este-repo>
```

Copia el código, lo sube aquí y GitHub Actions vuelve a publicar la vista de
prueba.
