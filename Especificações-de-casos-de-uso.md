# Especificação caso de Uso Fazer Pedido.

`Feito por Rafael Lua`

**Sumário:** Cliente usa o sistema para realizar o pedido ao restaurante.

**Ator Principal:** Cliente.

**Ator Secundário:** Aplicativo Kadastre.

**Pré-Condições:** O cliente deve estar identificado no aplicativo.

<br>

**Fluxo Principal:**


1. Cliente entra no estado de fazer pedido.
2. Sistema carrega produtos disponíveis
3. Cliente escolhe os produtos desejados
4. Sistema averigua positivamente o pedido e notifica restaurante.

**Fluxo Alternativo (4) :**
* O sistema pode recusar o pedido, seja por este ser invalido ou não estar mais disponível, levando a possibilidade do caso de uso ser encerrado.

***

# Especificação caso de Uso Acompanhar Entrega.

`Feito por Marcelo Takayama`

**Sumário:** Cliente usa o sistema para acompanhar a entrega do seu pedido.

**Ator Principal:** Cliente.

**Ator Secundário:** Sistema Kadastre, Restaurante.

**Pré-Condições:** O Cliente deve ter feito o pedido e o Restaurante aceito a entrega.

<br>

**Fluxo Principal:**

1. Cliente faz o pedido.
2. Sistema possibilita o acompanhamento da entrega após o pedido ser feito.

**Fluxo Alternativo (2) :**
* O sistema desabilita o acompanhamento da entrega caso Cliente ou Restaurante cancele o pedido por algum motivo específico.

***

# Especificação caso de Uso Realizar Pagamento.

`Feito por Cássio Kineipe`

**Sumário:** Cliente realiza pagamento via sistema após receber a entrega.

**Ator Principal:** Cliente.

**Ator Secundário:** Sistema Kadastre

**Pré-Condições:** O Pedido deve ter sido entregue.

<br>

**Fluxo Principal:**

1. Cliente realiza pagamento via sistema.
2. Sistema verifica o pagamento e notifica Restaurante.

**Fluxo Alternativo (2) :**
* Sistema não reconhece pagamento e notifica Cliente e Restaurante. 
