# Pipeline de ETL com Consumo de API REST e IA Generativa

Pipeline **ETL (Extract, Transform, Load)** desenvolvido em Python para extrair dados de endereços a partir de CEPs, enriquecer as informações com descrições imobiliárias geradas por LLM (**Google Gemini** via **LangChain**) e persistir o resultado final em arquivos estruturados.

## Fluxo do Pipeline

1. **Extract:** lê uma lista de CEPs a partir de um arquivo CSV (`pandas`) e consulta a API REST pública do **ViaCEP** (`requests`) para obter logradouro, bairro, cidade e UF.
2. **Transform:** envia o contexto geográfico completo (bairro, cidade e estado) ao modelo `gemini-2.5-flash` via LangChain para gerar uma apresentação imobiliária curta e contextualizada para cada localidade.
3. **Load:** exporta os dados enriquecidos em dois formatos prontos para consumo: `ceps_enriquecidos.json` e `ceps_enriquecidos.csv`.

## Tecnologias Utilizadas

- Python 3
- Pandas & Requests
- API REST ViaCEP
- LangChain (`langchain-google-genai`)
- Google Gemini (`gemini-2.5-flash`)

## Como Executar

1. Abra o notebook no **Google Colab**.
2. Adicione sua chave de API nos *Secrets* do Colab como `Gemini_ETL`.
3. Disponibilize o arquivo `CEP.csv` com a coluna `CEP` no caminho configurado.
4. Execute as células sequencialmente para gerar os arquivos de saída.