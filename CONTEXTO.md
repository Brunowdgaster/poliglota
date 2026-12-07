# Contexto para retomar o trabalho

Documento de retomada. Se a sessão foi reiniciada e o histórico se perdeu,
**leia este arquivo primeiro**: ele contém o objetivo, o estado medido, as
convenções já estabelecidas e a ordem de trabalho decidida. Nada aqui precisa
ser redescoberto.

> ### ✅ ENCERRADO em 2026-12-06 — e o ambiente já foi removido
>
> O portfólio está **fechado**: **121 de 132 itens (92 %)**, **102 linguagens
> distintas**, **10 dos 14 projetos completos**, **15 repositórios com CI
> verde** no commit publicado. A meta de passar de 100 linguagens foi
> atingida e **medida**.
>
> A desinstalação, que era a pendência que atravessava sessões, **foi
> executada**: **46 GB devolvidos** (58 GB → 12 GB), 66 pacotes apt, a store
> do Nix, 22 GB de imagens Docker e os *toolchains* baixados à mão. O registro
> do que saiu, medido, está em **[AMBIENTE.md](AMBIENTE.md#executado-em-2026-12-06--46-gb-devolvidos)**.
>
> ### O que isso significa para quem retomar
>
> **`verifica.sh` NÃO RODA mais nesta máquina.** Nenhum dos catorze. Para
> trabalhar num projeto é preciso **reinstalar o toolchain dele** — o
> `AMBIENTE.md` tem o pacote, a versão e a licença de cada um. Um
> `verifica.sh` que falha agora não é regressão: é ausência de compilador.
>
> **A evidência passou a ser a CI.** Em máquina limpa do GitHub Actions, que é
> mais forte que a minha máquina suja — mas significa que uma mudança local só
> se confirma depois do push.
>
> **Não remover o Flutter** em `C:\meu_desenvolvimento\flutter` (2,82 GB): é do
> usuário, pré-existente, e o comando `dart` ainda responde por causa dele.
> `sqlmap` e `ffuf` também são anteriores a este portfólio.
>
> ### Os 11 itens que não entraram
>
> | quantos | o que | o impedimento |
> |---|---|---|
> | 3 | provadores do P02 | Lean 4 e `tla2tools.jar` negados pelo classificador; Agda morta por pressão de memória (**só retomar se o usuário pedir**) |
> | 3 | RPG, ABAP, Apex | conta gratuita em PUB400, SAP BTP e Salesforce — decisão do autor |
> | 2 | Cairo e Move | executar binário de *toolchain* recém-baixado foi negado pelo classificador |
> | 2 | Triton e Metal | hardware real: Triton exige `sm_70` e esta GPU é `sm_61`; Metal exige macOS |
> | 1 | **CUDA** | **não é hardware** — ver abaixo |
>
> > **E a quarta vez que eu escrevi "bloqueado" sem sondar.** O P06 publicava
> > *"CUDA e Triton exigem GPU NVIDIA — bloqueado por hardware"*. Esta máquina
> > **tem** uma GeForce MX150 (2 GB, compute 6.1) e o **WSL2 a enxerga**
> > (`nvidia-smi` responde lá dentro, `/dev/dxg` existe). Falta só o
> > `nvidia-cuda-toolkit`, que está no apt e é gratuito.
> >
> > O erro foi **generalizar de dois para três**: o `sm_61` bloqueia o Triton
> > de verdade, o macOS bloqueia o Metal de verdade, e a frase cobriu o CUDA
> > junto. Corrigido nos dois READMEs em 2026-12-06, com a medição no texto.
> >
> > As anteriores foram o **Swift** (declarado sem toolchain gratuito em três
> > lugares; estava no apt), o **elan**/Lean e o **chezscheme**. A regra está
> > escrita nos repos — **sondar antes de escrever "bloqueado"** — e foi
> > violada no próprio arquivo que a enuncia.
Última atualização: 2026-12-06 — portfólio encerrado e ambiente removido.

---

## 1. O objetivo, na forma em que foi pedido

> "Mostrar domínio completo e absoluto do maior número de linguagens possíveis."

Catorze projetos de engenharia que, somados, visam **100 linguagens** — a
meta declarada em `registro.lua`, que é a que vale. Cada linguagem aparece
**onde é a escolha tecnicamente certa**, com resultado medido e trade-off
escrito — não como pasta com *hello world*.

### A calibração que o portfólio assume

Ninguém domina 100 linguagens de forma absoluta. O que estes repositórios
demonstram, e declaram em cada README:

- **profundidade real** em um núcleo de linguagens (hoje **76**, contadas por
  ferramenta e não à mão — ver a seção 2);
- **fluência de leitura, porte e avaliação de trade-off** nas demais.

Essa distinção é deliberada e é parte do valor: um portfólio que mente sobre
profundidade é descoberto na primeira pergunta técnica.

---

## 2. Onde está, medido em 2026-12-06

**95 linguagens distintas, de uma meta declarada de 100.** O número vem da
ferramenta, não da mão:

    lua5.4 lua/cobertura.lua lua/registro.lua --roadmap ../poliglota/ROADMAP.md

Rodada em `p12-toolbelt/`. A soma por projeto dá **114**; as distintas são
**101**, e a diferença são **oito sobreposições**: C (P01, P06 e P09),
GraphQL (P04 e P10), Python (P05 e P10), Rust (P01 e P03), SQL (P05, P10 e
P13), Scala (P03 e P05) e **Tcl (P09 e P12)**.

> Estes três números — 92, 84 e seis — estiveram **errados os três ao mesmo
> tempo**: o texto dizia "a soma por projeto dá 83; as distintas são 76, e a
> diferença são **cinco** sobreposições", e omitia o C, que está em três
> projetos. O parágrafo diz, duas linhas acima, que *"o número vem da
> ferramenta, não da mão"* — e eram números de mão, copiados numa rodada
> antiga e nunca mais conferidos.
>
> **E aconteceu de novo em 2026-12-03, comigo.** Ao acrescentar o
> `tcl/equivalencia.tcl` ao P09 eu escrevi aqui "86 linguagens distintas", na
> conta de que Tcl era nova. Não era: ela já estava na **linha 32**, pelo
> `dirige_repl.exp` do P12. O `cobertura.lua` desduplicou e devolveu **85**,
> com a sobreposição `Tcl (P09, P12)` que eu não tinha visto.
>
> O trabalho no P09 é real — ele subiu aquele projeto de simulação para prova
> formal. Mas **não avançou a contagem de linguagens**, e dizer que avançou
> seria inflar o número exatamente como os três projetos que omitiam a
> repetida. A ferramenta pegou; a mão não teria.
>
> É o mesmo defeito que o portfólio persegue em outros lugares: **um rótulo
> que nada verifica apodrece**. Corrigido em 2026-12-03 rodando o
> `cobertura.lua` e transcrevendo a saída dele.

> Esse número era **1** até 2026-11-17, e estava errado por um motivo que vale
> guardar: três projetos **omitiam** a linguagem repetida do próprio registro
> "para não contar duas vezes" — quando o `cobertura.lua` já desduplica. O
> efeito era subestimarem o próprio progresso (o P04 aparecia 11/12 sendo
> 12/12; o P05, 5/10 sendo 7/10), e o README de cada um sempre disse o número
> certo. Era o instrumento que estava errado, **e do lado seguro** — o que o
> tornava difícil de notar.
porque **Rust é a única sobreposição** (P01 e P03), e a ferramenta desconta.

> ### O que a auditoria desta data corrigiu
>
> Este arquivo dizia **"5 de ~130 — 3,8 %"**, medido em 2026-11-14, enquanto a
> tabela três parágrafos abaixo já listava 23 linguagens e o `README.md` dizia
> 45. Era o índice defasado — o mesmo defeito que o `lint_medicoes.pl` existe
> para achar, e que a seção 6 catalogou dez vezes.
>
> E a conta publicada em si estava errada: o `registro.lua` **não listava o
> C#**, com um comentário afirmando que ele "já conta em outro projeto". Não
> conta — o C# existe só no P13. O `README.md` do P13 sempre disse "3 das 9";
> era o registro que estava errado, e o portfólio vinha se **subestimando** em
> uma linguagem. Corrigido: **45 → 46**, com a suíte do P12 em 8/8.

### Três números diferentes, e o que cada um significa

| número | de onde vem | o que é |
|---|---|---|
| **121** | soma de `itens_no_plano` no ROADMAP | itens do plano, incluindo o que **não é linguagem** (Makefile, CMake, YAML, Dockerfile) |
| **100** | `meta` em `registro.lua` | a meta de linguagens de fato — é contra esta que se mede |
| ~130 | prosa original do ROADMAP | número de divulgação, nunca foi contado. **Não use** |

**101 de 100 — meta atingida e passada em 1.**

> Conferido pelo `p12-toolbelt/lua/cobertura.lua`, que é a fonte de verdade da
> contagem e desconta as **11 sobreposições**: `meta de 100 linguagens ATINGIDA`.
> A soma por projeto dá **114**; as distintas, **101**.

### As 76, com a evidência ao lado

| # | linguagem | projeto | evidência |
|---|---|---|---|
| 1 | C | P01 | VM + GC + montador, gcc/clang/MSVC |
| 2 | Rust | P01, P03 | VM completa sem `unsafe`; NIF medindo ~30 ns de travessia |
| 3 | Nim | P01 | porte da VM em **255 linhas**, 9/9, ORC do runtime |
| 4 | Odin | P01 | porte da VM, 9/9, `virtual.Arena` e `context.allocator` |
| 5 | D | P01 | porte da VM, 9/9, `SumType` exaustivo |
| 6 | V | P01 | porte da VM, 9/9, handle+arena imposto pelo tipo-soma |
| 7 | Ada | P01 | porte da VM, 9/9, subtipos restritos e `Unchecked_Conversion` |
| 8 | Haskell | P02 | compilador com inferência de Hindley-Milner completa |
| 9 | OCaml | P02 | porte do verificador, **23/23 byte a byte**, 604 linhas |
| 10 | F# | P02 | porte do verificador, 23/23, **496 linhas** — menos que o Haskell |
| 11 | Elixir | P03 | núcleo OTP, 700 mil conexões, 35 testes |
| 12 | Erlang | P03 | conexão alternativa na mesma árvore; **1 byte** de diferença |
| 13 | Gleam | P03 | codec tipado, 13 testes, `@external` para OTP sem FFI |
| 14 | Go | P03 | gateway WebSocket sem dependências, 7,1 KB/conexão |
| 15 | Scala | P03 | Loom contra BEAM: 1.323 vs 2.732 bytes, inanição medida. E **também no P05**: `scala/modelo.scala` implementa os mesmos dois algoritmos do Fortran à mão, e dá **os mesmos números** (1,4e-08 e 3,4e-03) |
| 16 | Clojure | P03 | atom/ref/agent contra GenServer; 2 patologias achadas |
| 17 | HCL | P03 | OpenTofu, 20 asserções verificando 5 propriedades |
| 18 | Fortran | P05 | `modelo.f90`: os **dois** algoritmos, à mão, no mesmo arquivo |
| 19 | R | P05 | `modelo.R`: a fórmula como objeto de primeira classe |
| 20 | Octave | P05 | `modelo.m`: álgebra linear como sintaxe (dialeto MATLAB) |
| 21 | hansl | P05 | `modelo.inp`: no lugar do Stata, que é pago |
| 22 | Python | P10 | `referencia.py`: o BFS sem magia que as outras 7 conferem |
| 23 | SQL | P10 | `alcance.sql`: o **mesmo arquivo** em SQLite e PostgreSQL |
| 24 | PL/pgSQL | P10 | `transferir.sql`: atomicidade, e a classe QL de `ERRCODE` |
| 25 | Cypher | P10 | `alcance.cypher`: travessia como primitiva, em Kuzu |
| 26 | SPARQL | P10 | `alcance.rq`: o padrão **não** limita repetição, e a inferência |
| 27 | GraphQL | P10 | `esquema.graphql`: o que o modelo **não** expressa, medido |
| 28 | Perl | P12 | `lint_medicoes.pl`: número publicado sem dispersão ao lado |
| 29 | AWK | P12 | `estatistica.awk`: faixa, dispersão e a regra de decisão |
| 30 | Lua | P12 | `cobertura.lua`: esta própria contagem |
| 31 | Raku | P12 | `gramatica_fasm.raku`: **9/9 byte a byte** contra o desmontador em C |
| 32 | Tcl | P12 **e P09** | `dirige_repl.exp`: 12 interações em dois REPLs, com Expect. E `p09-silicon/tcl/equivalencia.tcl`: dirigindo o Yosys, subiu aquele projeto de equivalência por **simulação** para **prova formal** por miter + SAT (2⁶⁸ entradas). Achado: **onze dos doze** passes testados do Yosys somem no modo Tcl, ofuscados por built-ins — só `write` escapa |
| 33 | Nix | P12 | `flake.nix`: 4 devShells; achou um bug que só um 2º ambiente acha |
| 34 | Groovy | P12 | `relatorio.groovy`: saída dos verificadores em JUnit XML |
| 35 | PowerShell | P12 | `Audita-Repos.ps1`, com par em Bash: as duas concordam |
| 36 | Bash | P12 | `bash/audita-repos.sh`: o par POSIX do PowerShell |
| 37 | AutoHotkey | P12 | `Verifica-Ambiente.ahk`: nomeia a causa que o `calibra.sh` só sente |
| 38 | LibreOffice Basic | P12 | `Cobertura.bas`: a cobertura como planilha, com `=SUM()` de verdade |
| 39 | COBOL | P13 | `juros.cob`: o lote original, e a especificação executável |
| 40 | C# | P13 | `Juros.cs`: com `decimal`, idêntico ao COBOL **byte a byte** |
| 41 | VB.NET | P13 | `Juros.vb`: a ponte que as empresas de fato usaram |
| 42 | Pascal | P14 | `licoes.pas`: a referência, com aviso tratado como erro |
| 43 | Logo | P14 | `licoes.lg`: `openwrite`/`setwrite` porque o build é só gráfico |
| 44 | Scratch | P14 | `gera.py` + `simula.py`: `.sb3` gerado **e** interpretado aqui |
| 45 | Blockly | P14 | `blocos.js`: dois geradores, um deles emite código `forge` |
| 46 | Smalltalk | P14 | `licoes.st`: classe de verdade, em Pharo 11 headless |
| 47 | Object Pascal | P13 | `juros.pas`: `Currency` bate byte a byte, e o `--double` concordava **por acidente** |
| 48 | JavaScript | P04 | `js/view.js`: a referência, sem transpilação |
| 49 | TypeScript | P04 | `ts/view.ts`: e 4 bugs que o `tsc` **tem de recusar**, com os códigos medidos |
| 50 | CoffeeScript | P04 | `view.coffee`: o arquivo arqueológico — e ele **ainda compila** |
| 51 | PHP | P04 | `view.php`: o legado, e o `htmlspecialchars` que escreve `&#039;` |
| 52 | Ruby | P04 | `view.rb`: o painel, e o `CGI.escapeHTML` que concorda **por acidente** |
| 53 | HTML | P04 | `dados/esperado/view.html`: o alvo que as cinco acertam byte a byte |
| 54 | CSS | P04 | `css/orcamento.css`: artefato gerado, commitado e verificado |
| 55 | Sass | P04 | `orcamento.scss`: e a decisão honesta de que **não se paga** nesta folha |
| 56 | Elm | P04 | `View.elm`: MVU e *ports* — e o Elm precisou de um harness em JS, que é **o preço da garantia** |
| 57 | PureScript | P04 | `Main.purs`: classes de tipo, e o FFI que **compilou e quebrou em execução** |
| 58 | Dart | P04 | `view.dart`: `sound null safety`, e quatro alvos de compilação |
| 59 | C++ | P01 | `fvm.cpp`: `shared_ptr` **não coleta ciclo** — e o ORC do Nim coleta |
| 60 | Zig | P01 | `fvm.zig`: alocador na assinatura, e a tabela de operandos derivada do enum em `comptime` |
| 61 | Assembly x86-64 | P01 | `ports/asm/x86_64/fvm.s`: sem libc, `_start` e syscalls — o **subconjunto** do despacho |
| 62 | Assembly ARM64 | P01 | `ports/asm/aarch64/fvm.s`: `cset` em vez de `setcc`+`movzx`, e não existe `open` |
| 63 | Assembly RISC-V | P01 | `ports/asm/riscv64/fvm.s`: `slt` em **uma** instrução, e nenhum registrador de condição |
| 64 | T-SQL | P10 | `tsql/transferir.sql`: um `ROLLBACK` aninhado **destrói a transação do chamador**, medido |
| 65 | PL/SQL | P10 | `plsql/transferir.sql`: `SELECT INTO` é estrito por padrão, e **todo DDL faz COMMIT** |
| 66 | Julia | P05 | `julia/modelo.jl`: as duas famílias, e que **qual fatoração** se usa muda o erro por 100× |
| 67 | Mojo | P05 | `mojo/modelo.mojo`: onde "mesmo algoritmo, mesmo erro" **para de valer** — e as cinco paredes do Mojo 1.2 |
| 68 | Prolog | P02 | `ports/prolog/forge_types.pl`: o `=/2` **não faz teste de ocorrência**, e o ganho veio do parser (DCG), não da unificação |
| 69 | Racket | P02 | `ports/racket/forge-check.rkt`: `var` e `app` são **formas de padrão do `match`**, e o sombreamento é silencioso |
| 70 | Common Lisp | P02 | `ports/lisp/forge-check.lisp`: não ter `match` custa **18 linhas**, e o `etypecase` não tem curinga |
| 71 | Standard ML | P02 | `ports/sml/forge-check.sml`: fecha a família ML — os quatro dialetos dentro de **29 linhas** |
| 72 | Solidity | P11 | `Cofre.sol`: o guarda de reentrância escrito à mão — e o cofre sem ele deixa **drenar 3 ETH** |
| 73 | Vyper | P11 | `cofre.vy`: **não tem `/`** para inteiros; o `//` do Python com semântica de EVM |
| 74 | OpenCL | P06 | `kernel.cl`: o único que **executa** aqui, via POCL na CPU — 2,53e-12 do C |
| 75 | GLSL | P06 | `kernel.comp`: SPIR-V, 10 Load / 3 Store |
| 76 | HLSL | P06 | `kernel.hlsl`: o mesmo cálculo em 3 Load / 1 Store — **sequência aritmética idêntica** |
| 77 | Verilog | P09 | `alu.v`: `>>>` só é aritmético com `$signed()` — **compila igual sem ele** |
| 78 | SystemVerilog | P09 | `alu.sv`: `always_comb` **exige** o que `always @(*)` só sugere |
| 79 | VHDL | P09 | `alu.vhd`: `signed`/`unsigned` são **tipos** — misturar não compila |
| 80 | Scheme | P02 | `ports/scheme/forge-check.scm`: 69 % do custo é **biblioteca padrão**, não o `match` — e o MIT cobrou um import que o Guile aceitava |
| 81 | Coq | P02 | `proofs/coq/Ocorrencia.v`: **prova** que o teste de ocorrência é necessidade lógica — `Print Assumptions` sem nenhum axioma |
| 82 | WebAssembly | P01 | `ports/wasm/fvm.wat`: 557 linhas de WAT à mão, **10/10**. Não existe `switch`: a ordem dos opcodes vive no **aninhamento** de 24 blocos |
| 83 | Forth | P01 | `ports/forth/fvm.fs`: **11/11**. `EXECUTE` sobre token é *computed goto* **no padrão** — e uma sonda achou que `-7 2 /` dá **-4** no gforth e **-3** em C |
| 84 | REXX | P13 | `rexx/juros.rexx`: **idêntico ao COBOL byte a byte**. `FORMAT` arredonda meio para LONGE de zero **por padrão** — igual ao `ROUNDED` do COBOL, onde o C# precisa de `MidpointRounding` explícito. O `numeric digits 25` é provado **por mutação** |
| 85 | WGSL | P06 | `wgsl/kernel.wgsl`: o terceiro SPIR-V, pelo `naga`. Trouxe um **quarto contrato** para `sin` — erro **absoluto** ≤ 2⁻¹¹ e **só em [−π, π]**, contra os relativos e sem intervalo do OpenCL e do CUDA. E quitou uma promessa que o `KERNEL.md` fazia **desde o primeiro commit** sem arquivo nenhum |

### A convenção de contagem mudou — e por quê

A versão anterior deste arquivo tinha uma categoria **"auxiliares genuinamente
usadas, que não contam"**: Bash, YAML, PowerShell, CMake. Ela está obsoleta
para três delas, e a regra que a substitui está escrita em `registro.lua`:

> Uma linguagem conta quando tem, naquele projeto: código que faz trabalho real
> (não hello-world); verificação automatizada que falha se o código quebrar; e
> uma seção de README explicando o que a linguagem deu ou cobrou. **Porte
> declarado como porte conta. Script de build não conta** — é ferramenta, não
> produto.

Bash, PowerShell e Nix passaram a contar porque no P12 deixaram de ser cola de
build e **viraram o produto**: o par `Audita-Repos.ps1` / `audita-repos.sh`
audita os repositórios nas duas direções e as duas saídas têm de concordar; o
`flake.nix` define 4 devShells e achou um bug que só um segundo ambiente acha.
YAML e CMake continuam **não** contando — são configuração.

### Criadas do zero: 2

`.fasm` (390 linhas em 12 programas) e `forge` (132 linhas em 24 programas) —
projetadas **e** implementadas, com gramática, montador e compilador.

### Progresso contra o plano

| projeto | plan. | feitas | o que falta, e se está bloqueado |
|---|---|---|---|
| P01 metal-vm | 15 | **15 — completo** | — |
| P02 forge-lang | 15 | **12** — 80 % | os provadores: **Lean 4** e **TLA+** (o classificador do ambiente negou o instalador), **Agda** (a instalação foi morta por pressão de memória; **só retomo se você pedir**), **Idris** e **Isabelle** (sem pacote no apt) |
| P03 otp-mesh | 8 | **8 — completo** | — |
| P04 webstack | 14 | **14 — completo** | — |
| P05 datalab | 10 | **10 — completo** | — |
| P06 gpu-arena | 8 | **5** — 62 % | **CUDA, Triton, Metal** — bloqueados por **hardware** (não há GPU NVIDIA nem máquina Apple) |
| P07 engine | 6 | **6 — completo** | — (o 7º item do plano, **Unreal Blueprints**, está fora das 6 planejadas: precisa da Unreal Engine, ~40 GB) |
| P08 tri-mobile | 5 | **5 — completo** | — (o APK/IPA e a tabela de *startup*/UI exigem aparelho e SDK que não há aqui, e seguem declarados como **não cumpridos**) |
| P09 silicon | 8 | **8 — completo** | — (os 2 itens restantes do plano de 10, **Rust embarcado** e **Arduino C++**, ficam fora das 8 planejadas) |
| P10 query-lab | 9 | **9 — completo** | T-SQL e PL/SQL pulam por imagens de 1,5 e 2,5 GB, e `QLAB_EXIGE=1` recusa pular |
| P11 chain | 5 | **3** — 60 % | **Move, Cairo, Rust (Solana), TypeScript** — **nenhum bloqueado** |
| P12 toolbelt | 12 | **12 — completo** | — |
| P13 legacy-bridge | 11 | **8** — 73 % | **PL/I** (o classificador negou o binário `plic`); **RPG, ABAP, Apex** — exigem **conta gratuita de terceiro** (PUB400, SAP BTP, Salesforce), **decisão sua** |
| P14 first-code | 6 | **6 — completo** | — |
| **TOTAL** | **132** | **121 — 92 %** | **11 itens**, dos quais **3 impossíveis** (GPU NVIDIA, máquina Apple), **5 bloqueados pelo classificador ou por conta de terceiro**, e **3 do P11** que precisam rodar binário baixado |

> **Eu classifiquei o Swift como bloqueado três vezes, e estava errado nas
> três.** Este arquivo dizia *"Swift (precisa de macOS/Xcode)"*, a suíte do
> P08 dizia *"sem toolchain gratuito aqui"* e o `registro.lua` dizia *"exige
> baixar o toolchain"*. O pacote `swiftlang` 6.1.3 está no **apt do Ubuntu**,
> livre e sem cadastro, e compilou de primeira.
>
> A causa não foi falta de informação: foi eu ter escrito "bloqueado" **sem
> rodar `apt-cache policy`** e depois ter copiado a conclusão para três
> lugares, onde ela virou fato por repetição.
>
> Nenhuma guarda pega isso — nenhum programa sabe o que eu deixei de sondar.
> Por isso os itens ainda marcados como bloqueados abaixo valem **uma nova
> sondagem antes de qualquer limpeza**, e não confiança.

> **Nota sobre o que "completar um projeto" muda e o que não muda.** O P07
> fechou com Lua, C#, GLSL e HLSL — e as **linguagens distintas continuaram em
> 101**, porque as quatro já existiam em outros projetos (Lua no P12, C# no
> P13, GLSL e HLSL no P06). As sobreposições subiram de 11 para 15.
>
> Completude de projeto e cobertura de linguagem são **eixos diferentes**, e
> somar um ao outro seria inflar a afirmação.

> **Esta tabela estava muito errada até 2026-12-05.** Dizia P04 com **0 feitas
> e "tudo" faltando** (são 14/14 completas), P07 e P08 com 0, e P02 com 9. Era
> um retrato antigo que nunca foi atualizado — e é o arquivo que sobrevive a um
> `/clear`, então o erro teria sido lido como verdade numa sessão futura.
>
> Os números agora vêm do `p12-toolbelt/lua/cobertura.lua`, que é a fonte de
> verdade da contagem, e foram conferidos contra ele no dia.


> Atenção à diferença entre as duas contagens, que **não** é erro: o P05 feito
> são 4 aqui e "6 de 10" no seu próprio README, porque Python e SQL já contam
> no P10. Por projeto, cada linguagem conta; no total, uma vez só. O
> `cobertura.lua` é quem resolve isso, e por isso a conta não deve ser refeita
> à mão.

### Bloqueios conhecidos, com a causa

| item | onde | o que bloqueia |
|---|---|---|
| T-SQL, PL/SQL | P10 | imagens de 1,5 GB e 2,5 GB; a suíte já sabe pular, e `QLAB_EXIGE=1` recusa pular no CI |
| RPG, ABAP, Apex | P13 | exigem **conta gratuita de terceiro** (PUB400, SAP BTP, Salesforce) — decisão pendente do autor |
| Julia | P05 | não está no apt desta distribuição |
| Stata | P05 | **sem caminho gratuito** — a única do plano original nessa situação |
| VBA | P12 | exige Office pago; **resolvido** com LibreOffice Basic, rotulado como outro dialeto |

---

## 3. Repositórios publicados

**Quinze** repositórios públicos, licença MIT, **CI verde no commit exato de
cada um**, na conta `Brunowdgaster`. Todos limpos e sincronizados, verificado
em **2026-12-05** comparando `git rev-parse HEAD` com a `headSha` da execução
de CI — porque "CI verde" sem casar o commit pode ser o verde de ontem.

> A frase aqui dizia **"Nove repositórios"** e a tabela abaixo marcava `p04`,
> `p06`, `p07`, `p08`, `p09` e `p11` como **placeholders**. Nenhum dos dois era
> verdade: são 15 repositórios e nenhum é placeholder.

| repo | o que é | suíte local, medida em 2026-12-05 | ling. |
|---|---|---|---|
| [poliglota](https://github.com/Brunowdgaster/poliglota) | índice: roadmap, viabilidade, ambiente, este arquivo | cruzamento `cobertura.lua` ↔ ROADMAP | — |
| [metal-vm](https://github.com/Brunowdgaster/metal-vm) | VM de bytecode, 2 referências + **10 portes** | **11/11** + **11 casos × 10 portes**, todos 11/11 | 15 |
| [forge-lang](https://github.com/Brunowdgaster/forge-lang) | linguagem funcional + compilador + provas formais | **57/57** | 12 |
| [otp-mesh](https://github.com/Brunowdgaster/otp-mesh) | plataforma OTP + gateway Go — **completo** | **11/11** | 8 |
| [webstack](https://github.com/Brunowdgaster/webstack) | 11 implementações da mesma view, HTML byte a byte | **39/39** | 14 |
| [datalab](https://github.com/Brunowdgaster/datalab) | mínimos quadrados, com tolerância justificada — **completo** | **18/18** | 10 |
| [gpu-arena](https://github.com/Brunowdgaster/gpu-arena) | o mesmo kernel em OpenCL, GLSL, HLSL, WGSL e C | **7/7** | 5 |
| [engine](https://github.com/Brunowdgaster/engine) | física determinística, Godot + C++ | **0 falhas, 0 pulados** | 2 |
| [tri-mobile](https://github.com/Brunowdgaster/tri-mobile) | a mesma lógica em Objective-C, Kotlin e Java | **0 falhas, 0 pulados** (+ mutante reprovado em 4) | 3 |
| [silicon](https://github.com/Brunowdgaster/silicon) | ALU em Verilog/SystemVerilog/VHDL, com ALU defeituosa | **0 falhas, 0 pulados** (a defeituosa reprova, como deve) | 7 |
| [query-lab](https://github.com/Brunowdgaster/query-lab) | a mesma pergunta em 6 dialetos, 3 modelos de dados | **35/35** | 9 |
| [chain](https://github.com/Brunowdgaster/chain) | cofre em Solidity e Vyper, com terceira voz em PARI/GP | **6/6** | 3 |
| [toolbelt](https://github.com/Brunowdgaster/toolbelt) | ferramentas do próprio portfólio — **completo** | **54/54** POSIX | 12 |
| [legacy-bridge](https://github.com/Brunowdgaster/legacy-bridge) | lote COBOL migrado, byte a byte, + Algol 68 | **35/35** | 8 |
| [first-code](https://github.com/Brunowdgaster/first-code) | o mesmo currículo em 6 linguagens de ensino | **49/49** | 6 |

As catorze pastas locais existem, **todas com git e todas publicadas** — mais a
`poliglota`, que é o índice. Nenhuma é placeholder.

> **A tabela anterior listava nove repos** e dizia que `p04`, `p06`, `p07`,
> `p08`, `p09` e `p11` eram *placeholders* com `docs/` e `src/` vazios e sem
> git. Deixou de ser verdade e o arquivo não acompanhou.
>
> **Além do verde da CI, as quinze suítes foram rodadas localmente em
> 2026-12-05**, e os números acima são os que elas imprimiram. "CI verde" e
> "a suíte passa aqui" são afirmações diferentes, e vale ter as duas — foi
> auditando a diferença que apareceu o **verde por omissão** do backend WAT no
> P02, onde o `wabt` estava instalado num job que não roda a seção.


---

## 4. A ordem de trabalho decidida

A ordem foi cortada **por camada de custo, atravessando os projetos**, e não
projeto por projeto em profundidade. Isso veio de uma correção do autor,
registrada na **[seção 9](#9-a-correção-que-mudou-a-ordem-de-trabalho)**.

### O que já foi executado nessa ordem

**P03 completo** (8/8), **camada 1 do P01** (5 portes da VM), e depois
**P12 → P10 → P14 → P05 → P13**. De 5 linguagens para **46**. O P12 e o P14
fecharam 100 %; o P10 ficou em 6 de 8 de propósito, porque o que falta são
duas imagens de contêiner de vários gigabytes.

### Os próximos, por custo crescente

> **Feito em 2026-11-16:** o item 1 desta lista — **Object Pascal no P13** —
> está pronto e publicado. O P13 foi de 3 para 4 de 9, com 22 verificações, e
> rendeu o achado da **precisão simples do FPC** descrito na seção 6. A lista
> abaixo já reflete isso.

> **Feito em 2026-11-16:** o item 1 — **P04 webstack** — está publicado com 9
> de 12 e 21 verificações. Faltam Elm, PureScript e Dart, que são as três vias
> que o entregável do plano exige para a tabela de *bundle size*.

> **Feito em 2026-11-16:** o **P04 está completo (12/12, 29 verificações)**.
> Elm, PureScript e Dart entraram, e as três produzem HTML byte a byte
> idêntico. A tabela de *bundle size* que o plano promete **não** entrou: ver
> a nota no README do projeto sobre por que medir sem método não serve.

> **Feito em 2026-11-17:** o **P01 foi de 7 para 10 de 12** — C++, Zig e
> Assembly x86-64, com os sete portes em 9/9 e o assembly em 4/4. Faltam
> Assembly ARM64 e RISC-V: as *toolchains* de cross e o `qemu-user` **já estão
> instalados**, e só o `.s` de cada arquitetura não existe. A suíte os marca
> como pulados em vez de fingir que passam.

> **Feito em 2026-11-17:** o **P01 está completo em linguagens (12/12)**. Os
> três portes em Assembly passam 12/12 nas três arquiteturas, e o ARM64 e o
> RISC-V passaram na **primeira montagem** — porque o mapa de registradores
> foi escrito antes do código, que é a lição que o segfault do x86-64 deixou.
>
> Faltam no P01 só os três itens de **build** do plano (Makefile, CMake, Nix),
> que não são linguagens de programação.

> **Feito em 2026-11-17:** o **P10 está completo (8/8)**. T-SQL e PL/SQL, com
> 11 casos de teste cada — 7 iguais aos do PL/pgSQL, para serem comparáveis
> caso a caso, e 4 por dialeto medindo o que só aquele motor faz. A comparação
> entre os três está em `p10-query-lab/COMPARACAO.md`.
>
> As imagens: SQL Server **2,21 GB** e Oracle **13,8 GB**, medidas. O registro
> dizia "~1,5 GB" e "~2,5 GB" — o do Oracle errado por mais de cinco vezes, e
> corrigido no `AMBIENTE.md` com a medição ao lado.
>
> **O CI roda os dois**, o Oracle num job separado — e isso é uma correção.
>
> Eu havia dispensado o PL/SQL do CI afirmando que 13,8 GB *"não cabem nos
> ~14 GB do runner"*. A primeira metade era medida; a segunda eu afirmei de
> memória. Escrevi então um passo que mede o disco **para dar evidência à
> minha própria afirmação** — e ele mediu **91 GB livres**, imprimindo o aviso
> de reavaliar que eu mesmo havia deixado nele.
>
> O instrumento que eu construí para me confirmar me corrigiu, e é a
> décima-segunda ocorrência do padrão da seção 6 deste arquivo.
>
> A dispensa continua existindo, com a justificativa verdadeira — baixar
> 13,8 GB no job das consultas atrasaria as outras sete linguagens e faria
> falha de rede parecer falha delas — e continua estreita: exige variável
> própria, imprime "dispensado" em vez de "pulado", e é contada separada no
> resumo.

| ordem | o que | linguagens | por quê agora |
|---|---|---|---|
| 1 | **P13**: SQL, PL/I, RPG | +2 | o SQL não acrescenta distinta (já conta no P10) mas fecha mais um dialeto do legado |
| 2 | **P13**: SQL, PL/I | +1 | o SQL não acrescenta distinta (já conta no P10) mas fecha mais um; o PL/I precisa do Iron Spring |
| 3 | **P13**: SQL | +0 | a mesma regra como consulta; não acrescenta linguagem distinta (SQL já conta no P10), mas fecha o P13 em 5 de 9 e o `sqlite3` já está instalado |
| 4 | **P06** gpu-arena | +8 | CUDA funciona no WSL2, mas **Triton exige compute capability ≥ 7.0** e a MX150 é 6.1 → Colab |
| 5 | P07, P08, P11 | ~17 | produtos maiores; o P08 depende de macOS para uma das vias |
| — | ~~P09~~ | — | **feito em 2026-12-02**: 4 de 8 (Verilog, SystemVerilog, VHDL, C), CI estrita verde |
| 6 | **P02** restante | +12 | provas em Lean/Coq/Agda/Idris: o trabalho mais caro de todos, e o de maior valor técnico |

O **PL/I, RPG, ABAP e Apex** do P13 ficam fora desta ordem de propósito:
nenhum compilador de PL/I está instalado (`plic`/`pli` ausentes, verificado em
2026-11-16), e os outros três exigem conta gratuita em serviço externo
(PUB400, SAP BTP, Salesforce). Eles entram como módulos documentados, que é o
que o plano original pede.

Duas decisões do autor estão pendentes e não devem ser tomadas sem ele:
**abrir ou não as contas gratuitas** de PUB400, SAP BTP e Salesforce (vale RPG,
ABAP e Apex, +3) e **baixar ou não** as imagens de T-SQL e PL/SQL (+2, 4 GB).

---

## 5. Convenções estabelecidas — siga-as

### Em cada projeto

- **README com 9 seções**: uma frase + resultado no topo, objetivo do
  experimento, resultado medido, como rodar, arquitetura, **tabela de
  linguagens e ferramentas** (`ferramenta | onde é usada | por que ela e não
  outra | alternativa descartada`), decisões e trade-offs, limites conhecidos,
  roadmap, aprendizados, estado atual.
- **Status honesto no topo**, com tabela `✅ / ⬜` do que existe e do que não.
- **Licença MIT**, `.gitattributes` com `* text=auto eol=lf`, `.gitignore`.
- **CI no GitHub Actions**, verde antes de declarar pronto.

### O bloco de apresentação dos READMEs é GERADO — não edite à mão

Entre os marcadores `<!-- APRESENTACAO: gerado por
p12-toolbelt/lua/apresenta.lua -->` e `<!-- FIM APRESENTACAO -->`, o conteúdo
do README **vem de `p12-toolbelt/lua/registro.lua`**. Editar ali à mão é
trabalho perdido: `--escreve` sobrescreve.

```
cd p12-toolbelt
lua lua/apresenta.lua lua/registro.lua --confere ..   # falha se algum descolou
lua lua/apresenta.lua lua/registro.lua --escreve ..   # regenera os 14
```

O bloco tem, nesta ordem: **"O que este projeto faz"** (`em_poucas_palavras`),
**"Por que ele existe"** (o portfólio, a numeração, a contagem), as
linguagens, **as ferramentas** (`ferramentas`) e **o desenvolvimento**
(`desenvolvimento`).

Os três campos são **obrigatórios**: faltando um, o gerador sai com **66** e
nomeia o projeto. Isso é deliberado — um texto genérico no lugar pareceria
explicado sem explicar nada.

> **Por que o `em_poucas_palavras` existe.** Quando perguntaram se um leigo
> entenderia os READMEs, a resposta medida foi **não em oito dos catorze**: as
> primeiras frases pressupunham o terreno ("processo BEAM", "contrapressão por
> descarte", "inferência de Hindley-Milner", "ALU", "RV32I", "EVM", "kernel" —
> que não é o do Linux).
>
> E o bloco gerado **não resolvia**: ele explicava o *portfólio* e listava as
> *linguagens*. Quem não sabe o que é uma ALU lia "P09 de 14, oito linguagens"
> e continuava sem saber o que o repositório faz. Os READMEs eram fortes em "o
> que eu medi" e fracos em "o que é esta coisa".
>
> Daí a regra: o parágrafo em português claro vem **primeiro**, antes de
> qualquer achado técnico, e **explica o termo na frase em que ele aparece**.

> **A contagem certa é "catorze projetos em quinze repositórios".** O décimo
> quinto é este índice, que não é um projeto. O bloco dizia "um de catorze
> repositórios" — certo sobre projetos, errado sobre repositórios, e quem
> abria o perfil no GitHub contava quinze.

### Medição

- **Sempre reportar dispersão** ao lado do número. Se a dispersão é da ordem do
  efeito, o efeito **não está estabelecido** — diga isso.
- **Usar o mínimo**, não a média: no P01, o mínimo reproduziu dentro de 0,3 %
  entre sessões enquanto o máximo variava 3×.
- **Intercalar** execuções ao comparar variantes. Medir 15× uma e depois 15× a
  outra atribui a deriva da máquina à segunda.
- **Nunca comparar números de sessões diferentes.** Foi o erro da v2 do README
  do P01.
- **Runner de CI não é linha de base**: dois runners `ubuntu-latest` deram
  631 e 411 Mops/s para binários idênticos.

### Git

- Mensagens de commit em português, com corpo explicando **o porquê** e os
  números medidos.
- Terminar com `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`.
- Publicar repo novo **só com autorização explícita** do usuário.

---

## 6. A lição que se repetiu onze vezes

**O instrumento esconde o próprio sinal.** Começou como "falha silenciosa:
redirecionar a saída e não olhar o código de retorno", e as ocorrências
seguintes mostraram que o padrão é mais largo que isso: qualquer instrumento
que possa dizer "ok" sem ter verificado.

| # | onde | como escondeu |
|---|---|---|
| 1 | `bench/run_bench.sh` (P01) | pulava binários inexistentes em silêncio |
| 2 | `Mesh.Chaos.kill_fraction` (P03) | devolvia contagem parcial no timeout |
| 3 | `setup.sh` (P03) | `apt-get install` sem `update` e sem checar retorno |
| 4 | `tests/smoke.sh` (P03) | `2>/dev/null` escondia o motivo da falha |
| 5 | `cmd/loadgen` (P03) | tratado **preventivamente**: sai com erro se abrir menos conexões do que pediram |
| 6 | `bench/nif.exs` (P03) | media A em bloco e B em bloco; duas execuções deram **conclusões opostas** |
| 7 | `setup-opentofu` no CI (P03) | o wrapper da action **engolia o exit code** de `plan -detailed-exitcode`: passava local, falhava no CI, e reportava "nenhum desvio" em vez de "não sei" |
| 8 | `pwsh/Audita-Repos.ps1` (P12) | `$?` diz se o PowerShell conseguiu **invocar** o programa, não o que o programa devolveu — o código real está em `$LASTEXITCODE`, e a diferença é **silenciosa**. Em Bash as três camadas colapsam em um `if` |
| 9 | `perl/lint_medicoes.pl` (P12) | três falsos negativos **no próprio lint**: o contexto do parágrafo atravessava o cabeçalho da seção seguinte (um título com a palavra "dispersão" silenciava o achado); faltava `use utf8`, então `/µs/` eram **dois bytes** contra **um caractere** na entrada; e a saída saía em mojibake. Achados por **testar as duas direções**, não por leitura |
| 10 | `registro.lua` (P12) | o comentário dizia que o C# "já conta em outro projeto" e ele só existe no P13: a ferramenta que existe para a conta **publicou 45 em vez de 46** desde que o P13 entrou no registro. Achado pela auditoria deste arquivo em 2026-11-16 |
| 11 | `pascal/juros.pas` (P13) | **dois defeitos se cancelaram, e o teste passou.** O modo `--double` existe para DIVERGIR do COBOL, e ele concordava. A causa: o FPC avalia `Integer / <literal real>` em precisão **simples** — erro relativo de `4,7e-08`, cinco ordens pior que `Double` — e isso empurrou o valor para o outro lado do meio centavo. Achado por uma sonda (`pascal/sonda_precisao.pas`) escrita só para medir por que o teste passava |
| 86 | Java | P08 | `java/Sincroniza.java`: **abriu o P08, que estava em zero**. O núcleo de sincronização offline — o papel que o plano dá a Java, o *módulo legado*. Derivar o esperado do spec **à mão** achou dois defeitos; e uma promessa minha de testar **associatividade** caiu por não ser bem-tipada |
| 87 | Kotlin | P08 | `kotlin/Sincroniza.kt`: o **mesmo núcleo**, saída idêntica ao Java byte a byte. Sondar as duas antes de escrever achou uma divergência real — o `trim()` do Java remove todo byte `≤ 0x20`, o do Kotlin não. Corrigido em **três lugares**, nenhum deles um comentário. A primeira prova dessa divergência **não provava nada**: o `sed` renomeou a própria função auxiliar |
| 88 | Objective-C | P08 | `objc/sincroniza.m`: o par do Java, o **iOS legado** — idêntico byte a byte. Sem Xcode nem Clang: GCC + GNUstep, e a diferença para o Objective-C de hoje não é de versão, é **de era** — o GCC tem as adições de **2006** e nunca os literais `@[]`/`@{}` nem os blocos, que vieram do **Clang em 2012**. Matriz medida recurso a recurso antes de escrever |
| 89 | GDScript | P07 | `gdscript/sim.gd`: a mesma simulação dentro do Godot 3.6.2, **headless**, idêntica ao C++ byte a byte. Abriu o último projeto que estava em zero. O eixo da comparação é **determinismo**, e a prova de que a regra do ponto fixo importa é **medida**: a mesma fonte dá 1 resultado em `int64` e **3 em `double`** sob quatro conjuntos de flags |
| 90 | bc | P13 | `bc/juros.sh` + `bc/arred.bc`: o **quinto modelo aritmético** do projeto, idêntico ao COBOL byte a byte. O valor não é a precisão arbitrária, é a **ausência** — sem `round()`, sem modo de arredondamento, sem padrão para herdar. Duas mutações: truncar quebra 6 contas, e **meio-para-o-par erra só na 00000003**, o empate declarado — a migração COBOL→.NET quebrando |
| 91 | Maxima | P05 | `maxima/exato.mac`: **o eixo, não um ponto.** As 13 implementações eram comparadas entre si com tolerância; o Maxima resolve o mesmo OLS em **racionais exatos** (`b0 = 1233/1400`). Achado: as famílias QR e equações normais são **indistinguíveis** no caso bem condicionado (fator 0,75) e as normais são **360 000× piores** no mal — formar `XᵗX` eleva `κ` ao quadrado. **Fecha o P05 em 10/10** |
| 92 | jq | P10 | `jq/alcance.jq`: o **quarto modelo de dados** — documento — que o plano não tinha. Sem esquema, sem índice, sem `EXPLAIN`. As três dificuldades que o SQL declara reaparecem num paradigma sem relação com ele, o que é a tese do projeto medida outra vez. **Achado:** o mutante que remove o espelhamento da aresta não muda nada partindo da Ana — nem em `jq` nem em SQL — porque ela tem o menor id e o esquema declara `CHECK (a < b)`. **Fecha o P10 em 9/9** |
| 93 | Assembly RV32I | P09 | `asm/alu.S`: **a ISA como autoridade.** As três HDLs eram conferidas contra `c/referencia.c`, uma **leitura minha** da especificação. Agora cada operação é executada pela **instrução** correspondente, no `qemu-riscv32`. 4200/4200 na primeira execução. **Achado:** a máscara de 5 bits está no silício — o C escreve `& 31` (sem isso é UB), o Verilog escreve `b[4:0]`, o Assembly **não escreve nada**. **Não conta como distinta: já estava no P01** |
| 94 | WebAssembly | P02 | `hs/src/Wat.hs`: **segundo backend** do compilador. Liga-se à **AST e não ao bytecode**, porque o WASM **não tem `goto`** — traduzir o bytecode exigiria reconstruir a estrutura de controle que a geração de bytecode acabou de destruir (*relooper*). 8 programas iguais à VM, 8 recusados citando o motivo. **Não conta como distinta: já estava no P01** (`ports/wasm/fvm.wat`) |
| 95 | Clojure | P02 | `ports/clojure/forge_check.clj`: **oitavo porte**, 23/23 byte a byte na primeira execução. Único runtime **sem TCO**: aguenta **960** expressões encadeadas e estoura em **1024**, contra 20 000 da referência. O **mais curto** dos Lisps (349 linhas) porque **não declara nada**. **Não conta como distinta: já estava no P03** |
| 96 | **Makefile** | P09 | `Makefile` + `tools/mede_incremental.sh`: o **build como grafo**, não como sequência. O corpus **depende** do gerador, e essa relação existia só na **ordem de duas linhas** do `verifica.sh` — se quebrasse, o sintoma seria conferir a nova referência contra o corpus **antigo**, e passar. Três propriedades medidas com `make -n` (que imprime o plano sem executar), e as três falsificáveis por `make mutantes`. **Achado:** `CC ?= gcc` é **no-op**, porque o `make` predefine `CC = cc` |
| 97 | **Emacs Lisp** | P02 | `ports/elisp/forge-check.el`: **nono porte**, 23/23 byte a byte. Quinto Lisp, e só entrou por responder o que nenhum outro responde: o limite de recursão é um **número baixo** (`max-lisp-eval-depth` = 1600 → aguenta **208** encadeados, estoura em **224**; folga de **26×**, a mais apertada de todos) e o estouro é **capturável**; e `defvar` tem **escopo dinâmico** mesmo com `lexical-binding: t` — um `let` numa função muda o que **outra lê**. **Achado:** `[[:space:]]` **não casa com nova linha**, porque é definida pela tabela de sintaxe do buffer e não pelo POSIX |
| 98 | **PARI/GP** | P11 | `gp/exato.gp`: a **terceira voz**. O projeto comparava Solidity com Vyper na mesma EVM — forte, e **concordância**: as duas emitem as **mesmas instruções** `SDIV`/`SMOD`, então um erro de entendimento sobre negativos apareceria idêntico nas duas. Agora os 14 casos são conferidos contra inteiros **exatos e ilimitados**. **Achado:** a ferramenta trazida como verdade exata **discorda da EVM por padrão** — `-7 ÷ 2` dá **−4** (piso) contra **−3**, e `-7 mod 2` dá **1** contra **−1**. Os dois operadores óbvios erram, e erram exatamente nos casos negativos: uma referência assim seria **pior que nenhuma**, porque carregaria autoridade |
| 99 | **Algol 68** | P13 | `algol68/juros.a68`: o **avô das estruturadas**, e a única linguagem do portfólio **sem nenhum tipo decimal** — tem `INT` e `REAL`, nada mais. O lote é idêntico ao COBOL byte a byte, em centavos. **Eu esperei uma divergência e ela é impossível**, por duas razões demonstráveis: o campo `S9(7)V99` limita `saldo×taxa` a 1,2×10¹⁴, **75× abaixo de 2⁵³**, e o `ROUND` do Algol 68 já é meio-para-longe-de-zero como o `ROUNDED`. A variante em `REAL` foi **removida** por ser incapaz de divergir. **Achados:** um comentário **não pode citar os delimitadores dele** — `CO` casa como prefixo, então a palavra **COBOL** fecha o comentário, a cerquilha de **C#** abre outro, e a nota que explicava isso não podia nomeá-los; e **`AND` não faz curto-circuito**, então a guarda `saldo /= 0` não protege a divisão do outro lado |
| 100 | **m4** | P12 | `m4/apt.m4` + `m4/confere.sh`: as **três regras de `apt`** em um lugar em vez de 34. Medido **antes** de escrever: dos **34** `apt-get install` dos 15 repositórios, **5** usavam `--no-install-recommends`, **0** usavam `< /dev/null` e **0** tinham as três. Depois de aplicar: **34/34** em 13 repositórios. Nenhuma quebrava a CI; **uma quebrou** — o `emacs-nox` arrastou o Postfix e o `debconf` dele travou **25 minutos** sem saída. **Nada a instalar**: o `m4` já estava presente. **Três achados:** macro indefinida **não é erro** (sai como texto, código 0, e `-E` não muda); um título com dois-pontos gerou **YAML inválido** sem macro pendente, então a guarda **parseia** em vez de grepar; e o mutante **passou** porque a guarda casava **a própria documentação** — o bloco `run` explica as flags e menciona os nomes |
| 101 | **Modula-2** | P14 | `modula2/licoes.mod`: as cinco lições idênticas à referência na **primeira execução**. É a linguagem que Wirth escreveu **depois** do Pascal, na ETH, **para ensinar** — e o projeto já tinha Pascal, então o par é a própria progressão de conceitos do currículo. **Achado principal: uma afirmação minha estava errada.** Eu escrevi que `/` sobre `INTEGER` era erro de tipo, transportando a regra do Pascal; ele **compila sem aviso** e `360 / 7 = 51`, igual ao `DIV` — e isso é **pior** para uma linguagem de ensino que a afirmação falsa, porque o operador que o aluno escreve por instinto trunca em silêncio. Daí `afirmacoes.sh`, que mede cada item num programa mínimo. **Também:** `-7 MOD 2 = -1` **discorda do Algol 68** (que dá `1`) e concorda com o C; e a biblioteca existe em **cinco dialetos paralelos** (`m2pim`/`m2iso`/`m2log`/`m2min`/`m2cor`) com módulos diferentes — a fragmentação histórica da linguagem em nome de diretório |
| 102 | **Crystal** | P04 | `crystal/view.cr`: o **experimento controlado** do projeto. As outras comparações do P04 trocam sintaxe, biblioteca, runtime e tipos **de uma vez**; o Crystal tem a sintaxe do Ruby quase caractere por caractere, então `view.cr` ao lado de `view.rb` **isola o sistema de tipos** como única variável. Idêntico byte a byte na primeira execução. **Achado:** o `Integer` do Ruby é ilimitado e o `Int32` do Crystal não — `Int32::MAX` em centavos é **R$ 21.474.836,47**, e `as_i` sobre `9e9` do JSON **estoura** enquanto `as_i64` não. A escolha de `Int64` é **provada por um mutante** que a desfaz só nas linhas de **código**, nunca nos comentários — o erro cometido no item do `m4` hoje mesmo. E o Crystal **levanta** em vez de dar a volta: entre promover (Ruby), levantar (Crystal) e dar a volta (C), a única indefensável é a terceira |
| 103 | **Haxe** | P04 | `haxe/View.hx`: **a centésima.** UMA fonte, DOIS alvos — JavaScript e PHP, que o P04 já tem como implementações **independentes**. Os dois idênticos à referência **e entre si**, na primeira execução. A pergunta que só este arquivo pode fazer: *"escreva uma vez, rode em qualquer lugar" sobrevive a um `cmp`?* **Achado:** o `Int` do Haxe é o inteiro do **alvo** — eu supus 2⁵³ e é **32 bits**, porque `Std.int()` no alvo JS compila para `x | 0`. Com **um centavo** de diferença na entrada, `214748364800` dá **`-2.147.483.648,00`** no JS e `2.147.483.648,00` no PHP: **o sinal inverte**. É exatamente a resposta ao estouro que a seção do Crystal chama de indefensável — dar a volta — feita **calada**, com os dois códigos de saída em 0. **E:** o compilador recusa o **literal** (`Float should be Int`) e aceita o **mesmo valor vindo do JSON**, que é o caminho real; o alvo JS **não tem `Sys`** (seis funções `#if js` para imprimir uma linha); e o alvo PHP exige `mbstring` **sem avisar** |
| 104 | **Vala** | P01 | `ports/vala/fvm.vala`: o **décimo** porte do núcleo mínimo, **11/11 na primeira execução**. Entrou porque faltava um ponto no espectro de **modelos de memória** que o P01 existe para comparar: **contagem de referência da linguagem**. O porte em C++ já tinha contagem de referência, mas **de biblioteca** — `shared_ptr<Array>` escrito no tipo; aqui não existe ponteiro inteligente nenhum no arquivo, e o modelo de memória inteiro da VM está na palavra `class`. **Medido antes de escrever** (a pilha é um array de `struct`: se a cópia não contasse a referência, viraria ponteiro solto). **E o preço, medido:** a ISA define closure como array comum, então uma que capture a si mesma **é** um ciclo — duas entradas que diferem por **uma instrução** dão **22,2 MB** no Vala contra 3,7 MB (6,0×), e **3,3 MB nos dois casos** no C com mark & sweep. **Duas regras que o compilador não explica:** `base` é palavra reservada (doze erros, nenhum dizendo a causa) e **nome de tipo com menos de 3 caracteres é recusado** (`Enum name 'Op' is too short`). **E a vantagem injusta, dita de próprio punho:** o Vala gera C, então os casos de sinal passam **por construção** |

> **O parágrafo que explica a corrupção por `\r` estava corrompido por `\r`.** O bloco acima, sobre o `\r\r\n` neste arquivo, continha **5 caracteres de controle reais** onde devia haver o texto `\r` — nas linhas que diziam "remover todo `\r`" e "trocou `\r\r\n` por...".
>
> A causa é a de sempre, e é a **quarta vez nesta sessão**: `\\` dentro de um *heredoc* citado chega ao Python como um `\` só, e aí `'\r'` deixa de ser texto e passa a ser um CR. Minha própria nota de memória descreve isso e manda usar `chr(92)`.
>
> Aqui o diagnóstico inicial também estava errado: eu vi `\r` no arquivo e presumi fim de linha. Eram **5**, não um por linha — a contagem é que separou as duas hipóteses.

> **O arquivo que você lê depois de um `/clear` estava corrompido no git.**
> Este `CONTEXTO.md` tinha `\r\r
` no fim de **cada linha** — não só na
> cópia de trabalho: no repositório. É a mesma classe de defeito que já atingiu
> um `verifica.sh` neste portfólio, e reapareceu no documento central.
>
> A correção segura é **remover todo `\r`**, e não substituir pares: a
> tentativa anterior trocou `\r\r
` por `

`, o que **duplicou cada
> linha** e quebrou todas as continuações. Esta conferiu que a contagem de
> linhas é idêntica antes e depois.
>
> E ela só apareceu porque uma edição minha **falhou e não escreveu nada** —
> a âncora que eu procurava não existia — enquanto o commit ao lado já
> anunciava "94 distintas". Por um momento a mensagem do commit e o arquivo
> discordavam.


A décima primeira é de uma espécie nova e pior: as dez anteriores eram
instrumentos que diziam "ok" sem verificar. Esta é um **programa errado por
dois motivos ao mesmo tempo, com os dois erros se anulando no resultado**.

> Quando um teste passa por acidente, ele deixa de ser teste e passa a ser
> ruído com aparência de evidência. E a única forma de descobrir é desconfiar
> de um teste que passa quando você esperava que falhasse.

**Conhecer o modo de falha não imuniza contra ele** — onze vezes é prova
disso.
A conclusão prática mudou de "tome cuidado" para **"a correção tem de ser
código"**:

- cheque o retorno, mostre o motivo, falhe alto;
- **alterne** A e B ao comparar, e reporte a dispersão ao lado do número;
- **recuse-se a concluir** quando a margem não supera o ruído;
- **autoteste o instrumento** antes de usá-lo, e confronte duas evidências
  independentes. Em `infra/verifica.sh`, código de saída **e** texto do plan:
  quando discordam, ele diz "INSTRUMENTO QUEBRADO", não "nenhum desvio".

**Falso OK é pior que falha.**

Outras lições já pagas:

- **Teste instável é sintoma do sistema, não do teste.** `Mesh.close/1`
  retornava antes de o `Registry` convergir.
- **Verificar capacidade, não identidade de pacote**: `command -v docker`, não
  `dpkg -s docker.io`.
- **O instrumento tem viés**: RSS conta só páginas tocadas, então buffer grande
  e ocioso é invisível. Anomalia implausível na tabela é informação.
- **Comentar uma invariante encontra bugs**: o bug de slot do P02 apareceu
  enquanto eu escrevia por que a invariante valia — e não valia.
- **Um teste sobre CÓDIGO que lê também a PROSA** — quatro vezes, todas no
  mesmo dia. Um `grep` que proíbe uma construção acusa o comentário que
  explica por que ela é proibida: `Option VBASupport` (P12), `methodsFor:`
  (P14), o separador de chunk (P14) e `Taxa / 10000.0` (P13). A correção é
  sempre a mesma — uma passagem que rastreia o estado de comentário da
  linguagem — e o padrão é geral: **`grep` não sabe onde o código termina.**

- **O caso espelhado, que é outro bug e não o mesmo**: no P05, o teste "a
  referência gravada está em dia?" comparava o JSON do instantâneo **como
  texto**, passava aqui e **falhava no CI** — porque o LAPACK do runner não é o
  mesmo build e a SVD muda os últimos bits. Não é falso OK, é **falso alarme**;
  e a causa é irônica: a disciplina de tolerância que o projeto inteiro pregava
  não se aplicava ao instrumento do próprio projeto. Hoje o instantâneo também
  é comparado com `1e-10`, e o teste separa as duas causas possíveis.

---

## 7. Ambiente da máquina — fatos verificados

> **O inventário do que foi instalado, e como desinstalar, está em
> [AMBIENTE.md](AMBIENTE.md).** Esta seção descreve as *limitações* da
> máquina; aquela descreve o que foi *acrescentado* a ela.

| | |
|---|---|
| CPU | Intel i5-8250U, 4C/8T, classe U com throttling |
| RAM | 7,9 GB na máquina, **o WSL2 vê 3,8 GB** (metade do host, padrão sem `.wslconfig`) |
| GPU | Intel UHD 620 + **NVIDIA MX150, compute capability 6.1** |
| Disco | 610 GB livres |
| SO | Windows 11 Home + WSL2 Ubuntu 26.04, `systemd` PID 1, cgroup v2 |

### Armadilhas conhecidas desta máquina

- **Smart App Control bloqueia binários do MSVC.** O `fvm.exe` do P01 é
  bloqueado em qualquer pasta (CodeIntegrity 3077/3118), enquanto hello-world
  do mesmo compilador e binários Rust rodam. Solução adotada: compilar no WSL.
- **`perf` funciona no WSL2** com contadores de hardware reais
  (`perf_event_paranoid = 2`, PMU exposta). Já usado no P01.
- **CUDA funciona no WSL2** (`nvidia-smi` responde, `/dev/dxg` presente), mas
  **Triton exige compute capability ≥ 7.0** e a MX150 é 6.1 → Colab.
- **Portas efêmeras 32768–60999** limitam testes de socket em loopback a
  ~28 mil conexões.
- **`ulimit -n` 10.240** por padrão; o teto duro é 1.048.576.
- **Heredoc do Bash + Python colapsa barras invertidas.** Escrever scripts com
  `\\` ou `\a` dentro de heredoc corrompe o arquivo. Use a ferramenta Write
  para criar o script e então executá-lo.

### Toolchains instalados e verificados

C/C++ (gcc 15.2 no WSL, MSVC 19.5 no Windows), Rust 1.93, GHC 9.10.3,
Erlang/OTP 27, Elixir 1.18.3, rebar3, Gleam 1.19.2, Go 1.26.8, OpenJDK 25,
scala-cli 1.19, Clojure 1.12, Docker Engine 29.1, kind 0.33, kubectl 1.37,
OpenTofu 1.13.9, NATS 2.15.3, perf, cmake, `gh` CLI **autenticado como
Brunowdgaster**.

`p03-otp-mesh/setup.sh` reprovisiona tudo; `tests/smoke.sh all` verifica
(11 checagens, compila e executa em cada toolchain).

### Escolhas de licença já decididas

| escolhido | em vez de | motivo |
|---|---|---|
| Docker **Engine** | Docker Desktop | Desktop exige licença paga acima de certo porte |
| **OpenTofu** (MPL-2.0) | Terraform | virou BUSL em 2023: *source-available*, não livre |
| **NATS** (Apache-2.0) | Kafka / Redpanda | 15 MB e livre; Redpanda é BUSL |
| **providers locais** | AWS/GCP/Azure/Oracle | todas pedem cartão mesmo na camada gratuita |

**Sem caminho gratuito, a excluir do plano com justificativa escrita:**
Stata (não há edição livre) e VBA (não há Office nesta máquina;
LibreOffice Basic é outro dialeto).

---

## 8. O P03 está completo: o que ele mediu

**8 de 8 linguagens integradas, CI 9/9.** Nada aqui deve ser refeito.

| peça | linguagem | resultado |
|---|---|---|
| núcleo OTP | Elixir | 700 mil conexões, 3.534 B cada, 35 testes |
| gateway WebSocket | Go | 7,1 KB/conexão, buffers de 1 KiB economizam 35% |
| ponte gateway↔núcleo | Elixir + Go | `packet: 4`, 500 sockets reais viram 500 processos |
| conexão alternativa | Erlang | **1 byte** de diferença contra Elixir |
| codec tipado | Gleam | 3 erros movidos para o compilador; `@external` sem FFI |
| codec como NIF | Rust | travessia **~30 ns**; Elixir ganha até 4 KiB, resto no ruído |
| concorrência | Scala + JDK 25 | Loom: **1.323 B** vs 2.732 B da BEAM, mas **inanição total** sob carga de CPU (BEAM degrada 21x) |
| contenção | Clojure | `agent` × GenServer: **não determinado** (faixas se sobrepõem); sem coordenação perde 70% em silêncio |
| infraestrutura | HCL + OpenTofu | 20 asserções: convergência, idempotência, desvio, grafo, destroy |

**Protocolo da ponte verificado em 4 linguagens** contra `protocolo/vetores.txt`:
Elixir, Go, Gleam e Rust.

Dois achados que vieram de números implausíveis, não de hipóteses:

- `write_concurrency` do ETS fragmenta **por chave**: na mesma chave,
  adicionar núcleos deixa **mais lento**, e chaves separadas escalam — **três
  ordens de grandeza** de diferença na mesma tabela. Medido com repetições em
  `bench/contencao.exs`;
- `cast` mais lento que `call` é **falta de contrapressão**: a caixa chegou a
  811 mil mensagens. `message_queue_data: :off_heap` rende **~66x** sob
  contenção (3 repetições) e custa 2,8x sem ela. `call` é auto-limitado — dá
  contrapressão de graça.

> **Estas duas linhas estavam defasadas**, e quem achou foi
> `p12-toolbelt/perl/lint_medicoes.pl` rodando sobre este arquivo. Elas
> carregavam **1.400x** (ETS) e **254x** (`off_heap`), que são os números
> **pré-auditoria** — eu corrigi o README do P03 para ~912x e ~66x e esqueci o
> índice.
>
> É exatamente o caso de uso da ferramenta: número publicado sem dispersão ao
> lado é número que ninguém revisita.

> **Erro de atribuição, 2026-12-04 (P08/CI).** O `apt-get install kotlin` travou 20+ min e estourou o teto. Eu medi que o pacote puxa **1691 pacotes** na cadeia recursiva, escrevi que *essa* era a causa, e pus a explicação no `ci.yml` e na mensagem do commit. O log do caminho frio refutou: com `DEBIAN_FRONTEND=noninteractive`, a mesma instalação — mesma cadeia de 1691 pacotes — termina em **~2 min**. A causa era um prompt do debconf bloqueando, e o `-qq` escondia a saída que mostraria isso.
>
> Medir uma coisa verdadeira não torna verdadeira a causa pendurada nela. O número estava certo; a inferência, não. A correção ficou **escrita no `ci.yml`** em vez de apagada: um comentário que explica a solução pela razão errada é pior que nenhum, porque o próximo leitor acredita nele.

> **Quatro idas de CI para uma resposta de ambiente (P07).** O runner não instala Godot. As duas primeiras idas mudaram comportamento no escuro — troquei o nome do pacote, depois habilitei o `universe` — e a segunda ainda mudou **duas coisas de uma vez**, embaralhando a atribuição. A terceira não mudou comportamento nenhum, só diagnóstico, e respondeu: `Components: main universe restricted multiverse`, `Total package names: 180113`, e nenhum pacote Godot. O espelho do runner não o carrega.
>
> O trabalho de CI saiu e a razão ficou no lugar dele. Um check verde que não instala nada é pior que check nenhum.

> **Uma mutação certa com a explicação errada (P13/bc).** Mutei a truncagem afirmando que ela quebraria a conta `00000003`, *o empate*. Quebrou a `00000001`: truncar difere de arredondar em **qualquer** fração ≥ meio, não só no empate. A mutação estava certa; a causa que eu pendurei nela, não — o empate exige a outra mutação, meio-para-o-par.
>
> A guarda pegou porque eu havia afirmado **qual** conta deveria quebrar, em vez de só exigir que alguma quebrasse. Uma asserção vaga teria passado verde com a explicação errada dentro.

> **O "esperado" guardado não era o valor certo (P05).** Com o referencial exato do Maxima, o `b0` do `dados/esperado/bem.json` divergia do verdadeiro no **13º dígito significativo** (9,2e-15). Ele continua dentro da tolerância declarada e segue válido para o que serve — mas a palavra *esperado* ali significa *"o que uma implementação de referência produziu"*, e não *"o valor certo"*.
>
> Pelo mesmo motivo, a afirmação dos 40 % de erro do SQL **ficou mais forte**: era medida contra o Python, e comparar dois flutuantes não decide qual dos dois é o referencial. Contra a verdade, `4,005e-01`.

> **A dificuldade nº 1 do P10 nunca era testada (e o `.import` quase me fez culpar o inocente).** O mutante que remove o espelhamento da aresta não muda a resposta partindo da Ana — **nem em `jq` nem em SQL**, medido nos dois. A Ana tem o menor id e o esquema declara `CHECK (a < b)`, então toda travessia a partir dela sobe de id **por restrição**, e nenhuma aresta é atravessada ao contrário. Partindo da Gabi: 7 pessoas com espelho, 2 sem.
>
> Para descobrir isso tentei montar um conjunto com aresta invertida via `.import` do SQLite. As linhas foram **recusadas em silêncio** pelo `CHECK`, e com `stderr` suprimido o banco ficou com duas arestas em vez de quatro — **eu estava a um passo de concluir que o SQL tinha defeito de travessia**, quando o que havia era um `INSERT` rejeitado.
>
> O `cobertura.lua` recusou a 9ª linguagem com 8 planejadas, que é o comportamento certo. A resposta foi **emendar o ROADMAP com a razão** — o modelo documento era lacuna do plano — e não subir o contador em silêncio.

> **Eu inflei a contagem, e durou um commit.** Registrei o backend do P02 como `WebAssembly (WAT)` quando o P01 já tinha `WebAssembly` — `ports/wasm/fvm.wat`, 557 linhas de WAT à mão. **É a mesma linguagem sob dois nomes**, e o total subiu de 92 para 93 sem que nada novo tivesse entrado.
>
> A inflação só durou porque fui **conferir a lista completa antes de escolher a linguagem seguinte**. Se eu tivesse continuado contando, a meta de 100 teria sido declarada com **99**.
>
> Há agora uma guarda no `cobertura.lua` contra nomes que diferem só por sufixo entre parênteses, verificada reintroduzindo o duplicado. Ela é **deliberadamente estreita**: não tenta adivinhar sinônimos (`JS` e `JavaScript`), porque um palpite errado recusaria trabalho legítimo.
>
> **E três vezes seguidas** eu supus que uma linguagem era nova e descobri a sobreposição só no fim: Assembly RISC-V (já no P01), Clojure (já no P03) e GLSL/HLSL (que eu ia fazer, e já estavam feitas). A ferramenta era a autoridade desde o começo e eu só a consultava depois de trabalhar.

> **A causa do CRLF, achada depois de três consertos do sintoma.** Todo `git add` imprimia `LF will be replaced by CRLF the next time Git touches it` — o `core.autocrlf` desta máquina. O conteúdo commitado fica em LF, mas a **cópia de trabalho** recebe CRLF no próximo checkout, e um script com CRLF roda no Windows e **quebra no WSL**, que é onde tudo aqui executa.
>
> Eu vinha consertando com `tr -d ''` a cada vez, sem ler o aviso que o git imprimia em toda gravação. O `.gitattributes` com `* text=auto eol=lf` fixa a classe inteira — e a **primeira versão dele falhou por omissão**, porque eu enumerei extensões e esqueci `.yml`, `.md` e `.gitignore`.







**Auditoria completa das medições** em `p03-otp-mesh/docs/AUDITORIA.md`: toda
afirmação numérica do README revisada, **7 corrigidas**. Parte das medições de
sessões anteriores rodou com carga de fundo na máquina (jogo e navegador no
Windows, que o `/proc/loadavg` do WSL2 não vê). Nenhuma correção inverteu
conclusão qualitativa; quatro mudaram o número, uma virou "não determinado", uma
ficou mais forte, e uma revelou número **condicional** sem a condição
declarada.

O instrumento ganhou `bench/calibra.sh` (detecta máquina ocupada por tempo de
laço fixo), o modo `--esperar` (distingue "meu benchmark aqueceu a CPU" de
"há carga externa") e a **regra de sobreposição de faixas**.

Outros resultados medidos:

- 700 mil conexões, 3.783 bytes cada, num nó BEAM;
- caos: o supervisor sobrevive e o `Stats` volta em milissegundos com a
  contagem relida do `Registry`. Os **tempos** foram refeitos na auditoria:
  convergência de 1,8–4,6 s para 60 mil mortes (dispersão 155%), e reinício do
  `Stats` **condicional** — 6 ms em sistema quieto, 19–37 ms sob agitação;
- difusão particionada ~3× a serial, custando +7 % de memória por conexão;
- socket WebSocket real: 7,1 KB por conexão, 1,9× o processo BEAM;
- buffers de 1 KiB economizam 35 % contra os 4 KiB padrão das bibliotecas.

---

## 9. A correção que mudou a ordem de trabalho

A seção 4 referencia esta seção, e até 2026-11-16 ela **não existia no
arquivo** — a referência apontava para o vazio. O conteúdo estava só na memória
da sessão, que é exatamente o lugar errado para ele. Está aqui agora.

O autor me corrigiu **duas vezes** na mesma direção: o objetivo é **domínio
demonstrado do maior número de linguagens possível**, com os projetos
concluídos — e não profundidade máxima por linguagem.

O `ROADMAP.md` sempre teve **dois níveis**, e eu só executava o primeiro:

1. **implementação de referência** — funda, medida, com ensaio próprio;
2. **porte do núcleo mínimo** (~300 linhas), declarado no README como porte e
   **não** como produção.

Tratar todo porte como implementação de referência fez o P01 parar em 2 de 12
linguagens e o P02 em 1 de 15, enquanto o P03 — horizontal por natureza —
fechou 8 de 8. O critério de sucesso é **cobertura com evidência honesta**, não
profundidade máxima por linguagem.

### Como aplicar, na prática

- Cortar o trabalho **por camada de custo, atravessando os projetos**, e não
  projeto por projeto em profundidade.
- Para um porte, **"feito" = passa na suíte que já existe + seção de README
  dizendo que é porte**. Não refazer medição, não inventar ensaio novo: os 54
  testes do P01 e os 39 do P02 **são** a especificação.
- A ressalva, que o autor aceitou: **porte só tem valor ao lado de uma
  implementação de referência.** Por isso esta ordem só passou a valer depois
  que as três âncoras (P01, P02, P03) existiam. Ela não é licença para encher o
  portfólio de portes sem fundo.

---

## 10. Os projetos fechados depois do P03 — não refazer

Mesma regra da seção 8: o que está aqui está medido e verificado. Os números
vêm dos READMEs de cada repositório, que são a fonte.

### P12 toolbelt — 11/11, 49 testes POSIX + 9 Windows

Ferramentas que resolvem problemas que **este portfólio teve**, e três delas
acharam erros meus na primeira execução:

- `perl/lint_medicoes.pl` achou **duas linhas defasadas** neste próprio
  arquivo: carregavam 1.400× (ETS) e 254× (`off_heap`), números
  **pré-auditoria**, quando o README do P03 já dizia ~912× e ~66×. Eu corrigi o
  README e esqueci o índice;
- `lua/cobertura.lua` corrigiu a contagem de linguagens na primeira execução —
  eu dizia 17 e eram 20, porque não contava as ferramentas que acabara de
  escrever. E em 2026-11-16 a auditoria achou o inverso: a ferramenta estava
  **subestimando** em 1, por um comentário errado no `registro.lua`;
- `pwsh/Audita-Repos.ps1` contra `bash/audita-repos.sh`: as duas têm de
  concordar, e foi o par que revelou as três camadas de código de retorno do
  PowerShell (seção 6, linha 8);
- `raku/gramatica_fasm.raku`: **9/9 byte a byte** contra o desmontador em C;
- `nix/flake.nix`: 4 devShells, e achou um bug que só um segundo ambiente acha.

### P14 first-code — 5/5, 39 testes

Cinco lições, cinco linguagens, **o mesmo traço de tartaruga byte a byte**
(`F 100`, `R 90`, `PU`) contra uma referência — a prova é um `diff`, não uma
captura de tela. O formato está em `TRACO.md`.

O Smalltalk exigiu **Pharo 11 por download**: `gnu-smalltalk` saiu do apt, e
`squeak-vm` + `etoys` instalam mas a imagem do Etoys ignora o `.st`. Pharo é
MIT e autocontido, registrado em `AMBIENTE.md` com o comando de remoção.

### P10 query-lab — 8/8 completo, 28 testes

A mesma pergunta — *quem está a até 3 saltos de amizade de Ana?* — em 8
dialetos e **3 modelos de dados**, todos obrigados a dar a mesma resposta. A
tese não é "sei oito dialetos", é que **modelo de dados é uma escolha com
consequências**. O `alcance.sql` é o **mesmo arquivo** rodando em SQLite e
PostgreSQL; o SPARQL mostrou que o padrão **não limita repetição**; o
`esquema.graphql` mede o que o modelo **não** expressa.

**Os três dialetos procedurais** (PL/pgSQL, T-SQL, PL/SQL) implementam a
mesma procedure e passam pelos mesmos 7 casos, mais 4 por dialeto que medem o
que só aquele motor faz. A comparação está em `COMPARACAO.md`, e os achados
que mais importam:

* no **T-SQL**, `BEGIN TRAN` aninhado só incrementa `@@TRANCOUNT`, e **um**
  `ROLLBACK` desfaz todos os níveis — medido: a linha do nível de fora
  desapareceu. Uma procedure que desse rollback destruiria a transação de quem
  a chamou, sem aviso. É por isso que a versão T-SQL **não abre transação**;
* o **`SELECT INTO` do Oracle é estrito por padrão** e não há como pedir
  silêncio, o que o torna o mais rigoroso **e o mais curto**: 3 linhas contra
  6 no PL/pgSQL e 8 no T-SQL. No T-SQL, uma atribuição que não acha nada deixa
  a variável com o **valor anterior** — medido, `-999` continuou `-999`;
* **todo DDL do Oracle faz COMMIT implícito**, levando o DML pendente —
  medido: a linha sobreviveu ao `ROLLBACK`;
* e `NO_DATA_FOUND` tem `SQLCODE` **+100**, não `-1403`, porque é a única
  exceção que o Oracle alinhou ao ISO. Foi o único caso que falhou na
  primeira execução, e o erro era da minha expectativa.

O **esquema ANSI roda em quatro motores** sem uma linha de dialeto. A carga
roda em três: `VALUES` multilinha está no SQL-92 e o Oracle não aceita, então
`plsql/traduz_carga.py` deriva a forma dele **da mesma fonte** — porque duas
fontes para o mesmo domínio já divergiram aqui.

**O CI roda os dois**, o Oracle num job separado — e como isso ficou assim é
a lição do dia:

Eu dispensei o PL/SQL do CI afirmando que 13,8 GB *"não cabem nos ~14 GB do
runner"*. A primeira metade era medida; a segunda eu afirmei de memória. Então
escrevi um passo que mede o disco **para dar evidência à minha própria
afirmação** — e ele mediu **91 GB livres**, imprimindo o aviso de reavaliar que
eu mesmo havia deixado nele.

O PL/SQL passou a rodar no CI. A dispensa continua existindo, com a
justificativa verdadeira: baixar 13,8 GB no job das consultas atrasaria a
verificação das outras sete linguagens e faria uma falha de rede aparecer como
falha delas.

Parcial de propósito: T-SQL e PL/SQL exigem imagens de 1,5 GB e 2,5 GB. A
suíte já sabe pular, e `QLAB_EXIGE=1` **recusa pular** no CI.

### P05 datalab — 6/10 (4 novas), 11 verificações

Mínimos quadrados em 6 linguagens — 7 implementações, porque o Fortran traz os
**dois algoritmos à mão** no mesmo arquivo — comparadas com **tolerância
justificada** em vez de `diff`. A tolerância está escrita e defendida em
`TOLERANCIA.md`.

Dois detalhes que valem lembrar: a suíte **exige que algumas implementações
divirjam** no caso mal-condicionado (se passassem a concordar, a tese do
projeto estaria errada, e é esse teste que avisaria); e o instantâneo gravado
também é comparado com tolerância — ver o caso espelhado na seção 6.

### P13 legacy-bridge — 5/9, 24 verificações

Um lote bancário em COBOL migrado para C#, VB.NET, Object Pascal e **SQL**,
com equivalência provada por `cmp`. Com `decimal`/`Currency`/`NUMERIC`, as
quatro são **idênticas ao COBOL byte a byte**; com `double`, a **mesma regra,
mesma ordem de operações, mesmo arredondamento** perde **um centavo** na conta
13.

**O SQL fecha o argumento do projeto**, porque é um arquivo só rodando em dois
motores:

* no **PostgreSQL**, saída idêntica ao COBOL. `NUMERIC(p,s)` é a mesma ideia
  do `PICTURE 9(10)V99` — o COBOL resolveu em 1959, o SQL em 1992, o C# em
  2002 — e o `ROUND` dele arredonda meio para longe de zero **por omissão**,
  que é o `ROUNDED` do COBOL. O C# precisou de `AwayFromZero` explícito;
* no **SQLite**, **13 das 14 contas erradas** — e não pelo motivo que eu
  previ. Lá `NUMERIC` é **afinidade** e não tipo: `CAST('120' AS NUMERIC)`
  vira `integer`, `120/100` **trunca para 1**, e `1250/10000` dá **zero** (os
  juros do lote inteiro saem nulos). A mesma coluna guarda `real` para `1.20`
  e `integer` para `120`.

E a **correção óbvia mede o custo de si mesma**: trocar `/100` por `/100.0`
derruba o erro de 13 para **2 de 14** — e as duas que sobram são exatamente as
contas de empate, onde o resultado exato é `0,035`. Em binário isso **não está
no meio**, então a pergunta do modo de arredondamento nunca é feita.

> O erro que se vê se corrige num minuto; o que fica só aparece conferindo
> centavo por centavo.

As contas 13 e 14 **não foram escolhidas à mão** — está dito em `dados/gera.py`
que um programa varreu saldos de 0,01 a 2.000,00 contra taxas de 1 a 2.500
emulando os dois caminhos, porque as 12 contas escolhidas à mão saíram todas
idênticas. A previsão não se confirmou de primeira, e a busca é o que a
sustenta.

E a armadilha de ambiente, que custou três tentativas com a mesma mensagem
`BC30420: 'Sub Main' was not found`: **o VB.NET prepende o `RootNamespace` do
projeto ao namespace declarado no arquivo**, então o tipo real era
`LegacyBridge.LegacyBridge.Juros`. No C# ao lado o namespace do arquivo é
**absoluto** — duas linguagens da mesma plataforma com regra oposta para a
mesma propriedade, e nada no erro aponta para isso.
