# Testes-de-Hipóteses-em-Saúde-de---Segurança-de-Fármacos
Primeiro projeto final da disciplina Estatística Aplicada à Computação, os relátorio estão escritos em jupyter notebook, contendo todos os códigos, resultados e análises realizadas. no projeto.

Segue o contexto e as instruções para o projeto:

Projeto 1: Testes de Hipóteses em Saúde - Segurança de Fármacos
A empresa farmacêutica GlobalXYZ acabou de concluir um ensaio clínico randomizado. Para promover
transparência e reprodutibilidade dos resultados, ela (GlobalXYZ) disponibilizou o conjunto de dados para
sua organização, uma instituição sem fins lucrativos com foco principal em segurança de medicamentos.
O conjunto de dados fornecido inclui cinco eventos adversos, dados demográficos, sinais vitais etc. Sua
organização está especialmente interessada nas reações adversas ao medicamento. Ela quer saber se as
reações adversas, caso existam, ocorrem em proporções significativas. Você foi convidado a explorar os
dados e responder a algumas perguntas.
O conjunto de dados drug_safety.csv foi obtido a partir do conjunto safety.rda, disponível em Hbiostat,
cortesia do Department of Biostatistics da Vanderbilt University. Ele contém cinco eventos adversos: dor
de cabeça, dor abdominal, dispepsia, infecção do trato respiratório superior, doença pulmonar obstrutiva

crônica (DPOC), além de dados demográficos, sinais vitais, medidas laboratoriais etc. A razão entre obser-
vações do medicamento e do placebo é de 2 para 1.

Para este projeto, o conjunto de dados foi modificado para refletir a presença e ausência de eventos
adversos adverse_effects e o número de eventos adversos em um mesmo indivíduo num_effects.
As colunas no conjunto de dados modificado são:
Coluna Descrição
sex O gênero do indivíduo
age A idade do indivíduo
week A semana do teste do medicamento
trx Os grupos de tratamento (Drug) e controle (Placebo)
wbc A contagem de glóbulos brancos
rbc A contagem de glóbulos vermelhos
adverse_effects A presença de pelo menos um evento adverso
num_effects O número de eventos adversos experimentados por um indivíduo
Sua organização pediu que você explorasse e respondesse a algumas perguntas com base nos dados
coletados. Veja as instruções do projeto.
Instruções
1) Determine se a proporção de efeitos adversos difere significativamente entre os grupos Drug e Placebo,
salvando o p-value em uma variável chamadatwo_sample_p_value.
2) Descubra se o número de efeitos adversos é independente dos grupos de tratamento e controle, salvando
em uma variável chamada num_effects_p_value contendo um p-value.
3) Verifique se há diferença significativa entre as idades dos grupos Drug e Placebo, armazenando o p-value
do seu teste em uma variável chamada age_group_effects_p_value.
