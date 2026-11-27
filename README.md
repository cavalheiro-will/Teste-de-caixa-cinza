Testes Caixa Cinza - API de Autenticação

Introdução

Este projeto foi desenvolvido como parte de uma atividade acadêmica sobre testes de caixa cinza em APIs de autenticação.

Foram utilizadas as ferramentas Supabase, Postman e GitHub para configurar um ambiente de autenticação, realizar requisições HTTP e validar o comportamento da API diante de diferentes situações.

Objetivo da Atividade

O objetivo desta atividade é compreender e aplicar testes de caixa cinza em APIs de autenticação, verificando o funcionamento do login, a validação de credenciais e as respostas retornadas pelo servidor.

Também tem como objetivo desenvolver conhecimentos sobre requisições HTTP, códigos de status, cabeçalhos e respostas JSON.

Configuração do Supabase

Foi utilizado o Supabase para criar um ambiente de autenticação de usuários.

Primeiramente, foi criado um projeto na plataforma. Em seguida, foi habilitada a autenticação por e-mail e senha e cadastrado um usuário para realizar os testes.

Foram obtidas as seguintes informações:

Plataforma: Supabase Tipo de autenticação: E-mail e senha Nome do projeto: API do projeto cavalheiro-will URL: Configurada no ambiente do Postman API Key: Chave pública do projeto

O objetivo dessa configuração foi disponibilizar uma API de autenticação para verificar o comportamento do sistema diante de credenciais válidas e inválidas.

Evidências

Os prints da configuração estão disponíveis em pasta prints/supabase/.

Configuração do Postman

Foi utilizado o Postman Desktop para executar as requisições HTTP.

Foi criado um Workspace chamado Testes API Supabase, utilizado para organizar as requisições.

Também foi criado um Ambiente chamado Supabase - Testes, contendo as seguintes variáveis:

Variável Descrição base_url URL do projeto Supabase api_key Chave pública da API email E-mail do usuário cadastrado senha Senha do usuário cadastrado

Essas variáveis ​​facilitam a execução dos testes e permitem alterar os dados de autenticação sem modificar toda a requisição.

Configuração das Requisições

Foi criada uma requisição utilizando o método HTTP POST.

Ponto final utilizado:

/auth/v1/token?grant_type=password

URL completa:

{{base_url}}/auth/v1/token?grant_type=password

Cabeçalhos utilizados: Cabeçalho Valor apikey {{api_key}} Authorization Bearer {{api_key}} Content-Type application/json Corpo JSON json { "email": "{{email}}", "password": "{{password}}" }

A requisição tem como objetivo verificar se as credenciais informadas pertencem a um usuário cadastrado e realizar sua autenticação.

Execução dos Testes

Foram definidos cinco cenários de testes para verificar o funcionamento da API.

Cenários executados ID Cenário Entrada utilizada Resultado esperado Resultado obtido Status CT001 Login válido E-mail e senha corretos HTTP 200 e token de acesso HTTP 200 OK, com access_token, refresh_token e dados do usuário OK CT002 Senha incorreta E-mail correto e senha errada Erro de autenticação HTTP 400 Bad Request, invalid_credentials ("Invalid login credentials") OK CT003 Usuário inexistente E-mail não cadastrado Acesso negado HTTP 400 Bad Request, invalid_credentials ("Invalid login credentials") OK CT004 Campos vazios E-mail e senha vazios Erro de validação HTTP 400 Bad Request, validation_failed ("missing email or phone") OK CT005 Credenciais inválidos E-mail e senha inválidos Mensagem de erro HTTP 400 Bad Request, invalid_credentials ("Invalid login credentials") OK

Durante os testes foram realizados:

Códigos de status HTTP. Respostas retornadas em JSON. Mensagens de erro. Retorno do token de acesso. Comportamento de autenticação. Evidências

As prints das execuções estão disponíveis em pasta prints/testes/.

Registro dos Testes

Os testes foram registrados em uma planilha Excel, contendo:

Identificação do teste. Cenário. Entrada utilizada. Resultado esperado. Resultado obtido. Status. Observações.

A planilha permite organizar os resultados e identificar possíveis falhas durante a execução.

Arquivo: planilha/registro-testes.xlsx.

Resultados Obtidos

Os resultados foram analisados ​​após a execução das requisições no Postman.

Foram avaliados os códigos HTTP, as respostas JSON e as mensagens retornadas pela API.

Os resultados individuais de cada cenário são registrados na tabela de execução dos testes e na planilha disponibilizada no repositório.

No login válido (CT001), a API respondeu com HTTP 200 e retornou o access_token, o refresh_token e os dados do usuário. Nos cenários de senha incorreta (CT002), usuário inexistente (CT003) e credenciais inválidas (CT005), a API respondeu com HTTP 400 e a mensagem "Invalid login credentials", sem retornar token. No cenário de campos vazios (CT004), a API respondeu com HTTP 400 e o erro validation_failed ("missing email or phone"). Todos os cenários apresentaram o resultado esperado e nenhuma falha de autenticação foi identificada.

Conclusão

A realização desta atividade permitiu compreender na prática o funcionamento de uma API de autenticação e a importância dos testes de caixa cinza.

Com o Supabase foi possível configurar um ambiente de autenticação por e-mail e senha. Por meio do Postman foram realizadas requisições HTTP para verificar o comportamento da API em diferentes cenários.

A atividade também possibilitou compreender a importância dos códigos de status HTTP, dos cabeçalhos e das respostas JSON na validação de uma API.

Os testes foram desenvolvidos para identificar possíveis falhas de autenticação e verificar se o sistema responde corretamente diante de diferentes entradas.

Os testes foram executados corretamente e a autenticação funcionou conforme o esperado: o login válido retornou o token de acesso e todas as tentativas inválidas foram rejeitadas. Uma dificuldade foi distinguir os cenários pelas respostas, já que senha incorreta, usuário inexistente e credenciais inválidas retornam a mesma mensagem genérica, o que protege contra a descoberta de usuários cadastrados, mas dá menos detalhes para depuração. Como melhorias, a API poderia retornar HTTP 401 em falhas de autenticação, validar o formato do e-mail e limitar tentativas de login, e os testes poderiam ser automatizados no Postman.

Aluno: Willas Cavalheiro Araujo Lacerda - Curso: Análise e Desenvolvimento de Sistemas - Disciplina: UX/UI Testes de Software - Professor: Fabricio Tonetto -  Data: 27/11/2026
