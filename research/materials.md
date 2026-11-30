# Статьи

## SCOOT: SLO-Oriented Performance Tuning for LLM Inference Engines
[Ссылка](https://arxiv.org/pdf/2408.04323)

Статья описывает поиск оптимальной конфигурации инференса под конкретную нагрузку, без каких-либо профилей. В целом, очень похоже на то, что хотим сделать мы, только без каких-либо специальных профилей. Самамя главная часть, на которую нужно обратить внимание - это поиск оптимальных параметров, там используется optuna + определеяется OOM ошибки с помощью случайного леса. Можно результаты в данной статье попробовать сравнить с результатами нашей работы.

## ServeGen: Workload Characterization and Generation of Large Language Model Serving in Production
[Ссылка](https://www.usenix.org/system/files/nsdi26-xiang-servegen.pdf)

Статья алибабы про генерацию нагрузки, оттуда можно взять либо сам генератор, либо алгоритмику, так как в большом количестве статей используется обычно пуассоновский процесс для генерации нагрузки.

## INTELLIGENT ROUTER FOR LLM WORKLOADS: IMPROVING PERFORMANCE THROUGH WORKLOAD-AWARE LOAD BALANCING
[Ссылка](https://arxiv.org/pdf/2408.13510)

Тут акцент сделан на другую часть нашей работы, на роутинг. Там используется обучение с подкреплением и некоторые эвристики для балансировки нагрузки.

## Large-Scale LLM Inference with Heterogeneous Workloads: Prefill-Decode Contention and Asymptotically Optimal Control

[Ссылка](https://arxiv.org/pdf/2602.02987)

TODO: Подробно не изучал, но тут тоже есть распределение по нагрузкам и подбор параметров

## BurstGPT: A Real-World Workload Dataset to Optimize LLM Serving Systems
[Ссылка](https://arxiv.org/pdf/2401.17644)

Датасет для оптимизации инференса ллмок.

# Приложения

# aibrix
[Ссылка](https://github.com/vllm-project/aibrix)

По факту это оркестратор, который уже имеют всю обвязку поверх vLLM. Нам нужно добавить бенчмаркер + свой собственный роутер нагрузки.