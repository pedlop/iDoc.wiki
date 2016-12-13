Processo de Levantamento dos Requisitos
-----
versão 1.2

###Sobre o Processo
Todo projeto de software passa pela fase de elicitação de requisitos, sendo de suma importância que todos os membros da equipe o intendimento do projeto, as expectativas envolvidas, o que se espera do software a ser construído.

Com a adoção do Scrum como técnica para gerenciamento de projetos, achamos que a adoção da técnica de história de usuário seria a que melhor encaixaria em nosso processo de desenvolvimento. Temos então como entrada para esse processo as tarefas que já foram elicitadas para um Sprint.

Com base em cada tarefa devemos montar a história de usuário com a funcionalidade, descrita. E com estas histórias devemos montar os **Casos de Uso**, que servirão de insumo para nosso processo de Arquitetura e Design, casos de uso podem anteder uma o mais histórias de usuário sendo estes refinados se preciso no processo de arquitetura.

###Template
* Abaixo segue templates de dos documentos produzidos nesta etapa. Sendo eles a **FICHA DE HISTÓRIA DE USUÁRIO** & **CASO DE USO**.


**História de Usuário**


Codigo Historia | Título | Descrição
----------------|--------|----------
HU-01| Historia Gerente - Cadastar Produto. | Eu como gerente desejo que o sistema atenda ao cadastro detalhado de produtos em meu estabelecimento.


-------------------------------------------------------------------

**Caso de Uso**

Nome Caso Uso:| Descrição única do caso de uso.
--------------|-------------------------------
**Código Único:**|**CSU - 010**
**Sumário**|**Pequena descrição do caso uso. No máximo duas frases.**
**Ator Primário:**|**Ator principal do caso de uso em questão, ator que inicia o caso de uso.**
**Ator Secundário:**|**Nomes dos demais participantes do caso de uso se existirem.**
**Pré-Condições:**|**Pode haver alguns casos de uso cuja realização não faz sentido em qualquer momento, mas ao contrário, somente quando o sistema está em um determinado estado com certas propriedades.Uma pré-condição de um caso de uso define que hipóteses são assumidas como verdadeiras para que o caso de uso tenha início. Por exemplo, "O cliente deve estar identificado no sistema."**
**Fluxo Principal:**|**Corresponde à descrição da sequencia de passos do fluxo principal. O fluxo principal descreve o que normalmente acontece o caso de uso é realizado. Toda descrição de caso de uso deve ter um item descrevendo dos fluxo principal. O texto descritivo desse fluxo (assim como dos fluxos e de exceção, descritos a seguir) deve ser claro e conciso. Além disso, nessa descrição, o modelador deve se ater ao domínio do problema, e não à solução deste. Portanto, o jargão computacional não devem ser utilizado na descrição de casos de uso; ao contrário, casos de uso devem ser escritos do ponto de vista do usuário e usando a terminologia deste. Essa dica vale igualmente para os fluxos alternativos e de exceção.**
**Fluxos Alternativos:**|**Esses fluxos podem ser utilizados para descrever o que acontece quando o ator faz uma escolha alternativa, diferente da descrita no fluxo principal, para alcançar o seu objetivo. Fluxos alternativos também podem ser utilizados para descrver situações de escolha exclusivamente entre si (em que há diversas alternativas e somente uma deve ser realizada ).**
**Fluxos de Exceção:**|**Correspondem à descrição das situações de exceção, que descrevem o que acontece quando algo inesperado ocorre na interação entre ator e caso de uso(por exemplo, quando um usuário realiza alguma ação inválida). A importância de fluxos de exceção está no fato de podermos considerar situações não usuais, a partir das quais o sistema pode se recuperar (contornar a situação ) ou pode cancelar a realização da operação. Um fluxo de exceção possui algumas características importantes, listadas a seguir. 1.- Representa um erro de operação durante o fluxo do caso de uso. 2.- Não tem sentido fora do contexto de uso no qual ocorre. 3.- Deve indicar em que passo o caso de uso continua ou, conforme for, indicar explicitamente que o caso de uso termina.**
**Pós-condições:**|**Em alguns casos, em vez de gerar um resultado observável, o estado do sistema pode mudar após um caso de uso ser realizado. Esse tipo de situação é definida nesta seção. Note que uma pós-condição é um estado que o sistema alcança após o caso de uso ser realizado. A pós-condição não deve declarar como esse estado foi alcançado. Exemplos típicos de pós-condição: uma (ou mais de uma) informação ter sido modificada, removida ou criada. Pós-condições são normalmente descritas utilizando o tempo passado.**
**História de Usuário: **|**Na descrição original, de onde pegamos esse termos, livro Engenharia de Software  - Sommerville, aqui ficava-se a secção das regras de negócio, como trabalhamos com histórias de usuário e não com regras de Negócio, essa secção serve para referenciar uma ou mais histórias de usuário que o caso de uso referencia. Todo caso de uso deve ter uma história de usuário de origem.**
**Histórico: **|**Esse item da descrição do caso de uso pode declarar informações como o autor do caso de uso, a data em que ele foi criado, além de eventuais modificações no seu conteúdo.**
**Notas de Implementação:**|**Na descrição dos fluxos (principal, alternativos e de exceção) de um caso de uso, o objetivo é manter a narrativa em alto nível e utilizar a terminologia do domínio do negócio. Entretanto, ao realizar tais descrições, pode vir à mente do autor do caso de uso algumas considerações relativas à implementação desse caso de uso. A secção notas de implementação serve para capturar essas ideias. Note que essa seção não é a especificação da solução para implementar um caso de uso. Ela serve tão somente para capturar idéias de implementação relevantes que passaram pela cabeça do autor do caso de uso enquanto o está descrevendo.**

###Papel

É papel da engenharia de requisitos, manter de maneira sistemática atualizada, as tabelas de rastreabilidade entre as histórias de usuário, e os casos de uso. Segue abaixo o  templete a ser usado como guia.

Código História Usuário|CS01|CS02|CS03|CS04|CS05|CS06|CS07|CS08|CS09|CS-10
-----------------------|----|----|----|----|----|----|----|----|----|----
HU-1|X|----|----|----|----|----|----|----|----|----
HU-2|----|X|----|----|----|----|----|----|----|----
HU-3|----|----|X|----|----|----|----|----|----|----
HU-4|----|----|----|X|----|----|----|----|----|----
HU-5|----|----|----|----|X|----|----|----|----|----
HU-6|----|----|----|----|----|X|----|----|----|----
HU-7|----|----|----|----|----|----|X|----|----|----
HU-8|----|----|----|----|----|----|----|----|----|----
HU-9|----|----|----|----|----|----|----|----|X|----
HU-10|----|----|----|----|----|----|----|----|----|X
HU-11|----|----|----|----|----|----|----|----|----|X


-----------------------------------------
![Requisitos](https://github.com/pedlop/iDoc/blob/master/Fluxo%20dos%20Processos/BMPN_Analise.png?raw=true)

