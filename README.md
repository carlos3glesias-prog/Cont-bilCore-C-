# ContÃ¡bilCore C++ â€” Sistema de GestÃ£o Patrimonial e ContÃ¡bil

> **Projeto PrÃ¡tico Integrado: Shark TADS 2.0**
> Instituto Federal do Norte de Minas Gerais (IFNMG) â€” Campus TeÃ³filo Otoni
> Curso Superior de Tecnologia em AnÃ¡lise e Desenvolvimento de Sistemas (TADS)
> Disciplina: Contabilidade | Docente: Prof.Âª ValÃ©ria Rosado Pinheiro

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%20%7C%20Linux-lightgrey)
![Interface](https://img.shields.io/badge/interface-CLI%20(ANSI)-green)
![Persist%C3%AAncia](https://img.shields.io/badge/persist%C3%AAncia-CSV-orange)

O **ContÃ¡bilCore C++** Ã© um software de gestÃ£o contÃ¡bil em linha de comando, desenvolvido pela equipe **Valecontab** para a startup fictÃ­cia **MucuriTech SoluÃ§Ãµes Digitais Ltda.** Ele simplifica a contabilidade gerencial de micro e pequenas empresas do Vale do Mucuri com um motor contÃ¡bil rÃ¡pido, leve e rigoroso nas regras das **partidas dobradas**.

---

## SumÃ¡rio

1. [Equipe](#equipe)
2. [Plano de negÃ³cio](#plano-de-negÃ³cio)
3. [Funcionalidades](#funcionalidades)
4. [Fora do escopo](#fora-do-escopo-versÃ£o-atual)
5. [Arquitetura e stack](#arquitetura-e-stack)
6. [Modelagem de dados](#modelagem-de-dados)
7. [Telas do sistema](#telas-do-sistema)
8. [Plano de contas padrÃ£o](#plano-de-contas-padrÃ£o)
9. [Como compilar e executar](#como-compilar-e-executar)
10. [PersistÃªncia em CSV](#persistÃªncia-em-csv)
11. [Checklist de validaÃ§Ã£o](#checklist-de-validaÃ§Ã£o)

---

## Equipe

**Equipe:** Valecontab

| # | Integrante | Papel principal |
|---|------------|-----------------|
| 1 | Carlos Luiz Dos Santos JÃºnior | Product Owner (PO) + Analista de NegÃ³cios |
| 2 | Gustavo Henrique Sena | Arquiteto de Software + DBA (PersistÃªncia de Dados) |
| 3 | _Integrante 01_ | Desenvolvedor(a) Back-end / Motor ContÃ¡bil em C++ |
| 4 | _Integrante 02_ | Desenvolvedor(a) Front-end (Interface Terminal/CLI e RelatÃ³rios) |
| 5 | _Integrante 03_ | QA (Testes / Live Demo) + Documentador(a) + Apresentador(a) |

> âœ�ï¸� Substitua os itens em itÃ¡lico pelos nomes completos dos demais integrantes.

---

## Plano de negÃ³cio

- **MissÃ£o:** simplificar a contabilidade gerencial de micro e pequenas empresas do Vale do Mucuri por meio de um software rÃ¡pido, leve e rigoroso nas regras contÃ¡beis.
- **VisÃ£o:** ser referÃªncia regional em sistemas de controle patrimonial e financeiro de baixo custo operacional para pequenos negÃ³cios atÃ© 2031.
- **Valores:** transparÃªncia contÃ¡bil, precisÃ£o nos dados, simplicidade operacional e foco no empreendedor local.
- **Plataforma:** desktop multiplataforma (Windows/Linux) via console CLI de alta performance.
- **PÃºblico-alvo:** pequenos comerciantes, prestadores de serviÃ§os e MEIs de TeÃ³filo Otoni e regiÃ£o que precisam organizar o fluxo patrimonial sem depender de planilhas propensas a erros.
- **Diferencial competitivo:**
  - motor contÃ¡bil nativo em **C++17** com baixÃ­ssimo consumo de memÃ³ria (roda em computadores antigos);
  - **trava rÃ­gida de partidas dobradas** (âˆ‘ DÃ©bitos = âˆ‘ CrÃ©ditos);
  - geraÃ§Ã£o instantÃ¢nea de **BalanÃ§o Patrimonial**, **DRE** e **indicadores de liquidez**.

---

## Funcionalidades

| MÃ³dulo | DescriÃ§Ã£o |
|--------|-----------|
| **Dashboard Patrimonial** | Saldo consolidado de Disponibilidades (Caixa + Bancos) e indicador visual de Resultado (Lucro em verde / PrejuÃ­zo em vermelho). |
| **Plano de Contas** | PrÃ©-carga das 15 contas padrÃ£o obrigatÃ³rias (Ativo, Passivo, PL, Receita e Despesa), consulta e cadastro de novas contas. |
| **LanÃ§amentos por Partidas Dobradas** | Registro de eventos financeiros com validaÃ§Ã£o automÃ¡tica que bloqueia lanÃ§amentos desbalanceados (D â‰  C). |
| **RelatÃ³rios ContÃ¡beis** | BalanÃ§o Patrimonial (comprovando Ativo = Passivo + PL), DRE com filtro por perÃ­odo e Livro RazÃ£o / Extrato por conta. |
| **Indicadores Financeiros** | CÃ¡lculo automÃ¡tico de Liquidez Corrente, Endividamento Geral e Margem LÃ­quida. |
| **PersistÃªncia de Dados (bÃ´nus)** | Salvamento e carregamento automÃ¡tico em arquivos estruturados `.csv`. |

---

## Fora do escopo (versÃ£o atual)

- **EmissÃ£o de NF-e / NFC-e:** exige certificado digital A1/A3 e integraÃ§Ã£o homologada com os webservices da SEFAZ-MG.
- **IntegraÃ§Ã£o bancÃ¡ria via Open Finance:** exige certificaÃ§Ã£o de seguranÃ§a regulamentada pelo Banco Central e APIs externas pagas.
- **Acesso multiusuÃ¡rio em nuvem:** o sistema opera localmente para garantir velocidade mÃ¡xima e funcionamento offline em pequenos comÃ©rcios sem internet estÃ¡vel.

---

## Arquitetura e stack

| Camada | Tecnologia | Justificativa tÃ©cnica |
|--------|------------|-----------------------|
| Back-end / Motor | C++ (padrÃ£o C++17) | Alta performance, tipagem forte para cÃ¡lculos financeiros e orientaÃ§Ã£o a objetos para encapsular as regras das partidas dobradas. |
| Front-end / Interface | CLI estruturada (ANSI) | NavegaÃ§Ã£o rÃ¡pida via teclado, tabelas alinhadas e destaque visual por cores (verde/vermelho) sem sobrecarga grÃ¡fica. |
| Banco de dados | Arquivos relacionais CSV | PersistÃªncia leve e portÃ¡vel, sem necessidade de instalar um SGBD na mÃ¡quina do cliente. |
| Controle de versÃ£o | Git + GitHub | Rastreabilidade de commits, trabalho colaborativo por branches e entrega padronizada com `README.md`. |

---

## Modelagem de dados

```text
EMPRESAS       (id_empresa PK, razao_social, cnpj, regime_tributario)
PLANO_CONTAS   (codigo PK, id_empresa FK, nome, tipo_grupo, natureza)
LANCAMENTOS    (id_lancamento PK, id_empresa FK, data, historico, valor_total)
PARTIDAS       (id_partida PK, id_lancamento FK, codigo_conta FK, tipo_operacao [D/C], valor)
```

**Relacionamentos**

- Uma `EMPRESA` possui vÃ¡rias contas no `PLANO_CONTAS` (1:N) e vÃ¡rios `LANCAMENTOS` (1:N).
- Cada `LANCAMENTO` Ã© composto por duas ou mais `PARTIDAS` (1:N).
- A soma das partidas **D** deve ser estritamente igual Ã  soma das partidas **C**.

---

## Telas do sistema

Wireframes das 6 telas essenciais da interface CLI.

```text
+-------------------------------------+ +-------------------------------------+
| (1) LOGIN / INÃ�CIO                  | | (2) DASHBOARD PATRIMONIAL           |
|=====================================| |=====================================|
| Empresa: Comercio Vale Ltda         | | Disponibilidades (Caixa+Bancos):    |
| CNPJ: 12.345.678/0001-99            | | R$ 5.000,00                         |
| Usuario: admin                      | | Resultado Liquido: [LUCRO R$ 5k]    |
| Senha: ********                     | | Liquidez Corrente: 1.50             |
| [ Entrar no Sistema ]               | | [1] LanÃ§ar [2] BalanÃ§o [3] DRE      |
+-------------------------------------+ +-------------------------------------+

+-------------------------------------+ +-------------------------------------+
| (3) NOVO LANÃ‡AMENTO                 | | (4) HISTÃ“RICO / RAZÃƒO POR CONTA     |
|=====================================| |=====================================|
| Data: 09/12/2026                    | | Conta: 1.1.01 - Caixa               |
| Conta DÃ©bito: 1.1.01 (Caixa)        | | Data | HistÃ³rico | DÃ©b | CrÃ©d | Sld |
| Valor DÃ©bito: 10000.00              | | 09/12| Venda     | 10k |  0   | 10k |
| Conta CrÃ©dito: 4.1.01 (Receita)     | | 09/12| CMV       |  0  |  4k  |  6k |
| Valor CrÃ©dito: 10000.00             | | 09/12| Desp. Op. |  0  |  1k  |  5k |
| HistÃ³rico: Venda a vista            | +-------------------------------------+
+-------------------------------------+

+-------------------------------------+ +-------------------------------------+
| (5) BALANÃ‡O PATRIMONIAL             | | (6) DRE E INDICADORES               |
|=====================================| |=====================================|
| ATIVO          | PASSIVO + PL       | | (+) Receita Bruta: R$ 10.000,00     |
| Circulante: 5k | Circulante: 0      | | (-) CMV: R$ 4.000,00                |
| NÃ£o Circ.: 0   | PL (Lucro): 5k     | | (-) Despesas Oper.: R$ 1.000,00     |
| TOTAL: R$ 5.000| TOTAL: R$ 5.000    | | (=) RESULTADO LÃ�Q.: R$ 5.000,00     |
| [EQUAÃ‡ÃƒO ATIVO = PASSIVO + PL OK]   | | Liquidez Corrente | Margem LÃ­q.     |
+-------------------------------------+ +-------------------------------------+
```

---

## Plano de contas padrÃ£o

O sistema jÃ¡ vem prÃ©-carregado com a estrutura mÃ­nima obrigatÃ³ria:

| CÃ³digo | Nome da conta | Tipo / Grupo | Natureza |
|--------|---------------|--------------|----------|
| 1.1.01 | Caixa | ATIVO (Circulante) | Devedora (D) |
| 1.1.02 | Bancos Conta Movimento | ATIVO (Circulante) | Devedora (D) |
| 1.1.03 | Contas a Receber | ATIVO (Circulante) | Devedora (D) |
| 1.1.04 | Estoques de Mercadorias | ATIVO (Circulante) | Devedora (D) |
| 1.2.01 | VeÃ­culos | ATIVO (NÃ£o Circulante) | Devedora (D) |
| 1.2.02 | MÃ¡quinas e Equipamentos | ATIVO (NÃ£o Circulante) | Devedora (D) |
| 2.1.01 | Fornecedores | PASSIVO (Circulante) | Credora (C) |
| 2.1.02 | EmprÃ©stimos e Financiamentos | PASSIVO (Circulante) | Credora (C) |
| 2.1.03 | Impostos a Pagar | PASSIVO (Circulante) | Credora (C) |
| 3.1.01 | Capital Social | PATRIMÃ”NIO LÃ�QUIDO | Credora (C) |
| 3.1.02 | Lucros ou PrejuÃ­zos Acumulados | PATRIMÃ”NIO LÃ�QUIDO | Credora (C) |
| 4.1.01 | Receita de Vendas | RECEITA | Credora (C) |
| 5.1.01 | Custo das Mercadorias Vendidas (CMV) | DESPESA / CUSTO | Devedora (D) |
| 5.1.02 | Despesas Operacionais | DESPESA | Devedora (D) |
| 5.1.03 | Despesas Administrativas | DESPESA | Devedora (D) |

---

## Como compilar e executar

**Requisitos:** compilador com suporte a C++17 (GCC 8+, Clang 7+ ou MSVC 2017+) e Git.

```bash
# 1. Clonar o repositÃ³rio
git clone https://github.com/<usuario>/<repositorio>.git
cd <repositorio>

# 2. Compilar
g++ -std=c++17 -O2 -Wall -Wextra -o contabilcore src/*.cpp

# 3. Executar
./contabilcore          # Linux
contabilcore.exe        # Windows
```

> âœ�ï¸� Ajuste o caminho dos fontes (`src/*.cpp`) e o nome do executÃ¡vel conforme a estrutura real do repositÃ³rio.

No Windows, use um terminal com suporte a cores ANSI (Windows Terminal ou PowerShell atual) para visualizar o destaque verde/vermelho.

---

## PersistÃªncia em CSV

Os dados sÃ£o salvos e carregados automaticamente em arquivos `.csv`, um por entidade do modelo relacional (empresas, plano de contas, lanÃ§amentos e partidas). NÃ£o Ã© necessÃ¡rio instalar nenhum servidor de banco de dados, e os arquivos podem ser abertos em qualquer editor de planilhas.

---

## Checklist de validaÃ§Ã£o

Regras contÃ¡beis e tÃ©cnicas verificadas antes da banca:

- [x] 01 â€” Cadastro e consulta do Plano de Contas (mÃ­nimo 15 contas)
- [x] 02 â€” LanÃ§amento contÃ¡bil com DÃ©bito, CrÃ©dito, Data e HistÃ³rico
- [x] 03 â€” Trava de seguranÃ§a impedindo lanÃ§amentos desbalanceados (D â‰  C)
- [x] 04 â€” CÃ¡lculo automÃ¡tico de Ativo, Passivo e PatrimÃ´nio LÃ­quido
- [x] 05 â€” BalanÃ§o Patrimonial comprovando Ativo = Passivo + PL
- [x] 06 â€” DRE apurando Lucro ou PrejuÃ­zo
- [x] 07 â€” Liquidez Corrente + 1 indicador financeiro adicional
- [x] 08 â€” Consulta de Extrato / RazÃ£o individual por conta
- [x] 09 â€” Dashboard com saldo de Caixa/Bancos e indicador visual de Resultado
- [x] 10 â€” Diferencial/BÃ´nus: persistÃªncia em arquivos CSV

---

## LicenÃ§a e contexto acadÃªmico

Projeto acadÃªmico desenvolvido para a disciplina de Contabilidade (TADS â€” IFNMG, Campus TeÃ³filo Otoni). A empresa **MucuriTech SoluÃ§Ãµes Digitais Ltda.** e os dados de exemplo (como "Comercio Vale Ltda") sÃ£o fictÃ­cios.
