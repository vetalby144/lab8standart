# OrderFlow Documentation

Це повноцінний комплект **Documentation as Code** для системи **OrderFlow**, підготовлений на основі артефактів ЛР-7. Уся документація зберігається в репозиторії у форматі Markdown, проходить через контроль версій і автоматично збирається в статичний сайт за допомогою MkDocs.

![Docs Pipeline](assets/diagrams/docs-pipeline.svg)

## Призначення документаційного репозиторію

Репозиторій реалізує DaC-підхід для таких задач:

- зберігання документації поруч із кодом і технічними артефактами;
- підтримка **Single Source of Truth** для вимог, архітектури, тестів і API-контракту;
- швидка навігація між взаємопов’язаними документами;
- автоматична перевірка та генерація статичного сайту документації.

## Навігація

### Архітектура системи

- [SSD — System Specification Document](architecture/SSD.md)
- [SDD — Software Design Document](architecture/SDD.md)
- [ISD — Infrastructure Specification Document](architecture/ISD.md)

### Якість і тестування

- [Test Strategy](quality/test-strategy.md)
- [Test Cases](quality/test-cases.md)
- [Traceability Matrix](quality/traceability-matrix.md)

### API, процес і супровід

- [API Overview](api/README.md)
- [Developer Onboarding](developer/onboarding.md)
- [Single Source of Truth](governance/single-source-of-truth.md)
- [Documentation Update Rules](governance/update-rules.md)
- [Versioning Policy](governance/versioning-policy.md)
- [CI/CD for Docs](ci-cd-docs.md)
- [Контрольні питання](control_questions.md)

## Логіка побудови документації

| Секція | Головний документ | Для кого призначено |
|---|---|---|
| Вимоги | `architecture/SSD.md` | бізнес, аналітики, QA, розробники |
| Архітектура | `architecture/SDD.md` | розробники, технічні лідери |
| Інфраструктура | `architecture/ISD.md` | DevOps, експлуатація |
| API-контракт | `api/openapi.yaml` | frontend, backend, QA |
| Тестовий підхід | `quality/test-strategy.md` | QA, команда розробки |
| Простежуваність | `quality/traceability-matrix.md` | QA, reviewers |

## Як оновлювати документацію

1. Зміна бізнес-вимоги починається з оновлення **SSD**.
2. Архітектурні наслідки фіксуються в **SDD** та за потреби в **ISD**.
3. Зміни API синхронізуються через `docs/api/openapi.yaml`.
4. Тестові наслідки відображаються в **Test Strategy**, **Test Cases** і **Traceability Matrix**.
5. Після змін документація проходить автоматичну збірку через CI.

## Результат автоматизації

- джерельні Markdown-файли знаходяться в каталозі `docs/`;
- конфігурація статичного сайту описана в `mkdocs.yml`;
- pipeline для перевірки й розгортання документації описано в `.github/workflows/docs.yml`;
- результат збірки формується в каталозі `site/`.
