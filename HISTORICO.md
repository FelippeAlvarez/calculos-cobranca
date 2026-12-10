# Cálculos de Cobrança — histórico, decisões e próximas alterações

Este arquivo existe para que qualquer sessão de desenvolvimento (com o Claude ou com outra pessoa) possa retomar o trabalho sem depender da conversa em que ele foi feito. **Atualizar a cada versão publicada e a cada decisão tomada.**

- Titular: Felippe Alvarez (copyright em `app/sobre.js` e `LICENCA.txt`).
- Endereço publicado: https://felippealvarez.github.io/calculos-cobranca/ (GitHub Pages, branch `main`).
- Versão atual: **1.8.0** (`VERSAO` em `app/app.js`). Cache do service worker: `calculos-cobranca-v17` (`app/sw.js`).

## Como retomar

1. Ler este arquivo e o `README.md`.
2. O app é JavaScript puro, sem etapa de compilação: os arquivos de `app/` são exatamente o que roda no navegador.
3. Antes de publicar: abrir `_desenvolvimento/testes.html` (conferência do motor de cálculo) e verificar se tudo passa; conferir a tela no computador e no celular, nos temas claro e escuro.
4. Ao publicar versão nova: subir `VERSAO` (`app/app.js`), trocar o nome do cache em `app/sw.js` e registrar a versão na tabela abaixo.

## Mapa do código (`app/`)

| Arquivo | Função |
|---|---|
| `util.js` | Formatação de datas, valores, ícones, avisos, janelas |
| `armazenamento.js` | Onde ficam os dados: Dropbox (API), pasta do computador (Chrome/Edge) ou só o navegador. Um `.json` por credor e por cálculo |
| `auth.js` | Usuários (admin/usuário), senhas cifradas em `usuarios.json` |
| `indices.js` | Índices do Banco Central (IPCA, IGP-M, INPC, IPCA-E, SELIC, taxa legal) e tabela anual da UFIR-RJ |
| `calculo.js` | Motor de cálculo: correção, juros, multa, Lei 14.905/2024, honorários, custas, multas processuais, art. 523, amortizações (art. 354 CC), memória de cálculo |
| `series.js` | Prestações mensais (aluguéis, cotas, alimentos…), com reajuste anual |
| `acordo.js`, `acordo-tela.js` | Simulação de acordo: desconto, sinal, parcelamento (Price), rateio credor/honorários |
| `pdf.js`, `relatorios.js` | Planilhas em PDF (jsPDF) |
| `xlsx.js` | Planilhas em Excel |
| `sobre.js`, `manual.js` | Sobre, termos, privacidade, licenças e manual de uso |
| `app.js` | Telas, rotas (`#/...`), configurações, login, instalação |
| `estilo.css` | Aparência; cores em variáveis CSS (`--pri`, `--ouro`…), tema claro e escuro |

## Histórico de versões

Reconstruído pelos registros (commits) do GitHub em 09/12/2026; o chat em que as versões até 1.8.0 foram feitas não está mais disponível, então as razões de cada escolha não estão documentadas.

| Data | Versão / alteração |
|---|---|
| 22/10/2026 | 1.1.0 publicada; vários credores no mesmo cálculo; botão Instalar, cópia dos dados em arquivo e envio dos dados ao endereço publicado |
| 23/10/2026 | Manifesto no mesmo formato do app Vistoria (instalável no Chrome) |
| 26/10/2026 | Simulação de acordo; sugestões de descrição editáveis; Id. do comprovante no processo nas despesas |
| 27/10/2026 | Prestações mensais em séries; reajuste com opção de não reduzir o valor por índice negativo |
| 04/11/2026 | Planilha de débito e simulações de acordo no mesmo arquivo |
| 15/11/2026 | Prévia de link (Open Graph / WhatsApp) e link para compartilhar o programa |
| 17/11/2026 | **1.8.0** — novo visual: painel, cálculo em etapas, resultado em destaque, PDF novo, tema escuro |
| 09/12/2026 | Criado este arquivo (sem alteração no app) |

## Decisões registradas

- **26/11/2026** — O app Cobrança Condominial (repo `FelippeAlvarez/cobranca-condominial`, versão 1.6.0) será incorporado a este, que fica como app único. Recriar os acessos (logins) não é obstáculo.
- **06/11/2026** — Plano de segurança aprovado para este app, só os passos pequenos: política de segurança de conteúdo (CSP) e auditoria, armazenamento persistente com lembrete de backup, testes e manual. **Situação em 09/12/2026: não encontrados no código publicado — pendentes.**
- O app pode vir a ser distribuído a terceiros (decisão de 06/11/2026); por isso licença, termos e privacidade já ficam no programa.

## Próximas alterações (previstas em 09/12/2026, ainda não iniciadas)

1. **Paleta de cores à escolha do usuário.**
2. **Padronização das cores dos relatórios e planilhas** (PDF e Excel).
3. **Integração com o Cobrança Condominial:** trazer para cá os recursos e os dados daquele app, para que tudo funcione aqui.

Observações levantadas na análise de 09/12/2026 (para orientar a execução):

- Cores hoje: a tela usa variáveis CSS (fácil de trocar); o PDF tem as cores fixas no código (`pdf.js`, `relatorios.js`, `acordo-tela.js`); o Excel usa um verde diferente (`#24584A`) do PDF e da tela (`#1F5245`). A padronização (item 2) deve vir antes ou junto da paleta (item 1), criando uma fonte única de cores para tela, PDF e Excel.
- Decidir se a paleta muda só a tela de cada usuário ou também os PDFs/Excel do escritório (recomendado: planilhas seguem uma cor do escritório, definida pelo administrador, e não a preferência de cada usuário).
- Integração: os dois apps têm a mesma base técnica (mesmo motor por "parcelas", mesmos índices, mesma chave do Dropbox, armazenamento parecido), mas o modelo de dados é diferente (condomínios/unidades/cobranças/acordos lá; credores/cálculos/séries/acordos aqui). Exige um importador dos dados antigos, conferência dos valores (mesmo cálculo nos dois apps deve dar o mesmo resultado) e trazer o que só existe lá: importação de planilhas Excel/CSV/PDF, honorários embutidos na cota, planilhas por devedor, imóvel e cliente.
