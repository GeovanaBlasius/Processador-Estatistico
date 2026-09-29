# Processador Estatístico

Programa em Java que lê um arquivo com milhares de valores, calcula estatísticas e gera saídas em vários formatos, guardando os resultados em banco.

**Disciplina:** Programação Orientada a Objetos II  
**Tecnologias:** Java 21, Maven, SQLite, Jackson

## Funcionalidades

- Leitura de arquivos de dados (`dados_10000.txt`, `dados_12000.txt`)
- Cálculo de estatísticas descritivas (`CalculadoraEstatistica`)
- Exportação dos resultados em **JSON**, **XML** e **HTML**
- Persistência dos resultados em **SQLite** (`estatistica.db`)
- Verifica se a saída já está atualizada e pergunta antes de gerar de novo

## Estrutura

| Pacote | Responsabilidade |
|---|---|
| `dto` | Objeto `Estatistica` com os resultados |
| `service` | Leitura, cálculo, exportação (JSON, XML, HTML) e persistência |
| `repositorio` | Acesso ao banco SQLite |

## Como executar

```bash
cd "PrimeiroProjeto POO2"
mvn compile exec:java
```

Os arquivos gerados ficam na pasta `saida/`.

---

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
