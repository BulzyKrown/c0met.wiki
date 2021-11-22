```md
GET imgedit/beautiful
```
Muestra al **Tío Stan** de Gravity Falls adorándote.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|true|
|Query|avatar|String|true|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/beautiful?avatar=https://cdn.discordapp.com/avatars/401946440332476426/a_12f282fc05d08ed65dd01001731fa9f8.gif?size=4096' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'beautiful') {

		let img = await Comet.Beautiful(msg.author.displayAvatarURL({ format: 'png' }));
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/778000962488369224/912079968861827112/assets2F-Li-cLP6GBOqG692kjVN2F-M_r3jjvV2FPsmbeV55b2F-M_rEfzJyfBJNXaEOWSU2Fbeautiful.png)