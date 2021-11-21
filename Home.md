# Comet API
Mejora de Nanite API

## ¡Bienvenido!
Para que puedas usar nuestros servicios disponemos de dos modos, **Rest client** y **NPM** los cuales están descritos más abajo. Espero que disfrute de la API. :D

## Rest client
Para las peticiones tendrá que añadir un **header** llamado Token y de _Value_ tendrá que añadir la clave que se le dará al ingresar a nuestro servidor de [Discord](https://discord.com/invite/aFaFUY9755) o ingresando al [panel](https://c0met.xyz/panel).

> ⚠️ Se recomienda usar el [NPM](https://www.npmjs.com/package/c0met) que comprobara si el token sigue siendo valido. Este modo es recomendado usar solo si quieres probar las **endpoints**, no para mantenerlo en modo de producción.

Para realizar peticiones HTTP requerira de algún **wrapper:**
- [superfetch](https://www.npmjs.com/package/superfetch)
- [axios](https://www.npmjs.com/package/axios)
- [node-fetch](https://www.npmjs.com/package/node-fetch)
- [node-superfetch](https://www.npmjs.com/package/node-superfetch)
- [superagent](https://www.npmjs.com/package/superagent)

### Ejemplo con node-fetch
```js
const { get } = require('node-superfetch');

const { body } = await get('https://com3t.xyz/imgedit/glitch').set('Token', 'tu token');
```

### Token
En este apartado, sabrás como conseguir el **Token** que se necesita para usar la api de esta manera.

> ⚠️ Existe un **endpoint** que entrega un **token**, ten en cuenta que ese token que se entrega **NO ES EL TOKEN QUE TE DA ACCESO A LA API**