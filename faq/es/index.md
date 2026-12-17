---
layout: default
title: Preguntas frecuentes
lang: es
---
<style>
  .page-title { font-size: 24px; font-weight: 700; margin-bottom: 20px; }
  .toc { background: #fafafa; border: 1px solid #e8e8e8; border-radius: 10px; padding: 20px 24px; margin-bottom: 32px; }
  .toc-title { font-size: 14px; font-weight: 700; margin-bottom: 10px; color: #666; }
  .toc ul { list-style: none; padding-left: 0; margin: 0; }
  .toc li { font-size: 14px; margin-bottom: 4px; }
  .toc a { color: #EE8514; text-decoration: none; }
  .toc a:hover { text-decoration: underline; }
  .toc > ul > li { margin-bottom: 2px; }
  .toc details > summary {
    font-size: 14px; font-weight: 600; color: #EE8514; cursor: pointer;
    list-style: none; padding: 5px 0; display: flex; align-items: flex-start; gap: 7px;
  }
  .toc details > summary::-webkit-details-marker { display: none; }
  .toc details > summary::before {
    content: "\25B6"; font-size: 9px; line-height: 2.1; color: #EE8514;
    flex: 0 0 auto; transition: transform .15s ease;
  }
  .toc details[open] > summary::before { transform: rotate(90deg); }
  .toc details > summary:hover { text-decoration: underline; }
  .toc details > ul { padding-left: 20px; margin: 2px 0 10px; }
  .toc details > ul > li { font-size: 13.5px; margin-bottom: 7px; line-height: 1.55; }
  .toc details a { color: #555; }
  .toc details a:hover { color: #EE8514; }
  .faq-body h2, .faq-body h3 { scroll-margin-top: 16px; }
  .faq-body h2 { font-size: 18px; font-weight: 700; margin: 32px 0 12px; padding-bottom: 8px; border-bottom: 2px solid #f0f0f0; }
  .faq-body h3 { font-size: 16px; font-weight: 700; margin: 20px 0 6px; color: #EE8514; }
  .faq-body h3::before { content: "Q. "; }
  .faq-body h3 + p::before { content: "A. "; font-weight: bold; }
  .faq-body p { font-size: 15px; margin-bottom: 12px; }
  .faq-body ul, .faq-body ol { padding-left: 24px; margin-bottom: 12px; font-size: 15px; }
  .faq-body li { margin-bottom: 4px; }
  .faq-body a { color: #EE8514; }
  .faq-body blockquote { background: #f5f5f5; border-left: 4px solid #EE8514; padding: 12px 16px; border-radius: 4px; margin-bottom: 12px; font-size: 14px; }
  .faq-body table { border-collapse: collapse; width: 100%; margin-bottom: 16px; font-size: 14px; }
  .faq-body th, .faq-body td { border: 1px solid #eee; padding: 8px 12px; }
  .faq-body th { background: #f9f9f9; }
  @media (max-width: 600px) {
    .page-title { font-size: 20px; }
    .toc { padding: 16px 18px; }
    .toc details > summary { font-size: 13.5px; }
    .toc details > ul > li { font-size: 13px; }
    .faq-body h2 { font-size: 16px; }
    .faq-body h3 { font-size: 15px; }
    .faq-body p, .faq-body ul, .faq-body ol { font-size: 14px; }
    .faq-body table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
  }
</style>

<div class="page-title">Preguntas frecuentes</div>
{% include lang-tabs.html section="faq" lang="es" %}

<div class="toc">
  <div class="toc-title">📖 Índice</div>
  <ul>
    <li>
      <details>
        <summary>🐾 Primeros pasos</summary>
        <ul>
          <li><a href="#q-how-to-start">¿Cómo empiezo?</a></li>
          <li><a href="#q-change-profile">¿Puedo cambiar mi nombre, género o el nombre del animal más adelante?</a></li>
          <li><a href="#q-no-notifications">No recibo notificaciones. ¿Qué hago?</a></li>
          <li><a href="#q-no-questions">No recibo preguntas. ¿Qué hago?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📝 Preguntas, Test de pareja y respuestas</summary>
        <ul>
          <li><a href="#q-see-results">¿Cómo veo los resultados?</a></li>
          <li><a href="#q-edit-answer">Respondí por error. ¿Puedo volver a hacerlo?</a></li>
          <li><a href="#q-quiz-draft">¿Puedo guardar mis respuestas del Test de pareja a medias?</a></li>
          <li><a href="#q-quiz-point-exchange">¿Puedo canjear Puntos Riamo por tickets para el test de pareja?</a></li>
          <li><a href="#q-comment-notification">¿Mi pareja recibirá una notificación cuando comente una respuesta?</a></li>
          <li><a href="#q-partner-only-question">Mi pareja recibió la última pregunta pero yo no.</a></li>
          <li><a href="#q-past-answers-missing">Mis respuestas y resultados anteriores han desaparecido.</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📷 Álbum (recuerdos del mes)</summary>
        <ul>
          <li><a href="#q-memory-when">¿Cuándo puedo empezar a añadir el recuerdo de este mes?</a></li>
          <li><a href="#q-memory-edit">¿Puedo editar un recuerdo que ya añadí?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📰 Carta mensual</summary>
        <ul>
          <li><a href="#q-monthly-letter-not-received">No me ha llegado la «Carta mensual». ¿Por qué?</a></li>
          <li><a href="#q-monthly-letter-suspended">La «Carta mensual» casi siempre aparece como edición no publicada. ¿Por qué?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🛠 Ajustes y funciones</summary>
        <ul>
          <li><a href="#q-delivery-time">¿Puedo cambiar la hora de entrega de las preguntas?</a></li>
          <li><a href="#q-logout">¿Cómo cierro sesión?</a></li>
          <li><a href="#q-transfer-data">¿Cómo transfiero mis datos a un nuevo dispositivo?</a></li>
          <li><a href="#q-link-sign-in">¿Puedo iniciar sesión en la misma cuenta con Apple y con Google?</a></li>
          <li><a href="#q-unlink-sign-in">¿Puedo desvincular un método de inicio de sesión que he añadido?</a></li>
          <li><a href="#q-link-used-by-another">Aparece «Esta cuenta ya se usa en otra cuenta de Riamo y no se puede añadir».</a></li>
          <li><a href="#q-fresh-start-screen">Inicié sesión tras cambiar de dispositivo pero empieza desde cero.</a></li>
          <li><a href="#q-cohabitation">¿Puedo cambiar mi situación de convivencia?</a></li>
          <li><a href="#q-future-anniversary">¿Puedo establecer una fecha futura para un aniversario?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>📅 Aniversarios</summary>
        <ul>
          <li><a href="#q-fixed-anniversary">Hay aniversarios que no puedo eliminar ni cambiar de nombre. ¿Por qué?</a></li>
          <li><a href="#q-anniversary-order">Quiero cambiar el orden de mis aniversarios.</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>💌 Tarjetas de mensaje</summary>
        <ul>
          <li><a href="#q-card-edit">¿Puedo editar o eliminar una tarjeta de mensaje que ya se envió?</a></li>
          <li><a href="#q-card-timezone">Mi pareja y yo vivimos lejos. ¿Qué zona horaria se usa para la hora de entrega de las tarjetas?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🚪 Eliminar cuenta y desvincular pareja</summary>
        <ul>
          <li><a href="#q-delete-account">¿Cómo elimino mi cuenta?</a></li>
          <li><a href="#q-unpair">¿Cómo me desvinculo de mi pareja?</a></li>
          <li><a href="#q-partner-deleted">¿Qué pasa si mi pareja elimina su cuenta?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>💳 Suscripción</summary>
        <ul>
          <li><a href="#q-sub-features">¿Qué funciones incluye la suscripción?</a></li>
          <li><a href="#q-sub-both">¿Necesitamos los dos una suscripción?</a></li>
          <li><a href="#q-sub-contract">¿Dónde puedo consultar mi plan y la próxima fecha de renovación?</a></li>
          <li><a href="#q-sub-cancel">¿Cómo cancelo mi suscripción?</a></li>
          <li><a href="#q-sub-cancel-timing">¿Las funciones premium se desactivan inmediatamente al cancelar?</a></li>
          <li><a href="#q-sub-after-cancel">¿Perderé el acceso a las funciones de pago que estaba utilizando (como las respuestas del Test de pareja o las categorías añadidas a «Nuestros planes por hacer») después de cancelar?</a></li>
          <li><a href="#q-sub-device-change">Si cambio de dispositivo durante el periodo de suscripción, ¿se transferirá la suscripción?</a></li>
          <li><a href="#q-sub-not-working">Tengo suscripción pero las funciones premium no funcionan.</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🎟 Cupones de recomendación</summary>
        <ul>
          <li><a href="#q-referral-where">¿Dónde puedo introducir un cupón de recomendación?</a></li>
          <li><a href="#q-referral-not-received">Introduje un cupón, pero no recibí el ticket.</a></li>
          <li><a href="#q-referral-limit">¿Recibimos un ticket cada vez que recomendamos a alguien?</a></li>
          <li><a href="#q-referral-own-code">¿Dónde podemos ver nuestro cupón de recomendación?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>🏠 Habitación, tienda y Puntos Riamo</summary>
        <ul>
          <li><a href="#q-point-earn">¿Cómo consigo Puntos Riamo?</a></li>
          <li><a href="#q-furniture-unlock">¿Cómo desbloqueo más muebles y objetos?</a></li>
          <li><a href="#q-furniture-multiple">¿Puedo comprar varias unidades del mismo mueble?</a></li>
          <li><a href="#q-room-shared">¿Los cambios de decoración se reflejan también en la habitación de mi pareja?</a></li>
          <li><a href="#q-room-pair-ride">He puesto un mueble para dos, pero solo se sube una mascota.</a></li>
          <li><a href="#q-furniture-refund">¿Puedo cancelar o devolver un mueble que he comprado?</a></li>
          <li><a href="#q-furniture-request">¿Se añadirán los muebles que he solicitado?</a></li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>❓ Otros</summary>
        <ul>
          <li><a href="#q-skip-question">¿Qué hago si una pregunta me parece difícil o no tengo ganas?</a></li>
          <li><a href="#q-ads">He visto un anuncio desagradable. ¿Podéis hacer algo al respecto?</a></li>
        </ul>
      </details>
    </li>
  </ul>
</div>

<div class="faq-body" markdown="1">

## 🐾 Primeros pasos {#primeros-pasos}

### ¿Cómo empiezo? {#q-how-to-start}

Así es como puedes empezar:

**La persona que envía la invitación:**
1. Inicia sesión y pulsa «Nuevo inicio»
2. Introduce tu perfil y elige tu animal
3. Responde la primera pregunta
4. Invita a tu pareja
5. Tras el tutorial, recibiréis preguntas a una hora fija 💌

**La persona que recibe la invitación:**
1. Pulsa «Comenzar con un código de invitación» e introduce el código
2. Introduce tu perfil y elige tu animal
3. Responde la primera pregunta
4. Tras el tutorial, recibiréis preguntas a una hora fija 💌

### ¿Puedo cambiar mi nombre, género o el nombre del animal más adelante? {#q-change-profile}

Sí — desde «Mi página» (parte inferior de la pantalla de inicio) → icono de engranaje (arriba a la derecha) → Configuración básica en la sección Configuración del Menú. El tipo y color del animal no pueden cambiarse.

### No recibo notificaciones. ¿Qué hago? {#q-no-notifications}

Ve a los ajustes de tu dispositivo y activa las notificaciones de Riamo.

### No recibo preguntas. ¿Qué hago? {#q-no-questions}

Es posible que tu pareja aún no haya respondido. La siguiente pregunta se envía a la hora de entrega programada, una vez que ambos habéis respondido.

---

## 📝 Preguntas, Test de pareja y respuestas {#preguntas}

### ¿Cómo veo los resultados? {#q-see-results}

Los resultados se muestran cuando ambos habéis respondido. Si respondes primero, la respuesta de tu pareja estará oculta hasta que ella responda.

### Respondí por error. ¿Puedo volver a hacerlo? {#q-edit-answer}

Las respuestas de Preguntas pueden editarse más tarde. Las respuestas del Test de pareja pueden editarse mientras tu pareja todavía no haya respondido. Una vez que ambos hayáis respondido, ya no se pueden cambiar, así que podéis usar los comentarios o hablarlo en persona.

### ¿Puedo guardar mis respuestas del Test de pareja a medias? {#q-quiz-draft}

Sí. Tus respuestas del Test de pareja se guardan cada vez que respondes una pregunta, así que puedes continuar más tarde. Ve a «Tests en curso» en la lista de Tests de pareja y pulsa «Continuar».

※ Las respuestas a medias solo se guardan en tu dispositivo. Ten en cuenta que se perderán si cierras sesión, eliminas tu cuenta, reinstalas la app o cambias de dispositivo.

### ¿Puedo canjear Puntos Riamo por tickets para el test de pareja? {#q-quiz-point-exchange}

Sí. En la pantalla «Test de pareja», toca el saldo de tickets y elige «Canjear con Puntos Riamo». El canje usa los Puntos Riamo que han acumulado juntos, y los tickets se comparten con tu pareja.

### ¿Mi pareja recibirá una notificación cuando comente una respuesta? {#q-comment-notification}

Sí, recibirá una notificación push y una insignia roja dentro de la app.

### Mi pareja recibió la última pregunta pero yo no. {#q-partner-only-question}

Puede ser un error — contáctanos desde Menú → «Contacto».

### Mis respuestas y resultados anteriores han desaparecido. {#q-past-answers-missing}

Puede ocurrir temporalmente por congestión de red. Vuelve a abrir la app. Si persiste un día después, contáctanos.

---

## 📷 Álbum (recuerdos del mes) {#recuerdos}

### ¿Cuándo puedo empezar a añadir el recuerdo de este mes? {#q-memory-when}

Puedes subir los recuerdos del mes actual desde el día 1 de cada mes. Para añadirlos, ve a «Álbum» (parte inferior de la pantalla de inicio) y pulsa el botón + de «Recuerdos de [mes]». Hacia finales de mes, aparecerá en la pantalla de inicio un banner que te invita a añadir tu recuerdo. Puedes ocultar este banner desactivando «Fotos de recuerdo mensuales» en Ajustes de pareja, dentro de Configuración básica.

### ¿Puedo editar un recuerdo que ya añadí? {#q-memory-edit}

Puedes editar las fotos y «Una nota». Ve a «Álbum» (parte inferior de la pantalla de inicio) → el recuerdo que quieras editar → pulsa el icono de edición (arriba a la derecha). Los comentarios no pueden editarse.

Las fotos que hayas añadido tú también pueden eliminarse manteniendo pulsada la foto y eligiendo «Eliminar esta foto» en el menú. Las fotos añadidas por tu pareja no pueden eliminarse.

---

## 📰 Carta mensual {#carta-mensual}

### No me ha llegado la «Carta mensual». ¿Por qué? {#q-monthly-letter-not-received}

La Carta mensual recoge cómo habéis pasado juntos el mes anterior. Es posible que no se publique si, por ejemplo, empezasteis a usar Riamo a finales del mes anterior.

### La «Carta mensual» casi siempre aparece como edición no publicada. ¿Por qué? {#q-monthly-letter-suspended}

Que se publique o no la Carta mensual depende de cómo hayáis usado Riamo durante el mes anterior. Cuanto más uséis Riamo, más temas tendrá vuestra Carta mensual, así que os animamos a aprovechar Riamo al máximo.

---

## 🛠 Ajustes y funciones {#ajustes}

### ¿Puedo cambiar la hora de entrega de las preguntas? {#q-delivery-time}

Cualquiera de los dos puede cambiarlo. Se ajusta en incrementos de 1 hora y se comparte entre ambos. «Mi página» (parte inferior de la pantalla de inicio) → icono de engranaje (arriba a la derecha) → Configuración básica en la sección Configuración del Menú → «Hora de entrega de las preguntas» en Ajustes de pareja.

La nueva pregunta llega a la hora de entrega configurada, una vez que ambos hayan respondido.

### ¿Cómo cierro sesión? {#q-logout}

«Mi página» (parte inferior de la pantalla de inicio) → icono de engranaje (arriba a la derecha) → Cerrar sesión en la sección Más del Menú. Una vez mostrada la pantalla de confirmación, volverás a la pantalla de inicio de la aplicación.

### ¿Cómo transfiero mis datos a un nuevo dispositivo? {#q-transfer-data}

Puedes transferir tus datos iniciando sesión con la misma cuenta que utilizaste en tu dispositivo anterior. Si inicias sesión con una cuenta diferente, se tratará como una cuenta nueva y tus datos anteriores no se trasladarán.

- Si usaste Google para iniciar sesión, inicia sesión con la misma cuenta de Google en ambos dispositivos
- Si usaste Apple para iniciar sesión, inicia sesión con el mismo Apple ID en ambos dispositivos
- Si has vinculado Apple y Google, puedes iniciar sesión con cualquiera de los dos métodos vinculados

Si cambias entre iPhone y Android, vincular ambos métodos de inicio de sesión de antemano te permite iniciar sesión con el que te resulte más cómodo en tu nuevo dispositivo.

[Relacionado: ¿Puedo iniciar sesión en la misma cuenta con Apple y con Google?](#q-link-sign-in)

### ¿Puedo iniciar sesión en la misma cuenta con Apple y con Google? {#q-link-sign-in}

Sí. Si añades (vinculas) el otro método de inicio de sesión (Apple / Google) a tu cuenta de Riamo actual, podrás iniciar sesión en la misma cuenta de Riamo con cualquiera de los dos. Todos tus datos, como respuestas, tu habitación y los artículos comprados, se mantienen.

Ve a «Mi página» (parte inferior de la pantalla de inicio) → icono de engranaje (arriba a la derecha) → «Gestionar cuenta» en la sección Ayuda del Menú → «Información de inicio de sesión», toca «+ Añadir» junto al método que quieras añadir e inicia sesión en la pantalla de Apple / Google. Cuando aparezca «Vinculado», habrás terminado.

※ Disponible en la última versión de la app. Si no lo ves, actualiza la app.  
※ Puedes añadirlo desde iPhone o Android.  
※ Añadir un método de inicio de sesión no cambia tu suscripción, que sigue vinculada a tu cuenta de App Store / Google Play. ([¿Qué pasa con mi suscripción si cambio de dispositivo?](#q-sub-device-change))

### ¿Puedo desvincular un método de inicio de sesión que he añadido? {#q-unlink-sign-in}

Lo sentimos, pero una vez añadido un método de inicio de sesión, no se puede quitar ni cambiar por otro Apple ID / cuenta de Google.

Todos los métodos vinculados sirven para iniciar sesión en la misma cuenta de Riamo, así que no pasa nada si dejas uno que no uses.

※ «Eliminar cuenta de Riamo» no desvincula Apple ni Google. Elimina tu cuenta de Riamo y todos sus datos, así que no lo uses para desvincular un método de inicio de sesión.

### Aparece «Esta cuenta ya se usa en otra cuenta de Riamo y no se puede añadir». {#q-link-used-by-another}

Este mensaje aparece cuando el Apple ID / la cuenta de Google que intentas añadir ya se ha usado para crear otra cuenta de Riamo. No es posible unir cuentas de Riamo distintas en una sola.

Añade otro Apple ID / otra cuenta de Google que no se haya usado en Riamo, o sigue usando tu método de inicio de sesión actual.

### Inicié sesión tras cambiar de dispositivo pero empieza desde cero. {#q-fresh-start-screen}

Si inicias sesión con una cuenta diferente a la que usabas antes, el tutorial comenzará como si fueras un usuario nuevo.

Si inicias sesión con la misma cuenta que usabas anteriormente, la pantalla de inicio de Riamo debería aparecer inmediatamente. Si no aparece, es posible que hayas iniciado sesión con una cuenta diferente. Prueba a iniciar sesión con otra cuenta.

Si accidentalmente empezaste con una cuenta nueva, cierra sesión o elimina la cuenta desde el menú de tres puntos (…) en la esquina superior derecha de la pantalla del tutorial, confirma qué cuenta debes usar y vuelve a iniciar sesión.

### ¿Puedo cambiar mi situación de convivencia? {#q-cohabitation}

Sí, puedes cambiarlo siguiendo los pasos a continuación.

«Mi página» (parte inferior de la pantalla de inicio) → icono de engranaje (arriba a la derecha) → Configuración básica en la sección Configuración del Menú → «Situación de convivencia» en Ajustes de pareja

A partir del siguiente horario de entrega tras el cambio, recibirás preguntas adaptadas a tu nueva situación de convivencia.

### ¿Puedo establecer una fecha futura para un aniversario? {#q-future-anniversary}

Lo sentimos, las fechas futuras no están disponibles en este momento.

---

## 📅 Aniversarios {#aniversarios}

### Hay aniversarios que no puedo eliminar ni cambiar de nombre. ¿Por qué? {#q-fixed-anniversary}

Los siguientes cuatro aniversarios se crean automáticamente como predeterminados y no pueden eliminarse ni renombrarse: Aniversario de pareja, Tu cumpleaños, Cumpleaños de tu pareja y El día que empezamos Riamo.

### Quiero cambiar el orden de mis aniversarios. {#q-anniversary-order}

Los aniversarios se ordenan automáticamente por la fecha más próxima y no pueden reordenarse manualmente.

---

## 💌 Tarjetas de mensaje {#tarjeta-mensaje}

### ¿Puedo editar o eliminar una tarjeta de mensaje que ya se envió? {#q-card-edit}

Puedes editar o cancelar una tarjeta de mensaje enviada mientras tu pareja todavía no la haya abierto. Abre la tarjeta y pulsa «Editar contenido» para cambiarla, o «Cancelar envío» para cancelarla. Una vez que tu pareja la haya abierto, ya no se puede editar ni cancelar.

Las tarjetas programadas pueden editarse o eliminarse antes de su entrega (incluido el cambio de la foto de portada).

### Mi pareja y yo vivimos lejos. ¿Qué zona horaria se usa para la hora de entrega de las tarjetas? {#q-card-timezone}

La hora de entrega programada se basa en la zona horaria del destinatario. Por ejemplo, si configuras la entrega a las 8:00, la tarjeta llegará a las 8:00 en la hora local de tu pareja.

---

## 🚪 Eliminar cuenta y desvincular pareja {#cuenta}

### ¿Cómo elimino mi cuenta? {#q-delete-account}

En Riamo no utilizamos un sistema de "darse de baja". En su lugar, puedes eliminar tu cuenta directamente desde la aplicación:

«Mi página» (parte inferior de la pantalla de inicio) → icono de engranaje (arriba a la derecha) → Gestionar cuenta en la sección Ayuda del Menú → «Eliminar cuenta de Riamo»

Ten en cuenta que, al eliminar tu cuenta, tus datos, como respuestas y recuerdos, se borran de inmediato y no se pueden recuperar, incluidos los artículos que hayas comprado. Como también se borran los datos que compartís como pareja, tu pareja tampoco podrá seguir usando Riamo. Además, las suscripciones no se cancelan automáticamente. Debes completar el proceso de cancelación por separado.

※ Eliminar tu cuenta no desvincula Apple ni Google. Ten en cuenta que los métodos de inicio de sesión no se pueden desvincular.

[Relacionado: ¿Cómo puedo cancelar mi suscripción?](#q-sub-cancel)  
[Relacionado: ¿Puedo desvincular un método de inicio de sesión que he añadido?](#q-unlink-sign-in)

### ¿Cómo me desvinculo de mi pareja? {#q-unpair}

Riamo está diseñado para usarse en pareja, por lo que no ofrecemos una opción para "desvincular" cuentas. En su lugar, guiamos a los usuarios al proceso de baja, incluida la eliminación de la cuenta.

Artículos relacionados:
- [¿Qué ocurre si mi pareja elimina su cuenta?](#cuenta)
- [¿Cómo puedo darme de baja o eliminar mi cuenta?](#cuenta)

### ¿Qué pasa si mi pareja elimina su cuenta? {#q-partner-deleted}

Riamo está diseñado para utilizarse por parejas. Tras la eliminación de la cuenta de tu pareja, no podrás utilizar el servicio de forma independiente.

Cuando tu pareja elimina su cuenta, se borran los datos que compartíais como pareja y en tu app aparece la pantalla «La cuenta de tu pareja ha sido eliminada.». Para empezar a usar Riamo con una nueva pareja, pulsa «Volver a empezar de cero» para eliminar tu cuenta y regístrate de nuevo. Ten en cuenta que, si tienes una suscripción, no se cancela automáticamente al eliminar tu cuenta.

Por ejemplo, en el caso de una pareja A y B:
- La persona A elimina su cuenta
- En la app Riamo de B aparece una pantalla que le informa de la eliminación de la cuenta de A y le solicita su consentimiento para eliminar su propia cuenta, ya que no será posible seguir utilizándola

---

## 💳 Suscripción {#suscripcion}

### ¿Qué funciones incluye la suscripción? {#q-sub-features}

Las funciones incluidas son las siguientes:

- Experiencia sin anuncios
- Tickets cada mes para desbloquear temas del Test de pareja
- Personalización de la Lista de deseos
- Más fotos disponibles para los recuerdos del mes
- Más recuerdos que puedes registrar al cumplir deseos de tu lista
- Puntos Riamo ×2 (excepto las recompensas de misiones)

### ¿Necesitamos los dos una suscripción? {#q-sub-both}

No — si cualquiera de los dos se suscribe, ambos disfrutáis de las funciones premium.

### ¿Dónde puedo consultar mi plan y la próxima fecha de renovación? {#q-sub-contract}

Desde «Mi página» (parte inferior de la pantalla de inicio) → «Ver plan» en el banner de Riamo Plus, puedes consultar tu plan, el precio y la próxima fecha de renovación, entre otros datos. Si la suscripción es de tu pareja, la próxima fecha de renovación no se muestra.

### ¿Cómo cancelo mi suscripción? {#q-sub-cancel}

La cancelación se hace en Google Play o en la App Store, donde te suscribiste. También puedes abrir la pantalla de gestión de la tienda desde «Mi página» en Riamo → «Ver plan» → «Gestionar plan». Para obtener más información, consulta las páginas siguientes.

- [Cancelar, pausar o cambiar una suscripción de Google Play (Centro de ayuda de Google Play)](https://support.google.com/googleplay/answer/7018481)
- [Cómo cancelar una suscripción en Apple (Soporte técnico de Apple)](https://support.apple.com/es-es/118428)

### ¿Las funciones premium se desactivan inmediatamente al cancelar? {#q-sub-cancel-timing}

Aunque canceles a mitad de periodo, podrás seguir utilizando las funciones de pago hasta la siguiente fecha de renovación. Ejemplo: para una suscripción válida hasta el 31 de julio, si cancelas el 29 de julio, podrás seguir utilizándola hasta el día 31.

### ¿Perderé el acceso a las funciones de pago que estaba utilizando (como las respuestas del Test de pareja o las categorías añadidas a «Nuestros planes por hacer») después de cancelar? {#q-sub-after-cancel}

Los Test de pareja que ya hayas desbloqueado seguirán estando accesibles después de la cancelación, y los tickets que te queden no caducarán al cancelar. Sin embargo, tras la cancelación ya no podrás filtrar tu lista «Nuestros planes por hacer» por las categorías añadidas durante el periodo de suscripción. Los elementos de esas categorías no se eliminan y podrás seguir viéndolos en «Todo».

### Si cambio de dispositivo durante el periodo de suscripción, ¿se transferirá la suscripción? {#q-sub-device-change}

La información del contrato de suscripción está vinculada a la cuenta de App Store/Google Play utilizada en el momento de la compra, no a tu cuenta de inicio de sesión de Riamo. Después de cambiar de dispositivo, inicia sesión en App Store/Google Play con la misma cuenta utilizada para la compra y, a continuación, selecciona [Restaurar compras] en la pantalla de compra de la suscripción.

※ Las suscripciones no se pueden transferir entre diferentes sistemas operativos (Android → iOS / iOS → Android). En tales casos, cancela la suscripción en la tienda donde se compró originalmente y vuelve a comprarla en la tienda de tu nuevo sistema operativo.

- [Cancelar, pausar o cambiar una suscripción de Google Play (Centro de ayuda de Google Play)](https://support.google.com/googleplay/answer/7018481)
- [Cómo cancelar una suscripción en Apple (Soporte técnico de Apple)](https://support.apple.com/es-es/118428)

### Tengo suscripción pero las funciones premium no funcionan. {#q-sub-not-working}

La información del contrato de suscripción está vinculada a la cuenta de App Store/Google Play utilizada en el momento de la compra, no a tu cuenta de inicio de sesión de Riamo. Comprueba que la cuenta de la tienda es la que está suscrita al servicio. Si estás utilizando la cuenta correcta y sigues sin poder acceder a las funciones de pago, ponte en contacto con el servicio de asistencia a través de «Mi página» → icono de engranaje (arriba a la derecha) → «Contacto» en la sección Ayuda del Menú.

---

## 🎟 Cupones de recomendación {#recomendacion}

### ¿Dónde puedo introducir un cupón de recomendación? {#q-referral-where}

Puedes introducirlo en la pantalla «¿Tienes un cupón de recomendación?» al empezar a usar la app. Si no lo introdujiste, también puedes hacerlo más tarde desde «Introducir cupón de recomendación» en el Menú, dentro de los 30 días posteriores a emparejaros.

### Introduje un cupón, pero no recibí el ticket. {#q-referral-not-received}

Comprueba lo siguiente:

- El ticket se entrega cuando os emparejáis con vuestra pareja. Solo introducir el cupón no basta para recibirlo
- El cupón solo puede introducirse dentro de los 30 días posteriores a emparejaros
- La recompensa solo puede recibirse una vez por pareja. Si tu pareja ya lo introdujo, aparecerá como recibida
- No podéis usar vuestro propio cupón

### ¿Recibimos un ticket cada vez que recomendamos a alguien? {#q-referral-limit}

La pareja que recomienda puede recibir tickets por hasta 5 parejas al mes. La pareja de amigos recomendada siempre recibe su ticket.

### ¿Dónde podemos ver nuestro cupón de recomendación? {#q-referral-own-code}

Podéis verlo desde «Recomendar a un amigo» en el Menú. Desde ahí también podéis copiar el mensaje de recomendación o el cupón y compartirlo con vuestros amigos.

---

## 🏠 Habitación, tienda y Puntos Riamo {#sorpresas}

### ¿Cómo consigo Puntos Riamo? {#q-point-earn}

Ganáis Puntos Riamo al hacer lo siguiente:

- Responder juntos una pregunta: +10 pt
- Completar juntos un test de pareja: +30 pt
- Añadir el recuerdo del mes al álbum: +15 pt (una vez por persona)
- Completar las Misiones de principiante

Los Puntos Riamo son compartidos por los dos. Mientras estéis suscritos a Riamo Plus, ganaréis el doble de puntos (excepto las recompensas de misiones).

### ¿Cómo desbloqueo más muebles y objetos? {#q-furniture-unlock}

Con los Puntos Riamo que acumuléis, podéis comprar en la tienda los muebles, papeles tapiz y suelos que más os gusten. Para entrar en la tienda, pulsa el icono de tienda en la esquina inferior derecha de la pantalla de inicio. Además, a veces también recibiréis muebles como regalo de las Misiones de principiante.

### ¿Puedo comprar varias unidades del mismo mueble? {#q-furniture-multiple}

Puedes comprar el mismo mueble varias veces. Los muebles con variaciones de color también pueden comprarse varias veces en el mismo color. Los papeles pintados y los suelos se compran una vez por color.

※ Si tu app no está actualizada, los muebles con variaciones de color solo pueden comprarse una vez por color.

### ¿Los cambios de decoración se reflejan también en la habitación de mi pareja? {#q-room-shared}

Sí, la habitación es compartida entre los dos. Cuando uno de vosotros guarda los cambios de decoración, también se reflejan en la habitación de la otra persona. Si los dos redecoráis al mismo tiempo, se aplicarán los cambios que se hayan guardado en último lugar.

### He puesto un mueble para dos, pero solo se sube una mascota. {#q-room-pair-ride}

Si un mueble para dos, como la Cama doble o un Sofá para dos, está colocado justo en el borde izquierdo o derecho de la habitación, las dos mascotas se saldrían de la pantalla al subirse. En ese caso, solo se sube una mascota y se queda en el centro del mueble. Si quieres que se suban las dos, prueba a mover el mueble un poco hacia el centro de la habitación al redecorar.

> Si las mascotas se suben a un mueble, y a cuál, cambia cada vez que abres la app. Si hay varios muebles a los que pueden subirse, eligen solo uno, así que no siempre estarán las dos juntas.

### ¿Puedo cancelar o devolver un mueble que he comprado? {#q-furniture-refund}

Por el momento, no hay funciones para cancelar compras, hacer devoluciones ni revender muebles. Ten en cuenta que, aunque compres por error más unidades, la compra no se puede cancelar.

### ¿Se añadirán los muebles que he solicitado? {#q-furniture-request}

Tendremos en cuenta las solicitudes que recibimos como referencia para crear nuevos muebles en el futuro. Ten en cuenta que no podemos responder a cada solicitud de forma individual ni garantizar que se añadan.

---

## ❓ Otros {#otros}

### ¿Qué hago si una pregunta me parece difícil o no tengo ganas? {#q-skip-question}

No hay presión. Un simple «lo intentamos mañana» está bien. Id a vuestro propio ritmo.

### He visto un anuncio desagradable. ¿Podéis hacer algo al respecto? {#q-ads}

Lamentamos mucho las molestias. Tenemos configuraciones de bloqueo para evitar anuncios de categorías inapropiadas. Sin embargo, cuando la propia aplicación anunciada se distribuye como herramienta de seguridad o de IA, por ejemplo, no siempre es posible detectar de antemano si el contenido del anuncio utiliza un lenguaje alarmista o engañoso. Si ves un anuncio malintencionado, haz una captura de pantalla y contacta con nosotros a través del formulario de consulta.

Ten en cuenta que los anuncios y las funciones de pago nos ayudan a mantener un funcionamiento estable y a seguir desarrollando nuevas funciones. Agradecemos tu comprensión.

---

## 📮 ¿Sigues necesitando ayuda?

Contáctanos desde Menú → «Contacto».

</div>
