# Descrição informal do projeto

A ideia é fazer um sistema para lojas de roupas conseguirem controlar melhor as peças que têm em estoque. Ele deve funcionar na web e também no celular, mostrando a quantidade de cada modelo, cor e tamanho, além do lugar onde a peça está.

No começo do expediente, alguém da loja registra as peças disponíveis. Pode informar modelo, cor, tamanho (PP, P, M, G, GG etc.), quantidade e local. Quando houver leitura automática, ela pode ser usada; o cadastro manual também precisa ser rápido.

Durante o atendimento, a vendedora consulta o sistema para saber se ainda tem aquele modelo e tamanho. Assim, não precisa sair procurando pela loja toda sem saber se a peça está disponível.

Também será possível marcar onde cada peça fica: arara, vitrine, bolsa, prateleira ou depósito. Quando uma peça mudar de lugar, a equipe atualiza essa informação.

Quando uma peça for vendida ou retirada, o saldo deve diminuir. Quando entrar peça nova ou houver reposição, o saldo aumenta. O sistema também avisa quando está acabando, por exemplo, quando resta só uma unidade M de uma blusa.

No fim do dia, a equipe confere o estoque e compara a contagem física com o que ficou registrado no sistema. O fechamento mostra as diferenças. A ideia também é ter um Score de Acurácia, mas a fórmula ainda precisa ser combinada com a loja.

## O que entrou na primeira versão planejada

A descrição inicial fala em web e aplicativo mobile. Para a primeira versão, a Gestão de Projeto considera uma página web responsiva que pode ser instalada no celular como PWA. Aplicativo nativo, uso offline e integração automática com caixa/ERP não entram nesta estimativa.
