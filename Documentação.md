<h1>Documentação do Kadastre</h1>

<h3>Sobre o Projeto</h3>
<ul>
<li><a href="#objetivoProjeto">Objetivo</a> 
<li><a href="#contextoNegocio">Contexto de negócio do projeto</a></li>
<li><a href="#fronteirasNegocio">Fronteiras de negócio</a></li>
</ul>
<h3>Documentações</h3>
<ul>
<li><a href="#listaAtividades">Lista de atividades que cada elemento participa</a></li>
<li><a href="#dicionarioDados">Dicionário de Dados</a></li>
</ul>
<h3>Diagramas</h3>
<ul>
<li><a href="#allDiagramas">Diagramas</a></li>
<li><a href="#diagramaInicial">Diagrama inicial do processo de negócios</a></li>
<li><a href="#diagramaUso">Diagrama de caso de uso</a></li>
</ul>

<br>

<a id="objetivoProjeto" class="anchor" aria-hidden="true"></a>

<h1> Objetivo</h1>

<p>
O objetivo do Sistema Kadastre é permitir que um restaurante possa fazer o cadastro e o gerenciamento de diversos produtos para a posterior venda dos mesmos. Nele, um usuário Administrador é o responsável por fazer o cadastro dos produtos, juntamente com a sua respectiva quantidade e preço, já os usuários clientes são quem fazem a compra destes produtos, eles se cadastram com seus dados pessoais para a realização da entrega dos produtos.
</p>

<a id="contextoNegocio" class="anchor" aria-hidden="true"></a>

# Contexto de negócio do projeto

* Aonde vai ser executado: Internet
* Como vai ser feito: PHP/HTML/CSS/JS 
* Público alvo e pessoas afetadas: Restaurantes e clientes dos mesmos



<a id="fronteirasNegocio" class="anchor" aria-hidden="true"></a>

# Fronteiras de negócio

* Cliente e restaurante se relacionam com o cadastro e a venda dos produtos no sistema Kadastre


<a id="listaAtividades" class="anchor" aria-hidden="true"></a>

# Lista de atividades que cada elemento participa

### Cliente

* Acessar aplicativo
* Escolher restaurante
* Fazer o pedido
* Receber o pedido
* Efetuar pagamento
* Consumir produto

### Aplicativo

* Salvar restaurante
* Salvar produto
* Gerar lista de restaurantes
* Salvar o pedido
* Realizar pagamento

### Restaurante

* Se cadastrar no Kadastre
* Cadastrar produtos
* Preparar pedido
* Enviar pedido
* Receber pagamento

<a id="dicionarioDados" class="anchor" aria-hidden="true"></a>

# Dicionário de dados

| 1| 2 | 3 |
| :---: |     :---:      |          :---: |
| 1.1   | 2.1     | 3.1    |
| 1.2   | 2.2     | 3.2      |


<a id="allDiagramas" class="anchor" aria-hidden="true"></a>

# Diagramas/UML

<a id="diagramaInicial" class="anchor" aria-hidden="true"></a>

## Diagrama inicial do processo de negócios

![Regra de negócio](https://media.discordapp.net/attachments/717487742380146700/753048261354323968/Modelagem_teste_6.JPG?width=1442&height=590)

<a id="diagramaUso" class="anchor" aria-hidden="true"></a>

## Diagrama de caso de uso

![Caso de Uso](https://media.discordapp.net/attachments/723334474049519627/753958584999477308/Modelo_Caso_de_Uso.JPG)



