```md
GET imgedit/stonk
```
Genera una imagen del "meme" Stonk.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|avatar|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/stonk?avatar=https://cdn.discordapp.com/attachments/862319744987037736/917634980019052614/c4249b3c5acf3f537b025bb0359a8731.png?size=4096' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'stonk') {

		let img = await Comet.Stonk(msg.author.displayAvatarURL({ format: 'png' }));
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912532061502443601/lCHc11ytQBVof0nX960AAADyZEFjXcDUNp42GsK3G1hkzIysLYvlJazvYhKBBxqG0UVZljonlnKMCiTpbShUQmOkuq8l5yBYldRUgAsDkHIrGXQYDnAlUCCUWUFwt3La8ZANWuyn5fwCk29SVkClG9QAAAABJRU5ErkJggg.png)