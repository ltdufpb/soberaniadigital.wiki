# Introdução ao Git

Esta é uma documentação introdutória sobre os comandos e conceitos básicos do Git, um sistema de controle de versão distribuído.

## Funções Básicas do Git

#### Clonar repositório remoto
* **Comando:** `git clone URL`
* **Descrição:** Cria uma cópia local de um repositório remoto para começar a trabalhar.
* **Exemplo de uso:** `git clone https://github.com/usuario/meu-projeto.git`

---

#### Adicionar arquivos à área de preparo (Staging Area)
* **Comando:** `git add .`
* **Descrição:** Inclui arquivos que sofreram alteração na área de *staging* para serem posteriormente commitados.
* **Exemplo de uso:** `git add .` (Adiciona todos os arquivos modificados) ou `git add index.html` (Adiciona um arquivo específico).

---

#### Salvar alterações no repositório
* **Comando:** `git commit -m "mensagem"`
* **Descrição:** Confirma as alterações realizadas, registrando-as no histórico local com uma mensagem explicativa.
* **Exemplo de uso:** `git commit -m "Corrige bug na página de login"`

---

## Gerenciamento de Branches

#### Listar, criar ou remover branches
* **Comando:** `git branch <nome_da_branch>` (para criar)
* **Descrição:** Administra ramificações (branches) para organizar diferentes linhas de desenvolvimento.
* **Exemplo de uso:** `git branch feature-pagamento` (Cria a nova branch) ou `git branch -d feature-pagamento` (Deleta a branch).

---

#### Mudar de branch ou criar nova branch
* **Comando:** `git checkout <nome_da_branch>`
* **Descrição:** Alterna entre branches existentes. Use `git checkout -b <novo_nome>` para criar e já alternar para uma nova branch.
* **Exemplo de uso:** `git checkout feature-pagamento` (Muda para a branch) ou `git checkout -b feature-nova` (Cria e muda para a "feature-nova").

---

## Integração, Compartilhamento e Sincronização

#### Unir alterações (merge)
* **Comando:** `git merge <branch>`
* **Descrição:** Combina o histórico de múltiplas branches (ex: traz as alterações da `<branch>` para a branch atual), criando um *commit de merge*.
* **Exemplo de uso:** Estando na branch `main`, execute `git merge feature-pagamento` para trazer as mudanças da "feature-pagamento" para a "main".

---

#### Baixar e mesclar alterações de repositório remoto
* **Comando:** `git pull origin <branch>`
* **Descrição:** Sincroniza atualizações do repositório remoto (baixando-as) com o seu repositório local (mesclando-as).
* **Exemplo de uso:** `git pull origin main` (Atualiza sua branch "main" local com a versão do servidor remoto "origin").

---

#### Subir commits locais para o remoto
* **Comando:** `git push origin <branch>`
* **Descrição:** Envia as alterações (commits) locais para atualizar o repositório remoto.
* **Exemplo de uso:** `git push origin feature-pagamento` (Envia sua "feature-pagamento" local para o repositório remoto).

---

## Recuperação e Desfazer Operações

#### Desfazer alterações commitadas
* **Comando:** `git reset <commit_hash>`
* **Descrição:** Reverte o histórico para um commit anterior, desfazendo modificações posteriores (cuidado ao usar `--hard`).
* **Exemplo de uso:** `git reset --hard HEAD~1` (Remove permanentemente o último commit e suas alterações *do seu repositório local*).

---

#### Desfazer um commit específico
* **Comando:** `git revert <commit_hash>`
* **Descrição:** Cria um *novo commit* que reverte as alterações do commit escolhido, mantendo o restante do histórico intacto.
* **Exemplo de uso:** `git revert 0a1b2c3d` (Cria um novo commit que desfaz o que foi feito no commit "0a1b2c3d").

---

## Merge vs Rebase

#### `git merge`
Combina ramificações mantendo o histórico original. Ele cria *commits de merge* explícitos para unir as linhas de desenvolvimento. O histórico pode ficar mais complexo visualmente, mas preserva o contexto exato de quando as ramificações foram unidas.
* **Exemplo de cenário:** Você está na `main` e quer integrar o trabalho da `feature-login`. Você usa `git merge feature-login`. Isso cria um novo "commit de merge" (ex: "Merge branch 'feature-login' into 'main'"), unindo os históricos.

#### `git rebase`
Reaplica os commits de uma branch sobre outra. Ele "move" a branch para o topo da branch base, criando um histórico linear e mais limpo. Este processo reescreve o histórico (altera os hashes dos commits), por isso deve ser usado com cautela em branches compartilhados.
* **Exemplo de cenário:** Você está na `feature-login` e a `main` foi atualizada por outros desenvolvedores. Você usa `git rebase main` (enquanto está na "feature-login"). O Git "move" seus commits da "feature-login" para o topo da `main` atualizada, deixando o histórico linear, como se você tivesse começado seu trabalho a partir da `main` mais recente.

### Slides com apresentação simples do conteúdo
[Git-Slides.pdf](https://github.com/user-attachments/files/23242599/Git.1.pdf)
