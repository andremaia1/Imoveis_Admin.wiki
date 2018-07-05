# ![logo](http://www.senacrs.com.br/imagens/logo_fecomercio_senac.png)

# **Imóveis Admin**

## Sistema de Gerenciamento de Alugueis

**Curso:** Análise e Desenvolvimento de Sistemas

**Discente:** André Maia Roveda da Silva

**Orientador:** Me. Angelo Gonçalves da Luz

**E-mail:** andremaia167@gmail.com

## Motivação/Justificativa

O ramo imobiliário, além de ser um mercado altamente lucrativo, pode-se dizer que é um ramo que 
está sempre em alta, ou seja, que nunca "para", uma vez que muitas pessoas estão buscando novos 
lares, outras se tornando independentes, outras montando negócios.
Para atender essa demanda existem empresas denominadas imobiliárias, que servem de 
intermediárias entre compradores e vendedores, locadores e locatários, facilitando a 
movimentação deste mercado.
Enquanto isso, também há pessoas (físicas, não empresas) que atuam nesse ramo de forma 
profissional, obtendo lucros em cima de compras, vendas e alugueis de imóveis.

Agora, fazendo uma relação desta área com a área da informática, há muitos sistemas 
desenvolvidos especificamente para as imobiliárias, porém há poucos (talvez muito poucos) 
voltados para aqueles que trabalham administrando os seus alugueis de forma **autônoma**, no entanto, a criação de um 
sistema (possivelmente para um cliente específico) que realizasse essa função seria 
interessante, uma vez que essas pessoas costumam utilizar blocos de papel para este fim, o que é um meio muito menos preciso e eficaz para controlar essas ações.

## Objetivos

### Geral

Desenvolver um sistema web e um aplicativo _Android_ para pessoas que atuam no gerenciamento de imóveis, ou 
seja, que lucram com seus alugueis; permitindo que ela possa controlar suas ações e seu lucro de forma prática e eficaz.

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

## Referencial Teórico

### Mercado

Em 2017, o mercado imobiliário brasileiro foi afetado pela crise econômica, havendo uma redução no 
número de compradores devido ao endividamento da classe C, das altas taxas de juros e da baixa oferta 
de crédito.

Em tempos de crise, a tendência é que os cidadãos pensem várias vezes antes de fazer um grande investimento, o que afeta bastante o mercado imobiliário.

Agora, quando a economia retorna ao rumo de crescimento, o mercado imobiliário também volta a crescer, como é o caso das previsões para 2018.

Segundo o presidente do Sindicato da Indústria da Construção Civil do Estado de São Paulo (SindusCon-SP), José Romeu Ferraz, a redução da taxa anual de juros básicos pode contribuir na ampliação do acesso aos recursos de crédito imobiliário.

A recuperação do setor imobiliário, que começou no segundo semestre de 2017, muito se deu ao programa Minha Casa Minha Vida, que registrou atualizações nos limites de renda para se poder ter uma casa, de R$ 6.5 mil para R$ 9 mil.

Com a previsão de redução da taxa Selic para 2018, a poupança tende a ficar bem mais atrativa com a queda dos juros e produzir recursos para o setor imobiliário.

Outro fator que pode contribuir para o aquecimento do mercado imobiliário em 2018 seria a redução da inflação de 4.3% a 3.2%, conforme o Índice Nacional de Preços ao Consumidor Amplo (IPCA). Isso se dá pelo fato de a inflação refletir diretamente no poder de compra dos brasileiros, e (consequentemente) no investimento em imóveis.

### Sistemas Similares

A seguir são apresentados dois sistemas similares ao sistema que será desenvolvido, encontrados através de uma pesquisa feita no Google. Os dois sistemas têm como função a administração de imóveis e de locações, porém ambos são voltados para a utilização de empresas imobiliárias, e não de usuários comuns autônomos, o que de fato os diferencia do sistema em desenvolvimento (Imoveis Admin).

* ImobziFree

É um sistema gratuito para administração de imóveis, que permite o controle da imobiliária, desde o gerenciamento dos Contatos, Locações, Vendas até o Financeiro de modo completo. Alguns dos recursos/benefícios que o sistema apresenta são: Cadastro de imóveis ilimitado, Controle de acesso do usuário, Controle de fila de corretores, Chat interno...

![printss1tcc](https://user-images.githubusercontent.com/31461616/42010729-7495e734-7a66-11e8-99b3-5e6a095b7a8b.png)

* Uniloc

É um sistema que combina tecnologia e conhecimento do mercado imobiliário, e tem como função a administração das locações de imóveis pelas empresas imobiliárias. Apresenta como características: Facilidade para seus clientes (emissão de segunda via), Comunicação com Bancos, Administração de outros contratos de serviços, Exportação para declaração do DIMOB...

![printss2tcc](https://user-images.githubusercontent.com/31461616/42010736-7bff1c52-7a66-11e8-86a9-d8616723d523.png)

## Requisitos

### Funcionais

A seguir está a lista dos requisitos funcionais do sistema:

* [RF 001] O usuário visualizar a lista dos seus imóveis
* [RF 002] O usuário poderá visualizar o lucro gerado
* [RF 003] O usuário poderá gerenciar locações
* [RF 004] O usuário poderá gerenciar dados de um imóvel
* [RF 005] O usuário poderá gerenciar dados de um locador (inquilino, empresa)
* [RF 006] O usuário poderá gerenciar os fiadores dos inquilinos
* [RF 007] O usuário poderá alterar status de imóvel (ocupado, desocupado)
* [RF 008] O usuário poderá controlar pagamentos (se estão em dia)
* [RF 009] O usuário poderá gerenciar condomínios
* [RF 010] O usuário poderá gerenciar as imobiliárias responsáveis pelos condomínios
* [RF 011] O usuário poderá gerenciar as despesas geradas pelos imóveis
* [RF 012] O usuário poderá gerenciar as multas geradas por atraso de pagamento ou cancelamento de contrato
* [RF 013] O usuário poderá enviar relatórios de erros/bugs ao administrador/desenvolvedor
* [RF 014] O administrador poderá visualizar as informações dos usuários (nome, telefone, email)
* [RF 015] O administrador poderá receber relatórios de erros dos usuários
* [RF 016] O administrador poderá gerenciar dados de outro administrador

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

![imagemdiagramacasosusotcc](https://user-images.githubusercontent.com/31461616/42011159-98b86ff4-7a68-11e8-9cf6-94d879fb96d8.png)

### Entidade Relacionamento

A imagem abaixo apresenta o diagrama entidade-relacionamento (ER) do projeto:

![imagem_diagrama_er_tcc](https://user-images.githubusercontent.com/31461616/42185068-06dc6950-7e1e-11e8-9a4e-8eb2f0199e56.png)

## Linguagens e Tecnologias do Projeto

### Linguagens

A seguir são listadas as linguagens de programação utilizadas no desenvolvimento do sistema:

* [Java 8](https://www.java.com/pt_BR/)

* [PHP 7.2.3](https://secure.php.net/)

* [HTML 5](https://www.w3schools.com/html/)

* [CSS](https://www.w3schools.com/css/)

* [Javascript](https://www.javascript.com/)

* [SQL](https://www.w3schools.com/sql/)

### Tecnologias

A seguir são listadas as tecnologias utilizadas no desenvolvimento do sistema:

* [Apache 2.4.29](https://www.apache.org/)

* [MySQL 10.1.31](https://www.mysql.com/)

* [Laravel 5.6.17](https://laravel.com/)

* [Bootstrap 4.1.0](https://getbootstrap.com/)

* [JQuery 3.3.1](https://jquery.com/)

* [Android 8.1](https://www.android.com/)

## Telas do Sistema

A seguir são apresentadas algumas das telas que o sistema possui até o momento:

* Tela de listagem de administradores:

![print1tcc](https://user-images.githubusercontent.com/31461616/42012150-3124644c-7a6d-11e8-8d72-4339bcc36e46.png)

***

* Tela de listagem dos usuários na área administrativa:

![print2tcc](https://user-images.githubusercontent.com/31461616/42012157-3859c7ca-7a6d-11e8-98fc-20ce5fd2ffc3.png)

***

* Tela de listagem de imóveis do usuário (haverá a adição de mais um campo):

![print3tcc](https://user-images.githubusercontent.com/31461616/42012163-3cbcb386-7a6d-11e8-850d-0686af6cb013.png)

***

* Tela de visualização de um imóvel (será ajustada e com imagem do imóvel):

![print4tcc](https://user-images.githubusercontent.com/31461616/42012178-46daf35a-7a6d-11e8-9beb-6433562d89a2.png)

***

* Tela de listagem das locações do usuário (o campo "locatário" está em branco até a implementação dos inquilinos):

![print5tcc](https://user-images.githubusercontent.com/31461616/42012183-4cd3ba94-7a6d-11e8-9357-159ee5516a2c.png)

***

* Tela de formulário de cadastro da locação (terá os campos de inserção do inquilino/empresa):

![print6tcc](https://user-images.githubusercontent.com/31461616/42012188-53439994-7a6d-11e8-849c-ec3ae8a0ed99.png)

***

* Tela de formulário de alteração da locação (terá os campos relacionados aos inquilinos/empresas):

![print7tcc](https://user-images.githubusercontent.com/31461616/42012379-410db4c0-7a6e-11e8-9e4a-30fb167dc211.png)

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
                        <td>x</td>
                        <td>x</td>
                        <td>x</td>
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
                        <td>x</td>
                        <td>x</td>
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
                        <td>x</td>
                        <td>x</td>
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
                        <td>x</td>
                        <td>x</td>
                        <td>x</td>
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

## Referências

Perspectivas do mercado imobiliário em 2018 (2017). Disponível em:
https://exame.abril.com.br/negocios/dino/perspectivas-do-mercado-imobiliario-em-2018/. Acesso em: 23/06/2018.

Software grátis para Imobiliária (2018). Disponível em:
http://www.softwareimobiliariagratis.com.br/. Acesso em: 23/06/2018.

Sistema para Administração de Locação de Imóveis (2018). Disponível em:
https://www.uso.com.br/sistema-administracao-de-imoveis. Acesso em: 23/06/2018.