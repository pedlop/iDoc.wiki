Casos de Uso
------
versão 2.0

######Documento com todos os casos de uso do projeto, onde cada é proveniente de uma história de usuário.

######O Número do Caso de Uso Informado abaixo se dá pelo número da História de Usuário. Por exemplo, a HU01 se relaciona com o CSU01.

_Nome Caso Uso_| _Descrição única do caso de uso_
--------------|-------------------------------
**Código Único:**|**CSU - 01.1**
**Sumário**|**O caso de uso 1.1 tem a finalidade de mostrar o passo a passo para um cadastro de projeto.**
**Ator Primário:**|**Usuário com permissão de gerência para realizar cadastro de projetos.**
**Ator Secundário:**|
**Pré-Condições:**|**O usuário deverá estar devidamente logado no sistema, para que o mesmo seja identificado como alguém que tem permissão para tal.**
**Fluxo Principal:**|**1.1.1 - Na página principal do sistema, o usuário irá clicar na opção de cadastro de projeto.**</br>**1.1.2 - O sistema irá solicitar o preenchimento e escolha dos dados do projeto.**</br>**1.1.3 - Após determinado as especificações do projeto desejado, usuário irá salvar dados do projeto.**</br>**1.1.4 - Sistema apresentará o projeto solicitado pelo usuário para que ele inicie suas atividades principais.**
**Fluxos Alternativos:**|
**Fluxos de Exceção:**|**1.1.1 - Quando usuário tenta salvar o projeto, sistema informa que há dados necessários para o cadastro que não foram preenchidos**</br>**1.1.2 - Usuário preenche os dados necessários e salva os dados**</br>**1.1.3 - O sistema volta para o passo 1.1.4 do fluxo principal.**
**Pós-condições:**|
**Histórico: **|
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 01.2**
**Sumário**|**O caso de uso 1.2 tem a finalidade de mostrar o passo a passo para a atribuição de uma tarefa um determinado funcionário.**
**Ator Primário:**|**Usuário com permissão de gerência para realizar atribuição de tarefas para os funcionários da empresa.**
**Ator Secundário:**|
**Pré-Condições:**|**O usuário deverá ter um projeto cadastrado.**
**Fluxo Principal:**|**1.2.1 - Na tela de escolha dos projetos já cadastrados, o usuário irá selecionar o projeto desejado.**</br>**1.2.2 - O sistema irá apresentar as informações do sistema escolhido pelo usuário, assim como as opção de atribuição de tarefas.**</br>**1.2.3 - Após selecionar a opção desejada, usuário irá escolher o funcionário em questão, assim como vincular uma atividade para o mesmo.**</br>**1.2.4 - Sistema enviará um notificação para o usuário do funcionário requerido para a atividade a cerca de tais assuntos.**
**Fluxos Alternativos:**|
**Fluxos de Exceção:**|**1.2.1 - Usuário não encontra funcionário na lista de funcionários da empresa.**</br>**1.2.2 - Sistema apresenta a opção de cadastro de usuário.**</br>**1.2.3 - Usuário realiza o cadastro do funcionário para o sistema e volta ao passo 1.2.1 do fluxo principal.** 
**Pós-condições:**|
**Histórico: **|
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 01.3**
**Sumário**|**O caso de uso 1.3 tem a finalidade de mostrar o passo a passo para a visualização do calendário do projeto, ou seja, todas as atividades e suas respectivas datas, assim como funcionário atribuídos para as mesmas.**
**Ator Primário:**|**Qualquer usuário com cadastro no sistema para aquela empresa que mantém os projetos.**
**Ator Secundário:**|
**Pré-Condições:**|**Usuário deve estar logado na empresa desejada.**
**Fluxo Principal:**|**1.3.1 - Na tela principal do sistema, usuário clicará na opção de visualização do calendário, e logo após no projeto desejado.**</br>**1.3.2 - O sistema irá apresentar as informações do calendário do projeto.**
**Fluxos Alternativos:**|
**Fluxos de Exceção:**|
**Pós-condições:**|
**Histórico: **|
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 02**
**Sumário**|**O caso de uso 2.1 tem a finalidade de mostrar o passo a passo para armazenar os requisitos de um projeto.**
**Ator Primário:**|**Usuário com permissão de gerência para realizar cadastro de requisitos para um projeto.**
**Ator Secundário:**|****
**Pré-Condições:**|**O usuário deverá estar devidamente logado no sistema, assim como existir um projeto já cadastrado.**
**Fluxo Principal:**|**2.1.1 - O usuário irá selecionar o projeto desejado e também a opção de adicionar requisitos para o mesmo.**</br>**2.1.2 - O sistema irá solicitar o preenchimento dos requisitos.**</br>**2.1.3 - Após preenchido, o usuário salva os requisitos para o projeto.**
**Fluxos Alternativos:**|**Usuário deseja alterar requisitos para o projeto:**</br>**2.1.1 - Usuário irá selecionar a opção de alterar os requisitos.**</br>**2.1.2 - Sistema irá solicitar o preenchimento das novas alterações.**</br>**2.1.3 - Usuário irá preencher com as novas informações e clicar na opção de salvar.**
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|****
**Notas de Implementação:**|****
|
**Código Único:**|**CSU - 03**
**Sumário**|**O caso de uso 3.1 tem a finalidade de mostrar o passo a passo para o preenchimento dos modelos de documentação escolhidos para um projeto.**
**Ator Primário:**|**Usuário cadastrado para o projeto.**
**Ator Secundário:**|****
**Pré-Condições:**|**O usuário deverá estar devidamente logado no sistema, assim como estar na página principal do projeto selecionado.**
**Fluxo Principal:**|**3.1.1 - O usuário irá selecionar o projeto desejado, e logo após selecionar a opção de modelos de documentação para o projeto.**</br>**3.1.2 - O sistema irá apresentar uma listagem da documentação proposta para aquele tipo de projeto, assim como uma breve síntese do objetivo de cada documento.**</br>**3.1.3 - Usuário irá clicar no documento de interesse e preenchê-lo de acordo com as necessidades, salvando ao final do processo.**
**Fluxos Alternativos:**|**Alteração de documento já preenchido**</br>**3.1.1 - Usuário selecionará a opção de Documentação do Projeto (lembrando que esta é diferente da opção de modelos/templates para o projeto), onde estará presente toda a documentação já manuseada para o mesmo, e selecionará a opção de alterar projeto.**</br>**3.1.2 - Sistema apresentará documento de forma com que este possa ser alterado com as novas informações.**</br>**3.1.3 - Usuário incluirá novas informações e salvará essas alterações.**
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|****
**Notas de Implementação:**|****
|
**Código Único:**|**CSU - 04**
**Sumário**|**O sistema controla o versionamento dos documentos inseridos no projeto**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Sistema**
**Pré-Condições:**|**Estar implementadas as histórias de usuário HU-01 e HU-02**
**Fluxo Principal:**|**O usuário acessa um documento específico e tem acesso a todas as versões do mesmo.**
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Lucas Vinicios, Dezembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 05.1**
**Sumário**|**O sistema permite auditar cada alteração realizada em um documento**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Sistema**
**Pré-Condições:**|**Estar implementadas as histórias de usuário HU-04 e o CSU-04**
**Fluxo Principal:**|**1.1 O usuário (com devida permissão) acessa e audita as alterações pedentes de aprovação. 1.2 Caso esteja de acordo,clica no botão aprovar e ela será incorporada ao documento. 1.3 Caso contrário, o usuário clica no botão Rejeitar.**
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Lucas Vinicios, Dezembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 05.2**
**Sumário**|**O sistema permite realizar o upload de arquivos que estão relacionados à documentação do projeto.**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Sistema**
**Pré-Condições:**|**Estar implementadas as histórias de usuário HU-01.**
**Fluxo Principal:**|**O usuário adiciona arquivos à uma pasta dentro do projeto no sistema.**
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Lucas Vinicios, Dezembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 06**
**Sumário**|**O sistema exibe os documentos necessários para atingir o nível de projeto que o usuário implementou**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Sistema**
**Pré-Condições:**|**O sistema deve ter armazenado os documentos necessários para cada nível que será implementado**
**Fluxo Principal:**|**1.1 O usuário seleciona um nível para seu projeto. 1.2 O usuário cadastra o novo projeto. 1.3 O sistema exibe os documentos mínimos necessários para aquele nível.**
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Lucas Vinicios, Dezembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 07**
**Sumário**|**O Sistema analisará o vinculo entre documentos criados para determinado Projeto e, criará uma tabela de rastreabilidade.**
**Ator Primário:**|**Novo Documento criado.**
**Ator Secundário:**|**Documentos já existentes naquele Projeto.**
**Pré-Condições:**|**Documentos já foram previamente criados no mesmo Projeto, estes documentos se correlacionam. Certas determinações e especificações dependem ou são utilizadas no Novo Documento criado.**
**Fluxo Principal:**|**O Fluxo seguirá basicamente com os passos em que o usuário do Sistema irá criar um Novo Documento para seu Projeto e a própria ferramenta, visando funcionalidades ligadas com as dependências entre documentos existentes e sugeridas para o MPS.BR, por exemplo, cria uma tabela ligando estes documentos para tornar esta relação rastreável.**
**Fluxos Alternativos:**|**A1) Quando um Novo Documento é criado e ele é o primeiro documento do Projeto, a ferramenta não irá realizar nenhum procedimento, devido ao fato de que não há outro documento para se relacionar.</br>A2) Quando um Novo Documento é criado e este não tem nenhum vínculo com o(s) documento(s) criado(s) anteriormente.**
**Fluxos de Exceção:**|**A ferramenta pode não estar totalmente configurada para identificar os documentos com inter-ligação.**
**Pós-condições:**|**Uma tabela é montada indicando a correlação entre os documentos de acordo com o Projeto montado. Por exemplo, a relação entre o documento de Requisitos e o Documento de Casos de Uso.**
**Histórico: **|**Pedro Victor , Novembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 08**
**Sumário**|**A Ferramenta se apoia em um sistema em que são atríbuidas tarefas para os funcionários nos Documentos criados ou a criar.**
**Ator Primário:**|**Tarefas atríbuidas no sistema pelo Chefe.**
**Ator Secundário:**|**Responsáveis por realizar cada tarefa.**
**Pré-Condições:**|**A ferramenta é capaz de se integrar a uma ferramenta com a metódo Kanban, por exemplo, o Trello ou, a própria ferramenta sirva como tal método.**
**Fluxo Principal:**|**O chefe da equipe cria e distribui as tarefas na ferramenta com Kanban.**
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Pedro Victor , Novembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 09**
**Sumário**|**As tarefas atribuidas no Kanban serão colocadas sobre controle de rastreabilidade conforme funcionalidades finalizadas.**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Tarefas a fazer (no Kanban) e Funcionalidades prontas.**
**Pré-Condições:**|**A ferramenta já possui um sistema Kanban e o usuário tem a possibilidade de ativar a rastreabilidade da tarefas do Kanban no Projeto.**
**Fluxo Principal:**|**O usuário escolhe ativar a rastreabilidade das tarefas e cada tarefa se liga à sua respectiva funcionalidade ou execução feita.**
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Pedro Victor , Dezembro de 2016.**
**Notas de Implementação:**|