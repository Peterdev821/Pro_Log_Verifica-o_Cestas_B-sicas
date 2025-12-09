# Pro_Log_Verifica-o_Cestas_B-sicas
Um código sobre o gerenciamento de Cestas Básicas para auxilio de população de baixa renda
% =======================================================

% Sistema de Apoio à Distribuição de Cestas Básicas

% Arquivo: cestas_basicas.pl

% =======================================================



% -------------------------------------------------------

% 1. FATOS (Base de Conhecimento: Dados das Famílias)

% Formato: familia(ID, BAIRRO, RENDA_PER_CAPITA, MEMBROS_TOTAIS, CRIANCAS_0_5, IDOSOS).

% Renda/Pessoa é em Reais (R$).

% -------------------------------------------------------



% Família 1: Renda muito baixa, com crianças (PRIORIDADE ALTA)

familia(f001, jardim_sul, 150, 5, 2, 0).



% Família 2: Renda per capita no limite, com idoso (PRIORIDADE ALTA)

familia(f002, centro, 290, 2, 0, 1).



% Família 3: Renda baixa, família grande, sem idosos/crianças(PRIORIDADEMÉDIA)

familia(f003, periferia_leste, 250, 4, 0, 0).



% Família 4: Renda muito baixa, com crianças E idoso (PRIORIDADE ALTA)

familia(f004, jardim_sul, 100, 4, 1, 1).



% Família 5: Renda baixa, solteiro, sem fatores de risco(PRIORIDADEBAIXA)

familia(f005, centro, 200, 1, 0, 0).



% Família 6: Renda alta (NÃO ELEGÍVEL)

familia(f006, zona_nobre, 800, 3, 0, 0).





% -------------------------------------------------------

% 2. REGRAS (Lógica de Decisão e Prioridade)

% -------------------------------------------------------



% 2.1. Regra de Elegibilidade (Renda < R$ 300,00 per capita)

elegivel(ID) :-

    familia(ID, _, Renda, _, _, _),

    Renda < 300.





% 2.2. Regras de Prioridade



% Prioridade ALTA: É elegível E possui crianças (0-5) OU idosos.

prioridade_alta(ID) :-

    elegivel(ID),

    familia(ID, _, _, _, C, I),

    (C > 0 ; I > 0). % O ';' é o operador 'OU'



% Prioridade MÉDIA: É elegível E NÃO tem prioridade alta E é uma família grande (>= 4 membros).

prioridade_media(ID) :-

    elegivel(ID),

    \+ prioridade_alta(ID), % O '\+' é o operador 'NÃO' (negação)

    familia(ID, _, _, M, _, _),

    M >= 4.



% Prioridade BAIXA: É elegível E não se encaixa nas categorias ALTA ou MÉDIA.

prioridade_baixa(ID) :-

    elegivel(ID),

    \+ prioridade_alta(ID),

    \+ prioridade_media(ID).



% 2.3. Regra de Cálculo de Cestas Sugeridas (1 cesta para cada 3 membros)

% Arredonda o número de cestas para cima.

cesta_sugerida(ID, Quantidade) :-

    familia(ID, _, _, Membros, _, _),

    Quantidade is ceiling(Membros / 3).





% -------------------------------------------------------

% 3. CONSULTA PRINCIPAL (Para ver o status completo da família)

% -------------------------------------------------------



% Predicado que agrupa todas as informações de uma família.

status_familia(ID, Elegibilidade, Prioridade, QtdCestas) :-

    % 1. Verifica Elegibilidade:

    (   elegivel(ID)

    ->  Elegibilidade = 'Sim'

    ;   Elegibilidade = 'Nao (Renda Alta)'

    ),



    % 2. Define Nível de Prioridade (somente se for elegível):

    (   Elegibilidade = 'Sim'

    ->  (   prioridade_alta(ID)    -> Prioridade = 'ALTA'

        ;   prioridade_media(ID)   -> Prioridade = 'MEDIA'

        ;   prioridade_baixa(ID)   -> Prioridade = 'BAIXA'

        )

    ;   Prioridade = 'Nao Aplicavel'

    ),



    % 3. Sugere a quantidade de cestas (somente se for elegível):

    (   Elegibilidade = 'Sim'

    ->  cesta_sugerida(ID, QtdCestas)

    ;   QtdCestas = 0

    ).****
