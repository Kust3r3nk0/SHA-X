# SHA-X

**Experimental Cryptographic Hash Function — 1024-bit Digest**  
**Beyond Traditional Hashing. Toward a New Cryptographic Architecture.**

[Русская версия](#русская-версия) · [English version](#english-version)

> **Project status:** Research / Experimental  
> **Target digest size:** 1024 bits (128 bytes)  
> **Machine word size:** 64 bits  
> **Input block size:** 1024 bits (128 bytes)  
> **Proposed internal state:** 2048 bits  
> **Repository:** https://github.com/Kust3r3nk0/SHA-X

SHA-X is an experimental research project focused on designing an independent cryptographic hash function with a 1024-bit output. The project aims to define a complete, reproducible construction and evaluate it through implementation testing and independent cryptanalysis.

The project name remains **SHA-X**. “1024-bit” describes the target digest length, not a separate algorithm name. The proposed internal architecture is still under design; no security guarantees are claimed.

## Repositories

- **Main project and specification:** https://github.com/Kust3r3nk0/SHA-X
- **Cryptographic core implementation:** https://github.com/Kust3r3nk0/SHA-X-Core

The main repository owns the project concept and normative algorithm specification. SHA-X-Core owns the implementation, tests, test vectors, research experiments and benchmarks.

---

# Русская версия

## 1. О проекте

**SHA-X** — экспериментальный проект по разработке самостоятельной криптографической хеш-функции с целевой длиной итогового хеш-значения **1024 бита (128 байт)**.

Название проекта остаётся SHA-X. Обозначение «1024-битная» относится к размеру выходного хеша, а не является новым названием алгоритма.

Задача проекта — разработать собственную математическую конструкцию, а не просто увеличить выход существующего SHA-алгоритма. Для этого предстоит определить внутреннее состояние, преобразования, раунды, обработку сообщений, кодирование и требования к безопасности.

## 2. Исходные параметры

| Параметр | Значение | Статус |
|---|---:|---|
| Название проекта | SHA-X | Зафиксировано |
| Целевая длина хеша | **1024 бита** | Зафиксировано |
| Размер машинного слова | 64 бита | Зафиксировано |
| Размер входного блока | 1024 бита | Зафиксировано |
| Слов во входном блоке | 16 | Следует из размера слова и блока |
| Размер внутреннего состояния | 2048 бит | Предлагается |
| Слов во внутреннем состоянии | 32 | Предлагается |
| Конструкция | Sponge-подобная | Исследовательский кандидат |
| Число раундов и формула перестановки | Не определены | Требуют проектирования |

## 3. Не путать три размера

- **1024-bit digest** — размер итогового результата.
- **1024-bit input block** — количество входных данных, обрабатываемых за один шаг поглощения.
- **2048-bit state** — предполагаемый размер внутреннего состояния.

Размер блока 1024 бита и 64-битные слова уже используются в SHA-512. Поэтому эти параметры сами по себе не являются новизной SHA-X. Самостоятельность проекта должна определяться полной конструкцией и свойствами её внутреннего преобразования.

## 4. Предлагаемая архитектура

В качестве исследовательского кандидата рассматривается состояние шириной 2048 бит, состоящее из 32 слов по 64 бита. Оно делится на две части:

| Часть | Размер | Назначение |
|---|---:|---|
| Rate | 1024 бита | Поглощение входных блоков и получение результата |
| Capacity | 1024 бита | Внутренняя область состояния |

Целевая длина дайджеста — 1024 бита. Такой профиль совместим с исследованием Sponge-подобного режима, но сам по себе не доказывает безопасность.

## 5. Криптографические цели

SHA-X должна пройти исследование на предмет:

1. стойкости к поиску прообраза;
2. стойкости ко второму прообразу;
3. стойкости к коллизиям;
4. качества диффузии и лавинного эффекта;
5. устойчивости к дифференциальному, линейному и алгебраическому анализу;
6. отсутствия известных структурных слабостей;
7. корректности и воспроизводимости независимых реализаций.

Длина результата 1024 бита сама по себе не доказывает криптографическую стойкость. В идеализированной модели случайного 1024-битного хеша классический поиск коллизии имеет порядок \(2^{512}\), но фактическая стойкость зависит от конструкции и может быть значительно ниже.

## 6. Возможное применение

После завершения спецификации и независимой оценки SHA-X может исследоваться как компонент:

- идентификаторов транзакций и блоков;
- деревьев Меркла;
- проверки целостности данных;
- распределённых реестров;
- экспериментальных криптовалютных протоколов.

Хеш-функция не заменяет цифровые подписи, консенсус, сетевую защиту или экономическую модель. Эти компоненты должны проектироваться и анализироваться отдельно.

## 7. Этапы разработки

- [x] Сохранить название проекта SHA-X.
- [x] Зафиксировать целевой 1024-битный дайджест.
- [x] Зафиксировать 64-битное машинное слово.
- [x] Зафиксировать входной блок 1024 бита.
- [ ] Утвердить внутреннее состояние и режим конструкции.
- [ ] Определить формат сообщения, padding и domain separation.
- [ ] Спроектировать перестановку и раундовые функции.
- [ ] Обосновать число раундов и константы.
- [ ] Завершить нормативную математическую спецификацию.
- [ ] Создать эталонную реализацию и тестовые векторы.
- [ ] Провести независимый криптоанализ и аудит.
- [ ] Исследовать интеграцию в распределённый реестр.

## 8. Документация

- [Предварительная математическая спецификация SHA-X](docs/SHA-X-SPECIFICATION.md)

## 9. Принципы проекта

- математическая определённость вместо неподтверждённых обещаний;
- воспроизводимые реализации и тестовые векторы;
- открытая фиксация ограничений и отрицательных результатов;
- независимый криптоанализ;
- безопасность важнее скорости и маркетинга.

---

# English version

## 1. About

**SHA-X** is an experimental research project focused on designing an independent cryptographic hash function with a target digest length of **1024 bits (128 bytes)**.

The project name remains SHA-X. “1024-bit” describes the target output size; it is not a separate algorithm name.

The goal is to develop a distinct mathematical construction rather than merely increasing the output size of an existing SHA algorithm. This requires defining the internal state, transformations, rounds, message processing, encoding and security requirements.

## 2. Initial parameters

| Parameter | Value | Status |
|---|---:|---|
| Project name | SHA-X | Confirmed |
| Target digest size | **1024 bits** | Confirmed |
| Machine word size | 64 bits | Confirmed |
| Input block size | 1024 bits | Confirmed |
| Words per input block | 16 | Derived from word and block sizes |
| Internal state width | 2048 bits | Proposed |
| Words in internal state | 32 | Proposed |
| Construction | Sponge-like | Research candidate |
| Round count and permutation | Undefined | Require design |

## 3. Three distinct dimensions

- **1024-bit digest** — the size of the final output.
- **1024-bit input block** — the amount of input processed during one absorption step.
- **2048-bit state** — the proposed width of the internal state.

The combination of 64-bit words and 1024-bit input blocks is already used by SHA-512. These parameters alone are therefore not novel. SHA-X must be distinguished by its complete construction and the properties of its internal transformation.

## 4. Proposed architecture

A 2048-bit internal state, composed of 32 64-bit words, is considered as a research candidate. It is divided into two portions:

| Portion | Size | Purpose |
|---|---:|---|
| Rate | 1024 bits | Input absorption and output extraction |
| Capacity | 1024 bits | Internal state portion |

The target digest is 1024 bits. This profile supports investigation of a sponge-like mode, but does not by itself establish security.

## 5. Cryptographic objectives

SHA-X must be investigated for:

1. preimage resistance;
2. second-preimage resistance;
3. collision resistance;
4. diffusion quality and avalanche behavior;
5. resistance to differential, linear and algebraic analysis;
6. absence of known structural weaknesses;
7. correctness and reproducibility of independent implementations.

A 1024-bit output does not by itself establish cryptographic security. In an idealized model of a random 1024-bit hash, classical generic collision search requires on the order of \(2^{512}\) work, but actual security depends on the construction and may be substantially lower.

## 6. Potential applications

After completion of the specification and independent evaluation, SHA-X may be investigated as a component for:

- transaction and block identifiers;
- Merkle trees;
- data-integrity verification;
- distributed ledgers;
- experimental cryptocurrency protocols.

A hash function does not replace digital signatures, consensus, network security or an economic model. Those components require separate design and analysis.

## 7. Development roadmap

- [x] Keep the project name SHA-X.
- [x] Fix the target 1024-bit digest.
- [x] Fix the 64-bit machine word.
- [x] Fix the 1024-bit input block.
- [ ] Approve the internal state and construction mode.
- [ ] Define message encoding, padding and domain separation.
- [ ] Design the permutation and round functions.
- [ ] Justify the round count and constants.
- [ ] Complete the normative mathematical specification.
- [ ] Create a reference implementation and test vectors.
- [ ] Conduct independent cryptanalysis and audit.
- [ ] Investigate distributed-ledger integration.

## 8. Documentation

- [Preliminary SHA-X mathematical specification](docs/SHA-X-SPECIFICATION.md)

## 9. Project principles

- mathematical precision instead of unsupported claims;
- reproducible implementations and test vectors;
- transparent documentation of limitations and negative results;
- independent cryptanalysis;
- security before speed or marketing.

---

## Disclaimer

SHA-X is an experimental research project. It is not currently presented as a standardized, audited or production-ready cryptographic algorithm. No security guarantees are made.

## License

No license has been selected yet. Reuse and redistribution permissions remain to be determined by the project author.
