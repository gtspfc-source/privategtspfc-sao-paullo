# Pé Preto Awards 2026

Site em React + TypeScript + Tailwind, com banco PostgreSQL e login do Supabase.

## 1. Configurar o Supabase (uma vez)
1. Crie uma conta e um projeto em https://supabase.com (plano gratuito). Região sugerida: São Paulo.
2. **SQL Editor → New query**: cole TODO o conteúdo de `supabase/setup.sql` e clique em **Run**.
   Isso cria tabelas, regras de segurança, os 12 participantes e as 12 categorias. Rode só uma vez.
3. **Authentication → Sign In / Providers**: ligue **Allow anonymous sign-ins** (sem isso ninguém entra).
4. **Authentication → Users → Add user → Create new user**: e-mail do Iarley e uma senha forte, marcando "Auto Confirm User".
5. Volte ao SQL Editor e rode, trocando o e-mail:
   ```sql
   insert into private.admins select id from auth.users where email = 'email-do-iarley@exemplo.com';
   ```
6. Em **Project Settings → API Keys** (ou botão **Connect**), copie a **Project URL** e a chave **publishable** (ou **anon**).
   NUNCA use a chave `secret` / `service_role` no site.

## 2. Rodar no computador
Precisa do Node.js 20.19 ou mais novo (https://nodejs.org).
```bash
cp .env.example .env.local     # Windows: copy .env.example .env.local
# edite .env.local com a URL e a chave pública
npm install
npm run dev                    # abre em http://localhost:5173
```

## 3. Publicar na internet (Vercel, gratuito para uso pessoal)
1. Crie um repositório **privado** no GitHub e envie o conteúdo desta pasta (dá para arrastar os arquivos pelo site; não envie `.env.local`).
2. Em https://vercel.com: **Add New → Project**, escolha o repositório (o Vite é detectado sozinho).
3. Em **Environment Variables**, crie `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`.
4. **Deploy** e mande o link para o grupo.

## 4. Antes da cerimônia (painel do Iarley)
1. No site: **Entrar → Sou o administrador** e faça login.
2. **Painel → Participantes**: envie as fotos (há recorte para enquadrar o rosto) e clique em **Gerar códigos de todos**.
   Mande para cada pessoa só o código dela. Eles aparecem uma única vez; perdeu, gere outro.
3. Para o Iarley votar, ele entra como administrador e depois digita o próprio código na aba **Votar**.
4. **Painel → Cerimônia → Abrir todas**.

## 5. Na noite
1. Confira "Falta votar" em cada categoria. Todos deixam o site na aba **Palco**.
2. Para cada categoria: **Encerrar → Pôr no palco → Revelar 3º → Revelar 2º → Revelar 1º**.
3. No fim: **Liberar retrospectiva final**.

## Regras de funcionamento
- Um voto por pessoa por categoria, garantido pelo banco (chave primária), em qualquer aparelho. Não dá para trocar.
- Cada um pode votar em si mesmo.
- Empates: quem tem a mesma quantidade divide a posição. A próxima quantidade ocupa o degrau seguinte.
  Se não houver 3º (ou 2º), o degrau aparece como vago. Não há desempate.
- Os aparelhos se atualizam a cada 3 segundos.
- Fotos ficam no banco (imagens pequenas, só para quem entrou com código), em vez do Supabase Storage.
- Sons são gerados pelo próprio navegador, sem arquivos de música.

## Segurança: o que protege e o que não protege
- O navegador não acessa nenhuma tabela; só funções que checam a permissão no servidor.
- Os resultados só saem do servidor depois que o administrador revela cada posição.
- Quem tiver o código de outra pessoa vota por ela. Código vazou: **Novo código** (desconecta os aparelhos).
- O administrador vê quem votou e pode "Espiar" totais. O site não mostra quem votou em quem,
  mas o dono do projeto Supabase consegue ver isso direto no banco.
- O plano gratuito do Supabase pausa projetos parados por cerca de uma semana: abra o painel dele antes do evento.

## Testes
`tests/api.test.mjs` (37 verificações no servidor) e `tests/e2e.py` (14 etapas no navegador) passaram em
24/12/2026 num ambiente local com PostgreSQL, Supabase Auth (GoTrue 2.170) e PostgREST 12.2.3.

API: permissões, tabelas fechadas, código errado e bloqueio, voto fechado, 6 envios simultâneos de 2 aparelhos,
resultado oculto, ordem bronze/prata/ouro, empates, final, reinício, desautorização, troca de código.

Navegador: abertura, login do admin, códigos, foto (enviar/remover/trocar), categoria (criar/ordenar/excluir),
votos em 6 celulares simulados, recarregar, segundo aparelho, revelação ao vivo, retrospectiva, queda de internet.

Para repetir (Linux, root, com PostgreSQL, Node e Playwright): baixe `gotrue`, `migrations` e `postgrest` em `/tmp/stack`,
rode `bash tests/stack.sh && node tests/api.test.mjs`. Para o teste de navegador, rode `stack.sh` de novo,
use `VITE_SUPABASE_URL=http://127.0.0.1:8000`, `npm run build && npm run preview -- --host 127.0.0.1` e `python3 tests/e2e.py`.

## Pendente / não testado
- [ ] Criar o projeto Supabase real e testar nele (depende da sua conta).
- [ ] Publicar na Vercel (depende da sua conta).
- [ ] Ouvir os sons: o código roda, mas ninguém escutou ainda. Use **Painel → Sons → Testar**.
- [ ] Testar em um iPhone (Safari) e um Android de verdade (testado só no Chrome, com tela de celular simulada).
- [ ] Ensaio com o grupo; depois use **Reiniciar** em cada categoria para zerar.
