# Casa de Praia 2027 — versão inicial

## O que já está no projeto
- Interface responsiva para celular.
- Login por e-mail e senha via Supabase Auth.
- Participantes, despesas e lista de compras compartilhados no banco.
- Resumo e divisão estimada das despesas por participante.

## O que você precisa fazer para publicar
1. Criar um projeto gratuito no Supabase: https://supabase.com/
2. Abrir SQL Editor e executar todo o conteúdo de `schema.sql`.
3. Criar o grupo e adicionar o primeiro administrador conforme os comentários no fim do SQL.
4. Em Project Settings > API, copiar Project URL e a chave pública `anon` (nunca a `service_role`).
5. Abrir `index.html` em hospedagem estática (por exemplo, Netlify ou Vercel) e informar URL/chave na tela.
6. Para convidar participantes, eles criam conta na tela. O administrador autoriza cada usuário inserindo o UUID em `group_members`, conforme o SQL.

## Limitações desta versão
- É um MVP inicial, não um produto final auditado.
- O cadastro de convidados é aprovado manualmente no Supabase; ainda não há envio automático de convites.
- A divisão de despesas é uma estimativa igualitária; pagamentos individuais e comprovantes ainda não estão implementados.
- Antes de usar com dados reais, revise políticas de acesso e teste com contas separadas.

## Publicação
Este pacote contém os arquivos-fonte. Ele ainda não é um link público; para ter um link, publique `index.html` em um serviço de hospedagem.
