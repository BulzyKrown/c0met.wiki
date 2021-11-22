```md
GET imgedit/darling
```
Muestra a Zero-Two adorando la imagen que añadas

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
  --url 'https://c0met.xyz/imgedit/darling?avatar=https://cdn.discordapp.com/avatars/401946440332476426/a_12f282fc05d08ed65dd01001731fa9f8.gif?size=4096' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'darling') {

		let img = await Comet.Darling(msg.author.displayAvatarURL({ format: 'png' }));
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912393741451546654/HF9Er375xDXjHJS1Hbqw5KGIeSuhXy3cK7y51qVGuppmF13QGVoCNoil0vaadFoJafqSHU72GkWUrTlVxEyHJu2rYLPCMKDhRxusqHCY3aMW0TupkcaCuobERVsS2LV7QCmnPQla6TI8L8AEE5Fhf3OBgoAAAAASUVORK5CYII.png)