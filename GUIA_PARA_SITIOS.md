# Tu Rinconcito — guía maestra para importar a Sitios
Última preparación: 16 de diciembre de 2026.

> **Objetivo:** trasladar el proyecto EXISTENTE a un espacio de Sitios de ChatGPT, junto a otras apps, conservando código, identidad, decisiones y funcionalidades. **No reconstruir una aplicación distinta desde cero** ni sustituir el repositorio de GitHub sin consentimiento.

## 1. Fuente de verdad
- Repositorio GitHub: https://github.com/luciafemia23-debug/Mi-armario
- URL de la PWA: https://luciafemia23-debug.github.io/Mi-armario/
- Nombre visible: **Tu Rinconcito**. «Mi-armario» es el nombre anterior y sigue en la URL/ruta de GitHub: no cambiar la URL sin plan de migración.
- Proyecto web de una sola página: `index.html` contiene CSS y JS; `manifest.webmanifest`, `sw.js`, `isotipo-tu-rinconcito.svg`, `icon-192.png`, `icon-512.png` y `LEEME.txt`.
- El código de GitHub es el estado de implementación, no las descripciones de las conversaciones. Importar todos los archivos del repositorio. Antes de editar, hacer copia/branch y comprobar la versión vigente.

## 2. Idea y posicionamiento
Aplicación personal de armario digital. Organizar prendas que YA se tienen, registrar usos, crear y guardar conjuntos y favoritos, descubrir combinaciones coherentes y fomentar la creatividad cotidiana. Tono cercano, cálido, personal y sin estética fría de e-commerce. Es un proyecto muy personal de su creadora, que conecta diseño y moda; no presentarlo solo como una app técnica.

Descripción aprobada:
«Siempre me ha gustado crear, imaginar y dar forma a esas pequeñas ideas que se me pasan por la cabeza. Y así, poquito a poco, nació Tu Rinconcito. Un proyecto muy personal en el que he querido unir mi pasión por el diseño, la moda y esos pequeños detalles que hacen que algo se sienta especial. Quería crear un espacio bonito, cercano y, sobre todo, nuestro. Un lugar donde disfrutar de la ropa que ya tenemos, descubrir nuevas combinaciones y hacer un poquito más fácil ese momento de elegir qué ponernos. Tu Rinconcito es mucho más que una aplicación para mí. Es una pequeña parte de quién soy, de mi creatividad y de la ilusión que pongo en cada cosa que hago.»

## 3. Identidad visual
- Marca «Tu Rinconcito», tagline opcional «Tu ropa · Tu estilo · Tu espacio».
- Isotipo: arco abierto fino en marrón oscuro, pequeña percha y dos barras/prendas redondeadas en tonos arena y camel. Usar prioritariamente el SVG original del repositorio.
- Logotipo: tipografía delicada marrón oscuro y pequeño punto en tono arena. Si falta el lockup completo original, recuperar el archivo aprobado antes de redibujarlo.
- Paleta de marca orientativa, no especificación exacta: marrón `#6B4C33`, arena `#E5CBB0`, camel `#C49971`, crema `#FDF6F0`. La interfaz existente también utiliza tokens distintos en CSS (`--cream`, `--brown`, etc.). No introducir verde.
- Diseño minimalista, cálido, legible, suave y cercano; iconos discretos, sin decoraciones gratuitas. Mobile-first, pantalla completa, sin marcos simulados de teléfono ni huecos en la parte superior/inferior.
- Fotos de marca/logo citadas en conversaciones anteriores pueden existir fuera del repositorio. No asumir que GitHub contiene todos los documentos de branding.

## 4. Estado actual verificado en el código
- PWA instalable, iconos, manifest y service worker.
- Pantalla de entrada (`entryGate`) con isotipo, presentación y botón «Entrar en mi rinconcito»: **es un acceso local a la app, NO autenticación**. Opciones correo/contraseña y Google se señalan como «Próximamente».
- Bienvenida con pregunta «¿Cómo te sientes hoy?» y estados Feliz, Triste, Cansada, Estresada y Motivada. Se rediseñaron iconos; cuidar coherencia, no emojis genéricos.
- Armario «Prendas»: añadir imagen, nombre, categoría, color, temporada y estilo; filtrar, buscar, consultar y editar prendas. Categorías propias.
- «Conjuntos»: Crear (manual y sugerencia automática), Mis conjuntos, Favoritos. Guardar, marcar favorito y registrar «Me lo pongo». 
- «Favoritos» y «Uso» con registros/historial.
- Editor de conjuntos tipo composición editorial: `currentCollage`, `editorialPositions`, `removePlainBackground`, controles mover/ajustar tamaño/reorganizar y `layout` guardado por look. **La usuaria ha rechazado el resultado visual de la versión actual** porque las prendas continúan pareciendo tarjetas/fotos independientes. No presentar esa solución como aprobada.
- Sugerencias automáticas de conjuntos: aún tienen selección con aleatoriedad y reglas insuficientes. **No afirmar que existe ya un estilista de calidad profesional.**
- Avatar 3D: **pendiente; no implementado**.

## 5. PRIORIDAD: rediseño de «Conjuntos → Crear»
La usuaria quiere un auténtico **montaje flat lay / editorial** con las fotografías reales de sus prendas, integrado dentro de un único lienzo, NO tarjetas ni marcos individuales.
- Elegir una prenda -> verla recortada sobre un lienzo neutro; añadir otra -> montar y reorganizar TODA la composición; cada nueva prenda debe integrarse como objeto del look.
- Disposición coherente: camisetas, pantalones/vestidos, zapatos, bolsos, accesorios con tamaños, espacios, capas y sombras proporcionados.
- Sin cuadros blancos/fondos rectangulares visibles. Recorte fiable de fondo; si la foto es difícil, ofrecer recorte o edición manual y no aparentar que está bien recortada cuando no lo está. No usar `mix-blend-mode` como solución universal que estropee los colores de la prenda.
- Permitir mover, ampliar/reducir y quitar prendas sin borrarlas del armario, y guardar/restaurar composición.
- Mismo sistema visual en Crear, sugerencias, conjuntos guardados y favoritos.
- La usuaria compartió una referencia visual de ChatGPT: https://chatgpt.com/s/i_6b17ff2c474c81919061923dfa2dcd31 . **Es necesario poder VER dicha imagen en Sitios o pedirle que la adjunte allí** antes de asegurar que se ha replicado fielmente.
- Evitar otra serie de cambios ciegos: comparar visualmente con la referencia, validar en móvil e iterar a partir de capturas reales.

## 6. Funcionalidades futuras aprobadas conceptualmente (no confundir con lo implementado)
### Estilista automático avanzado
- Solo prendas reales subidas al armario, sin inventar otras.
- Armonía del color (neutros, complementarios, análogos, monocromáticos), proporción, silueta, volumen, estampados, texturas, ocasión/estilo y temporada.
- Sugerencias variadas y útiles, con criterio profesional; si faltan prendas necesarias, indicarlo, no improvisar un look incoherente.
- Opcionalmente explicar por qué funciona cada combinación.

### Avatar
- Avatar 3D personalizable, estilo cercano a Los Sims, inclusivo, giratorio, editable desde «Mi avatar» en el menú, no obligatorio.
- Visualización futura de conjuntos con las prendas propias. Reconocer que transformar fotos en ropa ajustada a un cuerpo 3D necesita tecnología específica; no simular un probador real sin implementarlo.
- Posible camino: probador visual 2D antes de 3D.

### Cuenta y perfiles
- En un futuro, acceso real mediante correo (se llegó a valorar enlace sin contraseña) y Google; no fingir autenticación. Previamente se habló de correo/contraseña también; UX final debe decidirse con el proyecto real y la usuaria.
- Supabase se exploró, pero el código comprobado no integra autenticación activa.
- Perfil/menú y opciones de personalización.

### Otras ideas comentadas
- Inicio/saludo por estado de ánimo; menú hamburguesa; categorías personalizadas.
- Al eliminar prenda, confirmación; vista ampliada de prenda, navegación lateral entre prendas.
- Favoritos, conjuntos y seguimiento de uso.
- «Mis viajes»: planificación de maleta para viajes de 2 a 20 días, acceso desde perfil/menú, pendiente.
- Posibles looks sugeridos combinados con decisiones manuales.

## 7. Seguridad de datos y migración (MUY IMPORTANTE)
- La versión actual usa **localStorage del navegador**; datos de armario, conjuntos e historial pueden estar solo en el dispositivo donde se introdujeron.
- Claves identificadas en el código: `miarmario-cuatro-pantallas-v1` (principal) y `miarmario-custom-categories-v1`; también se ha utilizado `mi-armario-extra-v1` para preferencias/estado.
- **No renombrar claves** ni sobrescribir almacenamiento, no vaciar localStorage, no aconsejar desinstalar PWA ni borrar datos/cache de Safari sin exportación comprobada.
- Importar el código a un dominio/preview nuevo NO importa por sí solo las prendas privadas del dispositivo: el almacenamiento se separa por origen web. Diseñar exportación/importación o sincronización real, con respaldo verificable, antes de considerar finalizada la migración.
- No subir fotos o prendas privadas a un repositorio público, ni crear un backend compartido sin controles de privacidad y autorización.
- Preservar el despliegue actual de GitHub Pages hasta verificar la alternativa; tener GitHub como fuente principal salvo decisión explícita de cambiarlo.

## 8. Indicaciones para trabajar en Sitios
1. Crear/abrir proyecto «Tu Rinconcito» en el mismo espacio de Sitios donde se gestionan las demás apps.
2. **Importar el repositorio real de GitHub**, no rehacerlo a partir de texto; incluir el presente documento.
3. Revisar visualmente todas las pantallas en móvil, comprobar estado de ánimo, guardar/editar prendas y conjuntos, historial y favoritos.
4. Rediseñar prioritariamente el lienzo de looks siguiendo el referente visual de la usuaria, sin introducir tarjetas.
5. Conservar código y datos actuales; implementar migración de datos si Sitios usa otro origen.
6. Si Sitios soporta integración GitHub, vincular y comprobar realmente sincronización; si no, explicar el flujo de exportación/PR manual.
7. Distinguir siempre funcionalidades implementadas, aprobadas conceptualmente y pendientes. No afirmar despliegues ni pruebas no realizadas.

## 9. Petición de la usuaria
«Quiero que todo se traslade a Sitios, todo lo que hay hablado y formado». La finalidad es centralizar la app junto a las otras que ya tiene, seguir iterando desde allí y utilizar GitHub. Este documento es **un handoff de producto**, no evidencia de que Sitios haya importado el proyecto; se requiere ejecutar esa importación en el entorno de Sitios.
