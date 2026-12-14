Com todos os pré-requisitos instalados (ver [[Instalação]]), o compilador pode ser usado diretamente via `npx`, sem necessidade de instalação global:

```sh
npx @designliquido/delegua-llvm <arquivo.delegua>
```

O compilador executa todo o pipeline automaticamente:

1. Lê o código-fonte Delégua
2. Gera a representação intermediária LLVM (arquivo `.ll`)
3. Compila as bibliotecas nativas
4. Liga tudo e gera o binário executável
5. Remove os arquivos temporários

O binário gerado ficará no mesmo diretório do arquivo de entrada, com o mesmo nome (sem extensão). Execute-o diretamente:

```sh
./meu_programa
```

## Opções

| Opção | Descrição |
|-------|-----------|
| `-o <nome>` | Define o nome do binário de saída |
| `-g`, `--debug` | Emite símbolos de depuração DWARF no binário |
| `--alvo <sistema-arquitetura>` (ou `--target`) | Compila para outro sistema/arquitetura (ver abaixo) |
| `--listar-alvos` | Lista os alvos disponíveis |
| `--compilador-c <comando>` | Compilador C da biblioteca de tempo de execução e da ligação (padrão: `clang`; `zig cc` na compilação cruzada, se o zig estiver instalado) |
| `--sysroot <diretório>` | Cabeçalhos e bibliotecas do alvo, para compilação cruzada com `clang` |

Exemplo com nome de saída personalizado:

```sh
npx @designliquido/delegua-llvm meu_programa.delegua -o saida
```

## Compilação cruzada

```sh
npx @designliquido/delegua-llvm programa.delegua --alvo linux-arm64 -o programa-linux-arm64
```

Alvos: `linux-amd64`, `linux-arm64`, `linux-riscv64`, `darwin-amd64`, `darwin-arm64`, `windows-amd64`, `windows-arm64` (também aceitos: `macos-…`, `…-x64`, `…-aarch64`). As mesmas opções podem ficar em `configuracao.delprops` como `compilacao.alvo`, `compilacao.compiladorC` e `compilacao.sysroot`.

O código do alvo é gerado pelo próprio `clang`, que tem todos os backends. Mas compilar a biblioteca de tempo de execução em C e ligar o binário exige a biblioteca C do alvo. A forma mais simples é instalar o [zig](https://ziglang.org): ele traz a biblioteca C de cada alvo, e o compilador passa a usar `zig cc` automaticamente na compilação cruzada. Sem o zig, use `--sysroot` com as bibliotecas do alvo.

Observações:

- Com `zig cc`, os executáveis para Windows usam a ABI GNU (MinGW) em vez da MSVC.
- Os tamanhos de estruturas estrangeiras (`tamanhoEmBytes()`) são calculados para o alvo.
- Fora do Windows, os módulos `http` (libcurl) e `criptografia` (OpenSSL) precisam dessas bibliotecas compiladas para o alvo. No Windows, eles usam componentes do sistema (WinHTTP e CNG).

## Depuração simbólica

A opção `-g` (ou `--debug`) ativa a emissão de metadados [DWARF](https://dwarfstd.org/) no arquivo `.ll` gerado e passa `-g` para o Clang ao compilar o binário final. Com isso, depuradores como `gdb` e `lldb` conseguem relacionar as instruções do binário ao código-fonte `.delegua` original (nomes de variáveis, funções e números de linha).

```sh
npx @designliquido/delegua-llvm -g meu_programa.delegua
gdb ./meu_programa
```

```
(gdb) break meu_programa.delegua:10
(gdb) run
```

O LLVM IR gerado é guardado em `<programa>_debug.ll`, ao lado do código-fonte.

> **Nota:** O uso de `-g` desativa a otimização `-O2` no binário gerado. Para produção, omita a opção.

## Variáveis de ambiente

| Variável | Valor | Descrição |
|----------|-------|-----------|
| `DELEGUA_DEBUG` | `true` | Exibe o LLVM IR gerado no console antes de compilar e o guarda em `<programa>_debug.ll` |
| `DELEGUA_FLAGS_C` | flags do compilador C | Flags extras passadas ao compilar a biblioteca de tempo de execução e ao ligar o binário (ex.: `-fsanitize=address`, que também instrumenta o código gerado) |
| `DELEGUA_ARC_DEPURACAO` | `1` ou `estrito` | Lida pelo **binário gerado**, não pelo compilador: ver [[Gerenciamento de memória (ARC)|Gerenciamento-de-memória]] |

Exemplo:

```sh
DELEGUA_DEBUG=true npx @designliquido/delegua-llvm meu_programa.delegua
```

## Compilação manual (avançado)

Caso queira compilar manualmente a partir de um arquivo `.ll` já gerado, utilize o [Clang](https://clang.llvm.org/):

```sh
clang meu_programa.ll -o meu_programa
```

## Considerações na compilação

Todo código Delégua que passa por este compilador precisa ser fortemente tipado. Diferentemente do interpretador Delégua, que deduz o tipo de variável em tempo de execução, a arquitetura de LLVM nos obriga a ter tipos definidos, que são mapeados para os tipos correspondentes em LLVM. Certos literais, como números, têm o tipo deduzido de acordo com o local onde são usados, e algumas conversões são implícitas: por exemplo, `1` pode ser um número inteiro ou um número real (com parte decimal).

Delégua por definição não possui um ponto de entrada, ou seja, uma função `main()`, mas LLVM requer este ponto de entrada, que é criado automaticamente. Este ponto de entrada chama as demais funções, classes, etc.

Todo o código gerado por esta biblioteca _não é otimizado_, e nem precisa ser. A otimização do código pode ser feita [pelo comando `opt` do LLVM](https://llvm.org/docs/CommandGuide/opt.html), usando, por exemplo:

```sh
opt -S meu_programa.ll > meu_programa.otimizado.ll
```
