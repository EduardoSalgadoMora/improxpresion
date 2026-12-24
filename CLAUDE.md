# Instrucciones para Claude

## Git: NO crear ramas nuevas
- Trabaja y sube SIEMPRE a la rama principal del repositorio: `claude/improxpresion-homepage-design-nsg758`
  (es la rama predeterminada en GitHub; si algún día se renombra a `main`, usa `main`).
- No crees ramas nuevas para ningún cambio, aunque el entorno te asigne una rama de trabajo distinta.
  El historial de commits de la rama principal ya sirve para ver y deshacer cambios.
- Antes de empezar: `git fetch origin claude/improxpresion-homepage-design-nsg758` y trabaja encima.
- Al terminar: commit y `git push origin HEAD:claude/improxpresion-homepage-design-nsg758`.

## Publicación: la web la publica Aurbox, NO GitHub Pages
- La web pública (`https://www.improxpresion.com`) está alojada en **Aurbox**. No uses GitHub Pages
  ni propongas conectar el dominio a GitHub Pages: el usuario no lo quiere.
- **Flujo de publicación (desde el 16-11-2026): el usuario sube los archivos a mano.** NO uses al asistente
  de Aurbox: es lento, publica a medias y sus informes no son fiables.
  Confirmado el 18-11-2026: el usuario lo sube todo él mismo y funciona. No le prepares prompts para el
  asistente de Aurbox ni se lo sugieras; entrega siempre el ZIP y la lista de pesos para subirlo a mano.
  Si el usuario no ha subido aún cambios anteriores, junta en un solo ZIP la versión final de todos los
  archivos pendientes.
  - Los archivos de la web están en el gestor de archivos de Aurbox: `Drive › Public › websites › improxpresion-1`.
    Esa carpeta es la raíz de la web (`www.improxpresion.com/`) y corresponde a la raíz del repositorio.
  - Tras cada cambio: commit aquí y entrega al usuario un ZIP (con SendUserFile) SOLO con los archivos de la
    web que han cambiado, respetando sus carpetas, más una lista de: archivos a borrar y el peso que debe
    tener cada archivo subido (en KB, como los muestra Aurbox: KiB con 2 decimales).
  - Si lo único que cambia son archivos .html sueltos, envíalos directamente con SendUserFile, sin ZIP
    (petición del usuario, 05-12-2026). Indica en qué carpeta va cada uno.
  - Explícale siempre: borrar primero el archivo antiguo y después subir el nuevo (si no, Aurbox crea copias
    con " (1)" en lugar de sustituir), comprobar el peso y luego Publicar.
  - Un push a GitHub **no** publica nada por sí solo.
- La web solo usa: los archivos sueltos de la raíz (.html, styles.css, favicon.ico, robots.txt, sitemap.xml)
  y las carpetas `assets/`, `privado/` e `improxpresion/`. El resto de carpetas del repositorio (dossieres,
  Fotos de actuaciones, carteles_de_Shows, sliders, logos…) es material de trabajo y no se sube.
- Historia: en noviembre de 2026 Aurbox había metido el repositorio dentro de una carpeta `improxpresion`,
  y las páginas quedaron en `/improxpresion/...`. Se arregló el 16-11-2026: todo está en la raíz y las
  direcciones antiguas reenvían. Hay correos enviados con enlaces `/improxpresion/...`: no quites los reenvíos.
- **No des por buena ninguna URL pública sin que el usuario la haya comprobado**: desde la sesión no se puede
  abrir improxpresion.com (el proxy lo bloquea). Dilo explícitamente al dar enlaces.
- La carpeta `improxpresion/` del repositorio contiene SOLO páginas de reenvío: cada dirección antigua
  `/improxpresion/<página>.html` lleva a `/<página>.html` (y `la-biblioteca.html` a `retales-purpura.html`).
  No pongas contenido real ahí. Si se crea o se renombra una página, añade también su reenvío.

## Textos de dossieres y propuestas (obligatorio)
- **Lenguaje inclusivo siempre.** Prioriza palabras que valgan para todo el mundo: "el equipo", "la plantilla",
  "el público", "las personas asistentes", "especialista", "quien quiera"… Evita el masculino genérico
  ("vosotros", "juntos", "compañeros", "uno de nosotros", "el experto invitado").
- **Sin negaciones.** Redacta en positivo: nada de "no", "sin", "nadie", "ni", "todavía no".
- **Sin comillas** en los textos de trabajo (escaletas, notas, dossieres): ni angulares (« ») ni rectas.
  Al usuario le parecen artificiales. Solo si son imprescindibles, comillas rectas (" ").

## Facturación
- ImproXpresión **no factura directamente**: las facturas las emite **Mustramit**. Tenlo en cuenta en presupuestos,
  dossieres y respuestas a empresas (la factura sale de Mustramit).
- Mustramit factura **siempre con 21 % de IVA** a empresas nacionales, sea cual sea el concepto: no puede facturar
  formación o docencia exenta de IVA (no está dada de alta en esa actividad). Indica el IVA aparte en los presupuestos.
- **Formación bonificable por FUNDAE: hoy por hoy, a través de Mustramit queda descartada** (Mustramit, 24-12-2026:
  la cooperativa está fuera del Registro Estatal de Entidades de Formación y su actividad le impide inscribirse).
  Para bonificar, quien imparte debe estar inscrito en ese registro (declaración responsable) y la formación se comunica
  a FUNDAE antes de empezar; solo cuenta la plantilla asalariada; la impartición NO se puede subcontratar (contratar docentes sí).
  Vías en estudio con una asesora (Marta, presentada por Carlos, hermano de Edu): que Edu se dé de alta como autónomo y
  se inscriba (revisando antes su contrato por cuenta ajena), o colaborar como docentes con una entidad ya inscrita.
  Plantea los cursos como formación (objetivos, programa, asistencia, evaluación), nunca como team building.