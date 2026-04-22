# Documentation Update Rules

## 1. Загальний принцип

Документація OrderFlow оновлюється **разом зі змінами системи**, а не після них. Жодна зміна вимог, архітектури або API не вважається завершеною, доки не актуалізовано відповідні Markdown-документи та не пройдено автоматичну збірку сайту.

## 2. Правила оновлення за типом змін

| Тип зміни | Канонічний документ | Що оновити додатково |
|---|---|---|
| Нова функція або зміна поведінки | `architecture/SSD.md` | `quality/test-strategy.md`, `quality/test-cases.md`, `quality/traceability-matrix.md`, `docs/api/openapi.yaml` |
| Архітектурна зміна | `architecture/SDD.md` | `architecture/ISD.md`, `developer/onboarding.md`, `ci-cd-docs.md` |
| Інфраструктурна зміна | `architecture/ISD.md` | `ci-cd-docs.md`, `developer/onboarding.md` |
| Зміна API | `api/openapi.yaml` | `api/README.md`, `quality/test-cases.md`, `quality/traceability-matrix.md`, за потреби `architecture/SSD.md` |
| Зміна тестового підходу | `quality/test-strategy.md` | `quality/test-cases.md`, `quality/traceability-matrix.md` |

## 3. Definition of Done для змін у документації

Зміна вважається завершеною, якщо:

- оновлено документ-джерело згідно з принципом SSOT;
- актуалізовано всі похідні документи;
- посилання між документами не зламані;
- локальна або CI-збірка `mkdocs build` пройшла успішно;
- зміни зафіксовані в `CHANGELOG.md`, якщо вони впливають на версію документації.

## 4. Правила для Pull Request

Перед злиттям Pull Request необхідно перевірити:

1. Чи не дублюється функціональна вимога в кількох документах без потреби.
2. Чи збережено відповідність між SSD, SDD, ISD і тестовими документами.
3. Чи оновлено `traceability-matrix.md`, якщо з’явився новий `FR-*` або `NFR-*`.
4. Чи відповідає `openapi.yaml` фактичному API-контракту.
5. Чи збирається статичний сайт документації без помилок.

## 5. Відповідальність за актуальність

- **аналітик / product owner** відповідає за коректність SSD;
- **технічний лід / розробник** відповідає за SDD, ISD та API-контракт;
- **QA** відповідає за test strategy, test cases і traceability matrix;
- **reviewer PR** перевіряє узгодженість усіх змін між документами.
