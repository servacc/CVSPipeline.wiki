## Работа с конфигом.

Предполагается, что модуль реализует функцию `make()`, которая принимает в том числе экземпляр класса `Config`. Тогда работа с конфигом на стороне модуля будет выглядеть следующим образом:
1) Определение структуры конфига. Для этого используется небольшой набор макросов. Пример:
```
DECLARE_CONFIG( DemoModuleConfig,
  VALUE( name, std::string),
  VALUE_OPTIONAL( depth, double),
  OBJECT( cameraParameters,
    VALUE( id, int),
    VALUE_DEFAULT( is_left, bool, false)
  )
)
```
После этого пользователю становится доступен класс `DemoModuleConfig`.

2) Разбор конфигурации. Для этого надо обратиться к экземпляру класса `Config` и вызвать метод `parse()`, передав в параметры шаблона созданный выше `DemoModuleConfig`.
```
std::optional<DemoModule> make(Config source) {
  auto config = source.parse<DemoModuleConfig>();
  if (!config) {
    return std::nullopt;
  }
 ...
```
Если функция вернула не пустой optional, то значит пришедшие данные удовлетворяют заданной структуре. С этого момента у нас есть полный доступ ко всем необходимым полям.

3) Получение значений.
```
LOG_INFO("Name: " + config.name);
// если поле помечено как optional, то перед доступ к значению следует убедиться, что оно было задано
if (config.depth_) {
 alpha = config.depth_.value();
}

if ( config.cameraParameters_.is_left_) {
 left_camera_id = config.cameraParameters_.id_;
}
```

## "global" значения

В конструктор `Config` наряду с "корневым" `ptree`, которое будет разбираться в функции `make()`, можно передать дополнительное значение типа `boost::property_tree::ptree`, в котором будут искаться "глобальные" значения. Для того, чтобы поиск таких значений выполнялся, необходимо добавить в макросы `VALUE`, `VALUE_OPTIONAL` и `VALUE_DEFAULT` последний аргумент со значением `SEARCH_IN_GLOBAL` (в будущем это, вероятно, будет изменено). Например:

```
DECLARE_CONFIG( DemoModuleConfig,
  VALUE( name, std::string, SEARCH_IN_GLOBAL),
  VALUE_OPTIONAL( depth, double),
  OBJECT( cameraParameters,
    VALUE( id, int),
    VALUE_DEFAULT( is_left, bool, false)
  )
)
```

Тут, во второй строке в макрос `VALUE` добавлен аргумент `SEARCH_IN_GLOBAL`. Теперь мы можем в конструктор `Config` передать `ptree` со следующим содержанием:

```
{ "name" : "global_name" }
```

Тогда при вызове `config.parse()` значение для поля `name_` будет искаться в дополнительном `ptree` в случае, если в основном оно не было найдено.
Подробные примеры можно посмотреть в тестах.