# Casos de Uso (User-Driven Requirements)

## Normal User

### Registro e login
- [ ] O usuário pode se registrar no sistema.


- Para se registrar ele precisa:
1. passar email válido para login,
2. uma senha com no mínimo 8 caracteres,
3. nome completo.
- Opcionalmente, ele pode também mandar as seguintes informações:
1. um ou mais endereços,
2. um ou mais documentos,
3. conta comercial para ser criada junta.

---
- [ ] O usuário deve poder se cadastrar comercialmente no sistema.
- Ele já deve estar autenticado para isso
- Ele não pode criar duas contas para uma mesma conta normal
---
- [ ] O usuário pode entrar no sistema.
- Deve Enviar seu Email e Senha
- Estar ativo e existir no sistema

### Manipulação de conta pessoal

- [ ] O usuário pode pegar suas próprias informações se estiver autenticado
- Entre elas:
1. Nome
2. Email
3. Username
---
- [ ] O usuário deve poder pegar suas compras
---
- [ ] O usuário deve poder pegar seus pedidos de serviços
---
- [ ] O usuário deve poder pegar suas avaliações
---
- [ ] O usuário deve poder pegar seus endereços
---
- [ ] O usuário deve poder pegar seus documentos
---
- [ ] O usuário deve poder editar seus endereços
---
- [ ] O usuário deve poder editar seus documentos

### Ações

- [ ] O usuário deve poder realizar compras
- No mínimo, um produto;
- Quantidade mínima de produtos é 1.
- Produto deve estar ativo e com estoque igual o maior do que o pedido pelo usuário
- O usuário deve passar um endereço para a compra
---
- [ ] O usuário deve poder pedir serviços
--- 
- [ ] O usuário deve poder avaliar um produto
--- 
- [ ] O usuário deve poder avaliar um serviço
---
- [ ] O usuário deve poder denunciar um produto
---
- [ ] O usuário deve poder denunciar um serviço
---
- [ ] O usuário deve poder cancelar uma compra não concluída
---
- [ ] O usuário deve poder cancelar um serviço não concluído

## Commercial User

### Ações
- [ ] O usuário comercial pode postar produtos.

- Ele deve conter:
- Valor
- Título
- Descrição
- Imagem
---
- [ ] O usuário comercial pode modificar seus produtos.
---
- [ ] O usuário comercial pode desativar seus produtos.
---
- [ ] O usuário comercial pode deletar seus produtos.
---
- [ ] O usuário comercial pode criar serviços.
- Dentre os dados requeridos/opcionais:
- Título
- Descrição
- Opções daquele serviço (serviço comum, premium etc)
Dentro das opções, ele deve enviar as seguintes informações:
- Título
- Descrição
- Preço
---
- [ ] O usuário comercial pode modificar seus serviços.
---
- [ ] O usuário comercial pode desativar seus serviços.
---
- [ ] O usuário comercial pode apagar seus serviços.
---
# Não Casos de Uso

## Compras

### Comportamentos

- [ ] A compra não pode mudar de valor após um ou mais dos produtos mudarem de valor após ela ter sido realizada.