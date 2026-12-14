# Descrição informal — Sistema de Controle de Estoque para Lojas de Roupas

A ideia é um software, disponibilizado na web e no celular, voltado à orquestração e ao controle diário da disponibilidade de roupas em lojas. O objetivo é dar visibilidade às quantidades e aos tamanhos disponíveis em tempo real.

No início do expediente, a lojista, gerente ou vendedora registra as peças disponíveis na loja, categorizando-as por modelo, cor, tamanho (PP, P, M, G, GG etc.), quantidade e localização inicial. A leitura/captura pode ser utilizada quando disponível; o lançamento manual rápido também é previsto.

Durante o atendimento, a equipe consulta rapidamente quantas peças restam de determinado modelo e quais tamanhos estão disponíveis, sem deixar a cliente esperando enquanto procura fisicamente o produto.

O sistema também registra a localização física das peças, em locais como araras, vitrines, bolsas, prateleiras e depósito. A localização é atualizada quando uma peça é movimentada, permitindo que a vendedora encontre o produto com rapidez.

Quando uma peça é vendida, retirada ou transferida entre locais, a movimentação é registrada e o saldo é atualizado após validação e confirmação. O sistema sinaliza situações críticas, como a última unidade M de uma blusa, para apoiar a reposição a partir do depósito.

Ao final do expediente, o sistema apoia o fechamento diário, comparando o estoque registrado com a contagem física e as movimentações do dia. A solução apresenta divergências e um Score de Acurácia para acompanhar a confiabilidade do inventário. A fórmula do Score ainda precisa ser definida e validada com os responsáveis pela operação.

## Delimitação adotada na Gestão de Projeto

A descrição informal menciona web e aplicativo mobile. Para a baseline do MVP, o escopo foi delimitado como aplicação web responsiva, instalável no celular como PWA (Progressive Web App), usando a mesma base de dados. Aplicativo nativo, modo offline e publicação em App Store/Google Play não fazem parte da estimativa atual.
