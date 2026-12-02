# Convites de Formatura · 3ª Séries 2026

Controle de convites de formatura da E.E. Profº Djalma Octaviano.
Busca pelo nome ou pela turma e ajuste dos convites com os botões **−** e **+**.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O programa inteiro, com os 86 alunos e os saldos de 01/12/2026 |
| `config.js` | Configuração opcional do Firebase, para sincronizar entre aparelhos |
| `.nojekyll` | Faz o GitHub publicar os arquivos exatamente como estão |
| `manifest.json`, `sw.js` | Permitem instalar o site como app no celular e abrir mesmo sem internet |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Ícone do app na tela do celular |

## Publicar no GitHub Pages

1. Em github.com, clique em **New repository**. Dê um nome, como `convites-formatura`, marque **Public** e crie.
2. Clique em **uploading an existing file** e arraste **todos** os arquivos do .zip. Depois clique em **Commit changes**.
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

## Usar como app no celular

- **Android (Chrome):** abra o site e toque em **"Instalar como app no celular"**, no rodapé. Outra forma: no menu ⋮, toque em **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o site, toque em **Compartilhar** (o quadrado com a seta) e depois em **Adicionar à Tela de Início**.

O ícone **Convites** aparece na tela do celular e abre em tela cheia, como um aplicativo.
Sem internet, o app mostra os últimos números salvos no aparelho. Quando a internet volta, os números se atualizam.

## Se aparecer "Salvo só neste aparelho"

Isso significa que o site não está conectado ao Firebase. Confira:
1. O `config.js` no GitHub começa com `window.FIREBASE_CONFIG = {` e termina com `};`. Não pode ser `const firebaseConfig = ...`.
2. Dentro das chaves existe a linha `databaseURL: "https://....firebaseio.com"` (ou `.firebasedatabase.app`).
3. Depois do commit, espere de 2 a 5 minutos e recarregue a página. No celular, feche e abra o app de novo.
