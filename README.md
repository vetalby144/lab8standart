# Лабораторна робота №8 — Documentation as Code для OrderFlow

Цей репозиторій реалізує вимоги ЛР-8 для проєкту **OrderFlow**, спроєктованого в ЛР-7. Документація організована за принципом **Documentation as Code**: усі артефакти зберігаються в Git-репозиторії у форматі Markdown, пов’язані між собою посиланнями та автоматично збираються у статичний сайт.

## Що входить до складу

- архітектурні документи: SSD, SDD, ISD;
- якісна документація: test strategy, test cases, traceability matrix;
- API-контракт у форматі OpenAPI;
- developer onboarding;
- правила Single Source of Truth, оновлення та версіонування;
- MkDocs-конфігурація;
- GitHub Actions workflow для автоматичної збірки та публікації.

## Структура репозиторію

```text
.
├── .github/workflows/docs.yml
├── CHANGELOG.md
├── docs/
│   ├── api/
│   ├── architecture/
│   ├── assets/
│   ├── developer/
│   ├── governance/
│   ├── quality/
│   ├── ci-cd-docs.md
│   ├── control_questions.md
│   └── index.md
├── mkdocs.yml
├── report.md
├── requirements.txt
└── site/
```

## Запуск локально

```bash
pip install -r requirements.txt
mkdocs serve
```

## Генерація статичного сайту

```bash
mkdocs build --strict
```

Після збірки готовий сайт буде знаходитись у каталозі `site/`.
