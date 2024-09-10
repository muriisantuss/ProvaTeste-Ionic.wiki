### 1. **Criar o diretório `models`**
Abra o terminal e navegue até o diretório raiz do seu projeto Ionic. Em seguida, crie um diretório chamado `models`:

```bash
mkdir src/app/models
```

### 2. **Criar o arquivo `music.ts`**
Agora, dentro do diretório `models`, crie o arquivo `music.ts` onde a interface será definida:

```bash
touch src/app/models/music.ts
```

### 3. **Adicionar a interface `Music`**
Abra o arquivo `src/app/models/music.ts` e adicione o código da interface `Music`:

#### Arquivo: `src/app/models/music.ts`

```typescript
export interface Music {
  id: number;
  name: string;
  nameOfArtist: string;
  birthday: Date;
  genre: string;
  duration: string;
  album: string;
}
```


### Resumo

1. Crie o diretório `models` com `mkdir src/app/models`.
2. Crie o arquivo `music.ts` com `touch src/app/models/music.ts`.
3. Adicione a interface `Music` no arquivo.