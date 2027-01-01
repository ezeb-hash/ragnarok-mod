# RAGNARÖK: THE NINE REALMS — v0.1.0 (Forge 1.20.1 + GeckoLib 4)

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
- Clic en el pedestal: elegir patronazgo. La runa personal abre el árbol.
- En el árbol: clic para desbloquear o equipar. Tecla R: usar la mecánica.
- Admin: `/ragnarok runa|favor|caceria|reiniciarpatron`.

## Incluido
- Altar con pedestal GeckoLib (la estructura alrededor usa bloques vanilla) y protegido.
- 13 runas diarias: sorteo ponderado sin repeticiones recientes, historial, aviso gráfico.
  Efecto: doble favor ese día a los seguidores; la de Fenrir inicia la Cacería.
- 10 patronazgos, runa personal, 5 rangos, árboles de 20 nodos con interfaz.
- 22 mecánicas con efecto: 7 de Thor, 7 de Fenrir y 1 de cada uno de los otros ocho. Las demás 178 salen como pendientes.
- Cacería de Fenrir.
- Draugr con modelo, animaciones (reposo, andar, ataque, muerte) y aparición natural.
- Cronología: etapas 1 a 5 y cuenta regresiva persistente.

## Pendiente
178 mecánicas; Fenrir, Jörmungandr, Nidhöggr, gigantes, trolls y elfos como criaturas; maldiciones;
eventos; dimensiones; Codex; bandos y guerra final; interfaces de historial y cronología;
sonidos propios (ahora vanilla); arte definitivo (las texturas son provisionales).
El favor por exploración y desafíos tampoco existe aún: se gana combatiendo y cazando.

## Siguiente paso propuesto
1. Compilar y probar, corrigiendo errores.
2. Completar las 20 mecánicas de Thor y Fenrir.
3. Criatura y jefe Fenrir. 4. Maldiciones y eventos. 5. Codex. 6. Dimensiones. 7. Ragnarök.
