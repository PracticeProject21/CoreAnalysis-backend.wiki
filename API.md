# API
## Получение отчёта
### POST `/api/report/`
**Input**

_params_:
| name | values |
| ---- | ------ |
| type | `sun`, `ultraviolet` | 

**Output**

_JSON example_:
```json
{
  "report_id": 1,
  "photo": "https://i.picsum.photos/id/1031/200/3000.jpg?hmac=c28LIVtJE8EpnqWXFYrnfeS-nPWafthF-XkQN4DHHg8",
  "photo_type": "sun",
  "segments": 
  [
    {
      "segment_id": 1,
      "percent": 0.36,
      "properties": 
          [
            {
              "name": "sun_type",
              "title": "Тип",
              "value": 
              {
                "name": "formation",
                "title": "Порода"
              }
            },
            {
              "name": "formation_type",
              "title": "Тип",
              "value":
              {
                "name": "sandstone",
                "title": "Песчанник"
              }
            }
            
          ]
    },
    {
      "segment_id": 2,
      "percent": 0.64,
      "properties": 
          [
            {
              "name": "sun_type",
              "title": "Тип",
              "value": 
              {
                "name": "destruction",
                "title": "Разрушенность"
              }
            },
            {
              "name": "destruction_type",
              "title": "Тип",
              "value":
              {
                "name": "fault",
                "title": "Разлом"
              }
            }
            
          ]
    }
  ]
}
```

## Получение доступных свойств
### GET `/api/fields/`

Возвращает список доступных свойств на основании переданных параметров.

_Query params:_

`key=value`, где `key` - название свойства, `value` - значение свойства. И `key` и `value` указываются в поле `name` ответа.

_Answer:_

* **LIST**: 
    * `name`: String, имя свойства
    * `title`: String, отображаемое название свойства
    * `values`: **LIST**, возможные значения свойства {
        * `name`: String, имя значения
        * `title`: String, отображаемое название
    

 