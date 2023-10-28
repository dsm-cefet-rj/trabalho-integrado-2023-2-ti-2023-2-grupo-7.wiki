* # Plano de comunicação
* ## Matriz de comunicação

<html>
<body>
<!--StartFragment-->

Tipo de comunicação | Propósito | Frequência | Método de comunicação | Participantes | Entregável
-- | -- | -- | -- | -- | --
Reunião de Equipe de Gerência de Projetos de TI | Para dividir tarefas, discutir e resolver problemas. | Semanalmente | Reunião presencial no CEFET. | Gestores de projeto | Relatório de progresso nas tarefas.
Reunião da Equipe de PSW | Para dividir tarefas, discutir e resolver problemas. | Semanalmente | Grupo no WhatsApp | Desenvolvedores | Relatório de progresso.
Reuniões entre a equipe de Gerência e os Desenvolvedores | Para acompanhar o progresso, discutir e resolver problemas. | Semanalmente | Reunião on-line assíncrona via Microsoft Teams. | Gestores de projeto e desenvolvedores | Relatório de progresso.<br>Atualização do registro de risco.<br>Atas de reunião.
Revisão de Entregável | Mostrar ao professor da disciplina o progresso dos gestores de projeto. | Semanalmente | Reunião presencial | Gestores de projeto e professor da disciplina | Relatório de status.<br>Revisão do projeto.
Manutenção de Tarefas | Consultas de informação entre os gestores e redivisão de tarefas baseadas em imprevistos pessoais. | Sempre que necessário | Grupo no WhatsApp | Gestores de projeto | Nenhum

<!--EndFragment-->
</body>
</html>

* ## Regras básicas de comunicação

As seguintes regras básicas serão aplicadas durante todo o ciclo de vida do projeto: 

* Todos os membros da equipe tratarão uns aos outros com respeito e sempre fornecerão informações precisas e verdadeiras. 
* Caso um problema exija escalonamento, os caminhos de escalonamento estabelecidos deverão ser seguidos. 
* Todos os membros da equipe devem possuir cadastro na plataforma Microsoft Teams 
* As reuniões de equipes ocorrerão por mensagens na plataforma de modo assíncrono. São recomendadas mensagens objetivas e curtas. 
* As reuniões assíncronas devem ter a participação de todos os desenvolvedores, sendo 24 horas o tempo máximo tolerado do começo da reunião para resposta de seus integrantes. 
* Todas as entregas conterão apenas as informações necessárias para uma gestão eficiente do projeto; a repetição de informações deve ser evitada. 
* Caso um membro não consiga participar de uma reunião, deverá anunciar a razão de sua ausência na reunião seguinte.  
* Todos os registros das comunicações serão nos sistemas de repositório usados. 

* ## Caminhos de escalada

<html>
<body>
<!--StartFragment-->

Nível de escalonamento | Quem deve escalar | Tipo de problemas | A quem
-- | -- | -- | --
Inicial | Desenvolvedores | Questões que afetam o progresso do projeto com impacto no custo, prazos, escopo, risco e qualidade. | Gestores de projeto
Gerenciamento | Gestores de projeto | Casos relacionados a falta de comunicação com a equipe, ou à solicitação de aumento do prazo e similares. | Professor da disciplina

<!--EndFragment-->
</body>
</html>

* ## Sistemas e ferramentas

Sistema/Ferramenta | Propósito | Modo de uso
-- | -- | --
WhatsApp | Consultar informações e comunicar imprevistos. | Vincular aplicativo ou website ao número de telefone.
Microsoft Teams | Realização de reuniões de equipe | Login e senha.
GitHub Wiki | Armazenamento dos entregáveis | Acesso on-line direto para leitura. Escrita restrita aos gestores de projeto

* ## Relatórios e documentos

Nome | Propósito | Preparado pelos | Frequência | Distribuido para
-- | -- | -- | -- | --
Relatório de status | Atualização sobre o status atual do projeto | Gestores de projeto | Semanalmente | Equipe do projeto
Registro de problemas | Acompanhar os problemas e possíveis resoluções | Gestores de projeto | Semanalmente | Equipe do projeto
Registro de progresso | Atualização das atividades feitas pelos desenvolvedores | Gestores de projeto | Semanalmente | Equipe do projeto
Atas de reunião | Resumo da reunião realizada | Gestores de projeto | Semanalmente | Equipe do projeto

* ## Lista de distribuição

* Professor da disciplina
* Gestores de projeto
* Desenvolvedores


* # Planejamento dos riscos

<html>
<body>
<!--StartFragment-->

Id do risco | Nome do risco | Causas | Consequências | Impacto no calendário | Impacto de custo | Probabilidade de ocorrência (PO) | Impacto<br>(1-100) | Risk Score<br>(PO * Impacto) | Estratégia | Ação de resposta
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
R01 | Entrega com falha na experiência de usuário | Design não inuitivo, falhas de usabilidade, desempenho ruim | Perda de Clientes | 2-3 semanas | R$3.000,00-R$4.500,00 | 40% | 50 | 20 | Prevenir | Realizar testes de usabilidade, implementar melhorias com base no feedback dos usuários e dos stakeholders
R02 | Indisponibilidade do site | Falhas de servidor, erros de configuração | Perda de vendas | 2 semanas | R$3.000,00 | 10% | 100 | 10 | Mitigar | Implementar redundância dos servidores, aplicar plano de recuperação
R03 | Entrega com falhas no sistema de pagamento | Integração inadequada com sistemas de pagamento, falhas de software | Perda de vendas, falha em compras | 2 semanas | R$3.000,00 | 20% | 100 | 20 | Prevenir | Reforçar testes de integração, monitorar transações
R04 | Entrega com falhas no sistema de entrega, retorno e rastreio | Bugs no software, falhas de integração, erros durante o retorno | Atrasos na entrega, insatisfação do cliente | 2 semanas | R$3.000,00 | 30% | 80 | 24 | Mitigar | Reforçar testes de integração, corrigir bugs
R05 | Entregas fora dos prazos | 1- Entregas dos desenvolvedores sendo realizadas fora dos prazos estipulados<br>2-Baixa comunicação entre desenvolvedores e gestores de projeto | Possíveis atrasos na entrega final do sistema | 2-5 semanas | R$3.000,00-R$7.500,00 | 50% | 90 | 45 | Prevenir | Aumentar as reuniões semanais entre gestores de projeto e desenvolvedores, para que seja possível acompanhar o desenvolvimento do projeto de modo mais frequente e detalhado
R06 | Desenvolvedores insuficientes | Menos de 2 desenvolvedores atuando no projeto | Cancelamento do projeto por critério de desenvolvedores insuficientes | Cancelamento | Não se aplica | 5% | 100 | 5 | Aceitar | Nenhuma

<!--EndFragment-->
</body>
</html>

* ## Métricas usadas quanto ao Risk Score
  * Risk Score <= 15: Provavelmente não irá acontecer
  * Risk Score <= 35: Chances moderadamente baixas de acontecer
  * Risk Score <= 70: Chances moderadamente altas de acontecer
  * Risk Score > 70: Provavelmente irá acontecer


* ### Alterações após o CR03

Id do risco | Nome do risco | Causas | Consequências | Impacto no calendário | Impacto de custo | Probabilidade de ocorrência (PO) | Impacto<br>(1-100) | Risk Score<br>(PO * Impacto) | Estratégia | Ação de resposta
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
R01 | Entrega com falha na experiência de usuário | Design não inuitivo, falhas de usabilidade, desempenho ruim | Perda de Clientes | 2-3 semanas | R$3.000,00-R$4.500,00 | 40% | 50 | 20 | Prevenir | Realizar testes de usabilidade, implementar melhorias com base no feedback dos usuários e dos stakeholders
R02 | Entrega com falhas no sistema de pagamento | Integração inadequada com sistemas de pagamento, falhas de software | Perda de vendas, falha em compras | 2 semanas | R$3.000,00 | 20% | 100 | 20 | Prevenir | Reforçar testes de integração, monitorar transações
R03 | Entrega com falhas no sistema de entrega, retorno e rastreio | Bugs no software, falhas de integração, erros durante o retorno | Atrasos na entrega, insatisfação do cliente | 2 semanas | R$3.000,00 | 30% | 80 | 24 | Mitigar | Reforçar testes de integração, corrigir bugs
R04 | Entregas fora dos prazos | 1- Entregas dos desenvolvedores sendo realizadas fora dos prazos estipulados<br>2-Baixa comunicação entre desenvolvedores e gestores de projeto | Possíveis atrasos na entrega final do sistema | 2-5 semanas | R$3.000,00-R$7.500,00 | 50% | 90 | 45 | Prevenir | Aumentar as reuniões semanais entre gestores de projeto e desenvolvedores, para que seja possível acompanhar o desenvolvimento do projeto de modo mais frequente e detalhado
R05 | Desenvolvedores insuficientes | Menos de 2 desenvolvedores atuando no projeto | Cancelamento do projeto por critério de desenvolvedores insuficientes | Cancelamento | Não se aplica | 5% | 100 | 5 | Aceitar | Nenhuma

* **Reserva gerencial**: R$7.050,00