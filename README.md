# Aplicação Web de E-commerce

Este projeto consiste em uma plataforma de e-commerce completa, desenvolvida como trabalho para as disciplinas de Sistemas Distribuídos e Introdução ao Desenvolvimento Web. 

O sistema permite que clientes naveguem por um catálogo, gerenciem itens no carrinho, finalizem compras e acompanhem o histórico em tempo real. Administradores contam com um painel dedicado para gestão de estoque, pedidos, produtos, avaliações, usuários e carrosséis.

## Equipe
Projeto desenvolvido por alunos da USP FFCLRP:
* Alexandre Santato - 14555162
* Henrique Bloemer Kulkamp - 14654041
* Mateus Ribeiro - 11320280

---

## Estrutura do Repositório

A aplicação segue uma arquitetura robusta de multi-camadas (Apresentação, Lógica de Negócio e Dados). Todo o código está modularizado nos seguintes diretórios:

* [**`/ecommerce-front`**](./ecommerce-front/README.md)
  Camada de apresentação desenvolvida como uma SPA usando React 19, TypeScript, Vite e Tailwind CSS. Responsável por consumir a API REST e gerenciar a interface web responsiva e em tempo real.
  
* [**`/ecommerce-back`**](./ecommerce-back/README.md)
  Camada de lógica de negócio construída com Spring Boot 4.0.6 e Java 25. fExpõe a API RESTful e o broker WebSocket para notificações. Inclui toda a regra de autenticação JWT e validação do sistema.

> **Nota:** As três camadas da arquitetura comunicam-se de forma segura sem que o frontend tenha acesso direto ao banco de dados (PostgreSQL 16).

---

## Infraestrutura

O sistema foi preparado para ser conteinerizado, onde os serviços são implantados como containers independentes que se comunicam através de uma rede interna `app-network`.

Para subir todo o ecossistema de uma vez, utilizamos o Docker Compose:

1. Configure as variáveis de ambiente necessárias em ambas as pastas (consulte os arquivos `README.md` específicos do front e do back).
2. Na raiz deste repositório, execute:
   
   ```bash
   docker-compose up -d --build
   ```
## Demonstração Online
Alternativamente a rodar localmente, para acessar a versão disponibilizada na web, [**acesse o site do E-commerce Web**](http://187.77.242.135:5173/)
