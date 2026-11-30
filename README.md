# Análise do Mercado de Aluguéis Residenciais em São Luís (MA)
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/macedozz/analise-alugueis-slz/blob/main/desafio02_imoveis_de_imoveis.ipynb)

## Integrantes

- Ana Patrícia Braga Garros
- Samara Santos Viegas
- Luis Carlos Teixeira Macedo

## Descrição do problema

O valor anunciado de um aluguel residencial varia conforme o bairro, a área e o tipo de imóvel. Este projeto analisa anúncios de oito bairros de São Luís (MA) para identificar padrões de preços e investigar se o aluguel médio difere entre imóveis que aceitam pets e imóveis que não aceitam.

A base original contém 328 registros e está em `dados/imoveis_aluguel.csv`. Após a remoção de oito duplicatas, ficaram 320 anúncios.

## Perguntas investigadas

1. **Preços por bairro.** Quais bairros têm os maiores valores medianos de aluguel e de preço por m²? A ordem dos bairros muda entre as duas medidas?
2. **Preços por tipo de imóvel.** Qual tipo de imóvel tem o maior preço mediano por m² entre apartamentos, casas e kitnets?
3. **Aceitação de pets.** O aluguel médio dos anúncios que aceitam pets difere do aluguel médio dos anúncios que não aceitam?

## Principais conclusões

- **Preços por bairro.** Ponta d’Areia liderou no aluguel mensal mediano (R$ 3.185,00) e no preço mediano por m² (R$ 45,59). A ordem mudou em outras posições. O Turu, por exemplo, ultrapassou a Cohab na comparação por m².
- **Preços por tipo de imóvel.** As kitnets tiveram o maior preço mediano por m² (R$ 31,50) e o menor aluguel mensal mediano (R$ 965,00) entre os três tipos analisados.
- **Aceitação de pets.** O teste t de Welch bilateral apresentou valor-p de 0,7447. Ao nível de significância de 5%, a amostra não apresentou evidência de diferença no aluguel médio entre anúncios que aceitam pets e os que não aceitam.
