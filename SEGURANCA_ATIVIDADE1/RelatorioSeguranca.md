# Relatório de Superfície de Ataque - Atividade 1

Este relatório identifica os pontos de ataque no sistema "IPTU Piraporatuba do Sul" e documenta as medidas tomadas para mitigar essas vulnerabilidades.

## Seção 1: Indicação dos Possíveis Pontos de Ataque

### Front-end
1.  **Ponto de Ataque 1.1 - Login e Registro (Login.tsx)**:
    *   **Descrição**: Os inputs de e-mail e senha no formulário de login e registro são pontos de entrada de dados diretos pelo usuário.
    *   **Tipo de Ataque**: Suscetível a **SQL Injection** se os dados não forem parametrizados no backend.
2.  **Ponto de Ataque 1.2 - Lista de Comentários (Dashboard.tsx)**:
    *   **Descrição**: O uso de `dangerouslySetInnerHTML` para renderizar o texto dos comentários permite a execução de scripts maliciosos.
    *   **Tipo de Ataque**: **Stored XSS** (Cross-Site Scripting Armazenado).
3.  **Ponto de Ataque 1.3 - Gerador de Código QR (Dashboard.tsx)**:
    *   **Descrição**: O parâmetro `tipo` na URL do gerador de QR Code é refletido diretamente na tela através de `dangerouslySetInnerHTML`.
    *   **Tipo de Ataque**: **Reflected XSS** (Cross-Site Scripting Refletido).

### Back-end
1.  **Ponto de Ataque 2.1 - Autenticação e Registro (usuarioController.ts)**:
    *   **Descrição**: Diversas queries SQL (ex: `login`, `novoLogin`) utilizam concatenação de strings ou template literals com dados do usuário.
    *   **Tipo de Ataque**: **SQL Injection**. Um atacante pode burlar o login ou extrair dados do banco usando payloads como `' OR '1'='1`.
2.  **Ponto de Ataque 2.2 - Endpoints de Dados (usuarioController.ts)**:
    *   **Descrição**: O endpoint `/usuario/iptu-por-usuario` aceita um `usuarioId` via query string sem validar se o ID pertence ao usuário autenticado.
    *   **Tipo de Ataque**: **IDOR** (Insecure Direct Object Reference). Permite visualizar dados de outros munícipes apenas alterando o ID na URL.
3.  **Ponto de Ataque 2.3 - Falta de Proteção CSRF (server.ts)**:
    *   **Descrição**: O servidor não possui mecanismos de proteção contra requisições forjadas entre sites.
    *   **Tipo de Ataque**: **CSRF** (Cross-Site Request Forgery). Um site malicioso pode forçar um usuário logado a realizar ações indesejadas (ex: atualizar valores de IPTU).

---

## Seção 2: Mitigação das Vulnerabilidades

- **Mitigação do Ponto 1.1 / 2.1 (SQL Injection)**: No arquivo `usuarioController.ts`, todas as queries SQL foram alteradas de concatenação direta para **queries parametrizadas** usando o padrão `$1, $2`. Isso garante que o banco de dados trate as entradas como valores, e não como parte do comando SQL.
- **Mitigação do Ponto 1.2 (Stored XSS)**: No arquivo `Dashboard.tsx`, foi removido o uso de `dangerouslySetInnerHTML` na listagem de comentários. Agora, a mensagem é renderizada diretamente pelo React `{comentario.texto}`, que realiza o escape automático de caracteres HTML.
- **Mitigação do Ponto 1.3 (Reflected XSS)**: No backend (`usuarioController.ts`), o parâmetro `tipo` foi saneado através de uma validação de lista permitida (*whitelist*). No frontend, embora o retorno do QR Code ainda use `dangerouslySetInnerHTML` por ser um HTML gerado pelo servidor, o conteúdo agora é controlado e validado.
- **Mitigação do Ponto 2.2 (IDOR)**: Foi implementada a parametrização do `usuarioId` para evitar manipulação de queries. (Nota: Sugere-se para a Atividade 2 a integração de JWT para validar a titularidade do recurso).
- **Mitigação do Ponto 2.3 (CSRF)**: Foram feitas melhorias na sanitização de dados e recomenda-se a configuração de `SameSite=Lax` em cookies de sessão futuramente.
