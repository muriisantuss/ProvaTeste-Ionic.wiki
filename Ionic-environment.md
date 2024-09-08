Claro! Aqui está o passo a passo atualizado para criar um projeto **Ionic Angular**:

### 1. **Instalar Node.js**
O Ionic depende do Node.js para funcionar. Certifique-se de que ele esteja instalado em sua máquina.

- Faça o download do [Node.js](https://nodejs.org) e instale-o (recomenda-se a versão LTS).

### 2. **Instalar o Ionic CLI**
Após instalar o Node.js, você pode usar o npm (gerenciador de pacotes do Node.js) para instalar o Ionic CLI (interface de linha de comando).

```bash
npm install -g @ionic/cli
```

Este comando instalará o Ionic CLI globalmente em seu sistema.

### 3. **Criar um novo projeto Ionic com Angular**
Agora que o Ionic CLI está instalado, você pode criar um novo projeto Ionic Angular (Angular é o framework padrão do Ionic).

```bash
ionic start myApp blank --type=angular
```

Neste comando:
- `myApp` é o nome do seu projeto. Você pode substituí-lo por qualquer nome.
- `blank` é o tipo de template. O Ionic oferece templates como `tabs` (abas de navegação), `sidemenu` (menu lateral), e `blank` (um projeto vazio para começar do zero).
- O `--type=angular` especifica que você deseja criar o projeto com o framework Angular.

### 4. **Navegar até o diretório do projeto**
Após criar o projeto, vá para o diretório do projeto recém-criado.

```bash
cd myApp
```

### 5. **Executar o projeto no navegador**
Para testar o projeto em um navegador localmente, você pode usar o comando:

```bash
ionic serve
```

Isso abrirá o aplicativo no navegador e qualquer mudança feita será automaticamente atualizada.