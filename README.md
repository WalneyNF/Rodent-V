# Rodent V — Laboratório WMK

<p align="center"><img src="logo.png" alt="Logo original Rodent V" width="300"></p>

Engine de xadrez UCI escrita em Go por **Naman Thanki e Pawel Koziol**, baseada na Sungorus 1.4 de Pablo Vazquez.

Este fork, mantido por **Walney Moreira Klein**, é um laboratório de estudo, experimentação e integração com a **WMK EVA Chess Studio**. O objetivo é avaliar a força de jogo, estudar redes NNUE, criar personalidades e melhorar a engine com testes reproduzíveis. Não representa uma distribuição oficial do projeto original.

## Documentação em português

- [Manual HTML de configuração e força — Rodent V na EVA](manuais/Manual-Rodent-V-EVA.html): campos UCI, seis presets JSON, redes, livros, diagnóstico e calculadora de Elo relativo.
- [Guia de desenvolvimento e experimentação](manuais/ROADMAP-WMK.md)
- [Manual original em inglês](MANUAL.md)
- [Convenções do código](CONVENTIONS.md) · [Elo](ELO.md) · [Roadmap original](ROADMAP.md)

Para usar o manual interativo, baixe o HTML e abra no navegador local; o GitHub normalmente mostra o fonte e não executa seu JavaScript.

## Download e instalação no Windows

Acesse [GitHub Actions](https://github.com/WalneyNF/Rodent-V/actions), selecione uma execução aprovada do workflow **Rodent V Windows x64** e baixe o artefato:

| Artefato | Uso |
|---|---|
| Rodent-V-windows-x64-generic | Compatibilidade x64; começar por este |
| Rodent-V-windows-x64-avx2 | Processadores compatíveis com x86-64-v3, incluindo AVX2 |

Extraia todo o pacote, preservando as pastas `nets/`, `books/` e `personalities/`. Na EVA, configure o executável `rodent-v.exe` e o diretório de trabalho como a pasta da engine. Os artefatos incluem licença, documentação original e SHA256 do executável. Não são versões oficiais do upstream.

## Recursos

- Avaliação NNUE, avaliação clássica HCE ou combinação ponderada.
- Rede padrão incorporada ao executável; inferência AVX2 quando disponível.
- Avaliação clássica por material, tabelas peça-casa, mobilidade, segurança do rei, estrutura de peões, ameaças e finais.
- Personalidades configuráveis, livros Polyglot e ferramentas de geração de dados e ajuste de avaliação.
- Busca com aprofundamento iterativo, PVS, quiescência, SEE, tabela de transposição de quatro entradas por grupo, técnicas de poda e extensões.
- Ordenação de movimentos por killer e histórico, inclusive histórico de continuação e correção.
- Atualização do tabuleiro por make/unmake e NNUE por copy-make.

## Compilar a partir dos fontes

O go.mod declara Go 1.25.0 e golang.org/x/sys v0.47.0. A dependência pode exigir uma versão mais recente da toolchain; respeite o erro ou a seleção automática do Go.

```powershell
git clone https://github.com/WalneyNF/Rodent-V.git
cd Rodent-V
$env:GOAMD64 = "v1"
go build -trimpath -o rodent-v.exe .
```

Para x86-64-v3, use `$env:GOAMD64 = "v3"` antes de compilar. O Makefile original seleciona v3. Use `go test ./...` para executar os testes existentes.

## Primeiros testes UCI

```powershell
.\rodent-v.exe
```

Digite interativamente:

```text
uci
isready
position startpos
go depth 12
```

Aguarde bestmove antes de enviar quit. Para validar geração de lances, use `position startpos` e `perft 5` (esperado: 4865609 nós). Outros comandos: `bench`, `eval`, `print`.

## Configurar na EVA

| Campo | Valor inicial |
|---|---|
| Protocolo | UCI |
| Diretório de trabalho | Pasta do executável Rodent V |
| Hash | 128 MB |
| Threads | 1 |
| MultiPV | 1 |
| UCI_LimitStrength | false |
| OwnBook | false para benchmark |
| PersonalityFile | personalities/rodent.txt, no modo padrão |

Argumentos de execução: `[]` para personalidades, `["alloptions"]` para parâmetros avançados, `["nooptions"]` para modo restrito. No modo avançado, o código anuncia NnuePath, MainBook, GuideBook e pesos de avaliação. Não confunda redes BIN com livros BIN. Consulte o manual HTML para detalhes e mensagens de diagnóstico.

## Configuração avançada na EVA: JSON pronto

Crie o cadastro **Rodent V - Advanced V8**, com protocolo UCI, executável `D:\engines\Rodent-V\rodent-v.exe` e diretório de trabalho `D:\engines\Rodent-V` (não use a pasta Rodent II). Deixe vazios os campos de modelos e livros gerenciados pela interface. Em argumentos de execução, use:

```json
["alloptions"]
```

Clique em detectar/testar protocolo e cole em **Opções individuais (JSON)**:

```json
{
  "Hash": "128",
  "Threads": "1",
  "MultiPV": "1",
  "UCI_Chess960": "false",
  "UCI_LimitStrength": "false",
  "UCI_Elo": "3000",
  "Move Overhead": "100",
  "OwnBook": "false",
  "NnuePath": "nets/rodent_8kb_512pw_multilayer_v8.bin",
  "MainBook": "books/empty.bin",
  "GuideBook": "books/empty.bin",
  "hceWeight": "0",
  "nnueWeight": "100",
  "horizontalMirroring": "1",
  "likesClosed": "0",
  "kingTropism": "0",
  "forwardness": "0",
  "OwnMaterial": "100",
  "OppMaterial": "100",
  "OwnPST": "100",
  "OppPST": "100",
  "OwnMobility": "100",
  "OppMobility": "100",
  "OwnSafety": "100",
  "OppSafety": "100",
  "OwnPawns": "100",
  "OppPawns": "100",
  "OwnPassers": "100",
  "OppPassers": "100",
  "OwnThreats": "100",
  "OppThreats": "100",
  "OwnOther": "100",
  "OppOther": "100"
}
```

Esta é uma referência experimental de força ilimitada, com NNUE V8 e livros desligados; não há Elo comprovado. A escala neural padrão do código é 240; não enviamos nnueScale porque a versão atual não a anuncia no handshake UCI. Não altere a escala nem o espelhamento isoladamente. Salve e confirme no log a mensagem NNUE loaded e a ausência de erros de carregamento. Para usar livro interno, altere OwnBook para "true" e MainBook para "books/rodent.bin".

### Níveis e personalidades

O UCI anuncia UCI_Elo entre 800 e 3000. Para limitar a força, use UCI_LimitStrength="true" e UCI_Elo com a meta desejada. O código converte a meta em orçamento de nós; não é um rating humano garantido. Com limitação falsa, o Elo é ignorado. Tempo por lance, hardware e perfil também influenciam a força.

| Cadastro | UCI_LimitStrength | UCI_Elo |
|---|---|---|
| Rodent V 800 | true | 800 |
| Rodent V 1200 | true | 1200 |
| Rodent V 1600 | true | 1600 |
| Rodent V 2000 | true | 2000 |
| Rodent V 2400 | true | 2400 |
| Rodent V 2800 | true | 2800 |
| Rodent V Full | false | 3000 (ignorado) |

Duplique o cadastro completo e altere somente esses dois campos. Para estilos originais, crie outro cadastro com argumentos `[]` e opções:

```json
{"Hash":"128","Threads":"1","MultiPV":"1","OwnBook":"true","PersonalityFile":"personalities/tal_nnue.txt","UCI_LimitStrength":"true","UCI_Elo":"1600"}
```

Outros perfis: rodent.txt, tal_hybrid.txt, nimzoid.txt, chaotic.txt, ampere.txt, hector.txt. Use o mesmo executável e diretório de trabalho. Para comparação de força pura, desative OwnBook e os livros da EVA, mantenha recursos iguais e alterne cores em aberturas pareadas. Calibre a força por partidas, não pelo rótulo Elo.

## Organização dos fontes

| Arquivos | Responsabilidade |
|---|---|
| main.go, uci.go, options.go | Entrada, protocolo e configuração |
| tables.go, pos.go, bitboard.go | Representação do tabuleiro |
| attacks.go, moves.go, gen.go, legal.go | Ataques, geração e legalidade |
| eval.go, evaldata.go, eval_flair.go, params.go | Avaliação clássica e personalidade |
| nnue.go, nnue_scalar.go, nnue_avx2_amd64.go | Avaliação neural |
| search.go, root.go, thread.go, trans.go, corrhist.go | Busca, paralelismo, cache e histórico |
| book.go | Livros Polyglot |
| datagen.go, tuner.go, fitness.go | Dados de treinamento e otimização |
| personalities/, nets/, books/ | Perfis e recursos |
| manuais/ | Documentação WMK em português |

## Evolução experimental

A prioridade é manter uma referência original reproduzível e testar uma alteração por vez. Comparar redes e escalas compatíveis, generic versus AVX2, threads, Hash, busca e personalidades com aberturas pareadas e alternância de cores. Nenhum ganho de Elo é presumido sem testes.

## Partidas demonstrativas

<table>
  <tr>
    <td align="center">
      <img src="gifs/Rodent-V 1.0 vs Stash 35.gif" />
      <br />
      <em>Rodent-V 1.0 vs Stash 35 1-0</em>
    </td>
    <td align="center">
      <img src="gifs/Rodent-V Anand vs Chal 1.4.1.gif" />
      <br />
      <em>Rodent-V Anand vs Chal 1.4.1 1-0</em>
    </td>
    <td align="center">
      <img src="gifs/Rodent-V Anand vs Rodent-V Nakamura.gif" />
      <br />
      <em>Rodent-V Anand vs Rodent-V Nakamura 0-1</em>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="gifs/Rodent-V Anand vs Stash 35.gif" />
      <br />
      <em>Rodent-V Anand vs Stash 35 1-0</em>
    </td>
    <td align="center">
      <img src="gifs/Rodent-V Nakamura vs Fruit 2.1.gif" />
      <br />
      <em>Rodent-V Nakamura vs Fruit 2.1 1-0</em>
    </td>
    <td align="center">
      <img src="gifs/Rodent-V Tal vs Fruit 2.1.gif" />
      <br />
      <em>Rodent-V Tal vs Fruit 2.1 1-0</em>
    </td>
  </tr>
</table>

---


## Créditos

- **Sungorus 1.4** — Pablo Vazquez (engine original em C)
- **Rodent V** — Naman Thanki and Pawel Koziol
- **JohnathanHallstorm (chef)** ([@JonathanHallstrom](https://github.com/JonathanHallstrom)) — Pela contribuição inicial na geração de dados para acelerar o desenvolvimento.
- **Joshua Shriver** ([@jshriver](https://github.com/jshriver)) — For earlier parts of datagenning of Rodent-V to speed up development.


- **Walney Moreira Klein** — manutenção do fork, integração EVA, documentação em português e laboratório experimental.

## Licença

O código continua sob a [licença GPL original](LICENSE). Os créditos originais são preservados. Distribuições modificadas devem cumprir as obrigações da licença, inclusive disponibilização dos fontes correspondentes.
