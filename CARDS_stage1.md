# CARDS_stage1 — карточки статей, этап 1 пайплайна гильдий
Версия 1 · 2026-12-06 · схема карточки версия 1 (DECISIONS.md, 03.12.2026).
Статус: 10 карточек. Проверено автоматикой (check_card.py, extract_links.py, GitHub API, OpenAlex; RUNTIME.md): цитаты и числа есть в тексте статьи; версия, категория, дата подачи и лицензия совпадают со штампом и шапкой arXiv; авторы сверены с OpenAlex. НЕ проверено: верность русского пересказа утверждений, привязка чисел к строкам таблиц. Блок «Применимость к MAIA» пуст, внутренний, не публикуется, заполняет КОНЦЕПТ. Адреса ссылок хранятся автоматикой в ~/card_check/links_{id}.json и в файл не вносятся. Организации взяты из шапки статьи; расхождения с OpenAlex записаны в каждой карточке.

## 2611.31271
- Паспорт: Chain-of-Thought Is Not Explainability. v1, cs.LG, подана 8 Nov 2026, CC BY 4.0 (шапка). Площадка: не указана; авторы называют работу position paper.
- Люди: 16 авторов: Fazl Barez, Tung-Yu Wu, Iván Arcuschin, Michael Lan, Vincent Wang, Noah Siegel, Nicolas Collignon, Clement Neo, Isabelle Lee, Alasdair Paren, John Yan, Adel Bibi, Damiano Fornasiere, Robert Trager, Yanai Elazar, Yoshua Bengio. Пометка в шапке: «Authors in the first and last rows are core contributors.» Организации в шапке: UW; Mila, Université de Montréal; TSG Lab, University of Oxford; Martian; Independent; University of Oxford; Google DeepMind; UCL; NTU; USC; LawZero. Привязка авторов к организациям в шапке неоднозначна (общие строки), индивидуальную не назначаем. OpenAlex: найдена по DOI, 16 авторов, имена и порядок совпали; организации даны по одной на автора и не содержат UW, Mila, TSG Lab, Martian, Independent, Google DeepMind; у Fornasiere и Bengio только строка LawZero.
- Артефакты: страницы проекта, репозитория и датасета с адресом нет. Упомянуты (без адреса): датасет из 1 000 статей arXiv (раздел 4.1) и модель GPT-4o (раздел 4.1.1): УПОМЯНУТО.
- Утверждения:
  1. В 21.7% из 1 000 статей о CoT он использован как существенная часть аргументации об интерпретируемости или безопасности (L3 18.6%, L4 3.1%, всего 217). Разделы 1, 4.1.2: "21.7% of papers (18.6% L3 and 3.1% L4 papers)".
  2. В областях с высокими ставками доля выше: Medical AI 14/35 (40%), автономные роботы 14/37 (38%), право и финансы 3/13 (23%). Раздел 4.1.2: "14 of 35 (40%) medical AI papers".
  3. Ручная проверка классификатора на 100 статьях: согласие с GPT-4o в пределах одного уровня 80.0%, доля ложноположительных 14.3%. Appendix B.1: "The resulting agreement rate within one level is 80.0%".
  4. Среди 276 статей об интерпретируемости CoT как сам механизм интерпретации в 20 (7.2%), как компонент метода в 81 (29.3%). Appendix B.2, Table 2: "20 (7.2%) adopt CoT as the interpretability mechanism itself".
- Ограничения: раздела Limitations нет. Авторы называют: затратность и плохую масштабируемость инструментов интерпретации (раздел 7: "they often require extensive compute and do not scale to frontier models"); стоимость оценки task-faithfulness (6.2); ограничения причинных проверок через изменение CoT (6.1); юридическая ответственность вне рамок (Appendix D: "falls outside the scope of this work").
- Источник текста: HTML arxiv.org/html/2611.31271, v1; заполнено внешним чатом 01.12.2026, цитаты проверены АДМ 03.12.2026 (10 из 10).
- Не проверено: пересказ утверждений; привязка авторов к организациям; публикация в журнале или сборнике.
- Применимость к MAIA: (пусто)

## 2611.33160
- Паспорт: Context Scaling: A New Frontier of AI Scaling. v1, cs.AI, штамп 30 Aug 2026, CC BY 4.0 (шапка arXiv). Площадка: журнал AI Plus, том 1 (2026), 100010, DOI 10.59717/ipj.aiplus.2026.100010; в шапке автор называет текст исправленной препринт-версией (Version of Record вышла в AI Plus, версия содержит обновления до 30 August 2026). Лицензия на странице журнала CC BY (по данным внешнего чата, АДМ не проверял). Дата подачи по штампу 30 Aug 2026 при номере 2611: причина не установлена.
- Люди: Xipeng Qiu, Shanghai Innovation Institute & Fudan University (автор один, привязка однозначна). OpenAlex: по arXiv DOI не найдена (журнальный DOI), найдена по адресу страницы arXiv; автор и обе организации совпали (Fudan University, Shanghai Innovation Institute); заголовок отличается регистром.
- Артефакты: собственной страницы и репозитория автора нет. Ссылки из списка литературы: Chroma Context-1, DeepSeek-V4-Pro, OpenClaw (Session management: compaction), GAIA, BrowseComp, репозиторий GLM-4.5: УПОМЯНУТО (чужие). Страницы, на которые ведут эти ссылки, в карточку не вносятся.
- Утверждения (position paper: концептуальная рамка, не эксперименты):
  1. Context scaling как отдельное направление инвестиций с тремя бюджетами (обучение модели, вычисления при решении, инфраструктура контекста). Раздел 1: "We augment the $P_{\theta}(d\mid c)$ lens with explicit budgets $(B_{\theta},B_{d},B_{c})" (формула, пересказ).
  2. Четыре вида отказа между состоянием среды и пользой для задачи. Раздел 2.1: "Four failures can intervene between deployment state and task utility."
  3. Effective-context value как причинная оценка относительно базового контекста. Раздел 2.1: "It is therefore a task-conditional causal estimand defined over interventions on the model-visible input."
  4. Жизненный цикл контекста: пять операций (Acquire, Represent, Deliver, Evaluate, Persist). Раздел 4.1: "We group such operations under five lifecycle labels with distinct roles."
  5. Область применимости ограничена. Раздел 5.4: "This framework is an accounting and experimental program, not a claim that context admits a universal scalar law."
- Ограничения (5.4 Scope and Limitations): нет универсального скалярного закона; неоднородность компонентов контекстного бюджета ("The components of $B_{c}$ are heterogeneous and domain-dependent"); свидетельства неравномерны ("digital domains with replayable state and inexpensive verifiers are overrepresented"); пять операций это аналитические роли, не независимые модули; для причинной отдачи нужны контролируемые вмешательства и базовые уровни.
- Источник текста: HTML arxiv.org/html/2611.33160, v1; заполнено внешним чатом 01.12.2026, цитаты проверены АДМ 03.12.2026 (7 из 7; номера источников [13] DeepSeek-V4 и [79] BrowseComp подтверждены).
- Не проверено: пересказ утверждений; данные страницы журнала; часть ссылок списка литературы.
- Применимость к MAIA: (пусто)

## 2611.31511
- Паспорт: Near-Zero Forgetting Is Not Enough: Out-of-Distribution Robustness in Continual Learning of Pretrained VLAs. v1, cs.LG, подана 23 Nov 2026, лицензия в шапке arXiv: arXiv.org perpetual non-exclusive license. Площадка по странице проекта: CoRL 2026 Learn@Deploy workshop (в тексте статьи не проверено).
- Люди (шапка): Adrià Ruiz (KU Leuven; Computer Vision Center; Universitat Autònoma de Barcelona), Bartłomiej Twardowski (Computer Vision Center; Universitat Autònoma de Barcelona; IDEAS Research Institute), Tinne Tuytelaars (KU Leuven), Sergi Masip (KU Leuven). OpenAlex: найдена по DOI, 4 автора, имена и порядок совпали; у Twardowski нет IDEAS Research Institute.
- Артефакты: страница проекта (adrrp.github.io/vla-ood-robustness), в статье Appendix B "Project page:": СТРАНИЦА АВТОРОВ. Репозиторий авторов (github.com/adrrp/vla-ood-robustness), найден на странице проекта: РЕПОЗИТОРИЙ БЕЗ КОДА (README: «Full codebase will be uploaded soon», в корне только docs/ и README.md). Модель Pi0, наборы LIBERO и LIBERO-Plus: УПОМЯНУТО.
- Утверждения:
  1. Забывание внутри распределения почти нулевое: NBT Spatial +0.026, Object −0.005, Goal −0.017, LIBERO-10 −0.036. Раздел 4: "The NBT for the suites is slightly negative".
  2. Устойчивость внутри распределения не защищает от забывания вне его: средний OOD NBT 0.40, 0.48, 0.42, 0.16 по наборам. Раздел 4: "with the performance often collapsing to $\approx 0$ after just one or two additional tasks."
  3. Общая структура ошибок для разных возмущений. Раздел 5.2, Table 1: "the pattern of cells showing larger representational gaps is shared across perturbation categories".
  4. Наибольший сдвиг представлений в action expert. Раздел 5.3: "the action expert shows the largest gap between domains".
  5. Информация в OOD-признаках сохраняется, но зонд, обученный на ID, к ней не подходит: у положения end-effector 96.6% ячеек, у положения объекта 92.9%. Раздел 6: "the transferred probe is the worst of the three in 96.6% of the cells for this target".
- Ограничения (раздел 7 Limitations): одна модель, один режим, одна стратегия replay, один seed ("we only evaluated one model, Pi0, in a single regime with a fixed replay strategy, and results come from a single seed."); анализ представлений корреляционный ("the representational analysis is correlational"); неравномерное число тестовых сцен в LIBERO-Plus.
- Источник текста: HTML arxiv.org/html/2611.31511, v1; заполнено внешним чатом 01.12.2026, цитаты проверены АДМ 03.12.2026 (12 из 12; одна найдена без учёта пробелов).
- Не проверено: пересказ утверждений; прямые ссылки на Pi0, LIBERO, LIBERO-Plus (в тексте нет); площадка по тексту статьи.
- Применимость к MAIA: (пусто)

## 2611.31954
- Паспорт: Perception Is Enough, at the Right Scale: Scale-Adaptive Token Pruning for Vision-Language-Action Models. v1, cs.AI, подана 24 Nov 2026, CC BY 4.0. Площадка не указана.
- Люди: Yifeng Lin, Liuxiang Qiu, Yunfeng Chen, Tiesong Zhao (автор для переписки). В шапке статьи организации общим блоком без привязки: Fuzhou University; University of Science and Technology of China. Привязка (Zhao: обе, остальные: Fuzhou University) есть только на странице проекта. OpenAlex: авторы и организации совпали.
- Артефакты: страница проекта (lin0e0.github.io/TauPrune-VLA/), рядом в статье "Project page.": СТРАНИЦА АВТОРОВ. На странице есть слово «Code», но у кнопки нет адреса; кода нет.
- Утверждения:
  1. Метод без дообучения. Abstract: "training-free method that controls the scale of the retained perceptual representation".
  2. Отбор токенов идёт параллельно с работой модели. Abstract: "enabling token selection to run asynchronously with inference".
  3. На LIBERO средняя успешность OpenVLA-OFT 96.85 → 97.10, задержка 122.57 → 65.82 ms, ускорение 1.86×. Числа найдены в тексте, привязка к строкам таблицы 1 не проверена.
  4. Проверка на двух реальных роботах. Раздел 4.3: "30 trials per task on two robotic platforms".
- Ограничения: раздела Limitations нет. Раздел 4.3 отмечает небольшое снижение успешности на одной платформе: "slightly reduces the success rate".
- Источник текста: HTML arxiv.org/html/2611.31954, v1; заполнено внешним чатом 05.12.2026, проверка АДМ 05.12.2026 (5 из 5 цитат, 9 чисел).
- Не проверено: пересказ утверждений.
- Применимость к MAIA: (пусто)

## 2611.33162
- Паспорт: Attributing Agentic Failure in Reasoning Vision-Language Models with Interactive 2D Environments. v2, cs.LG, подана 28 Nov 2026, CC BY 4.0. Площадка: в статье только "VLM4RWD" (workshop title). «NeurIPS 2026 September 2026 VLM4RWD workshop» значится на странице проекта, в тексте статьи "NeurIPS 2026" не найдено.
- Люди (шапка, привязка явная): Pranav Guruprasad (Fig; Manifold Research Group), Sean Rivera (Manifold Research Group), Helen Lu (Manifold Research Group; Tufts University), Arushi Jain (Manifold Research Group), Hangliang Ren (Manifold Research Group), Harshvardhan Sikka (Fig; Manifold Research Group; Georgia Institute of Technology). OpenAlex: найдена по DOI, 6 авторов; пятый автор записан как Hongda Ren (в шапке Hangliang Ren, верное имя неизвестно, в карточке имя из шапки); у части авторов нет Fig или Manifold Research Group (у Guruprasad, Rivera, Jain, Ren Manifold только в строках аффилиации).
- Артефакты: github.com/ManifoldRG/MultiNet-v2.0, рядом "Code:": КОД РАБОТЫ (GitHub API: лицензия MIT, в корне evaluation_harness.py, run_eval.py, play_task.py, каталоги gridworld, interface, scorer, mazes). multinet.ai, рядом "Project page:": СТРАНИЦА АВТОРОВ (GET 200). Две ссылки на neurips.cc (правила кода, этики) и paperswithcode.com/datasets: НЕ ССЫЛКА НА РАБОТУ (чек-лист конференции).
- Утверждения:
  1. Среда для выяснения причин ошибок, а не для рейтинга. Abstract: "an interactive maze environment built for attribution rather than ranking".
  2. Ни один эпизод с механизмом switch-gate не решён. Раздел 5: "no episode containing a switch-gate mechanism was solved". В основной оценке 6 решений из 150 эпизодов.
  3. Модели часто пробуют действия без эффекта. Раздел 5.4: "roughly seven of every eight interaction attempts had no effect".
  4. Причина ошибок в выяснении назначения незнакомого механизма, а не в восприятии или навигации. Раздел 5.4: "rather than to perception, navigation, or action execution".
- Ограничения (раздел 8 Limitations): "this version of the benchmark does not separate the capabilities of frontier models.", "We did not run a human baseline", "Models are not informed how many steps remain."; также зависимость от протокола наблюдения и история кадров до трёх.
- Источник текста: HTML arxiv.org/html/2611.33162, v2; заполнено внешним чатом 05.12.2026, проверка АДМ 05.12.2026 (10 цитат: 8 найдены; №5 найдена после учёта регистра: в тексте "this" со строчной; №10 в статье стоит текст ссылки "paperswithcode.com/datasets", не "Papers with Code").
- Не проверено: пересказ утверждений; цифры таблиц (сами числа в тексте найдены).
- Применимость к MAIA: (пусто)

## 2611.31442
- Паспорт: Small Learned Projections for Semantic-Reversal-Aware Retrieval with Spectral Acceleration: A Four-Domain Empirical Study. v1, cs.LG, подана 23 Nov 2026, CC BY 4.0. Площадка не указана. Строка "v0.16 preprint · 2026-11-13" в шапке не дата подачи.
- Люди: Sayed Amir Karim, Pelloran Research (привязка явная). OpenAlex: автор совпал, организации в записи нет; в заголовке OpenAlex есть двоеточие перед "A Four-Domain Empirical Study".
- Артефакты: github.com/pelloran-inc/pelloran-safety-lens, рядом "Contains the full 6-step recipe implementation": КОД РАБОТЫ (GitHub API: лицензия AGPL-3.0, в корне scripts, tests, data, lenses, results, README.md, REPRODUCE.md, pyproject.toml; первая строка README: "# pelloran-safety-lens").
- Утверждения:
  1. Для заявленных случаев в четырёх доменах в первой десятке выдачи нет «ловушек»: "no trap in the top-10".
  2. Открытый код воспроизводит результаты при точном поиске; ускоритель коммерческий: "the accelerator's implementation is reserved for commercial use".
  3. Результат не переносится на формулировки запроса, не заявленные заранее: "does not improve for undeclared phrasings".
- Ограничения (разделы 7.2, 7.3): тесты искусственные ("not sampled from a natural distribution of retrieval failures"); перенос между доменами проверен на 12 парах и не доказан.
- Источник текста: HTML arxiv.org/html/2611.31442, v1; заполнено внешним чатом 05.12.2026, проверка АДМ 05.12.2026 (5 из 5 цитат, 12 чисел).
- Не проверено: пересказ утверждений; независимое воспроизведение.
- Применимость к MAIA: (пусто)

## 2611.31794
- Паспорт: AGL-SKILL: Coding Harnesses as Agentic Optimizers. v1, cs.AI, подана 24 Nov 2026, arXiv.org perpetual non-exclusive license. Площадка не указана.
- Люди: Ryan Tsui, Yuge Zhang, Yuqing Yang; Microsoft Research Asia (общим блоком без индексов). Примечание: "Work done during an internship at Microsoft Research Asia, Shanghai." OpenAlex: совпало (организация записана как "Microsoft Research Asia (China)").
- Артефакты: github.com/microsoft/agent-lightning: УПОМЯНУТО (статья называет его местом публикации готового навыка: "The Agent Lightning skill is published in the Agent Lightning repository"; GitHub API: лицензия MIT, в корне каталог skills; принадлежность авторам статьи не утверждаем). Собственного репозитория работы в списке нет. Прочие ссылки из списка литературы: УПОМЯНУТО.
- Утверждения:
  1. Кодовые агенты используются как оптимизаторы других агентов: "the agents themselves as optimizers".
  2. Усложнения не дают устойчивого выигрыша: "none consistently beats the unguided optimizer by a notable margin".
  3. Оценки без доработки на пяти тестах (0.694, 0.539, 0.998, 0.824, 0.649) найдены в тексте, привязка к тестам не проверена.
- Ограничения (раздел 5): "not representative of many real-world scenarios"; "the published results we compare against are taken as reported rather than reproduced".
- Источник текста: HTML arxiv.org/html/2611.31794, v1; заполнено внешним чатом 05.12.2026, проверка АДМ 05.12.2026 (7 из 7 цитат, 10 чисел, 6 названий из списка литературы).
- Не проверено: пересказ утверждений.
- Применимость к MAIA: (пусто)

## 2611.31873
- Паспорт: RepoEviAgent: Scalable Synthesis of Evidence-Grounded Repository-Level Question Answering Tasks. v1, cs.AI, подана 24 Nov 2026, arXiv.org perpetual non-exclusive license. Площадка не указана.
- Люди: Aoqi Hu (National University of Singapore), Yueao Xing (Beijing University of Posts and Telecommunications), привязка явная. OpenAlex: совпало полностью.
- Артефакты: кода и страницы авторов в списке нет. Две строки шапки (почтовые домены): НЕЯСНО, не артефакты. Остальные 24 строки: УПОМЯНУТО, список литературы.
- Утверждения:
  1. Исходные данные. Abstract: "Starting from 8,477 open-source repositories and approximately 2.48 million pull request records".
  2. Бенчмарк. Раздел 4.2: "RepoEviQA comprises 334 high-quality Q&A tasks from 168 real-world open-source repositories, spanning five programming languages: Python, TypeScript, Go, C++, and C."
  3. Лучший результат. Раздел 5.2: "GLM-5.3 achieves the highest overall pass rate of 76.35%, successfully completing 255 out of 334 evaluation instances".
  4. Дообучение. Раздел 5.2: "Qwen3.5-27B achieves a resolved rate of 53.3%, improving by 35.0 percentage points over its base model".
- Ограничения: не указано. Из заключительных разделов есть только 7 Conclusion.
- Источник текста: HTML arxiv.org/html/2611.31873, v1; заполнено двумя внешними чатами 06.12.2026, проверка АДМ 06.12.2026 (11 из 11 цитат, числа найдены). Раздел с источником данных называется "3.2. Repository Sourcing and Quality-Aware Candidate Mining".
- Не проверено: пересказ утверждений.
- Применимость к MAIA: (пусто)

## 2611.31938
- Паспорт: CAPE: Coordinating Calibration and Search for Tool-Use Policies. v1, cs.AI, подана 24 Nov 2026, CC BY 4.0. Площадка не указана.
- Люди: Jiahao Wang, Xiaoxuan Chen, Aijun Yang, Xiaohua Wang; State Key Laboratory of Electrical Insulation and Power Equipment, Xi'an Jiaotong University (в шапке одна общая строка без индексов). OpenAlex: совпало полностью.
- Артефакты: кода авторов в списке нет. Документация pandas (pandas.read_json) и репозиторий vega-datasets: УПОМЯНУТО (чужие инструмент и датасет).
- Утверждения:
  1. Метод без обучения. Abstract: "We present CAPE, a training-free compiler built on this observation."
  2. Результат. Abstract: "CAPE reaches the independently computed optimum in 502 of 504 compilations while taking 22.0% less compilation time than eager exact search."
  3. Сравнение с повтором через LLM. Раздел 5.5: "CAPE completes 15.38 to 34.66 percentage points more configurations than LLM retry".
  4. Опора эксперимента. Раздел 5.1: "Eight Vega source files [19] provide 64 requests".
- Ограничения: не указано (разделов Limitations, Future work, Discussion нет; есть 6 Conclusion).
- Источник текста: HTML arxiv.org/html/2611.31938, v1; заполнено двумя внешними чатами 06.12.2026, проверка АДМ 06.12.2026 (9 из 9 цитат, числа найдены).
- Не проверено: пересказ утверждений.
- Применимость к MAIA: (пусто)

## 2611.28483
- Паспорт: Don't Train It, Write It: An AI Agent Writes New Capabilities into Language Model Weights. v1, cs.LG, подана 21 Nov 2026, arXiv.org perpetual non-exclusive license. Площадка не указана.
- Люди: Santiago Rivadeneira Quintero, EPFL (автор один). OpenAlex: автор совпал, организации в записи нет.
- Артефакты: кода работы нет. Раздел Availability: "Code, the sealed test sets and the surgeons' session transcripts will be released upon publication in a peer-reviewed venue". Все 18 ссылок из списка литературы: УПОМЯНУТО (чужие репозитории и работы).
- Утверждения:
  1. Abstract: "by adding gated attention heads and MLP neurons inside its existing layers, without backpropagation".
  2. Результат на BBH. Abstract: "raise the normalized BBH score of Qwen2.5-1.5B-Instruct from 19.95 to 41.05". Gemma-3-1B-it: 10.25 → 32.86 (числа найдены).
  3. Побочных эффектов на WikiText нет. Abstract: "leave the next-token distribution on 1,023,000 WikiText tokens unchanged (KL exactly 0)".
  4. Точное умножение. Abstract: "The agent also writes exact multiplication up to 20 digits, running the model only up to 6".
  5. Бюджет агента. Abstract: "It has a budget of 50 model passes and sees no validation or test instance".
- Ограничения (раздел 7 Limitations; есть также 8 Future work): Templates (включая "We do not claim generalization to free natural language."), Exactness, Scope, Side effects and failed sessions, The rule and its audit, Validation is not test, Rounds, Hardware, Cost.
- Источник текста: HTML arxiv.org/html/2611.28483, v1; заполнено двумя внешними чатами 06.12.2026, проверка АДМ 06.12.2026 (9 из 9 цитат, числа найдены; все подпункты Limitations найдены).
- Не проверено: пересказ утверждений.
- Применимость к MAIA: (пусто)
