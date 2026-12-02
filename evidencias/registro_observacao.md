# Registro da observação — Atividade 2

Registro automático das leituras exibidas no painel (`#valor` e `#status`), capturado a cada atualização
da página durante **62 s** por configuração (mínimo pedido: 1 min). Parâmetros: `INTERVALO_MS = 2000`,
`VALOR_MIN = 20`, `VALOR_MAX = 90`.

## Resumo

| Configuração | Leituras | Alarmes | Taxa observada | Taxa esperada* | Mín. | Máx. | Intervalo médio entre leituras |
|:--|--:|--:|--:|--:|--:|--:|--:|
| `LIMITE_ALARME = 75` | 31 | 3 | 9,7% | 21,4% | 20.5 | 86.5 | 2.000 s |
| `LIMITE_ALARME = 50` | 31 | 14 | 45,2% | 57,1% | 22.9 | 89.6 | 2.000 s |

\* Taxa esperada = (90 − limite) / (90 − 20), porque o valor é uniforme entre 20 e 90 (confirmada por uma
simulação de 200 000 sorteios: 21,25% e 57,11%).

**Leitura dos resultados**

- O estado exibido foi **coerente com o limite em 100% das leituras** das duas execuções
  (alarme se e somente se `valor ≥ limite`).
- O intervalo entre leituras ficou em **2,00 s** (variação de apenas ±0,003 s), como configurado.
- Baixar o limite de 75 para 50 fez o alarme disparar com muito mais frequência (3 → 14 alarmes em 31 leituras).
  As taxas observadas ficaram abaixo das esperadas porque 31 amostras são poucas (variação estatística normal);
  a tendência, porém, é a esperada: quanto menor o limite, mais alarmes.
- A captura `03_alarme_limite50.png` mostra o efeito direto da mudança: **71,6** está em alarme, valor que seria
  *Normal* com o limite de 75.

## Leituras — `LIMITE_ALARME = 75`

| # | t (s) | Valor (°C) | Estado exibido |
|--:|--:|--:|:--|
| 1 | 0.0 | 62.4 | 🟢 Normal |
| 2 | 2.0 | 29.6 | 🟢 Normal |
| 3 | 4.0 | 39.0 | 🟢 Normal |
| 4 | 6.0 | 25.6 | 🟢 Normal |
| 5 | 8.0 | 60.4 | 🟢 Normal |
| 6 | 10.0 | 63.5 | 🟢 Normal |
| 7 | 12.0 | 72.4 | 🟢 Normal |
| 8 | 14.0 | 38.8 | 🟢 Normal |
| 9 | 16.0 | 64.9 | 🟢 Normal |
| 10 | 18.0 | 60.0 | 🟢 Normal |
| 11 | 20.0 | 55.5 | 🟢 Normal |
| 12 | 22.0 | 54.8 | 🟢 Normal |
| 13 | 24.0 | 56.0 | 🟢 Normal |
| 14 | 26.0 | 28.3 | 🟢 Normal |
| 15 | 28.0 | 34.0 | 🟢 Normal |
| 16 | 30.0 | 40.5 | 🟢 Normal |
| 17 | 32.0 | 20.8 | 🟢 Normal |
| 18 | 34.0 | 39.7 | 🟢 Normal |
| 19 | 36.0 | 72.3 | 🟢 Normal |
| 20 | 38.0 | 67.8 | 🟢 Normal |
| 21 | 40.0 | 46.2 | 🟢 Normal |
| 22 | 42.0 | 51.5 | 🟢 Normal |
| 23 | 44.0 | 41.0 | 🟢 Normal |
| 24 | 46.0 | 20.5 | 🟢 Normal |
| 25 | 48.0 | 42.5 | 🟢 Normal |
| 26 | 50.0 | 82.0 | 🔴 ALARME |
| 27 | 52.0 | 67.4 | 🟢 Normal |
| 28 | 54.0 | 44.9 | 🟢 Normal |
| 29 | 56.0 | 80.5 | 🔴 ALARME |
| 30 | 58.0 | 72.8 | 🟢 Normal |
| 31 | 60.0 | 86.5 | 🔴 ALARME |

## Leituras — `LIMITE_ALARME = 50`

| # | t (s) | Valor (°C) | Estado exibido |
|--:|--:|--:|:--|
| 1 | 0.0 | 71.6 | 🔴 ALARME |
| 2 | 2.0 | 33.7 | 🟢 Normal |
| 3 | 4.0 | 22.9 | 🟢 Normal |
| 4 | 6.0 | 79.8 | 🔴 ALARME |
| 5 | 8.0 | 25.5 | 🟢 Normal |
| 6 | 10.0 | 52.9 | 🔴 ALARME |
| 7 | 12.0 | 28.3 | 🟢 Normal |
| 8 | 14.0 | 58.3 | 🔴 ALARME |
| 9 | 16.0 | 47.7 | 🟢 Normal |
| 10 | 18.0 | 23.7 | 🟢 Normal |
| 11 | 20.0 | 71.6 | 🔴 ALARME |
| 12 | 22.0 | 29.4 | 🟢 Normal |
| 13 | 24.0 | 41.3 | 🟢 Normal |
| 14 | 26.0 | 28.7 | 🟢 Normal |
| 15 | 28.0 | 52.7 | 🔴 ALARME |
| 16 | 30.0 | 87.3 | 🔴 ALARME |
| 17 | 32.0 | 72.6 | 🔴 ALARME |
| 18 | 34.0 | 41.0 | 🟢 Normal |
| 19 | 36.0 | 68.2 | 🔴 ALARME |
| 20 | 38.0 | 89.6 | 🔴 ALARME |
| 21 | 40.0 | 39.7 | 🟢 Normal |
| 22 | 42.0 | 46.0 | 🟢 Normal |
| 23 | 44.0 | 60.7 | 🔴 ALARME |
| 24 | 46.0 | 27.4 | 🟢 Normal |
| 25 | 48.0 | 27.9 | 🟢 Normal |
| 26 | 50.0 | 58.4 | 🔴 ALARME |
| 27 | 52.0 | 59.7 | 🔴 ALARME |
| 28 | 54.0 | 31.5 | 🟢 Normal |
| 29 | 56.0 | 58.3 | 🔴 ALARME |
| 30 | 58.0 | 41.6 | 🟢 Normal |
| 31 | 60.0 | 40.5 | 🟢 Normal |
