# Ambiente: o que foi instalado, por quê, e como desinstalar

Este portfólio cobre dezenas de linguagens, e cada uma exige um compilador, um
interpretador ou um motor. **Nada disso cabe no git** — binários e *toolchains*
não são código do projeto, são o ambiente em que ele roda.

Então este arquivo é o registro. Ele existe por três motivos:

1. **para desinstalar depois.** O portfólio ocupa cerca de **11 GB** em
   *toolchains*, e a maior parte não serve para mais nada quando o projeto
   acabar. A seção [Desinstalando](#desinstalando) tem os comandos;
2. **para reinstalar.** Um clone novo numa máquina limpa precisa saber o que
   instalar, e cada README diz o que o seu projeto exige — este arquivo é a
   soma;
3. **para a conta de custo ser verificável.** A regra declarada do portfólio é
   **nenhum recurso pago**, e a coluna "licença" abaixo é o que torna isso
   conferível em vez de afirmado.

> **Tudo nesta página é livre e gratuito.** Nenhum item exige conta paga,
> licença comercial, teste expirável ou cartão de crédito. Os dois itens que
> **exigiriam** pagamento estão em [O que foi recusado por ser
> pago](#o-que-foi-recusado-por-ser-pago), e não foram instalados.

Tudo roda dentro do **WSL2 (Ubuntu 26.04)**, exceto os dois itens marcados
como Windows.

## Resumo do espaço

| onde | tamanho | o que é |
|---|---|---|
| `/nix` | **8,0 GB** | a *store* do Nix, do flake do p12-toolbelt |
| `~/toolchains` | 478 MB | V e Odin, baixados à mão (não há pacote apt) |
| `/usr/local/bin` | 358 MB | Gleam e scala-cli, instalados por tarball |
| imagens Docker | 2,0 GB + **16,0 GB** | do p03 (Go em `scratch`, kind, NATS), mais SQL Server (2,21 GB) e Oracle (13,8 GB) do p10 |
| `~/.cache` | 1,1 GB | caches de npm, cargo, hex, stack |
| `~/pharo` | 310 MB | VM e imagem do Pharo, do p14-first-code |
| LibreOffice | ~400 MB | o Basic do p12-toolbelt |
| pacotes apt | ~1,4 GB | ver a tabela abaixo |

O `/nix` é de longe o maior, e é o primeiro a remover: ele guarda uma cópia
independente de **todas** as dependências do flake, de propósito — é o que faz
o ambiente ser reproduzível, e o que o torna caro.

## Pacotes do apt

Instalados com `apt-get install`, e removíveis com `apt-get purge`. A data é \ jq
    bc maxima
do log do apt (`/var/log/apt/history.log`), não de memória.

| pacote | data | para quê | licença |
|---|---|---|---|
| `build-essential`, `cmake` | 2026-11-13 | C e C++ do p01-metal-vm | GPL |
| `rustc`, `cargo`, `rustfmt`, `rust-clippy` | 2026-11-13 | Rust do p01 e o NIF do p03 | MIT/Apache-2.0 |
| `linux-tools-common`, `linux-tools-generic` | 2026-11-14 | `perf`, para medir o p01 | GPL |
| `ghc` | 2026-11-14 | Haskell: o compilador do p02-forge-lang | BSD-3 |
| `erlang`, `elixir`, `rebar3` | 2026-11-14 | a plataforma do p03-otp-mesh | Apache-2.0 |
| `golang-go` | 2026-11-14 | o gateway do p03 | BSD-3 |
| `openjdk-21-jdk` | 2026-11-14 | Scala e Groovy, e o Loom do p03 | GPL+CE |
| `clojure` | 2026-11-14 | o `agent` vs GenServer do p03 | EPL-1.0 |
| `docker.io` | 2026-11-14 | a imagem `scratch` de 8,63 MB do p03 | Apache-2.0 |
| `nim`, `gnat`, `ldc`, `dub` | 2026-11-14 | portes Nim, Ada e D do p01 | variados, livres |
| `verilator`, `iverilog`, `ghdl` | 2026-12-02 | as três linguagens de hardware do p09-silicon, **simuladas em CPU** | GPL / LGPL |
| `guile-3.0`, `mit-scheme` | 2026-12-02 | os **dois** Schemes do porte R7RS do p02-forge-lang | LGPL-3 / GPL-2 |
| `chezscheme` | 2026-12-02 | tentado como segundo Scheme e **não serviu** — é R6RS, não traz `(scheme base)` | Apache-2.0 |
| `clang` | 2026-11-14 | o Odin precisa dele como *linker* | NCSA |
| `ocaml` | 2026-11-14 | o porte OCaml do p02 | LGPL-2.1 |
| `dotnet-sdk-10.0` | 2026-11-14 | o porte F# do p02 | MIT |
| `lua5.4` | 2026-11-14 | `cobertura.lua` do p12 | MIT |
| `tcl`, `expect` | 2026-11-14 | `dirige_repl.exp` do p12 | BSD |
| `rakudo` | 2026-11-14 | `gramatica_fasm.raku` do p12 | Artistic-2.0 |
| `groovy` | 2026-11-14 | `relatorio.groovy` do p12 | Apache-2.0 |
| `nix-bin` | 2026-11-14 | o flake do p12 | LGPL-2.1 |
| `sqlite3` | 2026-11-15 | SQL ANSI do p10-query-lab | domínio público |
| `postgresql`, `postgresql-client` | 2026-11-15 | PL/pgSQL do p10 | PostgreSQL License |
| `python3-pip`, `python3-venv` | 2026-11-15 | o venv dos motores do p10 | PSF |
| `fp-compiler` | 2026-11-15 | Pascal do p14-first-code | GPL |
| `ucblogo` | 2026-11-15 | Logo do p14 | GPL |
| `xvfb` | 2026-11-15 | **necessário** para o Logo — ver abaixo | MIT |
| `nodejs`, `npm` | 2026-11-15 | Blockly do p14 — e **o `wat2wasm` vem daqui**, ver abaixo | MIT |
| `gforth` (+ `gforth-common`, `gforth-lib`) | 2026-12-03 | o décimo porte da VM do p01 — **2,9 MB medidos** | GPL-3.0 |
| `regina-rexx` (+ `libregina3`) | 2026-12-03 | a quinta implementação do lote do p13 — **1,6 MB medidos**. Escolhido pelo decimal de precisão arbitrária nativo, e porque o padrão de **9 dígitos** é menor que os 12 do saldo | LGPL-2.1 |
| `yosys` + `tcl` | 2026-12-03 | o nível **formal** do p09 — **29,2 MB medidos**. O Yosys monta o *miter* e chama o SAT; o Tcl dirige o fluxo, que é o que Tcl faz em Vivado, Quartus e OpenROAD. `tcl` entra explícito ainda que o yosys o puxe: depender de dependência transitiva é como o projeto quebra quando o empacotador muda de ideia | ISC / BSD |
| `default-jdk` (OpenJDK **25.0.5.1**) | 2026-12-03 | o núcleo do p08 — **288 MB medidos**. Abriu o projeto que estava em zero; compila com `-Xlint:all -Werror`, porque aviso em núcleo de dados é defeito que ainda não aconteceu | GPL-2.0 com Classpath Exception |
| `kotlin` (kotlinc **1.3-SNAPSHOT**) | 2026-12-03 | o porte Kotlin do p08 — **281 MB medidos**. Versão de **2019**, e isso é restrição real: `maxWithOrNull` não existe nela. Está aqui porque é a que o apt dá sem cadastro | Apache-2.0 |
| `gobjc` + `libgnustep-base-dev` (GCC **15.2.0**, GNUstep **1.31.1**) | 2026-12-04 | o porte Objective-C do p08. Sem Xcode nem Clang da Apple: este é o Objective-C **de 2006** — sem `@[]`, sem blocos, sem `@autoreleasepool` | GPL-3.0 / LGPL-2.1 |
| `godot3` + `godot3-server` (**3.6.2**) | 2026-12-04 | o porte GDScript do p07 — **65 MB medidos**. A build **`-server`** é a headless de verdade, sem renderizador; a comum sobe OpenGL mesmo com `--no-window`. O ponto de entrada de um script `-s` é **`_initialize()`**, não `main()` | MIT |
| `naga-cli` **30.0.2** (via `cargo install`, **não é pacote apt**) | 2026-12-03 | o terceiro SPIR-V do p06 — compilador de referência do WebGPU, o mesmo do Firefox e do `wgpu`. Fica em `~/.cargo/bin`, que **não está no PATH de um bash não-interativo** | MIT/Apache-2.0 |
| `squeak-vm`, `etoys` | 2026-11-15 | tentativa de Smalltalk que **não funcionou** | MIT |
| `libreoffice-core`, `libreoffice-calc`, `libreoffice-script-provider-python` | 2026-11-15 | **LibreOffice Basic** do p12 — ver abaixo | MPL-2.0 |
| `unzip` | 2026-11-14 | extrair o V | Info-ZIP |
| `sqlmap`, `ffuf` | anteriores | **não são deste portfólio** | — |

### `xvfb` merece explicação

O pacote `ucblogo` do Ubuntu é compilado contra wxWidgets/GTK3/X11: é build
**só gráfico**. Sem um display ele não escreve nada em stdout — nem `--help` —
e sai com código 0.

`xvfb` dá um display virtual, e aí o UCBLogo real executa o programa real. A
saída é obtida pelo `openwrite`/`setwrite` da própria linguagem Logo, que
escreve num arquivo. Está detalhado no
[README do p14](https://github.com/Brunowdgaster/first-code).

### LibreOffice: instalado por decisão explícita

Foram **49 pacotes**, instalados com `--no-install-recommends` para não trazer
a interface gráfica inteira. O que eles habilitam é
`p12-toolbelt/basic/Cobertura.bas`: uma macro em **LibreOffice Basic** que
monta a cobertura de linguagens do portfólio como planilha auditável, com
`=SUM()` de verdade em vez de um total pré-somado.

**É livre (MPL-2.0)**, e é o substituto declarado do VBA — que exigiria Office
pago. A macro **não** usa `Option VBASupport`, de propósito: o objetivo é
mostrar a API nativa (UNO), não escrever VBA fingido num produto que não é o
Office. A suíte do p12 tem um teste que falha se esse `Option` aparecer.

### `squeak-vm` e `etoys` podem ser removidos agora

Foram instalados para tentar rodar Smalltalk sem interface. **Não funcionou**:
a VM sobe (`squeakvm -version` responde) mas a imagem do Etoys ignora o
arquivo `.st` passado como argumento, e nada é avaliado. Ficam registrados
aqui porque estão instalados, não porque sejam usados.

### `wat2wasm` não foi instalado: veio de carona no `npm`

O porte em WebAssembly do p01 (`ports/wasm/fvm.wat`) precisa do `wat2wasm`
para montar o `.wasm`, e ele já estava na máquina. Não por ter sido instalado:

```
wabt:amd64 (1.0.36+dfsg+~cs1.0.36-2ubuntu1, automatic)
```

O `automatic` diz que o apt o trouxe como **dependência** — da transação que
instalou `npm`, em 2026-11-15, para o Blockly do p14. O `apt-mark showmanual`
confirma que `wabt` não está entre os pedidos explicitamente.

Duas consequências, e as duas importam para a lista de remoção:

1. **não há nada a mais a desinstalar.** Remover `nodejs` e `npm` leva o
   `wabt` junto, porque ele é automático. A linha de cima da tabela cobre os
   dois;

2. **mas a dependência é invisível no código.** Quem purgar o `npm` para
   recuperar disco quebra o build do porte em WebAssembly, e a mensagem vai
   ser `wat2wasm: command not found` — que não menciona npm em lugar nenhum.
   O `ports/wasm/constroi.sh` por isso diz a instalação explícita
   (`sudo apt-get install wabt`) em vez de deixar o erro cru.

A CI do p01 **instala `wabt` de propósito**, e não confia nessa carona: o
runner do GitHub tem node na imagem, mas um pacote automático de hoje pode
deixar de ser dependência amanhã.

## Instalados fora do apt

Estes não têm pacote no Ubuntu 26.04, e foram baixados dos projetos oficiais.

| o que | onde | tamanho | para quê | licença |
|---|---|---|---|---|
| **V** | `~/toolchains/vlang` | parte dos 478 MB | porte V do p01 | MIT |
| **Odin** | `~/toolchains/odin` | parte dos 478 MB | porte Odin do p01 | BSD-3 |
| **Gleam** | `/usr/local/bin/gleam` | parte dos 358 MB | o nó Gleam do p03 | Apache-2.0 |
| **scala-cli** | `/usr/local/bin/scala-cli` | parte dos 358 MB | o gerador de carga do p03 | Apache-2.0 |
| **Nix store** | `/nix` | **8,0 GB** | o flake do p12 | LGPL-2.1 |
| **Pharo 11** | `~/pharo` | 310 MB | **Smalltalk** do p14 | MIT |
| **naga-cli 30.0.2** | `~/.cargo/bin/naga` | **6,1 MB** o binário; `~/.cargo` inteiro são **65 MB** com o registro e o cache do build | **WGSL** do p06 | MIT/Apache-2.0 |

### Mojo: pelo `pixi`, e SEM conta — o que mudou desde os tutoriais

**`~/ferramentas/mojo` 899 MB + `~/.cache/rattler` 103 MB + `~/.pixi` 70 MB =
~1,07 GB**, Mojo 1.2.0 — para o `p05-datalab`.

Licença: a biblioteca padrão é **Apache-2.0 com exceção de LLVM**; o
compilador é proprietário e **gratuito**, inclusive para uso comercial.
Nenhum pagamento, e — o ponto que importa — **nenhuma conta**.

Houve época em que a Modular exigia `modular auth` com um token do site. Isso
acabou, e foi **medido antes de instalar**:

```
https://conda.modular.com/max/linux-64/repodata.json   ->  HTTP 200, sem token
pacotes no canal: ['max', 'mojo', 'mojo-compiler']
```

Instalado com `pixi` (0.84.2, instalado junto), num projeto dedicado em vez de
global, para que a remoção seja um `rm -rf` e não uma caça a pacotes.

Remoção:

```bash
rm -rf ~/ferramentas/mojo ~/.cache/rattler ~/.pixi
```

> O `~/.pixi` sai junto porque o `pixi` foi instalado **para** o Mojo. Se
> outro projeto passar a usá-lo, esta linha precisa mudar — e é por isso que
> ela está escrita aqui e não só no comando agregado lá embaixo.

### Julia: por download, e a versão foi CONSULTADA

**`~/ferramentas/julia`, 288 MB comprimido, Julia 1.13.4** — para o
`p05-datalab`, onde o operador `\` resolve mínimos quadrados por QR e a
biblioteca padrão já traz `LinearAlgebra`.

Licença **MIT**, sem cadastro, sem chave.

Instalado em 2026-11-17 a partir do tarball oficial, e **não** pelo apt (o
Ubuntu empacota uma versão atrás) nem pelo `juliaup` (que instalaria um
gerenciador a mais para administrar uma única versão).

A versão não foi escolhida de memória: o script consultou
`julialang-s3.julialang.org/bin/versions.json` e pegou a mais nova marcada
como `stable`. Isso importa porque a sessão anterior deste portfólio perdeu
dois CIs por supor o nome de um arquivo de download — a convenção do Zig havia
mudado, e o `curl` sem `-f` baixou a página de erro com código de saída zero.

Remoção: `rm -rf ~/ferramentas/julia` — autocontido, nada no sistema.

### Pharo: por que por download, e não pelo apt

Nenhum Smalltalk utilizável está empacotado no Ubuntu 26.04, e isso foi
verificado antes de baixar nada:

| caminho | resultado |
|---|---|
| `gnu-smalltalk` | **não existe** — saiu do Debian por falta de manutenção |
| `squeak-vm` + `etoys` | instalam, a VM sobe (`-version` responde), mas a imagem do Etoys **ignora** o `.st` passado e nada é avaliado |

O Pharo é o descendente vivo do Smalltalk-80, é **livre (MIT)**, e tem modo de
linha de comando de primeira classe. São dois arquivos:

```bash
mkdir -p ~/pharo/vm ~/pharo/img && cd ~/pharo
curl -L -o vm.zip  https://files.pharo.org/vm/pharo-spur64-headless/Linux-x86_64/stable.zip
curl -L -o img.zip https://files.pharo.org/image/110/latest-64.zip
unzip -q vm.zip -d vm && unzip -q img.zip -d img
```

70 MB de VM e 23 MB de imagem, que descomprimidos dão 310 MB. Nada de conta,
licença ou cadastro.

## Pacotes de linguagem (pip, npm)

Ficam em caches ou em diretórios do projeto, e **não** no sistema.

| o que | onde | para quê |
|---|---|---|
| `kuzu`, `rdflib`, `owlrl`, `graphql-core` | `p10-query-lab/.venv` (44 MB) | Cypher, SPARQL e GraphQL do p10 |
| `blockly` | `~/.cache/p14-first-code` (34 MB) | Blockly do p14 |
| `vyper`, `py-solc-x`, `titanoboa` | `p11-chain/.venv` (**181 MB**) | Solidity e Vyper do p11 |
| `solc-v0.8.28` | `~/.solcx` (**15 MB**) | o compilador Solidity, **baixado** pelo py-solc-x |

> O `~/.solcx` é o único item desta tabela que **não** fica num diretório do
> projeto: o `py-solc-x` guarda os compiladores baixados no home do usuário,
> para compartilhá-los entre projetos. Como só o p11 usa Solidity, remover a
> pasta inteira é seguro — e o comando está na seção de remoção.
>
> E ele é a única parte do p11 que precisa de **rede**. Por isso o
> `python/compila.py` é um passo separado: uma falha de rede dentro de um teste
> apareceria como "divergiu", com a causa a três camadas de distância.

As versões são **fixas** em `requirements.txt` e `package-lock.json`. O motivo
está nos READMEs: a suíte do p10 afirma que o SPARQL 1.1 **recusa** `{1,3}`, e
uma versão futura do rdflib que aceitasse como extensão tornaria a
documentação errada em silêncio.

### E a assimetria entre os dois compiladores do p11

Vale registrar porque ela decidiu o desenho do projeto:

| | o que é | como chega |
|---|---|---|
| **Vyper** | pacote Python | `pip install vyper` — e a API fica em processo |
| **Solidity** | binário C++ | o `py-solc-x` **baixa** da página de releases |

A versão do `solc` é **fixa em 0.8.28**, igual ao `pragma` do contrato. O
`py-solc-x` instalaria a mais nova por padrão, e aí duas execuções em dias
diferentes compararia **compiladores diferentes** contra o mesmo Vyper — o que
mediria a evolução do `solc` em vez da diferença entre as linguagens.

### Por que o Blockly fica num cache fora de `/mnt/c`

Porque foi **medido**: com os 2302 arquivos do `node_modules` no sistema de
arquivos do Windows visto pelo WSL2, uma execução do gerador custava **1m38s**,
contra **1,7s** com as dependências no ext4. Noventa segundos de espera de
I/O para 2,8 segundos de CPU.

## Imagens Docker

| imagem | tamanho | para quê |
|---|---|---|
| `otpmesh-gateway:teste` | 8,63 MB | a imagem `scratch` do p03 — o número é o resultado |
| `golang:1.26-alpine` | 365 MB | build em dois estágios da anterior |
| `kindest/node` | 1,34 GB | o cluster local do p03 |
| `nats:2.10-alpine` | 38,7 MB | mensageria do p03 |
| `alpine:3.22` | 12,9 MB | base |
| `mcr.microsoft.com/mssql/server:2022-latest` | **2,21 GB** | **T-SQL** do p10-query-lab — SQL Server **Developer Edition**, gratuita para desenvolvimento |
| `container-registry.oracle.com/database/free:latest` | **13,8 GB** | **PL/SQL** do p10-query-lab — Oracle Database 23ai **Free**, gratuita e sem cadastro |
| `bc` | ~200 KB | P13 | A calculadora de precisão arbitrária do POSIX. Entra pelo que **não** tem: nenhum `round()`, nenhum modo de arredondamento, nenhum padrão para herdar. Costuma vir na imagem, mas a CI o instala explicitamente porque *"costuma"* não é garantia |
| `maxima` | ~95 MB | P05 | O sistema de álgebra computacional livre, e o substituto do Wolfram no plano. Usado pela **aritmética racional exata**: resolve o OLS em frações, sem um único arredondamento, dando ao projeto o referencial que 13 implementações em ponto flutuante não podiam dar. **Ressalva medida:** `maxima --version` TRAVA nesta instalação (índice da ajuda não gerado) — conferir com um `--batch-string` mínimo, nunca com `--version` |
| `jq` | ~1,5 MB | P10 | O processador de JSON em linha de comando, e o **quarto modelo de dados** do `query-lab`: documento. Entra porque faz a travessia de grafo **sem esquema, sem índice e sem `EXPLAIN`** — e porque parseia o próprio CSV, o que impede a comparação de medir o shell em vez da linguagem |
| `make` | 4.3 | **já estava** (essencial do sistema) | **nada a desinstalar** | declara o grafo de dependências do build do P09, e permite **medir** que ele é incremental |
| `clojure` | 1.12.0 | ~12 MB (+ JVM já presente) | `sudo apt-get remove --purge clojure` | oitavo porte do verificador do P02; o pacote do Debian é `clojure.main` direto — **`-M` não existe nele** |
| `emacs-nox` | 30.2 | ~46 MB | `sudo apt-get remove --purge emacs-nox` | nono porte do verificador do P02. **Instalar com `--no-install-recommends`**: sem isso ele arrasta o **Postfix**, um servidor de correio cujo `debconf` abre diálogo interativo e **trava a instalação** num processo sem terminal (medido: ~25 min parado, com o download já concluído). Rodar com `-Q`, ou os arquivos de site imprimem `Loading ...` em stdout |
| `pari-gp` | 2.17.3 | ~11 MB | `sudo apt-get remove --purge pari-gp` | a **autoridade aritmética** do P11: inteiros exatos e ilimitados contra os dois contratos EVM. **Instalar com `--no-install-recommends`** (deixa de fora `pari-doc`, `pari-galdata`, `pari-elldata`, `pari-seadata`, tabelas de teoria de números sem uso aqui). **`gp --version` não existe** — a flag entra em modo interativo e despeja as configurações |
| `algol68g` | 3.1.2 | ~1,8 MB | `sudo apt-get remove --purge algol68g` | o **Algol 68** do P13: a linguagem **sem tipo decimal nenhum**, onde o lote bancário tem de ser feito em centavos com `INT`. Instalado com `--no-install-recommends`. **Executa direto** (`a68g prog.a68`), sem passo de compilação e sem binário para limpar. **`a68g --version` funciona** — ao contrário do `gp` acima |
| `m4` | 1.4.21 | — | **nada a desinstalar** | o processador de macro do P12, que gera as três regras de `apt` para os 34 lugares. **Já estava instalado** — faz parte do conjunto básico de qualquer Debian, porque o `autoconf` depende dele. Entrou no portfólio sem custo de disco e sai sem trabalho |
| `gm2` + `gm2-15` | 15.2.0 | **0,2 MB** | `sudo apt-get remove --purge gm2 gm2-15` | o **GNU Modula-2** do P14, instalado com `--no-install-recommends`. Pesa quase nada porque o `gcc-15` já estava presente — é só o driver e a biblioteca. **Efeito colateral conferido:** instalar o `gm2` reescreveu a configuração do Free Pascal (`Saved old fpc-3.2.2.cfg`), e o `fpc` é a implementação de **referência** do P14. Testado depois: 288 linhas compiladas, código 0 — inofensivo, mas não suposto |
| `crystal` | 1.18.2 | ~24 MB | `sudo apt-get remove --purge crystal` | o **Crystal** do P04, instalado com `--no-install-recommends`. O binário gerado (`crystal/bin_view`, 1,6 MB) **não vai para o git** — reconstruído pela suíte em segundos |
| `haxe` + `neko` | 4.3.7 | ~30 MB | `sudo apt-get remove --purge haxe` | o **Haxe** do P04, a centésima linguagem, instalado com `--no-install-recommends`. O `neko` vem como dependência (é a VM em que o próprio compilador roda). O PHP e o JavaScript gerados **não vão para o git** — o que se versiona é a fonte |
| `valac` + `libglib2.0-dev` | 0.56.18 | ~0,3 MB (o valac) | `sudo apt-get remove --purge valac libglib2.0-dev` | o **Vala** do P01, a 101ª linguagem. O `valac` em si é minúsculo porque ele **gera C** e chama o gcc; o peso está no `libglib2.0-dev`, que vem como dependência e é onde mora o GObject — de onde sai a contagem de referência que é o ponto do porte. O binário gerado **não vai para o git** (`ports/.gitignore`), como os outros nove portes |
| `php-mbstring` | 8.4 | ~1 MB | `sudo apt-get remove --purge php-mbstring` | **exigido pelo alvo PHP do Haxe**, e o compilador não avisa: a compilação sai com código 0 e o programa morre com `Call to undefined function mb_internal_encoding()`. Achado ao rodar, não lido na documentação |

| `lua5.4` | 5.4.8 | **0,5 MB** | `sudo apt-get remove --purge lua5.4` | o **Lua**, que faz dois trabalhos: o `cobertura.lua`/`registro.lua` do P12, que são a **fonte de verdade da contagem de linguagens** deste portfólio, e a quarta implementação da física do P07. É a única das cinco do P07 onde um `float` vazado é **possível e detectável** — `math.type` acusa, e `string.format("%d", 3.0)` imprime `"3"`, então sem a guarda o vazamento seria invisível na comparação byte a byte |
| `glslang-tools` | 16.2.0 | ~8,5 MB | `sudo apt-get remove --purge glslang-tools` | o `glslangValidator`, que compila **GLSL e HLSL** para SPIR-V no P07 **sem GPU**. É o que torna "zero instruções de ponto flutuante" uma contagem **medida** e não uma promessa. A limitação dele é um achado registrado: o *frontend* HLSL **não tem `int64_t`** (o DXC tem, e não há pacote livre), o que forçou a emulação em limbs de 16 bits |
| `spirv-tools` | 2026.1 | ~22,5 MB | `sudo apt-get remove --purge spirv-tools` | `spirv-val` valida os dois módulos do P07 e `spirv-dis` **desmonta** — é de onde sai a contagem de `OpTypeFloat`/`OpF*` (tem de ser 0) e a prova de que o módulo GLSL usa `OpTypeInt 64 1` e o HLSL **não**. Sem desmontar, "o shader é inteiro" seria afirmação; com, é `grep -c` |
| `dotnet-sdk-10.0` **+ 7 pacotes** | 10.0.115 | **604 MB** | `sudo apt-get remove --purge "dotnet-*"` | o **.NET 10** do P07, a quinta implementação da física. **É o maior `apt` do portfólio** (os 8 pacotes ocupam `/usr/lib/dotnet` inteiro) — registrado com o tamanho à vista justamente porque é o que mais pesa na desinstalação. O que só ele prova: com `<CheckForOverflowUnderflow>` a aritmética fica `checked` e o estouro **levanta**, então é a única das cinco que consegue provar que *nenhuma multiplicação* estourou. O que ele **não** traz, dito primeiro: `/` trunca como em C++, então a concordância no `Tdiv` vem de graça e não é evidência |
| `micropython` | 1.26.1 | **0,8 MB** | `sudo apt-get remove --purge micropython` | o **MicroPython** do P09, que fecha o projeto em 8/8 rodando a ALU do RV32I idêntica à referência em C nos 5400 casos. Registrado como *Python* na contagem, **não** como 102ª linguagem: ele **implementa** Python, e contá-lo separado infla as distintas de graça. O achado é o eixo que o plano pedia: o idioma normal do CPython — acumular numa lista e `join` — **não cabe** no heap padrão (`MemoryError` em **48.600 bytes**, numa máquina com gigabytes livres), e a correção não foi aumentar o heap, foi trocar para **fluxo**. Nove vezes menor que o CPython no disco, seis vezes mais lento |
| `swiftlang` + `libswiftlang` | 6.1.3 | **2 410 MB** | `sudo apt-get remove --purge swiftlang libswiftlang` | o **Swift** do P08, a **102ª linguagem** — e um item que eu havia marcado como *bloqueado por não haver toolchain gratuito*, o que era **falso**: está no apt do Ubuntu, livre e sem cadastro. É **de longe o maior `apt` do portfólio** — e os "531 MB" que esta linha dizia antes estavam errados: era o tamanho do **download**, não do instalado. Medido com `dpkg-query -W -f=${Installed-Size}` na hora de remover: **2 328 MB** do `swiftlang` mais 82 MB do `libswiftlang`. Registrar o tamanho do `.deb` como se fosse o do disco subestimou este item em **4,5×**, e o erro só apareceu porque a remoção mediu de novo. O `.deb` principal tem 510 MB e o `apt-get` **travou** ao instalá-lo (o `dpkg-preconfigure` ficou dormindo em `do_wait` com um filho defunto, sem desempacotar nada por 25 min); resolvido instalando os dois `.deb` do cache direto com `dpkg -i`, que pula o passo do debconf |
| `dart` | 3.14.0 | **712 MB** | `sudo apt-get remove --purge dart` | o **Dart** do P08, que fecha o projeto em 5/5. Segundo maior `apt` do portfólio: o Swift tem 2 410 MB instalados (esta linha dizia que o Dart era o maior, comparando-o com o tamanho do *download* do Swift). Não conta como linguagem nova: o Dart já estava no P04 (`view.dart`) |
| o **repositório apt do Google** | — | ~0 MB | `sudo rm -f /etc/apt/sources.list.d/dart_stable.list /usr/share/keyrings/dart.gpg && sudo apt-get update` | o SDK do Dart **não está no apt do Ubuntu** (os pacotes com "dart" no nome de lá são a biblioteca de robótica DART e o Dart Sass). Então eu **acrescentei uma fonte apt e uma chave GPG ao sistema** — a única modificação de *confiança do sistema* feita neste portfólio, e por isso registrada em linha própria, com o comando que a desfaz |
> As duas são as **maiores imagens do portfólio por uma ordem de grandeza**, e
> entram só para as duas linguagens que faltavam no p10. Foram registradas
> aqui **antes** de serem baixadas, pela decisão do autor de que a lista de
> remoção não fica desatualizada.
>
> **E os números acima são correções.** O registro feito antes do download
> dizia "~1,5 GB" e "~2,5 GB", de memória. O medido é **2,21 GB** e
> **13,8 GB** — o do Oracle errado por mais de cinco vezes. A estimativa foi
> substituída pelo `docker images`, e fica dito que ela era estimativa:
>
> ```
> mcr.microsoft.com/mssql/server:2022-latest          2.21GB
> container-registry.oracle.com/database/free:latest  13.8GB
> ```
>
> Uma lista de remoção com número inventado não serve para decidir nada, que é
> exatamente para o que esta lista existe.
>
> As duas edições são gratuitas: **SQL Server Developer** é licenciada para
> desenvolvimento e teste, e **Oracle Database Free** é gratuita até para
> produção, com limite de 12 GB de dados e 2 GB de RAM — nenhum deles estorva
> um banco de 33 linhas. Nenhuma das duas pediu cadastro ou chave.
>
> **Elas não cabem juntas nesta máquina**, e isso foi medido: o WSL2 expõe
> 3,8 GB, o SQL Server reserva ~2,6 GB e o Oracle pede 2 GB. Então cada
> `roda.sh` **para o outro banco antes de subir o seu**, e a suíte roda os dois
> em sequência.

> ### O que **não** está nesta lista, e não deve ser removido
>
> Ao instalar o Dart eu descobri que **esta máquina já tinha o SDK**: há um
> **Flutter em `C:\meu_desenvolvimento\flutter`**, com `dart` 3.10.8 dentro, e
> ele está no `PATH` do Windows. **Não fui eu que o instalei.**
>
> Ele **não entra na lista de remoção** e não deve ser tocado.
>
> O que eu instalei foi o `dart` 3.14.0 do apt **dentro do WSL**, porque a
> suíte do P08 é bash e o `dart` do lado Windows é um script com fim de linha
> CRLF que o WSL não executa — o erro é
> ``env: $'bash\r': No such file or directory``.
>
> São duas instalações independentes: remover a do apt não afeta o Flutter.

## No Windows (fora do WSL)

| o que | para quê | licença |
|---|---|---|
| **AutoHotkey v2.0.31** | `Verifica-Ambiente.ahk` do p12 — lê o desktop do Windows e nomeia o que contamina uma medição | GPL-2.0 |
| **GitHub CLI** (`gh`) | publicar os repositórios e acompanhar o CI | MIT |

O AutoHotkey é *portátil*: um zip extraído, sem instalador e sem registro no
sistema. Remover é apagar a pasta.

## O que depende de CADASTRO, e por isso parou aqui

Diferente da seção seguinte: **estas são gratuitas**, não custam nada, e o
bloqueio não é dinheiro — é que instalá-las exige **criar uma conta**, e criar
conta em nome do autor é decisão dele, não minha.

| ferramenta | para quê | o que exige | medido em |
|---|---|---|---|
| **Wolfram Engine** | Wolfram Language no `p05-datalab` | **Wolfram ID** para ativar a licença (gratuita) | 2026-11-17 |
| **SAS OnDemand** | SAS no `p05-datalab` | conta SAS, e roda só na nuvem deles | 2026-11-17 |
| **PUB400** | RPG no `p13-legacy-bridge` | conta no sistema IBM i público | sessão anterior |
| **SAP BTP Trial** | ABAP no `p13-legacy-bridge` | conta SAP | sessão anterior |
| **Salesforce Dev Edition** | Apex no `p13-legacy-bridge` | conta Salesforce | sessão anterior |

O que foi verificado sobre o Wolfram, e o que não foi:

```
$ curl -I https://www.wolfram.com/engine/      ->  HTTP 200
```

A página responde e o download do Linux é público. **A ativação é que exige o
Wolfram ID** — o binário instala e se recusa a avaliar qualquer expressão sem
licença ativada. Então não há como medir "funciona" sem a conta, e eu paro
antes disso.

> Se o autor quiser essas cinco, o caminho é ele criar as contas e me dizer —
> aí as ferramentas entram, e o registro aqui passa a listar o que foi
> instalado com elas. Até então, as linguagens correspondentes ficam marcadas
> como **bloqueadas por cadastro**, e não como "a fazer", porque a diferença
> importa: nenhuma delas depende de mais trabalho meu.

### E o Mojo, que eu pensei que fosse deste grupo

O Mojo **não** exige conta, e isso foi medido antes de instalar:

```
https://conda.modular.com/max/linux-64/repodata.json   ->  HTTP 200, sem token
pacotes no canal: ['max', 'mojo', 'mojo-compiler']
```

Houve época em que a Modular pedia `modular auth` com um token do site. Hoje o
canal conda é público, e `pixi add mojo` resolve. Está registrado logo acima,
com o tamanho medido.

## O que foi recusado por ser pago

A regra do portfólio é **nenhum recurso pago**, e dois itens do plano original
batem nela:

| item | por quê | o que foi feito |
|---|---|---|
| **VBA** | exige Microsoft Office, que é pago | **feito** em LibreOffice Basic (livre), declarado como dialeto diferente — não como VBA. Ver `p12-toolbelt/basic/` |
| **Stata** | licença comercial, sem edição gratuita | declarado inviável em `VIABILIDADE.md` |

Verificado nesta máquina antes de decidir: não havia Office nem LibreOffice
instalado, e `Excel.Application`/`Word.Application` não estavam registrados.

## EXECUTADO em 2026-12-06 — 46 GB devolvidos

A limpeza abaixo **foi feita**. O que segue é o registro do que saiu, medido
antes e depois, não o plano.

| passo | devolveu | medido |
|---|---|---|
| `/nix` (store do flake do P12) | **8 GB** | `nix-collect-garbage -d` liberou 6,5 GiB em 5 519 caminhos; o `rm -rf /nix` fechou o resto |
| imagens e volumes Docker | **22 GB** | 8 imagens, 22,96 GB, 92 % recuperável; o Oracle Free sozinho era 13,8 GB |
| *toolchains* baixados à mão | **3 GB** | Julia 1,1 GB · Mojo 901 MB · cache do `rattler` 912 MB · V e Odin 478 MB · Pharo 384 MB · `gleam` 29 MB · `scala-cli` 134 MB |
| 66 pacotes apt (+ `autoremove`) | **~12 GB** | 5,6 GB de `Installed-Size` nos 66, mais as dependências que o `autoremove` levou |
| `.venv` do P10 e do P11, `~/.solcx`, `~/.cargo` | **246 MB** | 181 + 44 + 15 + 6 MB |
| AutoHotkey portátil, no Windows | **7,3 MB** | `%LOCALAPPDATA%\ahk2` |
| **total** | **58 GB → 12 GB** | `df -h /` antes e depois |

Estado final conferido: **0 pacotes em estado quebrado** (`dpkg -l | grep -c
'^i[FU]'`), `apt-get update` em 0, e nenhum dos 66 pacotes restante.

### O que NÃO saiu, de propósito

| o que | por quê |
|---|---|
| **Flutter em `C:\meu_desenvolvimento\flutter`** (2,82 GB) | **é do usuário**, pré-existente, não foi instalado por este portfólio. Conferido intacto depois da limpeza. O comando `dart` ainda responde na máquina **por causa dele** — e isso é o certo, não um resto |
| `build-essential`, `cmake`, `gcc`, `g++` | removê-los quebraria trabalho não relacionado. São de uso geral, ainda que tenham entrado por este portfólio |
| `git`, `python3`, `python3-pip`, `python3-venv`, `curl`, `wget`, `unzip`, `jq`, `bc` | idem: ferramenta de uso geral |
| `sqlmap`, `ffuf` | **anteriores a este portfólio**, já registrados como não sendo dele |
| `gh` (GitHub CLI, no Windows) | instalação normal do Windows, e sai por Configurações → Aplicativos se não for usada para outra coisa |

### Duas coisas que a remoção corrigiu

**1. O `swiftlang` era 4,5× maior do que este arquivo dizia.** A linha
registrava **531 MB**, que é o tamanho do **`.deb`**; o `Installed-Size` real
é **2 328 MB** (mais 82 MB do `libswiftlang`). O erro só apareceu porque medir
de novo faz parte de remover — e ele propagou: a linha do Dart afirmava ser *o
maior `apt` do portfólio* comparando o seu tamanho **instalado** com o
**download** do Swift.

**2. Purgar `postgresql` não remove o PostgreSQL.** O meta-pacote saiu e
`postgresql-18`, `postgresql-18-jit` e `postgresql-client-18` **ficaram** — 47
MB e um `psql` que ainda respondia. É o mesmo defeito que este portfólio já
havia documentado ao instalar o `tcl` explicitamente em vez de deixar o
`yosys` puxá-lo: **depender de dependência transitiva**, agora na direção da
remoção. Uma lista de desinstalação escrita a partir da de instalação herda
essa cegueira, e a única forma de ver foi conferir `command -v` depois.

---

## Desinstalando

### A condição: só quando os 14 projetos estiverem prontos E verdes no GitHub

**Nada desta seção deve ser executado antes disso**, e a razão é mecânica:
cada projeto depende do seu *toolchain* para o `verifica.sh` passar. Remover o
`ghc` quebra o p02; remover o `postgresql` quebra o p10; remover o Pharo
quebra o p14.

A condição tem três partes, e as três são **verificáveis por comando**:

```bash
# 1. os 14 projetos existem como repositório publicado
gh repo list --limit 50 --json name --jq '.[].name'

# 2. cada um com CI verde na última execução
for r in metal-vm forge-lang otp-mesh webstack datalab \
         gpu-arena engine tri-mobile silicon query-lab \
         chain toolbelt legacy-bridge first-code; do
  printf '%-16s ' "$r"
  gh run list -R "$(gh api user --jq .login)/$r" --limit 1 \
     --json conclusion --jq '.[0].conclusion'
done

# 3. a contagem de linguagens bate com a meta
lua5.4 p12-toolbelt/lua/cobertura.lua p12-toolbelt/lua/registro.lua
```

Enquanto qualquer das três falhar, a limpeza é **cedo**. E o custo de esperar
é disco, que esta máquina tem de sobra; o custo de antecipar é refazer a
instalação de um projeto inteiro para corrigir uma linha.

> Esta decisão é do autor do portfólio, registrada em 2026-11-17: *"colocar na
> lista de itens a apagar quando terminar todos os projetos e eles estarem
> certinhos no GitHub."*

### A ordem, e o que cada passo devolve

Em ordem de quanto espaço devolve. **Cada comando está escrito para ser lido
antes de rodar** — nenhum deles é reversível.

### 1. A store do Nix — 8,0 GB

```bash
# O jeito limpo: coletar o lixo e depois remover a store.
nix-collect-garbage -d
sudo apt-get purge -y nix-bin
sudo rm -rf /nix
```

A `nix-collect-garbage -d` sozinha devolve a maior parte, e é reversível no
sentido de que o flake reconstrói. O `rm -rf /nix` é definitivo.

### 2. Imagens Docker — 2,0 GB, e mais 16,0 GB com as de banco

```bash
# As duas de banco primeiro, por nome, porque sao as maiores:
docker rmi mcr.microsoft.com/mssql/server:2022-latest
docker rmi container-registry.oracle.com/database/free:latest

# E os volumes nomeados que elas criam, que o `rmi` NAO remove -- um banco
# apagado deixando o volume atras e a forma mais comum de "removi e o disco
# nao voltou".
docker volume ls --filter name=p10 -q | xargs -r docker volume rm

# Depois o resto:
docker system prune -a --volumes
sudo apt-get purge -y docker.io
```

### 3. Toolchains baixados à mão — 1,1 GB, mais 1,4 GB de Julia e Mojo

```bash
# Acrescentados em 2026-11-17/18, para o p05-datalab:
rm -rf ~/ferramentas/julia          # 288 MB, Julia 1.13.4
rm -rf ~/ferramentas/mojo           # 899 MB, Mojo 1.2.0 (ambiente pixi)
rm -rf ~/.cache/rattler ~/.pixi     # 173 MB, cache e binário do pixi
```

### Os de antes — 1,1 GB

```bash
rm -rf ~/toolchains                      # V e Odin
rm -rf ~/pharo                           # Pharo: VM e imagem
sudo rm -f /usr/local/bin/gleam /usr/local/bin/scala-cli
```

O Pharo é **autocontido**: nada dele vai para `/usr`, nada se registra no
sistema. Apagar o diretório remove a instalação inteira.

### 4. Caches — 1,1 GB

```bash
rm -rf ~/.cache/p14-first-code           # blockly
rm -rf ~/.cargo/registry ~/.hex ~/.mix
npm cache clean --force 2>/dev/null
```

### 5. Pacotes apt do portfólio — ~1 GB

```bash
sudo apt-get purge -y \
  ghc erlang elixir rebar3 openjdk-21-jdk clojure \
  dotnet-sdk-10.0 ocaml nim gnat ldc dub clang \
  rakudo groovy tcl expect lua5.4 \
  postgresql postgresql-client sqlite3 \
  fp-compiler ucblogo xvfb nodejs npm \
  squeak-vm etoys \
  libreoffice-core libreoffice-calc libreoffice-script-provider-python \
  rustc cargo rustfmt rust-clippy golang-go \
  linux-tools-common linux-tools-generic \
  verilator iverilog ghdl ghdl-mcode ghdl-common \
  guile-3.0 guile-3.0-libs mit-scheme chezscheme \
  gforth gforth-common gforth-lib \
  regina-rexx libregina3 \
  yosys tcl \
  default-jdk \
  kotlin \
  gobjc libgnustep-base-dev \
  godot3 godot3-server
sudo apt-get autoremove --purge -y
```

E o que **não** sai por aí, porque não veio do apt:

```bash
# Instalado com `cargo install`, mora em ~/.cargo/bin e o apt não sabe dele.
cargo uninstall naga-cli
```

> Esta linha existe porque o bloco de `apt-get` acima removeria tudo o que
> esta página lista **menos** o `naga` — e um inventário que esquece o que
> ele mesmo instalou tem o defeito que inventário nenhum pode ter. Os outros
> itens fora do apt estão na tabela "Instalados fora do apt", com o caminho
> de cada um para remoção manual.

> **Este bloco esteve QUEBRADO, e o defeito é exatamente do tipo que ele
> deveria evitar.** As três últimas linhas terminavam com `
` — **dois
> caracteres literais**, barra invertida e a letra `n` — em vez de uma quebra
> de linha. Em bash, `
` fora de aspas é só `n`, então o comando pedia a
> remoção de um pacote chamado `n`; o `apt-get` aborta num pacote
> desconhecido e **não remove nada**.
>
> O comando parecia certo na renderização do Markdown e teria falhado inteiro
> na hora de usar — que é o único momento em que alguém o executa. Achado em
> 2026-12-03, ao acrescentar o `gforth`.
>
> A lição é a mesma do resto do portfólio: **um comando que nunca foi
> executado não é um comando verificado**, é um rascunho com aparência de
> comando.

**Não** estão na lista, de propósito: `build-essential`, `cmake`,
`python3-pip`, `python3-venv` e `unzip` — são ferramentas de uso geral que
provavelmente existiam antes, ou que outra coisa na máquina usa.

### Os dois Schemes — 115 MB medidos, e um que foi instalado por nada

```
mit-scheme       56,3 MB      guile-3.0-libs   53,5 MB
chezscheme        4,8 MB      guile-3.0         0,1 MB
-----------------------------------------------------
TOTAL                                         115 MB
```

O `guile-3.0` ocupa **0,1 MB**: o conteúdo está em `guile-3.0-libs`, e purgar
só o primeiro deixaria 53,5 MB para trás. É o mesmo padrão do `ghdl`
(metapacote de 0 MB), e os dois estão na lista de purga por isso.

**O `chezscheme` está na lista e nunca foi usado**, de propósito registrado:
ele foi instalado para servir de segundo Scheme e **não serviu** — implementa
R6RS e não traz as bibliotecas do R7RS. Deixá-lo fora da lista esconderia
4,8 MB que entraram na máquina por uma hipótese que não se confirmou. Uma
tentativa refutada ocupa disco igual.

### As três ferramentas de hardware — 52 MB medidos

```
verilator        30,5 MB      ghdl-mcode        6,7 MB
iverilog          6,7 MB      ghdl-common       2,4 MB
ccache            1,7 MB      libsystemc-dev    2,4 MB
libsystemc        1,7 MB      libfmt10 + libhiredis  0,3 MB
-------------------------------------------------------
TOTAL                                          52 MB
```

Medido com `dpkg-query -Wf '${Installed-Size}'` sobre os dez pacotes que
`apt-get --just-print autoremove` diz que sairiam — não estimado.

São as três ferramentas **mais baratas** de todo o ambiente: 52 MB contra os
13,8 GB do Oracle e os 8,0 GB da store do Nix. O `ccache` e o `libsystemc`
vêm por dependência do Verilator, não por escolha.

O `ghdl` sozinho ocupa **0 MB**: é metapacote, e o conteúdo está em
`ghdl-mcode`. Isso importa na hora de purgar — `apt-get purge ghdl` deixaria
`ghdl-mcode` e `ghdl-common` para trás, e os dois estão na lista por isso.

### O Java tem duas versões, e só uma foi pedida

Auditado em 2026-11-17, porque a linha acima diz `openjdk-21-jdk` e o `java`
que roda **não é o 21**:

```
openjdk-21-jdk              287 MB   instalado MANUALMENTE (apt-mark showmanual)
openjdk-25-jre-headless     234 MB   entrou como DEPENDÊNCIA
default-jre-headless           —     idem

$ readlink -f $(command -v java)
/usr/lib/jvm/java-25-openjdk-amd64/bin/java
```

Ou seja: pedi o 21 (para Scala, Groovy e o Loom do p03), o apt trouxe o 25
junto, e é o **25** que o `java` resolve — então é ele que executa o
`scala-cli` e o Groovy.

Isso **não** é um furo na lista de remoção: o `apt-get autoremove --purge`
logo acima remove o 25, porque ele não é manual e nada mais vai depender dele
depois que o 21 sair. Está registrado porque a lista existe para ser
executada, e quem a ler merece saber que `purge openjdk-21-jdk` sozinho
deixaria 234 MB para trás.

E `sqlmap` e `ffuf` não são deste portfólio: foram instalados antes, em
outubro e novembro, e **não devem ser removidos por esta lista**.

### 6. Os diretórios de trabalho temporários

```bash
rm -rf ~/t14 ~/ucblogo-fonte ~/blockly-teste
```

### 7. O que o p11-chain instalou — 196 MB

```bash
rm -rf p11-chain/.venv      # 181 MB: vyper, py-solc-x, titanoboa
rm -rf ~/.solcx             # 15 MB: o solc 0.8.28 baixado
```

O `~/.solcx` fica no home e não no projeto, porque o `py-solc-x` compartilha os
compiladores baixados entre projetos. Só o p11 usa Solidity, então remover a
pasta inteira é seguro — se outro projeto passar a usar, esta linha precisa
mudar.

### 8. O venv do p10

Ele mora dentro do repositório, então sai com ele:

```bash
rm -rf "p10-query-lab/.venv"
```

### 8. No Windows

O AutoHotkey portátil foi extraído em `%LOCALAPPDATA%\ahk2`:

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\ahk2"
```

O GitHub CLI é instalação normal do Windows, e sai por Configurações →
Aplicativos, se você não usar para outra coisa.

## Como saber se este arquivo está desatualizado

```bash
# Os pacotes apt instalados, com data, direto do log do sistema:
sudo zgrep -h "^Start-Date\|^Commandline: apt" /var/log/apt/history.log* \
  | paste - - | grep -i install
```

Foi assim que a tabela acima foi montada — do log, não de memória. Se um
pacote aparecer ali e não aqui, este arquivo é que está velho.
