### 1. **Criar um repositório no GitHub**
Primeiro, crie um repositório no GitHub onde seu projeto será armazenado.

- Clique em **"New repository"**.

### 2. **Adicionar os arquivos ao repositório Git**
Dentro do projeto criado. Adicione todos os arquivos do projeto ao controle de versão.

```bash
git add .
```

### 3. **Fazer o commit dos arquivos**
O Ionic automaticamente faz o commit para você com a mensagem "Initial Commit", mas caso queira mudar, use o seguinte comando:  

```bash
git commit --amend -m "Primeiro commit do projeto Ionic"
```

### 4. **Vincular o repositório local ao repositório no GitHub**

No terminal, rode o seguinte comando para adicionar o repositório remoto:

```bash
git remote add origin https://github.com/usuario/myApp.git
```

Copie o link HTTPS ou SSH do repositório que você criou no GitHub. Ele estará disponível na página do repositório, logo após a criação.

Substitua `https://github.com/usuario/myApp.git` pelo URL do seu repositório GitHub.

### 5. **Troque sua branch "master" para "main"**

```bash
git branch -M main
```

### 6. **Enviar os arquivos para o GitHub**
Agora você pode enviar seus arquivos locais para o repositório remoto no GitHub.

```bash
git push -u origin main
```