# Como criar as "pages" em seu projeto Ionic

Vamos usar o exemplo de criação de duas paginas: `music-details` e `music`:

### 1. **Abra o terminal no diretório do projeto**
Certifique-se de estar no diretório raiz do seu projeto Ionic. Se não estiver, navegue até ele:

```bash
cd myApp  # Substitua "myApp" pelo nome do seu projeto
```

### 2. **Criar a página `music`**
Para criar a página `music`, use o seguinte comando:

```bash
ionic generate page music
```

```bash
ionic g page pages/music # Você também pode usar desta forma, adicionando diretório e simplificando o comando
```

Isso criará automaticamente uma pasta chamada `music` dentro do diretório `src/app/`, com os seguintes arquivos:

- `music.page.html`: Arquivo HTML da página.
- `music.page.scss`: Estilos específicos da página.
- `music.page.ts`: Lógica da página.
- `music-routing.module.ts`: Configurações de roteamento para essa página.

### 3. **Criar a página `music-details`**
Agora, crie a página `music-details` com o mesmo comando:

```bash
ionic g page pages/music-details
```

Assim como a página `music`, a pasta `music-details` será criada em `src/app/pages` com os mesmos tipos de arquivos.

### 4. **Verificar as páginas criadas**
As páginas `music` e `music-details` foram adicionadas ao projeto. Você pode abrir seus arquivos na estrutura de diretórios `src/app/` e começar a personalizá-los.

### 5. **Configurar o roteamento**
O roteamento é configurado automaticamente, mas você pode verificar ou editar as rotas no arquivo `src/app/app-routing.module.ts`. Ele deve ter algo assim:

```typescript
const routes: Routes = [
  {
    path: 'music',
    loadChildren: () => import('./music/music.module').then(m => m.MusicPageModule)
  },
  {
    path: 'music-details',
    loadChildren: () => import('./music-details/music-details.module').then(m => m.MusicDetailsPageModule)
  }
];
```

Essas rotas permitem acessar as páginas `music` e `music-details` ao navegar para `/music` e `/music-details` no navegador ou no aplicativo.

Agora você já criou as páginas do seu projeto Ionic!