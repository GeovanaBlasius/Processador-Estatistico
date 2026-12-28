# Processador Estatístico

Programa em Java que lê um arquivo com 10 mil valores, calcula estatísticas descritivas e exporta o resultado em JSON, XML e HTML (com gráfico).

![Java](https://img.shields.io/badge/Java-21-orange) ![Maven](https://img.shields.io/badge/build-Maven-blue)

## Contexto

Primeiro projeto da disciplina **Programação Orientada a Objetos II** (Ciência da Computação, IFC Campus Rio do Sul). Esta é a **versão final**; a versão anterior está em [processador-estatistico-v1](https://github.com/GeovanaBlasius/processador-estatistico-v1) (ver [Relação com a v1](#relação-com-a-v1)). O diagrama de classes está em `UML-POO2.jpeg`.

## Funcionalidades

- Lê `dados_10000.txt` (números separados por espaço ou quebra de linha)
- Calcula **média**, **mediana**, **moda**, **variância** (populacional) e **desvio padrão** (`CalculadoraEstatistica`)
- Exporta para `saida/`:
  - `estatistica-JSON.json` (Jackson)
  - `estatistica-XML.xml`
  - `estatistica-HTML.html`, com gráfico de colunas do Google Charts (precisa de internet para abrir o gráfico)
- Antes de processar, verifica se a saída já é mais nova que o arquivo de entrada e pergunta se deve gerar de novo (`ControleGeracaoService`)

Existem no código, mas estão **comentados** (não rodam): a gravação em SQLite (`repositorio/EstatisticaRepositorio`) e a busca de dados de população no web service do IBGE (`service/WebServiceIBGE`). O arquivo `estatistica.db` é de uma execução antiga, e `dados_12000.txt` não é lido pelo programa.

## Stack

- Java 21
- Maven (com `exec-maven-plugin`)
- Jackson Databind 2.17.0 (JSON)
- SQLite JDBC 3.45.1.0 (declarado no `pom.xml`, usado só pelo código comentado)

## Pré-requisitos

- JDK 21
- Maven 3.8+

## Como rodar

```bash
cd "PrimeiroProjeto POO2"
mvn compile exec:java
```

Os arquivos gerados ficam em `PrimeiroProjeto POO2/saida/`. Para processar outro arquivo, troque `arquivoEntrada` em `src/Main.java`.

> O código fica direto em `src/` (fora do padrão `src/main/java` do Maven). O `pom.xml` agora declara `<sourceDirectory>src</sourceDirectory>`; sem isso o `mvn compile` não compilava nada e o `exec:java` falhava.

## Estrutura

```
PrimeiroProjeto POO2/
├── pom.xml
├── dados_10000.txt           # entrada
├── dados_12000.txt           # não usado
├── estatistica.db            # SQLite de execução antiga
├── saida/                    # JSON, XML e HTML gerados
└── src/
    ├── Main.java
    ├── dto/Estatistica.java
    ├── repositorio/EstatisticaRepositorio.java   # comentado
    └── service/
        ├── CalculadoraEstatistica.java
        ├── ControleArquivo.java
        ├── ControleGeracaoService.java
        ├── DadosService.java
        ├── HtmlService.java
        ├── PersistenciaService.java   # grava o JSON
        ├── WebServiceIBGE.java        # comentado
        └── XmlService.java
UML-POO2.jpeg
```

## Relação com a v1

`processador-estatistico-v1` é a mesma base de código numa etapa anterior. Esta versão acrescentou o `ControleGeracaoService` (pergunta antes de regerar), renomeou os arquivos de saída para `estatistica-JSON/XML/HTML` e comentou o `WebServiceIBGE`, que na v1 ainda estava ativo (mas não era chamado).

## Testes

Não há testes automatizados ainda.

## Status e próximos passos

Entregue. Ideias:

- Mover o código para `src/main/java` (padrão Maven) e criar testes JUnit 5 para `CalculadoraEstatistica`
- Usar `try-with-resources` nos `FileWriter`/`BufferedReader` e gerar o XML com uma biblioteca (Jackson XML) em vez de concatenar strings
- Reativar a persistência em SQLite ou remover a dependência e o `estatistica.db`
- Receber o arquivo de entrada por argumento (`args[0]`)

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
