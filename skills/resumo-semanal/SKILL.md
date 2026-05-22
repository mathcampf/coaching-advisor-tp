---
name: resumo-semanal
description: >
  Gera um resumo da semana de treinos de um atleta ou da assessoria inteira. Use quando o
  treinador perguntar "como foi a semana do [atleta]", "resumo da semana", "quem não treinou",
  "TSS da semana", "quem está em dia com o planejado", "me mostra a semana".
tools:
  - mcp__trainingpeaks__tp_get_workouts
  - mcp__trainingpeaks__tp_get_weekly_summary
  - mcp__trainingpeaks__tp_get_fitness
  - mcp__trainingpeaks__tp_list_athletes
---

# Resumo Semanal de Treinos

## Fluxo

1. Determine o período (semana atual se não especificado: segunda a domingo)
2. Se for um atleta específico: busque treinos e weekly summary dele
3. Se for a assessoria: busque lista de atletas e itere pelos principais

## Resumo individual

Apresente:

| Métrica | Valor |
|---------|-------|
| Treinos planejados | N |
| Treinos executados | N |
| TSS planejado | X |
| TSS real | X |
| Aderência | X% |
| Forma (CTL) | X |
| Fadiga (ATL) | X |
| Balance (TSB) | X |

Liste cada treino da semana com status:
- ✅ Executado dentro do esperado (TSS real entre 85–115% do planejado)
- ⚠️ Executado abaixo (TSS real < 85% do planejado)
- 🔥 Executado acima (TSS real > 115% do planejado)
- ❌ Não executado

## Alertas automáticos

Sinalize quando:
- Atleta não treinou por 3+ dias consecutivos
- TSS da semana > 120% do planejado (risco de overtraining)
- TSB (balance) muito negativo (< -30): atleta pode estar acumulando fadiga excessiva
- Atleta com prova em menos de 14 dias e TSS alto na semana

## Resumo da assessoria (múltiplos atletas)

Apresente uma tabela compacta:

| Atleta | Treinos | Aderência | TSS Real | Alerta |
|--------|---------|-----------|----------|--------|
| João   | 4/5     | 92%       | 310      | —      |
| Maria  | 2/5     | 48%       | 140      | ⚠️ Baixa aderência |

Destaque os atletas que precisam de atenção do treinador.
