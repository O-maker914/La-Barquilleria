# La Barquillería — encuesta móvil artesanal

Aplicación de demostración **mobile first** para la encuesta de satisfacción de La Barquillería. Construida en HTML, CSS y JavaScript sin frameworks ni compilación. Diseñada para anchuras desde 360 px.

> **Estado:** primera versión de demostración. Guarda datos **solo en el navegador**. No usar para distribuir cupones reales ni recopilar respuestas de múltiples clientes hasta disponer de una base de datos compartida y un backend transaccional.

## Contenido

- `index.html`: encuesta y pantalla de agradecimiento.
- `styles.css`: diseño artesanal con tonos crema, cacao y murta, adaptable a móviles.
- `app.js`: validación, códigos, cupos, persistencia local, bloqueo diario y pruebas.

## Cómo abrir y probar

1. Clonar o descargar el repositorio.
2. En su carpeta, ejecutar `python -m http.server 8000` (o `npx serve .`).
3. Abrir `http://localhost:8000` en un navegador.
4. En móvil real usar un servidor accesible desde el dispositivo o una URL HTTPS publicada.

## Requisitos implementados en la demo

1. Se requiere **sabor**, **formato** y **cuatro puntuaciones** de 1 a 5.
2. Sabores: Miel de ulmo, Harina tostada, Vainilla con avellanas y cacao, Murta, Maqui, Frambuesa, Dulce de leche y «Otro»; «Otro» exige escribir un texto.
3. Formatos: Cono simple, Cono doble, Tulipa y Canasta. Se menciona que los barquillos y las tulipas se preparan en el momento.
4. Horario de muestra: todos los días 12:00–14:30 y 16:00–20:00.
5. Cupo de demostración: 40 por semana; semilla de 37 usados, 3 restantes. El contador visible muestra «Últimos cupones» en 1–5 y «Cupones agotados esta semana» en 0.
6. Si quedan cupones, la respuesta los reduce en uno y recibe código con formato `BQ-XXXX`. Cuando llega a cero, la respuesta sigue guardándose y la pantalla de gracias no crea código.
7. Bloqueo de una encuesta por día y navegador mediante `localStorage`.
8. Los datos se mantienen tras recargar **en ese mismo navegador**.
9. Panel de demostración (⚙) para dejar un cupón, ejecutar la prueba guiada, exportar CSV y restablecer datos.
10. «Restablecer datos de ejemplo» repone el cupo a 40, conserva todas las respuestas acumuladas y elimina la marca de participación local, simulando el lunes.

## Prueba guiada reproducible: último cupón

1. Abre la encuesta y toca el icono ⚙.
2. Pulsa **Dejar 1 cupón de prueba**.
3. Pulsa **Ejecutar prueba de 2 clientes** (se simulan dos clientes diferentes, para no infringir el bloqueo diario del mismo navegador).
4. Comprueba en el panel:
   - Cliente 1 recibe un código `BQ-XXXX`.
   - Cliente 2 no recibe ningún código.
   - Las dos respuestas se han guardado.
   - Contador final: **0**.
5. Cierra el panel y verifica el mensaje **«Cupones agotados esta semana»**.
6. Pulsa **Restablecer datos de ejemplo** para regresar a 40 cupones y conservar el histórico.

### Otras comprobaciones

- Intentar enviar dejando sin seleccionar un campo obligatorio: debe aparecer un error y no se debe guardar nada.
- Seleccionar «Otro» sin escribir sabor: debe impedir el envío.
- Hacer un envío válido: debe aparecer la pantalla de gracias.
- Recargar después de enviar en el mismo día: debe mostrarse «Ya nos contaste cómo te fue hoy, gracias».
- Revisar en modo móvil de **360 px de ancho** la encuesta, el panel y la pantalla de gracias: no debe existir desplazamiento horizontal.
- Abrir dos pestañas del mismo navegador y recargar para verificar que se conserva el historial local.

## Publicación de vista previa

Para una **demo estática**, se puede usar GitHub Pages si el plan y la visibilidad del repositorio lo permiten. Entrar en **Settings → Pages**, seleccionar **Deploy from a branch**, `main`, `/ (root)`, y guardar. Tras el despliegue, copiar la URL publicada en este README. GitHub Pages solo publica la parte visual; **no** sincroniza datos entre móviles.

**URL de previsualización:** pendiente de configurar y verificar.

**Compartir con Kodarvia:** pendiente de invitar a la cuenta GitHub asociada a `partners@kodarvia.com`, o compartir el proyecto mediante el método acordado. GitHub normalmente gestiona colaboradores de repositorios privados mediante nombre de usuario o invitación por correo.

## Limitaciones y siguientes pasos

Esta demo utiliza `localStorage` y **NO** cumple todavía el requisito multiusuario de un contador común. Cada dispositivo tiene sus propios 3 cupones iniciales; el mismo código podría ser generado en navegadores distintos y el bloqueo diario puede eludirse eliminando los datos del navegador. La consola de pruebas ⚙ es pública, sin autenticación.

Para la versión real:

- Conectar una base de datos central (por ejemplo, Postgres/Supabase) y crear un endpoint de envío.
- Descontar cupón y registrar respuesta en una **transacción atómica** para impedir sobreasignación simultánea.
- Generar y controlar códigos en el servidor (y validar su canje).
- Proteger el panel administrativo, incorporar control de acceso y definir el reinicio semanal en producción.
- Revisar privacidad de las respuestas y prevención de abusos.
- Publicar una URL HTTPS estable, probarla en móviles reales y generar un código QR hacia esa URL.

**No se ha creado ni verificado una URL pública ni se ha compartido este repositorio con Kodarvia todavía.**
