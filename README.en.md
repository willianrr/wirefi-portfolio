**[Try the demo in Portuguese](https://willianrr.github.io/wirefi-portfolio/)** · [Official WireFi website](https://wirefi.com.br/) · [Ler em português](README.md)

[![Cover of the WireFi case study. Open the interactive demo.](assets/wirefi-capa.png)](https://willianrr.github.io/wirefi-portfolio/)

A café gives a visitor a Wi-Fi voucher. Once the visitor connects, how does the café operator identify that session? In this case study from my portfolio, you can follow the same connection from both sides.

## My contribution

I designed and built WireFi’s multi-tenant backend in **Go and PostgreSQL**. It manages visitors, sessions and access policies for each company. I developed public APIs and webhooks and worked on the integration with **MikroTik and RADIUS**. The platform supports voucher, SMS and Google sign-in. I chose the voucher for this demo because it lets you follow one connection from start to finish.

I used Gin and GORM in the backend and worked with Docker, K3s and Prometheus to operate the platform.

## From the visitor portal to the company dashboard

| Visitor portal | Company dashboard |
| :--- | :--- |
| ![Café Aurora’s visitor portal with sample voucher DEMO-4821](assets/acesso-visitante.png) | ![Café Aurora’s dashboard showing active sample session WF-4821](assets/sessao-no-painel.png) |
| The visitor enters the voucher issued by the café. | The operator can see that a session started with a voucher and can end it. |

Both screenshots come from the demo built for this case study. The venues, voucher and session are fictional.

### Why the venue matters

Two venues can use WireFi at the same time. Each operator needs to know which sessions belong to their venue. Associating each session with its company determines which connections appear in that company’s dashboard.

To see this in the demo, connect a visitor at **Café Aurora** using voucher `DEMO-4821`. Session `WF-4821` appears in the café’s dashboard. Switch to **Estúdio Brisa** and the list is empty. Switch back to the café to find the same session and end it.

## Run the demo locally

Download the entire repository, extract the folder and open [index.html](index.html) in your browser. Keep the folder structure intact so the styles, fonts and logo load locally. The demo simulates the connection and the switch between companies in the browser. In the product, WireFi’s private services handle network authentication and access control.

[Willian Regina on LinkedIn](https://www.linkedin.com/in/willianrr-dev/)
