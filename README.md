# Claude Skills RU — живой текст и креатив для Claude

> Коллекция авторских [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) для Claude Code и Claude API. Не игрушечные демки, а инструменты, которыми я пользуюсь каждый день.

<p align="center">
  <a href="https://github.com/BislanB/claude-skills-ru/stargazers"><img src="https://img.shields.io/github/stars/BislanB/claude-skills-ru?style=flat-square" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License"></a>
  <a href="https://github.com/sponsors/BislanB"><img src="https://img.shields.io/badge/sponsor-%E2%9D%A4-ff69b4?style=flat-square" alt="Sponsor"></a>
  <img src="https://img.shields.io/badge/lang-RU%20%2F%20EN-green?style=flat-square" alt="Language">
</p>

**English TL;DR:** Two production-grade Claude skills. `humanizer-ru` turns robotic AI text into natural Russian that reads like a human wrote it (built on the classics of Russian editorial style + the actual metrics AI-detectors use). `creativity` is a domain-agnostic creative-thinking engine (TRIZ contradictions, reframing, cross-domain collision) that pushes Claude off the statistically-average answer. Both work in Claude Code and via the API. Drop them in `~/.claude/skills/` and go.

---

## Зачем это

LLM по умолчанию выдаёт **среднее по обучающей выборке** — стерильно, узнаваемо, предсказуемо. Эти скиллы ломают дефолт в двух самых частых задачах:

| Скилл | Что делает | Кому |
|---|---|---|
| 🖋 **[humanizer-ru](skills/humanizer-ru/)** | Превращает ИИ-текст в живой русский: убирает канцелярит, выравнивает ритм, добавляет авторский голос. Хороший текст проходит детекторы как побочный эффект. | копирайтерам, маркетологам, авторам, всем кто пишет на русском с ИИ |
| 💡 **[creativity](skills/creativity/)** | Заставляет Claude искать неочевидное решение: банит дефолт, ищет противоречие (ТРИЗ), переформулирует задачу, сталкивает домены. Одно лучшее решение вместо «вот вам 5 вариантов». | разработчикам, продактам, всем кто застрял на «очевидном» решении |

## Установка

Скиллы работают в **Claude Code** (CLI/IDE) и через **Claude API/Agent SDK**.

```bash
# 1. Клонируй репозиторий
git clone https://github.com/BislanB/claude-skills-ru.git

# 2. Скопируй нужные скиллы в свою папку скиллов Claude Code
#    (глобально для всех проектов)
cp -r claude-skills-ru/skills/humanizer-ru ~/.claude/skills/
cp -r claude-skills-ru/skills/creativity   ~/.claude/skills/
```

На Windows (PowerShell):

```powershell
Copy-Item -Recurse claude-skills-ru\skills\humanizer-ru $env:USERPROFILE\.claude\skills\
Copy-Item -Recurse claude-skills-ru\skills\creativity   $env:USERPROFILE\.claude\skills\
```

Или положи их в `.claude/skills/` внутри конкретного проекта — тогда скилл доступен только в нём.

После этого Claude подхватит скилл автоматически по описанию, либо вызови вручную: `/humanizer-ru` или `/creativity`.

## Как пользоваться

### 🖋 humanizer-ru

```
/humanizer-ru вставь сюда сухой ИИ-текст
```

Три режима (флаг `--mode`):
- **rewrite** *(по умолчанию)* — переписывает текст, сохраняя смысл
- **write** — пишет с нуля по теме
- **audit** — показывает проблемы и маркеры ИИ без переписывания

Плюс тональности (`--tone деловой|дружеский|экспертный|разговорный`) и форматы (`--format статья|пост|письмо|лендинг`).

**Под капотом:** принципы Норы Галь («Слово живое и мёртвое») и Максима Ильяхова («Пиши, сокращай») + понимание метрик, по которым работают детекторы (perplexity, burstiness). Подробности — в [references/detection-science.md](skills/humanizer-ru/references/detection-science.md).

### 💡 creativity

```
/creativity API отдаёт ответ за 3 секунды, надо ускорить
```

Claude не вывалит «добавь кэш и CDN». Он забанит этот дефолт, найдёт противоречие, переформулирует задачу и предложит **одно** неочевидное решение — с инсайтом и честно названным компромиссом.

## Поддержать проект

Если скиллы экономят тебе время — поставь ⭐ и подумай о поддержке:

- ❤️ **[GitHub Sponsors](https://github.com/sponsors/BislanB)** — для зарубежной аудитории
- 🚀 **[Boosty](https://boosty.to/neuromisha)** — для поддержки из России (работает с российскими картами)
- 🐻 **НейроМиша** — мой проект про нейросети и автоматизацию: [Instagram @neuromisha](https://instagram.com/neuromisha). Там разборы, гайды и новые инструменты первыми.

Звезда репозитория — бесплатно, а мне помогает понять, что это нужно. Спасибо 🙌

## Контрибьют

Нашёл баг, есть идея паттерна или свой скилл — велкам. Читай [CONTRIBUTING.md](CONTRIBUTING.md).

## Лицензия

[MIT](LICENSE) — бери, используй, переделывай. Указание авторства приветствуется, но не обязательно.

---

<sub>Сделано с заботой о живом языке и нестандартных решениях. Автор: [@BislanB](https://github.com/BislanB) · [@neuromisha](https://instagram.com/neuromisha)</sub>
