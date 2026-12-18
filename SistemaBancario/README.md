# 🏦 Sistema Bancário — Portugol/VisuAlg

> Projeto de portfólio desenvolvido após a conclusão do curso de Algoritmos do Curso em Vídeo.

---

## 📋 Descrição

Simulador de operações bancárias em Portugol para o VisuAlg. Os dados ficam na memória até o programa ser encerrado. Use apenas dados fictícios.

---

## ✅ Funcionalidades

### Menu Principal
- **Criar Conta** — cadastro de novos clientes com nome, CPF e senha
- **Acessar Conta** — login com número da conta e senha
- **Relatório Geral** — consulta disponível no menu principal, sem exigir login
- **Sair** — encerra o sistema com mensagem de despedida

### Menu da Conta (área logada)
- **Ver Saldo** — exibe o saldo atual da conta
- **Depositar** — adiciona valor ao saldo da conta
- **Sacar** — retira valor do saldo com validação de saldo suficiente
- **Transferir** — transfere valor entre contas após verificar o destino e o saldo disponível
- **Extrato** — mostra o saldo atual e a quantidade de saques, depósitos e transferências efetuados desde o último login

### Relatório Geral
- Lista nome, CPF e saldo de todos os clientes
- Exibe o maior saldo entre todas as contas
- Exibe o menor saldo entre todas as contas
- Calcula e exibe a média de saldo de todos os clientes
- Exibe o total de contas cadastradas

---

## 🛡️ Validações e limites da versão 3

- O sistema avisa quando a conta informada no login não existe, mas não verifica novamente o segundo número digitado.
- Se a senha estiver incorreta, o programa pede outra senha e volta ao menu principal sem conferir a segunda tentativa.
- Saques e transferências acima do saldo disponível são recusados. O programa ainda aceita valores negativos.
- Se o destino não existir ou for a própria conta, o programa pede outro número e encerra a operação. Para transferir, selecione a opção novamente.
- Os menus avisam quando a opção é inválida.
- Os vetores comportam 50 contas. O cadastro ainda não verifica esse limite.
- Crie pelo menos uma conta antes de abrir o relatório geral para evitar uma divisão por zero.

---

## 🗂️ Estrutura de Dados

O sistema utiliza **vetores paralelos** onde cada índice representa um cliente:

| Vetor | Tipo | Descrição |
|---|---|---|
| `nomecliente[50]` | Caractere | Nome do cliente |
| `cpf[50]` | Caractere | CPF do cliente |
| `senha[50]` | Inteiro | Senha da conta |
| `saldo[50]` | Real | Saldo atual |
| `contaativa[50]` | Lógico | Status da conta |

---

## 🖥️ Como executar no VisuAlg

1. Abra [PROJETO03.ALG](./PROJETO03.ALG) e clique em **Download raw file** para baixar o código.
2. No VisuAlg, escolha **Arquivo → Abrir** e selecione o arquivo baixado.
3. Pressione **F9** para executar.
4. Escolha **1** para criar uma conta com dados fictícios. Anote o número gerado e use a opção **2** para entrar com sua senha numérica.

Para testar uma transferência, crie duas contas e faça um depósito na conta de origem.

Versões anteriores — [PROJETO01.ALG](./PROJETO01.ALG) · [PROJETO02.ALG](./PROJETO02.ALG)

---

## 📚 Conceitos Aplicados

- Vetores paralelos
- Estruturas de repetição (`enquanto`, `para`)
- Estruturas de decisão (`se/senao`, `escolha/caso`)
- Variáveis de controle e contadores
- Lógica de busca em vetores
- Organização e documentação de código

---

## 👨‍💻 Autor

**Guilherme Costa Ferreira — 3M**  
Projeto desenvolvido em maio de 2026  
Baseado no curso de Algoritmos do [Curso em Vídeo](https://www.cursoemvideo.com/curso/curso-de-algoritmo/)
