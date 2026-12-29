<div align="center">

# 🚗 Plataforma Proteção Veicular

**Da primeira ligação do cliente ao rateio do mês, a associação inteira em um só lugar.**

![Situação](https://img.shields.io/badge/situa%C3%A7%C3%A3o-demonstra%C3%A7%C3%A3o-FF9F80?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-16-0B2350?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-0B2350?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-7-0B2350?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-0B2350?style=flat-square&logo=tailwindcss)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0B2350?style=flat-square&logo=postgresql&logoColor=white)

[![Vídeo de apresentação](video/capa.jpg)](video/plataforma-protecao-veicular.mp4)

🎬 **[Baixar o vídeo de apresentação](video/plataforma-protecao-veicular.mp4?raw=true)** (1min21, 31 MB)

[O problema](#-o-problema) · [A solução](#-a-solução) · [Telas](#-telas) · [Decisões](#-decisões-do-projeto) · [Tecnologia](#-tecnologia)

</div>

> [!NOTE]
> Esta é a vitrine do projeto. O código fica em um repositório privado. Nomes, placas, valores e preços são **fictícios**.

## 💡 O problema

Uma associação de proteção veicular costuma usar pelo menos três sistemas: um para associados e renda, um para sinistros e custos e outro para orçamentos. O mesmo dado é digitado várias vezes, e ninguém vê o caso inteiro.

## ✅ A solução

Uma plataforma única, em que cada setor trabalha sobre o mesmo cadastro.

| Área | O que resolve |
|---|---|
| 🤝 **Comercial** | Leads em quadro, cotação em PDF, vistoria de adesão, contrato e início da cobertura por veículo |
| 🚨 **Sinistros** | Percurso do caso, contador de 90 dias, documentos, croqui, vistoria e negativa justificada |
| 🔧 **Orçamentos e peças** | Peças e mão de obra, cotação com fornecedores, várias oficinas no mesmo reparo e entrega até a nota fiscal |
| 💰 **Financeiro** | Contas em três passos, notas fiscais, salvados, ressarcimentos e rateio por grupo |
| 💬 **Relacionamento** | Recepção, recados, cobrança, mensagens e pesquisa de satisfação |
| 📈 **Gestão** | Análises com mini relatórios, planilhas, calendário e regras alteráveis na tela |

```mermaid
flowchart LR
    A["🎯 Lead"] --> B["📄 Cotação"] --> C["✍️ Contrato<br/>cobertura começa"]
    C --> D["🚨 Sinistro"] --> E["🔎 Análise"] --> F["📸 Vistoria"]
    F --> G["🛒 Peças"] --> H["🔧 Reparo"] --> I["➗ Rateio"]
```

## 📸 Telas

![Tela inicial](imagens/inicio.png)

<table>
<tr>
<td width="50%"><img src="imagens/ficha-do-sinistro.png" alt="Ficha do sinistro"><br><b>🚨 Ficha do sinistro</b><br>Percurso, prazo e próximo passo</td>
<td width="50%"><img src="imagens/leads.png" alt="Quadro de leads"><br><b>🎯 Leads</b><br>Arraste o cartão para mudar a etapa</td>
</tr>
<tr>
<td><img src="imagens/entrega-de-pecas.png" alt="Entrega de peças"><br><b>📦 Entrega de peças</b><br>Do pedido à nota fiscal</td>
<td><img src="imagens/analises.png" alt="Análises"><br><b>📊 Análises</b><br>Custos, prazos e sinistralidade</td>
</tr>
</table>

<details>
<summary><b>➕ Ver mais telas</b></summary>
<br>

| | |
|---|---|
| ![Quadro de sinistros](imagens/sinistros.png) 🗂️ Quadro de sinistros | ![Orçamentos](imagens/orcamentos.png) 🧾 Orçamentos |
| ![Centro de custos](imagens/centro-de-custos.png) 🏦 Centro de custos | ![Rateio](imagens/rateio.png) ➗ Rateio |
| ![Análises comerciais](imagens/analises-comerciais.png) 📈 Análises comerciais | ![Tema escuro](imagens/inicio-tema-escuro.png) 🌙 Tema escuro |

<img src="imagens/inicio-celular.png" alt="Tela inicial no celular" width="260"><br>📱 No celular

</details>

## 🧠 Decisões do projeto

- 🛡️ **Quem faz não autoriza.** Quem lança um orçamento ou uma conta não aprova o que lançou. A regra vale até para diretores e também está no banco de dados.
- 👥 **Cada pessoa vê só o que precisa.** São cargos por setor, e a oficina acessa apenas os veículos enviados a ela.
- 📝 **Exceção pede motivo.** Liberar uma pendência é possível, mas fica registrado quem liberou e por quê.
- 📊 **O gráfico se explica.** Um clique mostra o que mudou em relação aos outros meses, sem afirmar uma causa que os dados não provam.
- 🚦 **O que é simulado aparece como simulado.** Envio de WhatsApp, cotação automática de peças e divisão do rateio são demonstrações.

## 🧰 Tecnologia

Next.js, React, TypeScript, Tailwind CSS e PostgreSQL, com permissões por linha no banco e 238 testes automáticos. Cotação em PDF gerada pela própria plataforma.

**Próximos passos:** publicação na nuvem, assinatura eletrônica e aplicativo de vistoria para celular.

---

<div align="center">

Projeto de **[Paulo Braga](https://github.com/paulohbraga90)**, desenvolvido com apoio de inteligência artificial (Claude Code).

© 2026 Paulo Braga. Todos os direitos reservados. Veja a [licença](LICENSE.md).

</div>
