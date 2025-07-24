 Создание и добавление компонентов юнитов

Компоненты — это модульные части юнитов (например, статы, ввод, свет). Они наследуют `ActorComponent.gd` (для узлов) или `Resource` (для данных).

## Как создать новый компонент
1. Создайте скрипт в `res://app/scripts/components/`, наследующий `ActorComponent.gd` или `Resource`.
2. Добавьте в словарь `COMPONENTS` в `ActorFactory.gd`:
```gdscript
   const COMPONENTS: Dictionary = {
       # ... существующие
       "MyNewComponent": preload("res://app/scripts/components/MyNewComponent.gd")
   }
```
Реализуйте init(owner_actor: Actor) для инициализации (если это узел).
Добавьте логику (например, в _process() или через сигналы).
Пример: Новый компонент "HealthRegenComponent"

```gdscript
# res://app/scripts/components/HealthRegenComponent.gd
class_name HealthRegenComponent
extends ActorComponent

@export var regen_rate: int = 1

func init(owner_actor: Actor) -> void:
    super.init(owner_actor)
    # Подключите к сигналу хода, если нужно
    TurnManager.turn_changed.connect(_on_turn)

func _on_turn(state: TurnManager.TurnState) -> void:
    if state == TurnManager.TurnState.PLAYER_TURN and actor.stats:
        actor.stats.current_hp += regen_rate
```

Как добавить компонент к юниту
Откройте actors.json.
В объекте юнита добавьте в "components":
```JSON

"MyNewComponent": {
    "regen_rate": 2
}
```
Создайте юнита: ActorFactory.create_actor("id", position) — фабрика автоматически добавит компонент.

Best practices:
 - Если компонент взаимодействует с менеджерами (например, LightingManager), регистрируйте в init() и удаляйте в _notification(NOTIFICATION_PREDELETE).
 - Используйте @export для конфигурируемых свойств в JSON.
 - Проверяйте наличие других компонентов: actor.has_component("StatsComponent").
 - Тестируйте: Добавьте к "player" и проверьте в игре.
См. [Юниты](./Units.md) для полного процесса.