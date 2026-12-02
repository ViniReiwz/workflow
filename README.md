# Workflow

A biblioteca Workflow facilita o gerenciamento de fluxos de trabalho em aplicações. Ela permite criar, exibir e gerenciar definições de workflow, transições, estados, formulários associados e outras funcionalidades relacionadas.

## Features

- Gerenciamento completo de workflows com definições e istâncias armazenadas em banco de dados;
- Integração com Laravel 11 em diante;
- Representação visual de workflows.

## Instalação
### Requisitos prévios

- Pacote graphviz para gerar a representação visal do workflow: `apt install graphviz`

### 1. **Instale a biblioteca pelo Composer**

Execute o comando abaixo para instalar o pacote:

```bash
composer require uspdev/workflow
```

### 2. **Publicação de configurações e migrations**

Execute os seguintes comandos para publicar as configurações e as migrations da biblioteca:

```bash
php artisan vendor:publish --provider="Uspdev\Workflow\WorkflowServiceProvider" --tag=workflow-config
php artisan vendor:publish --provider="Uspdev\Workflow\WorkflowServiceProvider" --tag=workflow-migrations

php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider" --tag="activitylog-migrations"

php artisan vendor:publish --tag=forms-migrations
php artisan vendor:publish --tag=forms-config

```

### 3. **Rodando as migrations**

Após a publicação, execute o comando de migração para criar as tabelas necessárias:

```bash
php artisan migrate
```
---

## Configuração

A biblioteca pode ser configurada editando o arquivo `config/uspdev-workflow.php`.

## Uso

### Workflow Definitions

Uma definição de workflow é a definição estruturada de um fluxo de trabalho que contém locais,a ções e papéis atribuídos para cacda usuário. É a base para o funcionamento do sistema de workflow e necessária para realizar quaisquer tarefas dentro dele.

#### 1. **Criando uma nova definição de workflow**

Crie uma nova definição de workflow, sendo esta formatada como um .json válido.  
A biblioteca pressupõe que o usuário deve conhecer bem a definição (ou, ao menos, seu nome) para que a partir deste possa executar as operações.

As definições possuem campos bem definidos e especificados, cada um com seu papel e funcionalidades distintas.

- `name` => Nome da definição, que, a grosso modo, é responsável por identificá-la dentre as demais (**obrigatorio**);
- `label` => Nome da definição a ser exibido;
- `descritpion` => Descrição textual do workflow e o que ele representa (opcional);
- `initial_places (array)` (**obrigatorio**) => Lugares iniciais do fluxo de trabalho
- `roles` (**obrigatorio**) => Campo contendo a definição de cada uma das roles (papéis) próprios do workflow;
- `places` (**obrigatorio**) => Campo contendo a definição de cada um dos places do workflow;
- `transitions` (**obrigatorio**) => Campo contendo a definição de cada uma das transições (ações) que podem ser feitas no fluxo de trabalho.

> Para maiores detalhes de cada campo, veja a [definição de workflow em detalhes](./docs/definicao_workflow_definition.md)

A criação de uma definição é feita através da interface de admnistrador proveniente da biblioteca (canto superior direito).  
Desta forma, basta seguir a rota `Workflows` &rarr; `Nova Definição`. A página exibida conterá os campos `Nome`, `Descrição` e `Definição`.  
Preencha o Nome e a descrição com os valores correspondentes a `name` e `description` (caso houver este último), e copiar seu .json da definição na área de `Definição`, enviar e pronto ! Sua definição de workflow já está persistida e pronta para ser utilizada.

#### 2. **Exibindo uma definição de workflows**

Ao clicar no nome de uma definição existente, na tela inicial da página de admin do workflow, o usuário é redirecionado para uma visualização da definição refereida. Nesta aba, são exibidos:

- Todas as roles da definição (e usuários atribuídos à ela);
- .json da definição;
- Grafo da definição, sinalizando os places, e transitions (places iniciais são vértices azuis, e os demais são brancos). As arestas indicam o sentido das transições de um place à outro.

#### 3. **Editando uma definição de workflow**

É possível, através da interface de admin, editar uma definição existente. É importante ressaltar que, ao editar uma definição, o usuário não sobrescreve os dados da antiga definição no banco de dados, mas sim, persiste uma **nova versão** da definição.

Por exemplo, suponha a existência de uma definição de nome `workflow_teste`. Na página de admnistrador, seu registro constará como:

|Nome|Versão|...|
|----|------|---|
|workflow_teste|1|...|  
Ao editar esta definição e salvar, ao olhar as definições existentes, deve-se enxergar:
|Nome|Versão|...|
|----|------|---|
|workflow_teste|1|...|
|workflow_teste|2|...|  

#### 4. **Estados de uma definição**

Uma definição de workflow pode estar em apenas um dos seguintes estados:

- **Publicada**: A definição está ativa;
- **Draft**: A definição está em "desenvolvimento";
- **Arquivada**: A definição já não pode mais ser utilizada.

Toda definição, quando criada, é posta no estado de `Draft`. O usuário pode manuelmente publicá-la, tornando seu estao `Publicada` através do botão ao lado do registro da definição na página de admnistrador.  

> Ainda não há maneiras de arquivar uma definição, trabalhando nisso

Apenas **uma única** versão da mesma definição pode estar `Publicada` por vez.

#### 5. **Carregando uma definição**

Quando necessário carregar uma definição dentro do código, pode-se utilizar

```php
Workflow::loadDefinition($definitionName, $version);
```
Esta função retorna um objeto da definição de workflow, por seu nome e sua versão.
> Se `$version` for `null` ou não especificado, retorna a definição daquele grupo que está `publicada`

#### 6. **Apagando uma definição de workflow**

Através da interface de admnistrador, clique no botão `Remover` na aba de ações no registro da definição referida.

Só podem ser removidas:
- Definições em `Draft`;
- Definições **Arquivadas** que **não possuem nenhum [objeto de workflow](#workflow-objects) persistido**
--- 

#### 7. **Gerando o backup de uma definição**

Através da interface de admnistrador, na aba `Backups`, é possível gerar backups para todas as definições de workflow persistidas no sistema atualmente.  
Da mesma forma, na aba de backups, é possível listar todos os backups existentes de uma definição, e restaurá-los ao clicar em `Restaurar` no registro do backup desejado.

### Workflow Objects

## Contributing

Contributions are welcome! Please follow these steps to contribute:

Fork the repository.
Create a new branch (git checkout -b feature/YourFeature).
Make your changes and commit them (git commit -m 'Add some feature').
Push to the branch (git push origin feature/YourFeature).
Create a new Pull Request.

## License

This package is licensed under the MIT License. See the LICENSE file for details.