# WireFi · Do voucher ao painel

**Como uma plataforma de Wi-Fi para visitantes conecta o acesso de uma pessoa à sessão que a empresa acompanha.**

[Experimentar a demonstração](https://willianrr.github.io/wirefi-portfolio/) · [Read in English](README.en.md)

## O problema

Um visitante chega a um café e recebe um voucher para usar o Wi-Fi. Para ele, basta digitar o código e entrar. Quem administra o café tem outra pergunta: **a qual sessão esse acesso deu origem, e a qual estabelecimento ela pertence?**

Na WireFi, projetei e desenvolvi o backend multi-tenant em **Go e PostgreSQL** para gerenciar sessões, visitantes e políticas de acesso. Trabalhei nas APIs públicas, nos webhooks e na integração com **MikroTik e RADIUS**. A plataforma oferece acesso por voucher, SMS e Google. Escolhi o voucher para mostrar uma jornada de ponta a ponta.

## A mesma sessão em duas telas

| Portal do visitante | Painel da empresa |
| :--- | :--- |
| ![Portal fictício do Café Aurora com o voucher DEMO-4821 preenchido](assets/acesso-visitante.png) | ![Painel fictício do Café Aurora mostrando a sessão WF-4821 associada ao mesmo voucher](assets/sessao-no-painel.png) |
| O visitante informa o voucher entregue pelo café. | O operador encontra a sessão pelo mesmo voucher e consulta seu estado. |

As duas telas são ilustrações com dados fictícios criadas para este estudo de caso.

## Uma decisão de engenharia

O backend atende várias empresas. Uma sessão, um visitante e uma política precisam ter um vínculo claro com a empresa à qual pertencem. Se dois estabelecimentos usam o mesmo serviço, quem administra um café deve conseguir acompanhar os acessos daquele café.

A demonstração torna essa regra visível. Conecte o visitante no **Café Aurora**, abra a visão de outra empresa e depois volte ao café. Observe onde a sessão aparece. Também é possível encerrar a sessão e repetir o percurso.

## O que está implementado aqui

O [simulador](index.html) roda inteiramente no navegador, com duas empresas fictícias. Você pode baixar esse arquivo e abri-lo localmente. Ele ilustra a jornada e a mudança de contexto entre empresas. A autenticação de rede e os controles de autorização do backend pertencem ao produto privado.

**Tecnologias do produto:** Go (Gin, GORM), PostgreSQL, MikroTik e RADIUS. **Operação:** Docker, K3s e Prometheus.

[Willian Regina · LinkedIn](https://www.linkedin.com/in/willianrr-dev/)
