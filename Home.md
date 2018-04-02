# ![logo](http://www.senacrs.com.br/imagens/logo_fecomercio_senac.png)

# **Imóveis Admin**

## Sistema de gerenciamento de imóveis

**Curso:** Análise e Desenvolvimento de Sistemas

**Discente:** André Maia Roveda da Silva

**Orientador:** Prof. Me. Angelo Gonçalves da Luz

**E-mail:** andremaia167@gmail.com

## Motivação/Justificativa

O ramo imobiliário, além de ser um mercado altamente lucrativo, podemos dizer que é um ramo que 
está sempre em alta, ou seja, que nunca "para", uma vez que muitas pessoas estão buscando novos 
lares, outras se tornando independentes, outras montando negócios.
Para atender essa demanda existem empresas denominadas imobiliárias, que servem de 
intermediárias entre compradores e vendedores, locadores e locatários, facilitando a 
movimentação deste mercado.
Enquanto isso, também há pessoas (físicas, não empresas) que atuam nesse ramo de forma 
profissional, obtendo lucros em cima de compras, vendas e alugueis de imóveis.
Agora, fazendo uma relação desta área com a área da informática, há muitos sistemas 
desenvolvidos especificamente para as imobiliárias, porém há poucos (talvez muito poucos) 
voltados para aqueles que trabalham administrando os seus imóveis, no entanto, a criação de um 
sistema (possivelmente para um cliente específico) que realizasse essa função seria 
interessante, uma vez que essas pessoas costumam utilizar blocos de papel para este fim, o que é um meio muito menos preciso e eficaz para controlar essas ações.

## Objetivos

### Geral

Desenvolver um sistema web e um aplicativo Android para pessoas que atuam no gerenciamento de imóveis, ou 
seja, em compras, vendas e alugueis; permitindo que ela possa controlar suas ações e seu lucro de forma prática e eficaz.

### Específicos

* Analisar o que o usuário necessita
* Criar diagramas (casos de uso e ER)
* Aprofundar conhecimento em PHP/Laravel e Android
* Desenvolver o sistema (web)
* Desenvolver web service para acesso pelo app
* Desenvolver o app Android
* Testar e corrigir bugs
* Documentar o sistema
* Hospedar o sistema na web
* Escrever artigo

## Requisitos

### Funcionais

* [RF 001] O usuário poderá visualizar lista de imóveis
* [RF 002] O usuário poderá visualizar lucro gerado
* [RF 003] O usuário poderá realizar/visualizar compras
* [RF 004] O usuário poderá realizar/visualizar vendas
* [RF 005] O usuário poderá realizar/visualizar locações
* [RF 006] O usuário poderá cadastrar/alterar/visualizar dados de um imóvel
* [RF 007] O usuário poderá cadastrar/alterar/visualizar dados de um inquilino
* [RF 008] O usuário poderá alterar status de imóvel (ocupado, desocupado)
* [RF 009] O usuário poderá controlar pagamentos (se estão em dia)
* [RF 010] O usuário poderá enviar relatórios de erros/bugs ao administrador
* [RF 011] O administrador poderá visualizar as informações dos usuários (nome, telefone, email)
* [RF 012] O administrador poderá receber relatórios de erros dos usuários
* [RF 013] O administrador poderá cadastrar/alterar/visualizar dados de outro administrador

### Não-funcionais

* [RNF 001] O servidor que hospeda o sistema deverá utilizar o framework Laravel 5
* [RNF 002] O servidor que hospeda o sistema deverá utilizar o Bootstrap 4
* [RNF 003] O aplicativo deverá estar sincronizado com o sistema web
* [RNF 004] O aplicativo deverá ter acesso a internet
* [RNF 005] O usuário necessitará autenticação para acesso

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
			<td>Analisar o que o usuário necessita</td>
                        <td>0</td>
                        <td>0</td>
                        <td>0</td>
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
                        <td>0</td>
                        <td>0</td>
                        <td>0</td>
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
                        <td>0</td>
			<td>0</td>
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
			<td>0</td>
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
			<td>Hospedar o sistema na web</td>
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
* 0 : Tarefa em andamento
* ! : Tarefa em atraso