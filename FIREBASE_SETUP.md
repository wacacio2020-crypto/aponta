# Aponta — ligar Google, sincronização e Drive (passo a passo)

O Aponta funciona sem nuvem, só neste aparelho, com PIN/biometria na entrada.
O Google fica **só dentro do aplicativo, depois de desbloquear**: ele serve
para sincronizar as notas, mostrar sua foto, nome e e-mail na barra lateral e
guardar anexos grandes no seu Drive. Nada aqui é pago: use o plano gratuito
(Spark). Se pedirem cartão ou plano Blaze, pare — não precisa.

O que você precisa fazer manualmente nos consoles é só isto:

1. criar o projeto Firebase gratuito e copiar a configuração;
2. ativar o login com Google e autorizar o domínio do Aponta;
3. criar o Firestore e colar as regras travadas;
4. ativar a Google Drive API e criar o Client ID do Drive.

Sem esses passos, o Aponta continua local e nada sai do aparelho.

## 1. Criar o projeto no Firebase

1. Abra https://console.firebase.google.com e entre com a sua conta Google.
2. Toque em **Adicionar projeto**, nomeie de `aponta` (ou parecido) e crie.
   Confira o nome do projeto no topo antes de cada passo — há projetos
   parecidos e é fácil mexer no projeto errado.
3. Dentro do projeto, toque no ícone **</>** (Web), registre o aplicativo
   com o apelido `Aponta` e copie a configuração que aparece (o bloco com
   `apiKey`, `authDomain`, `projectId` etc.). Pode colar do jeito que o
   console mostra, mesmo se vier como `const firebaseConfig = { ... }`.
4. Não troque o `authDomain`: deixe o que o Firebase mostrar
   (normalmente termina em `.firebaseapp.com`).

## 2. Ligar o login com Google

1. No menu do Firebase: **Authentication** → **Começar**.
2. Em **Método de login**, ative **Google**, escolha seu e-mail de suporte
   e salve.
3. Ainda em Authentication → **Configurações** → **Domínios autorizados**:
   confira se o domínio onde o Aponta está publicado está na lista. Se ele
   estiver no GitHub Pages, o domínio é `wacacio2020-crypto.github.io`
   (sem `https://` e sem o caminho `/aponta/`). Se não estiver, adicione.
4. Se aparecer erro de URI de redirecionamento no Google Cloud, confira no
   cliente **Web client (auto created by Google Service)** se existe a URI
   `https://SEU-PROJETO.firebaseapp.com/__/auth/handler`, trocando
   `SEU-PROJETO` pelo ID do seu projeto Firebase.

## 3. Criar o banco e travar as regras

1. No menu: **Firestore Database** → **Criar banco de dados** →
   **Iniciar no modo de produção** → escolha a região e crie.
2. Abra a aba **Regras**, apague o que estiver lá e cole todo o conteúdo do
   arquivo `firestore.rules` que acompanha o Aponta.
3. Toque em **Publicar**.
   - Essas regras deixam só a sua conta, com e-mail confirmado, ler e
     escrever, e só dentro da sua própria pasta `users/{uid}/...`.
     Todo o resto é recusado. Não existe coleção geral sem login.
   - **Volta atrás:** se algo parar de sincronizar, volte nesta aba, abra o
     histórico de versões, restaure a versão anterior e publique. Nunca
     deixe regras abertas do tipo `allow read, write: if true`.

## 4. Drive para anexos grandes e backup

1. Abra https://console.cloud.google.com no **mesmo projeto** do Firebase.
   Confira o nome/ID do projeto no topo antes de continuar.
2. **APIs e serviços** → **Biblioteca** → procure **Google Drive API** →
   **Ativar**. Sem isso, o teste do Drive avisa que a API não está ativada.
3. Se o console pedir para configurar a tela de consentimento OAuth:
   escolha **Externo**, coloque o nome `Aponta`, seu e-mail como suporte e
   como contato do desenvolvedor, e salve. Se o aplicativo ficar em modo
   de teste, adicione o seu próprio e-mail em **Usuários de teste**.
4. **APIs e serviços** → **Credenciais** → **Criar credenciais** →
   **ID do cliente OAuth** → tipo **Aplicativo da Web**.
5. Em **Origens JavaScript autorizadas**, adicione só a origem onde o
   Aponta está publicado. No GitHub Pages é:
   `https://wacacio2020-crypto.github.io`
   (sem caminho depois, sem `/aponta/`). Para testar localmente, adicione
   também a origem local que você usar, por exemplo `http://localhost:8000`.
6. Copie o **Client ID** gerado (termina com
   `.apps.googleusercontent.com`). Não copie nem compartilhe o segredo do
   cliente: o Aponta não usa segredo.

## 5. Conectar dentro do Aponta

1. Abra o Aponta e desbloqueie com seu PIN (o Google nunca fica na entrada).
2. Toque em **☁️ Nuvem**, cole a configuração do Firebase (passo 1.3),
   toque em **Salvar configuração** e depois em
   **Conectar Google para sincronizar**. Entre com a sua conta na
   janelinha do Google.
3. Confira na barra lateral: sua **foto, nome, e-mail** e o estado
   **“Sincronizado agora”** com a hora. O botão **🔄 Sincronizar agora**
   força uma sincronização na hora.
4. Para anexos no Drive: toque em **📁 Drive**, cole o Client ID
   (passo 4.6), toque em **Salvar Client ID** e depois em
   **🩺 Testar o Drive agora**. Tem que aparecer sua conta e a pasta
   **Aponta** pronta.
5. Em outro aparelho: crie um PIN qualquer na primeira abertura, cole a
   mesma configuração, conecte o Google do mesmo jeito — o PIN da sua
   conta passa a valer e o aparelho bloqueia para você entrar com ele.
   A biometria é de cada aparelho: registre em **🔐 Cofre** em cada um.
   O Client ID do Drive também precisa ser colado em cada aparelho.

## Como ficam os arquivos

- Anexo até **100 KB**: fica na própria nota e sincroniza com ela.
- Anexo maior que **100 KB**: vai para a pasta **Aponta** do seu Google
  Drive, sem link público. A nota guarda só a referência e mostra o selo
  **☁️ No seu Drive**. Para abrir, o Aponta pede autorização do Drive e
  baixa o arquivo; cópias recentes podem ficar guardadas no aparelho para
  abrir sem internet (até 25 MB por arquivo e 50 MB no total).
- Remover um anexo da nota **não apaga** o arquivo do Drive.
- **☁️ Backup no Drive** (em 📁 Drive) guarda uma cópia das notas na pasta
  Aponta e mantém só as 5 mais recentes criadas pelo Aponta.
- O Aponta só enxerga arquivos que ele mesmo criou no Drive
  (permissão `drive.file`), não o seu Drive inteiro.

## Avisos honestos

- Esqueceu o PIN: na tela de bloqueio, **Esqueci o PIN** pede para provar
  identidade entrando na sua conta Google. Sem internet ou sem acesso à
  conta, não há recuperação naquele aparelho.
- O PIN/biometria são a porteira do aparelho. As notas guardadas no
  aparelho não são criptografadas pelo PIN; quem tiver acesso físico
  desbloqueado ao aparelho/navegador pode lê-las.
- O backup é um arquivo comum, sem senha, mesmo no Drive. Ele fica
  protegido pela sua conta Google, sem link público.
- Nunca coloque nota, senha, chave ou segredo dentro do repositório do
  GitHub. A configuração do Firebase e o Client ID ficam só no aparelho,
  colados por você dentro do Aponta.
