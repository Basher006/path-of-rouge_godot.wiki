# Добавление новых юнитов

Юниты (акторы) создаются из `actors.json` через `ActorFactory`. Они взаимодействуют с `GridManager` для позиций и `TurnManager` для действий.

## Полный этап добавления нового юнита
1. **Добавьте в JSON (`res://data/actors.json`)**:
```json
   "new_unit": {
       "name": "New Unit",
       "texture_path": "res://app/assets/sprites/new_unit.png",
       "components": {
           "StatsComponent": {
               "max_hp": 50,
               "damage": 8
           },
           "LightSourceComponent": {
               "radius": 5
           }
       }
   }

```
"name": Отображаемое имя.
"texture_path": Путь к спрайту (добавьте в Sprite2D).
"components": Словарь с данными (см. [Компоненты](https://lmarena.ai/c/Components.md)).
Создайте в коде (например, в World.gd для спавна):

```gdscript

var new_unit = ActorFactory.create_actor("new_unit", Vector2i(10, 10))
if new_unit:
    add_child(new_unit)
    GridManager.add_actor(new_unit)
    new_unit.update_fov()  # Если есть свет

```
Взаимодействие с менеджерами:

Добавляется в GridManager для позиционирования.
Действия: Подключите к action_requested (для AI — добавьте компонент с логикой в ENEMY_TURN).
Ходы: В TurnManager._handle_enemy_turn() вызовите perform_turn() для врагов.
Тестирование:

Запустите сцену World.tscn.
Проверьте движение, атаку, свет.

Best practices
 - Для врагов: Добавьте AI-компонент, вызывающий действия в ENEMY_TURN.
 - Баланс: Настраивайте статы в JSON.
 - Спавн: Используйте GridManager.get_player_start_position() для случайных позиций.
 - Если юнит — игрок, добавьте в группу "player" в ActorFactory.
См. [Архитектура](./Architecture.md) для деталей взаимодействия.