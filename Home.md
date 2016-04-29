# Manual do colaborador

A documentação a seguir é destinada ao programador que queira colaborar com o projeto. Nesse espaço será descrito a metodologia utilizada para que novos colaboradores possam nos ajudar.

## Repositórios

Toda plataforma da #Rede está pública em repositórios hospedados no github e as alterações serão realizadas a partir do repositório. A estratégia é que nenhuma intervenção manual seja feita para publicação das alterações seja feita.

Implantamos um sistema de [Integração Contínua](http://ci.redesustentabilidade.org.br/) baseado no [drone.io](drone.io). Ele é responsável por executar os testes automatizados e atualizar o código do servidor de produção.

## Tarefas

As tarefas são organizadas a partir do próprio github e sua função de "issues". Em cada repositório é listado todas as tarefas relacionadas aquele módulo do repositório.

## Servidores

Existem 2 servidores atualmente, um para testes e outro para produção, ambos tem a mesma configuração e devem repetir o mesmo processo do ambiente de produção afim de evitar testes equivocados por conta de configuração ou ambiente diferente.

Para publicação no servidor de testes é necessário subir as alterações para o branch "develop".

## Proposta de alteração

As alterações precisam ser revisavas e atualmente utilizamos o sistema de "pull request" proporcionado pelo github. Com isso podemos ter certeza de que as alterações não impactarão no sistema como um todo.