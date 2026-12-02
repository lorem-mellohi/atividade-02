# Atividade 2 — Monitoramento em tempo real (sensor virtual)

**Componente:** CVMI – Comissionamento Virtual · **Turma:** STMI_6
**Nome:** Gabriel Rodrigues de Almeida **Commit:** `<https://github.com/lorem-mellohi/CVMI-Comissionamento-Virtual/commit/<hash>>`

Simulação de um sensor (como uma ESP32 lendo temperatura) que envia uma nova leitura a cada 2 s para um painel
estilo HMI: barra 3D, valor numérico e mudança de cor para **vermelho** quando o valor entra na faixa de alarme.
Tudo roda no navegador (Babylon.js), sem hardware.

## Como executar

```bash
npm install
npm run dev      # abra o endereço exibido pelo Vite
```

## Parâmetros (em `src/main.js`)

| Parâmetro | Significado | Valor |
|:--|:--|:--|
| `INTERVALO_MS` | A cada quantos ms "chega" uma nova leitura | `2000` |
| `VALOR_MIN` / `VALOR_MAX` | Faixa dos valores aleatórios | `20` a `90` |
| `LIMITE_ALARME` | Valor a partir do qual fica vermelho | `75` nos prints 1 e 2; **`50`** nesta versão final (print 3) |

## Evidências

| Print | Situação | Valor lido | Arquivo |
|:--|:--|:--|:--|
| 1 | Estado **NORMAL** (barra verde), limite 75 | 62,4 | [`01_estado_normal.png`](evidencias/01_estado_normal.png) |
| 2 | Estado de **ALARME** (barra vermelha, ≥ 75), limite 75 | 82,0 | [`02_estado_alarme_limite75.png`](evidencias/02_estado_alarme_limite75.png) |
| 3 | `LIMITE_ALARME = 50`: alarme com valor **abaixo de 75** | 71,6 | [`03_alarme_limite50.png`](evidencias/03_alarme_limite50.png) |

![Print 1](evidencias/01_estado_normal.png)
![Print 2](evidencias/02_estado_alarme_limite75.png)
![Print 3](evidencias/03_alarme_limite50.png)

### Observação de 62 s por configuração

Registro completo em [`evidencias/registro_observacao.md`](evidencias/registro_observacao.md).

| Limite | Leituras | Alarmes | Taxa observada | Taxa esperada |
|--:|--:|--:|--:|--:|
| 75 | 31 | 3 | 9,7% | 21,4% |
| 50 | 31 | 14 | 45,2% | 57,1% |

- Intervalo medido entre leituras: **2,00 s**, como configurado.
- O estado exibido bateu com o limite em **todas** as leituras (alarme ⇔ valor ≥ limite).
- Baixar o limite para 50 fez o alarme disparar bem mais vezes. A taxa observada ficou abaixo da esperada
  porque 31 amostras são poucas; a tendência é a prevista, pois o valor é uniforme em 20–90 e a taxa esperada é
  `(90 − limite) / 70`.

## Pergunta: *polling* ou *push* — qual gera menos atraso?

**O push (por exemplo, WebSocket) gera menos atraso.**

- No **polling**, o navegador só descobre que há valor novo na próxima vez que perguntar. Se consulta a cada
  *T* ms, a leitura espera entre 0 e *T* ms antes de ser pedida (em média *T*/2), e ainda soma o tempo de ida e
  volta da requisição. Com *T* = 2 s, o atraso médio é cerca de 1 s e o pior caso passa de 2 s.
- No **push**, o dispositivo (ou o servidor) envia no instante em que a leitura existe. O atraso se reduz ao
  transporte e ao processamento (dezenas de ms em rede local) e **não depende de um período de consulta**.
- O push também evita requisições vazias ("tem valor novo?" → "não"), poupando rede e processamento.
- Dá para diminuir o atraso do polling consultando mais rápido, mas isso aumenta a carga com requisições inúteis.
  O push entrega a menor latência com o menor tráfego, por isso é preferido em HMIs e monitoramento em tempo real.

## Observações sobre os arquivos fornecidos

1. **`index.html`:** o template colado do `.docx` veio com espaços indevidos (`lang="pt - br"`,
   `charset="UTF - 8"`, `font-family: Arial, sans - serif`). Corrigi para `pt-BR`, `UTF-8` e `sans-serif`.
   Sem isso a fonte do painel cai no padrão do navegador e os acentos podem corromper. O `src/main.js`
   está idêntico ao template (apenas `LIMITE_ALARME` alterado para 50, como pede o último passo).
2. **Barra 3D:** com `setPivotPoint(0, -0.5, 0)` e `position.y = 0`, a base da barra nasce *abaixo* da placa
   e valores baixos ficam parcialmente escondidos. Com o mesmo valor (41,0), a imagem
   [`observacao_pivo_barra.png`](evidencias/observacao_pivo_barra.png) compara o template (esquerda) com
   `barra.position.y = 0.5` (direita). É só cosmético, então mantive o template como entregue.

## Nota sobre as evidências

As capturas foram geradas executando **este mesmo código** em um Chromium sem interface (WebGL por software),
com o código empacotado por esbuild porque o ambiente de geração não tinha o Vite para Linux. O
comportamento é o do navegador; se preferir, refaça os prints na sua máquina com `npm run dev`.
