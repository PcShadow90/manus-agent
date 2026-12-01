# Manus Agent — estado técnico

## Finalidade
Agente de programação baseado no template Eve, Next.js e Vercel Connect. Integra canais e ferramentas externas para investigação, revisão e execução controlada de tarefas.

## Configuração necessária
- Configurar o projecto e o deployment na Vercel.
- Ligar o Vercel Connect e a GitHub App apropriada.
- Definir os canais e integrações realmente necessários.
- Configurar as variáveis de ambiente a partir de .env.example, sem guardar segredos no repositório.
- Validar permissões da GitHub App e limitar o acesso aos repositórios necessários.

## Segurança
Manter o hook de reset de egress do GitHub e rever o acesso de instalação antes de executar ferramentas. Não activar ferramentas de escrita ou deploy sem autenticação e autorização explícitas. Nunca executar conteúdo não confiável de pull requests com credenciais privilegiadas.

## Validação e publicação
O package.json disponibiliza build, typecheck e deploy através do Eve. Não foi detectado workflow CI no repositório durante a auditoria. Antes de publicar, executar typecheck e build, validar autenticação e canais em ambiente de teste e confirmar os logs da Vercel.

## Estado
Em desenvolvimento; publicação funcional ainda não confirmada.
