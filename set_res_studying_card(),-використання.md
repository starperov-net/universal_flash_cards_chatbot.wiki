##### set_res_studying_card(current_card_status: app.serializers.Card, result: bool)

використовується для фіксації у БД результатів роботи користувача з карткою
вхідні параметри (обов'язкові):
    - current_card_status: serializers.Card
        - обов'язковими є поля:
            - id: UUID
            - memorization_stage: 0 <= int <= 7
            - repetition_level: 0 <= int <= 8
    - result: bool (True - вірна відповідь, False - помилкова відповідь)

приклад використання:
```python
from uuid import UUID

from app.base_functions.learning_sets import set_res_studying_card
from app.import serialized

...
await set_res_studying_card(
    current_card_status(
        id=UUID("910df50c-a7b2-4d49-a34a-638ad6d37ac2"),
        memorization_stage=3,
        repetition_level=1,
    ),
    result=True
)
```


