# Connectors

## Como as referências de ferramentas funcionam

Este plugin usa o TrainingPeaks como plataforma de dados de treino. Para funcionar,
o treinador precisa ter o MCP do TrainingPeaks instalado e autenticado.

## Conectores necessários

| Categoria | Ferramenta | Obrigatório |
|-----------|-----------|-------------|
| Plataforma de treino | TrainingPeaks | Sim |

## Instalação do MCP do TrainingPeaks

```bash
uvx trainingpeaks-mcp
```

Após instalar, autentique com sua conta TrainingPeaks. O plugin detecta automaticamente
a conexão quando você inicia uma conversa.

## Personalização da metodologia

A skill `advisor-prescricao` contém placeholders (`~~`) que devem ser substituídos
pela metodologia real do treinador. Consulte o arquivo
`skills/advisor-prescricao/references/como-personalizar.md` para instruções detalhadas.
