## Пререквизиты

- Result<T> используется для возвращения ошибок, например, если сервис не нашел бота по переданному `id`

## StrategyService

- Получить список `id` доступных стратегий
  ```Kotlin
  getStrategyIds(): Result<List<Int>>
  ```

- Получить информацию о стратегии по её `id`
  ```Kotlin
  getStrategy(strategyId: Int): Result<backend.common.model.StrategyInfo>
  ```

- Получить количество активных ботов (в статусе running) для стратегии `strategyId`
  ```Kotlin
  getRunningBotsCount(strategyId: Int): Result<Int>
  ```

- Получить информацию о гиперпараметре по его `id`. 
  ```Kotlin
  getHyperParameter(parameterId: Int): Result<backend.common.model.HyperParameterInfo>
  ```

## BotService

### Получение информации

- Получить список `id` созданных ботов
  ```Kotlin
  getBotIds(): Result<List<Int>>
  ```

- Получить бота по его `id`
  ```Kotlin
  getBot(botId: Int): Result<backend.common.model.BotInfo>
  ```

### Управление

- Создать бота для торговли бумагами `securityFigi` по стратегии `strategyId` и дать ему `initialBalance` рублей. В словаре `parameters` указаны значения дополнительных гиперпараметров: значение параметра по его `id`. Метод возвращает `id` созданного бота
  ```Kotlin
  createBot(
      name: String,
      strategyId: Int,
      initialBalance: Double,
      securityFigi: String,
      parameters: HashMap<Int, Double>
  ): Result<Int>
  ```

- Удалить бота
  ```Kotlin
  deleteBot(botId: Int): Result<()>
  ```

- Поставить бота на паузу. Если бот итак на паузе, то ничего не происходит. Возвращает успешность операции
  ```Kotlin
  pauseBot(botId: Int): Result<Boolean>
  ```

- Снять бота с паузы. Если бот итак работает, то ничего не происходит. Возвращает успешность операции
  ```Kotlin
  resumeBot(botId: Int): Result<Boolean>
  ```

- Получить список `id` активных (работающих в данный момент) ботов для `strategyId`
  ```Kotlin
  getRunningBotIds(strategyId: Int): Result<List<Int>>
  ```

## StatisticsService

### Учёт действий ботов

- Бот под номером `botId` купил `quantity` ценных бумаг с идентификатором `figi` по цене `price` в момент времени `timestamp`
  ```Kotlin
  executedBuy(botId: Int, figi: String, quantity: UInt, price: Double, timestamp: Instant)
  ```

- Бот под номером `botId` продал `quantity` ценных бумаг с идентификатором `figi` по цене `price` в момент времени `timestamp`
  ```Kotlin
  executedSell(botUid: Int, figi: String, quantity: UInt, price: Double, timestamp: Instant)
  ```

### Получение статистики

- Получить среднюю доходность в рублях по стратегии (по всем активным ботам) за определенный период (если граница не указана, то считаем её бесконечной)
  ```Kotlin
  getStrategyReturnAverage(
      strategyId: Int,
      timestamp_from: Instant? = null,
      timestamp_to: Instant? = null
  ): Result<Double>
  ```

- Получить историю средней доходности по стратегии (по всем активным ботам). Метки времени в ответе с периодичностью `period`
  ```Kotlin
  getStrategyReturnHistory(
      strategyId: Int,
      period: LocalTime,
      timestamp_from: Instant? = null,
      timestamp_to: Instant? = null
  ): Result<List<backend.common.model.ReturnInfo>>
  ```

- Получить доходность по боту за определенный период
  ```Kotlin
  getBotReturn(
      botId: Int,
      timestamp_from: Instant? = null,
      timestamp_to: Instant? = null
  ): Result<Double>
  ```

- Получить список совершенных сделок бота за определенный период
  ```Kotlin
  getBotHistory(
      botId: Int,
      timestamp_from: Instant? = null,
      timestamp_to: Instant? = null
  ): Result<List<backend.common.model.BotOperation>>
  ```