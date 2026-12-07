# poliglota — índice do portfólio

Catorze projetos de engenharia que, somados, exercitam **102 linguagens de
programação distintas**. Cada linguagem aparece onde ela é a escolha
tecnicamente certa — com medição, trade-off escrito e CI que roda tudo.

> ## Encerrado em 2026-12-06
>
> **121 de 132 itens (92 %)**, **102 linguagens distintas**, **10 dos 14
> projetos completos**, e os **15 repositórios com CI verde** no commit
> publicado. A meta declarada no início — passar de 100 linguagens, cada uma
> verificada por execução — foi **atingida e medida**, não estimada.
>
> **Os 11 itens que não entraram, e por quê.** Nenhum é por falta de tempo:
>
> | quantos | o que | o impedimento |
> |---|---|---|
> | 2 | Triton, Metal | **hardware**: o Triton exige *compute capability* `sm_70` e a GPU desta máquina é `sm_61`; o Metal exige macOS. Os dois *compilam* e estão verificados nesse nível — o P06 separa "executou" de "compilou" de propósito |
> | 1 | CUDA | **uma instalação que não foi feita** — e esta linha dizia "hardware", o que era falso. Esta máquina tem uma GeForce MX150 e o WSL2 a enxerga; falta o `nvidia-cuda-toolkit`, que está no apt e é gratuito. Corrigido em 2026-12-06, com a medição, no [README do P06](https://github.com/Brunowdgaster/gpu-arena#nível-bloqueado-o-que-esta-máquina-não-faz) |
> | 3 | os provadores do P02 | **ambiente**: o instalador do Lean 4 e o `tla2tools.jar` foram negados pelo classificador; a instalação do Agda foi morta por pressão de memória |
> | 2 | Cairo e Move | **permissão**: os dois dependem de executar um binário de *toolchain* recém-baixado, e isso foi negado. Não é custo nem hardware — os downloads são públicos e gratuitos |
> | 3 | RPG, ABAP, Apex | **cadastro em terceiros**: PUB400, SAP BTP e Salesforce. São contas gratuitas, mas a decisão de criá-las é do autor, não minha |
>
> **A verificação daqui em diante é a CI.** As ferramentas instaladas só para
> este portfólio foram removidas da máquina de desenvolvimento (~30 GB,
> registradas item por item em [AMBIENTE.md](AMBIENTE.md)). Isso significa que
> `verifica.sh` **não roda mais localmente sem reinstalar o toolchain do
> projeto** — e que o que prova cada afirmação é a execução em máquina limpa
> do GitHub Actions, que é a prova mais forte das duas.
>
> Nada foi declarado pronto por ter arquivo no repositório: um item entra na
> contagem quando existe suíte que o **roda** e compara com uma referência
> independente, e quando essa suíte passa na CI.

## O que este portfólio demonstra (e o que não demonstra)

**Demonstra:** profundidade real em ~12 linguagens-núcleo (C, C++, Rust,
Python, TypeScript, Haskell, Elixir, Go, C#, SQL, Verilog, Assembly) e
fluência de leitura, porte e avaliação de trade-off nas outras ~90.

**Não demonstra:** domínio absoluto de 102 linguagens. Isso não existe — nem entre os autores
delas. Cada README declara exatamente qual é o nível de uso de cada linguagem no projeto:
`núcleo` (implementação completa), `porte` (núcleo reimplementado para comparação) ou
`referência` (módulo equivalente documentado, geralmente por restrição de licença/hardware).

Essa distinção é deliberada. Um portfólio que mente sobre profundidade é descoberto na primeira
pergunta técnica; um que calibra honestamente ganha credibilidade no resto.

## Os projetos

<!-- TABELA: gerada por p12-toolbelt/lua/indice.lua -->

| # | repositório | o que faz | itens |
|---|---|---|---|
| **P01** | [metal-vm](https://github.com/Brunowdgaster/metal-vm) | Um programa que executa outros programas. | ✅ **15/15** |
| **P02** | [forge-lang](https://github.com/Brunowdgaster/forge-lang) | Uma linguagem de programação criada do zero. | 🟨 **12/15** |
| **P03** | [otp-mesh](https://github.com/Brunowdgaster/otp-mesh) | Um servidor que atende muita gente ao mesmo tempo — e a pergunta é quanta. | ✅ **8/8** |
| **P04** | [webstack](https://github.com/Brunowdgaster/webstack) | A mesma página da web, gerada por catorze linguagens diferentes. | ✅ **14/14** |
| **P05** | [datalab](https://github.com/Brunowdgaster/datalab) | Traçar a linha que melhor passa por uma nuvem de pontos. | ✅ **10/10** |
| **P06** | [gpu-arena](https://github.com/Brunowdgaster/gpu-arena) | A mesma conta, feita por uma placa de vídeo. | 🟨 **5/8** |
| **P07** | [engine](https://github.com/Brunowdgaster/engine) | A parte de um jogo que decide onde as coisas estão. | ✅ **6/6** |
| **P08** | [tri-mobile](https://github.com/Brunowdgaster/tri-mobile) | Um aplicativo que funciona sem internet — e o problema que isso cria. | ✅ **5/5** |
| **P09** | [silicon](https://github.com/Brunowdgaster/silicon) | A peça que faz as contas dentro de um processador. | ✅ **8/8** |
| **P10** | [query-lab](https://github.com/Brunowdgaster/query-lab) | A mesma pergunta feita a um banco de dados, de oito jeitos. | ✅ **9/9** |
| **P11** | [chain](https://github.com/Brunowdgaster/chain) | Um programa que guarda dinheiro e não pode ser consertado depois. | 🟨 **3/5** |
| **P12** | [toolbelt](https://github.com/Brunowdgaster/toolbelt) | As ferramentas que cuidam do próprio portfólio. | ✅ **12/12** |
| **P13** | [legacy-bridge](https://github.com/Brunowdgaster/legacy-bridge) | Programas de banco escritos nos anos 1970, e como trocá-los sem quebrar nada. | 🟨 **8/11** |
| **P14** | [first-code](https://github.com/Brunowdgaster/first-code) | Como se ensina alguém a programar pela primeira vez. | ✅ **6/6** |

**121 de 132 itens (92%)**, e **10 dos 14 projetos completos**. A coluna
*itens* conta linguagens e artefatos planejados de cada projeto; a
contagem de **linguagens distintas** está na seção seguinte, porque
dezesseis linguagens aparecem em mais de um projeto e somar por projeto
as contaria duas vezes.

Os números desta tabela são **gerados** de
[`p12-toolbelt/lua/registro.lua`](https://github.com/Brunowdgaster/toolbelt/blob/main/lua/registro.lua) por
[`lua/indice.lua`](https://github.com/Brunowdgaster/toolbelt/blob/main/lua/indice.lua), e o modo `--confere` falha se
descolarem. A versão escrita à mão errava a contagem de **cinco** dos
catorze — sempre para menos — e tinha um `|` solto numa célula que
fazia o GitHub renderizar dez linhas em vez de catorze.

<!-- FIM TABELA -->
## O que os projetos publicados já estabeleceram

Para que este índice não seja só uma lista de intenções, o estado do único
projeto publicado:

- **O custo da segurança do Rust num interpretador: +66,7 % em instruções x86
  por instrução de bytecode** e +78,7 % em saltos, contra o mesmo algoritmo em
  C. Medido com `perf`, reproduzido em duas CPUs.
- **O folclore do "computed goto é mais rápido" não se sustenta**: o efeito
  variou de −10,3 % a +11,8 % em três CPUs, e a taxa de erro de salto (0,05 %)
  refuta a explicação usual. O ganho real, onde existe, vem de executar dois
  saltos a menos por despacho.
- **Duas implementações independentes com bytecode byte a byte idêntico**,
  verificado em 42 checagens a cada push.

### P02 — forge-lang

- **A promessa do P01 foi testada e custou uma instrucao.** O P01 afirmou que
  o bytecode foi "desenhado para o P02 estender". Quando o forge precisou de
  closures, a pergunta virou mensuravel: quanto da VM precisa mudar? Resposta:
  **um opcode** (`CALLI`, chamada indireta) e ~45 linhas somando as duas
  implementacoes. Closure e array comum, entao o heap e o coletor existentes
  bastaram. O CI do P02 clona e compila o P01 a cada push para manter isso
  verificado.

### P03 — otp-mesh

- **700 mil processos supervisionados em 2,3 GB**, num notebook cujo WSL2 vê
  3,8 GB. Custo estável em 3.534 bytes por conexão de mil a 700 mil: sem
  degradação superlinear. A minha própria estimativa na revisão de viabilidade
  era "~50 mil" — **14 vezes abaixo** do medido.
- **A árvore de supervisão aguenta falha em massa.** Matando 210 mil conexões
  de uma vez, o supervisor é o mesmo processo depois, e o processo
  `:permanent` de estatísticas volta em milissegundos com a contagem correta, relida
  do registro.
- **Um socket real custa 1,9x um processo BEAM: 7,1 KB contra 3,8 KB.** O
  gateway WebSocket em Go, escrito sem dependências para que os buffers fossem
  escolha medida e não herdada — e escolher 1 KiB em vez dos 4 KiB que as
  bibliotecas usam por padrão economiza 35% por conexão. O folclore diz
  "milhares contra milhões"; o que separa as plataformas em escala não é o
  custo por conexão, é supervisão e isolamento de falha.
- **Ambiente com zero recursos pagos**, 14 ferramentas, 11/11 no teste de
  fumaça — incluindo um cluster Kubernetes real. Quatro escolhas para evitar
  armadilha de licença: Docker Engine (não Desktop), OpenTofu (não
  Terraform/BUSL), NATS (não Kafka/Redpanda) e providers locais (nuvem pede
  cartão).

### E o que não deu certo

Três versões da conclusão principal do P01 foram publicadas e corrigidas
conforme novas máquinas apareceram, e o `git log` mostra as três. No P02, dois
testes nasceram errados e um bug de alocação de slot foi pego ao escrever o
comentário que explicava por que ele não existia.

E o portfólio encontrou **o mesmo modo de falha oito vezes** — instrumento que
esconde o próprio sinal: harness de benchmark,
injetor de caos, provisionador e verificador — todos redirecionavam a saída e
ignoravam o código de retorno. Conhecer um modo de falha não imuniza contra
ele; o que imuniza é a ferramenta reclamar alto. Isso também é parte do que o
portfólio demonstra.

## Por onde começar a ler

- Quer ver **engenharia de sistemas**: P01 → P09 (a VM roda na CPU que eu projetei).
- Quer ver **rigor teórico**: P02 (type checker provado correto em Lean).
- Quer ver **produto entregável**: P04 e P03.
- Quer ver **algo que quase ninguém faz**: P13 (COBOL → C# com equivalência provada).

## Ordem de construção

A ordem original abaixo foi ordenada por **dependência técnica e impressão**.
Depois de três projetos, ela se mostrou errada para o objetivo declarado —
cobrir o máximo de linguagens — porque o rendimento de linguagens por esforço
varia brutalmente entre projetos. A ordem revista está em
[CONTEXTO.md](CONTEXTO.md#4-a-ordem-de-trabalho-decidida): terminar o P03 e
então **P12 → P10 → P14 → P05 → P06**, que levaria de 5 para ~45 linguagens.

> Aqui havia um parágrafo que só crescia — *"Executado até aqui: P12
> completo (11/11), P14 completo (5/5), **P10 em 6 de 8**, P05 em 6 de 10 …
> **P10 completo (8/8)** … de 5 linguagens para 76"* — com o P10 aparecendo
> **duas vezes, com números diferentes, na mesma frase**. Prosa que só recebe
> acréscimos nunca remove a parte que deixou de ser verdade.
>
> O resultado final está na tabela de projetos acima, que é **gerada** do
> `registro.lua`: **121 de 132 itens, 102 linguagens distintas, 10 dos 14
> projetos completos**.

### As duas ressalvas, e como foram resolvidas

| item | onde | o que era, e o que ficou |
|---|---|---|
| **VBA** | P12 | exige Microsoft Office, que é **pago** — contra a regra declarada. **Feito em LibreOffice Basic** (MPL-2.0), rotulado como dialeto diferente, sem `Option VBASupport` |
| **Smalltalk** | P14 | `gnu-smalltalk` saiu do apt, e `squeak-vm` + `etoys` instalam mas a imagem do Etoys ignora o `.st`. **Feito em Pharo 11** (MIT), instalado por download e registrado em [AMBIENTE.md](AMBIENTE.md) |

Nenhuma das duas foi declarada impossível sem ter sido tentada, e o que foi
tentado está escrito. A única linguagem do plano original que permanece sem
caminho gratuito é o **Stata**.

Ordem original, mantida para registro:

| Fase | Projetos | Racional |
|---|---|---|
| 1 | P01, P12 | O VM é a espinha do P02 e do P09; o toolbelt constrói o ambiente de todos |
| 2 | P02, P10 | Alto valor técnico, só precisa de CPU |
| 3 | P03, P04 | As peças legíveis em 10 segundos por qualquer revisor |
| 4 | P09, P06 | Hardware e GPU — tecnicamente as mais impressionantes |
| 5 | P05, P07, P11 | Domínios especializados |
| 6 | P08, P13, P14 | Dependem de macOS, licenças ou tempo — fecham a cobertura |

**Regra:** nenhum projeto é publicado antes de ter README completo, CI verde e um resultado
medido. Quatro repositórios excelentes valem mais que catorze abandonados.

## Retomando o trabalho

O portfólio está **encerrado** (ver a declaração no topo), e as ferramentas
foram removidas desta máquina. Para trabalhar nele de novo é preciso
reinstalar o *toolchain* do projeto em questão — cada passo está em
**[AMBIENTE.md](AMBIENTE.md)**, com o pacote, a versão e a licença.

**[CONTEXTO.md](CONTEXTO.md)** continua sendo o ponto de partida: objetivo,
estado medido, convenções estabelecidas, armadilhas conhecidas desta máquina e
o que é gerado em vez de escrito à mão. Nada precisa ser redescoberto.

> Esta seção publicava um resumo próprio do estado — *"80 linguagens distintas
> em 12 projetos publicados de 14"*, de 2026-12-02. Era uma **segunda cópia**
> da contagem, ao lado da tabela, e descolou: a tabela também errava cinco
> linhas. Agora existe **uma** fonte, o `registro.lua`, e tudo que a cita é
> gerado.

E o nível de uso é declarado, porque "usar" uma linguagem não é a mesma coisa
em todas elas. A tabela abaixo classifica as **39 linguagens cujo nível foi
declarado** quando ela foi escrita — é um **subconjunto** das 102, não a
contagem; a contagem autoritativa é a tabela de projetos acima, e o nível
corrente de cada linguagem está no README do seu projeto:

| nível | quantas | o que significa |
|---|---|---|
| **implementação completa** | 12 | uma VM inteira, um verificador de tipos ou uma plataforma distribuída escrita do zero — C, Rust, Nim, Odin, D, V, Ada, Haskell, OCaml, F#, Elixir, Go |
| **ferramenta real, em produção no portfólio** | 16 | resolve um problema que o portfólio TEVE, e roda no CI — Perl, AWK, Lua, Raku, Tcl, Nix, Groovy, PowerShell, Bash, AutoHotkey, Python, SQL, PL/pgSQL, Cypher, SPARQL, GraphQL |
| **currículo verificado byte a byte** | 5 | a mesma lição nas cinco, com traço idêntico — Pascal, Logo, Scratch, Blockly, Smalltalk |
| **ferramenta real** (cont.) | 1 | LibreOffice Basic — a planilha que confere a própria conta |
| **uso genuíno, escopo menor** | 5 | Erlang, Gleam, Scala, Clojure, HCL |

A separação existe porque é o que distingue este portfólio de uma lista de
"linguagens que já toquei". Cada README declara o nível daquele projeto, e a
contagem sai de `lua/registro.lua` no p12-toolbelt, não de estimativa.

## O ambiente: 46 GB que não estavam no git — e já saíram

Dezenas de linguagens exigem dezenas de compiladores, e **nada disso cabe no
git** — *toolchain* não é código do projeto. O que o repositório carrega é a
instrução de como obter cada um.

**[AMBIENTE.md](AMBIENTE.md)** é o registro completo: cada pacote com a data
de instalação tirada do log do apt, a licença (todas livres), o que ele serve
em qual projeto, e o comando que o remove.

A limpeza foi **executada em 2026-12-06**, e devolveu **46 GB** (58 GB → 12 GB):

| passo | devolveu |
|---|---|
| imagens e volumes Docker | **22 GB** |
| 66 pacotes apt, com `autoremove` | **~12 GB** |
| `/nix` — a *store* do flake do P12 | **8 GB** |
| *toolchains* baixados à mão (Julia, Mojo, Pharo, V, Odin, Gleam, scala-cli) | **3 GB** |
| `.venv` do P10 e do P11, `~/.solcx`, `~/.cargo`, AutoHotkey | **254 MB** |

Estado final: **0 pacotes em estado quebrado**, `apt-get update` em 0. O
**Flutter do usuário** em `C:\meu_desenvolvimento\flutter` ficou **intacto**
— ele é pré-existente e não pertence a este portfólio.

> **Consequência honesta:** `verifica.sh` **não roda mais nesta máquina** sem
> reinstalar o *toolchain* do projeto. O que sustenta cada afirmação dos
> catorze READMEs é a execução na CI, em máquina limpa do GitHub Actions — que
> é a evidência mais forte das duas, porque não depende de nada que eu tenha
> deixado instalado aqui.

## Viabilidade nesta máquina

Antes de prometer 14 projetos, a pergunta óbvia: o hardware aguenta, e de graça?
Resposta verificada por inspeção, não estimada, em
**[VIABILIDADE.md](VIABILIDADE.md)**:

> **12 dos 14 projetos sem ressalva, 2 com ressalva real, custo R$ 0.** Duas
> linguagens da lista original (Stata e VBA) não têm caminho gratuito e saem com
> justificativa escrita.

As restrições que realmente limitam são quatro: **8 GB de RAM** (obriga rodar um
stack por vez e derruba a meta de escala do P03), **ausência de Mac** (o app iOS
fica guiado por CI, não interativo), **Unreal Engine** (8 GB + 2 GB de VRAM
provavelmente não abrem o editor) e **Triton** (exige GPU sm_70; a desta máquina
é sm_61 → Colab).

## Restrições declaradas

| Restrição | Afeta | Como foi resolvido |
|---|---|---|
| macOS obrigatório | Swift (iOS), Objective-C, Metal | CI em runner `macos-latest` do GitHub Actions |
| GPU NVIDIA | CUDA | Benchmark em instância cloud; demais APIs rodam local |
| Licença paga | MATLAB, SAS, Stata, Wolfram, ABAP, RPG, PL/I | Octave, tiers gratuitos, ou módulo `referência` rotulado |
| Sem placa FPGA | Verilog, VHDL | Simulação com Verilator e GHDL |
| Fora do escopo | Carbon, VBScript | Decisão justificada: Carbon não tem release estável; VBScript foi descontinuado |

## Mapa linguagem → projeto

Cobertura por grupo da lista de referência:

- **Uso geral** (13/13): distribuídas em todos os projetos
- **Sistemas e baixo nível**: P01, P09 — exceto Carbon (justificado)
- **Web**: P04
- **Mobile**: P08
- **Dados, ciência e IA**: P05
- **Funcionais** (13/13): P02, P03, P04
- **Scripting e automação**: P12
- **Bancos e consulta**: P10
- **Jogos**: P07
- **Hardware e embarcados**: P09
- **GPU e paralelo**: P06
- **Corporativo e legado**: P13
- **Blockchain**: P11
- **Lógica e prova formal**: P02
- **Educação e visuais**: P14
- **Infra e configuração**: P01, P03, P12
