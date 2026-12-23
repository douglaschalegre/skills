# Sculpting no Blender

Siga a ordem abaixo. **Pare ao final de cada passo, mostre o modelo e aguarde feedback antes de avançar.** Uma revisão pertence ao passo atual. Se ela alterar uma decisão anterior, confira novamente as partes afetadas. Ao retomar, leia a ficha de [Concepts](SKILL.md) ou recupere as escolhas das referências já aprovadas.

## Preparação e revisão

- Confira escala, eixos, unidades e organização do projeto. Trabalhe numa pasta da personagem. Preserve a cena original e salve versões editáveis por passo e revisão. Separe corpo, traje, camadas externas e equipamentos em coleções que possam ser ocultadas.
- Mantenha pose A relaxada quando apropriada, com mãos afastadas do tronco. Prepare câmeras ortográficas fixas de frente, perfil, costas e três quartos. Use luz legível e material neutro. Compare versões com a mesma pose, escala, luz e enquadramento.
- Antes de apresentar, reabra a versão salva, confira as medidas relevantes e inspecione os renders. Mostre a vista geral, o detalhe em discussão e uma comparação com a referência ou versão anterior. Explique o que mudou e o que permaneceu fixo. Pergunte se deve ajustar ou avançar.
- Distingua diagnóstico visual de medição da malha. Se só tiver imagens, indique quais verificações dependem da cena. Não apresente ilustrações como renders do arquivo.

## 1. Blockout

1. Construa crânio, mandíbula, caixa torácica, pelve e membros com massas simples em baixa resolução. Marque eixo, articulações, linha de ação e apoio. Acerte largura e altura pela frente, profundidade pelo perfil e sobreposição em três quartos.
2. Bloqueie também tudo que muda a leitura externa — cabelo em massa, capuz, máscara, gola, manto, placas, cintos, bainha e arma conforme o design. Defina cobertura, espessura, pontos de suporte e folgas. Deixe costuras, relevos e dobras pequenas para o passo 4.
3. Confira o corpo isolado e vestido. Uma máscara que cobre nariz, boca e pescoço deve preservar a projeção do queixo. Um manto que envolve os braços precisa mostrar de onde o tecido vem e onde termina. Uma bainha precisa de um apoio visível já nesta fase.
4. Para metas numéricas, defina os marcos e meça em coordenadas globais. Para comparar quadril e ombros, exclua braços e traje, procure a maior largura na faixa de cada região e calcule `100 × (largura do quadril / largura dos ombros − 1)`. Uma seção isolada pode esconder um máximo alguns centímetros abaixo. Se o pedido for mudar só o quadril, mantenha os ombros e confira a roupa separadamente.

**Revisão 1** — apresente corpo e traje lado a lado. Valide proporção, silhueta, espaços negativos, cobertura e posição dos equipamentos. Aguarde aprovação.

## 2. Sculpt do rosto

Oculte o que cobre a cabeça. Preserve a posição e a escala aprovadas. Adapte a sequência de Jim Morren fornecida como referência técnica ao estilo da personagem.

1. **Crânio e pescoço.** Parta da massa existente ou de uma esfera UV. Ative simetria X quando aplicável. Com Grab, ajuste testa, caixa craniana, occipital e mandíbula de frente e de perfil. Para extrair o pescoço, masque a base, inverta a máscara e puxe a área livre para baixo.
2. **Marcos.** Salve uma cópia antes do Voxel Remesh. Escolha o voxel pela escala da cabeça e confira a silhueta após suavizar. Com Crease e Grab, marque órbitas, sobrancelhas, nariz, boca e linha mandibular. Ajuste largura do queixo, posição das orelhas e perfil nasal.
3. **Planos.** Construa têmporas, maçãs, bochechas, masseter, ponte nasal, região nasolabial e volume da boca. Confira a transição da sobrancelha à têmpora. Para retratos em perspectiva, recue a câmera e reenquadre com uma lente longa, por exemplo 95 mm.
4. **Feições.** Aumente a resolução quando a forma exigir. Assente os globos nas órbitas e envolva-os com pálpebras. Modele asas e narinas, projeção e contato dos lábios. Use Clay Strips para massa, Flatten ou Scrape para planos e Crease para separações. Reavalie a expressão à distância antes de detalhar.
5. **Orelhas e conexão.** Confira frente, lado e costas. Construa hélice, anti-hélice bifurcada, concha e lóbulo. Integre a base do crânio ao pescoço, clavículas, esternocleidomastoideos e trapézios com definição adequada à referência.
6. Reative máscara e capuz. Se o queixo parecer estranho, compare primeiro o perfil descoberto com a referência e depois a distância do tecido à mandíbula. Corrija a camada responsável.

**Revisão 2** — mostre rosto descoberto de frente, perfil e três quartos, uma vista com cobertura e a cabeça no corpo. Valide identidade, expressão, mandíbula e encaixe cervical. Aguarde aprovação.

## 3. Sculpt do corpo

1. Use referências de observação com pose e tipo físico comparáveis. Preserve a cabeça aprovada. Confira inclinação da caixa torácica e da pelve, curva da coluna, apoio e transição do pescoço aos ombros.
2. Compare a distância do queixo à fúrcula esternal e da base do crânio aos ombros em vistas equivalentes. Se o pescoço parecer longo, isole o efeito de cabeça elevada, trapézio baixo e gola. Verifique novamente com o traje.
3. Modele costelas, oblíquos e transição abdominal para a pelve. Separe definição de volume e profundidade de sulcos. Para um abdômen sutil, privilegie mudanças largas de plano e evite marcar cada segmento.
4. Confira glúteos e sua transição à coxa de costas e em três quartos. Modele quadríceps, posteriores, joelhos, panturrilhas e tornozelos. Nos braços, siga deltoide, bíceps, tríceps, cotovelo e afunilamento do antebraço. Resolva palmas, dedos e pés conforme a escala de uso.
5. Reative o blockout do traje. Reassente as peças afetadas e confira se a roupa altera a silhueta aprovada. Se surgir um problema de suporte ou continuidade, resolva a construção antes das dobras.

**Revisão 3** — apresente corpo isolado e vestido nas mesmas vistas, com detalhes das regiões revistas. Valide anatomia, intensidade da definição e proporções. Aguarde aprovação.

## 4. Sculpt das roupas e acessórios

1. **Camadas e suporte.** Trabalhe de dentro para fora. Identifique apoios, bordas livres, costuras e contatos. Percorra cada painel da origem à barra nas vistas frontal, lateral e traseira. Se o manto for uma peça única, faça a superfície continuar do ombro sobre o braço até as costas. Elimine degraus e abas sem origem.
2. **Equipamento.** Monte primeiro o suporte. Para uma katana, passe a bainha (saya) pelo obi e confira a amarração do sageo conforme a referência. Verifique a trajetória de saque e a folga para mão, cotovelo e tecido. Ao inclinar a bainha para liberar o manto, preserve o encaixe no cinto e confira a ponta atrás do corpo.
3. **Caimento.** Defina gravidade, apoios e direção de tração. Trace dobras longas sob tensão entre apoios e dobras curtas de compressão onde o tecido acumula ou dobra. Varie amplitude, espaçamento e término. Deixe áreas lisas. Confira se a espessura e a rigidez explicam o tamanho das dobras.
4. **Máscara e gola.** Ajuste o tecido sobre ponte nasal, maçãs e queixo, com folga sobre os lábios. Se parecer um sorriso, examine o arco da borda e os sulcos simétricos. Se flutuar, ajuste o perfil e os contatos antes de adicionar vincos. Confira a continuidade até o pescoço.
5. **Armadura.** Compare recorte, sobreposição e direção das placas com a referência. Ajuste peitoral e braços ao corpo aprovado. Se o braço engrossar demais, examine manga, espaço livre e espessura de cada camada antes de alterar a anatomia. Preserve folga para flexão e confira tiras e fechos.
6. **Acabamento.** Inspecione em rotação com luz rasante. Corrija interseções, peças suspensas, marcas de pincel e perda de volume. Acrescente detalhes legíveis na distância de uso.

**Revisão 4** — renderize uma volta completa em oito ângulos de 45°, na mesma escala. Se uma camada externa esconder o trabalho, faça outra prancha sem ela. Confira a montagem final nas bordas, incluindo pés, capuz e extremidades das armas. Entregue a cena editável e as pranchas da mesma versão. Aguarde a aprovação do sculpt. Se o pedido incluir retopologia, siga para [Retopology](retopology.md).
