# FATHER AI AGENT SCHOOL — научная библиотека
     
Дата регистрации: 28.12.2026  
Статус: **REFERENCE_REGISTER / QUALIFICATION_NOT_PERFORMED**  
Назначение: научная основа проектирования, обучения и испытаний интеллектуальных агентов FATHER и ALINA.

## 1. Реестр книг

| ID | Источник | Издание и официальный доступ | GitHub / практические материалы | Назначение |
|---|---|---|---|---|
| FTR-SCI-RL-002 | Richard S. Sutton, Andrew G. Barto. Reinforcement Learning: An Introduction | MIT Press, 2nd ed., 2018. [Издатель](https://mitpress.mit.edu/9780262039246/reinforcement-learning/); [страница книги на сайте автора](http://incompleteideas.net/book/the-book-2nd.html) | [ShangtongZhang/reinforcement-learning-an-introduction](https://github.com/ShangtongZhang/reinforcement-learning-an-introduction) — стороннее воспроизведение примеров Python, не текст книги | Бандиты, MDP, DP, MC, TD, SARSA, Q-learning, Dyna, policy gradients |
| FTR-SCI-RL-003 | Tor Lattimore, Csaba Szepesvári. Bandit Algorithms | Cambridge University Press, 2020. [DOI](https://doi.org/10.1017/9781108571401); [авторский сайт с доступом к книге](https://banditalgs.com/about/) | Официальный GitHub книги не подтверждён | Regret, UCB, Thompson Sampling, контекстные бандиты |
| FTR-SCI-RL-004 | Martin L. Puterman. Markov Decision Processes: Discrete Stochastic Dynamic Programming | Wiley, 1994. [DOI](https://doi.org/10.1002/9780470316887) | Официальный GitHub книги не подтверждён | Марковские модели, динамическое программирование, оптимальные политики |
| FTR-SCI-AI-001 | Stuart Russell, Peter Norvig. Artificial Intelligence: A Modern Approach | 4th US ed. [Сайт книги](https://aima.cs.berkeley.edu/) | [Официальный Python-код](https://github.com/aimacode/aima-python); [упражнения](https://github.com/aimacode/aima-exercises); [страница кода авторов](https://aima.cs.berkeley.edu/algorithms.html) | Рациональные агенты, поиск, логика, планирование, MDP, RL |
| FTR-SCI-DL-001 | Ian Goodfellow, Yoshua Bengio, Aaron Courville. Deep Learning | MIT Press, 2016. [Бесплатная онлайн-версия авторов](https://www.deeplearningbook.org/) | Официальный GitHub полного текста не подтверждён; неофициальные PDF-зеркала не включаем | Математика, оптимизация и нейронные сети |
| FTR-SCI-MAS-001 | Yoav Shoham, Kevin Leyton-Brown. Multiagent Systems: Algorithmic, Game-Theoretic, and Logical Foundations | Cambridge University Press, 2009. [Сайт книги](https://www.masfoundations.org/); [страница получения электронной версии](https://www.masfoundations.org/downloading.html) | Официальный GitHub книги не подтверждён | Теория игр, взаимодействие агентов, коллективные решения |

## 2. Практические репозитории и первоисточники

- FTR-SCI-RL-001: [junhyukoh/deep-reinforcement-learning-papers](https://github.com/junhyukoh/deep-reinforcement-learning-papers) — исходный библиографический каталог; локальный форк VictorKVS; последнее изменение исходного содержимого в 2016 году. Лицензия явно не указана.
- FTR-SCI-RL-005: [OpenAI Spinning Up](https://github.com/openai/spinningup) — учебные реализации Deep RL; [описание семейств алгоритмов](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html). Не считать готовой промышленной библиотекой.
- FTR-SCI-RL-006: Watkins, Dayan (1992), [Q-Learning](https://www.gatsby.ucl.ac.uk/~dayan/papers/wd92.html).
- FTR-SCI-RL-007: Auer, Cesa-Bianchi, Fischer (2002), [Finite-time Analysis of the Multiarmed Bandit Problem](https://doi.org/10.1023/A:1013689704352).
- FTR-SCI-RL-008: Li et al. (2010), [A Contextual-Bandit Approach to Personalized News Article Recommendation](https://arxiv.org/abs/1003.0146).
- FTR-SCI-RL-009: Mnih et al. (2015), [Human-level control through deep reinforcement learning](https://doi.org/10.1038/nature14236).
- FTR-SCI-RL-010: Schulman et al. (2017), [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347).
- FTR-SCI-RL-011: Haarnoja et al. (2018), [Soft Actor-Critic](https://proceedings.mlr.press/v80/haarnoja18b.html).

## 3. Правила инженерного использования
     
1. Первичный источник имеет приоритет над сторонней реализацией.
2. Перед использованием кода фиксировать upstream, версию/commit SHA, лицензию, зависимости и результаты испытаний.
3. Не копировать и не распространять книги без подтверждённых прав; бесплатный доступ к чтению не равен разрешению на переиздание. Для Multiagent Systems авторы просят ссылаться на страницу получения, а не распространять электронную копию.
4. Экономный режим: ссылки вместо дублирования больших материалов; сначала табличные алгоритмы на CPU, затем нейросетевые методы по результатам измерений.
5. Рабочая последовательность: книга/статья → требования и математическая модель → реализация → независимый контроль измерений → FATHER POLYGON → evidence → ADR/RTM при применимости.
6. Регистрация источника не является квалификацией кода или доказательством применимости к конкретной системе.

## 4. Следующий эксперимент

EXP-RL-001: сравнение Random, Greedy, epsilon-Greedy, UCB, Thompson Sampling на синтетическом многоруком бандите. Метрики: суммарная награда, regret, доля оптимальных выборов, воспроизводимость, время и память. Статус: PLANNED.

## 5. Ограничения

Реестр создан отдельно от оригинального README форка. Полные тексты, исходный код сторонних репозиториев и PDF не импортированы. Проверено наличие ссылок и указанных репозиториев, но полный научный обзор, анализ лицензий всех зависимостей и испытания не проведены. Дополнительные закупки: 0 ₽.

## 6. Реестр подтверждённых форков VictorKVS (28.12.2026)

Все четыре форка созданы владельцем через GitHub CLI. Проверка GitHub API: 4/4 PASS; каждый является публичным форком указанного upstream; ветка master. Ниже зафиксированы SHA на момент регистрации.

| Форк | Upstream | SHA | Лицензия по метаданным GitHub |
|---|---|---|---|
| [reinforcement-learning-an-introduction](https://github.com/VictorKVS/reinforcement-learning-an-introduction) | [ShangtongZhang/reinforcement-learning-an-introduction](https://github.com/ShangtongZhang/reinforcement-learning-an-introduction) | `96bc203617a70eba6b7784a8f876aaf218b2c914` | MIT |
| [aima-python](https://github.com/VictorKVS/aima-python) | [aimacode/aima-python](https://github.com/aimacode/aima-python) | `98a0908fc574e3ecdc8760fedbc1807135976ad8` | MIT |
| [aima-exercises](https://github.com/VictorKVS/aima-exercises) | [aimacode/aima-exercises](https://github.com/aimacode/aima-exercises) | `cbe11b207ca58125468aa6f9f487619ca5ca5e97` | NOASSERTION — требуется отдельная проверка условий |
| [spinningup](https://github.com/VictorKVS/spinningup) | [openai/spinningup](https://github.com/openai/spinningup) | `038665d62d569055401d91856abb287263096178` | MIT |

Состояние: доступны для учебного изучения. Не проверены запуск, зависимости, тесты, безопасность и пригодность к промышленному применению. SPDX-метаданные не заменяют анализ текста лицензий. Исходные репозитории и оригинальный README не изменялись. Полные тексты книг не перенесены.
