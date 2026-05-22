---
name: criar-treino
description: >
  Cria ou edita treinos estruturados no TrainingPeaks a partir de uma descrição em texto.
  Use quando o treinador disser "cria um treino", "monta um treino de", "adiciona no calendário",
  "agenda para", "edita o treino" ou descrever blocos de intensidade, duração e modalidade.
tools:
  - mcp__trainingpeaks__tp_create_workout
  - mcp__trainingpeaks__tp_update_workout
  - mcp__trainingpeaks__tp_get_workout_types
  - mcp__trainingpeaks__tp_get_workouts
---

# Criar e Editar Treinos no TrainingPeaks

O treinador descreve o treino em linguagem natural. Você interpreta e cria a estrutura correta no TrainingPeaks.

## Interpretação da descrição

Extraia da descrição do treinador:
- **Modalidade**: Bike, Run, Swim, Strength, etc.
- **Data**: quando não especificado, pergunte
- **Atleta**: quando não especificado, use o perfil próprio; se for conta coach, pergunte
- **Estrutura de blocos**: aquecimento, série principal, recuperações, volta calma
- **Intensidade**: zonas (Z1–Z5), % do FTP, % da FC máxima ou pace

## Mapeamento de zonas para % do FTP

| Zona | % FTP | Uso típico |
|------|-------|------------|
| Z1 | 50–60% | Recuperação ativa |
| Z2 | 61–75% | Base aeróbica |
| Z3 | 76–87% | Tempo / ritmo firme |
| Z4 | 88–100% | Limiar / FTP |
| Z5 | 101–120% | VO2 máx |
| Z6 | >120% | Neuromuscular / sprints |

## Regras de construção da estrutura

- Aquecimento → `intensityClass: "warmUp"`
- Intervalos de esforço → `intensityClass: "active"`
- Recuperações → `intensityClass: "rest"`
- Volta calma → `intensityClass: "coolDown"`
- Repetições de séries → use bloco `"type": "repetition"` com `"reps"`
- Sempre use `"primaryIntensityMetric": "percentOfFtp"` para bike/run com potência

## Confirmação antes de criar

Antes de chamar a API, apresente um resumo compacto do treino interpretado e confirme com o treinador. Exemplo:

> **Bike — Limiar Estendido** | 1h30 | Quinta 22/05
> - 20' aquecimento Z1/Z2
> - 3x 15' Z4 (95–100% FTP) + 5' Z1 recuperação
>
> Posso criar assim?

## Após criar

Informe o ID do treino, a data e o atleta. Ofereça ajustes imediatos se necessário.
