# Аудит AI-системы найма

Учебный проект по курсу «Этика искусственного интеллекта»

Кейс: компания «ТехноРекрут» готовит внедрение системы «КадроБот 3000» для клиента «МаркетПлюс». Во время аудита обнаружен bias против кандидатов 45+

## Структура

```text
project/
|-- data/
|-- notebooks/
|-- report/
|-- presentation/
`-- README.md
```

Дополнительно в корне лежат `pyproject.toml` и `uv.lock`, чтобы окружение можно было восстановить без ручной установки библиотек

## Что внутри

- `data/hiring_data.csv` - датасет из задания
- `notebooks/fairness_audit.ipynb` - EDA и fairness-анализ
- `report/analytical_note.docx` - аналитическая записка
- `presentation/ethics_ai_hiring_audit.pptx` - презентация на 7 слайдов

## Главный вывод

Модель формально не использует возраст, но использует proxy variables: `graduation_year`, `outdated_vocab`, `youth_hobby`

Из-за этого кандидаты 45+ получают меньше приглашений:

- acceptance rate для <45: 0.70
- acceptance rate для 45+: 0.05
- TPR для <45: 0.74
- TPR для 45+: 0.07

Это похоже на historical bias, который перешел в algorithmic bias

## Запуск ноутбука

```bash
uv sync
uv run jupyter lab
```

Откройте `notebooks/fairness_audit.ipynb` и выполните ячейки сверху вниз

## План

1. зафиксировать baseline fairness-метрик
2. убрать или ослабить proxy variables
3. ввести human-in-the-loop для отказов кандидатов 45+ около порога
4. добавить право на объяснение и апелляцию
5. вести еженедельный мониторинг demographic parity, TPR и FPR
