CT-PE-01 - Login de Usuário

Técnica Utilizada

Partição de Equivalência

Partições

P1 - Credenciais inválidas
Resultado esperado: Login negado

P2 - Credenciais válidas
Resultado esperado: Login realizado

Casos de Teste

CT01

Email: [[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)

Senha: senhaErrada

Resultado esperado:

Credenciais inválidas

CT02

Email: [[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)

Senha: 123456

Resultado esperado:

Login realizado com sucesso