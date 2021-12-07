```md
GET information/precolor
```
Obten información respecto al color predominante de una imagen. (Estilo Discord)

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|image|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/information/mcserver?ip=mc.hypixel.net' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'precolor') {

		let pc = await Comet.PreColor(msg.author.displayAvatarURL({ format: 'png' }));
		msg.channel.send(pc);

	}

});
```

### Respuesta (200): 
```js
{
  "code": 200,
  "hex": "#352926"
}
```

<details>

- Imagen referencial del ejemplo

![Original](https://cdn.discordapp.com/attachments/862319744987037736/917634980019052614/c4249b3c5acf3f537b025bb0359a8731.png)

</details>