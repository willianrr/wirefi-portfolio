# WireFi · From voucher to session

**A guest Wi-Fi case study showing both sides of a single connection: what the visitor does and what the venue can see.**

[Try the demo in Portuguese](https://willianrr.github.io/wirefi-portfolio/) · [Ler em português](README.md)

## The problem

A visitor walks into a café and receives a Wi-Fi voucher. For the visitor, the task is simple: enter the code and connect. The café operator needs to answer a different question: **which session did that voucher start, and which venue does it belong to?**

I designed and built WireFi’s multi-tenant backend in **Go and PostgreSQL** to manage sessions, visitors and access policies. My work included public APIs, webhooks and integration with **MikroTik and RADIUS**. The platform supports voucher, SMS and Google sign-in. This case study follows the voucher flow.

## Two views of one session

| Visitor portal | Company dashboard |
| :--- | :--- |
| ![Illustrated visitor portal showing the sample voucher DEMO-4821 at Café Aurora](assets/acesso-visitante.png) | ![Illustrated company dashboard showing sample session WF-4821 and its voucher](assets/sessao-no-painel.png) |
| The visitor enters the voucher issued by the café. | The operator sees the corresponding session and its current status. |

Both illustrations use fictional data created for this case study.

## An engineering decision

WireFi serves multiple companies. Each session, visitor and access policy needs a clear association with the company it belongs to. A café operator should be able to follow connections for that café even when another venue uses the same platform.

To see this rule in action, connect the visitor at **Café Aurora**, switch the dashboard to the other company, then switch back. Watch where the session appears. You can also end the session and repeat the flow.

## About this demo

The [simulator](index.html) runs entirely in the browser and uses two fictional companies. Download the file to run it locally. It illustrates the user journey and the change in company context. Network authentication and server-side authorization are part of the private product.

**Product stack:** Go (Gin, GORM), PostgreSQL, MikroTik and RADIUS. **Operations:** Docker, K3s and Prometheus.

[Willian Regina · LinkedIn](https://www.linkedin.com/in/willianrr-dev/)
