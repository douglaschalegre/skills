# Shading & Texturing

Crie a aparência dos materiais e valide o resultado no destino solicitado. **Mostre cada revisão e aguarde aprovação antes de avançar.** Preserve a cena com os materiais editáveis e trabalhe em cópias para bake e exportação.

## 1. Defina a aparência e os mapas

Separe pele, tecido, metal, cabelo e demais superfícies conforme o concept. Compare cor, tamanho dos detalhes e resposta à luz sob iluminação neutra e lateral. Verifique a escala das [UVs](uv-unwrapping.md) e a continuidade de padrões nas costuras.

- Para render offline no Blender, preserve os nós procedurais compatíveis com o renderizador. Faça bake quando a entrega exigir imagens.
- Para jogos, consulte um material do projeto. Registre resolução, canais, convenção do normal map, transparência e empacotamento. Identifique quais efeitos procedurais precisam virar imagens. Reserve efeitos dependentes da câmera ou da iluminação para o shader do motor.

**Revisão 1** — mostre as superfícies sob as duas luzes e liste os mapas ou parâmetros necessários por material.

## 2. Produza e confira as texturas

Se a entrega for exclusivamente procedural, confira os materiais em render final e passe à revisão deste passo. Para mapas de imagem, use o fluxo abaixo.

1. Confira o mapa UV ativo, a margem entre ilhas e as sobreposições. Para transferir detalhes do sculpt, alinhe origem e destino, selecione a alta resolução primeiro e deixe a malha final ativa. Use Selected to Active e ajuste a projeção ou cage para evitar capturar peças vizinhas.
2. No Cycles, crie uma imagem de destino por saída e selecione o nó Image Texture correspondente em cada material de destino. Para Base Color sem luz ou sombras, direcione temporariamente a cor para Emission e use o bake Emit. Para Roughness, use o passe próprio. Para normais, use Normal em espaço tangente com a triangulação prevista para o destino.
3. Salve as imagens em disco. Leia Base Color em sRGB e dados como Roughness, Metallic e Normal como Non-Color. Conecte as normais por um nó Normal Map. Confira a convenção do canal verde antes de qualquer inversão. Empacote canais conforme o contrato do motor.
4. Para [hair cards](hair-grooming.md), confira cor e opacidade do atlas sobre fundos claros e escuros. Estenda a cor além da borda visível sem engrossar a máscara alfa. Verifique halos e perda de pontas à distância.

**Revisão 2** — mostre os mapas e compare o material reconstruído com o original na mesma pose e luz. Inspecione costuras, manchas de projeção e relevos invertidos.

## 3. Valide no destino

Reabra a cena para detectar imagens ausentes. Para jogos, monte o material no motor quando disponível e confira importação de cor, canais, normais, transparência e mipmaps na distância de uso. Se o teste ocorrer apenas no Blender, identifique a validação no motor como pendente.

**Revisão 3** — entregue a cena editável, os mapas produzidos e a correspondência entre arquivos, canais e entradas do material. Mostre as vistas testadas e registre as diferenças restantes. Após aprovação, siga para [Rigging](rigging.md) se solicitado.
