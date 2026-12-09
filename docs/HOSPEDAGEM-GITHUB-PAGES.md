# Hospedagem no GitHub Pages — passo a passo

Pré-requisitos: conta no GitHub e este pacote revisado
(ver `CHECKLIST-PUBLICACAO.md`). Nada aqui foi executado ainda.

## 1. Criar o repositório (manual, uma vez)

1. No GitHub: **New repository** → nome sugerido: `midi-lab`.
2. Visibilidade: **Public** (Pages gratuito exige repo público, salvo plano pago).
3. **Não** inicializar com README/LICENSE pelo site (já estão neste pacote,
   para não gerar conflito no primeiro push).

## 2. Enviar os arquivos

Opção A — pelo site/app do GitHub (sem terminal):
**Add file → Upload files**, arraste o conteúdo desta pasta e faça commit na
`main`.

Opção B — pelo terminal, dentro desta pasta:

```bash
git init
git add .
git commit -m "Midi Lab: painel inicial"
git branch -M main
git remote add origin https://github.com/<usuario>/midi-lab.git
git push -u origin main
```

## 3. Ativar o GitHub Pages

1. No repositório: **Settings → Pages**.
2. **Build and deployment → Source: Deploy from a branch**.
3. Branch: **`main`**, pasta: **`/ (root)`** → **Save**.
4. Aguarde alguns minutos. O endereço fica:
   `https://<usuario>.github.io/midi-lab/`

> O arquivo `.nojekyll` na raiz evita que o Pages processe o site com Jekyll
> (pastas começando com `_` seriam ignoradas sem ele).

## 4. Conferir depois de publicar

- [ ] Página abre no endereço do Pages (desktop e celular).
- [ ] Sem erros no console do navegador (F12 → Console).
- [ ] Web MIDI: em Chrome/Edge, conectar o pedal via USB e confirmar que o
      navegador pede permissão MIDI e o monitor recebe mensagens.
      (Pages é `https://`, contexto seguro — requisito do Web MIDI.)
- [ ] Modo simulação funciona sem pedal conectado.
- [ ] Links internos e imagens carregam (caminhos relativos).

## 5. Atualizações futuras

Cada commit na `main` republica o site automaticamente (1–2 minutos).
Para testar antes: rode local com `python3 -m http.server 8000`.

## Observações

- Domínio próprio é opcional (Settings → Pages → Custom domain); o endereço
  `github.io` basta para começar.
- Não coloque tokens, senhas ou arquivos pessoais no repo: Pages público
  significa **tudo** no repo é público, não só o site.
