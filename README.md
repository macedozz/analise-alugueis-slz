# Análise do Mercado de Aluguéis Residenciais em São Luís (MA)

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

**Aceitação de pets.** Os 128 anúncios que aceitam pets tiveram aluguel médio de R$ 2.118,83, enquanto os 192 que não aceitam tiveram média de R$ 2.075,36. O teste t de Welch bilateral apresentou valor-p de 0,7447. Ao nível de significância de 5%, não encontramos evidência estatística de diferença entre as médias dos dois grupos. A comparação usa preços anunciados e não ajusta por bairro, metragem ou tipo de imóvel.
