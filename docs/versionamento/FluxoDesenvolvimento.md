# 📖 Fluxo de Desenvolvimento – Projeto

Este documento define como a equipe vai trabalhar com Git, branches e commits durante o desenvolvimento.
O objetivo é padronizar nosso fluxo para que todos consigam contribuir sem conflitos e manter o histórico limpo e rastreável.

## Parte 1 – Início do Desenvolvimento

1. Entrar na branch ```develop``` e atualizar o ambiente local

    ```
    git checkout develop
    git pull --rebase
    ```

2. Criar uma branch para a sua atividade
    - O nome da branch será somente o ID da issue do Jira.
    - Formato:
    ```
    git checkout -b TF-<id>
    ```

3. Trabalhar normalmente na sua branch, fazendo alterações no código referentes à atividade.

## Parte 2 – Finalização da Atividade

1. Verificar arquivos modificados   
    ```
    git status
    ```

2. Adicionar as alterações
    ```
    git add .
    ```
    (ou adicionar arquivos específicos se necessário)

3. Criar o commit seguindo o padrão
    ```
    TF-<id> <tipo>: <descrição>
    ```
    Arquivo de [Tipos de commits](TiposCommits.md) para consultar

4. Enviar a branch para o repositório
    ```
    git push origin TF-2
    ```

5. Abrir Pull Request (PR) para ```develop```
    - A branch criada (TF-2) deve ser mergeada na develop.
    - Nenhum código deve ir direto para main.

## Parte 3 – Hotfixes (correções urgentes em produção)
Hotfixes servem para corrigir problemas graves diretamente na main.

1. Criar uma branch hotfix a partir da main:
    ```
    git checkout main
    git pull --rebase
    git checkout -b TF-<id>
    ```
2. Realizar as alterações necessárias
3. Commitar usando o mesmo padrão:
    ```
    TF-<id> hitfix: <descrição>
    ```

4. Enviar a branch:
    ```
    git push origin TF-<id>
    ```

5. Criar Pull Request para main e também para develop
    - Isso garante que a correção esteja em produção e integrada no fluxo de desenvolvimento.