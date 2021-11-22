```md
GET imgedit/ed
```
Sobre la base de dos imágenes, entregue una con el tipo ED

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|true|
|Query|avatar1|String|true|
|Query|avatar2|String|true|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/ed?avatar1=https%3A%2F%2Fcdn.discordapp.com%2Favatars%2F398321973404368927%2Fa_42c43332dfe8f84adea17581695476d0.gif%3Fsize%3D4096&avatar2=%20%20%20%20https%3A%2F%2Fcdn.discordapp.com%2Fattachments%2F844006142824546332%2F912362291335401492%2Ftumblr_3961c7d5765d8a860723cd6efe34d544_65c63425_540.jpg&=' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'ed') {

		let img = await Comet.Ed(
			'https://cdn.discordapp.com/avatars/398321973404368927/a_42c43332dfe8f84adea17581695476d0.gif?size=4096',
			msg.author.displayAvatarURL({ format: 'png' })
				);
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912459068193509406/QlnnhB1ZSGlnVuw8tzxX8D0vgUJonWksAAAAASUVORK5CYII.png)