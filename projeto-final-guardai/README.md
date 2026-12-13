# Projeto final: GuardAI — agente de IA para análise de vulnerabilidades

Agente que recebe um achado de scanner e devolve triagem, hipótese, evidência a coletar e recomendação de correção.

## Estrutura do agente
1. **Entrada**: achado no formato CVE/descrição + ativo afetado.
2. **Contexto**: severidade, exposição do ativo, criticidade do negócio.
3. **Prompt**: papel de analista, regra de não inventar dado, saída em tabela.
4. **Saída**: triagem (falso positivo / confirmado), evidência necessária, correção e prazo sugerido.

## Regras de operação
- Sempre citar a fonte da informação.
- Marcar como "a confirmar" o que não estiver no contexto.
- Nunca sugerir correção sem indicar impacto no serviço.

## Saída esperada
Triagem priorizada, com caminho de correção e prazo, pronta para o time de infraestrutura.
