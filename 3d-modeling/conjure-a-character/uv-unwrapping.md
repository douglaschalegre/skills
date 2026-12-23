# UV Unwrapping

Abra a superfície da [malha retopologizada](retopology.md) em ilhas 2D para receber pintura e projeções. Siga os três passos de Kenny Praise. **Apresente cada revisão e aguarde aprovação antes de avançar.** Ao retomar, preserve as decisões já aprovadas.

## 1. Planeje a abertura

Imagine uma camisa voltando aos moldes de tecido plano. As costuras indicam onde separar os painéis. No Blender, as seams permitem separar as coordenadas UV ao abrir a malha sem cortar a geometria 3D.

1. Confira a versão aprovada, a escala dos objetos e os mapas UV existentes. Salve uma cópia editável e preserve os mapas em uso. Trabalhe na malha destinada à texturização.
2. Identifique quais peças compartilham textura, a resolução prevista e o espaço UV usado pelo projeto. Localize áreas que exigem continuidade, como o rosto, uma tatuagem ou um bordado.
3. Desenhe sobre as vistas do modelo os cortes propostos. Para cada superfície curva, identifique por onde ela pode abrir. Equilibre a redução de distorção com a quantidade de emendas que atravessam a pintura.

**Revisão 1** — mostre o plano de cortes de frente e de costas. Destaque onde uma costura real da roupa pode servir como limite de ilha e onde a pintura deve permanecer contínua.

## 2. Marque as costuras na malha

No Edit Mode, selecione arestas em loops ou caminhos contínuos e use **Edge → Mark Seam**. Para reposicionar um corte, selecione o trecho anterior e use **Clear Seam**. Adapte estes pontos de partida à personagem.

- **Cabeça** — preserve o centro do rosto. Experimente abrir pela nuca até o couro cabeludo e contornar a base das orelhas. Confira a transição sob o queixo.
- **Corpo** — abra braços e pernas pelas faces internas. Em uma manga tubular, conecte a abertura do punho à cava. Um anel ao redor do punho sozinho mantém o tubo fechado.
- **Roupas e acessórios** — siga as costuras dos painéis. Abra cintos e tiras pelo lado oculto. Em placas, considere separar frente, laterais e verso nas mudanças de plano.

Isole cada peça e confira se os caminhos chegam aos limites planejados. Com a seleção vinculada delimitada por seams, verifique quais faces ficarão juntas. Procure cortes interrompidos, fragmentos minúsculos e painéis ainda conectados por uma face.

**Revisão 2** — mostre as seams sobre a malha, incluindo vistas das regiões ocultas e detalhes dos cortes próximos ao rosto e aos motivos gráficos. Valide os limites das ilhas antes de abrir.

## 3. Abra as ilhas e verifique a distorção

1. Confirme o mapa UV ativo, selecione as faces e execute **U → Unwrap**. Inspecione as ilhas no UV Editor. Para superfícies orgânicas, comece com Angle Based. Compare com Conformal em peças rígidas se a forma ficar distorcida.
2. Crie uma imagem **UV Grid** no Blender e aplique-a temporariamente ao modelo usando o mapa em revisão. Examine frente, perfil, costas e detalhes com a câmera voltada de frente para cada região para distinguir perspectiva de distorção.
3. Leia a grade. Retângulos alongados indicam estiramento local. Linhas inclinadas ou curvas em uma superfície plana sugerem cisalhamento. Quadrados regulares de tamanhos diferentes entre peças indicam diferenças de densidade de texels. Confira também a visualização de distorção por ângulo e área no UV Editor.
4. Se a grade deformar, revise primeiro a posição e a extensão das seams. Reabra a região, use **Minimize Stretch** para ajustes locais e compare com a mesma vista anterior. Se mudar um corte aprovado, mostre a alteração na revisão.
5. Use **Average Islands Scale** nas ilhas que devem compartilhar densidade. Preserve prioridades aprovadas, como maior resolução no rosto. Agrupe as peças que usam a mesma textura e execute **Pack Islands** com margem compatível com a resolução e os mipmaps previstos.
6. Confira os limites do espaço UV e use **Select Overlap** para localizar sobreposições. Mantenha apenas as intencionais e compatíveis com a pintura e o bake previstos. Repita a inspeção da grade após o empacotamento.

**Revisão 3** — apresente o layout por conjunto de texturas e as vistas do modelo com a grade, incluindo detalhes das regiões corrigidas. Registre diferenças de densidade, sobreposições intencionais e distorções restantes. Restaure os materiais originais, salve a cena com o mapa UV correto e aguarde a aprovação final. Se o pedido incluir cabelo, siga para [Hair Grooming](hair-grooming.md) após a aprovação. Para materiais sem uma etapa de cabelo, siga para [Shading & Texturing](shading-texturing.md).
