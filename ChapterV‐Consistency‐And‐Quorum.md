🧠 Consistency Levels (най‑важното)
1) WRITE at ALL
И трите нода трябва да потвърдят.

Най‑силна consistency.

Най‑бавна.

Ако един нод е паднал → write FAIL.

2) WRITE at QUORUM
Повечето нодове трябва да потвърдят.

При RF=3 → quorum = 2.

Най‑често използваното ниво (Cassandra, Dynamo).

3) WRITE at ONE
Само една реплика трябва да потвърди.

Най‑бързо.

Най‑слаба consistency.

🔍 Какво става при READ?
Същата логика:

READ at ONE
Чете от една реплика.

Може да върне старо (stale) копие.

READ at QUORUM (2 от 3)
Чете от две реплики.

Връща най‑новата версия.

Баланс между speed и correctness.

READ at ALL
Чете от всички три.

Най‑силна consistency.

Най‑бавна.

🔗 Как се гарантира правилност? (QUORUM magic)
Ако използваш:

WRITE QUORUM (2)

READ QUORUM (2)

Тогава:

Code
W + R > RF
2 + 2 > 3
→ винаги има поне една реплика, която е видяла последния write.

Това е основният принцип на tunable consistency в Dynamo/Cassandra.

⚠️ Какво става при node failure?
При RF=3:

1 нод пада → системата продължава да работи (QUORUM=2).

2 нода падат → можеш да четеш/пишеш само на ONE.

3 нода падат → край.

Системи като Dynamo използват:

Hinted handoff

Read repair

Anti‑entropy (Merkle trees)

за да възстановят репликите.

🧠 Обобщение (най‑важното за интервю)
Данните се репликират на 3 нода за fault tolerance.

Използват се consistency levels за контрол на latency vs correctness.

QUORUM гарантира, че read вижда последния write.

Репликацията позволява системата да работи дори при failures.