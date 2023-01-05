ver. 1

---

що використовував під час роботи:
- [функції дати\часу\інтервалів у postgres](https://postgrespro.ru/docs/postgrespro/15/functions-datetime)
- 

---

1. Для відношення Card, зміни:
    - замінити назву поля box_number на repetition_level (можливі значення 0, 1, 2, 3, 4, 5, 6, 7, 8). 
    - додати поле memorization_stage

2. Алгоритм базується на двох процесах - навчання і повторення, відповідно до кожного створено поле.

Процес навчання - це повторення картки безумовно через певні інтервали часу (безумовно - значить не залежить від відповіді перед цим - вірна чи невірна).

| memorization_stage | коли показувати  |
|--------------------|------------------|
| 0                  | 0                |
| 1                  | + 5 sec          |
| 2                  | + 25 sec         |
| 3                  | + 120 sec        |
| 4                  | + 600 sec        |
| 5                  | + 3600 sec  (1h) |
| 6                  | + 18000 sec (5h) |
| 7                  | + 86400 sec (24h)|

"Коли показувати"- не раніше зазначеного часу (інтервали описані від старту навчання - перший показ слова і внесення його для вивчення.)
Ці покази вважаються пріоритетними.
Тобто отбираються всі картки для яких (current_time - поточний час)
```SQL
select *
from card
where (
(memorizaton_level = 0 AND (card.last_date + 5 sec) > current_time) OR
(memorizaton_level = 1 AND (card.last_date + 25 sec) > current_time) OR
(memorizaton_level = 2 AND (card.last_date + 120 sec) > current_time) OR
(memorizaton_level = 3 AND (card.last_date + 600 sec) > current_time) OR
(memorizaton_level = 4 AND (card.last_date + 3600 sec) > current_time) OR
(memorizaton_level = 5 AND (card.last_date + 18000 sec) > current_time) OR
(memorizaton_level = 6 AND (card.last_date + 86400 sec) > current_time) OR
)
ORDER BY memorization_level, card.last_time 
```

Існує другий поток показів, який регулюється в залежності від repetition_level (0 - "найгірший рівень", "8" - "найкращій рівень")
Це поле заповнюється 0 при заведенні картки.
Перші сутки - 24 години (86400 секунд) після заведення слова воно не попадає в цей потік. 
Потім - відбираються всі які є на повторенні, в першу чергу всі з найгіршим рівнем засвоєння і "найдавніші".
З показником repetition_level = 8 в цей підзапит не попадають
```SQL
select *
from card
where (
repetition_level in (0, 1, 2, 3, 4, 5, 6, 7) AND (card.last_date + 86400 sec) > current_time
)
ORDERED BY repetition_level, card.last_date
```

Третій потік карток - ті які були вже добре завчені, але пройшов досить довгий час від останнього контакту з ними

```SQL
from card
where (
repetition_level = 8 AND (card.last_date + 180 days) > current_time
)
ORDERED BY card.last_date
```

Результат всіх цих запитів об'єднується і сортується
ORDERED BY memorization_stage, repetition_level, last_date

Беремо одну "верхню" картку, показуємо клієнту.
- незалежно від відповіді
    - memorize_stage = memorize_stage if memorize_stage = 7 else memorize_stage + 1
    - last_date = current_date
- відповідь "знаю"
    - repetition_level = repetition_level if repetition_level = 8 else repetition_level + 1
- відповідь "не знаю"
    - repetition_level = repetition_level if repetition_level = 0 else repetityion_level - 1


