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
