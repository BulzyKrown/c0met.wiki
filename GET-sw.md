```md
GET moderation/sw
```

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|text|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/moderation/sw?text=Chingada%20madre' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'sw') {

		let inf = await Comet.SW('Chingada madre');
		msg.channel.send(inf);

	}

});
```

### Respuesta (200): 
```js
{
  "code": 200,
  "original": "Chingada madre",
  "found": [
    "chinga"
  ],
  "count": 1,
  "porcent": 50
}
```