```md
GET temp
```
Genera un token temporal para usar la API.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|true

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url https://c0met.xyz/temp \
  --header 'Token: TU-TOKEN-PERMANENTE'
```
## NPM
El NPM se encarga de forma interna.

### Respuesta (200): 
```js
{
  "token": "TOKEN-TEMPORAL"
}
```