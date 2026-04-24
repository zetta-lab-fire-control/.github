# UAI - Unidade de Alerta de Incêndio 🔥

Este documento consolida o ecossistema de repositórios do projeto **UAI - Unidade de Alerta de Incêndio** , desenvolvido como proposta de solução tecnológica para prevenção e combate a incêndios pela **Agência Zetta**  no âmbito do programa **Zetta Lab 2025**.

---

## 📌 Visão Geral do Projeto

A incidência de incêndios florestais em Minas Gerais consolidou-se como um dos desafios socioambientais mais críticos do país. O projeto UAI consiste no desenvolvimento de um sistema web dinâmico voltado para o monitoramento, registro e gestão de focos de incêndio na região do Norte de Minas Gerais. 

A plataforma busca resolver a falta de comunicação rápida, fácil e eficiente sobre focos de queimadas , unindo a participação da comunidade com o uso de tecnologia para que qualquer cidadão possa registrar ocorrências em tempo real. O sistema atende a três perfis principais: Visitante, Usuário Logado e Bombeiro.

**Missão:** Promover a segurança das comunidades e preservar o meio ambiente por meio da tecnologia.
**Visão:** Tornar-se referência nacional em monitoramento e prevenção de incêndios, com impacto direto na redução de áreas queimadas.

---

## 🏗️ Ecossistema de Repositórios

O projeto segue uma arquitetura cliente-servidor  e é dividido em três frentes principais de desenvolvimento, separadas logicamente para garantir escalabilidade  e manutenibilidade.

### 1. 🌐 Web (`fire-control-web`)
Este repositório contém a interface de usuário (Frontend), acessível via navegador. Ele é focado em entregar uma experiência simples, intuitiva e acessível , e deve ser totalmente responsivo (dispositivos móveis, tablets e computadores).

* **Página Inicial (Monitoramento):** Apresenta um mapa interativo da região Norte de Minas Gerais , onde os focos são agrupados em *clusters*  e diferenciados por cores com base na intensidade (Baixa, Média, Alta).
* **Reportar Foco:** Área para usuários autenticados informarem ocorrências, permitindo o envio de localização, intensidade observada e upload de até 3 fotos (máx. 5MB cada).
* **Painel dos Bombeiros (Gestão Operacional):** Acesso restrito para a corporação gerenciar ocorrências , atualizar status (Ex: Em análise, Em atendimento, Solucionado, Alerta falso) e visualizar indicadores operacionais diários.
* **Histórico:** Geração de gráficos e visualização de dados históricos baseados em períodos (30, 60 ou 90 dias) e anos anteriores.

### 2. ⚙️ API (`fire-control-api`)
O motor do sistema (Backend). A **Fire-Control-Api** é uma API RESTful projetada para suportar o gerenciamento de incêndios ambientais, construída com FastAPI, Redis (cache) e PostgreSQL (banco de dados).

* **Gerenciamento de Ocorrências e Denúncias (`/occurrences` e `/reports`):** Processamento de denúncias de usuários, validação de alertas e atualização de status em tempo real.
* **Indicadores (`/occurrences/indicators/`):** Fornece dados calculados para as interfaces, incluindo estatísticas públicas (municípios afetados, nível de risco) e operacionais (contagem de status por cidade).
* **Gestão de Mídias (`/media`):** Endpoints para upload e download de evidências fotográficas das ocorrências, associando os arquivos aos relatórios registrados.
* **Autenticação e Usuários (`/auth`, `/users`, `/firefighters`):** Controle de acesso seguro, gestão de senhas criptografadas  e separação de permissões entre cidadãos e equipe operacional de bombeiros.

### 3. 📊 Dados (`fire-control-data-science`)
Este repositório é dedicado à análise exploratória, preparação de dados e fundamentação geoespacial. O trabalho de inteligência e validação de risco baseia-se fortemente em dados meteorológicos e espaciais.

* **Recorte Geográfico:** Foco na região Norte de Minas (Bioma Cerrado) .
* **Fontes de Dados Integradas:** Processamento de bases reais provenientes de órgãos de referência como INPE, INMET, Global Forest Watch e AMMESF.
* **Tecnologias Utilizadas:** Scripts desenvolvidos com Python (Pandas, Plotly, Matplotlib), operando em ambientes como Jupyter Notebook e Google Colab.
* **Objetivo Estratégico:** Fornecer os modelos analíticos e indicadores que alimentam os mapas de calor  e apoiam pesquisadores ambientais, gestores públicos e a inteligência de validação da API.


---

## 👥 Equipe de Desenvolvimento (Squad)
Este projeto foi idealizado e desenvolvido por:
* Bruna Oliveira Pereira 
* Estevão Augusto da Fonseca Santos 
* Geovanna Alexandre Possidonio 
* Hugo Dias Pontello 
* Lorrana Verdi Flores 
* Luciana Laibe 

## 📞 Contato Institucional
**Agência Zetta** 
* **Endereço:** Av. Norte UFLA - Aquenta Sol, Lavras - MG, CEP 37200-900 
* **Email:** atendimento.zetta@ufla.br 
* **Telefone:** +55 (35) 2142-2015 