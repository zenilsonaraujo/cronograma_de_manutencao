# 🚀 Dashboard T.I. — Cronograma de Manutenção

> Aplicação web **single-file** para gerenciamento de manutenções de TI. Funciona 100% offline, direto no navegador, sem instalação.

![Version](https://img.shields.io/badge/versão-2.0-blue) ![Offline](https://img.shields.io/badge/offline-first-green) ![No Dependencies](https://img.shields.io/badge/dependências-nenhuma-brightgreen) ![HTML](https://img.shields.io/badge/HTML-single--file-orange)

---

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Como Usar](#-como-usar)
- [App Mobile](#-app-mobile-campo)
- [Exportações](#-exportações)
- [Sistema de Atrasos](#-sistema-de-atrasos)
- [Armazenamento](#-armazenamento)
- [Compatibilidade](#-compatibilidade)
- [Histórico de Versões](#-histórico-de-versões)

---

## 🧭 Visão Geral

O **Dashboard T.I.** é um arquivo `.html` único que roda diretamente no navegador. Não precisa de servidor, banco de dados ou internet. Ideal para técnicos de TI gerenciarem chamados, manutenções preventivas e corretivas de forma simples e rápida.

```
📁 Cronograma_de_Manutencao_v2.html   ← tudo em um único arquivo
```

---

## ✨ Funcionalidades

### Gerenciamento de Tarefas
| Recurso | Descrição |
|---|---|
| ➕ Nova Tarefa | Data, horário, local/equipamento, prioridade e descrição |
| ✏️ Editar | Edite qualquer campo, incluindo substituição de anexos |
| ✔️ Concluir | Marque/desmarque com um clique |
| 🗑️ Excluir | Confirmação via modal elegante (sem `alert` nativo) |
| 📎 Anexos | Até 5 fotos (jpg/png) ou PDFs por tarefa — imagens comprimidas automaticamente |

### Dashboard e Filtros
| Recurso | Descrição |
|---|---|
| 📊 Estatísticas | Pendentes, Atrasados, Concluídos e Total em tempo real |
| 📈 Progresso | Barra de progresso com percentual de conclusão |
| 🔍 Busca | Pesquise por descrição, local, prioridade ou data (ex: `urgente`, `12/03`) |
| 🏷️ Filtro por Status | Clique nos cards para filtrar por status |
| 📅 Filtro por Período | Hoje / Esta Semana / Este Mês / Próximos 7 Dias |

### Integrações
| Recurso | Descrição |
|---|---|
| 💬 WhatsApp | Gera resumo do dia formatado e copia para o clipboard |
| 📱 App Mobile | Exporta HTML independente para uso em campo no celular |
| 🔄 Sync Mobile | Importa retorno do celular e sincroniza conclusões no PC |
| 📊 Exportar CSV | Planilha com todas as tarefas (compatível com Excel e Google Sheets) |
| 💾 Backup JSON | Exporta todos os dados e anexos em `.json` |
| 📂 Restaurar | Importa backup `.json` para recuperar dados |

---

## 🚀 Como Usar

1. **Baixe** o arquivo `Cronograma_de_Manutencao_v2.html`
2. **Abra** direto no navegador (Chrome ou Edge recomendado)
3. **Cadastre** sua primeira manutenção pelo formulário à esquerda
4. Pronto! Os dados ficam salvos automaticamente no navegador

> ⚠️ Os dados ficam salvos no `localStorage` do navegador. **Não limpe os dados do site** ou você perderá as tarefas. Use o backup `.json` regularmente.

---

## 📱 App Mobile (Campo)

Leve as pendências para o campo sem precisar de internet ou acesso ao sistema principal.

```
PC → Exportar HTML → Celular → Concluir tarefas → Gerar retorno .json → PC → Sync
```

**Passo a passo:**

1. No PC: clique em **📱 APP CELULAR** — um `.html` será baixado
2. Envie o arquivo para o celular (WhatsApp, e-mail, USB...)
3. Abra no celular e conclua as tarefas em campo
4. No celular: clique em **🔄 GERAR ARQUIVO DE RETORNO** — um `.json` será baixado
5. De volta ao PC: clique em **🔄 SYNC MOBILE** e selecione o `.json`

---

## 📤 Exportações

### Relatório WhatsApp
Gera um resumo das tarefas do dia, separando concluídas e pendentes, pronto para colar no WhatsApp:

```
*RESUMO DE MANUTENÇÕES (07/03/2025)* 🚀

✅ *CONCLUÍDAS:*
- ~TROCA DE HD NO SERVIDOR RACK 2~

⏳ *PENDENTES:*
- ATUALIZAÇÃO DE FIREWALL (IMPRESSORA RH) (14H)
```

### CSV
Exporta todas as tarefas com as colunas: `ID`, `DATA`, `HORA`, `LOCAL`, `PRIORIDADE`, `TAREFA`, `STATUS`, `ATRASADO`, `DATA ORIGINAL`.

---

## ⏰ Sistema de Atrasos

Ao abrir o sistema, tarefas **não concluídas com data passada** são detectadas automaticamente:

- 📌 A **data original** é preservada e exibida no card
- 📅 A tarefa é movida para **hoje** (aparece no topo)
- 🔴 Card recebe **destaque vermelho** com a tag `⚠️ MUDOU P/ HOJE`
- O status é removido ao concluir ou ao editar com nova data futura

---

## 💾 Armazenamento

O sistema usa o `localStorage` do navegador com limite aproximado de **5MB**. Uma barra de uso é exibida no topo com indicação visual:

| Cor | Uso | Ação |
|---|---|---|
| 🟢 Verde | Abaixo de 55% | Tudo certo |
| 🟡 Laranja | Entre 55% e 80% | Considere limpar concluídas |
| 🔴 Vermelho | Acima de 80% | Limpe as concluídas urgente |

**Dicas para economizar espaço:**
- Use **LIMPAR CONCLUÍDAS** periodicamente
- Faça **backup `.json`** antes de limpar
- Prefira PDFs compactos (abaixo de 1,5MB)
- Exporte CSV para manter histórico sem ocupar o browser

---

## 🌐 Compatibilidade

| Navegador | Suporte |
|---|---|
| Chrome / Edge | ✅ Recomendado |
| Firefox | ✅ Compatível |
| Safari / iOS | ✅ Compatível |
| Internet Explorer | ❌ Não suportado |

---

## 📝 Histórico de Versões

### v2.0
- ✅ Sistema de toasts substituindo `alert()` nativo
- ✅ Modal de confirmação para ações destrutivas
- ✅ Campo **Local / Equipamento** no formulário e nos cards
- ✅ Exibição da **data original** em tarefas atrasadas
- ✅ Busca ampliada (local, prioridade, data)
- ✅ **Barra de uso do localStorage** com alerta visual
- ✅ **Percentual** na barra de progresso
- ✅ **Filtros por período** (Hoje / Semana / Mês / Próximos 7 dias)
- ✅ **Exportar CSV** compatível com Excel
- ✅ Animação `fadeIn` nos cards
- ✅ Local integrado no relatório WhatsApp e App Mobile

### v1.0
- CRUD de tarefas com data, hora, prioridade e anexos
- App mobile offline com sincronização via arquivo
- Backup e restauração JSON
- Relatório WhatsApp
- Detecção automática de atrasos
- Dashboard com estatísticas em tempo real

---

## 🛠️ Tecnologias

- **HTML5** + **CSS3** + **JavaScript** puro (sem frameworks)
- `localStorage` para persistência de dados
- `Canvas API` para compressão de imagens
- `FileReader API` para leitura de anexos
- `Blob` + `URL.createObjectURL` para exportações

---

*Desenvolvido por Zenilson — Dashboard T.I. v2.0*
