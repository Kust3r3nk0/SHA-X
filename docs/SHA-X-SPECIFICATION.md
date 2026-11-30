# SHA-X — Preliminary Mathematical Specification

**Document ID:** SHA-X-SPEC-001  
**Version:** 0.2-draft  
**Status:** Preliminary architecture proposal — incomplete and not approved as a final cryptographic standard  
**Project name:** SHA-X  
**Core implementation repository:** https://github.com/Kust3r3nk0/SHA-X-Core  
**Target digest:** 1024 bits (128 bytes)  
**Languages:** Russian / English

> **Security notice:** SHA-X is an experimental design. This document does not define a complete hash function because the core permutation is not yet specified. No security guarantees are made. Do not use this design to protect real assets, production systems or critical data.

---

# Русская версия

## 1. Назначение и терминология

Эта спецификация фиксирует текущие решения по SHA-X и определяет предварительную архитектуру для дальнейшего математического проектирования.

Название проекта — **SHA-X**. Целевая длина результата — **1024 бита (128 байт)**. Обозначение «1024-битная» описывает размер дайджеста, а не отдельное имя алгоритма.

Необходимо различать:

- **размер входного блока** — количество бит, обрабатываемых за один шаг;
- **размер внутреннего состояния** — объём данных, преобразуемых ядром алгоритма;
- **размер дайджеста** — длина выдаваемого хеш-значения.

Эти величины могут совпадать, но не обязаны совпадать.

## 2. Статус проектных решений

В документе используются статусы:

- **Зафиксировано** — решение согласовано в проекте.
- **Предлагается** — исследовательский кандидат, требующий дальнейшей проверки.
- **Не определено** — параметр пока не спроектирован.

### 2.1 Зафиксированные параметры

| Параметр | Значение | Статус |
|---|---:|---|
| Название | SHA-X | Зафиксировано |
| Целевая длина дайджеста | 1024 бита | Зафиксировано |
| Размер машинного слова | 64 бита | Зафиксировано |
| Размер входного блока | 1024 бита | Зафиксировано |
| Слов во входном блоке | 16 × 64 бита | Следует из параметров |

### 2.2 Предлагаемый архитектурный профиль

| Параметр | Кандидат | Статус |
|---|---:|---|
| Внутреннее состояние | 2048 бит | Предлагается |
| Слов состояния | 32 × 64 бита | Предлагается |
| Rate | 1024 бита | Предлагается |
| Capacity | 1024 бита | Предлагается |
| Digest | 1024 бита | Зафиксировано |
| Режим | Sponge-подобный | Предлагается |
| Основная перестановка | P_X: 2048 → 2048 бит | Не определена |
| Число раундов | TBD | Не определено |

В предлагаемом профиле:

\[
b = r + c = 2048 = 1024 + 1024.
\]

Размер дайджеста равен rate:

\[
d = r = 1024.
\]

**Важно о новизне:** 64-битные слова и 1024-битные блоки уже используются в SHA-512. Поэтому отличие SHA-X должно заключаться не в этих двух параметрах, а в самостоятельной конструкции и математически исследованном внутреннем преобразовании.

## 3. Математические обозначения

Пусть:

- \(w=64\) — размер слова;
- \(b=2048\) — предлагаемый размер состояния;
- \(r=1024\) — предлагаемый размер rate;
- \(c=1024\) — предлагаемая capacity;
- \(d=1024\) — целевая длина дайджеста;
- \(M\) — входное сообщение;
- \(A\) — внутреннее состояние;
- \(P_X\) — перестановка, которую предстоит спроектировать.

Все слова трактуются как беззнаковые 64-битные значения.

### 3.1 Арифметика слов

Для \(x,y \in \{0,1\}^{64}\) определяются:

- XOR: \(x \oplus y\);
- AND: \(x \land y\);
- NOT: \(\neg x\), ограниченное 64 битами;
- сложение: \(x+y \pmod{2^{64}}\);
- циклический сдвиг вправо: \(\operatorname{ROTR}(x,n)\).

\[
\operatorname{ROTR}(x,n)
=
(x \gg n) \lor (x \ll (64-n)),
\quad 0 \le n < 64.
\]

Операции должны иметь одинаковую семантику во всех реализациях. Переполнение сложения по модулю \(2^{64}\) является намеренным.

### 3.2 Представление состояния

Предлагается состояние:

\[
A=(A_0,A_1,\ldots,A_{31}),
\]

где каждое \(A_i\) — 64-битное слово.

Разделение состояния:

\[
A=A_{rate}\parallel A_{capacity},
\]

где каждая часть имеет 1024 бита.

Порядок слов и порядок байтов должен быть одинаковым во всех реализациях. В данной предварительной спецификации для сериализации предлагается big-endian: старший байт первым.

## 4. Формат сообщения

Для байтового API входом является последовательность байтов \(M\). Число бит входа:

\[
L_M=8\cdot |M|.
\]

Для устранения неоднозначности между разными применениями предлагается добавить фиксированный заголовок и идентификатор домена.

### 4.1 Предварительный формат заголовка

| Поле | Размер | Кодирование |
|---|---:|---|
| Magic | 32 бита | ASCII SHAX |
| Версия | 8 бит | 0x01 |
| Идентификатор профиля | 8 бит | 0x01 |
| Domain ID | 32 бита | unsigned big-endian |
| Длина сообщения | 128 бит | длина в битах, big-endian |

Поле длины содержит \(L_M\), а не длину заголовка вместе с сообщением.

Полное кодируемое значение:

\[
N=Header\parallel M.
\]

Этот заголовок является проектным предложением. Его формат должен быть окончательно зафиксирован до публикации стабильных тестовых векторов.

### 4.2 Domain separation

Domain ID позволяет отделить данные разных типов. Предварительный реестр:

| Domain ID | Назначение |
|---:|---|
| 0x00000001 | Универсальное хеширование |
| 0x00000002 | Идентификатор транзакции |
| 0x00000003 | Заголовок блока |
| 0x00000004 | Лист дерева Меркла |
| 0x00000005 | Внутренний узел дерева Меркла |
| 0x00000006 | Корень состояния |

Реестр требует дальнейшего утверждения. Для протокольных объектов дополнительно требуется каноническая сериализация: один логический объект должен всегда преобразовываться в одну и ту же последовательность байтов.

## 5. Дополнение сообщения

В качестве кандидата рассматривается sponge-padding \(pad10^*1\).

Пусть длина \(N\) равна \(L\) битам. Определим:

\[
k=(-L-2)\bmod 1024,
\]

где \(k\) — наименьшее неотрицательное целое. Тогда:

\[
Pad(N)=N\parallel 1\parallel 0^k\parallel 1.
\]

В результате общая длина кратна 1024 битам.

Правило должно быть реализовано строго одинаково во всех языках программирования. Необходимы тесты на длинах около границ блока: 0, 1, 1023, 1024, 1025, а также для сообщений из нескольких блоков. Заголовок входит в последовательность, к которой применяется padding.

## 6. Предлагаемая модель обработки

Этот раздел описывает внешний режим Sponge-кандидата. Он не является полной спецификацией до определения перестановки \(P_X\).

### 6.1 Начальное состояние

Кандидат:

\[
A^{(0)}=0^{2048}.
\]

Нулевое начальное состояние пока является предложением. Альтернативой может быть фиксированный публичный IV с документированным способом получения. Выбор нельзя делать произвольно: он должен быть обоснован, однозначен и воспроизводим.

### 6.2 Поглощение блоков

Дополненная последовательность разбивается на блоки \(B_i\), каждый размером 1024 бита.

Для каждого блока:

\[
A_{rate}\leftarrow A_{rate}\oplus B_i,
\]

после чего применяется полная перестановка:

\[
A\leftarrow P_X(A).
\]

Блок интерпретируется как 16 слов по 64 бита. Обработка блоков выполняется строго последовательно.

### 6.3 Выдача дайджеста

После обработки последнего блока предлагается выдать первые 1024 бита состояния:

\[
Digest=A_0\parallel A_1\parallel\cdots\parallel A_{15}.
\]

Каждое слово сериализуется как 8 байтов big-endian. Итоговая длина — ровно 128 байт.

Такое определение выхода станет нормативным только после утверждения порядка слов, перестановки и тестовых векторов.

## 7. Перестановка P_X — незавершённое ядро

Требуется определить биективное преобразование:

\[
P_X:\{0,1\}^{2048}\rightarrow\{0,1\}^{2048}.
\]

Перестановка принимает и возвращает массив из 32 слов по 64 бита.

### 7.1 Обязательные элементы спецификации P_X

Нужно формально определить:

1. точное число раундов;
2. формулу каждого раунда;
3. нелинейные функции;
4. операции распространения изменений между словами;
5. перестановку индексов слов;
6. раундовые константы и способ их получения;
7. порядок операций;
8. доказательство биективности;
9. обоснование запаса раундов.

### 7.2 Исследуемые направления

Можно исследовать ARX-преобразования, нелинейные булевы функции, межсловную диффузию, перестановки слов и смешанные схемы.

Нельзя считать набор XOR, сдвигов и сложений автоматически безопасной конструкцией. Каждое изменение должно анализироваться на предмет дифференциальных и линейных характеристик, алгебраических свойств и структурных слабостей.

### 7.3 Текущий статус

| Элемент | Статус |
|---|---|
| Формула раунда | Не определена |
| Количество раундов | Не определено |
| Раундовые константы | Не определены |
| Расписание слов | Не определено |
| Доказательство биективности | Отсутствует |
| Анализ сокращённых раундов | Не проводился |
| Криптоанализ полной конструкции | Не проводился |

Пока P_X не определена полностью, реализация SHA-X не может считаться соответствующей спецификации.

## 8. Предварительные ориентиры стойкости

Для идеализированной Sponge-модели с \(c=1024\) и выходом \(d=1024\) классические generic-оценки дают ориентир порядка:

- поиск коллизии — \(2^{512}\);
- поиск прообраза — до порядка \(2^{1024}\) в идеализированной модели.

Это оценки для идеализированной модели, а не доказанные свойства SHA-X. Фактическая стойкость зависит от перестановки, режима, деталей кодирования и возможных структурных атак.

Нельзя делать вывод о безопасности только по длине дайджеста. Например, 1024-битный выход не гарантирует 512-битную стойкость к коллизиям, если внутренняя конструкция имеет слабости.

## 9. План тестирования и криптоанализа

### 9.1 Корректность

- пустой вход;
- 1- и 2-байтовые сообщения;
- длины около границ 1024-битного блока;
- несколько полных блоков;
- длинные сообщения;
- повторяемость результатов;
- разные Domain ID при одинаковом сообщении;
- проверка big-endian сериализации;
- тесты граничных значений длины.

### 9.2 Статистические исследования

- распределение нулевых и единичных битов;
- частоты выходных байтов;
- лавинный эффект;
- корреляция входных и выходных битов;
- влияние позиции изменённого бита;
- повторяющиеся и структурированные сообщения.

Статистические тесты не доказывают криптографическую стойкость. Они выявляют часть возможных дефектов и должны идти вместе с криптоанализом.

### 9.3 Структурный криптоанализ

- дифференциальный анализ;
- линейный анализ;
- поиск низковероятных дифференциальных характеристик;
- rotational cryptanalysis, если используются ARX-компоненты;
- анализ алгебраической степени;
- поиск фиксированных точек и коротких циклов;
- SAT/SMT- и MILP-анализ сокращённых раундов;
- анализ прообразов, вторых прообразов и коллизий;
- оценка запаса раундов.

Все результаты, включая неудачные гипотезы и найденные слабости, должны фиксироваться в документации.

## 10. Сравнительные испытания

Для контроля следует сравнивать SHA-X с SHA-512, SHA3-512, SHAKE256 с фиксированным размером выхода и BLAKE2b-512.

Сравнение должно учитывать размер выхода, платформу, компилятор, оптимизацию, размер входных данных, задержку, пропускную способность, память и энергозатраты. Сравнивать результаты разной длины как эквивалентные некорректно.

## 11. Будущее применение в распределённом реестре

SHA-X может стать одним из компонентов экспериментального распределённого реестра, только если сама функция будет полностью определена и независимо оценена.

Отдельно проектируются:

- хеширование транзакций и блоков;
- цифровые подписи;
- консенсус;
- сетевой протокол;
- хранение состояния;
- защита от спама и атак на доступность;
- экономическая модель и эмиссия.

Хеш-функция не обеспечивает подписи, авторизацию или согласование состояния. Для дерева Меркла и различных типов объектов нужно использовать доменное разделение и однозначное кодирование.

## 12. Следующие этапы

- [x] Сохранить имя SHA-X.
- [x] Зафиксировать целевую длину результата 1024 бита.
- [x] Зафиксировать размер слова 64 бита.
- [x] Зафиксировать размер входного блока 1024 бита.
- [ ] Утвердить состояние 2048 бит и Sponge-режим.
- [ ] Утвердить заголовок, padding и реестр доменов.
- [ ] Спроектировать P_X.
- [ ] Обосновать число раундов и константы.
- [ ] Завершить спецификацию и контрольные примеры.
- [ ] Реализовать независимый эталон.
- [ ] Провести независимый криптоанализ.

## 13. Критерии завершённой спецификации

Разработчик, не участвовавший в проектировании, должен иметь возможность реализовать SHA-X без устных пояснений автора.

Спецификация должна полностью определить вход, длину, padding, состояние, начальные значения, все раундовые операции, константы, порядок блоков, выход, сериализацию, версии и тестовые векторы.

## 14. Научные источники

1. NIST, **FIPS 180-4 — Secure Hash Standard**: https://doi.org/10.6028/NIST.FIPS.180-4
2. NIST, **FIPS 202 — SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions**: https://doi.org/10.6028/NIST.FIPS.202
3. Stefan Lucks, **A Failure-Friendly Design Principle for Hash Functions**, ASIACRYPT 2005: https://doi.org/10.1007/11593447_26
4. Dustin Moody, Souradyuti Paul, Daniel Smith-Tone, **Indifferentiability Security of the Fast Widepipe Hash: Breaking the Birthday Barrier**, Journal of Mathematical Cryptology, 2016: https://doi.org/10.1515/jmc-2014-0044

---

# English Version

## 1. Purpose and terminology

This specification records the current SHA-X decisions and defines a preliminary architecture for further mathematical design.

The project name is **SHA-X**. The target digest length is **1024 bits (128 bytes)**. “1024-bit” describes the digest size; it is not a separate algorithm name.

The following dimensions must be distinguished:

- **input block size** — bits processed in one step;
- **internal state size** — bits transformed by the algorithm core;
- **digest size** — bits returned as the hash value.

These values may be equal, but they do not have to be.

## 2. Decision status

The document uses three labels:

- **Confirmed** — agreed project decision.
- **Proposed** — research candidate requiring further evaluation.
- **Undefined** — not yet designed.

### 2.1 Confirmed parameters

| Parameter | Value | Status |
|---|---:|---|
| Name | SHA-X | Confirmed |
| Target digest length | 1024 bits | Confirmed |
| Machine word size | 64 bits | Confirmed |
| Input block size | 1024 bits | Confirmed |
| Words per input block | 16 × 64 bits | Derived from the parameters |

### 2.2 Proposed architecture profile

| Parameter | Candidate | Status |
|---|---:|---|
| Internal state | 2048 bits | Proposed |
| State words | 32 × 64 bits | Proposed |
| Rate | 1024 bits | Proposed |
| Capacity | 1024 bits | Proposed |
| Digest | 1024 bits | Confirmed |
| Construction mode | Sponge-like | Proposed |
| Main permutation | P_X: 2048 → 2048 bits | Undefined |
| Round count | TBD | Undefined |

For this candidate:

\[
b=r+c=2048=1024+1024.
\]

The digest length equals the rate:

\[
d=r=1024.
\]

**Novelty note:** 64-bit words and 1024-bit blocks are already used by SHA-512. SHA-X must therefore be distinguished by its complete construction and the mathematically evaluated properties of its internal transformation.

## 3. Mathematical notation

Let:

- \(w=64\) — word size;
- \(b=2048\) — proposed state width;
- \(r=1024\) — proposed rate;
- \(c=1024\) — proposed capacity;
- \(d=1024\) — target digest length;
- \(M\) — input message;
- \(A\) — internal state;
- \(P_X\) — permutation to be designed.

All words are unsigned 64-bit values.

### 3.1 Word arithmetic

For \(x,y\in\{0,1\}^{64}\), define XOR, AND, 64-bit NOT, addition modulo \(2^{64}\), and rotate-right:

\[
\operatorname{ROTR}(x,n)
=
(x\gg n)\lor(x\ll(64-n)),
\quad 0\le n<64.
\]

All implementations must use identical operation semantics. Addition overflow modulo \(2^{64}\) is intentional.

### 3.2 State representation

The proposed state is:

\[
A=(A_0,A_1,\ldots,A_{31}),
\]

where each \(A_i\) is a 64-bit word.

The state is divided as:

\[
A=A_{rate}\parallel A_{capacity},
\]

with each portion 1024 bits wide.

Word order and byte order must be identical across implementations. Big-endian serialization is proposed: the most significant byte first.

## 4. Message format

For a byte-oriented API, the input is a byte sequence \(M\). Its bit length is:

\[
L_M=8\cdot |M|.
\]

A fixed header and domain identifier are proposed to distinguish messages from different application contexts.

### 4.1 Preliminary header

| Field | Size | Encoding |
|---|---:|---|
| Magic | 32 bits | ASCII SHAX |
| Version | 8 bits | 0x01 |
| Profile identifier | 8 bits | 0x01 |
| Domain ID | 32 bits | unsigned big-endian |
| Message length | 128 bits | length in bits, big-endian |

The length field contains \(L_M\), not the length of the header plus message.

The complete encoded value is:

\[
N=Header\parallel M.
\]

This header is a proposal. Its exact format must be fixed before stable test vectors are published.

### 4.2 Domain separation

A Domain ID separates different data types. The preliminary registry is:

| Domain ID | Purpose |
|---:|---|
| 0x00000001 | General-purpose hashing |
| 0x00000002 | Transaction identifier |
| 0x00000003 | Block header |
| 0x00000004 | Merkle tree leaf |
| 0x00000005 | Merkle tree internal node |
| 0x00000006 | State root |

The registry requires approval. Protocol objects also require canonical serialization: the same logical object must always map to the same byte sequence.

## 5. Message padding

Sponge padding \(pad10^*1\) is considered as a candidate.

Let the bit length of \(N\) be \(L\). Define:

\[
k=(-L-2)\bmod 1024,
\]

where k is the smallest non-negative integer. Then:

\[
Pad(N)=N\parallel 1\parallel 0^k\parallel 1.
\]

The resulting length is a multiple of 1024 bits.

The rule must be implemented identically in every language. Tests must cover lengths around block boundaries: 0, 1, 1023, 1024, 1025 bits, as well as multi-block messages. The header is part of the sequence being padded.

## 6. Proposed processing mode

This section describes the external sponge candidate. It is not a complete specification until permutation \(P_X\) has been defined.

### 6.1 Initial state

Candidate:

\[
A^{(0)}=0^{2048}.
\]

The zero initial state is a proposal. A fixed public IV with a documented derivation may be considered instead. The choice must be justified, unambiguous and reproducible.

### 6.2 Absorption

The padded sequence is split into blocks \(B_i\), each 1024 bits long.

For each block:

\[
A_{rate}\leftarrow A_{rate}\oplus B_i,
\]

then the full permutation is applied:

\[
A\leftarrow P_X(A).
\]

Each block is interpreted as 16 words of 64 bits. Blocks are processed sequentially.

### 6.3 Digest extraction

After the final block, the proposed output is the first 1024 bits of the state:

\[
Digest=A_0\parallel A_1\parallel\cdots\parallel A_{15}.
\]

Each word is serialized as 8 big-endian bytes. The total output is exactly 128 bytes.

This output definition becomes normative only after word ordering, permutation and test vectors are finalized.

## 7. Permutation P_X — unfinished core

A bijective transformation is required:

\[
P_X:\{0,1\}^{2048}\rightarrow\{0,1\}^{2048}.
\]

The permutation accepts and returns an array of 32 64-bit words.

### 7.1 Required specification elements

The final definition must include:

1. exact round count;
2. exact equation for each round;
3. nonlinear functions;
4. operations that diffuse changes between words;
5. word-index permutation;
6. round constants and their derivation;
7. operation order;
8. proof of bijectivity;
9. justification of the security margin.

### 7.2 Research directions

ARX transformations, nonlinear Boolean functions, inter-word diffusion, word permutations and hybrid designs may be investigated.

A collection of XORs, rotations and additions must not automatically be considered secure. Every candidate must be analyzed for differential and linear characteristics, algebraic properties and structural weaknesses.

### 7.3 Current status

| Component | Status |
|---|---|
| Round equation | Undefined |
| Round count | Undefined |
| Round constants | Undefined |
| Word schedule | Undefined |
| Bijectivity proof | Not available |
| Reduced-round analysis | Not performed |
| Full-construction cryptanalysis | Not performed |

Until P_X is fully defined, no implementation can be considered conformant to the SHA-X specification.

## 8. Preliminary security reference points

For an idealized sponge model with \(c=1024\) and \(d=1024\), classical generic-attack reference points are approximately:

- collision search — \(2^{512}\);
- preimage search — up to the order of \(2^{1024}\) in the idealized model.

These are idealized mode-level estimates, not proven SHA-X properties. Actual security depends on the permutation, mode details, encoding and potential structural attacks.

Digest length alone must not be used as evidence of security. A 1024-bit output does not guarantee 512-bit collision resistance if the underlying construction is weak.

## 9. Testing and cryptanalysis plan

### 9.1 Correctness

- empty input;
- 1- and 2-byte messages;
- lengths around 1024-bit block boundaries;
- multiple full blocks;
- long messages;
- deterministic results;
- distinct Domain IDs for identical messages;
- big-endian serialization;
- length-boundary tests.

### 9.2 Statistical investigations

- zero/one bit distribution;
- output-byte frequencies;
- avalanche behavior;
- input/output bit correlations;
- effect of the changed input-bit position;
- repeated and structured messages.

Statistical tests do not prove cryptographic security. They reveal only some possible defects and must be accompanied by cryptanalysis.

### 9.3 Structural cryptanalysis

- differential analysis;
- linear analysis;
- search for low-probability differential characteristics;
- rotational cryptanalysis if ARX components are used;
- algebraic-degree analysis;
- fixed-point and short-cycle searches;
- SAT/SMT and MILP analysis of reduced-round variants;
- preimage, second-preimage and collision analysis;
- round-security margin assessment.

All results, including failed hypotheses and discovered weaknesses, should be recorded.

## 10. Comparative evaluation

SHA-X should be compared with SHA-512, SHA3-512, SHAKE256 with a fixed output size, and BLAKE2b-512.

Comparisons must control for output size, platform, compiler, optimization, input sizes, latency, throughput, memory and energy use. Results with different digest sizes must not be presented as equivalent.

## 11. Future distributed-ledger use

SHA-X may become one component of an experimental distributed ledger only after the hash function is fully specified and independently evaluated.

The following must be designed separately:

- transaction and block hashing;
- digital signatures;
- consensus;
- network protocol;
- state storage;
- spam and availability protection;
- economic model and issuance.

A hash function does not provide signatures, authorization or state agreement. Merkle trees and different object types require domain separation and unambiguous encoding.

## 12. Next steps

- [x] Keep the name SHA-X.
- [x] Fix the target digest length at 1024 bits.
- [x] Fix the word size at 64 bits.
- [x] Fix the input block size at 1024 bits.
- [ ] Approve the 2048-bit state and sponge mode.
- [ ] Approve the header, padding and domain registry.
- [ ] Design P_X.
- [ ] Justify the round count and constants.
- [ ] Complete the specification and test examples.
- [ ] Implement an independent reference version.
- [ ] Conduct independent cryptanalysis.

## 13. Completion criteria

A developer who did not participate in the design must be able to implement SHA-X without oral explanations from the author.

The specification must fully define inputs, lengths, padding, state, initial values, all round operations, constants, block ordering, output, serialization, versioning and test vectors.

## 14. Scientific references

1. NIST, **FIPS 180-4 — Secure Hash Standard**: https://doi.org/10.6028/NIST.FIPS.180-4
2. NIST, **FIPS 202 — SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions**: https://doi.org/10.6028/NIST.FIPS.202
3. Stefan Lucks, **A Failure-Friendly Design Principle for Hash Functions**, ASIACRYPT 2005: https://doi.org/10.1007/11593447_26
4. Dustin Moody, Souradyuti Paul, Daniel Smith-Tone, **Indifferentiability Security of the Fast Widepipe Hash: Breaking the Birthday Barrier**, Journal of Mathematical Cryptology, 2016: https://doi.org/10.1515/jmc-2014-0044

---

## Disclaimer

SHA-X is an experimental research proposal. It is not a standardized, audited or production-ready cryptographic algorithm. No security guarantees are made.
