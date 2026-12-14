## Importação de arquivos

Arquivos `.delegua` são importados por caminho relativo, trazendo elementos ou um espaço de nomes:

```delegua
importar { dobro } de "./matematica"
importar tudo como textos de "./utilidades/textos"

escreva(dobro(2))
escreva(textos.maiusculas("olá"))
```

Todos os arquivos são compilados juntos em um só programa. As funções, variáveis e constantes do nível superior de um arquivo importado com `tudo como` recebem um nome qualificado pelo nome do arquivo (`textos__maiusculas`), então dois arquivos importados assim podem declarar funções com o mesmo nome. Classes não são qualificadas: `m.Classe(...)` é o mesmo que `Classe(...)`, e duas classes com o mesmo nome em arquivos diferentes ainda colidem. Arquivos importados apenas com `{ ... }` mantêm os nomes originais.

O apelido do espaço de nomes só pode ser usado para acessar membros (`m.funcao(...)`, `m.constante`), e não como valor. O mesmo vale para pacotes: `importar tudo como semver de "semver"`.

## Pacotes

Pacotes instalados pelo gerenciador [`pacote`](https://github.com/DesignLiquido/pacote-go) ficam em `pacotes/llvm/<nome>/` e são importados pelo nome:

```delegua
importar { comparar, satisfaz } de "semver"
```

O compilador procura `pacotes/llvm/<nome>/pacoteca.jsonc` a partir do diretório do arquivo que importa, subindo até a raiz, e compila o `pontoDeEntrada` do manifesto junto com o programa. Módulos embutidos (`json`, `arquivos`, `processo`...) têm prioridade sobre pacotes de mesmo nome.

### Código nativo em pacotes

Um pacote pode trazer código C próprio, declarado em `nativo` no `pacoteca.jsonc`:

```jsonc
{
  "nome": "git",
  "pontoDeEntrada": "git.delegua",
  "nativo": {
    // Compiladas e ligadas junto com o programa; podem incluir os cabeçalhos da biblioteca de tempo de execução (ex.: "vetor.h").
    "fontes": ["c/git.c"],
    // Bibliotecas do sistema (-l): uma lista, ou uma lista por sistema operacional.
    "bibliotecas": { "linux": ["git2"], "darwin": ["git2"], "windows": ["git2"] }
  }
}
```

As funções dessas fontes são declaradas com `biblioteca="nativo"`, que não gera `-l` (ver [[Classes estrangeiras (FFI)|Classes-estrangeiras]]):

```delegua
@definicao(biblioteca="nativo", prefixo="git_delegua_")
classe estrangeira GitNativo {
    clonar(url: texto, destino: texto): inteiro
}
```
