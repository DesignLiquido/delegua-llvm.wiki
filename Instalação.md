## Pré-requisitos

- [Node.js](https://nodejs.org/pt), pelo menos a versão LTS;
- [Yarn](https://yarnpkg.com/);
- [CMake](https://cmake.org/);
- [LLVM](https://llvm.org/);

É possível fazer funcionar em Windows (roteiro abaixo), mas recomendamos um ecossistema baseado em Unix, como Linux e MacOS, que são mais fáceis de obter e configurar essas dependências.

Após instalar qualquer versão do Node.js, o Yarn pode ser instalado usando o seguinte comando:

```sh
npm i -g yarn
```

## Instalação para Linux

O script de instalação abaixo supõe uma distribuição Linux compatível com Ubuntu e Debian:

```sh
# Bibliotecas necessárias para adicionar o repositório do LLVM e instalar o LLVM
sudo apt-get update
sudo apt-get install -y wget gnupg lsb-release ca-certificates cmake zlib1g-dev build-essential python3

# Descarregar o script de instalação do LLVM
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 23

# Verificar se o LLVM foi instalado corretamente
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-23 230
sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-23 230
sudo update-alternatives --install /usr/bin/opt opt /usr/bin/opt-23 230
sudo update-alternatives --install /usr/bin/llvm-config llvm-config /usr/bin/llvm-config-23 230
clang --version
opt --version
llvm-config --version

# Após clonar este projeto, navegar para o diretório raiz e usar o comando
yarn
```

## Instalação para Mac

```sh
# O comando abaixo supõe que o Homebrew está instalado.
# Se você não sabe o que é o Homebrew, acesse: https://brew.sh/
brew install cmake llvm@17

# O Homebrew deve pedir para executar os comandos abaixo:
echo 'export PATH="/opt/homebrew/opt/llvm@17/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Após clonar este projeto, navegar para o diretório raiz e usar o comando
yarn
```

## Instalação para Windows

Para as séries 10 e 11 deste compilador, use o LLVM **23.1.x** com a mesma arquitetura do Node.js. Em uma máquina x64, o pacote de desenvolvimento a seguir inclui os cabeçalhos, bibliotecas e arquivos CMake que o `llvm-bindings` usa para construir o módulo nativo. Instale também a carga de trabalho **Desenvolvimento para desktop com C++** do Visual Studio, incluindo o Windows SDK e as ferramentas CMake para C++.

Baixe e extraia o [LLVM 23.1.6 para Windows x64](https://github.com/DesignLiquido/llvm-windows/releases/download/llvmorg-23.1.6/llvm-23.1.6-windows-2022.zip) usado na CI de `llvm-bindings`. Para gerar executáveis, instale também o [Clang 23.1.6 para Windows x64](https://github.com/llvm/llvm-project/releases/tag/llvmorg-23.1.6). Abra o PowerShell para Desenvolvedores do Visual Studio, vá até a raiz deste projeto e ajuste os caminhos abaixo. Se necessário, adicione ao `PATH` o diretório que contém `cmake.exe`.

```powershell
$llvm = 'C:\Estudos\LLVM-23.1.6-win64'
$clang = 'C:\Program Files\LLVM'
$env:Path = "$clang\bin;$llvm\bin;$env:Path"
$env:LLVM_DIR = "$llvm\lib\cmake\llvm"
cmake --version
clang --version
yarn install --frozen-lockfile
yarn executar exemplos/delegua/try-catch-simples.delegua -o demonstracao
.\exemplos\delegua\demonstracao.exe
```

O exemplo imprime `Exceção capturada`.

Se os pacotes tiverem sido extraídos para `.ferramentas` na raiz do projeto, execute `.\ferramentas\ativar-windows.ps1` em cada novo terminal para carregar o ambiente C++ e os caminhos do LLVM. Para usar outros locais, passe `-PastaLLVM` e `-PastaClang` ao script.

### Instalação de versões antigas

Temos dois outros projetos, [`llvm-bindings`](https://github.com/DesignLiquido/llvm-bindings) e [`llvm-windows`](https://github.com/DesignLiquido/llvm-windows), justamente para suportar essa instalação para Windows. Todo lançamento de versão em `llvm-windows` é feito a partir de uma versão do LLVM compilada no GitHub, e o `llvm-bindings` é atualizado para suportar essa versão. Por isso, é importante [seguir a paridade de versões entre os dois projetos](https://github.com/DesignLiquido/llvm-bindings?tab=readme-ov-file#compatibility). Toda versão maior deste projeto segue a mesma versão maior do `llvm-bindings`, e toda versão menor deste projeto segue a mesma versão menor do `llvm-bindings`.

Como exemplo, digamos que você quer instalar a versão 4 deste pacote, cuja paridade com `llvm-bindings` também é a versão 4. `llvm-bindings` na versão 4 utiliza o LLVM 17. A versão correspondente do `llvm-windows` é a versão 17.0.6, [listada aqui](https://github.com/DesignLiquido/llvm-windows/releases). Baixe o arquivo zip correspondente e descompacte o arquivo em um diretório qualquer (por exemplo, `C:\Estudos`). No exemplo do LLVM 17, o diretório descompactado deve ser `C:\Estudos\LLVM-17.0.6-win64`. Dentro deste diretório, deve haver um subdiretório `bin`, ou seja, `C:\Estudos\LLVM-17.0.6-win64\bin`, que contém os arquivos executáveis do LLVM, como `clang.exe` e `opt.exe`.

Adicione o diretório na sua variável de ambiente `PATH`, e crie uma outra variável de ambiente chamada `CMAKE_PREFIX_PATH`. Esta variável guarda o diretório que contém os arquivos `.cmake` necessários para que `llvm-bindings` saiba como construir o pacote no ambiente local. Considerando o diretório do `llvm-windows` que baixamos, estes arquivos vivem dentro do subdiretório `lib\cmake\llvm`. No nosso exemplo, `C:\Estudos\LLVM-17.0.6-win64\lib\cmake\llvm`.

### Alternativa: compilando fontes do LLVM

Você precisará baixar os fontes do projeto ([link direto aqui](https://github.com/llvm/llvm-project/archive/refs/tags/llvmorg-17.0.6.zip)), o instalador do CMake, que [pode ser a versão mais recente](https://cmake.org/download/) com todas as opções padrão marcadas no instalador, e algum Visual Studio versões 2022 ou mais recente. [Há uma versão Community que é gratuita](https://visualstudio.microsoft.com/vs/community/). Ao executar o instalador do Visual Studio, marque a opção "Desenvolvimento em Desktop com C++" (ou, em inglês, _"Desktop Development with C++"_).

Baixado o LLVM e instalados Visual Studio Code e CMake, abra um prompt de comando (ou uma janela do PowerShell), navegue até o diretório descompactado do LLVM (por exemplo, `C:\Estudos\llvm-project-llvmorg-17.0.6`) e dentro deve haver um diretório `llvm`, ou seja, `C:\Estudos\llvm-project-llvmorg-17.0.6\llvm`. Neste diretório, execute os seguintes comandos:

```powershell
mkdir build
cd build
# Compila para x64
cmake -Thost=x64 -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_INCLUDE_TESTS=OFF ..
cmake --build . --config Release
```

Após esses comandos, uma versão funcional do LLVM estará no diretório `C:\Estudos\llvm-project-llvmorg-17.0.6\llvm\build\Release\bin`.

Adicione o diretório na sua variável de ambiente `PATH`, e crie uma outra variável de ambiente chamada `CMAKE_PREFIX_PATH`. Esta variável guarda o diretório que contém os arquivos `.cmake` necessários para que `llvm-bindings` saiba como construir o pacote no ambiente local. Considerando os fontes do LLVM que baixamos, estes arquivos vivem dentro do subdiretório `llvm\build\lib\cmake\llvm`. No nosso exemplo, `C:\Estudos\llvm-project-llvmorg-17.0.6\llvm\build\lib\cmake\llvm`.

### Verificando a instalação

Seja qual for a forma que você escolheu para instalar o LLVM, é importante verificar se a instalação foi bem-sucedida. Para isso, abra um terminal (Prompt de Comando ou PowerShell) e execute os seguintes comandos:

```powershell
clang --version
opt --version
```

Se ambos imprimirem informações sobre a versão do LLVM, então a instalação foi bem-sucedida e o `PATH` do sistema está configurado corretamente.

O `cmake-js` precisa estar instalado globalmente e visível no `PATH` do sistema para que o CMake consiga localizá-lo durante a construção do pacote nativo (`llvm-bindings.node`). Após instalar com `yarn global add cmake-js`, certifique-se de que o diretório de binários globais do Yarn (ex.: `%LOCALAPPDATA%\Yarn\bin`) esteja no `PATH` do sistema.

```powershell
yarn global add cmake-js
yarn
```

A instalação e construção de pacotes deve ocorrer sem erros.
