# Roadmap WMK — Rodent V

Objetivo: evoluir o fork sem perder a referência original. Manutenção experimental: Walney Moreira Klein.

## Fase 1 — Reprodutibilidade
- [x] Workflow Windows x64 generic e AVX2.
- [x] Manual HTML em português com presets e diagnóstico.
- [ ] Registrar commit, CPU, binário, rede, personalidade, Hash, threads e tempo de cada teste.
- [ ] Automatizar testes UCI, perft, regressões e busca.
- [ ] Verificar carregamento real de NNUE e livros; distinguir livro EVA de OwnBook.

## Fase 2 — Força
- [ ] Fixar baseline V8 com parâmetros padrão, livros desligados, 1 thread e MultiPV 1.
- [ ] Comparar generic e AVX2 em CPU compatível.
- [ ] Comparar threads e Hash separadamente.
- [ ] Comparar redes com seus parâmetros compatíveis; não alterar mirroring ou escala isoladamente.
- [ ] Testar busca e poda por alterações pequenas, em branches experimentais.
- [ ] Usar séries pareadas, inicialmente 20 partidas de diagnóstico, depois 100–200 ou mais; registrar vitórias, empates, derrotas e incerteza estatística.

## Fase 3 — Personalidades e EVA
- [ ] Importar TXT originais e editar parâmetros HCE/NNUE com validação.
- [ ] Cadastro de redes e livros com metadados e checksums.
- [ ] Exportar/importar configurações JSON e executar campeonatos.
- [ ] Comparar Rodent V, WMK Engine, EVA e outras engines em condições controladas.

## Fase 4 — Treinamento
- [ ] Estudar datagen.go, tuner.go, fitness.go e formatos NNUE.
- [ ] Definir datasets de treino e validação independentes.
- [ ] Treinar redes experimentais, documentar arquitetura e comparar com baseline.

Nenhuma fase futura está implementada apenas por constar neste roadmap. Preservar GPL, créditos e fontes correspondentes aos binários. Não publicar alegações de Elo sem medição.
