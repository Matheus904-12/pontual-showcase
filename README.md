<div align="center">

<img src="logo.png" alt="Pontual" width="110">

# Pontual

### Cobrança automática para MEI e autônomo.
**Sem constrangimento, sem planilha, sem esquecer.**

<br>

[![No ar](https://img.shields.io/badge/no%20ar-pontual.studio-2D3BF0?style=for-the-badge)](https://www.pontual.studio)
[![Pré-venda](https://img.shields.io/badge/pr%C3%A9--venda-ver%20planos-16A34A?style=for-the-badge)](https://pontual-pre-venda.netlify.app)
[![Gênese](https://img.shields.io/badge/feito%20pela-G%C3%AAnese-111827?style=for-the-badge)](https://genese-site.vercel.app)

![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=white)
![Rails](https://img.shields.io/badge/Rails-7.2-CC0000?logo=rubyonrails&logoColor=white)
![Go](https://img.shields.io/badge/Go-worker-00ADD8?logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![Pix](https://img.shields.io/badge/Pix-copia%20e%20cola-32BCAD)
![Licen%C3%A7a](https://img.shields.io/badge/c%C3%B3digo-propriet%C3%A1rio-lightgrey)

<br>

<img src="telas/painel-desktop.webp" alt="Painel do Pontual no computador" width="900">

<br>

[A dor](#-a-dor) · [O que faz](#-o-que-o-pontual-faz) · [Telas](#-telas) · [Experimente](#-experimente) · [Como é feito](#-como-é-feito) · [Status](#-status)

</div>

> 📌 Este repositório é a **vitrine** do Pontual: apresenta o produto, as telas e as decisões técnicas.
> O código-fonte é privado e proprietário.

---

## 😩 A dor

Quem vende a prazo (mensalidade, serviço, fiado) vira cobrador sem querer. O dinheiro existe, mas chega tarde porque:

- **Cobrar é desconfortável.** Muita gente adia a mensagem para não parecer chata ou desconfiada.
- **Esquecer é fácil.** O controle mora em caderno, planilha ou na memória.
- **Pagar também dá trabalho.** Sem o Pix à mão, o cliente enrola mesmo querendo pagar.

O resultado é um caixa imprevisível para quem não tem folga para isso.

## ✅ O que o Pontual faz

O MEI cadastra o cliente e a cobrança. O Pontual cuida do resto.

| Etapa | O que acontece |
|---|---|
| **Cria** | Escreva uma frase (`cobra 450 da padaria dia 27`) ou preencha o formulário. A IA preenche os campos e você revisa. |
| **Agenda** | Lembretes 2 dias antes, no dia do vencimento e 3 dias depois, cada um com o **Pix copia e cola** da sua chave. |
| **Redige** | A IA sugere o texto em 3 tons: amigável, neutro ou firme. Você edita antes de enviar. |
| **Avisa** | Na hora certa o lembrete entra na **fila de prontos**. Um toque abre o WhatsApp com mensagem e Pix. |
| **Encerra** | Marcou como paga ou cancelou, os lembretes pendentes saem da fila. |
| **Prova** | A tela **Resultados** mostra cobranças criadas e pagas, lembretes enviados e quanto entrou depois de um lembrete. |

## 📱 Telas

<div align="center">
<table>
  <tr>
    <td align="center"><b>Painel (celular)</b></td>
    <td align="center"><b>Nova cobrança</b></td>
  </tr>
  <tr>
    <td><img src="telas/painel.webp" alt="Painel no celular" width="330"></td>
    <td><img src="telas/nova-cobranca.webp" alt="Nova cobrança" width="330"></td>
  </tr>
</table>
</div>

A versão para computador (a partir de 1024 px) tem menu lateral, resumo do mês, histórico, feed de atividade e fila de lembretes lado a lado.

## 🚀 Experimente

1. Veja os planos, os recursos e a conversa de WhatsApp com os 3 tons na **[página de pré-venda](https://pontual-pre-venda.netlify.app)**.
2. Abra o app em **[pontual.studio](https://www.pontual.studio)** e toque em **Ver demonstração**. A demonstração roda no navegador, com dados de exemplo.
3. Para usar com seus clientes, crie uma conta: leva menos de um minuto.

## 🛠️ Como é feito

```mermaid
flowchart LR
  W[web<br/>React + TypeScript] -->|API| A[api<br/>Rails]
  A -->|cobrança + outbox<br/>na mesma transação| P[(PostgreSQL)]
  K[worker<br/>Go] -->|polling da outbox| P
  A -.->|opcional| I[IA]
```

| Camada | Tecnologia |
|---|---|
| Front | Vite, React, TypeScript estrito, TanStack Query, PWA mobile-first |
| API | Rails 7.2 em modo API |
| Worker | Go, com retry e backoff exponencial |
| Banco | PostgreSQL (Neon) |
| IA | Opcional, com textos prontos como alternativa quando indisponível |
| Hospedagem | Vercel + Neon |

Decisões que valem destacar:

- **Outbox transacional.** A cobrança e seus lembretes são gravados na mesma transação, então nada se perde entre a API e o worker.
- **Worker em Go separado.** Busca os lembretes vencidos com concorrência segura, tenta de novo com backoff e recupera eventos travados.
- **Pix sem intermediário.** O Pontual monta o Pix copia e cola com a chave do próprio MEI, e o dinheiro cai direto na conta dele.
- **IA com rede de segurança.** Se a IA falha ou está desligada, o produto continua funcionando com textos prontos.
- **Dinheiro em centavos**, datas `YYYY-MM-DD`, IDs UUID e interface em português do Brasil.

## 🧭 Status

- [x] Painel mobile-first e desktop com cobranças, clientes, lembretes e resultados
- [x] Cadastro, login, perfil e conta de demonstração
- [x] Pix copia e cola e outbox transacional
- [x] Worker com retry, backoff e recuperação de eventos travados
- [x] IA para criar cobrança e redigir lembretes
- [x] Fila de lembretes prontos dentro do app
- [ ] Validação de uso real com MEIs do Alto Tietê (em andamento)
- [ ] Baixa automática do pagamento com PSP

## 🎓 Contexto

Projeto criado para o **Startup Challenge UMC 2026 (Mestres da Web)**, com foco em validar o uso real com pequenos negócios do Alto Tietê. É o primeiro produto da [Gênese](https://genese-site.vercel.app).

## ⚖️ Licença

**Software proprietário.** Copyright © 2026 Matheus Lucindo. Todos os direitos reservados. O código-fonte não é público. Os textos, imagens e a marca desta página não podem ser copiados nem reutilizados sem autorização por escrito.
