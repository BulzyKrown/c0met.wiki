```md
GET information/screenshot
```
Obten una vista previa respecto a una imagen.


> ⚠️ Endpoint desactivada hasta nuevo aviso.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|url|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.