# ДЗ 1 — власна Platform і перший агент

Дата запуску: 25 грудня 2026. Середовище: Linux amd64, Docker 29.10.1, кластер kind `platform`.

| Лаба | Результат |
|---|---|
| L1.0 інструменти | ✅ встановлено, є примітка про версію kagent |
| L1.1 Production install | ✅ 27 з 27 `Application` у стані `Synced` / `Healthy` |
| L1.2 Simple install | не потрібна: це запасний шлях, а Production install завершився |
| L1.3 agentgateway | ✅ без ключа `401`, з virtual key модель відповідає |
| L1.4 hello agent | ✅ агент `Ready`, відповідає, trace є у Phoenix |
| L1.5 suspend і resume | ✅ розмова пережила два suspend |

## Platform (L1.0, L1.1)

| Компонент | Версія |
|---|---|
| kind / вузол | `v0.33.0` / `v1.37.0` |
| kubectl | `v1.37.4` |
| Go | `1.27.5` |
| kagent (CLI) | `1.1.0` |
| Провайдер і модель | Google Gemini, `gemini-3.5-flash-lite` |

Модель за замовчуванням для Gemini у репозиторії, `gemini-2.5-flash`, застаріла, тому нову задано через `LLM_MODEL` у `.env`.

`check-tools.sh` показує `kagent WRONG VERSION`, бо шукає `1.0.1`, а `platform-lock.json` уже закріплює `v1.1.0`. Встановлено версію з lock-файлу.

**Тест встановлення** `CLUSTER=platform REUSE=1 ./test-day1-install.sh` (він же `task test`), 25.12.2026:

```
2-sync           PASS  27 Applications Synced and Healthy
5b-sso-kagent    PASS  signed in to the kagent UI as learner
5b-sso-argocd    PASS  ArgoCD through Dex and Keycloak, sees 27 Applications
6-chat           PASS  reply contains PONG-DAY1 (model reached through agentgateway)
6-trace-linked   PASS  one trace holds the agent's and the gateway's spans
7-pods           PASS  every pod is Running or Completed

PASS 72  FAIL 0  SKIP 0  WARN 0
```

(Наведено 6 рядків із 72, текст скорочено.)

**ArgoCD, усі Applications Synced / Healthy:**

![ArgoCD](screens/argocd.png)

**kagent UI після входу через Keycloak SSO:**

![kagent UI](screens/kagent-ui.png)

## agentgateway (L1.3)

```
1. models, no key:        HTTP 401   (expect 401)
2. MCP, no key:           HTTP 401   (expect 401)
3. models, virtual key:   48 model names
4. chat, virtual key, model gemini-3.5-flash-lite:
Hello, nice to meet you.
```

Ключ провайдера тримає лише gateway. Агент має тільки virtual key.

## Агент `hello` (L1.4)

Маніфест: [`hello.yaml`](../../course/Day1/labs/L1.4-hello-agent/hello.yaml). Harness — `kagent-default`, модель — `default-model-config`.

```
$ kubectl --context kind-platform apply -f hello.yaml
agent.api.kagent.dev/hello created

$ ./chat.sh
agent.api.kagent.dev/hello condition met
SESSION_ID=01a2ae81-d37e-7ed1-9860-cc7b3cb0b97d
I am the Day 1 hello agent, an AI assistant here to help you get started.
I am the Day 1 hello agent, an AI assistant here to help you get started with the word 'pelican'.
```

**Trace.** Сховище trace у цій Platform — Phoenix (типове), а не Langfuse. Trace першого повідомлення: `9c92246c2dc9d91852881497a25f1c44`, проєкт `kagent`. У ньому є:

- `invoke_agent hello` — хід агента;
- `POST /v1/chat/completions` — виклик моделі через agentgateway: 1164 токени на вході, 19 на виході, близько $0.0004;
- `POST generativelanguage.googleapis.com:443` — запит від gateway до Google.

![Trace агента hello у Phoenix](screens/phoenix-trace.png)

## Suspend і resume (L1.5)

Спостерігач `observe.sh`, однакові рядки поспіль прибрано:

```
20:41:28  ACTOR_STATE_SUSPENDED worker: <none>
20:41:37  ACTOR_STATE_RUNNING   worker: kagent/kagent-default-7f45ff9c4c-7fdjd
20:41:40  ACTOR_STATE_SUSPENDED worker: <none>
20:42:54  ACTOR_STATE_RUNNING   worker: kagent/kagent-default-7f45ff9c4c-7fdjd
20:42:58  ACTOR_STATE_SUSPENDED worker: <none>
```

| Час | Повідомлення | Відповідь | Тривалість |
|---|---|---|---|
| 20:41:35 | What word did I ask you to remember? | …You asked me to remember the word 'pelican'. | 3,5 с |
| 20:42:53 | Repeat it once more. | …the word you asked me to remember is 'pelican'. | 1,7 с |

**Нотатка:**

1. Після кожного ходу Actor за кілька секунд переходив у `SUSPENDED` і звільняв worker.
2. Хід після паузи у 75 секунд тривав 1,7 с разом із resume і відповіддю моделі.
3. Переживає suspend: історія розмови, бо вона в PostgreSQL. Не переживає: пам'ять процесу, тобто змінні, кеші та відкриті з'єднання (за матеріалами лекції, окремо не перевірялося).

## Що зберігати в DurableDir, а що тримати в пам'яті?

**У DurableDir (`/data`)** варто зберігати те, що агент створив сам і що довго або дорого отримувати знову: згенеровані файли, проміжні результати, нотатки про виконані кроки. Наприклад, агент, який аналізує логи, тримав би там список уже перевірених файлів і чернетку звіту, щоб після resume продовжити роботу, а не починати її спочатку.

**У пам'яті** варто тримати лише те, що потрібне протягом одного ходу або легко відновлюється: кеш, відкриті з'єднання, тимчасові змінні. kagent робить suspend після кожного ходу, тому розраховувати на пам'ять процесу між повідомленнями не можна.

**Правило:** якщо втрата змусить агента повторювати роботу, це йде в `/data`; якщо дані можна швидко отримати знову, вистачить пам'яті. Дані, потрібні в різних Sessions, краще тримати в базі, бо `/data` належить одній Session. Ключам у `/data` не місце: його вміст потрапляє у snapshot, а ключ провайдера й так тримає gateway.
