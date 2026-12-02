# Open Design System Lab — Waypoint
## Foundations v0.1 · Registro consolidado de decisiones

**Fecha de consolidación:** 20 de noviembre de 2026  
**Estado:** Foundations definidas; pruebas y contratos específicos por componente pendientes.  
**Propósito:** registrar lo decidido en la fase de diseño antes de transformar las foundations en tokens estructurados.  
**Fuente de verdad prevista:** repositorio GitHub y archivos canónicos de tokens en formato DTCG; **este registro es un documento de traspaso y decisiones, no una segunda fuente canónica**.

### Convenciones de estado

- **Aprobado:** decisión aceptada para Waypoint v0.1.
- **Candidato de uso / pendiente de prueba:** regla o aplicación inicialmente planteada; validar durante la creación de componentes.
- **Diferido:** fuera del alcance de v0.1 salvo evidencia de necesidad.

---

## 1. Dirección de identidad

**Aprobado:** identidad propia con base neutral; dirección visual **Waypoint — tecnología + movimiento**. El sistema debe ser reutilizable para diferentes productos, no una identidad exclusiva de **Road Trip Colombia**. Este segundo proyecto servirá para aplicar y poner a prueba Open Design System Lab v0.1, y podrá incorporar identidad específica sin forzar cambios arbitrarios en las foundations del DS.

**Alcance de v0.1:** tema claro. No se implementan dark mode, múltiples temas de marca ni motion avanzado sin un caso justificado.

## 2. Color Foundation

### 2.1 Escalas cromáticas aprobadas

**Familias:** Indigo, Neutral, Orange. Niveles 50–900; blanco global `#FFFFFF` (nivel 0 conceptual, no repetido como tonalidad de cada familia).

| Nivel | Indigo | Neutral | Orange |
|---|---|---|---|
| 50 | `#F0F2FC` | `#F4F5F8` | `#FFF6F0` |
| 100 | `#DEE3F8` | `#E8EAF0` | `#FFE9DA` |
| 200 | `#BDC9F0` | `#D5D9E3` | `#FDD1B6` |
| 300 | `#97A9E8` | `#B8BFCF` | `#F6B78F` |
| 400 | `#758BD8` | `#929CAD` | `#ED9963` |
| 500 | `#5468C7` | `#657084` | `#D9814A` |
| 600 | `#485EC1` | `#566075` | `#C76C36` |
| 700 | `#3749A2` | `#444D60` | `#AC5425` |
| 800 | `#2D3B82` | `#343B4D` | `#8F411D` |
| 900 | `#252F64` | `#272B3A` | `#713317` |

**Colores identificadores:** Indigo 600 `#485EC1` (principal); Neutral 50 `#F4F5F8` (superficie clara); Neutral 900 `#272B3A` (texto oscuro); Orange 400 `#ED9963` (acento expresivo); Orange 700 `#AC5425` (acento funcional sobre superficies claras).

### 2.2 Roles semánticos base aprobados

Los nombres a continuación expresan roles; su **sintaxis exacta como claves DTCG aún se formalizará en Tokens v0.1**.

| Rol conceptual | Referencia | HEX | Uso |
|---|---|---|---|
| `background.default` | White | `#FFFFFF` | Fondo base |
| `background.subtle` | Neutral 50 | `#F4F5F8` | Superficies suaves |
| `text.primary` | Neutral 900 | `#272B3A` | Texto principal |
| `text.secondary` | Neutral 600 | `#566075` | Texto secundario habitual |
| `text.accent` | Orange 700 | `#AC5425` | Texto acentuado, no texto secundario general |
| `action.primary` | Indigo 600 | `#485EC1` | Acción primaria |
| `action.on-primary` | White | `#FFFFFF` | Texto sobre acción primaria |
| `accent.default` | Orange 400 | `#ED9963` | Acento expresivo |
| `accent.on-default` | Neutral 900 | `#272B3A` | Texto sobre acento naranja |
| `border.subtle` | Neutral 100 | `#E8EAF0` | Divisores y bordes decorativos |
| `border.default` | Neutral 400 | `#929CAD` | Contenedores y bordes no esenciales |
| **`border.control`** | **Neutral 500** | **`#657084`** | Bordes que identifican campos y controles |
| `focus.ring` | Indigo 600 | `#485EC1` | Indicador de foco, sujeto a validación de implementación |
| `surface.disabled` | Neutral 200 | `#D5D9E3` | Superficie inactiva |
| `text.disabled` | Neutral 500 | `#657084` | Texto inactivo; contraste y legibilidad por componente pendientes |

**Precisión:** `border.control` en Neutral 500 fue elegido explícitamente frente a Neutral 300/400 para garantizar suficiente contraste sobre blanco. Neutral 100 y 400 no sustituyen ese borde cuando el contorno es necesario para reconocer el control. El naranja 600 **no** se usa como `text.secondary` general.

### 2.3 Colores de feedback aprobados

**Los colores son familias; success, warning, error e info son roles semánticos.**

| Rol | Fondo suave | Sólido | Texto/icono sobre fondo suave |
|---|---|---|---|
| Success (verde) | `#EAF6EF` | `#287653` | `#1F6247` |
| Warning (ámbar) | `#FFF3DD` | `#E8B64A` | `#99621A` |
| Error (rojo) | `#FFF0F2` | `#B83F55` | `#9E2D43` |
| Info (azul) | `#EAF3FC` | `#246AA5` | `#1D568A` |

**Reglas:** no confundir el naranja de marca con warning; separar el azul informativo del índigo de acción primaria; combinar color con texto/iconografía significativa. **No** generar escalas de diez tonos para los cuatro feedback sin necesidad real.

### 2.4 Estados e interacción — pautas candidatas, no contratos cerrados

La usuaria decidió **validar las reglas cuando existan componentes**, por lo que esta sección registra la propuesta de partida, no aprobación definitiva de la implementación.

| Estado | Pauta inicial |
|---|---|
| Default | Color del rol semántico base |
| Hover | Una tonalidad más oscura cuando proceda; para Button primario, Indigo 700 `#3749A2` |
| Pressed | Oscurecimiento adicional cuando corresponda; para Button primario, Indigo 800 `#2D3B82` |
| Focus visible | Anillo Indigo 600; propuesta de 2 px con separación de 2 px y activación por `:focus-visible`; no confundir con selección |
| Selected | Estilo persistente + señal visual no dependiente solo del color; según componente |
| Disabled | Superficie Neutral 200; texto Neutral 500 como base; sin interacción; evaluar legibilidad |
| Error en campo | Borde del rol de error + mensaje/ícono; focus y error pueden coexistir |

**Pendiente de prueba:** contraste real de textos/bordes/iconos/indicadores, navegación por teclado, estados simultáneos, ampliación de texto y recorte de focus en Button, Text Input, Alert y otros componentes al construirlos. Color Foundation queda definida, **no certificada como sistema accesible completo**.

---

## 3. Typography Foundation

**Familia aprobada:** **Manrope**. Una sola familia tipográfica y una sola escala para móvil y escritorio. Fallback genérico `sans-serif` (cadena final por definir en código).

| Rol | Tamaño | Line-height | Peso | Uso |
|---|---:|---:|---:|---|
| `display.small` | 32 px | 40 px | 700 (Bold) | Pantallas destacadas, uso excepcional |
| `heading.page` | 24 px | 32 px | 600 (Semibold) | Título principal de pantalla |
| `heading.section` | 20 px | 28 px | 600 (Semibold) | Título de sección |
| `heading.subsection` | 18 px | 24 px | 600 (Semibold) | Subsección |
| `body.default` | 16 px | 24 px | 400 (Regular) | Lectura principal |
| `body.small` | 14 px | 20 px | 400 (Regular) | Contenido compacto y auxiliar |
| `label.default` | 14 px | 20 px | 500 (Medium) | Etiquetas y controles |
| `caption` | 12 px | 16 px | 400 (Regular) | Metadatos no esenciales |

**Pesos permitidos inicialmente:** 400, 500, 600, 700.  
**Letter-spacing inicial:** `0` para todos los roles, sin ajustes ópticos inventados.  
**Responsive:** mismos estilos en móvil y escritorio; cambia la composición, no se reduce automáticamente Body 16 a 14 en móvil.  
**Implementación web:** tamaños en `rem` (los px de la tabla son referencia de diseño); permitir ampliación y reflow, evitar alturas fijas o truncamiento de información esencial.

**Diferido:** títulos adicionales de 28/40 px y segunda familia, salvo caso de uso justificado.

---

## 4. Spacing Foundation

**Escala primitiva aprobada:** múltiplos de 4 px, con 2 px reservado para microajustes excepcionales; una sola escala responsive.

| Valor | Descripción aprobada |
|---:|---|
| 0 px | Sin espacio |
| 2 px | Microajustes excepcionales |
| 4 px | Icono y texto muy próximos |
| 8 px | Elementos relacionados |
| 12 px | Padding compacto |
| 16 px | Espaciado estándar |
| 24 px | Grupos de contenido |
| 32 px | Separación amplia |
| 40 px | Bloques destacados |
| 48 px | Secciones grandes |
| 64 px | Separación de layout |

**Reglas:** usar los valores para gap, padding y margin; las descripciones son orientativas, no una limitación exclusiva; no inventar valores fuera de la escala sin justificación. Las asignaciones exactas a Button, Input, Card, etc. se definirán con los componentes. No confundir spacing con line-height o área mínima interactiva.

---

## 5. Radius Foundation

**Seis valores aprobados; misma escala en móvil y escritorio.**

| Rol primitivo propuesto | Valor | Descripción |
|---|---:|---|
| `radius.none` | 0 px | Sin redondeo; divisores y elementos rectangulares |
| `radius.sm` | 4 px | Detalles pequeños, indicadores y elementos compactos |
| `radius.md` | 8 px | Controles interactivos y superficies pequeñas |
| `radius.lg` | 12 px | Tarjetas y contenedores de contenido |
| `radius.xl` | 16 px | Contenedores grandes y superficies superpuestas |
| `radius.full` | 9999 px | Píldoras o formas circulares cuando el tamaño lo permita |

**Reglas:** coherencia entre radios, anillos de foco sin recorte; uso concreto por componente pendiente de validar. No agregar radios 2/20/24/32 px sin evidencia.

---

## 6. Iconography Foundation

| Propiedad | Decisión aprobada |
|---|---|
| Biblioteca | **Lucide** |
| Estilo predeterminado | **Outline** |
| Grosor de trazo | **2 px** |
| Tamaño compacto | **16 px** — información compacta |
| Tamaño estándar | **20 px** — controles y acciones |
| Tamaño grande | **24 px** — navegación |
| Color | Tokens semánticos de Waypoint |

**Reglas:** reutilizar Lucide antes de crear iconos personalizados; no mezclar bibliotecas sin justificación; excepciones visuales solo si un caso las respalda. Los iconos decorativos no deben anunciarse a tecnologías asistivas; los botones solo con icono requieren nombre accesible. Tamaño del glifo ≠ área táctil/clic.

---

## 7. Responsive Foundation

**Enfoque aprobado: mobile-first.** Una sola escala de Typography, Spacing y Radius. Diseño fluido y cambios de composición según necesidades del contenido.

| Rango | Ancho de viewport | Padding horizontal inicial |
|---|---|---:|
| Compact | `< 600 px` | 16 px |
| Medium | `600–1023 px` | 24 px |
| Expanded | `>= 1024 px` | 32 px |

**Breakpoints aprobados:** **600 px y 1024 px**.

**Reglas:** evitar anchos fijos por dispositivo; permitir 1, 2 o más columnas cuando el contenido lo justifique, pero **no** aprobar aún una cuadrícula rígida de 4/8/12 columnas ni un ancho máximo universal. Los patrones de navegación, tablas y formularios se decidirán al diseñar sus componentes. Validar reflow y zoom durante la implementación.

---

## 8. Decisiones de alcance y pendientes controlados

### Definido para Foundations v0.1

1. Color: tres familias principales, roles semánticos base y cuatro grupos de feedback.
2. Typography: Manrope, ocho estilos, cuatro pesos, una escala responsive.
3. Spacing: once valores con descripciones.
4. Radius: seis valores.
5. Iconography: Lucide outline, 16/20/24 px, stroke 2 px.
6. Responsive: mobile-first; 600 y 1024 px; padding 16/24/32 px.

### Diferido expresamente

- **Elevation/sombras:** no se crea foundation hasta probar si Card, Dialog u otras superficies la necesitan.
- Dark mode, multi-brand/themes avanzados, motion avanzado.
- Escalas completas extra de feedback sin demanda.
- Tokens por componente sin contrato de componente que los justifique.
- Cuadrícula responsive rígida y ancho máximo global, sin evidencia.

### Validación pendiente en Build

- Estados reales de hover, pressed, focus, selected, disabled y error.
- WCAG 2.2 AA según cada caso: contraste, señales no basadas solo en color, navegación por teclado, reflow y ampliación de texto.
- Aplicación de Color/Spacing/Radius/Iconography/Typography a componentes concretos.
- No declarar la accesibilidad integral como certificada antes de pruebas de implementación.

---

## 9. Siguiente fase: Tokens v0.1

**Objetivo:** transformar **estas decisiones** en una representación canónica estructurada y verificable.

**Arquitectura prevista:**

`Primitivos/referencia → Semánticos → Específicos de componente (solo si se justifican)`.

**Próximas tareas:**

1. Acordar esquema, estructura de archivos, nombres y alias/relaciones; contrastar con DTCG 2025.10.
2. Crear tokens canónicos en JSON; evitar duplicar hechos entre capas.
3. Generar artefactos de consumo (por ejemplo CSS variables y vistas de documentación) a partir de los canónicos, no editarlos manualmente como segunda fuente.
4. Definir validaciones automáticas de referencias, valores y contratos.
5. Iniciar la primera *vertical slice* con **Button**, y después ampliar el catálogo según el alcance v0.1.

**Importante:** los nombres de roles usados aquí sirven para describir decisiones. **La convención exacta de naming, rutas JSON y estructura DTCG aún no está aprobada**; corresponde a la siguiente fase.

### Referencias metodológicas conocidas para la siguiente fase

- Design Tokens Community Group, Format Module 2025.10: https://www.designtokens.org/TR/2025.10/format/
- WCAG 2.2, W3C: https://www.w3.org/TR/WCAG22/
- Radix Colors: https://www.radix-ui.com/colors
- Lucide: https://lucide.dev/
- Manrope (Google Fonts): https://fonts.google.com/specimen/Manrope

*Estas referencias son puntos de consulta y verificación técnica, no una afirmación de que cada valor exacto de Waypoint derive de una fuente externa. Los valores y decisiones de este documento proceden del trabajo de diseño acordado en la conversación.*
