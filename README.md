# 🎁 Amigo Invisible

Página web para hacer el sorteo del amigo invisible desde un solo teléfono, pasándolo de mano en mano.

Es un único archivo (`index.html`), sin dependencias ni servidor. Funciona en cualquier navegador móvil.

## Características

- **Grupos:** crea tantos grupos como quieras (familias, parejas, equipos…), cada uno con los miembros que haga falta.
- **Sorteo con restricciones:** cada persona regala a alguien de **otro grupo** y cada persona recibe un solo regalo.
- **Tarjetas que se giran:**
  1. Aparece el nombre de quien tiene el turno.
  2. Se le pasa el teléfono y gira la tarjeta para ver a quién regala.
  3. Pulsa «Ocultar y pasar al siguiente»: la tarjeta vuelve a girar y aparece el nombre de la siguiente persona.
- **Email para quien no está:** con «No está aquí · enviar por email», la página prepara el email sin mostrar el resultado en pantalla.
- **Email para uno mismo:** quien acaba de ver su tarjeta puede enviarse el resultado con «Enviármelo por email».
- **Más tarde:** deja a una persona para el final.
- **Guardado automático:** si se cierra o se recarga la página, el sorteo sigue donde estaba.
- **Efecto de nieve** ❄️. Los copos se quedan quietos si el teléfono tiene activada la opción de reducir el movimiento.

## Cómo se usa

1. Abre la página en el teléfono.
2. Pon nombre a los grupos y añade a sus miembros. El email es opcional: si falta, se pide en el momento de enviar.
3. Pulsa **«Hacer el sorteo»**.
4. Ve pasando el teléfono a cada persona según aparezca su nombre.
5. Al terminar, aparece «¡Sorteo completado!». Desde ahí puedes hacer un sorteo nuevo, que conserva los grupos.

> Para que el sorteo sea posible, ningún grupo puede tener más de la mitad de los participantes. Si no se cumple, la página lo avisa.

## Cómo funcionan los emails

La página no envía los emails por sí misma: abre la app de correo del teléfono con el mensaje ya escrito, y solo hay que pulsar «Enviar».

El mensaje **no lleva el nombre** de la persona a quien hay que regalar, sino un enlace:

```
https://tuusuario.github.io/amigo-invisible/#v=GlAwGCmU…
```

Al abrirlo, el destinatario ve su propia tarjeta y la gira para descubrir el resultado. El resultado va codificado dentro del enlace, así que ni quien envía el email ni quien mire la carpeta de «Enviados» lo ve.

> La codificación evita que alguien vea el resultado sin querer, pero no impide hacer trampa: quien abra el enlace a propósito verá el resultado.

## Privacidad

- Los grupos, los nombres, los emails y el sorteo se guardan **solo en el navegador del teléfono** de quien organiza (`localStorage`). No se envían a ningún servidor.
- El resultado del enlace va después de `#`. Esa parte de la dirección nunca se envía al servidor (tampoco a GitHub), así que solo se lee en el teléfono de quien abre el enlace.
- La página que se abre desde el enlace no guarda nada.
- Lo único que sale del teléfono es el email con el enlace, que pasa por el correo de quien lo envía y de quien lo recibe.

Si se borran los datos del navegador o se cambia de teléfono, se pierden los grupos y el sorteo en curso.

## Publicarla en GitHub Pages

1. Crea un repositorio en GitHub (por ejemplo, `amigo-invisible`) y sube `index.html`.
2. En el repositorio, ve a **Settings → Pages**.
3. En *Source*, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Guarda.
4. En un par de minutos estará disponible en `https://tuusuario.github.io/amigo-invisible/`.

> **Importante:** haz el sorteo desde la página publicada, no abriendo el archivo directamente en el ordenador. Los enlaces de los emails se crean a partir de la dirección donde está abierta la página. Si es un archivo local, a los demás no les funcionarán.

Antes del sorteo real, conviene enviarte un email de prueba para comprobar que el enlace se abre bien en el móvil.

## Archivos

| Archivo      | Descripción                                    |
|--------------|------------------------------------------------|
| `index.html` | La aplicación completa (HTML, CSS y JavaScript) |
| `README.md`  | Este documento                                 |
