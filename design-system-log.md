# Backend Design System Log

> Registro de decisões arquiteturais do backend — o que vai e o que NÃO vai em cada camada.

---

## Estrutura de Pastas

| Pasta | O que VAI | O que NÃO VAI |
|-------|-----------|---------------|
| `api/` | Rotas, endpoints, handlers HTTP, status codes, Depends() | Regra de negócio, cálculos, acesso direto a dados |
| `core/` | Configurações (Settings), constantes, conexões externas, segurança base | Lógica de domínio, endpoints |
| `models/` | Schemas Pydantic, contratos de entrada/saída, validação | Queries, regras, algoritmos |
| `services/` | Regra de negócio pura, algoritmos, coordenação entre fontes | HTTP, schemas, conexão direta com DB |
| `utils/` | Helpers genéricos, funções puras reutilizáveis | Lógica específica de domínio |

---

## Registros

<!-- Template para novas entradas:

### [Nome do Padrão/Componente]

**Conceito:** [Resumo de 1-2 linhas]

**Problema resolvido:** [Qual problema específico estamos resolvendo]

**Local no código:** `[caminho/do/arquivo:linha-inicial-linha-final]`

**Decisões principais:** [Ex: separation of concerns, testabilidade]

---

-->
