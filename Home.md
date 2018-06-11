# ![logo](http://www.senacrs.com.br/imagens/logo_fecomercio_senac.png)

# **Imóveis Admin**

## Sistema de Gerenciamento de  ̶I̶m̶ó̶v̶e̶i̶s̶  +Alugueis

**Curso:** Análise e Desenvolvimento de Sistemas

**Discente:** André Maia Roveda da Silva

**Orientador:** Prof. Me. Angelo Gonçalves da Luz

**E-mail:** andremaia167@gmail.com

## Motivação/Justificativa

O ramo imobiliário, além de ser um mercado altamente lucrativo, pode-se dizer que é um ramo que 
está sempre em alta, ou seja, que nunca "para", uma vez que muitas pessoas estão buscando novos 
lares, outras se tornando independentes, outras montando negócios.
Para atender essa demanda existem empresas denominadas imobiliárias, que servem de 
intermediárias entre compradores e vendedores, locadores e locatários, facilitando a 
movimentação deste mercado.
Enquanto isso, também há pessoas (físicas, não empresas) que atuam nesse ramo de forma 
profissional, obtendo lucros em cima de compras, vendas e +principalmente+ alugueis de imóveis.

Agora, fazendo uma relação desta área com a área da informática, há muitos sistemas 
desenvolvidos especificamente para as imobiliárias, porém há poucos (talvez muito poucos) 
voltados para aqueles que trabalham administrando os seus  ̶i̶m̶ó̶v̶e̶i̶s̶  +alugueis+ de forma **autônoma**, no entanto, a criação de um 
sistema (possivelmente para um cliente específico) que realizasse essa função seria 
interessante, uma vez que essas pessoas costumam utilizar blocos de papel para este fim, o que é um meio muito menos preciso e eficaz para controlar essas ações.

## Objetivos

### Geral

Desenvolver um sistema web e um aplicativo _Android_ para pessoas que atuam no gerenciamento de imóveis, ou 
seja,  ̶e̶m̶ ̶c̶o̶m̶p̶r̶a̶s̶,̶ ̶v̶e̶n̶d̶a̶s̶ ̶e̶ ̶a̶l̶u̶g̶u̶e̶i̶s̶ , +que lucram com seus alugueis+; permitindo que ela possa controlar suas ações e seu lucro de forma prática e eficaz.

### Específicos

A seguir é apresentado os objetivos específicos do projeto:

* Levantar requisitos de usuário
* Criar diagramas (casos de uso e _ER_)
* Aprofundar conhecimento nas tecnologias (_PHP/Laravel_ e _Android_)
* Desenvolver área administrativa do sistema
* Desenvolver _CRUDs_ do sistema
* Desenvolver relações entre entidades (chaves estrangeiras)
* Hospedar o sistema na web
* Desenvolver web service de leitura (_select_) para acesso pelo _app_
* Desenvolver web service de gravação (_insert_) para acesso pelo _app_
* Desenvolver as telas (_activies_) do _app Android_
* Desenvolver o _back-end_ (conexão com web service) do _app Android_
* Testar e corrigir bugs
* Documentar o sistema
* Escrever artigo

## Requisitos

### Funcionais

A seguir está a lista dos requisitos funcionais do sistema:

* [RF 001] O usuário visualizar a lista dos seus imóveis
* [RF 002] O usuário poderá visualizar o lucro gerado
* ̶[̶R̶F̶ ̶0̶0̶3̶]̶ ̶O̶ ̶u̶s̶u̶á̶r̶i̶o̶ ̶p̶o̶d̶e̶r̶á̶ ̶g̶e̶r̶e̶n̶c̶i̶a̶r̶ ̶t̶r̶a̶n̶s̶a̶ç̶õ̶e̶s̶ ̶(̶c̶o̶m̶p̶r̶a̶s̶ ̶e̶ ̶v̶e̶n̶d̶a̶s̶)̶
* ̶[̶R̶F̶ ̶0̶0̶4̶]̶ ̶O̶ ̶u̶s̶u̶á̶r̶i̶o̶ ̶p̶o̶d̶e̶r̶á̶ ̶g̶e̶r̶e̶n̶c̶i̶a̶r̶ ̶c̶o̶m̶p̶r̶a̶d̶o̶r̶e̶s̶ ̶e̶ ̶v̶e̶n̶d̶e̶d̶o̶r̶e̶s̶
* [RF 005] O usuário poderá gerenciar locações
* [RF 006] O usuário poderá gerenciar dados de um imóvel
* [RF 007] O usuário poderá gerenciar dados de um locador (inquilino, empresa)
* [RF 008] O usuário poderá gerenciar os fiadores dos inquilinos
* [RF 009] O usuário poderá alterar status de imóvel (ocupado, desocupado)
* [RF 010] O usuário poderá controlar pagamentos (se estão em dia)
* [RF 011] O usuário poderá gerenciar condomínios
* [RF 012] O usuário poderá gerenciar as imobiliárias responsáveis pelos condomínios
* [RF 013] O usuário poderá gerenciar as despesas geradas pelos imóveis
* [RF 014] O usuário poderá gerenciar as multas geradas por atraso de pagamento ou cancelamento de contrato
* [RF 015] O usuário poderá enviar relatórios de erros/bugs ao administrador/desenvolvedor
* [RF 016] O administrador poderá visualizar as informações dos usuários (nome, telefone, email)
* [RF 017] O administrador poderá receber relatórios de erros dos usuários
* [RF 018] O administrador poderá gerenciar dados de outro administrador

### Não-Funcionais

A seguir estão os requisitos não-funcionais do sistema:

* [RNF 001] O servidor que hospeda o sistema deverá utilizar o _framework Laravel 5_
* [RNF 002] O servidor que hospeda o sistema deverá utilizar o _Bootstrap 4_
* [RNF 003] O aplicativo deverá estar sincronizado com o sistema web
* [RNF 004] O sistema deverá ter acesso a internet
* [RNF 005] O usuário necessitará autenticação para acesso

## Diagramas

### Casos de Uso

A imagem abaixo apresenta o diagrama de casos de uso do projeto:

![imagem_diagrama_casos_uso_tcc](https://user-images.githubusercontent.com/31461616/40263040-705b5624-5ae3-11e8-946e-fd761a91ce63.png)

### Entidade Relacionamento

A imagem abaixo apresenta o diagrama entidade-relacionamento (ER) do projeto:

![imagem_diagrama_er_tcc](https://user-images.githubusercontent.com/31461616/40264530-4f49adbe-5afc-11e8-9d74-82706e1dddc5.png)

## Linguagens e Tecnologias do Projeto

### Linguagens

* [Java 8](https://www.java.com/pt_BR/)

* [PHP 7.2.3](https://secure.php.net/)

* [HTML 5](https://www.w3schools.com/html/)

* [CSS](https://www.w3schools.com/css/)

* [Javascript](https://www.javascript.com/)

* [SQL](https://www.w3schools.com/sql/)

### Tecnologias

* [Apache 2.4.29](https://www.apache.org/)

* [MySQL 10.1.31](https://www.mysql.com/)

* [Laravel 5.6.17](https://laravel.com/)

* [Bootstrap 4.1.0](https://getbootstrap.com/)

* [JQuery 3.3.1](https://jquery.com/)

* [Android 8.1](https://www.android.com/)

## Cronograma

<table>
	<tbody>
		<tr>
			<td> </td>
                        <td>Mar</td>
                        <td>Abr</td>
                        <td>Mai</td>
                        <td>Jun</td>
                        <td>Jul</td>
			<td>Ago</td>
			<td>Set</td>
			<td>Out</td>
			<td>Nov</td>
			<td>Dez</td>
		</tr>
<tr>
			<td>Levantar requisitos de usuário</td>
                        <td>x</td>
                        <td>x</td>
                        <td></td>
                        <td></td>
                        <td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Criar diagramas (casos de uso e ER)</td>
                        <td></td>
                        <td>x</td>
                        <td>x</td>
                        <td></td>
                        <td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Aprofundar conhecimento em PHP/Laravel e Android</td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
                        <td>0</td>
                        <td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Desenvolver área administrativa do sistema</td>
                        <td></td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
                        <td>0</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Desenvolver CRUDs do sistema</td>
                        <td></td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
                        <td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Desenvolver relações entre entidades (chaves estrangeiras)</td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
			<td>0</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Hospedar o sistema na web</td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
			<td>0</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Desenvolver web service de leitura (select) para acesso pelo app</td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td></td>
			<td></td>
		</tr>
<tr>
			<td>Desenvolver web service de gravação (insert) para acesso pelo app</td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td></td>
			<td></td>
		</tr>
<tr>
	<td>Desenvolver as telas (activies) do app Android</td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td></td>
		</tr>
<tr>
			<td>Desenvolver o back-end (conexão com web service) do app Android</td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td></td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td></td>
		</tr>
<tr>
			<td>Testar e corrigir bugs</td>
                        <td></td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
                        <td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td></td>
		</tr>
<tr>
			<td>Documentar o sistema</td>
                        <td></td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
                        <td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td></td>
		</tr>
<tr>
			<td>Escrever artigo</td>
                        <td></td>
                        <td></td>
                        <td></td>
                        <td>0</td>
                        <td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td>0</td>
			<td></td>
		</tr>
	</tbody>
</table>

Legenda:

* X : Tarefa concluída
* O : Período de realização da tarefa
* ! : Tarefa em atraso