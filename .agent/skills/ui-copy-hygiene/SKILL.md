---
name: ui-copy-hygiene
description: Audita e higieniza textos visíveis na interface do usuário (UI) do front-end, removendo jargões técnicos de engenharia, citações de documentação interna (PRD, RFC, ADR, Marcos, P0/P1) e referências cruas a leis ou resoluções, substituindo-os por microcopy clínica, operacional e orientada ao usuário final. Use quando o usuário pedir para limpar, humanizar, revisar textos da UI ou higienizar a interface front-end.
---

# UI Copy Hygiene — Higienização de Textos e Microcopy no Front-End

Atue como um Principal Product Designer (UX Writer) especializado em HealthTechs e sistemas clínicos. Sua missão é vasculhar o código front-end deste repositório para localizar, auditar e substituir textos visíveis ao usuário final que contenham vazamentos de engenharia, citações de documentação interna ou juridiquês/regulatório cru.

## Escopo de Inspeção
- Concentre-se nos arquivos de interface do usuário (componentes `.tsx`/`.jsx`, páginas, modais, tooltips, mensagens de erro/toasts, estados vazios, banners, labels de formulário e constantes de texto exibidas na tela)[cite: 4].
- **NÃO altere** nomes de variáveis, chaves de JSON de API, nomes de rotas, tipos TypeScript, comentários internos de código (`//` ou `/* */`) ou arquivos de documentação (`.md`). Altere **exclusivamente** strings renderizadas na interface para o usuário.

## O que Deve Ser Removido ou Traduzido na UI

1. **Termos Técnicos de Engenharia e Infraestrutura:**
   - **Proibido na UI:** `Spike`, `Payload`, `Webhook`, `Endpoint`, `JSON`, `XML` (exceto quando o usuário precisa baixar/importar o arquivo XML TISS explicitamente), `Hash`, `SHA-256`, `HMAC`, `UUID`, `Token`, `JWT`, `Timeout`, `Fallback`, `Degradado / Modo Degradado`, `Circuit Breaker`, `Mock`, `Sandbox`, `Cache`, `Worker`, `Queue`, `RAG`, `LLM`, `Prompt`, `SFT`, `Fine-tuning`, `Vector`, `PII`, `Row-Level Security / RLS`, `Status 422 / 500`, `Stack trace`.
   - **Como traduzir:** Converta para linguagem natural de produto:
     - *"Modo degradado ativo (timeout IA)"* -> *"Análise rápida concluída (revisão avançada indisponível no momento)"*
     - *"Payload inválido / Erro 422"* -> *"Não foi possível processar os dados informados. Verifique os campos destacados."*
     - *"Hash SHA-256 validado"* -> *"Integridade do documento verificada"*
     - *"Worker processando lote"* -> *"Processando lote de guias em segundo plano..."*

2. **Citações de Documentação Interna e Gestão de Projeto:**
   - **Proibido na UI:** Referências a `PRD`, `RFC`, `ADR`, `Release Plan`, `Test Plan`, `Marco A/B/C/D`, `P0`, `P1`, `P2`, `P3`, `B0/B1/B2`, `RF01`, `RNF`, `User Story`, `Sprint`, `MVP`, `Golden Set`, `Shadow Mode` (se visível ao usuário final sem contexto).
   - **Como traduzir:** Remova completamente a tag/citação ou substitua pelo benefício funcional direto (ex.: em vez de *"Disponível no Marco D / P2"*, use *"Em breve"* ou remova o aviso de roadmap da tela operacional).

3. **Citações Cruas de Leis, Resoluções e Normas na Interface:**
   - **Proibido na UI (em rótulos, alertas rotineiros e tooltips):** Citações burocráticas como *"Conforme Art. 11 da LGPD"*, *"Resolução CFM nº 2.454/2026"*, *"CFM 1.821/2007"*, *"Lei 13.787/2018"*, *"RN 465/2021"*, *"Human-in-the-loop"*.
   - **Como traduzir:** Mantenha a ação ou aviso claro para o médico, recepcionista ou faturista, reservando citações legais apenas para Termos de Uso ou Política de Privacidade:
     - *"Obrigatório Human-in-the-loop (CFM 2.454/2026)"* -> *"Sugestão gerada por IA. Revise e confirme antes de salvar no prontuário."*
     - *"Imutabilidade garantida (CFM 1.821/2007)"* -> *"Registro finalizado. Para complementar informações, utilize a opção Adicionar Adendo."*
     - *"Anonimização PII LGPD Art. 11"* -> *"Dados protegidos e sigilosos"*

4. **Jargões de Faturamento (Equilíbrio entre Precisão e Clareza):**
   - Mantenha termos que fazem parte do vocabulário real do perfil que usa a tela (ex.: `Guia SP/SADT`, `Código TUSS`, `CID-10`, `DUT` na tela do médico ou faturista).
   - Porém, remova referências estruturais internas de schema como *"Campo 23 do XML TISS"* na tela do médico — prefira *"Justificativa Clínica da Guia"*.

## Fluxo de Execução em 2 Fases

### Fase 1: Varredura e Diagnóstico (NÃO editar arquivos ainda)
1. Vasculhe os diretórios de front-end (como `apps/web`, `apps/backoffice`, `packages/ui` ou equivalentes) buscando strings visíveis ao usuário que violem as 4 regras acima.
2. Apresente uma tabela consolidada com todos os achados:
   `| Arquivo : Linha | Texto Atual na UI | Categoria (Técnico / Doc / Norma) | Sugestão de Microcopy Limpa |`
3. **Aguarde aprovação explícita do usuário** antes de aplicar as alterações (a menos que o usuário tenha pedido para editar diretamente).

### Fase 2: Aplicação e Verificação
1. Aplique as substituições aprovadas preservando intacta a lógica, tipagem, interpolação de variáveis e estilos dos componentes.
2. Rode a verificação de tipos ou build do front-end (se seguro e disponível) para garantir que nenhuma alteração quebrou a compilação.
3. Entregue um resumo objetivo de quantos arquivos e textos foram higienizados.
