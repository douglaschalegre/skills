---
name: seal-the-changes
description: Use quando o usuário pedir para commitar, separar alterações em commits por responsabilidade ou fechar o trabalho com Conventional Commits bem explicados. Escrever ou revisar mensagens não autoriza criar commits.
---

# Selar as alterações

Crie commits locais que contem a história das mudanças por responsabilidade. Quando o usuário pedir para commitar, faça os commits de fato, não entregue só uma lista de sugestões.

1. Confirme o repositório, a branch e o escopo pedido. Compare `git status --short`, `git diff`, `git diff --cached` e o histórico recente. Inspecione também o conteúdo dos arquivos novos antes de incluí-los.
2. Respeite o que o usuário autorizou. “Tudo que está unstaged” inclui as partes ainda não staged dos arquivos modificados e os arquivos novos não ignorados que pertençam ao trabalho. Não inclua alterações que já estavam no stage, nem force a inclusão de ignorados, segredos ou artefatos locais alheios. Se o pedido for genérico e houver mudanças de outros trabalhos, não presuma que são do mesmo pacote. Se não der para isolar o escopo sem mexer no stage do usuário ou absorver trabalho alheio, explique o conflito antes de tocar nesse conteúdo.
3. Separe por responsabilidade, não por pasta ou extensão. Agrupe implementação e testes que validam a mesma mudança; separe regras de agente, correções independentes e outras entregas com propósito próprio. Ordene dependências para que cada commit faça sentido isoladamente. Quando o mesmo arquivo participar de dois grupos, selecione os trechos de cada um.
4. Prepare um grupo por vez e confira o diff exato que será commitado. Não use `git add -A` ou `git commit -a` como atalho. Rode as verificações pertinentes ao escopo e respeite os hooks. Se um teste ou hook falhar, não burle a verificação nem apresente o resultado como aprovado.
5. Use Conventional Commits: `tipo(escopo): resumo`, com escopo quando útil, tipo fiel à intenção e título específico em português do Brasil, salvo outra convenção do repositório ou pedido do usuário. Acrescente um corpo separado por linha em branco que explique o que mudou e por quê quando isso não couber no título. Destaque efeitos de comportamento, compatibilidade e decisões que o diff não explica sozinho. Siga a convenção do repositório para tickets e sinalize mudanças incompatíveis com `!` ou `BREAKING CHANGE:` quando aplicável.
6. Verifique os commits criados e o estado final do Git. Informe os hashes curtos, os assuntos, os testes executados e o que ficou de fora, se houver. Se não houver mudanças elegíveis, diga isso sem criar commit vazio. Não faça push, abra PR, publique ou reescreva o histórico sem pedido separado.

Exemplos de grupos distintos: `docs(agents): documenta o padrão de schemas aninhados` e `feat(graph): preserva nós não alterados na edição do grafo`. No corpo do segundo, explique por que atualizar só o que mudou (por exemplo, preservar IDs e evitar regravar nós intactos).
