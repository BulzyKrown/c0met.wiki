```md
GET imgedit/ed
```
Sobre la base de dos imágenes, entregue una con el tipo ED

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|avatar1|String|✅|
|Query|avatar2|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/ed?avatar1=https://cdn.discordapp.com/attachments/862319744987037736/917634980019052614/c4249b3c5acf3f537b025bb0359a8731.png&avatar2=https://cdn.discordapp.com/attachments/862319744987037736/917634980019052614/c4249b3c5acf3f537b025bb0359a8731.png&=' \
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