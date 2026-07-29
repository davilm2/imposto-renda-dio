Controle de Imposto de Renda — DIO
Planilha desenvolvida como projeto prático para organização e controle de informações utilizadas na declaração do Imposto de Renda, permitindo centralizar dados pessoais, informações bancárias e registros de entradas financeiras.

O projeto foi desenvolvido em Microsoft Excel, utilizando recursos como fórmulas, listas de dados e organização estruturada das informações.

🎯 Objetivo

O objetivo da planilha é facilitar a organização das informações necessárias para o preenchimento e acompanhamento da declaração do Imposto de Renda.

A estrutura permite:

👤 Cadastrar os dados do titular;
🏦 Registrar informações de diferentes instituições bancárias;
💰 Controlar valores atuais mantidos em bancos;
🧾 Registrar entradas financeiras ao longo do período;
📎 Associar documentos e anexos aos registros;
🧮 Calcular automaticamente determinados totais;
📋 Centralizar informações importantes em um único arquivo.
📁 Estrutura da Planilha

O arquivo está dividido em 5 abas principais:

1. 👤 TITULAR

A aba TITULAR concentra os dados cadastrais da pessoa responsável pela declaração.

Entre as informações disponíveis estão:

Nome;
CPF;
Data de nascimento;
Título de eleitor;
Cônjuge;
Endereço;
CEP;
Telefone;
Celular;
E-mail;
Alterações em relação à declaração anterior;
Informação sobre dependente cônjuge;
Residência no exterior.

Essa seção funciona como a base cadastral do contribuinte.

2. 🏦 INFORMES

A aba INFORMES é destinada ao registro dos informes de rendimentos e informações bancárias.

É possível cadastrar até três instituições financeiras, informando:

Banco;
Valor atual;
Documento ou arquivo relacionado ao banco.

A planilha também possui um cálculo automático para o total dos valores registrados.

Exemplo:

Banco	Valor atual
Nubank	R$ 5.000,00
PagBank	R$ 1.000,00
Banco JPMorgan	R$ 5.345,00

O total é calculado automaticamente através da fórmula:

=SUM(D11,D16,D21)
3. 🧾 NOTAS

A aba NOTAS é destinada ao registro de entradas financeiras, como valores provenientes de atividades profissionais, empresas ou outras fontes de receita.

Os registros são organizados por:

Campo	Descrição
Data	Data em que ocorreu a entrada
Categoria	Origem ou tipo da receita
Valor	Valor recebido

Exemplo de registro:

Data	Categoria	Valor
30/06/2026	CNPJ	R$ 10.000,00

Essa estrutura permite acompanhar as movimentações financeiras ao longo do período e facilitar a conferência das informações posteriormente.

4. 📝 ANOTAÇÕES

A aba ANOTACOES funciona como um espaço livre para observações.

Ela pode ser utilizada para:

Registrar lembretes;
Anotar informações importantes;
Indicar documentos pendentes;
Registrar dúvidas;
Fazer observações sobre algum lançamento.
5. 📋 TABELAS

A aba TABELAS contém uma lista de instituições bancárias e seus respectivos códigos.

Esses dados podem ser utilizados como base para listas suspensas e validações de dados dentro da planilha, ajudando a padronizar o preenchimento dos bancos.

Exemplos:

Banco do Brasil;
Caixa Econômica Federal;
Itaú;
Bradesco;
BTG Pactual;
XP Investimentos;
Nubank;
Entre outros.
🧮 Recursos do Excel utilizados

O projeto utiliza diferentes recursos do Excel para facilitar a organização das informações.

Fórmulas

São utilizadas fórmulas para automatizar cálculos, como o total dos valores bancários.

=SUM(D11,D16,D21)
Validação de dados

A aba TABELAS pode servir como fonte para listas de seleção, reduzindo erros de digitação e mantendo os dados padronizados.

Organização por categorias

As informações foram separadas em diferentes abas de acordo com sua finalidade, tornando a navegação mais simples.

Anexos

A seção de informes possui campos destinados à identificação de documentos relacionados aos bancos, permitindo manter uma referência aos arquivos utilizados durante a organização da declaração.

🚀 Como utilizar
Abra o arquivo no Microsoft Excel.
Acesse a aba TITULAR.
Preencha ou atualize os dados cadastrais.
Acesse INFORMES e registre os bancos utilizados.
Informe o valor correspondente a cada instituição.
Registre os documentos relacionados aos informes.
Acesse NOTAS para adicionar as entradas financeiras.
Utilize ANOTACOES para informações complementares.
Consulte TABELAS quando necessário para padronizar os bancos.
Revise todos os dados antes de utilizar as informações para a declaração.
