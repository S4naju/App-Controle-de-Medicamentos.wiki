# Segurança e Acesso

## Novo modelo de vinculação

O **dispensador** é a referência de compartilhamento: medicamentos e tratamentos pertencem ao contexto do equipamento. Uma pessoa autorizada pode vincular seu aplicativo ao dispensador e consultar o mesmo cronograma visto por outros usuários autorizados.

## Fluxo de acesso proposto

1. O usuário entra em sua conta no aplicativo.
2. Informa o identificador do dispensador e a credencial de vinculação.
3. O backend verifica a credencial de maneira segura.
4. O sistema registra o vínculo autorizado entre usuário e dispensador.
5. O backend e o banco limitam as consultas aos dispositivos vinculados.

## Controles necessários

- Armazenar senhas como **hash seguro**, nunca em texto puro.
- Proteger conexões por TLS/HTTPS e conexões seguras de mensageria.
- Validar autorização no backend e nas políticas RLS do Supabase.
- Registrar e bloquear operações duplicadas ou incompatíveis.
- Prever revogação de acesso, troca de credencial e limitação de tentativas.

## Pendência de permissões

Ainda é necessário decidir se qualquer usuário vinculado pode editar tratamentos ou se haverá administrador e perfis de somente leitura. Essa decisão altera as regras de autorização.
