# API
## Получение отчёта
### `/api/report/`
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