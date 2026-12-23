# Rigging

Monte uma armature no Blender para posar a personagem e controlar como a malha se deforma. **Mostre o resultado de cada passo e aguarde aprovação antes de avançar.** Ao retomar um rig existente, preserve o trabalho aprovado e comece pelo problema observado.

Salve uma cópia editável. Confira a [malha final](retopology.md), a pose de repouso, a escala e os movimentos necessários. Identifique peças flexíveis, acessórios rígidos e elementos já vinculados. Se houver um esqueleto exigido pelo projeto, preserve sua hierarquia e os nomes dos ossos.

## 1. Posicione os ossos e gere o rig

1. Para um rig novo, confira se o Rigify está disponível e habilitado. Escolha um metarig compatível com a anatomia. Se o complemento estiver indisponível, informe a limitação e use uma armature manual quando o projeto permitir.
2. Em Edit Mode, ajuste o metarig de frente e de perfil. Posicione os pivôs no centro das articulações. Confira coluna, pescoço, mandíbula, ombros, cotovelos, punhos, quadris, joelhos e tornozelos. Preserve uma leve flexão na direção esperada para cotovelos e joelhos quando usar IK.
3. Confira a hierarquia pai-filho. Ao mover um ombro, o braço deve acompanhá-lo. Use conexão direta quando a cabeça do osso filho coincidir com a ponta do pai. Mantenha o deslocamento quando os pivôs precisarem ficar separados. Confira os eixos locais e o sentido de dobra dos dois lados.
4. No Rigify, ajuste as cadeias extras no metarig e use **Generate Rig**. Preserve o metarig para futuras revisões. Em Pose Mode, mova os controles do rig gerado e confira a resposta dos ossos de deformação antes de vincular a malha.

**Revisão 1** — mostre a armature sobre o corpo de frente e de perfil e uma pose de teste do esqueleto. Valide pivôs, hierarquia e controles. A malha ainda pode permanecer em repouso.

## 2. Vincule a malha e atribua os pesos

1. Volte à pose de repouso. Para uma malha sem vínculo, selecione a malha e depois o rig gerado como objeto ativo. Use **Armature Deform → With Automatic Weights**. O Rigify gera o rig e esta operação do Blender calcula os pesos iniciais.
2. Confira se o modificador Armature aponta para o rig gerado e se os grupos de vértices correspondem aos ossos de deformação. Evite vincular a malha ao metarig ou aplicar o mesmo movimento duas vezes. Se o cálculo automático falhar, examine a região afetada e atribua pesos manualmente onde necessário.
3. Para roupas ajustadas, transfira pesos do corpo por proximidade de superfície quando apropriado. Confira se uma manga recebeu influência do tronco ou se uma perna afeta a outra. Para peças rígidas, use parentesco com um osso ou peso integral em um único grupo. Preserve a fixação do [cabelo](hair-grooming.md) ao couro cabeludo.
4. Faça movimentos isolados nos controles. Procure vértices imóveis em regiões móveis, peças que se soltam e deslocamentos inesperados em áreas distantes.

**Revisão 2** — compare repouso e pose com o corpo isolado e com o traje. Identifique quais peças seguem corretamente o esqueleto e marque as regiões que precisam de pintura.

## 3. Corrija os pesos e valide as poses

1. Em **Weight Paint**, selecione o grupo do osso de deformação correspondente à área em teste. Na escala padrão, azul representa peso 0 e vermelho representa peso 1 (100%). As cores intermediárias mostram influência parcial. Inspecione também os grupos vizinhos para entender a combinação dos pesos.
2. Mantenha a articulação flexionada enquanto ajusta a transição. Remova influências indevidas, adicione suporte onde houver perda de volume e suavize gradualmente. Normalize os pesos dos grupos de deformação, respeitando grupos bloqueados. Confira novamente a pose oposta e o repouso.
3. Se a articulação girar fora do centro, revise o pivô antes de continuar pintando. Se faltarem arestas para acomodar a dobra, registre o problema de topologia e avalie o impacto sobre UVs e pesos antes de editar a malha.
4. Teste elevação dos braços, flexão dos cotovelos, rotação dos punhos, torção do tronco, agachamento e giro da cabeça conforme a anatomia. Inclua uma ação característica da personagem, como sacar uma arma. Verifique o trajeto entre poses, com atenção a interseções, deslizamento de acessórios e perda de volume.

**Revisão 3** — apresente o mapa de pesos do grupo corrigido e a mesma pose antes e depois. Mostre a personagem completa nas poses representativas. Salve os testes separadamente da pose neutra e reabra a cena para conferir os vínculos. Entregue o arquivo editável, identifique o rig que deve ser usado para posar e registre movimentos testados e limitações restantes. Aguarde aprovação das poses antes de preparar uma exportação solicitada.

## Entrega para jogos

1. Preserve a cena de autoria com metarig, controles e restrições. Prepare uma cópia para exportação. Confira o esqueleto exigido pelo motor, a raiz, a pose de repouso, os eixos e a escala. Inclua ossos de deformação e os ancestrais, pontos de fixação ou ossos auxiliares exigidos pelo destino. Exclua controles de autoria que não participam da entrega.
2. Confira os parentes após filtrar ossos. Se houver animação solicitada, grave o movimento avaliado nos ossos exportados antes de remover dependências de IK ou restrições. Confira a trajetória da raiz e a duração dos clipes.
3. Encontre vértices sem peso e influências acima do limite do projeto. Reduza as menores quando necessário, normalize novamente e repita as poses críticas. Confira corpo, traje, cards e acessórios rígidos.
4. Importe o arquivo no motor de destino quando disponível. Compare repouso, escala, orientação, flexão e movimento da raiz com a cena original. Se só puder reimportar em uma cena limpa do Blender, registre que a compatibilidade com o motor continua pendente.

**Revisão de exportação** — mostre a hierarquia entregue e a mesma pose na origem e no destino testado. Informe o limite de influências aplicado e quaisquer divergências. Aguarde aprovação final.
