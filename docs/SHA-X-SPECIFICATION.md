# SHA-X — Preliminary Mathematical Specification

**Document ID:** SHA-X-SPEC-001  
**Version:** 0.1-draft  
**Status:** Preliminary architecture proposal — not a complete or approved algorithm  
**Project:** [Kust3r3nk0/SHA-X](https://github.com/Kust3r3nk0/SHA-X)  
**Languages:** Русский / English

> **Important:** This document defines a research candidate and records open design decisions. It does not claim that SHA-X is implemented, cryptographically secure, standardized, or suitable for protecting real assets. The core permutation is intentionally marked as unfinished; until it is precisely defined and analyzed, there is no complete SHA-X hash function.

---

# Русская версия

## 1. Назначение документа

Этот документ фиксирует предварительную математическую архитектуру SHA-X и задаёт единый язык для дальнейшей разработки, реализации и криптоанализа.

Цель этапа — не объявить новый алгоритм готовым, а превратить исходную идею в проверяемую спецификацию: определить размеры данных и состояния, правила кодирования, модель обработки сообщений, границы неизвестных параметров и порядок их утверждения.

## 2. Статус решений

В спецификации используются три статуса:

- **Зафиксировано** — решение уже принято в рамках проекта.
- **Предлагается** — кандидат для следующей исследовательской итерации; требует утверждения автором.
- **Не определено** — параметр нельзя безопасно или однозначно зафиксировать без проектирования и анализа.

### 2.1 Зафиксированные параметры

| Параметр | Значение | Статус |
|---|---:|---|
| Размер машинного слова | 64 бита | Зафиксировано |
| Размер входного блока | 1024 бита | Зафиксировано |
| Число слов во входном блоке | 16 × 64 бита | Следует из двух параметров выше |
| Ориентация реализации | 64-битная | Зафиксировано |

**Важное замечание о новизне.** Пара слов 64 бита / блок 1024 бита уже используется семейством SHA-512. Поэтому эти два значения сами по себе не являются отличием SHA-X. Отличия должны находиться в полной конструкции: внутреннем состоянии, способе поглощения данных, перестановке, раундовых функциях, доменном разделении и формальных свойствах.

### 2.2 Предлагаемый профиль SHA-X-1024

Ниже приведён кандидат архитектуры для исследования. Он не считается окончательно утверждённым.

| Параметр | Кандидат | Статус |
|---|---:|---|
| Размер внутреннего состояния | 2048 бит | Предлагается |
| Число 64-битных слов состояния | 32 | Предлагается |
| Скорость поглощения (rate, r) | 1024 бита | Предлагается |
| Ёмкость (capacity, c) | 1024 бита | Предлагается |
| Размер выходного дайджеста (d) | 1024 бита | Предлагается |
| Тип конструкции | Sponge-подобная | Предлагается |
| Основная перестановка | P_X: 2048 → 2048 бит | Не определена |
| Число раундов | TBD | Не определено |

Профиль удовлетворяет соотношению:

\[
b = r + c = 2048 = 1024 + 1024.
\]

Выходной дайджест длиной 1024 бита в этом профиле занимает 16 64-битных слов.

### 2.3 Почему исследуется Sponge-подход

Sponge-конструкция разделяет состояние на две части:

- **rate (r)** — область, через которую поступают блоки сообщения и из которой выдаётся результат;
- **capacity (c)** — внутренняя область состояния, не выдаваемая напрямую.

Для кандидата SHA-X-1024 предполагается r = 1024 бит и c = 1024 бит. Это даёт состояние из 32 слов по 64 бита.

Sponge — уже известная конструкция, применяемая, в частности, в SHA-3. Поэтому использование самого подхода Sponge не является самостоятельной научной новизной SHA-X. Исследовательская задача — определить собственную перестановку P_X, доказать корректность выбранного режима и проверить его криптографические свойства.

## 3. Математические обозначения

Пусть:

- \(w = 64\) — размер слова;
- \(b = 2048\) — предлагаемый размер состояния;
- \(r = 1024\) — предлагаемый rate;
- \(c = 1024\) — предлагаемая capacity;
- \(d = 1024\) — предлагаемый размер результата;
- \(M\) — входное сообщение;
- \(A\) — внутреннее состояние;
- \(P_X\) — проектируемая перестановка состояния.

Все операции над словами выполняются над беззнаковыми 64-битными значениями.

### 3.1 Арифметика слов

Для слов \(x,y \in \{0,1\}^{64}\):

- XOR: \(x \oplus y\) — побитовое исключающее ИЛИ;
- AND: \(x \land y\) — побитовое И;
- NOT: \(\neg x\) — побитовое отрицание в пределах 64 бит;
- сложение: \(x + y \pmod {2^{64}}\);
- циклический сдвиг вправо: \(\operatorname{ROTR}(x,n)\).

\[
\operatorname{ROTR}(x,n)
=
(x \gg n) \lor (x \ll (64-n)),
\quad 0 \le n < 64.
\]

Реализация обязана явно ограничивать результаты арифметики 64 битами. Переполнение при сложении является частью определения операции, а не ошибкой.

### 3.2 Представление состояния

Предлагаемое состояние — массив из 32 слов:

\[
A = (A_0,A_1,\ldots,A_{31}).
\]

Оно содержит ровно 2048 бит. Первые 16 слов образуют rate-часть, следующие 16 — capacity-часть:

\[
A = A_{rate} \parallel A_{capacity}.
\]

Здесь \(A_{rate}\) и \(A_{capacity}\) имеют размер по 1024 бита.

## 4. Кодирование входного сообщения

Чтобы исключить неоднозначность между сообщениями и различными режимами применения, предлагается использовать фиксированный заголовок.

### 4.1 Формат заголовка

Для кандидатной версии 0.1:

| Поле | Размер | Кодирование |
|---|---:|---|
| Magic | 32 бита | ASCII SHAX |
| Версия | 8 бит | 0x01 |
| Идентификатор функции | 8 бит | 0x01 для SHA-X-1024 |
| Идентификатор домена | 32 бита | Беззнаковое целое, big-endian |
| Длина сообщения | 128 бит | Длина в битах, big-endian |

Все целые поля кодируются в порядке big-endian: старший байт первым.

Для байтового входного API длина сообщения определяется как:

\[
L = 8 \cdot |M|,
\]

где \(|M|\) — число байтов сообщения. Значение \(L\) должно помещаться в беззнаковое 128-битное поле.

Полный вход до дополнения:

\[
N = Header \parallel M.
\]

Формат заголовка — предварительное решение. Его необходимо проверить на совместимость с выбранным способом дополнения и на отсутствие неоднозначностей при будущих расширениях.

### 4.2 Разделение доменов

Идентификатор домена должен отличать разные виды данных, даже если их байтовое содержимое совпадает.

Предварительный реестр:

| Domain ID | Назначение |
|---:|---|
| 0x00000001 | Универсальное хеширование |
| 0x00000002 | Идентификатор транзакции |
| 0x00000003 | Заголовок блока |
| 0x00000004 | Лист дерева Меркла |
| 0x00000005 | Внутренний узел дерева Меркла |
| 0x00000006 | Корень состояния |

Этот реестр является предложением. Значения должны быть зарезервированы и документированы до их использования в протоколе. Для дерева Меркла дополнительно потребуется однозначное кодирование типа узла и длины каждого элемента.

## 5. Дополнение сообщения

В качестве кандидата рассматривается правило вида \(pad10^*1\): к входу добавляется начальный бит 1, затем ноль или более нулевых битов, затем завершающий бит 1, так чтобы итоговая длина была кратна rate.

Пусть длина \(N\) равна \(L\) битам. Определим:

\[
k = (-L-2) \bmod 1024,
\]

где выбирается наименьшее неотрицательное значение k. Тогда:

\[
Pad(N) = N \parallel 1 \parallel 0^k \parallel 1.
\]

Полученная длина кратна 1024 битам.

**Примечание:** правило дополнения должно быть зафиксировано вместе с точным форматом заголовка и протестировано на граничных длинах. Нельзя менять padding после появления опубликованных тестовых векторов без изменения версии алгоритма.

## 6. Предлагаемая модель поглощения и выдачи

На этом этапе задаётся только внешний режим. Перестановка \(P_X\) пока не определена.

### 6.1 Начальное состояние

Кандидатное начальное состояние:

\[
A^{(0)} = 0^{2048}.
\]

Это предложение, а не утверждённое решение. При необходимости можно исследовать фиксированный публичный IV, однако его происхождение и кодирование должны быть прозрачными и воспроизводимыми.

### 6.2 Поглощение (absorb)

Дополненное сообщение делится на блоки \(B_i\) длиной 1024 бита.

Каждый блок интерпретируется как 16 слов:

\[
B_i = (m_0,m_1,\ldots,m_{15}).
\]

Для каждого блока:

1. Выполнить XOR блока с первыми 16 словами состояния.
2. Не изменять capacity напрямую на этапе ввода.
3. Применить полную перестановку \(P_X\) ко всем 32 словам.

Векторная запись:

\[
A_{rate} \leftarrow A_{rate} \oplus B_i,
\]

\[
A \leftarrow P_X(A).
\]

Порядок обработки блоков — строго последовательный.

### 6.3 Выдача результата (squeeze)

Для кандидатного дайджеста длиной 1024 бита предлагается сериализовать первые 16 слов итогового состояния:

\[
Digest = A_0 \parallel A_1 \parallel \cdots \parallel A_{15}.
\]

Каждое слово сериализуется как 8 байтов в порядке big-endian.

Это определяет только внешнюю схему вывода. Дайджест нельзя считать результатом SHA-X до тех пор, пока не будет спроектирована и зафиксирована перестановка \(P_X\).

## 7. Перестановка P_X — центральная незавершённая часть

Перестановка должна быть биективным отображением:

\[
P_X : \{0,1\}^{2048} \rightarrow \{0,1\}^{2048}.
\]

Она должна принимать 32 слова по 64 бита и возвращать 32 слова того же размера.

### 7.1 Требования к проектированию

Будущая конструкция должна определить:

- точную последовательность раундов;
- нелинейные преобразования;
- диффузионные операции;
- перестановку индексов слов;
- таблицу раундовых констант или алгоритм их получения;
- число раундов и обоснование запаса безопасности;
- точный порядок операций и их параметры.

### 7.2 Направления для экспериментирования

Для проектирования могут исследоваться:

- ARX-комбинации: сложение по модулю \(2^{64}\), циклические сдвиги и XOR;
- нелинейные булевы функции;
- межсловная диффузия;
- перестановки 32 слов;
- симметричное и асимметричное расписание раундов.

Нельзя считать случайный набор операций безопасной перестановкой. Требуется доказать биективность и исследовать дифференциальные, линейные, алгебраические и другие структурные свойства.

### 7.3 Что пока не определено

| Элемент | Статус |
|---|---|
| Формула раунда | Не определена |
| Количество раундов | Не определено |
| Раундовые константы | Не определены |
| Расписание слов | Не определено |
| Доказательство биективности | Отсутствует |
| Криптоанализ reduced-round вариантов | Не проводился |
| Криптоанализ полной конструкции | Не проводился |

Пока этот раздел не заполнен точными формулами, независимая реализация SHA-X невозможна.

## 8. Предварительные ориентиры безопасности

Если рассматривать предложенный Sponge-профиль как идеальную случайную перестановку, параметры \(c=1024\) и \(d=1024\) дают следующие ориентиры для классических generic-атак:

- коллизии: порядок \(2^{512}\);
- прообраз: порядок \(2^{1024}\).

Это идеализированные оценки режима, а не доказанные характеристики SHA-X. Реальная стойкость определяется качеством \(P_X\), корректностью реализации, выбранной моделью атак и всеми деталями конструкции. Любая структурная слабость может существенно снизить эти оценки.

Размер дайджеста не следует путать с уровнем безопасности. 1024-битный выход сам по себе не гарантирует 512 бит стойкости к коллизиям.

## 9. План криптоанализа и тестирования

Статистические тесты необходимы, но не доказывают криптографическую стойкость. Они должны дополняться структурным криптоанализом.

### 9.1 Функциональная корректность

- пустое сообщение;
- сообщения длиной 1 и 2 байта;
- длины около границы rate: 127, 128, 129 байт;
- несколько полных блоков;
- длинные входы;
- повторяемость результата;
- одинаковые сообщения с разными Domain ID;
- тесты сериализации big-endian;
- тесты переполнения и граничных значений длины.

### 9.2 Статистические исследования

- распределение нулевых и единичных битов;
- частоты выходных байтов;
- лавинный эффект;
- корреляция между входными и выходными битами;
- зависимость от позиции изменённого бита;
- проверка на повторяющиеся и структурированные входы.

### 9.3 Криптоанализ

- дифференциальный анализ;
- линейный анализ;
- поиск низковероятных дифференциальных характеристик;
- rotational cryptanalysis для ARX-компонентов;
- анализ алгебраической степени;
- поиск фиксированных точек и циклов;
- SAT/SMT- и MILP-модели для сокращённых раундов;
- атаки на прообраз, второй прообраз и коллизии;
- анализ сокращённых версий и запасов раундов.

Нужно публиковать не только успешные тесты, но и отрицательные результаты, найденные смещения и ограничения.

## 10. Сравнение и контрольные реализации

SHA-X следует сравнивать с признанными алгоритмами при одинаковых условиях и одинаковой длине результата, где это возможно.

Контрольный набор:

- SHA-512;
- SHA3-512;
- SHAKE256 с фиксированной длиной вывода;
- BLAKE2b-512.

Сравнивать нужно скорость, задержку, пропускную способность, использование памяти, размер кода и стоимость вычислений. Нельзя сравнивать 1024-битный результат SHA-X с 256-битным SHA-256 как будто это эквивалентные режимы.

## 11. Связь с будущей блокчейн-платформой

Если SHA-X пройдёт исследовательские этапы, её можно будет рассматривать как один из криптографических компонентов распределённого реестра.

Принципиально важно разделять:

- хеширование транзакций и блоков;
- цифровые подписи владельцев ключей;
- протокол консенсуса;
- сетевой транспорт и защиту от спама;
- хранение состояния;
- экономическую модель и правила эмиссии.

SHA-X не является алгоритмом цифровой подписи и не обеспечивает консенсус. Замена хеш-функции не делает блокчейн безопасным автоматически.

Для Merkle tree и идентификаторов разных типов должны использоваться отдельные Domain ID и каноническая сериализация данных. Формат транзакции и заголовка блока должен быть детерминированным: два узла обязаны получать один и тот же байтовый поток из одного и того же логического объекта.

## 12. Последовательность дальнейшей разработки

- [x] Зафиксировать 64-битное машинное слово.
- [x] Зафиксировать 1024-битный входной блок.
- [x] Оформить исходную концепцию проекта.
- [x] Подготовить предварительную математическую архитектуру.
- [ ] Утвердить или изменить профиль: 2048-bit state / 1024-bit rate / 1024-bit digest.
- [ ] Утвердить формат сообщения и Domain ID.
- [ ] Спроектировать перестановку P_X.
- [ ] Зафиксировать число раундов и константы.
- [ ] Доказать биективность P_X.
- [ ] Завершить нормативную спецификацию.
- [ ] Подготовить независимую reference implementation.
- [ ] Сгенерировать и опубликовать test vectors.
- [ ] Провести независимый криптоанализ.

## 13. Критерии готовности спецификации

SHA-X можно считать формально специфицированной только тогда, когда независимый разработчик сможет реализовать её без дополнительных пояснений автора.

Документ должен однозначно определять:

1. Все входные и выходные форматы.
2. Дополнение и обработку сообщений любой допустимой длины.
3. Начальное состояние.
4. Все раундовые операции и константы.
5. Порядок обработки блоков.
6. Сериализацию итогового результата.
7. Тестовые векторы.
8. Версионирование и разделение доменов.

## 14. Научные источники

1. NIST, **FIPS 180-4 — Secure Hash Standard**: https://doi.org/10.6028/NIST.FIPS.180-4
2. NIST, **FIPS 202 — SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions**: https://doi.org/10.6028/NIST.FIPS.202
3. Stefan Lucks, **A Failure-Friendly Design Principle for Hash Functions**, ASIACRYPT 2005: https://doi.org/10.1007/11593447_26
4. Dustin Moody, Souradyuti Paul, Daniel Smith-Tone, **Indifferentiability Security of the Fast Widepipe Hash: Breaking the Birthday Barrier**, Journal of Mathematical Cryptology, 2016: https://doi.org/10.1515/jmc-2014-0044

---

# English Version

## 1. Purpose

This document records the preliminary mathematical architecture of SHA-X and establishes a common basis for further design, implementation and cryptanalysis.

The goal of this stage is not to declare a new algorithm complete. It is to turn the initial concept into a testable specification: define data and state dimensions, encoding rules, message-processing structure, unresolved parameters and the process for approving them.

## 2. Decision status

Three decision labels are used:

- **Confirmed** — already decided within the project.
- **Proposed** — a candidate for the next research iteration; requires author approval.
- **Undefined** — cannot yet be fixed safely or unambiguously.

### 2.1 Confirmed parameters

| Parameter | Value | Status |
|---|---:|---|
| Machine word size | 64 bits | Confirmed |
| Input block size | 1024 bits | Confirmed |
| Words per input block | 16 × 64 bits | Derived from the two parameters above |
| Implementation orientation | 64-bit | Confirmed |

**Novelty note.** The combination of 64-bit words and 1024-bit input blocks is already used by the SHA-512 family. These two dimensions alone therefore do not distinguish SHA-X. Any meaningful distinction must come from the complete construction: internal state, absorption mode, permutation, round functions, domain separation and formal properties.

### 2.2 Proposed SHA-X-1024 profile

The following is a candidate architecture for research. It is not considered finally approved.

| Parameter | Candidate | Status |
|---|---:|---|
| Internal state width | 2048 bits | Proposed |
| Number of 64-bit state words | 32 | Proposed |
| Absorption rate (r) | 1024 bits | Proposed |
| Capacity (c) | 1024 bits | Proposed |
| Digest size (d) | 1024 bits | Proposed |
| Construction type | Sponge-like | Proposed |
| Main permutation | P_X: 2048 → 2048 bits | Undefined |
| Round count | TBD | Undefined |

The profile satisfies:

\[
b = r + c = 2048 = 1024 + 1024.
\]

A 1024-bit digest contains 16 64-bit words.

### 2.3 Why investigate a sponge construction?

A sponge construction divides its state into two parts:

- **rate (r)** — the portion through which message blocks enter and output is extracted;
- **capacity (c)** — the internal portion not directly exposed as output.

For the SHA-X-1024 candidate, r = 1024 bits and c = 1024 bits are proposed, giving a 32-word state.

The sponge is an established construction used, among other places, in SHA-3. Using the sponge mode alone is therefore not a new scientific contribution. The research task is to define the independent permutation P_X, establish the correctness of the selected mode and evaluate its cryptographic properties.

## 3. Mathematical notation

Let:

- \(w = 64\) — word size;
- \(b = 2048\) — proposed state width;
- \(r = 1024\) — proposed rate;
- \(c = 1024\) — proposed capacity;
- \(d = 1024\) — proposed digest size;
- \(M\) — input message;
- \(A\) — internal state;
- \(P_X\) — the permutation to be designed.

All word operations use unsigned 64-bit values.

### 3.1 Word arithmetic

For words \(x,y \in \{0,1\}^{64}\):

- XOR: \(x \oplus y\) — bitwise exclusive OR;
- AND: \(x \land y\) — bitwise AND;
- NOT: \(\neg x\) — bitwise complement within 64 bits;
- addition: \(x + y \pmod {2^{64}}\);
- rotate right: \(\operatorname{ROTR}(x,n)\).

\[
\operatorname{ROTR}(x,n)
=
(x \gg n) \lor (x \ll (64-n)),
\quad 0 \le n < 64.
\]

An implementation must explicitly constrain arithmetic results to 64 bits. Addition overflow is part of the operation's definition, not an error.

### 3.2 State representation

The proposed state is an array of 32 words:

\[
A = (A_0,A_1,\ldots,A_{31}).
\]

It contains exactly 2048 bits. The first 16 words form the rate portion, and the next 16 form the capacity portion:

\[
A = A_{rate} \parallel A_{capacity}.
\]

Both portions are 1024 bits wide.

## 4. Input-message encoding

To avoid ambiguity between messages and different application modes, a fixed header is proposed.

### 4.1 Header format

For candidate version 0.1:

| Field | Size | Encoding |
|---|---:|---|
| Magic | 32 bits | ASCII SHAX |
| Version | 8 bits | 0x01 |
| Function identifier | 8 bits | 0x01 for SHA-X-1024 |
| Domain identifier | 32 bits | Unsigned integer, big-endian |
| Message length | 128 bits | Length in bits, big-endian |

All integer fields use big-endian encoding: the most significant byte comes first.

For a byte-oriented input API, message length is:

\[
L = 8 \cdot |M|,
\]

where \(|M|\) is the message length in bytes. The value of L must fit in the unsigned 128-bit field.

The complete pre-padding input is:

\[
N = Header \parallel M.
\]

The header format is provisional. It must be checked for compatibility with the selected padding rule and for ambiguity under future extensions.

### 4.2 Domain separation

The domain identifier must distinguish different data types even when their byte contents are identical.

Provisional registry:

| Domain ID | Purpose |
|---:|---|
| 0x00000001 | General-purpose hashing |
| 0x00000002 | Transaction identifier |
| 0x00000003 | Block header |
| 0x00000004 | Merkle tree leaf |
| 0x00000005 | Merkle tree internal node |
| 0x00000006 | State root |

This registry is a proposal. Values must be reserved and documented before protocol use. Merkle trees will additionally require unambiguous node-type encoding and element lengths.

## 5. Message padding

A padding rule of the form \(pad10^*1\) is considered as a candidate: append an initial 1 bit, then zero or more zero bits, then a final 1 bit so that the total length is a multiple of the rate.

Let the length of \(N\) be \(L\) bits. Define:

\[
k = (-L-2) \bmod 1024,
\]

where k is the smallest non-negative value. Then:

\[
Pad(N) = N \parallel 1 \parallel 0^k \parallel 1.
\]

The resulting length is a multiple of 1024 bits.

**Note:** The padding rule must be frozen together with the exact header format and tested at boundary lengths. Padding must not change after public test vectors are released without changing the algorithm version.

## 6. Proposed absorption and output mode

Only the external mode is defined at this stage. The permutation \(P_X\) remains undefined.

### 6.1 Initial state

The candidate initial state is:

\[
A^{(0)} = 0^{2048}.
\]

This is a proposal, not an approved decision. A fixed public IV may also be investigated, but its derivation and encoding must be transparent and reproducible.

### 6.2 Absorption

The padded message is split into blocks \(B_i\) of 1024 bits.

Each block is interpreted as 16 words:

\[
B_i = (m_0,m_1,\ldots,m_{15}).
\]

For each block:

1. XOR the block into the first 16 state words.
2. Do not directly modify the capacity portion during message injection.
3. Apply the full permutation \(P_X\) to all 32 words.

Vector form:

\[
A_{rate} \leftarrow A_{rate} \oplus B_i,
\]

\[
A \leftarrow P_X(A).
\]

Blocks are processed strictly sequentially.

### 6.3 Squeezing

For a candidate digest of 1024 bits, serialize the first 16 words of the final state:

\[
Digest = A_0 \parallel A_1 \parallel \cdots \parallel A_{15}.
\]

Each word is serialized as 8 bytes in big-endian order.

This defines only the external output scheme. The digest cannot be considered a SHA-X result until permutation \(P_X\) has been designed and fixed.

## 7. Permutation P_X — the central unfinished component

The permutation must be a bijective mapping:

\[
P_X : \{0,1\}^{2048} \rightarrow \{0,1\}^{2048}.
\]

It must accept 32 words of 64 bits and return 32 words of the same size.

### 7.1 Design requirements

The final construction must specify:

- the exact round sequence;
- nonlinear transformations;
- diffusion operations;
- word-index permutation;
- round constants or their generation algorithm;
- round count and security-margin rationale;
- exact operation order and parameters.

### 7.2 Research directions

The following components may be investigated:

- ARX combinations: addition modulo \(2^{64}\), rotations and XOR;
- nonlinear Boolean functions;
- inter-word diffusion;
- permutations of 32 words;
- symmetric and asymmetric round schedules.

A random collection of operations must not be treated as a secure permutation. Bijectivity must be established, and differential, linear, algebraic and other structural properties must be investigated.

### 7.3 Undefined components

| Component | Status |
|---|---|
| Round equation | Undefined |
| Round count | Undefined |
| Round constants | Undefined |
| Word schedule | Undefined |
| Bijectivity proof | Not available |
| Reduced-round cryptanalysis | Not performed |
| Full-construction cryptanalysis | Not performed |

Until this section contains exact formulas, an independent SHA-X implementation is not possible.

## 8. Preliminary security reference points

If the proposed sponge profile is analyzed in an ideal-permutation model, the parameters \(c=1024\) and \(d=1024\) give the following classical generic-attack reference points:

- collisions: on the order of \(2^{512}\);
- preimages: on the order of \(2^{1024}\).

These are idealized mode-level estimates, not proven properties of SHA-X. Actual security depends on the quality of \(P_X\), implementation correctness, the attack model and every construction detail. A structural weakness can significantly reduce these estimates.

Digest length must not be confused with security strength. A 1024-bit output alone does not guarantee 512-bit collision resistance.

## 9. Cryptanalysis and testing plan

Statistical tests are necessary, but they do not prove cryptographic security. They must be supplemented with structural cryptanalysis.

### 9.1 Functional correctness

- empty message;
- messages of 1 and 2 bytes;
- lengths around the rate boundary: 127, 128 and 129 bytes;
- multiple full blocks;
- long inputs;
- deterministic output;
- identical messages under different Domain IDs;
- big-endian serialization tests;
- overflow and message-length boundary tests.

### 9.2 Statistical investigations

- distribution of zero and one bits;
- output-byte frequencies;
- avalanche behavior;
- input/output bit correlation;
- dependence on the position of a changed input bit;
- repeated and structured-input testing.

### 9.3 Cryptanalysis

- differential analysis;
- linear analysis;
- search for low-probability differential characteristics;
- rotational cryptanalysis for ARX components;
- algebraic-degree analysis;
- fixed-point and cycle searches;
- SAT/SMT and MILP models for reduced-round variants;
- preimage, second-preimage and collision attacks;
- reduced-round analysis and round-security margin.

Negative results, identified biases and limitations must be published alongside successful tests.

## 10. Comparisons and control implementations

SHA-X should be compared with established algorithms under equivalent conditions and, where possible, equal output lengths.

Suggested baselines:

- SHA-512;
- SHA3-512;
- SHAKE256 with a fixed output length;
- BLAKE2b-512.

Compare speed, latency, throughput, memory use, code size and computational cost. A 1024-bit SHA-X result must not be compared with a 256-bit SHA-256 result as if they were equivalent configurations.

## 11. Relationship to a future blockchain platform

If SHA-X passes the research stages, it may be considered as one cryptographic component of a distributed ledger.

The following responsibilities must remain separate:

- transaction and block hashing;
- digital signatures by key owners;
- consensus protocol;
- network transport and spam protection;
- state storage;
- economic model and issuance rules.

SHA-X is not a digital-signature algorithm and does not provide consensus. Replacing a hash function does not automatically make a blockchain secure.

Merkle trees and different identifier types should use distinct Domain IDs and canonical data serialization. Transaction and block-header formats must be deterministic: two nodes must derive the same byte sequence from the same logical object.

## 12. Next development steps

- [x] Fix the 64-bit machine word.
- [x] Fix the 1024-bit input block.
- [x] Document the initial project concept.
- [x] Prepare a preliminary mathematical architecture.
- [ ] Approve or revise the profile: 2048-bit state / 1024-bit rate / 1024-bit digest.
- [ ] Approve the message format and Domain IDs.
- [ ] Design permutation P_X.
- [ ] Fix the round count and constants.
- [ ] Establish P_X bijectivity.
- [ ] Complete the normative specification.
- [ ] Prepare an independent reference implementation.
- [ ] Generate and publish test vectors.
- [ ] Conduct independent cryptanalysis.

## 13. Specification-completion criteria

SHA-X can be considered formally specified only when an independent developer can implement it without additional explanations from the author.

The document must unambiguously define:

1. All input and output formats.
2. Padding and processing for every permitted message length.
3. Initial state.
4. All round operations and constants.
5. Block-processing order.
6. Final-output serialization.
7. Test vectors.
8. Versioning and domain separation.

## 14. Scientific references

1. NIST, **FIPS 180-4 — Secure Hash Standard**: https://doi.org/10.6028/NIST.FIPS.180-4
2. NIST, **FIPS 202 — SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions**: https://doi.org/10.6028/NIST.FIPS.202
3. Stefan Lucks, **A Failure-Friendly Design Principle for Hash Functions**, ASIACRYPT 2005: https://doi.org/10.1007/11593447_26
4. Dustin Moody, Souradyuti Paul, Daniel Smith-Tone, **Indifferentiability Security of the Fast Widepipe Hash: Breaking the Birthday Barrier**, Journal of Mathematical Cryptology, 2016: https://doi.org/10.1515/jmc-2014-0044

---

## Disclaimer

SHA-X is an experimental research proposal. It is not a standardized, audited or production-ready cryptographic algorithm. No security guarantees are made.
