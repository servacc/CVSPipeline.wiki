## Работа с конфигом.

Предполагается, что модуль реализует функцию `make()`, которая принимает в том числе экземпляр класса `Config`. Тогда работа с конфигом на стороне модуля будет выглядеть следующим образом:
1) Определение структуры конфига. Для этого используется небольшой набор макросов. Пример:
```
Config(DemoModuleConfig,
  Value(name, std::string),
  ValueOptional(depth, double),
  Object(cameraParameters,
    Value(id, int),
    Value(is_left, bool)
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
if (config.depth) {
 alpha = config.depth.value();
}

if ( config.cameraParameters.is_left) {
 left_camera_id = config.cameraParameters.id;
}
```