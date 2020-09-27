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

<h1>Documentações</h1>

<a id="listaAtividades" class="anchor" aria-hidden="true"></a>

## Lista de atividades que cada elemento participa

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

## Dicionário de dados

<table role="table" border="3">
<thead>
<tr>
<th>Classe</th>
<th>Tipo</th>
<th>Nome</th>
<th>Ação</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Pessoa</td>
<td align="center">Ator</td>
<td align="center">Cliente</td>
<td align="center">Requisitar Pedido</td>
<td align="center">Escolher restaurante e encomendar o pedido pelo aplicativo</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center">Acompanhar Entrega</td>
<td align="center">Acompanhar envio do pedido</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center">Pagar Pedido</td>
<td align="center">Pagar pedido pelo sistema</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center">Avaliar Entrega</td>
<td align="center">Escrever feedback da entrega via aplicativo</td>
</tr>
<tr>
<td align="center">Empresa</td>
<td align="center">Ator</td>
<td align="center">Restaurante</td>
<td align="center">Ver pedido</td>
<td align="center">Vizualizar pedido para prepará-lo</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center">Acompanhar entrega</td>
<td align="center">Acompanhar o envio do pedido</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center">Receber Pagamento</td>
<td align="center">Emitir e aceitar pagamento via aplicativo</td>
</tr>
</tbody>
</table>

***

<a id="diagramaUso" class="anchor" aria-hidden="true"></a>

# Diagrama de caso de uso

<p align="center">
<img src="https://media.discordapp.net/attachments/723334474049519627/757066924998918265/Caso_de_Uso.JPG?width=647&height=677"></img>
</p>

***

<h1>Fluxograma</h1>

<a id="fluxograma" class="anchor" aria-hidden="true"></a>

![Regra de negócio](https://cdn.discordapp.com/attachments/723334474049519627/759099653664145409/Fluxograma.JPG?width=1051&height=677)

***
<a id="especReq" class="anchor" aria-hidden="true"></a>

# Especificação de requisitos de software

![Tabela de requisitos](https://media.discordapp.net/attachments/723334474049519627/759538295222435911/Tabelas.JPG) 

<h1>Especificações dos casos de uso (inicial)</h1>

<a id="fazPedido" class="anchor" aria-hidden="true"></a>
<h2>Fazer Pedido</h2>

![Fazer Pedido](https://media.discordapp.net/attachments/723334474049519627/757328104070054039/Capturar11.JPG?width=1442&height=266)

<a id="acompanhaEntrega" class="anchor" aria-hidden="true"></a>
<h2>Acompanhar Entrega</h2>

![Acompanhar Entrega](https://media.discordapp.net/attachments/723334474049519627/757328117634171100/Capturar22.JPG?width=1442&height=268)

<a id="efetuaPagamento" class="anchor" aria-hidden="true"></a>
<h2>Efetuar Pagamento</h2>

![Efetuar Pagamento](https://media.discordapp.net/attachments/723334474049519627/757328111971860581/Capturar33.JPG?width=1442&height=267)

***

<h1>Processo de Negócio</h1>

<a id="diagramaInicial" class="anchor" aria-hidden="true"></a>

![Regra de negócio](https://cdn.discordapp.com/attachments/723334474049519627/758143885917683732/Modelo_Restaurante_Para_Software_3.0.png?width=1211&height=677)

***

<h1>Vídeo Explicativo</h1>

https://www.youtube.com/watch?v=Xc-pQsielPs





