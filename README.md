# Dogs Next

Rede social de fotos desenvolvida com Next.js e TypeScript. O projeto permite criar uma conta, publicar fotos, interagir com outros perfis e acompanhar estatísticas das publicações.

🌐 **Acesse:** [dogs-next-sandy.vercel.app](https://dogs-next-sandy.vercel.app/)

## Funcionalidades

- cadastro, login e validação de sessão;
- recuperação e redefinição de senha;
- feed de fotos com paginação;
- publicação e exclusão de fotos;
- comentários nas publicações;
- páginas de perfil por usuário;
- painel de estatísticas com gráficos;
- modal de fotos por rotas paralelas do Next.js;
- interface responsiva.

## Tecnologias

- Next.js 14
- React 18
- TypeScript
- CSS Modules
- Server Actions
- JSON Web Token com `jose`
- Victory para visualização de dados
- Vercel Speed Insights

Os dados são consumidos pela API pública do curso Dogs, da Origamid.

## Como executar

```bash
git clone https://github.com/BragaHigor/dogs-next.git
cd dogs-next
npm install
npm run dev
```

Acesse `http://localhost:3000` no navegador.

## Comandos

```bash
npm run dev    # ambiente de desenvolvimento
npm run build  # build de produção
npm start      # inicia o build de produção
npm run lint   # análise do código
```
