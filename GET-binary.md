```md
GET misc/binary
```

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|text|String|✅|
|Query|method|String|❌|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/misc/binary?text=Hola%20mundo&method=convert' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'bin') {

		let inf = await Comet.Binary('Hola mundo', 'convert');
		msg.channel.send(inf);

	}

});
```

### Respuesta (200): 
```js
{
  "code": 200,
  "response": "1001000 1101111 1101100 1100001 100000 1101101 1110101 1101110 1100100 1101111"
}
```