### Пререквизиты

- Слово "доходность" означает прибыль в рублях, относительно начального количества денег у бота
- Везде, где передаётся валюта, (пока что) имеются ввиду рубли

Про auth: https://ktor.io/docs/jwt.html

1. Авторизированный пользователь везде будет передавать header: `Authorization: Bearer {{auth_token}}`.
2. Ручки, для которых необходима авторизация будут помечены 🟢 


### Регистрация
Route: `POST /user/signup`

Request JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "username": {
      "type": "string"
    },
    "password": {
      "type": "string"
    }
  }
}
```

### Вход
Route: `POST /user/signin`

Request JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "username": {
      "type": "string"
    },
    "password": {
      "type": "string"
    }
  }
}
```

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "jwt": {
      "type": "string"
    }
  }
}
```

### Добавить Тинькофф токен 🟢
Route: `POST /user/token`

Request JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "token": {
       "type": "string"
    }
  }
}
```

### Получить Тинькофф токены 🟢
Route: `GET /user/token`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "tokens": {
      "type": "array",
      "item": {
        "type": "string"
      }
    }
  }
}
```

### Получить доступную сумму по токену 🟢
Route: `GET /user/token/amount?token=<token>`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "amount": {
      "type": "number"
    }
  }
}
```

### Список id стратегий
Route: `GET /strategy`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "strategies": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": "number"
        }
      }
    }
  }
}
```

### Стратегия по id
Route: `GET /strategy/{id}`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "risk": {
      "type": "enum",
      "values": ["low", "medium", "high"]
    },
    "parameters": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": "number"
        }
      }
    }
  }
}
```

### Гиперпараметр по id
Route: `GET /parameter/{id}`

- 0 - security id (number!!!)
- 1 - initial balance

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "type": {
      "type": "enum",
      "values": ["int", "float"]
    },
    "min": {
      "type": "number",
      "optional": true
    },
    "max": {
      "type": "number",
      "optional": true
    }
  }
}
```

### Список id ботов 🟢
Route: `GET /bot`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "bots": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": "number"
        }
      }
    }
  }
}
```

### Бот по id 🟢
Route: `GET /bot/{id}`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "strategyId": {
      "type": "number"
    },
    "balance": {
      "type": "number"
    },
    "status": {
      "type": "enum",
      "values": ["running", "paused", "stopped", "unknown"]
    },
    "parameters": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "number"
          },
          "value": {
            "type": "number"
          }
        }
      }
    }
  }
}
```

### Создать бота 🟢
Route: `POST /bot`

Request JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "strategy": {
      "type": "object",
      "properties": {
        "id": "number"
      }
    },
    "parameters": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {
             "type": "number"
          },
          "value": {
             "type": "number"
          }
        }
      }
    }
  }
}
```

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "bot": {
      "type": "number"
    }
  }
}
```

### Остановить бота 🟢
Route: `DELETE /bot/{id}`

### Изменить статус бота 🟢
Route: `PUT /bot/{id}`

Request JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "status": {
       "type": "enum",
       "values": ["running", "paused"]
    }
  }
}
```

### Получить список акций
Route: `GET /security`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "securities": {
       "type": "array",
       "item": {
          "type": "object",
          "properties": {
             "name": {
               "type": "string"
             },
             "id": {
               "type": "number"
             }
           }
        }
     }
  }
}
```

### Получить кол-во активных ботов (в статусе running) для стратегии
Route: `GET /strategy/{id}/active`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "bots": {
      "type": "object",
      "properties": {
        "count": {
          "type": "number"
        }
      }
    }
  }
}
```


### Получить среднюю доходность по стратегии (по всем активным ботам) за определенный период
Route: `GET /strategy/{id}/average_return?timestamp_from=value&timestamp_to=value`

Замечание: в запросе могут быть не специфицированы значения времен, т.е. их может не быть, считать, что это означает крайние возможные позиции во времени. 

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "average_return": {
      "type": "number"
    }
  }
}
```

### Получить историю средней доходности по стратегии (по всем активным ботам) для построения графика (можно, например, за каждый день выдавать)
Route: `GET /strategy/{id}/return_history`

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "return_history": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "timestamp": {
            "type": "number"
          },
          "average_return": {
            "type": "number"
          }
        }
      }
    }
  }
}
```

### Получить доходность по боту за определенный период 🟢
Route: `GET /bot/{id}/return?timestamp_from=value&timestamp_to=value`

Замечание: в запросе могут быть не специфицированы значения времен, т.е. их может не быть, считать, что это означает крайние возможные позиции во времени. 

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "return": {
      "type": "number"
    }
  }
}
```

### Получить историю совершенных сделок бота 🟢
Route: `GET /bot/{id}/operations`

Замечание: поле `executed_price` -- цена сделки, `return` -- доходность бота сразу после совершения сделки.

Response JSON Schema:
```json
{
  "type": "object",
  "properties": {
    "operations": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "type": {
            "type": "enum",
            "values": ["buy", "sell"]
          },
          "timestamp": {
            "type": "number"
          },
          "executed_price": {
            "type": "number"
          },
          "return": {
            "type": "number"
          }
        }
      }
    }
  }
}
```