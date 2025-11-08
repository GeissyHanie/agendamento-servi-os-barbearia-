1. Funcionalidade: Registro de Usuário
User Story:
Como um cliente,
eu quero me registrar no sistema,
para que eu possa realizar agendamentos de serviços na barbearia.
Regras de Negócio:
•	Não pode haver duplicidade de usuário (e-mail ou telefone já cadastrados).
•	Todos os campos obrigatórios (nome, telefone, e-mail, senha) devem ser preenchidos.
•	A senha deve conter no mínimo 8 caracteres, incluindo letras e números.
________________________________________
2. Funcionalidade: Login de Usuário
User Story:
Como um usuário cadastrado,
eu quero fazer login no sistema,
para que eu possa acessar minha conta e gerenciar meus agendamentos.
Regras de Negócio:
•	O sistema deve validar o e-mail e a senha informados.
•	O sistema deve manter o usuário logado por até 30 minutos de inatividade.
________________________________________
3. Funcionalidade: Agendamento de Serviços para Clientes
User Story:
Como um cliente autenticado,
eu quero agendar um serviço informando data e horário disponíveis,
para que eu possa garantir meu atendimento na barbearia de forma prática e rápida.
Regras de Negócio:
•	O sistema deve exibir apenas horários disponíveis para agendamento.
•	Não deve ser possível agendar dois serviços no mesmo horário.
•	O sistema deve impedir agendamentos fora do horário de funcionamento da barbearia.
•	Após o horário do serviço, o agendamento deve ser automaticamente marcado como “concluído”.
________________________________________
4. Funcionalidade: Listagem de Agendamentos
User Story:
Como um cliente autenticado,
eu quero visualizar a lista dos meus agendamentos,
para que eu possa acompanhar meus horários marcados e o histórico de atendimentos.
Regras de Negócio:
•	O sistema deve exibir todos os agendamentos futuros e passados do cliente.
•	Os agendamentos devem ser ordenados por data e hora.
•	O cliente deve conseguir visualizar o status de cada agendamento (agendado, concluído ou cancelado).
•	Apenas o próprio cliente pode visualizar seus agendamentos.
•	O sistema deve atualizar automaticamente a lista após qualquer alteração (novo agendamento, cancelamento ou conclusão).
