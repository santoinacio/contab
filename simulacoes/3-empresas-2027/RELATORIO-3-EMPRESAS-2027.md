# Simulação 2027: três empresas no mesmo sistema

**Competência:** novembro de 2027.
**Sistema:** Contab versão 2026.12.22-tres-empresas (sem login), com as três empresas no mesmo banco de dados.

| Empresa | Atividade | Regime |
|---|---|---|
| TruckParts Peças (dados da 1ª simulação) | comércio de autopeças | Simples Nacional convencional, ICMS por fora (acima do sublimite) |
| Colégio Horizonte do Saber (dados da simulação da escola) | educação | Simples Nacional convencional, Anexo III |
| **Alfa e Ômega Segurança Eletrônica** (nova) | venda de equipamentos + instalação, manutenção e monitoramento | **Simples Nacional híbrido** (CBS e IBS fora do DAS, com débito e crédito) |

## Conclusão

**Sim: a contabilidade mensal das três empresas foi feita corretamente.** Em cada uma conferimos:

- o balancete fecha (débitos = créditos);
- o balanço fecha (ativo = passivo + patrimônio líquido, diferença zero);
- o saldo do banco na contabilidade é igual ao saldo final do extrato;
- todos os movimentos do extrato foram conciliados;
- nenhum lançamento ficou sem partida contábil;
- a apuração de tributos de novembro foi fechada e gerou as guias e o lançamento contábil.

Na Alfa e Ômega, conferimos também que o estoque do sistema bate com a conta de estoque da contabilidade, e que nenhum produto saiu duas vezes do estoque.

| Nov/2027 | TruckParts | Escola | Alfa e Ômega |
|---|---|---|---|
| Receita bruta | R$ 380.000,00 | R$ 250.000,00 | R$ 300.000,00 |
| Tributos do mês | R$ 95.663,41 | R$ 42.029,96 | R$ 58.884,27 |
| Carga sobre a receita | 25,17% | 16,81% | 19,63% |
| Lucro líquido do mês | R$ 31.739,24 | R$ 57.970,04 | R$ 23.834,07 |
| Balancete (débitos − créditos) | 0,00 | 0,00 | 0,00 |
| Balanço (diferença) | 0,00 | 0,00 | 0,00 |
| Banco: extrato = contabilidade | R$ 338.149,13 = R$ 338.149,13 | R$ 186.184,00 = R$ 186.184,00 | R$ 255.830,16 = R$ 255.830,16 |
| Movimentos do extrato conciliados | 89 de 89 | 15 de 15 | 274 de 274 |
| Lançamentos sem partida contábil | 0 | 0 | 0 |
| Estoque final (sistema = contabilidade) | R$ 698.000,00 (inventário informado) | sem estoque | R$ 125.001,74 = R$ 125.001,74 |

Uma empresa não interferiu na outra. Cada uma tem seu plano de contas, seu banco, sua folha, seu estoque e sua apuração. Os números da escola são os mesmos do relatório anterior: DAS de R$ 42.029,96 e lucro de R$ 57.970,04.

Na simulação apareceram **dois problemas reais**, e os dois foram corrigidos no sistema (item 4):

- o estoque podia dar baixa dupla quando um equipamento vendido também estava num orçamento executado;
- a conciliação podia trocar clientes com nomes parecidos e o mesmo valor (ANA LIMA OLIVEIRA × CAMILA OLIVEIRA LIMA).

## 1. TruckParts: Simples convencional com ICMS por fora

- **Faturamento reduzido para R$ 380.000,00**, como você pediu: tiramos 29 notas de venda (R$ 95.000,00) da simulação original. O resto dos dados da TruckParts ficou igual, inclusive as comissões da folha.
- **RBT12 de R$ 4.560.000,00.** Fica abaixo do limite do Simples (R$ 4,8 milhões) e acima do sublimite estadual (R$ 3,6 milhões). Por isso o ICMS sai do DAS e é apurado pelas regras normais do estado (LC 123, art. 13-A).
- **DAS, Anexo I, 6ª faixa:** alíquota efetiva de 10,7105%, R$ 40.700,00. A parte do ICMS foi tirada da repartição.
- **ICMS por fora:** débito de R$ 58.634,00, crédito de R$ 3.670,59, a recolher R$ 54.963,41.
- **CMV pelo inventário:** estoque inicial R$ 900.000,00 e final R$ 698.000,00. Com as compras do mês, o CMV dá R$ 228.000,00, ou 60% da receita.
- A tela mostra o aviso "RBT12 acima do sublimite…", que é o esperado.

## 2. Escola: Simples convencional, Anexo III

- Mesmos dados da simulação da escola, no Simples convencional: Anexo III, 5ª faixa, alíquota efetiva de 16,812%, DAS de R$ 42.029,96. O ISS ficou limitado a 5%.
- A CBS está dentro do DAS, e por isso a redução de 60% da educação não se aplica (como no relatório anterior).
- Lucro de R$ 57.970,04 e 15 movimentos do banco conciliados.

## 3. Alfa e Ômega: Simples híbrido, com estoque, serviços e orçamentos

### 3.1 A empresa

- Ribeirão Preto/SP. Vende equipamentos de segurança (câmeras, gravadores, alarmes, cerca elétrica, controle de acesso) e presta instalação, manutenção e monitoramento 24 h.
- 25 empregados e 2 sócios com pró-labore.
- Banco Sicredi, com saldo inicial de R$ 150.000,00.

| Receita de novembro | Valor | Documento | Anexo do Simples |
|---|---|---|---|
| Venda de equipamentos | R$ 120.000,00 | 35 NF-e (XML) | I (comércio) |
| Instalação e manutenção | R$ 90.000,00 | 63 NFS-e (XML) | III (LC 123, art. 18, § 5º-B) |
| Monitoramento eletrônico | R$ 90.000,00 | 223 mensalidades (CSV) | IV (vigilância, Solução de Consulta Cosit 73/2014) |
| **Total** | **R$ 300.000,00** | | |

**Como lemos as despesas de R$ 175.000,00:** são os gastos do mês, sem os tributos sobre a receita. Não incluímos o DAS, a CBS, o IBS e a CPP do Anexo IV, que vêm por cima, como nas simulações anteriores.

| Gasto | Valor |
|---|---|
| Compras de mercadorias e materiais (9 notas de compra) | R$ 49.620,58 |
| Folha bruta (salários, comissões e pró-labore) | R$ 76.583,36 |
| FGTS | R$ 5.326,66 |
| Aluguel, energia, telefonia, software, combustível, honorários, marketing, seguros etc. (16 contas) | R$ 34.721,00 |
| Vale-transporte e vale-refeição | R$ 8.748,40 |
| **Total** | **R$ 175.000,00** |

Na DRE, as despesas aparecem maiores que esse total por três motivos, todos corretos:

- **provisões de férias + 1/3 e de 13º:** R$ 13.093,50;
- **CPP do Anexo IV:** R$ 5.194,25;
- **tarifa bancária do extrato:** R$ 129,90.

As compras não vão inteiras para o resultado. O que conta é o **CMV de R$ 78.678,84**, que é maior que as compras porque parte do que foi vendido e instalado saiu do estoque inicial.

### 3.2 Estoque, custos, serviços e orçamentos (o que você pediu para usar bastante)

- **Estoque inicial por CSV** (Estoque e custos › Importar CSV, com a nova coluna "Data do saldo"):
  - 15 mercadorias, R$ 126.320,00;
  - 10 materiais, R$ 27.740,00;
  - saldos em 31/10/2027.
- **Recursos e serviços:**
  - 5 recursos: hora do técnico instalador, hora do auxiliar, km rodado, hora do operador da central e licença da plataforma por conta;
  - 7 serviços com ficha de custo (materiais em metros e unidades, mais horas e km): instalação de câmera, alarme, cerca elétrica e controle de acesso, configuração de gravador, manutenção preventiva e monitoramento 24 h.
  - O serviço "Instalação de controle de acesso" foi cadastrado pela tela, com custo de R$ 237,00 e preço de R$ 521,40, e a tela calculou certo.
- **38 orçamentos:**
  - 30 executados, 4 aprovados, 3 em aberto e 1 recusado;
  - o nº 1 foi passado a executado pela tela, e o sistema avisou "Materiais baixados do estoque".
- **Compras:** 9 notas XML de compra entraram em Notas fiscais › Entradas com "Lançar os produtos no estoque". Os 25 itens foram ligados aos produtos que já existiam, pelo nome. Não houve nenhum produto duplicado (continuam 30 cadastros). O custo entrou sem a CBS/IBS, que vira crédito (R$ 4.072,64).
- **Vendas:** 98 notas XML de venda entraram em Saídas. As NF-e baixaram 124 itens de mercadoria. As NFS-e não mexem no estoque.

**Conferência do estoque (sem duplicidade):**

| Movimento | Mercadorias | Materiais |
|---|---|---|
| Saldo inicial | R$ 126.320,00 | R$ 27.740,00 |
| (+) Compras (notas XML, sem CBS/IBS) | R$ 33.088,94 | R$ 12.459,00 |
| (−) Vendas (NF-e de saída) | R$ 64.821,48 | — |
| (−) Consumo nos 30 orçamentos executados | — | R$ 9.784,76 |
| **Saldo final** | **R$ 94.587,45** | **R$ 30.414,29** |

O total de R$ 125.001,74 é o mesmo valor que o botão "Usar o estoque do sistema" levou para a apuração. Depois do fechamento, é também o saldo da conta Estoques na contabilidade.

**Regra que evita confusão**, agora escrita nas telas:

- o equipamento (mercadoria) sai do estoque **só pela NF-e de venda**;
- o material de instalação sai **só pelo orçamento executado**;
- o orçamento **não lança receita**: a receita vem da nota fiscal.

### 3.3 Tributos (Simples híbrido, 2027)

| Tributo | Base | A recolher | Vencimento |
|---|---|---|---|
| DAS, Anexos I, III e IV, 5ª faixa, sem a parte de CBS | R$ 271.493,21 | R$ 32.976,19 | 20/12/2027 |
| CPP do Anexo IV, fora do DAS | folha de R$ 76.583,36 × 30% | R$ 5.194,25 | 20/12/2027 |
| CBS (10,4%): débito R$ 26.938,94 − crédito R$ 6.422,39 | R$ 259.028,27 | R$ 20.516,55 | 20/12/2027 |
| IBS (0,1%): débito R$ 259,03 − crédito R$ 61,75 | R$ 259.028,27 | R$ 197,28 | 20/12/2027 |
| **Total** | | **R$ 58.884,27 (19,63%)** | |

**DAS por anexo.** O RBT12 é de R$ 3,6 milhões, 5ª faixa em todos. A receita entra no DAS sem a CBS/IBS (÷ 1,105).

| Anexo | Base | Alíquota efetiva | DAS |
|---|---|---|---|
| I | R$ 108.597,28 | 11,875% | R$ 10.897,07 |
| III | R$ 81.447,96 | 17,51% | R$ 11.871,17 |
| IV | R$ 81.447,97 | 16,895% | R$ 10.207,95 |

**Regras do híbrido:**

- No híbrido, a parte de PIS/COFINS (CBS) sai do DAS, e a CBS/IBS é apurada no regime regular, com débito nas vendas e crédito nas compras.
- **ISS limitado a 5%:** nos Anexos III e IV, na 5ª faixa, o excedente vai para os tributos federais.

**CPP do monitoramento.** O monitoramento eletrônico é do Anexo IV, cujo DAS não inclui a CPP (LC 123, art. 13, VI). Como os mesmos empregados atendem as três atividades, a CPP é calculada como se a empresa não fosse do Simples e multiplicada pela proporção da receita do Anexo IV (IN RFB 971/2009, arts. 193 a 199):

- CPP cheia: 20% da folha + RAT 3% dos empregados;
- proporção: 30%;
- a pagar: R$ 5.194,25, em guia própria (DCTFWeb).

**Base da CBS/IBS.** O ICMS e o ISS da operação saem da base do débito, e o ICMS das compras sai da base do crédito (LC 214, art. 12, § 2º, V).

**Créditos de CBS/IBS.** Entram as compras, energia/telefone/internet, honorários, marketing, material, software, combustível e manutenção. Não entram aluguel, seguros, vale-transporte/refeição e a folha (padrão do sistema, configurável).

## 4. O que mudou no sistema (versão 2026.12.22-tres-empresas)

Tudo foi feito nas duas versões (com e sem login).

1. **Simples com vários anexos na mesma empresa.**
   - A receita de cada conta 3.1 vai para o seu anexo: I, III ou IV.
   - Cada anexo tem a sua faixa, alíquota efetiva, repartição e teto do ISS.
   - Em Tributos › Alíquotas há um novo "Anexo do Simples: Automático (pela conta da receita)", com caixas para marcar as contas do Anexo III e do Anexo IV.
   - A tela da apuração mostra uma tabela por anexo.
2. **Anexo IV e CPP fora do DAS.** Entraram a tabela do Anexo IV (6 faixas), o teto do ISS de 12,5% e a linha "INSS patronal (CPP) do Anexo IV" com a regra da proporção. A folha agora separa a base do pró-labore, que não paga RAT. A Folha explica quando usar o regime "Simples – Anexo IV" (só se toda a receita for do Anexo IV).
3. **Acima do sublimite:** o ICMS (Anexo I) e o ISS (Anexos III e IV) saem juntos do DAS, e cada um vai para a sua base.
4. **Estoque sem baixa dupla.**
   - O orçamento executado baixa **só materiais**.
   - A nota de venda baixa **só mercadorias**.
   - Antes, um equipamento vendido com instalação podia sair duas vezes, pelo orçamento e pela NF-e.
   - Movimentações agora mostra também as saídas dos orçamentos.
5. **"Usar o estoque do sistema"** agora soma mercadorias e materiais, porque as compras dos dois entram na mesma conta de custo.
6. **Importar CSV do estoque** aceita a coluna "Data do saldo", para lançar o estoque inicial na data certa.
7. **Conciliação com nomes parecidos.**
   - Nomes curtos (ANA, RUI, LUZ) passaram a contar.
   - O nome completo do cliente no extrato vale mais que palavras soltas.
   - O botão "Conciliar N sugestões" não decide mais sozinho quando há empate. Ele avisa e deixa você escolher.
   - Na simulação, 2 mensalidades de R$ 189,90 tinham sido ligadas ao cliente errado. Depois da correção, as 274 ficaram certas.
8. Pequena correção na abertura da tela, que gerava um erro no console ao trocar de página durante o carregamento.

## 5. Limites conhecidos (para você decidir se vale tratar)

- **Crédito de CBS/IBS das compras:** é estimado pela contabilidade (valor da conta × alíquota), e não lido item a item do XML. Aqui a diferença foi de R$ 183,22 no custo.
- **Provisões de férias e 13º:** não incluem o FGTS sobre a provisão. A 1ª parcela do 13º (novembro) não foi simulada.
- **Duas guias de INSS:** a CPP do Anexo IV sai como guia separada da guia de INSS da folha. Na prática, as duas vão na mesma DCTFWeb.
- **TruckParts:** as comissões da folha ficaram como na simulação original, que tinha faturamento maior.
- **Tela de Tributos:** abrir a tela num mês sem movimento cria uma apuração vazia "aberta" daquele mês. Não altera nada, mas aparece na lista.
- **RBT12:** foi informado nas configurações (R$ 4,56 mi, R$ 3 mi e R$ 3,6 mi), porque o banco tem só um mês de dados.

## 6. Arquivos

- `pdf/`: apuração de tributos, DRE, balanço e balancete de cada empresa (12 PDFs).
- `telas/`: telas das três empresas, mais estoque, custos, serviços, orçamentos, movimentações e folha da Alfa e Ômega.
- `arquivos-alfa/`: os arquivos importados pela tela:
  - XML de compra e de venda;
  - CSV do estoque inicial, das mensalidades e das despesas;
  - OFX do Sicredi.
- `Contab-SIMULACAO-3-EMPRESAS-2027.zip`: o sistema com a pasta data/ das três empresas. Para abrir, extraia e dê dois cliques em `abrir-simulacao.bat`, depois acesse http://localhost:3000.
