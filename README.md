# Desafio 02: aluguel de imóveis em São Luís

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU_USUARIO/NOME_DO_REPO/blob/main/analise.ipynb)

**Equipe (Dupla 2):** Felipe Oliveira dos Santos e Maria Eduarda Silva Parente

## Perguntas

1. Quais bairros têm os aluguéis mais caros?
2. Imóveis maiores têm aluguel mais caro?
3. Imóveis mobiliados têm aluguel maior? (teste de hipótese)

## Principais conclusões

- Ponta d'Areia, Calhau e Renascença são os bairros mais caros. Centro, Anil, Turu e Cohab são os mais baratos.
- Imóveis maiores tendem a ter aluguel maior (correlação de 0,62).
- Imóveis mobiliados custam em média R$ 539 a mais (teste t, p = 0,0008), então a diferença provavelmente não é acaso.
- Limitações: são preços anunciados, e a análise mostra relação, não causa.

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
2. Abra o terminal **dentro da pasta do projeto** e instale as bibliotecas:

   ```
   pip install -r requirements.txt
   ```

3. Abra o `analise.ipynb` no VS Code (ou rode `python -m jupyter lab`) e use **Executar Tudo**.

> O notebook precisa estar na mesma pasta que a pasta `dados/`. Se mover o `.ipynb` sozinho, ele não encontra os dados.

### No Google Colab (sem instalar nada)

1. Clique no botão **Abrir no Colab** no topo desta página.
2. No Colab, use **Ambiente de execução → Executar tudo**.

O notebook baixa os dados sozinho deste repositório, então não é preciso enviar nenhum arquivo.
