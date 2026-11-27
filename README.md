# Teste de Performance com Apache JMeter — Modelo Aberto e Fechado

Este repositório armazena o arquivo `.jmx` referente a um projeto de teste de performance desenvolvido no **Apache JMeter**, criado para atender a um desafio da **Pós-Graduação em Automação de Testes**.

## Sobre o Projeto

O plano de testes contempla cenários com diferentes modelos de carga utilizando **Thread Groups**:

* **Modelo Fechado:** Controla a quantidade de usuários simultâneos (threads) executando o fluxo.
* **Modelo Aberto:** Controla a taxa de chegada de requisições ao longo do tempo (por exemplo, com *Shaping Timer* / *Arrivals*).

### Fluxo Coberto

* **Autenticação (`POST Login`):** Realiza o login e extrai o token para reutilização nas chamadas protegidas.
* **Cadastro de Pets (`POST /pets`):** Envia dados dinâmicos (como nome único por execução) para evitar conflito de duplicidade.
* **Consulta de Pets (`GET /pets`):** Envia o token de autenticação no cabeçalho para validar a consulta.

## Pré-requisitos

* **Java** (JDK 8+ compatível com a versão do Apache JMeter utilizada)
* **Apache JMeter** (com os plugins utilizados no plano de testes, caso aplicável)

## Como Executar

1. Abra o **Apache JMeter** em modo gráfico (GUI) para inspeção ou ajuste de parâmetros:
   ```bash
   jmeter -t caminho/do/seu-arquivo.jmx