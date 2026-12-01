# Convites de Formatura · 3ª Séries 2026

Controle de convites de formatura da E.E. Profº Djalma Octaviano.
Busca pelo nome ou pela turma e ajuste dos convites com os botões **−** e **+**.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O programa inteiro, com os 86 alunos e os saldos de 01/12/2026 |
| `config.js` | Configuração opcional do Firebase, para sincronizar entre aparelhos |
| `.nojekyll` | Faz o GitHub publicar os arquivos exatamente como estão |

## Publicar no GitHub Pages

1. Em github.com, clique em **New repository**. Dê um nome, como `convites-formatura`, marque **Public** e crie.
2. Clique em **uploading an existing file** e arraste os três arquivos: `index.html`, `config.js` e `.nojekyll`. Depois clique em **Commit changes**.
3. Abra **Settings → Pages**. Em *Branch*, escolha **main** e a pasta **/ (root)**, e clique em **Save**.
4. Espere 1 ou 2 minutos. O site vai ficar em `https://SEU-USUARIO.github.io/convites-formatura/`.

## Sincronizar entre aparelhos (recomendado)

Sem o Firebase, **cada aparelho guarda os próprios números**: o que muda num celular não aparece no outro.
Para todos verem os mesmos números ao vivo:

1. No [console do Firebase](https://console.firebase.google.com), abra um projeto. Pode ser um que você já usa.
2. Em **Realtime Database**, crie o banco, se ainda não existir.
3. Em **Configurações do projeto → Seus apps → Web**, copie o objeto `firebaseConfig`.
4. No GitHub, abra o `config.js`, clique no lápis para editar e troque `null` pela configuração:
   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "...",
     databaseURL: "https://...firebaseio.com",
     projectId: "...",
     appId: "..."
   };
   ```
5. Em **Realtime Database → Regras**, libere o caminho `convites`. Mantenha as regras que o projeto já tem:
   ```json
   {
     "rules": {
       "convites": { ".read": true, ".write": true }
     }
   }
   ```

Na primeira abertura, o site grava sozinho a lista de alunos no Firebase, dentro de `convites/`.
Depois disso, todas as alterações aparecem na hora em todos os aparelhos.
O topo do site mostra **"Tudo salvo"** quando está sincronizado.

> Com essas regras, qualquer pessoa que tenha o link do site pode alterar os números. Compartilhe o link só com quem vai usar.

## Segurança dos dados

- Toda alteração fica registrada. Para ver, use o link discreto **"Histórico e cópia de segurança"** no rodapé.
- Depois de cada mudança aparece o botão **Desfazer** por alguns segundos.
- No mesmo link do rodapé dá para **copiar a tabela** para o Excel, **copiar um backup** e **restaurar** um backup.
