# Retopology

Reconstrua o [sculpt aprovado](sculpting.md) como uma malha editável para texturização, rigging e animação. Siga os três passos de Kenny Praise. **Mostre o resultado de cada passo e aguarde aprovação antes de avançar.** Ao retomar, aproveite decisões e peças já aprovadas.

Preserve o sculpt de alta resolução em uma coleção de referência. Crie a nova malha em outra coleção, no mesmo espaço e escala. Mantenha as câmeras de revisão para comparar silhuetas. Salve uma versão editável a cada revisão.

## 1. Defina a topologia pelo uso

Consulte o destino da personagem, a distância de câmera, as expressões previstas, os movimentos extremos e o orçamento do projeto. Se faltar um limite, proponha uma meta para aprovação e explique em que se baseou.

- **Jogos.** Conte triângulos na malha avaliada com os modificadores previstos para exportação. Distribua o orçamento entre cabeça, corpo, roupa e equipamentos. Concentre geometria na silhueta, nas curvas e nas regiões móveis. Simplifique superfícies planas e deixe detalhes finos de relevo para o futuro bake.
- **Animação com subdivisão.** Priorize quadriláteros com espaçamento gradual. Verifique a forma na malha de controle e no nível de subdivisão pretendido. Acrescente loops de suporte onde uma borda precisa manter o perfil.
- **Em ambos os casos.** Evite n-gons e triângulos irregulares nas regiões de dobra. Use triângulos deliberados em áreas estáveis quando ajudarem a encerrar um fluxo. Afaste polos, vértices onde convergem mais ou menos de quatro arestas, das linhas de compressão.

**Revisão 1** — apresente o destino, o critério de contagem, a distribuição proposta por peça e as regiões que precisam deformar. Valide essas escolhas antes de construir a malha.

## 2. Reconstrua rosto e corpo

1. No Blender, comece com poucos vértices. Use encaixe em faces ou Shrinkwrap sobre a peça correspondente. Isole superfícies próximas para evitar projeções no lado errado, especialmente nos lábios, dedos e orelhas. Use Mirror nas regiões simétricas e confira a solda central.
2. Construa anéis ao redor dos olhos acompanhando as pálpebras e ao redor da boca acompanhando os lábios. Preserve bordas independentes onde as superfícies precisam abrir e fechar. Direcione o fluxo das asas do nariz pela região nasolabial até a bochecha e os cantos da boca.
3. Conecte testa, maçãs, contorno facial, mandíbula e pescoço. Contorne a implantação das orelhas e distribua arestas pela hélice e concha conforme a distância de câmera. Confira o perfil sem a sobreposição do sculpt.
4. Conduza o fluxo do tórax pelo deltoide até o braço e da pelve pela virilha e glúteos até a coxa. Envolva cotovelos, punhos e joelhos com anéis transversais. Reserve geometria dos dois lados da articulação para acomodar compressão e alongamento.
5. Em uma cópia, teste piscar, abrir a boca, elevar o braço e flexionar cotovelo, quadril e joelho. Use poses existentes ou edições temporárias com deformação proporcional. Registre quais testes foram aproximados. Se houver pinçamento, revise a direção e o espaçamento das arestas antes de aumentar a densidade.

**Revisão 2** — mostre frente, perfil e três quartos com e sem wireframe, detalhes dos loops faciais e articulações em repouso e flexão. Compare a silhueta com o sculpt e informe a contagem parcial.

## 3. Reconstrua roupas e acessórios

1. Para peças ajustadas, duplique as faces correspondentes do corpo retopologizado, separe a cópia e adapte decote, punhos, cintura e barras. Preserve o fluxo das articulações e ajuste a folga sobre o corpo. Projete a peça no sculpt da roupa e confira se o ajuste preservou essa folga.
2. Para mantos, saias e mangas soltas, construa painéis seguindo apoios, costuras e direção do caimento. Reserve geometria para dobras grandes e movimento livre. Confira as duas faces das bordas visíveis.
3. Separe placas rígidas das partes flexíveis. Preserve o contorno das placas, os pontos de fixação e o espaço de movimento das tiras. Teste o traje em camadas nas mesmas poses do corpo, incluindo o uso dos acessórios. Localize a primeira camada que atravessa outra e ajuste seu fluxo ou folga.
4. Inspecione normais, vértices duplicados, faces internas acidentais, buracos e bordas não manifold. Diferencie aberturas intencionais de falhas. Para jogos, confira uma cópia triangulada. Para subdivisão, procure ondulações e perda de volume na superfície suavizada.

**Revisão 3** — entregue a cena editável, vistas com e sem as camadas externas, wireframes e contagens finais por peça e total na unidade acordada. Identifique interseções pendentes e movimentos que ainda dependem do rig para validação. Aguarde a aprovação da retopologia. Se o pedido incluir abertura de UVs, siga para [UV Unwrapping](uv-unwrapping.md).
