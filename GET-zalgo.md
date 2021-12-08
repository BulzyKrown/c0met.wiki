```md
GET moderation/zalgo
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
  --url 'https://c0met.xyz/moderation/zalgo?text=Hola%20mundo' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'sw') {

		let inf = await Comet.Zalgo('Hola mundo');
		msg.channel.send(inf);

	}

});
```

### Respuesta (200): 
```js
{
  "code": 200,
  "original": "Hola mundo",
  "converted": "H̡̖̳͎͙̯̬͌́ͤ̅̏ǒ̻͊̔̾͆͛͒l̨̘͎̬͎̝̿ͩą̯̗͒̇ͮͤ͢ͅ ̳̤ͪ̄̊̅̓̏̑͝m̏̂ͧ̅̅̍̓͏̷͕̤u̧͔ͮ̂̌ͦ̑ͮͦ͠nͥ̈́̂̎ͧͭͧ̂͏͏͇͓͓d̢̻̺̞̜͖̹̪̥͗ͣ͌̈́ͪͫ̕o͐̿͋͏̡̫"
}
```