# 🐞 Debugging em JavaScript

## 🎯 Objetivo
O objetivo desta atividade foi **identificar e corrigir erros em funções JavaScript**, utilizando ferramentas de **debugging do VS Code**, como:
- ✅ Breakpoints  
- ✅ `console.log()`  
- ✅ Inspeção de variáveis  

---

## ⚙️ Pontos com Erros Encontrados

### 🧩 1. Function `calcularMedia`
**Problemas identificados:**
- Variável `soma` não estava declarada com `let`.  
- O laço `for` usava `<=`, causando acesso a índice inexistente.  
- Variável `media` também não estava declarada.  

---

### 🧩 2. Function `verificarSituacao`
**Problemas identificados:**
- Condição `if (media > 7)` não incluía o valor 7.  
- Condição `else if (media < 5)` deixava um intervalo sem tratamento.  
- A estrutura `else if` e `else` estavam trocadas, causando resultados incorretos.  

---

## 🧠 Processo de Debugging
Durante o processo, foram utilizados:
- **Breakpoints** para pausar a execução e inspecionar variáveis.  
- **`console.log()`** para acompanhar os valores dentro das funções.  
- **Inspeção** direta no **VS Code** para verificar o fluxo do programa.

---

## 🧩 Pontos Corrigidos

### ✅ Function `calcularMedia`
- Declaradas as variáveis `soma` e `media` com `let`.  
- Corrigido o laço `for` (usando `<` em vez de `<=`).  

### ✅ Function `verificarSituacao`
- Alterado para `if (media >= 7)` para incluir o valor 7.  
- Adicionado o intervalo de recuperação `media >= 5 && media <= 6.9`.  
- Corrigida a ordem de `else if` e `else`.

---

## 📘 Conclusão
Após o processo de **debugging**, o código passou a:
- Declarar corretamente as variáveis;  
- Tratar todos os intervalos de notas;  
- Exibir resultados precisos no console.  

O uso das ferramentas de depuração do **VS Code** foi essencial para localizar e corrigir os erros de forma prática e eficiente.  

---

👨‍💻 **Autor:** Ícaro Nunes  
📚 *Bacharelado em Sistemas de Informação*  
🧑‍🏫 Professora: Lisiane Reips  
