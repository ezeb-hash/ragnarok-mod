# RAGNARÖK: THE NINE REALMS — v0.2.0 (Forge 1.20.1 + GeckoLib 4)

## Estado
**No compilado ni probado en el juego.** Solo se ha probado la lógica de `core/` (tools/CoreTests.java)
y la sintaxis del resto. Es normal que la primera compilación requiera correcciones.

## Compilar
Opción A (sin instalar nada): sube la carpeta a un repositorio de GitHub (incluida `.github`).
En la pestaña Actions, descarga el artefacto `ragnarok-jar`.

Opción B: JDK 17 y Gradle 8.8. En la carpeta del proyecto: `gradle build` (JAR en `build/libs`)
o `gradle runClient` para probar. También puedes copiar `gradlew` y `gradle/` del MDK de Forge 1.20.1.

## Instalar
Forge 47.4.x, y en `mods/` el JAR de este mod y el de GeckoLib 4 para Forge 1.20.1.
Configuración: `config/ragnarok-common.toml`.

## Uso
- El altar aparece a 12 bloques al este del spawn (`/ragnarok estado` muestra las coordenadas).
- Clic en el pedestal: elegir patronazgo. La runa personal o la tecla K abren Yggdrasil.
- En el árbol: clic desbloquea o asigna; con el ratón sobre un nodo, pulsa una tecla de habilidad para ponerlo
  en ella; clic derecho lo quita.
- Habilidades: R, Z, V, G, B, N (cambiables en Opciones > Controles).
- Fenrir: fabrica el Cuerno de Gleipnir y úsalo de noche a cielo abierto.
    Receta (filas): hueso, cadena, hueso / lingote de hierro, bloque de oro, lingote de hierro / hueso, cadena, hueso.
- Brasero rúnico: lingote, carbón, lingote / _, adoquín, _ / 3 adoquines.
- Admin: `/ragnarok runa|favor|caceria|jefe|reiniciarpatron`.

## Incluido en 0.2.0
200 habilidades (activas y pasivas), 6 casillas simultáneas con barra en pantalla, árbol Yggdrasil,
dibujo propio para las 13 runas, brasero rúnico y el jefe Fenrir (3 fases).

## Pendiente
Efectos de estado propios (ahora se usan los de Minecraft), partículas y sonidos propios, música,
eventos, otras criaturas, dimensiones, Codex y guerra final.
