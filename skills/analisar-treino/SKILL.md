---
name: analisar-treino
description: >
  Analisa um treino executado por um atleta no TrainingPeaks, compara com o que foi planejado
  e apresenta os principais dados de performance. Use quando o treinador perguntar "como foi
  o treino do [atleta]", "analisa o treino de hoje", "ele bateu o planejado?", "me mostra os
  dados do treino", "compara planejado vs executado".
tools:
  - mcp__trainingpeaks__tp_get_workouts
  - mcp__trainingpeaks__tp_get_workout
  - mcp__trainingpeaks__tp_analyze_workout
  - mcp__trainingpeaks__tp_get_workout_comments
---

# Analisar Treino Executado

## Fluxo de análise

1. Identifique o atleta e a data do treino (hoje se não especificado)
2. Busque os treinos do dia com `tp_get_workouts`
3. Se houver treino completado, busque os detalhes com `tp_get_workout` e `tp_analyze_workout`
4. Apresente a análise comparando planejado vs executado

## Estrutura da análise

Sempre apresente na seguinte ordem:

### Resumo geral
- Modalidade, duração planejada vs real, distância, TSS planejado vs real
- Status: ✅ Executou dentro do esperado | ⚠️ Abaixo do planejado | 🔥 Acima do planejado

### Dados de performance
- Potência média e normalizada (se bike com medidor)
- Intensity Factor (IF) e TSS real
- FC média e máxima (se disponível)
- Cadência média (se bike)
- W/kg

### Análise por séries (se houver lap data)
- Tabela com cada série principal: potência/pace, FC, duração
- Destaque tendências: progressão entre séries, queda de performance

### Planejado vs executado
- Compare os blocos planejados com o que foi feito
- Se TSS real > planejado em mais de 15%: alertar possível esforço excessivo
- Se TSS real < planejado em mais de 20%: notar que o treino foi interrompido/reduzido

### Observação do treinador
- Espaço para o treinador registrar uma nota (ofereça via `tp_add_workout_comment`)

## Quando não houver dados de potência ou FC

Apresente apenas os dados disponíveis (pace, distância, duração, TSS por FC se disponível). Não invente métricas.
