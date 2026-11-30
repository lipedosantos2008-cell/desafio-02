# Desafio 02: aluguel de imóveis em São Luís

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU_USUARIO/NOME_DO_REPO/blob/main/analise.ipynb)

**Equipe (Dupla 2):** Felipe Oliveira dos Santos e Maria Eduarda Silva Parente

## Perguntas

1. Quais bairros têm os aluguéis mais caros?
2. Área e número de quartos explicam o aluguel?
3. Imóveis mobiliados têm aluguel maior? (teste de hipótese)
4. Imóveis que aceitam pet têm aluguel diferente? (teste de hipótese)

## Principais conclusões

- Ponta d'Areia, Calhau e Renascença são os bairros mais caros (medianas de R$ 3.185, R$ 3.095 e R$ 2.760). Centro, Anil, Turu e Cohab são os mais baratos.
- A área tem correlação moderada-forte com o aluguel (0,62); com os quartos, 0,49.
- Mobiliados custam em média R$ 2.480 contra R$ 1.941 dos não mobiliados (teste t de Welch, p = 0,0008). Rejeitamos H0, e a diferença aparece em todos os tipos de imóvel.
- Aceitar pet não mudou o aluguel: R$ 2.119 contra R$ 2.075 (p = 0,74). Não rejeitamos H0.
- Limitações: são preços anunciados, e a análise mostra associação, não causa.

## Arquivos

- `analise.ipynb`: notebook com a análise completa
- `dados/imoveis_aluguel.csv`: base original, sem alterações
- `dados/imoveis_aluguel_tratado.csv`: base depois da limpeza
- `requirements.txt`: bibliotecas necessárias para rodar o notebook

## Como rodar

### Só para ver

Clique em `analise.ipynb` aqui no GitHub. O notebook aparece com todas as tabelas e gráficos, sem instalar nada.

### No seu computador

Você precisa do [Python](https://www.python.org/downloads/) 3.10 ou mais novo.

1. Baixe o repositório: botão **Code → Download ZIP** (e descompacte).
2. Abra o terminal dentro da pasta do projeto e instale as bibliotecas:
   ```
   pip install -r requirements.txt
   ```
3. Abra o `analise.ipynb` no VS Code (ou rode `python -m jupyter lab`) e use **Run All**.

> O notebook precisa estar na mesma pasta que a pasta `dados/`. Se mover o `.ipynb` sozinho, ele não encontra os dados.

### No Google Colab

1. Clique no botão **Abrir no Colab** no topo desta página.
2. Use **Ambiente de execução → Executar tudo**. O notebook baixa a base sozinho deste repositório.
