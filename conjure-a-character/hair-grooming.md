# Hair Grooming

Planeje o penteado pelas referências e escolha a representação pelo destino. **Apresente cada revisão e aguarde aprovação antes de avançar.** Ao retomar, preserve as guias e decisões aprovadas. Compare as versões nas mesmas vistas, com enquadramento e iluminação constantes.

## Preparação — leia o penteado

- Alinhe referências de frente, perfil e costas. Compare a linha de implantação, o volume no topo e na nuca, a distância às orelhas e o comprimento das pontas. Se faltar uma vista, indique o que precisou inferir.
- Desenhe setas da raiz à ponta. Marque risca, redemoinhos, mudanças de direção e pontos de amarração. Separe franja, laterais, nuca ou rabo de cavalo quando tiverem fluxos independentes. Identifique onde as seções se misturam e onde precisam manter uma divisão visível.
- Observe se os fios são lisos, ondulados, cacheados ou crespos. Estime a distância entre ondas, o diâmetro dos cachos, a compactação e a variação entre regiões. Defina quais curvas determinam a silhueta e quais detalhes só aparecem de perto.
- Confira a superfície do couro cabeludo e o mapa de [UVs](uv-unwrapping.md) usado para fixar as raízes. Se o sculpt tiver um bloco de cabelo, mantenha-o como referência de volume e oculte-o para avaliar a cobertura real.

Mostre o mapa de fluxo nas três vistas. Valide as seções e a textura com o usuário antes de criar as guias, salvo se essas escolhas já estiverem aprovadas.

## Escolha a representação

- **Render offline ou fonte para bake** — use os quatro passos de fios abaixo. Para gerar um atlas, prepare mechas representativas de larguras e pontas variadas sobre fundo transparente. Preserve as curvas na cena de autoria.
- **Jogo com hair cards** — use o atlas aprovado ou gere um a partir das mechas. Siga o fluxo para jogos abaixo. Só produza um groom completo se ele contribuir para a entrega.
- **Jogo com cabelo em malha** — use volumes simplificados quando o estilo favorecer massas sólidas ou o custo de transparência for alto. Use fios diretamente no jogo apenas quando o motor e o orçamento suportarem essa solução.

## Fluxo para jogos

1. Bloqueie o volume principal na malha de destino. Para cards, disponha faixas curvas da raiz às pontas em camadas. Para cabelo sólido, separe as massas pelas grandes mudanças de direção. **Mostre a silhueta nas três vistas e aguarde aprovação.**
2. Ajuste as UVs dos cards às mechas do atlas, verificando raiz, ponta e opacidade. Cubra falhas internas antes de adicionar fios soltos no contorno. Na malha sólida, concentre arestas nas curvas e confira as UVs com uma grade. **Mostre a malha, as UVs e a cobertura em rotação e aguarde aprovação.**
3. Confira a distância de jogo e as vistas rasantes. Procure planos visíveis de lado, falhas de ordenação, excesso de camadas transparentes e cintilação nas pontas. Compare triângulos e materiais com o orçamento. **Apresente a versão de jogo para aprovação** e siga para [Shading & Texturing](shading-texturing.md) se solicitado. Repita a inspeção no motor com o material final.

## 1. Crie os fios-guia

1. Crie curvas de cabelo vinculadas à superfície do couro cabeludo. Delimite as áreas de crescimento e organize separadamente as seções que precisam de controles independentes.
2. Distribua primeiro as guias que definem o contorno, a risca e as mudanças de direção. Penteie da raiz à ponta, ajustando inclinação de saída, curvatura e comprimento. Modele nas guias as ondas e curvas que afetam o volume principal.
3. Acrescente uma guia onde as vizinhas não conseguem descrever uma mudança de fluxo. Remova guias redundantes se várias precisarem sempre do mesmo ajuste. Confira se as raízes tocam a superfície e se os fios respeitam o rosto, as orelhas e os acessórios.

**Revisão 1** — mostre apenas as guias de frente, perfil e costas, com as seções distinguíveis. Compare o contorno e a direção das raízes com o mapa aprovado.

## 2. Interpole os fios

1. Preserve as guias editáveis. Em Geometry Nodes, use Interpolate Hair Curves ou a operação equivalente disponível na cena. Comece com densidade reduzida para visualizar o efeito de cada ajuste.
2. Restrinja a interpolação por seção ou máscara de crescimento. Se fios atravessarem a risca ou ligarem a franja à nuca, isole os grupos de guias antes de aumentar a densidade.
3. Inspecione a cobertura em densidade de render. Se houver uma falha, verifique a máscara e a distribuição de raízes. Se a direção estiver errada, corrija as guias. Ajuste a densidade apenas onde o fluxo já estiver correto.

**Revisão 2** — compare guias e fios interpolados nas mesmas vistas. Mostre detalhes da risca, das têmporas e da nuca. Confirme a cobertura com o bloco de cabelo oculto.

## 3. Forme as mechas

Agrupe os fios interpolados com Clump Hair Curves ou controle equivalente. Trabalhe primeiro as mechas maiores que definem o ritmo do penteado. Depois, subdivida algumas delas em grupos menores conforme a referência.

Varie a força de agrupamento ao longo do fio. Preserve a distribuição das raízes e controle quanto as pontas convergem. Se surgirem pontas rígidas ou mechas igualmente espaçadas, reduza a força local e varie o tamanho dos grupos. Em cabelos cacheados ou crespos, confira se o agrupamento preserva o diâmetro dos cachos e o volume externo.

**Revisão 3** — mostre antes e depois do agrupamento, com uma aproximação das pontas. Confira se as mechas continuam legíveis na distância de uso e se a divisão entre seções permanece natural.

## 4. Adicione variação e frizz

Aplique ruído ou frizz depois do agrupamento, em uma camada que possa ser desligada. Comece com amplitude baixa. Varie a frequência conforme a textura observada e reduza o efeito junto às raízes para manter a implantação. Se a referência pedir fios soltos, concentre-os nas regiões em que aparecem.

Alterne o efeito ligado e desligado. Se a silhueta inflar, a risca desaparecer ou os cachos perderem definição, reduza a amplitude ou restrinja a área de influência. Corrija falhas de fluxo nas guias e de cobertura na interpolação.

**Revisão 4** — apresente frente, perfil, costas e detalhes da implantação e das pontas na densidade final. Confira o cabelo com os acessórios da personagem. Entregue a cena editável com guias, interpolação, mechas e variação ajustáveis. Registre eventuais interseções ou limitações de visualização e aguarde a aprovação final. Para cards, retome o fluxo para jogos com as mechas aprovadas. Para materiais, siga para [Shading & Texturing](shading-texturing.md).
