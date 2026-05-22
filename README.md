# Coaching Advisor — TrainingPeaks

Plugin para o **Claude Cowork** que transforma o TrainingPeaks em um assistente inteligente para treinadores esportivos. Agiliza a criação de treinos, análise de execução, resumos semanais e sugestões de prescrição baseadas na metodologia do treinador.

---

## Skills disponíveis

### `/criar-treino`
Descreva um treino em texto e o agente cria a estrutura completa no TrainingPeaks,
com zonas, durações e intervalos corretos.

**Exemplo:** "Cria um treino de bike de 1h20 com 20min de aquecimento Z2 e 4 séries de 8min no FTP com 3min de recuperação. Agenda para quinta para o João."

---

### `/analisar-treino`
Busca e analisa o treino executado de um atleta, compara com o planejado e apresenta os dados de performance (potência, FC, TSS, séries por lap).

**Exemplo:** "Como foi o treino da Maria hoje? Ela bateu o planejado?"

---

### `/resumo-semanal`
Gera um resumo da semana de um atleta ou da assessoria inteira, com aderência ao plano, TSS acumulado, forma/fadiga (CTL/ATL/TSB) e alertas automáticos.

**Exemplo:** "Me dá o resumo da semana do grupo avançado."

---

### `/advisor-prescricao`
Atua como um segundo treinador: analisa o momento atual do atleta (forma, fadiga, evento próximo) e sugere o próximo treino com justificativa baseada nos dados do TrainingPeaks.

**Exemplo:** "Que treino faz sentido para o Carlos agora? Ele tem prova em 3 semanas."

---

## Pré-requisito: MCP do TrainingPeaks

Este plugin depende do **TrainingPeaks MCP** para funcionar. O MCP é a ponte entre o Claude e a sua conta no TrainingPeaks — ele permite ler e criar treinos, buscar dados de atletas, analisar execuções e muito mais, tudo via conversa.

### Instalação do MCP

```bash
uvx trainingpeaks-mcp
```

Após instalar, autentique com sua conta TrainingPeaks. O MCP suporta contas de atleta e de coach (com acesso a múltiplos atletas).

> **Repositório do MCP:** [trainingpeaks-mcp no PyPI](https://pypi.org/project/trainingpeaks-mcp/)

---

## Instalação do plugin

### Via GitHub (recomendado)
No Cowork, vá em **Settings → Plugins → Install from GitHub** e cole:
```
https://github.com/mathcampf/coaching-advisor-tp
```

### Via arquivo
Baixe o arquivo `coaching-advisor-tp.plugin` na aba [Releases](https://github.com/mathcampf/coaching-advisor-tp/releases) e arraste para dentro do Cowork.

---

## Personalização da metodologia

O plugin vem com placeholders (`~~`) na skill `/advisor-prescricao` que devem ser preenchidos com a metodologia real do treinador. Esse é o passo mais importante — é aqui que o agente aprende a pensar como você.

1. Abra `skills/advisor-prescricao/SKILL.md`
2. Substitua cada linha `~~` com seus princípios reais de treino
3. Consulte `skills/advisor-prescricao/references/como-personalizar.md` para um guia detalhado com exemplos

---

## Requisitos

- Conta TrainingPeaks (atleta ou coach)
- MCP do TrainingPeaks instalado e autenticado
- Claude Cowork com suporte a MCP
