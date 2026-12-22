---
version: alpha
name: Musila
description: >-
  Sistema de diseño de Musila, la plataforma especializada para descubrir y
  comercializar canciones inéditas. Rojo de marca para la acción, crema cálido
  como lienzo y verde profundo como ancla de confianza. Oswald para títulos,
  Caveat como acento expresivo y Roboto para lectura.
colors:
  primary: "#EC0B0B"
  on-primary: "#FFFFFF"
  primary-hover: "#C90909"
  primary-active: "#A60707"
  primary-container: "#FDE7E7"
  on-primary-container: "#8A0606"
  secondary: "#F2F4CB"
  on-secondary: "#14342B"
  secondary-container: "#F8F9E4"
  tertiary: "#14342B"
  on-tertiary: "#FFFFFF"
  tertiary-hover: "#0F2821"
  tertiary-container: "#DCE6E2"
  on-tertiary-container: "#14342B"
  neutral: "#5C6B66"
  error: "#A60707"
  on-error: "#FFFFFF"
  success: "#14342B"
  focus-ring: "#EC0B0B"
  light:
    surface: "#FFFFFF"
    surface-warm: "#FBFBEF"
    surface-container: "#F2F4CB"
    surface-container-low: "#F8F9E4"
    on-surface: "#14342B"
    on-surface-variant: "#5C6B66"
    outline: "#D6DACD"
    outline-strong: "#9AA59F"
  dark:
    surface: "#0B1E19"
    surface-warm: "#10271F"
    surface-container: "#14342B"
    surface-container-low: "#0F2821"
    on-surface: "#F2F4CB"
    on-surface-variant: "#B9C2B4"
    outline: "#2A4A40"
    outline-strong: "#4F6E63"
typography:
  headline-display:
    fontFamily: Oswald
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Oswald
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.005em
  headline-md:
    fontFamily: Oswald
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.15
  headline-sm:
    fontFamily: Oswald
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.2
  accent-lg:
    fontFamily: Caveat
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.1
  accent-md:
    fontFamily: Caveat
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.15
  body-lg:
    fontFamily: Roboto
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Roboto
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Roboto
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: Roboto
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.01em
  label-md:
    fontFamily: Roboto
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Roboto
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.04em
  overline:
    fontFamily: Oswald
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.12em
  sm:
    headline-display:
      fontFamily: Oswald
      fontSize: 40px
      fontWeight: 700
      lineHeight: 1.08
    headline-lg:
      fontFamily: Oswald
      fontSize: 30px
      fontWeight: 600
      lineHeight: 1.12
rounded:
  none: 0px
  sm: 6px
  md: 10px
  lg: 16px
  xl: 24px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  sm-gutter: 16px
  sm-margin: 16px
  lg-gutter: 24px
  lg-margin: 32px
  container-max: 1280px
  reading-max: 720px
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
  playback-feedback:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.4, 0.64, 1)
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: 12px
    height: 44px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
  button-secondary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: 12px
    height: 44px
  button-secondary-hover:
    backgroundColor: "{colors.tertiary-hover}"
  button-outline:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.tertiary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: 12px
    height: 44px
  button-ghost:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.tertiary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 8px
    height: 36px
  button-destructive:
    backgroundColor: "{colors.error}"
    textColor: "{colors.on-error}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: 12px
    height: 44px
  button-play:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    size: 48px
  input-default:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 12px
    height: 44px
  input-error:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.error}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
  card-track:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 16px
  card-feature:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  chip-genre:
    backgroundColor: "{colors.light.surface-container-low}"
    textColor: "{colors.tertiary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 8px
    height: 28px
  chip-genre-selected:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
  badge-status:
    backgroundColor: "{colors.tertiary-container}"
    textColor: "{colors.on-tertiary-container}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 4px
  badge-highlight:
    backgroundColor: "{colors.primary-container}"
    textColor: "{colors.on-primary-container}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 4px
  nav-sidebar:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.secondary}"
    typography: "{typography.label-md}"
    width: 264px
  nav-item-active:
    backgroundColor: "{colors.tertiary-hover}"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.md}"
  player-bar:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
    height: 72px
  tooltip:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.secondary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 8px
---

# Musila — DESIGN.md

> Fuente de verdad: [manual de marca](https://github.com/Sacorreal/musila-base-conocimiento/blob/main/marketing/manual-de-marca.md) de la base de conocimiento. Formato: [especificación DESIGN.md](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md) (versión `alpha`).
>
> El manual define la paleta (rojo, crema, verde), las tres tipografías, la voz y los arquetipos. **No define** escalas tipográficas, radios, espaciado, sombras, movimiento, combinaciones de color ni reglas de contraste (sección 9 del manual). Esos tokens son una **propuesta derivada** en este documento, construida únicamente a partir de los colores y fuentes del manual (tintes y sombras de los tres colores, más blanco). Si la marca publica una definición oficial, prevalece sobre este archivo.

## Overview

Musila es una plataforma especializada para descubrir y comercializar canciones inéditas. Conecta a **compositores** con **intérpretes** y **productores musicales**, y pone por delante el respeto por los derechos de autor, la protección de las obras y la trazabilidad de los acuerdos.

La personalidad visual sigue los arquetipos del manual:

- **El Cuidador (70 %)** — protección, calidez, paciencia, tranquilidad. La interfaz se siente ordenada, legible y predecible: superficies claras y cálidas, jerarquía evidente, estados explícitos y ningún sobresalto. Es lo que el usuario percibe al revisar una licencia, un contrato o un pago.
- **El Creador (30 %)** — creatividad, imaginación, expresión. La energía aparece en momentos concretos: el rojo de marca en la acción principal, Caveat como trazo manuscrito en titulares de acento, portadas y ondas de audio protagonistas en el descubrimiento.

La respuesta emocional buscada es **"mi música está en buenas manos, y aquí pasan cosas emocionantes"**. Es divertida y alegre, pero confiable ante todo. Densidad media: espaciosa en descubrimiento y marketing, más compacta (sin saturar) en paneles, dashboards y flujos de licenciamiento.

## Colors

La paleta parte de los tres colores oficiales del manual. Ningún color fuera de ellos (salvo blanco) entra en la interfaz; los demás tokens son tintes o sombras derivados.

- **Rojo Musila — Primary (#EC0B0B):** color principal y del logotipo. Es la **acción**: botón primario, reproducir, el CTA más importante de cada pantalla, el foco de teclado y los acentos de marca. Se usa con moderación para que no pierda fuerza. Hover `#C90909`, presionado `#A60707`.
- **Crema — Secondary (#F2F4CB):** el **lienzo cálido**. Fondos de secciones destacadas, tarjetas de feature, contenedores suaves y el texto sobre verde. Hace que la plataforma se sienta más humana y "de estudio" que un SaaS de blanco puro.
- **Verde profundo — Tertiary (#14342B):** el **ancla de confianza**. Texto principal, navegación lateral, barra del reproductor, botones secundarios y estados de éxito. Es el color del Cuidador.
- **Neutral (#5C6B66):** gris verdoso derivado del verde para texto secundario, metadatos (duración, BPM, fecha) y bordes fuertes.
- **Error (#A60707):** rojo oscurecido, distinto del rojo de acción. Siempre va con icono y texto, nunca solo con color.

**Superficies.** Modo claro: blanco (`surface`), crema muy suave (`surface-warm`, `surface-container-low`) y crema plena (`surface-container`). Modo oscuro: escala de verdes profundos con texto crema. No existe un modo oscuro gris o negro neutro: el oscuro de Musila es verde.

**Contraste (WCAG 2.1, calculado):**

| Combinación | Ratio | Uso permitido |
|---|---:|---|
| Verde `#14342B` sobre blanco | 13.5:1 | Todo texto |
| Verde sobre crema `#F2F4CB` | 11.9:1 | Todo texto |
| Blanco sobre rojo `#EC0B0B` | 4.55:1 | Texto de botón (≥ 14px medium) |
| Rojo sobre blanco | 4.55:1 | Enlaces y texto ≥ 14px |
| Rojo sobre crema | 4.0:1 | **Solo** texto grande (≥ 24px o ≥ 19px bold) e iconos |
| Rojo sobre verde | 3.0:1 | **Evitar** para texto; solo elementos gráficos grandes |

## Typography

Tres familias con roles estrictos, según la jerarquía del manual:

- **Oswald — títulos y logotipo.** Condensada y con presencia, como un cartel de concierto. Se usa en `headline-*` y en `overline` (mayúsculas con tracking amplio para etiquetas de sección como "NUEVAS CANCIONES"). Nunca en párrafos.
- **Caveat — display y acento.** El trazo manuscrito del Creador, como una nota en el margen de una partitura. Va en frases cortas de acento ("tu próxima canción", "hecho a mano"), subtítulos de hero y momentos celebratorios. Tamaño mínimo 22px, máximo una línea o frase por bloque y nunca en botones, formularios, tablas ni contenido legal.
- **Roboto — párrafo e interfaz.** Claridad y legibilidad para cuerpo, etiquetas, formularios, tablas, contratos y datos. Usa `font-variant-numeric: tabular-nums` en importes, porcentajes de split y duraciones.

Escala: 13 niveles. Los títulos se reducen en móvil (`typography.sm.*`). Un máximo de dos pesos de Roboto por pantalla (400 y 500).

## Layout

- **Retícula:** 4 columnas fluidas en móvil (margen y gutter 16px) y 12 columnas en escritorio (gutter 24px, margen 32px), con contenedor máximo de 1280px. Los textos largos (licencias, términos, descripciones) se limitan a 720px.
- **Ritmo:** escala base de 4px (`xs` 4 → `3xl` 64). El espacio interno de componentes usa 8/12/16px; entre secciones, 48–64px.
- **Contención:** el contenido relacionado se agrupa en tarjetas con padding generoso (16px en tarjetas de canción, 32px en tarjetas de feature), reforzando el carácter protector del Cuidador.
- **Shell de aplicación:** sidebar verde (264px) a la izquierda, contenido sobre superficie clara y barra de reproductor fija en la parte inferior (72px) cuando hay audio activo.

## Elevation & Depth

La profundidad se logra principalmente con **capas tonales**, no con sombras pesadas: blanco → crema suave → crema → verde. Las tarjetas sobre fondo blanco llevan un borde `outline` de 1px; sobre crema, no necesitan borde.

Las sombras se reservan para elementos que flotan sobre el contenido (menús, popovers, modales, reproductor). Se usa una sombra suave teñida de verde, por ejemplo `0 8px 24px rgba(20, 52, 43, 0.12)`, y nunca negro puro. En modo oscuro la elevación se expresa subiendo un nivel de verde, sin sombra.

## Shapes

Formas **suaves y amables**, coherentes con la calidez del Cuidador:

- Botones, chips, badges y el botón de reproducir son **píldoras** (`rounded.full`).
- Inputs, items de navegación y menús: `rounded.md` (10px).
- Tarjetas de canción: `rounded.lg` (16px). Tarjetas de feature y modales: `rounded.xl` (24px).
- Portadas de canción: `rounded.md`, cuadradas 1:1. Avatares de personas: círculo.
- No se mezclan esquinas rectas y redondeadas en una misma vista.

## Motion & Micro-interaction

El movimiento es **ágil y tranquilo**. El feedback de interacción llega en ~120ms (`state-change`); las superficies que entran desaceleran (`surface-enter`, 240ms) y las que salen aceleran (`surface-exit`, 160ms).

La única licencia expresiva es `playback-feedback`: un leve rebote al pulsar reproducir o marcar favorito, que es el momento alegre del Creador. Nada se anima en bucle salvo la onda o el ecualizador de la pista que suena. Se animan solo `transform` y `opacity`, y se respeta `prefers-reduced-motion` (sin rebotes ni desplazamientos, solo fundidos).

## Voice & Content Strategy

- **Tono:** divertido, alegre y confiable. Cercano y con energía en descubrimiento y onboarding; sereno, claro y preciso en licencias, contratos, pagos y derechos. Sin promesas, certificaciones ni garantías que no estén documentadas.
- **Trato:** tuteo ("Crea tu cuenta", "Sube tu canción").
- **Mayúsculas:** tipo oración en títulos, botones, etiquetas y menús. Las mayúsculas completas se reservan para `overline`.
- **Terminología:** "canción inédita" (no "track" ni "tema" en la UI pública); "compositor", "intérprete" y "productor musical" como los tres públicos; "licencia" y "solicitud de licencia" para el uso comercial; "derechos de autor" siempre explícito. Las obras son **del compositor**: nunca se redacta como si Musila fuera su dueña.
- **Botones:** verbo más resultado ("Publicar canción", "Solicitar licencia", "Aprobar solicitud"), nunca "OK" o "Enviar" a secas.
- **Estados vacíos, de carga y de error:** el vacío explica qué va ahí y ofrece el CTA para crearlo. El error dice qué falló y qué hacer después, con calma y sin culpar al usuario. La carga usa skeletons con la forma del contenido.
- **Números y fechas:** formato es-CO. Moneda con símbolo y separador de miles (`$ 120.000 COP`), porcentajes con espacio (`50 %`), fechas largas en contenido ("22 de diciembre de 2026") y `DD/MM/AAAA` en tablas.

## Components

Los tokens de `components` en el front matter son la referencia normativa. Las variantes `-hover`, `-active` y `-selected` heredan las propiedades no declaradas de su componente base.

- **Botones:** `button-primary` (rojo; una sola acción principal por vista), `button-secondary` (verde; acciones de confianza como "Firmar" o "Aprobar"), `button-outline` (borde verde 1.5px), `button-ghost` (acciones terciarias), `button-destructive` (error) y `button-play` (círculo rojo de 48px con icono blanco). Altura mínima de 44px como área táctil.
- **Inputs:** fondo blanco, borde `outline` de 1px, que pasa a `focus-ring` de 2px al enfocar. En error, borde y mensaje `error` con icono. La etiqueta va siempre visible encima (nunca solo placeholder).
- **Tarjeta de canción (`card-track`):** portada 1:1, título en `label-lg`, compositor en `body-sm` `neutral`, chips de género y `button-play` superpuesto a la portada al hacer hover o focus.
- **Tarjeta de feature (`card-feature`):** fondo crema, título Oswald y, opcionalmente, una frase de acento en Caveat. Para programas, planes y destacados.
- **Chips de género:** píldoras crema suave con texto verde; seleccionadas, verde con texto blanco. Ningún género es más prominente que otro (valor de inclusión musical).
- **Badges:** `badge-status` (verde: aprobado, activo, protegido) y `badge-highlight` (rojo suave: nuevo, destacado).
- **Navegación:** sidebar verde con texto crema, item activo en verde más oscuro con indicador rojo de 3px a la izquierda.
- **Reproductor:** barra verde fija abajo, progreso en rojo y texto crema.
- **Tooltip:** verde con texto crema, `rounded.sm` y 400ms de retardo de aparición.
- **Logotipo:** usar siempre los archivos originales de [`/marketing/logos/`](https://github.com/Sacorreal/musila-base-conocimiento/tree/main/marketing/logos). El logo principal es rojo. Área de seguridad, tamaño mínimo y usos incorrectos no están definidos en el manual: no los inventes.

## Do's and Don'ts

- **Do** usa el rojo solo para la acción más importante de cada pantalla y para reproducir.
- **Do** usa el verde para todo lo que comunique confianza: navegación, textos, aprobaciones y estados legales.
- **Do** mantén contraste WCAG AA (4.5:1 en texto normal) y consulta la tabla de contraste antes de combinar colores.
- **Do** acompaña siempre los estados (error, éxito, protegido) con icono y texto, no solo con color.
- **Do** da a cada compositor y su obra el protagonismo visual: nombre del autor siempre visible junto a la canción.
- **Don't** pongas texto rojo pequeño sobre crema ni texto rojo sobre verde.
- **Don't** uses Caveat en párrafos, botones, formularios, tablas, datos ni textos legales.
- **Don't** introduzcas colores o tipografías fuera del manual (azules, morados, Plus Jakarta Sans, etc.).
- **Don't** uses el rojo de marca (`primary`) para errores; para eso está `error`.
- **Don't** mezcles esquinas rectas y redondeadas ni uses más de dos pesos de Roboto en una vista.
- **Don't** escribas copy que prometa garantías, certificaciones o procesos legales no documentados.
