# Aponta — ligar a nuvem com segurança (passo a passo)

O Aponta funciona sem nuvem, só neste aparelho, com PIN/biometria na entrada.
A nuvem é opcional e serve para sincronizar entre aparelhos. Nada aqui é pago:
use o plano gratuito (Spark). Se pedirem cartão, pare — não precisa.

## 1. Criar o projeto no Firebase

1. Abra https://console.firebase.google.com e entre com a sua conta Google.
2. Toque em **Adicionar projeto**, nomeie de `aponta` (ou parecido) e crie.
   Confira o nome do projeto no topo antes de cada passo — há projetos parecidos.
3. Dentro do projeto, toque no ícone **</>** (Web), registre o aplicativo
   com o apelido `Aponta` e copie a configuração que aparece
   (o bloco com `apiKey`, `authDomain`, `projectId` etc.).

## 2. Ligar o login com Google

1. No menu do Firebase: **Authentication** → **Começar**.
2. Em **Método de login**, ative **Google**, escolha seu e-mail de suporte e salve.
3. Ainda em Authentication → **Configurações** → **Domínios autorizados**:
   confira se o domínio onde o Aponta está publicado está na lista
   (por exemplo `wacacio2020-crypto.github.io`). Se não estiver, adicione.

## 3. Criar o banco e travar as regras

1. No menu: **Firestore Database** → **Criar banco de dados** →
   **Iniciar no modo de produção** → escolha a região e crie.
2. Abra a aba **Regras**, apague o que estiver lá e cole todo o conteúdo do
   arquivo `firestore.rules` que acompanha o Aponta.
3. Toque em **Publicar**.
   - Essas regras deixam só a sua conta (e-mail confirmado) ler e escrever,
     e só dentro da sua própria pasta. Todo o resto é recusado.
   - **Volta atrás:** se algo parar de sincronizar, volte nesta aba, cole as
     regras anteriores (o console guarda o histórico de versões) e publique.
     Não deixe regras abertas do tipo `allow read, write: if true`.

## 4. Drive para anexos (opcional)

1. Abra https://console.cloud.google.com no **mesmo projeto** do Firebase.
2. **APIs e serviços** → **Biblioteca** → ative a **Google Drive API**.
3. **APIs e serviços** → **Credenciais** → **Criar credenciais** →
   **ID do cliente OAuth** → tipo **Aplicativo da Web**.
4. Em **Origens JavaScript autorizadas**, adicione o endereço onde o Aponta
   está publicado (por exemplo `https://wacacio2020-crypto.github.io`).
5. Copie o **Client ID** gerado.

## 5. Conectar dentro do Aponta

1. Abra o Aponta e desbloqueie com seu PIN (o Google nunca fica na entrada).
2. Toque em **☁️ Nuvem**, cole a configuração do Firebase (passo 1.3),
   toque em **Salvar configuração** e depois em
   **Conectar Google para sincronizar**. Entre com a sua conta.
3. Para anexos no Drive: toque em **📁 Drive API** e cole o Client ID (passo 4.5).
4. Em outro aparelho: crie um PIN qualquer na primeira abertura, conecte o
   Google do mesmo jeito — o PIN da sua conta passa a valer e o aparelho
   bloqueia para você entrar com ele. A biometria é de cada aparelho:
   registre em **🔐 Cofre** em cada um.

## Avisos honestos

- Esqueceu o PIN: na tela de bloqueio, **Esqueci o PIN** pede para provar
  identidade entrando na sua conta Google. Sem internet ou sem acesso à
  conta, não há recuperação naquele aparelho.
- O PIN/biometria são a porteira do aparelho. As notas guardadas no
  aparelho não são criptografadas pelo PIN; quem tiver acesso físico
  desbloqueado ao aparelho/navegador pode lê-las.
- O backup baixado é um arquivo comum, sem senha. Guarde em lugar seguro.
- Nunca coloque nota, senha ou chave dentro do repositório do GitHub.
