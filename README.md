# 🎁 Presente de Natal · Agente Ações 2027

**Carlos Veiga · @ocarlosveiga · Prompt responde. Agente trabalha.**

Este é o agente **acoes-2027** para o Claude Code. Ele lê as empresas da B3 no Fundamentus, aplica os modelos de Greenblatt, Graham e Bazin, dá uma nota de 0 a 100 e monta o ranking das melhores ações pra 2027 segundo esses modelos. O resultado sai em Markdown e HTML.

## Baixar

Baixe o arquivo **agente-acoes-2027.zip** na versão mais recente: [Releases](https://github.com/crbveigati/presente-natal-acoes-2027/releases/latest) (link direto: [agente-acoes-2027.zip](https://github.com/crbveigati/presente-natal-acoes-2027/releases/download/v1/agente-acoes-2027.zip)).

## O que você precisa

- Computador Windows ou Mac.
- **Claude Code instalado** e uma conta paga do Claude (Pro ou superior), ou Claude Console com créditos.
- Internet. Não precisa de Python, Node nem outro programa.

## Como instalar e rodar

1. **Descompacte o zip.** Você vai ver a pasta `acoes-2027`, com o `LEIA-ME.md` e a pasta oculta `.claude` (dentro dela fica a skill). No Windows, se quiser ver a `.claude`, marque **Exibir > Itens ocultos** no Explorador de Arquivos.
2. **Abra o terminal dentro da pasta `acoes-2027`** (no Windows 11: botão direito num espaço vazio da pasta > **Abrir no Terminal**) e digite:
   ```
   claude
   ```
   Se pedir login, entre na sua conta. Se aparecer "Not logged in", digite `/login`.
3. **Rode o agente:**
   ```
   /acoes-2027
   ```
   Para ver o exemplo pronto, com os dados de 23/12/2026, rode:
   ```
   /acoes-2027 exemplo
   ```
   Quando ele pedir permissão para buscar na internet ou criar arquivos, libere.

O agente cria `acoes-2027/acoes-2027.md` e `acoes-2027/acoes-2027.html`. Abra o `.html` com dois cliques para ver no navegador. Os números mudam com o mercado e com a data.

Para usar em outro projeto, copie a pasta `.claude/skills/acoes-2027` para a pasta `.claude/skills` desse projeto. Para usar em todos os seus projetos, copie para `~/.claude/skills/` (`C:\Users\<seu usuário>\.claude\skills\` no Windows).

---

Segue [@ocarlosveiga](https://www.instagram.com/ocarlosveiga/).

> Conteúdo educacional. Não é recomendação individual de investimento.
