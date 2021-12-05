```md
GET imgedit/border
```

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|avatar|String|✅|
|Query|border|Number|✅|
|Query|line|Number|❌|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/border?avatar=https%3A%2F%2Fcdn.discordapp.com%2Favatars%2F461071138127347713%2F644d79a4211da2e1cd6fe465f56f8c04.png%3Fsize%3D4096&border=ff0000&line=5' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'border') {

		let img = await Comet.Border(msg.author.displayAvatarURL({ format: 'png' }), 0xff0000 ,10);
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/800530430301306882/916939316524101642/weALdAGzZ113gAAAABJRU5ErkJggg.png)

<details>

- Original

![Original](https://cdn.discordapp.com/attachments/800530430301306882/916899308698222652/Z.png)

</details>