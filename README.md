# Coaching Advisor — TrainingPeaks

Plugin para treinadores esportivos que integra o TrainingPeaks com um agente advisor
inteligente. Agiliza a criação de treinos, análise de execução e tomada de decisão
de prescrição.

## Skills disponíveis

### `/criar-treino`
Descreva um treino em texto e o agente cria a estrutura completa no TrainingPeaks,
com zonas, durações e intervalos corretos.

**Exemplo:** "Cria um treino de bike de 1h20 com 20min de aquecimento Z2 e 4 séries
de 8min no FTP com 3min de recuperação. Agenda para quinta para o João."

---

### `/analisar-treino`
Busca e analisa o treino executado de um atleta, compara com o planejado e apresenta
os dados de performance (potência, FC, TSS, séries).

**Exemplo:** "Como foi o treino da Maria hoje? Ela bateu o planejado?"

---

### `/resumo-semanal`
Gera um resumo da semana de um atleta ou da assessoria inteira, com aderência ao
plano, TSS acumulado, forma/fadiga e alertas automáticos.

**Exemplo:** "Me dá o resumo da semana do grupo avançado."

---

### `/advisor-prescricao`
Atua como um segundo treinador: analisa o momento atual do atleta (forma, fadiga,
evento próximo) e sugere o próximo treino ou a estrutura da semana com justificativa.

**Exemplo:** "Que treino faz sentido para o Carlos agora? Ele tem prova em 3 semanas."

---

## Configuração

1. Instale e autentique o MCP do TrainingPeaks (`uvx trainingpeaks-mcp`)
2. Instale este plugin no Cowork
3. **Personalize a metodologia**: edite `skills/advisor-prescricao/SKILL.md` e
   substitua os placeholders `~~` com sua filosofia de treino real
4. Consulte `skills/advisor-prescricao/references/como-personalizar.md` para um guia completo

## Requisitos

- Conta TrainingPeaks (atleta ou coach)
- MCP do TrainingPeaks instalado e autenticado
- Claude Cowork com suporte a MCP
