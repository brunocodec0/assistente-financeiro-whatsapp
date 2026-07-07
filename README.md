# Assistente Financeiro no WhatsApp 🤖💰

> Assistente de finanças pessoais que funciona 100% por mensagens no WhatsApp. Você manda "gastei 30 no almoço" e ele registra, calcula saldo, gera relatórios e devolve insights — tudo automatizado com IA.

---

## 💡 O problema

Controlar gastos exige abrir planilha, lembrar de lançar, categorizar... e quase ninguém mantém isso no dia a dia. O atrito mata o hábito.

## 🚀 A solução

Um fluxo automatizado que transforma o **WhatsApp** — o app que a pessoa já usa o tempo todo — na interface do controle financeiro. Uma mensagem em linguagem natural é interpretada por IA, roteada para a ação certa e registrada numa planilha, sem o usuário sair da conversa.

## 🧩 Como funciona

O núcleo é um **workflow no n8n** que recebe cada mensagem, identifica a intenção e a envia para uma das ramificações abaixo:

| Comando | O que faz |
|---|---|
| **despesa** | Registra um gasto (valor + categoria) |
| **receita** | Registra uma entrada |
| **relatório** | Gera resumo do período |
| **saldo** | Retorna o saldo atual |
| **insights** | Análise com IA sobre os hábitos financeiros |
| **recorrente** | Cria lançamentos que se repetem |
| **apagar** | Remove um lançamento |

## 🛠️ Stack

- **n8n** — orquestração do fluxo (automação low-code)
- **OpenWA** — integração com o WhatsApp
- **Google Sheets** — banco de dados dos lançamentos
- **IA (Gemini / Groq)** — interpretação das mensagens e geração de insights

## 📂 Neste repositório

- `workflow.json` — o fluxo completo do n8n (importável em qualquer instância)
- `/prints` — capturas do fluxo e de conversas de exemplo

## 📸 Demonstração

<!-- Arraste aqui um print do fluxo no n8n e um print de uma conversa no WhatsApp -->
_(prints em breve)_

## 🚧 Status

Projeto funcional. Em ajuste final do nó de filtro de uma das ramificações.

---

👤 **Bruno Codeco** — [LinkedIn](https://www.linkedin.com/in/bruno-codeco) · [GitHub](https://github.com/brunocodec0)
