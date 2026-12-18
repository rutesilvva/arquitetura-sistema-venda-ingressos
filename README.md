# Arquitetura de um Sistema de Venda de Ingressos

A proposta deste projeto é apresentar uma arquitetura capaz de lidar com um grande volume de acessos simultâneos, garantindo uma compra justa e evitando vendas acima do estoque disponível.

Para isso, utilizei uma fila virtual, reserva temporária de ingressos, controle transacional e processamento assíncrono, considerando também a escalabilidade e o tratamento de falhas.

## Tecnologias propostas

Angular, Spring Boot, Redis, PostgreSQL, RabbitMQ e Kubernetes.
