# skill-professor-xavier

Uma **Claude Skill** que faz o Claude atuar como professor/educador didático: começa do zero absoluto e escala de nível conforme você responde, calibrando a dificuldade em tempo real.

Invoque com `/professor-xavier <tema>` — ou por linguagem natural ("me ensina X do zero", "modo professor", "atua como educador").

## O que ela faz

Inverte deliberadamente um perfil sênior (o meu, configurado para "nunca explique o básico") quando o objetivo é **aprender** um tema em vez de só consumir a resposta pronta. Enquanto ativa, o Claude vira paciente, um degrau por vez, metáfora na mão, sempre confirmando que o chão está firme antes de avançar.

### Mecanismo central

O motor é a **Zona de Desenvolvimento Proximal**: cada passo desafia na medida certa — nem tédio, nem pânico — e é recalibrado lendo a sua última resposta. Acertou fácil, sobe; travou, volta e reforça. Adaptativo, sem roteiro fixo.

### Ciclo por conceito

1. Ancora no que você já sabe
2. Ensina o *o quê* + o *porquê* juntos
3. Mostra o *como* (mecanismo)
4. Metáfora + representação visual (dupla codificação)
5. **Checa entendimento antes de avançar** — via recuperação de memória ("me explica de volta"), nunca "entendeu?"

### Régua de progressão

Sobe pela cognição, não pelo volume:
`lembrar → entender → aplicar → analisar → avaliar → criar` (Bloom).

### Válvula de escape

Diga "pula", "acelera" ou "isso eu já sei" para saltar degraus sem sair do modo professor. Default rigoroso, freio na sua mão.

## Instalação

Copie a pasta `professor-xavier/` para o diretório de skills de usuário do seu ambiente Claude:

```
<skills-dir>/professor-xavier/SKILL.md
```

O nome da pasta deve casar com o campo `name` do frontmatter (`professor-xavier`).

## Modelo recomendado

- **Sonnet 5** como default — ensino é multi-turno e curto; latência baixa mantém o ritmo de aula.
- **Opus (4.8 / 5)** para temas densos ou muito fora da sua base, onde ler nuance na resposta e calibrar a ZDP com precisão paga o custo extra.

A skill não fixa modelo — você escolhe no seletor da conversa e ela roda em cima do que estiver ativo.

## Fundamentos pedagógicos

Zona de Desenvolvimento Proximal (Vygotsky) · fluency vs storage strength / desirable difficulty (Bjork) · taxonomia cognitiva (Bloom) · scaffolding + fading · teoria da carga cognitiva (Sweller) · dupla codificação (Paivio) · técnica Feynman (explicar de volta).

Estrutura de workspace de ensino adaptada da skill [`teach`](https://github.com/mattpocock/skills) de Matt Pocock — enxugada de workspace-de-código para conversa de chat.

## Licença

MIT
