# Introducao a Mojo 🔥 (`mojo-learning-ptbr`)

Manual didático em português (**PT-BR**) adaptado para a sintaxe oficial do **Mojo 1.3.0** (Modular), cobrindo desde lógica de programação básica até estruturas de dados, semântica de valor e aplicações clássicas de Sistemas Operacionais.

> **Aviso de Uso:** Este repositório tem finalidade **exclusivamente educativa e de estudo pessoal**, sem fins comerciais.

🌐 **Versão Web (GitHub Pages):** [https://kvsdece.github.io/mojo-learning-ptbr/](https://kvsdece.github.io/mojo-learning-ptbr/)

---

## Conteúdo Abordado

- **Capítulo I:** Introdução ao Mojo, origem, requisitos de sistema e instalação (`uv`, `pixi`, WSL2 e VS Code)
- **Capítulo II:** Execução sequencial, `var`, `comptime`, `Variant`, entrada com `raises` e formatação com `t"..."`
- **Capítulo III:** Estruturas condicionais (`if`, `elif`, `else`, `match`, `guard`) e lógica booleana
- **Capítulo IV:** Estruturas de repetição (`while`, `for`, `range`, `break`, `continue`)
- **Capítulo V:** Listas e Arrays (`List[T]`, `Array[T, N]`, `Variant`, matrizes e *list comprehensions*)
- **Capítulo VI:** Dicionários (`Dict[K, V]`, `Optional`, iteração e ordenação)
- **Capítulo VII:** Funções (`def`, convenções `imm`, `mut`, `var`, `out`, pilha e recursividade)
- **Capítulo VIII:** Structs, Traits (`Copyable`, `Movable`, `Writable`) e Tipos Soma (`enum`, `union`)
- **Capítulo IX:** Aplicações de Sistemas Operacionais (concorrência nativa com `parallelize`, `Atomic`, FFI POSIX via `std.ffi` e escalonamento FIFO/SJF)

Todos os capítulos II a VIII contam com **3 exercícios resolvidos** e **10 exercícios propostos com soluções em Mojo 1.3.0**.

---

## Como Gerar o PDF a Partir da Página

1. Acesse [https://kvsdece.github.io/mojo-learning-ptbr/](https://kvsdece.github.io/mojo-learning-ptbr/) (ou abra o `index.html` localmente no navegador).
2. Pressione `Ctrl + P` (ou `Cmd + P` no macOS) e selecione **Salvar como PDF**.
3. Nas opções de impressão, deixe marcada a opção **Gráficos de plano de fundo** (*Background graphics*) para preservar o tema escuro e a paleta visual do Mojo.

---

## Executando os Exemplos Localmente

Com o Mojo 1.3.0 instalado via `uv` ou `pixi` (em Linux, macOS ou Windows via WSL2):

```bash
mojo run exemplo.mojo