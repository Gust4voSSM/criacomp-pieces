# Cores procedurais de um planeta a partir das fotos da NASA

Paleta e ruído de cor para o planeta de um jogo, tirados de duas fotos de Mercúrio da sonda MESSENGER (NASA): a foto em cor realçada (MDIS) foi segmentada em 32 cores, separada em dois canais por PCA e usada como modelo para um ruído de dois canais compartilhado por todas as paletas.

## Evidências

| Arquivo | Conteúdo |
| --- | --- |
| [1-foto-mdis-cor-realcada.webp](evidencias/1-foto-mdis-cor-realcada.webp) | Foto da MESSENGER em cor realçada (MDIS) |
| [2-mdis-segmentada-32-cores.png](evidencias/2-mdis-segmentada-32-cores.png) | A mesma foto segmentada em 32 cores, com contraste ×1,2 e saturação ×1,4 |
| [3-dois-canais-pca-e-ruido.png](evidencias/3-dois-canais-pca-e-ruido.png) | Os dois canais de cada foto separados por PCA, a reconstrução e o ruído gerado pelo modelo |
| [4-foto-virs.webp](evidencias/4-foto-virs.webp) | Foto da MESSENGER em componentes principais (VIRS) |
| [5-ruido-compartilhado.png](evidencias/5-ruido-compartilhado.png) | Um ruído de dois canais pintado com as cores da MDIS, o mesmo ruído com as cores da VIRS e, à direita, o ruído gerado com a estrutura da própria VIRS |
| [6-ruido-duas-paletas-regressao.png](evidencias/6-ruido-duas-paletas-regressao.png) | Duas sementes do mesmo ruído no tamanho dos blocos: paleta MDIS (rotulada AREIA, nome antigo), VIRS antes e VIRS refeita a partir dos canais da MDIS |

As fotos 1 e 4 são imagens públicas da NASA/JHUAPL/Carnegie Institution of Washington.
