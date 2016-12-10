# Casos de Uso

#####Documento com todos os casos de uso do projeto, onde cada é proveniente de uma história de usuário.
#####O Número do Caso de Uso Informado abaixo se dá pelo número da História de Usuário. Por exemplo, a HU01 se relaciona com o CSU01.
_Nome Caso Uso_| _Descrição única do caso de uso_
--------------|-------------------------------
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
**Código Único:**|**CSU - 05**
**Sumário**|**O sistema permite auditar cada alteração realizada em um documento**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Sistema**
**Pré-Condições:**|**Estar implementadas as histórias de usuário HU-04 e o CSU-04**
**Fluxo Principal:**|**1.1 O usuário (com devida permissão) acessa e audita as alterações pedentes de aprovação. 
                       1.2 Caso esteja de acordo,clica no botão aprovar e ela será incorporada ao documento. 
                       1.3 Caso contrário, o usuário clica no botão Rejeitar. **
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Lucas Vinicios, Dezembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 06**
**Sumário**|**O sistema permite realizar o upload de arquivos que estão relacionados à documentação do projeto.**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Sistema**
**Pré-Condições:**|**Estar implementadas as histórias de usuário HU-01.**
**Fluxo Principal:**|**O usuário adiciona arquivos à uma pasta dentro do projeto no sistema.  **
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Lucas Vinicios, Dezembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 07**
**Sumário**|**O sistema exibe os documentos necessários para atingir o nível de projeto que o usuário implementou**
**Ator Primário:**|**Usuário.**
**Ator Secundário:**|**Sistema**
**Pré-Condições:**|**O sistema deve ter armazenado os documentos necessários para cada nível que será implementado**
**Fluxo Principal:**|**1.1 O usuário seleciona um nível para seu projeto.
		       1.2 O usuário cadastra o novo projeto.
		       1.3 O sistema exibe os documentos mínimos necessários para aquele nível.**
**Fluxos Alternativos:**|****
**Fluxos de Exceção:**|****
**Pós-condições:**|****
**Histórico: **|**Lucas Vinicios, Dezembro de 2016.**
**Notas de Implementação:**|
|
**Código Único:**|**CSU - 08**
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
**Código Único:**|**CSU - 09**
**Sumário**|**A Ferramenta se apoia em um sistema em que são atríbuidas tarefas para os funcionários nos Documentos criados ou a criar.**
**Ator Primário:**|**Tarefas atríbuidas no sistema pelo Chefe.**
**Ator Secundário:**|**Responsáveis por realizar cada tarefa.**
**Pré-Condições:**|**A completar.**
**Fluxo Principal:**|**A completar.**
**Fluxos Alternativos:**|**A completar.**
**Fluxos de Exceção:**|**A completar.**
**Pós-condições:**|**A completar.**
**Histórico: **|**Pedro Victor , Novembro de 2016.**
**Notas de Implementação:**|