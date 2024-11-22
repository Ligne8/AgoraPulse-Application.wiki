# How to use the OPENAI function in supabase: 

First choose what type of ad you want to create, two are actually implemented right now:

`- reduction (qr code reduction)`

`- special (special event)`

Then create the according payload: 

```json
{
    "ad_type" : **reduction, special**,
    "input": {
        "fields": {
            **specific offer related fields**
        },
        "tags": ["important", "announcement", "update"],
        "description": "This is a randomly generated description for the announcement.",
        "title": "Exciting New Update!",
        "store_information": {
            "store_name": "La pizza de la MaMa",
            "store_id": "store12345",
            "location": "Paris, France"
        }
    }
}
```
## Example For Reduction offer: 

```json
{
    "ad_type": "reduction",
    "input": {
        "fields": {
            "reduction_value": "20"
        },
        "tags": ["important", "announcement", "update"],
        "description": "This is a randomly generated description for the announcement.",
        "title": "Exciting New Update!",
        "store_information": {
            "store_name": "La pizza de la MaMa",
            "store_id": "store12345",
            "location": "Paris, France"
        }
    }
}
```

## Example For Special Event offer: 

```json
{
    "ad_type": "special",
    "input": {
        "fields": {
            "event_name" : "Mashallah",
            "date" : "11/02/32",
        },
        "tags": ["important", "announcement", "update"],
        "description": "This is a randomly generated description for the announcement.",
        "title": "Exciting New Update!",
        "store_information": {
            "store_name": "La pizza de la MaMa",
            "store_id": "store12345",
            "location": "Paris, France"
        }
    }
}
```
## Invoke the function from the client Side 

Le payload doit absolument contenir les champs spécifiés dans les exemples sous-peine de ne pas fonctionner.

_Vous devez instancier en amont un client supabase avec l'url et la clé API._

```js    
const { data, error } = await supabase.functions.invoke('openai', {
        body: payload, // adapt this depending on reduction or event offer
    });
```

The response will then take a while and it will contain the following fields: 

```json
{
   "success": true,
   "ad_type": "ad_type (reduction, special)"
   "data": "response from the AI"
   "prompt": "this is the generated prompt that is passed to the AI"
}
```