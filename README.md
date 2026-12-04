# Curso ProKnow-C com Python

Material do curso **Revisão de Literatura com ProKnow-C e Python** (4 horas), ministrado por Julia Alves.

## Objetivo

Ensinar pesquisadores e estudantes a montar, passo a passo, o portfólio bibliográfico de uma revisão de literatura com o **ProKnow-C** (Knowledge Development Process – Constructivist), um método estruturado e fácil de justificar.

O curso **não ensina programação**. As etapas repetitivas (juntar exportações de bases diferentes, remover duplicados, consultar citações, gerar gráficos e o fluxograma PRISMA) são feitas por notebooks prontos no Google Colab: o participante só preenche formulários e clica para executar. As decisões de alinhamento ao tema continuam com o pesquisador, como pede o método.

Ao final, o participante consegue:

- definir eixos e palavras-chave e montar a string de busca;
- buscar e exportar artigos na Scopus e na IEEE Xplore (via Portal de Periódicos CAPES);
- padronizar e juntar as exportações das duas bases e remover os duplicados;
- filtrar o portfólio por alinhamento ao tema e por reconhecimento científico (citações);
- gerar a análise bibliométrica e o fluxograma no padrão PRISMA 2020;
- reaplicar os notebooks ao próprio tema de pesquisa depois do curso.

O tema usado na prática é **curtailment de energia eólica e solar**. O repositório traz os CSVs exportados pela instrutora, para quem não conseguir acessar as bases durante a aula.

## Notebooks

Abra cada notebook no Colab pelo link, rode a célula **Preparação** e siga de cima para baixo. Cada notebook funciona sozinho: dá para começar com o exemplo do curso ou com os seus próprios arquivos.

| # | Notebook | O que faz | Abrir |
|---|---|---|---|
| 1 | [01_string_de_busca](notebooks/01_string_de_busca.ipynb) | Monta a string de busca a partir dos eixos e palavras-chave, na sintaxe de cada base | [Colab](https://colab.research.google.com/github/Juliaalv/curso_proknow/blob/main/notebooks/01_string_de_busca.ipynb) |
| 2 | [02_leitura_padronizacao](notebooks/02_leitura_padronizacao.ipynb) | Lê os CSVs da Scopus e da IEEE Xplore, padroniza as colunas e aplica as delimitações | [Colab](https://colab.research.google.com/github/Juliaalv/curso_proknow/blob/main/notebooks/02_leitura_padronizacao.ipynb) |
| 3 | [03_aderencia_dedup_triagem](notebooks/03_aderencia_dedup_triagem.ipynb) | Teste de aderência das palavras-chave, remoção de duplicados e triagem por título e resumo | [Colab](https://colab.research.google.com/github/Juliaalv/curso_proknow/blob/main/notebooks/03_aderencia_dedup_triagem.ipynb) |
| 4 | [04_reconhecimento_repescagem_disponibilidade](notebooks/04_reconhecimento_repescagem_disponibilidade.ipynb) | Corte por citações (OpenAlex), repescagem de recentes e de autores do grupo A, e verificação de acesso aberto | [Colab](https://colab.research.google.com/github/Juliaalv/curso_proknow/blob/main/notebooks/04_reconhecimento_repescagem_disponibilidade.ipynb) |
| 5 | [05_representatividade_bibliometria](notebooks/05_representatividade_bibliometria.ipynb) | Teste de representatividade pelas referências e gráficos bibliométricos | [Colab](https://colab.research.google.com/github/Juliaalv/curso_proknow/blob/main/notebooks/05_representatividade_bibliometria.ipynb) |
| 6 | [06_rastreabilidade_prisma](notebooks/06_rastreabilidade_prisma.ipynb) | Fluxograma PRISMA com as contagens de cada etapa e exportação do portfólio em RIS/BibTeX | [Colab](https://colab.research.google.com/github/Juliaalv/curso_proknow/blob/main/notebooks/06_rastreabilidade_prisma.ipynb) |

Na primeira execução, os notebooks criam a pasta `curso_proknowc/` no seu Google Drive:

```
Meu Drive/
└── curso_proknowc/
    ├── entrada/
    │   ├── scopus/      # CSVs exportados da Scopus
    │   └── ieee/        # CSVs exportados da IEEE Xplore
    └── resultados/      # tabelas salvas ao fim de cada notebook
```

Não precisa renomear os arquivos baixados: basta colocá-los na subpasta da base certa.

## O que você precisa

- Computador com navegador atualizado.
- Conta Google (para o Colab e o Google Drive).
- Login institucional CAFe funcionando no Portal de Periódicos CAPES, para acessar a Scopus e a IEEE Xplore.

## Estrutura do repositório

```
notebooks/            # os notebooks do curso
src/curso_proknowc/   # pacote Python com as funções usadas pelos notebooks
dados/exemplo_bruto/  # CSVs de exemplo, na mesma estrutura da pasta entrada/
ferramentas/          # scripts que geram e executam os notebooks
tests/                # testes do pacote
divulgacao.md         # texto de divulgação do curso
plano_curso_proknowc.md  # plano detalhado do curso e do método
```

## Para quem vai mexer no código

Requer Python 3.10 ou superior.

```bash
pip install -e ".[teste]"
pytest
```
