<h1>Sobre o Projeto</h1>

<a id="objetivoProjeto" class="anchor" aria-hidden="true"></a>

<h2>Objetivo</h2>

<p>
O objetivo do Sistema Kadastre é permitir que um restaurante possa fazer o cadastro e o gerenciamento de diversos produtos para a posterior venda dos mesmos. Nele, um usuário Administrador é o responsável por fazer o cadastro dos produtos, juntamente com a sua respectiva quantidade e preço, já os usuários clientes são quem fazem a compra destes produtos, eles se cadastram com seus dados pessoais para a realização da entrega dos produtos.
</p>

<a id="contextoNegocio" class="anchor" aria-hidden="true"></a>

## Contexto de negócio do projeto

* Aonde vai ser executado: Internet
* Como vai ser feito: PHP/HTML/CSS/JS 
* Público alvo e pessoas afetadas: Restaurantes e clientes dos mesmos


<a id="fronteirasNegocio" class="anchor" aria-hidden="true"></a>

## Fronteiras de negócio

* Cliente e restaurante se relacionam com o cadastro e a venda dos produtos no sistema Kadastre

***

<h1>Processos de Negócio</h1>

### Fazer Pedido - Visão Cliente
<a id="clientePedido" class="anchor" aria-hidden="true"></a>
![Regra de negócio](https://media.discordapp.net/attachments/766800844825427999/767083316917960755/unknown.png?width=1442&height=494)

### Fazer Pedido - Visão Aplicativo
<a id="appPedido" class="anchor" aria-hidden="true"></a>
![Regra de negócio](https://media.discordapp.net/attachments/766800844825427999/767084949345534002/unknown.png?width=662&height=677)

### Fazer Pedido - Visão Restaurante
<a id="restaurantePedido" class="anchor" aria-hidden="true"></a>
![Regra de negócio](https://media.discordapp.net/attachments/766800844825427999/767085306540720138/unknown.png?width=660&height=677)

### Acompanhar Entrega - Visão Restaurante/Aplicativo
<a id="entregaRestaurante" class="anchor" aria-hidden="true"></a>
![Regra de negócio](https://media.discordapp.net/attachments/766800844825427999/767086084080533534/unknown.png?width=655&height=677)

### Acompanhar entrega - Visão Cliente/Aplicativo
<a id="entregaCliente" class="anchor" aria-hidden="true"></a>
![Regra de negócio](https://media.discordapp.net/attachments/766800844825427999/767086571505188914/unknown.png?width=661&height=677)

***

<h1>Diagramas</h1>

## Diagrama de classe de domínio

<p align="center">
<img src="https://media.discordapp.net/attachments/766800844825427999/766801366567616532/unknown.png?width=730&height=677"></img>
</p>

<a id="diagramaUso" class="anchor" aria-hidden="true"></a>

## Diagrama de caso de uso

<p align="center">
<img src="https://media.discordapp.net/attachments/766800844825427999/766801003151622155/unknown.png?width=691&height=677"></img>
</p>

<h1>Documentações</h1>

<a id="listaAtividades" class="anchor" aria-hidden="true"></a>

***

## Lista de atividades que cada ator participa

### Cliente

* Acessar aplicativo
* Escolher restaurante
* Fazer o pedido
* Receber e concluir o pedido
* Efetuar pagamento

### Restaurante

* Se cadastrar no Kadastre
* Cadastrar produtos
* Preparar pedido
* Enviar pedido
* Receber pagamento

## Dicionário de dados

<table role="table" border="3">
<thead>
<tr>
<th>Classe</th>
<th>Tipo</th>
<th>Ação</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Cliente</td>
<td align="center">Ator</td>
<td align="center">Requisitar Pedido</td>
<td align="center">Escolher restaurante e encomendar o pedido pelo aplicativo</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>

<td align="center">Acompanhar Entrega</td>
<td align="center">Acompanhar envio do pedido</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>

<td align="center">Pagar Pedido</td>
<td align="center">Pagar pedido pelo sistema</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>

<td align="center">Avaliar Entrega</td>
<td align="center">Escrever feedback da entrega via aplicativo</td>
</tr>
<tr>
<td align="center">Restaurante</td>
<td align="center">Ator</td>
<td align="center">Ver pedido</td>
<td align="center">Vizualizar pedido para prepará-lo</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>

<td align="center">Acompanhar entrega</td>
<td align="center">Acompanhar o envio do pedido</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>

<td align="center">Receber Pagamento</td>
<td align="center">Emitir e aceitar pagamento via aplicativo</td>
</tr>
</tbody>
</table>

***

<h1>Fluxograma</h1>

<a id="fluxograma" class="anchor" aria-hidden="true"></a>

![Regra de negócio](https://media.discordapp.net/attachments/766800844825427999/766801039248326666/unknown.png)

***
<a id="especReq" class="anchor" aria-hidden="true"></a>

# Especificação de requisitos de software

<h1>Especificações dos casos de uso </h1>

<a id="fazPedido" class="anchor" aria-hidden="true"></a>
<h2>Fazer Pedido</h2>

![Fazer Pedido](https://media.discordapp.net/attachments/766800844825427999/766801121904951306/unknown.png)

<a id="acompanhaEntrega" class="anchor" aria-hidden="true"></a>
<h2>Acompanhar Entrega</h2>

![Acompanhar Entrega](https://media.discordapp.net/attachments/766800844825427999/766801180831121450/unknown.png)

<a id="efetuaPagamento" class="anchor" aria-hidden="true"></a>
<h2>Efetuar Pagamento</h2>

![Efetuar Pagamento](https://media.discordapp.net/attachments/766800844825427999/766801241803063326/unknown.png)

***

<h1>Vídeo Explicativo</h1>

https://youtu.be/Xc-pQsielPs





