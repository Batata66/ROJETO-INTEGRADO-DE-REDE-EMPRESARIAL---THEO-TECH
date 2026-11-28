
# THEO-TECH | Projeto de Redes

## Sobre o projeto

Este projeto foi desenvolvido como atividade prática da disciplina de Redes de Computadores, com a proposta de montar uma rede para uma empresa fictícia chamada THEO-TECH.

A ideia foi criar uma estrutura organizada, dividindo os computadores por setores e permitindo que todos pudessem se comunicar através da rede.

Todo o projeto foi montado e testado no Cisco Packet Tracer, desde a configuração dos equipamentos até os testes de conexão e correção de problemas.

## Como a rede foi organizada?

A empresa foi dividida em quatro setores, cada um com sua própria VLAN:

- **VLAN 10:** Administrativo
- **VLAN 20:** Financeiro
- **VLAN 30:** Comercial
- **VLAN 40:** TI

Para montar essa estrutura, foram utilizados:
- 1 roteador Cisco 2911;
- 2 switches Cisco 2960;
- 16 computadores, sendo 4 para cada setor;
- 1 servidor para disponibilizar uma página interna.

Também foi configurado o roteamento entre as VLANs, permitindo a comunicação entre os diferentes setores.

## O que foi feito?

Durante o desenvolvimento, foram realizadas as seguintes configurações:

- Criação e organização das VLANs;
- Configuração das portas de acesso e dos enlaces trunk;
- Distribuição dos endereços IPv4;
- Configuração do roteamento entre VLANs;
- Configuração de um servidor HTTP;
- Testes de comunicação entre computadores e equipamentos.

Além disso, foram simulados três problemas na rede para testar a identificação e a correção de falhas.

## Testes realizados

Foram realizados testes de ping entre computadores, gateways e servidor, além da verificação das interfaces e das VLANs configuradas.

Também foram simuladas situações como uma porta na VLAN errada, um gateway incorreto e um enlace entre switches desativado. Depois de identificar cada problema, as configurações foram corrigidas e a comunicação foi restabelecida quando necessário.

## Arquivos do projeto

- `THEO-TECH-Rede.pkt`: arquivo da rede criada no Cisco Packet Tracer.
- `Documentacao/`: pasta com a documentação e os registros dos testes realizados.

## Como visualizar?

Para abrir o projeto, basta ter o Cisco Packet Tracer instalado, baixar o arquivo `.pkt` e abri-lo pelo programa.

## Informações acadêmicas

**Curso:** Análise e Desenvolvimento de Sistemas

**Disciplina:** Redes de Computadores

**Instituição:** Faculdade Serra Dourada

**Aluno:** [Seu nome]

**Ano:** 2026
