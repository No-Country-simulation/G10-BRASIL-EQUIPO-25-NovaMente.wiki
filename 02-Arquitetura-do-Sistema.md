NovaMente transforma documentos técnicos em materiais educacionais personalizados: a interface coleta fonte e parâmetros, a API cria um job assíncrono, e o worker coordena processamento RAG, geração e avaliação antes de persistir e expor o pacote. A interface também acompanha jobs, consulta histórico e oferece renderização e exportação. A arquitetura dos principais passos do backend é sustentada pelos trechos e pelo índice; algumas ligações da interface e capacidades documentadas sem código amostrado ficam sem evidência direta.

[![Architecture diagram of no-country-simulation/g10-brasil-equipo-25-novamente](https://gitdiagram.com/no-country-simulation/g10-brasil-equipo-25-novamente/diagram.png)](https://gitdiagram.com/no-country-simulation/g10-brasil-equipo-25-novamente?utm_source=readme&utm_medium=picture)

[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/no-country-simulation/g10-brasil-equipo-25-novamente?utm_source=readme&utm_medium=badge)


```text
Directory structure:
└── no-country-simulation-g10-brasil-equipo-25-novamente/
    ├── README.md
    ├── backend/
    │   ├── README.md
    │   ├── requirements-rag.txt
    │   ├── requirements.txt
    │   ├── .env.example
    │   ├── app/
    │   │   ├── __init__.py
    │   │   ├── main.py
    │   │   ├── api/
    │   │   │   ├── __init__.py
    │   │   │   └── v1/
    │   │   │       ├── __init__.py
    │   │   │       └── routers/
    │   │   │           ├── __init__.py
    │   │   │           ├── adaptacoes.py
    │   │   │           ├── health.py
    │   │   │           ├── jobs.py
    │   │   │           └── oci.py
    │   │   ├── core/
    │   │   │   ├── config.py
    │   │   │   └── erros.py
    │   │   ├── models/
    │   │   │   └── __init__.py
    │   │   ├── rag/
    │   │   │   ├── README.md
    │   │   │   ├── __init__.py
    │   │   │   ├── armazenamento.py
    │   │   │   ├── chunking.py
    │   │   │   ├── config.py
    │   │   │   ├── embeddings.py
    │   │   │   ├── modelos.py
    │   │   │   └── servico.py
    │   │   ├── services/
    │   │   │   ├── __init__.py
    │   │   │   ├── extracao.py
    │   │   │   ├── oci.py
    │   │   │   ├── pipeline.py
    │   │   │   └── repositorio.py
    │   │   └── workers/
    │   │       ├── __init__.py
    │   │       └── job_worker.py
    │   ├── data/
    │   │   └── exemplos/
    │   │       ├── git_versionamento.md
    │   │       ├── http_apis_rest.md
    │   │       └── sql_consultas.md
    │   ├── scripts/
    │   │   ├── demo_rag.py
    │   │   └── verificar_ambiente.py
    │   └── tests/
    │       ├── conftest.py
    │       ├── api/
    │       │   ├── __init__.py
    │       │   └── test_rotas.py
    │       └── rag/
    │           ├── conftest.py
    │           ├── falsos.py
    │           ├── test_armazenamento.py
    │           ├── test_chunking.py
    │           ├── test_embeddings.py
    │           ├── test_exemplos.py
    │           └── test_servico.py
    ├── docs/
    │   ├── Especificação do backend fastapi.md
    │   ├── Especificações frontend-design.md
    │   ├── master_prompt_superpowers_novamente_frontend.md
    │   ├── proposta.md
    │   └── superpowers/
    │       └── specs/
    │           └── 2026-10-21-novamente-frontend-design.md
    ├── frontend/
    │   ├── README.md
    │   ├── AGENTS.md
    │   ├── components.json
    │   ├── eslint.config.mjs
    │   ├── next.config.ts
    │   ├── package.json
    │   ├── playwright.config.ts
    │   ├── tsconfig.json
    │   ├── vitest.config.mts
    │   ├── vitest.shims.d.ts
    │   ├── .env.example
    │   ├── .npmrc
    │   ├── e2e/
    │   │   ├── 1-gerar-flashcards.spec.ts
    │   │   ├── 2-upload-quiz.spec.ts
    │   │   ├── 3-historico-exportacao.spec.ts
    │   │   └── 4-acessibilidade.spec.ts
    │   ├── public/
    │   │   └── mockServiceWorker.js
    │   ├── src/
    │   │   ├── app/
    │   │   │   ├── globals.css
    │   │   │   ├── layout.tsx
    │   │   │   ├── page.tsx
    │   │   │   ├── providers.tsx
    │   │   │   ├── historico/
    │   │   │   │   └── page.tsx
    │   │   │   └── resultado/
    │   │   │       └── [id]/
    │   │   │           └── page.tsx
    │   │   ├── components/
    │   │   │   ├── forms/
    │   │   │   │   ├── Cenarios.test.tsx
    │   │   │   │   ├── Cenarios.tsx
    │   │   │   │   ├── IngestionForm.test.tsx
    │   │   │   │   ├── IngestionForm.tsx
    │   │   │   │   └── campos/
    │   │   │   │       ├── FonteDocumento.tsx
    │   │   │   │       └── ParametrosFields.tsx
    │   │   │   ├── layout/
    │   │   │   │   ├── AppShell.tsx
    │   │   │   │   ├── Header.tsx
    │   │   │   │   ├── HealthBanner.test.tsx
    │   │   │   ├── HealthBanner.tsx
    │   │   │   ├── SkinSwitcher.test.tsx
    │   │   │   └── SkinSwitcher.tsx
    │   │   │   ├── ui/
    │   │   │   │   ├── badge.tsx
    │   │   │   │   ├── button.test.tsx
    │   │   │   │   ├── button.tsx
    │   │   │   │   ├── card.tsx
    │   │   │   │   ├── dropdown-menu.tsx
    │   │   │   │   ├── Dropzone.test.tsx
    │   │   │   │   ├── Dropzone.tsx
    │   │   │   │   ├── progress.tsx
    │   │   │   │   ├── select.tsx
    │   │   │   │   ├── separator.tsx
    │   │   │   │   ├── skeleton.tsx
    │   │   │   │   ├── tabs.tsx
    │   │   │   │   └── tooltip.tsx
    │   │   │   └── views/
    │   │   │       ├── ContentRenderer.test.tsx
    │   │   │       ├── ContentRenderer.tsx
    │   │   │       ├── ExportMenu.tsx
    │   │   │       ├── FlashcardCard.tsx
    │   │   │       ├── FlashcardDeck.reduzido.test.tsx
    │   │   │       ├── FlashcardDeck.stories.tsx
    │   │   │       ├── FlashcardDeck.test.tsx
    │   │   │       ├── FlashcardDeck.tsx
    │   │   │       ├── GerarView.test.tsx
    │   │   │       ├── GerarView.tsx
    │   │   │       ├── HistoricoView.test.tsx
    │   │   │       ├── HistoricoView.tsx
    │   │   │       ├── InteractiveQuiz.stories.tsx
    │   │   │       ├── InteractiveQuiz.test.tsx
    │   │   │       ├── InteractiveQuiz.tsx
    │   │   │       ├── JobProgress.test.tsx
    │   │   │       ├── JobProgress.tsx
    │   │   │       ├── MarkdownView.stories.tsx
    │   │   │       ├── MarkdownView.tsx
    │   │   │       ├── OCIPanel.stories.tsx
    │   │   │       ├── OCIPanel.test.tsx
    │   │   │       ├── OCIPanel.tsx
    │   │   │       ├── ResultadoHeader.tsx
    │   │   │       ├── ResultadoView.test.tsx
    │   │   │       ├── ResultadoView.tsx
    │   │   │       └── ScoreGauge.tsx
    │   │   ├── features/
    │   │   │   ├── adaptations/
    │   │   │   │   ├── useAdaptation.ts
    │   │   │   │   ├── useAdaptationForm.ts
    │   │   │   │   ├── useAdaptationHistory.ts
    │   │   │   │   ├── useCreateAdaptation.ts
    │   │   │   │   ├── useExport.test.tsx
    │   │   │   │   └── useExport.ts
    │   │   │   ├── health/
    │   │   │   │   └── useHealth.ts
    │   │   │   ├── jobs/
    │   │   │   │   ├── useAdaptationJob.test.tsx
    │   │   │   └── useAdaptationJob.ts
    │   │   │   ├── oci/
    │   │   │   │   ├── useOciStatus.test.tsx
    │   │   │   │   └── useOciStatus.ts
    │   │   │   └── theme/
    │   │   │       ├── SkinProvider.tsx
    │   │   │       └── useSkin.ts
    │   │   ├── lib/
    │   │   │   ├── cn.test.ts
    │   │   │   ├── cn.ts
    │   │   │   ├── constants.ts
    │   │   │   ├── formatadores.test.ts
    │   │   │   ├── formatadores.ts
    │   │   │   ├── mensagens.ts
    │   │   │   └── utils.ts
    │   │   ├── mocks/
    │   │   │   ├── browser.ts
    │   │   │   ├── estadoJobs.ts
    │   │   │   ├── fixtures.test.ts
    │   │   │   ├── handlers.test.ts
    │   │   │   ├── MockGate.tsx
    │   │   │   ├── MockProvider.tsx
    │   │   │   ├── server.ts
    │   │   │   ├── fixtures/
    │   │   │   │   ├── flashcards-vcn-iniciante.json
    │   │   │   │   ├── quiz-vcn-desenvolvedor.json
    │   │   │   │   ├── resumo-vcn-gestor.json
    │   │   │   │   └── tutorial-vcn-lider.json
    │   │   │   └── handlers/
    │   │   │       ├── adaptacoes.ts
    │   │   │       ├── health.ts
    │   │   │       ├── index.ts
    │   │   │       ├── jobs.ts
    │   │   │       └── oci.ts
    │   │   ├── services/
    │   │   │   └── api/
    │   │   │       ├── ApiProvider.tsx
    │   │   │       ├── download.test.ts
    │   │   │       ├── download.ts
    │   │   │       ├── endpoints.ts
    │   │   │       ├── erros.test.ts
    │   │   │       ├── erros.ts
    │   │   │       ├── httpApiClient.test.ts
    │   │   │       ├── httpApiClient.ts
    │   │   │       └── NovaMenteApi.ts
    │   │   ├── stories/
    │   │   │   ├── button.css
    │   │   │   ├── Button.stories.ts
    │   │   │   ├── Button.tsx
    │   │   │   ├── Configure.mdx
    │   │   │   ├── header.css
    │   │   │   ├── Header.stories.ts
    │   │   │   ├── Header.tsx
    │   │   │   ├── page.css
    │   │   │   ├── Page.stories.ts
    │   │   │   ├── Page.tsx
    │   │   │   └── assets/
    │   │   │       └── avif-test-image.avif
    │   │   ├── test/
    │   │   │   └── setup.ts
    │   │   ├── themes/
    │   │   │   ├── registry.ts
    │   │   │   └── tokens.css
    │   │   └── types/
    │   │       ├── api.ts
    │   │       ├── novamente.ts
    │   │       ├── schemas.test.ts
    │   │       └── schemas.ts
    │   └── .storybook/
    │       ├── main.ts
    │       └── preview.tsx
    └── .github/
        └── workflows/
            └── ci.yml```