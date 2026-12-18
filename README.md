For Project Overview:

[chatgpt.com/share/6b25350d-9ae4-83e8-9407-bb3c26f2b15a](https://chatgpt.com/share/6b25350d-9ae4-83e8-9407-bb3c26f2b15a)

Enterprise Grade Application Folder Architecture:

SBotAIModel/
│
├── src/
│   └── support_bot/
│       │
│       ├── __init__.py
│       ├── main.py
│       │
│       ├── api/
│       │   ├── __init__.py
│       │   ├── dependencies.py
│       │   │
│       │   ├── v1/
│       │   │   ├── __init__.py
│       │   │   ├── router.py
│       │   │   │
│       │   │   └── endpoints/
│       │   │       ├── __init__.py
│       │   │       ├── health.py
│       │   │       ├── email_classification.py
│       │   │       ├── knowledge_base.py
│       │   │       ├── embeddings.py
│       │   │       ├── rag.py
│       │   │       ├── pipeline_examples.py
│       │   │       └── prompts.py
│       │   │
│       │   └── middleware/
│       │       ├── __init__.py
│       │       ├── authentication.py
│       │       ├── exception_handler.py
│       │       └── request_logging.py
│       │
│       ├── core/
│       │   ├── __init__.py
│       │   ├── config.py
│       │   ├── constants.py
│       │   ├── exceptions.py
│       │   ├── logging.py
│       │   └── security.py
│       │
│       ├── domain/
│       │   ├── __init__.py
│       │   │
│       │   ├── email_classification/
│       │   │   ├── __init__.py
│       │   │   ├── entities.py
│       │   │   ├── value_objects.py
│       │   │   └── interfaces.py
│       │   │
│       │   ├── knowledge_base/
│       │   │   ├── __init__.py
│       │   │   ├── entities.py
│       │   │   └── interfaces.py
│       │   │
│       │   └── shared/
│       │       ├── __init__.py
│       │       └── enums.py
│       │
│       ├── application/
│       │   ├── __init__.py
│       │   │
│       │   ├── email_classification/
│       │   │   ├── __init__.py
│       │   │   ├── services.py
│       │   │   ├── preprocessing.py
│       │   │   └── summarization.py
│       │   │
│       │   ├── knowledge_base/
│       │   │   ├── __init__.py
│       │   │   ├── create_article.py
│       │   │   ├── update_article.py
│       │   │   └── delete_indexes.py
│       │   │
│       │   ├── embeddings/
│       │   │   ├── __init__.py
│       │   │   ├── article_embedding.py
│       │   │   ├── faq_embedding.py
│       │   │   └── example_embedding.py
│       │   │
│       │   ├── rag/
│       │   │   ├── __init__.py
│       │   │   └── answer_generation.py
│       │   │
│       │   └── prompts/
│       │       ├── __init__.py
│       │       ├── manage_prompts.py
│       │       └── retrieve_prompts.py
│       │
│       ├── features/
│       │   ├── __init__.py
│       │   │
│       │   ├── spam_detection/
│       │   │   ├── __init__.py
│       │   │   ├── classifier.py
│       │   │   ├── few_shot.py
│       │   │   ├── example_selector.py
│       │   │   ├── prompt_builder.py
│       │   │   ├── schemas.py
│       │   │   └── prompts/
│       │   │       └── classification_prompts.json
│       │   │
│       │   ├── rag/
│       │   │   ├── __init__.py
│       │   │   ├── graph/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── state.py
│       │   │   │   ├── builder.py
│       │   │   │   ├── nodes.py
│       │   │   │   ├── edges.py
│       │   │   │   └── executor.py
│       │   │   │
│       │   │   ├── chains/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── generation.py
│       │   │   │   ├── retrieval_grader.py
│       │   │   │   ├── answer_grader.py
│       │   │   │   ├── hallucination_grader.py
│       │   │   │   └── query_rewriter.py
│       │   │   │
│       │   │   └── prompts/
│       │   │       ├── generation.txt
│       │   │       ├── grading.txt
│       │   │       └── rewriting.txt
│       │   │
│       │   └── knowledge_base/
│       │       ├── __init__.py
│       │       ├── article_manager.py
│       │       ├── index_manager.py
│       │       └── document_processor.py
│       │
│       ├── infrastructure/
│       │   ├── __init__.py
│       │   │
│       │   ├── database/
│       │   │   ├── __init__.py
│       │   │   ├── opensearch/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── client.py
│       │   │   │   ├── vector_store.py
│       │   │   │   ├── index_repository.py
│       │   │   │   └── embedding_repository.py
│       │   │   │
│       │   │   └── dynamodb/
│       │   │       ├── __init__.py
│       │   │       ├── client.py
│       │   │       ├── prompt_repository.py
│       │   │       └── article_status_repository.py
│       │   │
│       │   ├── ai/
│       │   │   ├── __init__.py
│       │   │   ├── llm/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── openai_provider.py
│       │   │   │   └── ollama_provider.py
│       │   │   │
│       │   │   └── embeddings/
│       │   │       ├── __init__.py
│       │   │       └── huggingface_provider.py
│       │   │
│       │   ├── external_services/
│       │   │   ├── __init__.py
│       │   │   └── aws/
│       │   │       ├── __init__.py
│       │   │       └── dynamodb_service.py
│       │   │
│       │   └── monitoring/
│       │       ├── __init__.py
│       │       └── metrics.py
│       │
│       ├── schemas/
│       │   ├── __init__.py
│       │   ├── email.py
│       │   ├── article.py
│       │   ├── embedding.py
│       │   ├── pipeline.py
│       │   └── common.py
│       │
│       └── bootstrap/
│           ├── __init__.py
│           ├── container.py
│           └── lifespan.py
│
├── tests/
│   ├── __init__.py
│   ├── unit/
│   │   ├── test_email_classification.py
│   │   ├── test_preprocessing.py
│   │   ├── test_prompt_selection.py
│   │   ├── test_embeddings.py
│   │   └── test_rag_workflow.py
│   │
│   ├── integration/
│   │   ├── test_opensearch.py
│   │   ├── test_dynamodb.py
│   │   └── test_api_endpoints.py
│   │
│   └── fixtures/
│       ├── sample_emails.json
│       └── sample_articles.json
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── PROJECT_STRUCTURE.md
│   ├── API_DOCUMENTATION.md
│   ├── RAG_WORKFLOW.md
│   ├── DATABASE_DESIGN.md
│   ├── DEPLOYMENT.md
│   └── REFACTORING_GUIDE.md
│
├── scripts/
│   ├── create_opensearch_indexes.py
│   ├── migrate_embeddings.py
│   └── health_check.py
│
├── deployment/
│   ├── docker/
│   │   ├── Dockerfile
│   │   └── docker-compose.yml
│   │
│   └── jenkins/
│       └── Jenkinsfile
│
├── .env.example
├── .gitignore
├── .dockerignore
├── .python-version
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── pytest.ini
├── README.md
└── LICENSE
