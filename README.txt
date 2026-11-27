VK5 HOST — Protótipo inicial
================================

Conteúdo
- index.html: painel web responsivo.
- assets/va-logo.jpg: logotipo VK5 HOST fornecida pelo usuário.

Como testar
1. Extraia o ZIP.
2. Abra index.html no navegador.
3. Crie projetos de demonstração e teste as telas.

IMPORTANTE — O que esta versão faz e não faz
- Permite cadastrar projetos localmente no navegador.
- Simula ligar/desligar, lista de bots e console.
- Não faz upload real para um servidor.
- Não executa bots Python ou Node.js.
- Não possui autenticação segura, banco de dados ou isolamento de processos.

Para virar uma hospedagem real
É necessário contratar/configurar uma máquina ou serviço de computação e criar um backend.
O backend deve implementar autenticação, armazenamento privado dos ZIPs, validação de arquivos,
limites de CPU/RAM/disco, execução isolada em containers, logs, reinício e proteção contra abuso.
Nunca coloque tokens de bots no HTML/JavaScript do site. Guarde segredos no backend.
