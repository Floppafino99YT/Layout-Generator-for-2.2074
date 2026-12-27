# Port de Layout Generator a Geometry Dash 2.2074 (Android64)

Esta copia del proyecto está configurada para compilar únicamente la variante Android de 64 bits.

## Cambios aplicados

- `mod.json`: Geode SDK fijado en `4.10.2`.
- `mod.json`: objetivo de Geometry Dash fijado en `2.2074` para Android.
- `mod.json`: dependencia `geode.node-ids` fijada en `v1.21.1`, cuya metadata declara soporte para GD `2.2074` y Geode `4.6.0`.
- Workflow de GitHub Actions reducido a una compilación `Android64`, usando el SDK indicado por `mod.json` (`sdk: given`).

## Compilar localmente

Se requiere Geode CLI, Android NDK y los binarios del SDK de Android64 para Geode 4.10.2. En la carpeta del proyecto: 

```sh
geode sdk install-binaries -p android64
geode build -p android64
```

El paquete `.geode` se genera en la carpeta `build-android64`.

## Compilar con GitHub Actions

1. Sube esta carpeta a un repositorio de GitHub.
2. Abre la pestaña **Actions**.
3. Selecciona **Build Layout Generator (Android64 - GD 2.2074)**.
4. Pulsa **Run workflow**.
5. Al terminar, descarga el artefacto `geode-build-android64` generado por la acción.

## Límite de esta entrega

Esta carpeta contiene el código fuente y la configuración de compilación, no un binario Android64 compilado. Para obtener un `.geode` instalable hace falta ejecutar la compilación con el SDK de Geode 4.10.2 y el NDK de Android. El entorno de preparación de esta entrega no tiene el SDK de Geode ni el Android NDK y no tiene acceso de red para descargarlos; por eso no se ha reutilizado el binario de 2.2081 ni se ha cambiado solo el manifiesto, lo que no sería una adaptación binaria válida.
