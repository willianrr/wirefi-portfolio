**[Abrir a demonstração](https://willianrr.github.io/wirefi-portfolio/)** · [Site oficial da WireFi](https://wirefi.com.br/) · [Read in English](README.en.md)

[![Capa do estudo de caso da WireFi. Abrir a demonstração interativa.](assets/wirefi-capa.png)](https://willianrr.github.io/wirefi-portfolio/)

Um visitante recebe um voucher no café. Quando ele se conecta ao Wi-Fi, como a pessoa que administra o estabelecimento identifica aquela sessão? Neste estudo de caso do meu portfólio, você pode acompanhar o mesmo acesso dos dois lados.

## Minha contribuição

Projetei e desenvolvi o backend da WireFi em **Go e PostgreSQL**. Ele atende várias empresas e gerencia visitantes, sessões e políticas de acesso de cada uma. Desenvolvi APIs públicas e webhooks e trabalhei na integração com **MikroTik e RADIUS**. A plataforma oferece acesso por voucher, SMS e Google. Para esta demonstração, escolhi o voucher porque ele permite acompanhar uma conexão do início ao fim.

Usei Gin e GORM no backend e trabalhei com Docker, K3s e Prometheus na operação da plataforma.

## Do portal do visitante ao painel da empresa

| Portal do visitante | Painel da empresa |
| :--- | :--- |
| ![Portal do Café Aurora com o voucher de exemplo DEMO-4821](assets/acesso-visitante.png) | ![Painel do Café Aurora com a sessão de exemplo WF-4821 ativa](assets/sessao-no-painel.png) |
| O visitante informa o voucher entregue pelo café. | Quem administra o café vê que uma sessão foi aberta por voucher e pode encerrá-la. |

As duas capturas são da demonstração deste estudo de caso. Os estabelecimentos, o voucher e a sessão são fictícios.

### Por que o estabelecimento importa

Dois estabelecimentos podem usar a WireFi ao mesmo tempo. Quem administra um deles precisa saber quais sessões pertencem à sua operação. O vínculo entre a sessão e a empresa permite que cada painel apresente os acessos daquele estabelecimento.

Para ver o efeito na demonstração, conecte um visitante no **Café Aurora** com o voucher `DEMO-4821`. A sessão `WF-4821` aparece no painel do café. Mude a empresa para **Estúdio Brisa** e a lista fica vazia. Volte ao café para encontrar a mesma sessão e encerrá-la.

## Executar no seu computador

Baixe o repositório completo, extraia a pasta e abra [index.html](index.html) no navegador. Mantenha a estrutura de pastas para carregar os estilos, as fontes e o logotipo locais. A demonstração simula a conexão e a troca de empresa no navegador. No produto, a autenticação da rede e a autorização de acesso ficam a cargo dos serviços privados da WireFi.

[Willian Regina no LinkedIn](https://www.linkedin.com/in/willianrr-dev/)
