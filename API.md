# API
## Получение-отчёта
### POST `/api/report/`
**Input**

_Query params_:
| name | values |
| ---- | ------ |
| type | `sun`, `ultraviolet` | 

**Output**

_JSON example_:
```json
{
    "report_id": 1,
    "photo_type": "sun",
    "photo_name": "0003251d_768a_457d_8465_06198b4094d3",
    "photo_url": "https://i.picsum.photos/id/240/200/1000.jpg?hmac=ptyFF2N6tMTLdjUc497Svv_atTmY_xPRY5qyYkJeXoA",
    "segments": [
        {
            "segment_id": 1,
            "offset": 0.0,
            "len": 0.16666666666666666,
            "properties": [
                {
                    "name": "photo_type",
                    "title": "Тип фотографии",
                    "value": {
                        "name": "sun",
                        "title": "Дневной свет"
                    }
                },
                {
                    "name": "sun_type",
                    "title": "Тип",
                    "value": {
                        "name": "destruction",
                        "title": "Разрушенность"
                    }
                },
                {
                    "name": "destr_kind",
                    "title": "Вид",
                    "value": {
                        "name": "fault",
                        "title": "Разлом"
                    }
                }
            ]
        },
        {
            "segment_id": 2,
            "offset": 0.16666666666666666,
            "len": 0.833333333333333,
            "properties": [
                {
                    "name": "photo_type",
                    "title": "Тип фотографии",
                    "value": {
                        "name": "sun",
                        "title": "Дневной свет"
                    }
                },
                {
                    "name": "sun_type",
                    "title": "Тип",
                    "value": {
                        "name": "destruction",
                        "title": "Разрушенность"
                    }
                },
                {
                    "name": "destr_kind",
                    "title": "Вид",
                    "value": {
                        "name": "fault",
                        "title": "Разлом"
                    }
                }
            ]
        }
    ]
}
```

## Получение-доступных-свойств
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
    

## Report API
Методы для работы с отчётами 
### GET `/api/reports/`
Получить список всех отчётов

> TODO:
> _Query params_:
> | name | values | description |
> | ---- | ------ | --------------------|
> | my   | `true`, `false` | Только мои отчёты | 

_Response json_:
Список объектов, аналогичных **POST `/api/report/`**

### GET `/api/reports/{report_id}/`
Получить конкретный отчёт

_Response codes_:
| code | descroption |
| ---- | ----------- |
| 200  | OK |
| 401  | Unauthorized |
| 404  | Not Found |

### DELETE`/api/reports/{report_id}/`
Удалить конкретный отчёт

_Response codes_:
| code | descroption |
| ---- | ----------- |
| 204  | OK |
| 401  | Unauthorized |
| 403  | Permission denied|
| 404  | Not Found |

### GET`/api/reports/{report_id}/file/`
Получить файл с описанием отчёта

_Response codes_:
| code | descroption |
| ---- | ----------- |
| 200  | OK |
| 401  | Unauthorized |
| 404  | Not Found |

### POST `/api/reports/{report_id}/add_segment/`
Создать новый пустой сегмент в конце списка.
_Только для автора отчёта_ 

_Response JSON_:
**Segment object**

_Response codes_:
| code | descroption |
| ---- | ----------- |
| 201  | Created |
| 401  | Unauthorized |
| 403  | Permission denied |
| 404  | Not Found |

### PUT `/api/segments/{segment_id}/`
Редактировать сегмент.
_Только для автора отчёта_ 

_Body params_:
| name | values | description |
| ---- | ------ | --------------------|
| offset | float `[0, 1]` | Позиция начала семента | 
| properties | Object | Описание свойств| 

#### Как описывать свойства
Объект с описанием свойств имеет следующий вид:
```
{
    "имя свойства": "имя значения свойства",
    "имя свойства": "имя значения свойства",
    ...
}
```

_Response codes_:
| code | description |
| ---- | ----------- |
| 204  | Updated |
| 401  | Unauthorized |
| 403  | Permission denied |
| 404  | Not Found |


### DELETE`/api/segments/{segment_id}/`
Удалить конкретный сегмент

_Response codes_:
| code | description |
| ---- | ----------- |
| 204  | OK |
| 401  | Unauthorized |
| 403  | Permission denied|
| 404  | Not Found |
