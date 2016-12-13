Documento Visão
-------
versão 1.2

#Introdução
 **1. Finalidade**

O atual cenário de desenvolvimento de software e caracterizado por mudanças constantes e e cada vez mais necessidades de usuários que com o passar dos anos ficaram mais exigentes afim de melhores sistemas que atendam suas necessidades, neste cenário de desenvolvimento conturbado e confuso quase sempre pequenas e medias empresas de software não seguem nenhuma prática de documentação por falta de tempo e até mesmo de conhecimento de como aplicar essas práticas.
   Este trabalho visa propor um sistema que tenha padrões de documentação que possa fazer o registro dos requisitos funcionais e não-funcionais, com modelos de documentos, que poderão ser utilizados para documentar o software a ser construído e sustentado.

  **2. Escopo**

Apoiar com padrões de documentação o ciclo de vida de um software desenvolvido por qualquer empresas de desenvolvimento de software. Isso inclui a documentação dos requisitos funcionais, não-funcionais, planos de gerencia de configuração, e outros mais de acordo com a necessidade do projeto.Apoiar também a sustentação do software em questão, com as praticas de documentação de solicitações de mudança, controle de chamados e etc.

  **3. Definições, Acrônimos e Abreviações.**

#Posicionamento
  **1. Oportunidade de negocio**

Este software e uma iniciativa coletiva a ser usada como instrumento de avaliação na matéria de Métodos e Ferramentas para **MÉTODOS E FERRAMENTAS DE ENGENHARIA DE SOFTWARE/Prof.Me. Otávio Calaça Xavier/2016-2/INF-UFG**, porém visamos também chegar a um software estável a ponto de ser usado em produção pelas empresas de software que tenham interesse em melhorar suas práticas de documentação.
     Acreditamos que o mesmo possa vim a receber contribuições, e também visamos que o mesmo possa ser acessível pelas mais diversas empresas, por isso este software e licenciado sob a GPLv3, que da livres direitos de uso do software.

 **2. Relato do problema**

Desenvolver um software que apoie pequenas e médias empresas a documentar seus sistemas, de maneira que seja flexível ao ponto de empresas com ou sem uma estrutura de processos possam usufruir do software.

#Descrição dos Atores

<table>
  <tr>
	<td>Ator</td>
	<td>Interesses</td>
  </tr>
  <tr>
    <td>
		1. Engenheiro de Requisitos
    </td>
    <td>
		Pessoa na empresa responsável por levantar os requisitos funcionais e não-funcionais, 
		geralmente esse ator pode ser o dono da empresa e ate mesmo o desenvolvedor 
		mais velho(na organização) ou que mais conhece o negócio. Porém independentemente de quem 
		ocupe o cargo, as necessidades são as mesmas, e seguem listadas abaixo.:
		<table>
			<tr>
				<td>nº</td>
				<td>Necessidade</td>
				<td>Descrição</td>
		   </tr>
		   <tr>
			 <td>01</td>
			 <td>Documentar Requisitos Funcionais</td>
			 <td>Documentar requisitos funcionais de maneira que as regras de negócio possam ser facilmente compreendidas pelos cliente da documentação.</td>
		  </tr>

			<tr>
			  <td>02</td>
			  <td>Documentar Requisitos Não-Funcionais</td>
			  <td>Documentar requisitos não-funcionais de maneira que as regras de negócio possam ser facilmente compreendidas pelos cliente da documentação.</td>
			</tr>
			<tr>
			  <td>03</td>
			  <td>Gerenciar o Controle de Mudanças</td>
			  <td>Prover ferramentas de histórico e versionamento de documentos que possam ser utilizadas para gerenciar as mudanças.</td>
			</tr>
		</table>
	</td>
  </tr>
  <tr>
	<td>2. Líder Técnico</td>
	<td>
			Dados as mais diversas composições de equipes de desenvolvimento de software, 
		principalmente em empresas que não uma estrutura de processos bem definida. 
			O papel do líder técnico, e ser a pessoa que mais entende das tecnologias envolvidas 
		para a construção do produto.
			As principais preocupações desse profissional e entregar um software funcionando 
		conforme o esperado e que atenda as expectativas do cliente. Principal cliente dos 
		documentos produzidos, pelo Eng. de Requisitos e  também principal interessado na 
		rastreabilidade desses documentos com o que foi produzido por ele e sua equipe se for o caso. 
			Outro ponto importante e que geralmente esse profissional geralmente e quem cria a 
		arquitetura do software em questão, sendo assim seria de grande aproveito se o sistema 
		pudesse fornecer meios do Líder técnico documentar suas idéias.
	</td>
  </tr>
  <tr>
	<td>3. Analista de Testes</td>
	<td>
			Documentar casos de teste, cliente dos documentos produzidos pelo 
		Engenheiro de Requisitos, visa documentar seus casos de teste e 
		manter uma rastreabilidade do mesmo com os requisitos e com o os 
		componentes de software respectivos.
                (Nota.: Sabemos que a maioria das organizações não seguem técnicas bem estabelecidas de testes. Porém com o surgimento da Integração Contínua acreditamos que prover esse apoio serve com incentivo a adoção de teste na organização. )
	</td>
  </tr>
</table>
`