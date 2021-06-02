# Rotas API - Jornada

Rota | Método | Descrição
---------|----------|----------
/api/jornada/marcar_ponto/{idPessoa} | POST | Marca um novo ponto na Jornada da Pessoa por ID da Pessoa
/api/jornada/ | POST | Cria uma nova jornada no sistema
/api/jornada/{idJornada} | GET | Busca uma jornada por ID da Jornada
/api/jornada/{idJornada} | PUT | Atualiza uma jornada por ID da Jornada
/api/jornada/{idJornada} | DELETE | Deleta uma jornada por ID da Jornada
/api/jornada/dia/{idPessoa} | GET | Busca a jornada do dia atual da pessoa por ID da Pessoa
/api/jornadas/todas/{idPessoa} | GET | Busca todas as jornadas da pessoa por ID da Pessoa
/api/jornadas/periodo/{idPessoa} | GET | Busca todas as jornadas da pessoa por ID da Pessoa entre períodos de tempo
/api/jornadas/periodo/trabalhado/{idPessoa} | GET | Retorna os minutos trabalhados da pessoa por ID da Pessoa entre períodos de tempo

# Rotas API - Turno

Rota | Método | Descrição
---------|----------|----------
/api/turno/ | POST | Cria uma nova jornada no sistema
/api/turno/{idTurno} | GET | Busca um turno por ID do Turno
/api/turno/{idTurno} | PUT | Atualiza um turno por ID do Turno
/api/turno/{idTurno} | DELETE | Deleta um turno por ID do Turno
/api/turnos/ | GET | Busca todos os turnos registrados no sistema
/api/turno/pessoas/{idTurno} | GET | Busca todas as pessoas registradas no turno com ID do Turno
/api/turno/pessoa/{idPessoa} | GET | Retorna o turno ao qual a pessoa pertence por ID da Pessoa
/api/turno/pessoas_add/{idTurno} | PUT | Adiciona uma lista de pessoas no turno com ID do Turno
/api/turno/pessoas_remove/{idTurno} | PUT | Remove uma lista de pessoas no turno com ID do Turno

# Rotas API - Ponto

Rota | Método | Descrição
---------|----------|----------
/api/ponto/ | POST | Cria um novo ponto no sistema
/api/ponto/{idPonto} | GET | Busca um ponto por ID do Ponto
/api/ponto/{idPonto} | PUT | Atualiza um ponto por ID do Ponto
/api/ponto/{idPonto} | DELETE | Deleta um ponto por ID do Ponto
/api/pontos/ | GET | Busca todos os pontos registrados no sistema