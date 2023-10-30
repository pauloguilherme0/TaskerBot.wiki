## Passo 1 - Nome da Branch

### Padrão:
```plaintext
<id-da-sua-tarefa>/<super-resumo-da-feature>
```

### Exemplo:
```plaintext
git checkout -b TL-100/create-post-api
```

> Isso é um exemplo de quando seu GitHub está integrado com o JIRA.

## Passo 2 - Utilizar Padrões de Commit

- `feat`: Um novo recurso para a aplicação, e não precisa ser algo grande, mas apenas algo que não existia antes e que a pessoa final irá acessar.
- `fix`: Correções de bugs
- `docs`: Alterações em arquivos relacionados à documentações
- `style`: Alterações de estilização, formatação etc
- `refactor`: Um codigo de refatoração, ou seja, que foi alterado, que tem uma mudança transparente para o usuário final, porém uma mudança real para a aplicação
- `perf`: Alterações relacionadas à performance
- `test`: Criação ou modificação de testes
- `chore`: Alterações em arquivos de configuração, build, distribuição, CI, ou qualquer outra coisa que não envolva diretamente o código da aplicação para o usuário final

### Exemplo
```plaintext
feat(posts): creating hook to integrate with posts API
```
```plaintext
test: add missing tests for posts hook
```

> Vale lembrar que o "escopo" é opcional.

## Passo 3 - Padrão de Título na Pull Request

### Padrão:
```plaintext
[<id-da-sua-tarefa>] tipo(escopo): descriçao
```

### Exemplo:
```plaintext
[TL-100] feat(posts): creating hook to integrate with posts API
```

> Com esse título já da para ter uma ideia do que rolou por cima e também acesso fácil ao identificador da tarefa, onde possívelmente terá mais detalhes sobre aquele recurso.

## Passo 4 - Fazer Uma Boa Descrição na Pull Request

```plaintext
### Type of change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Chore (documentation, packages, or tests updates, nothing that affect the final user directly)
- [ ] Release (new version of the application - only for production)

### Description

...

### Screenshots

...

### Tasks

- task-id or N/A

### Checklist

- [ ] My changes have less than or equal 400 lines
- [ ] I have performed a self-review of my own code
- [ ] The existing tests and linter pass locally with my changes
- [ ] I have commented my code in hard-to-understand areas (if applicable)
- [ ] I have created tests for my fix or feature (if applicable)

### Dependencies

This pull request has a dependency on the following others:

- link-to-depency PR or N/A
```

Explicando:

* **Item 1**: Tipo da alteração, se é bug fix, feature, chore ou uma release (para o caso de fazer releases com alguma branch que não é a "main")
* **Item 2**: Descrição com mais detalhes, principalmente se esse recurso altera pontos fundamentais do sistema. Pontos esses que nós precisaremos lembrar no futuro, uma vez que não podemos confiar em nossas memórias
* **Item 3**: Se for possível e fizer sentido, capturas de telas que explicam melhor o recurso
* **Item 4**: Os links para as tarefas na aplicação que gerencia as estórias e tarefas
* **Item 5**: Checklist básico para subir uma PR:
    * Menos de 400 linhas
    * Revisão no próprio código antes de abrir PR
    * Todos os testes existentes passaram
    * Comentários em lugares necessários foram escritos
    * Criação de testes para o novo recurso

> _Eu sei, nem sempre vai dar pra seguir certinho, mas é bom ter um alvo né?_

* **Item 6**: Outras pull requests que são dependentes, por exemplo: alguma pull request com uma API do backend que é necessária estar entregue antes de subir uma tela no frontend.
Lembrando que para adicionar padrões de template na pull request você pode utilizar essa forma: criar uma pasta .github na raiz do seu projeto e dentro um arquivo chamado pull_request_template.md com o template acima. Automaticamente o GitHub vai entender isso e abrir as pull requests com esse template.

## Dicas Bônus - Assignees, Labels e Multiplos Commits

Em uma pull request procure preencher outros dois campos (exemplos usando o GitHub):

- **Assignees**: As pessoas que trabalharam naquele recurso, porque em caso de problemas, é fácil achar quem tem mais contexto no time.
- **Labels**: Uma ou mais labels que fazem sentido para aquele recurso (eu gosto de bastante informação, pra mim quanto mais melhor)

Por último, crie múltiplos commits para suas alterações. Procure não alterar uma feature inteira e jogar um número enorme de arquivos (salvo exceções) em um único commit. Assim fica mais fácil também de entender o que rolou no processo de desenvolvimento daquele recurso.     
 
## Referências

**Autor**: Gustavo Sales

**Fonte**: https://www.tabnews.com.br/guscsales/uma-maneira-de-organizar-suas-branches-commits-e-pull-requests