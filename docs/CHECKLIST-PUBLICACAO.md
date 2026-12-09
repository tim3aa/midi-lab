# Checklist de publicação — Midi Lab no GitHub Pages

Marcar só o que foi realmente conferido. Publicar é decisão do Pedro;
este pacote foi preparado offline, sem criar repo nem fazer push.

## Conteúdo

- [ ] `index.html` final no lugar do placeholder (painel exportado/copiado).
- [ ] README revisado: funções descritas batem com o painel publicado.
- [ ] Seção "150" marcada como proposta não oficial; nenhum flash incentivado.
- [ ] TRS dual SPST marcado como hipótese não comprovada + aviso de medição.
- [ ] Comparativo (Sonicake / LIVTRA NEXFOOT / Mooer) com fontes corretas,
      sem afirmações não verificadas.
- [ ] Nenhum binário de firmware, dump, manual ou imagem de fabricante.
- [ ] Nenhum dado pessoal (e-mail, endereço, serial de aparelho) no repo.
- [ ] Licença MIT aprovada pelo Pedro (nome/ano no copyright conferidos).

## Técnico

- [ ] Caminhos relativos em HTML/CSS/JS (funciona em subpasta do Pages).
- [ ] `.nojekyll` presente na raiz.
- [ ] Teste local: `python3 -m http.server 8000` → painel abre, simulação OK.
- [ ] Console do navegador sem erros.
- [ ] Layout no celular sem rolagem horizontal da página.
- [ ] Web MIDI testado com pedal real (Chrome/Edge, USB) — ou limitação
      registrada honestamente no README se ainda não testado.

## Publicação

- [ ] Repo `midi-lab` criado (público), sem inicialização pelo site.
- [x] Primeiro push/commit feito e conferido no GitHub.
- [ ] Settings → Pages: branch `main`, pasta `/ (root)`, salvo.
- [ ] URL `https://<usuario>.github.io/midi-lab/` abre e mostra a versão nova.
- [ ] Link divulgado só depois da conferência acima.

## Depois de publicar

- [ ] Registrar a URL no README e na memória do projeto.
- [ ] Issues abertas para: import/export `.fcp` completo, teste TRS com
      medições reais, validação da versão 150 em hardware (com rollback).

## Atualização 2026-12-09
- [x] index.html final exportado (3,0 MB, downloads 71/150 embutidos)
- [x] downloads/FootCtrl_071.fwsc e FootCtrlPlus_150.fwsc com SHA-256 conferidos
- [x] 71 e 150 testados em hardware (rotas comprovadas)
- [ ] Aprovar licença MIT
- [x] Criar repo midi-lab e push (tim3aa/midi-lab)
- [ ] Ativar GitHub Pages

## Atualização — transporte/dual (offline, sem hardware)
- [x] Dual por faixas CC11 emite CC configurado (66–127 Tip / 0–58 Ring / 59–65 zona morta), só armado após repouso
- [x] Prioridade USB > Bluetooth; Modo BLE opcional (fallback ou soma com dedupe); conexão BLE independente do checkbox
- [x] Read pedal com loader até resposta/timeout 4 s; Keep awake = keep-alive BLE 10 s + WakeLock
- [x] Testes offline (harness Node com Web MIDI/BLE falsos): 32/32
- [ ] Validação em hardware: dual com resistor ≥10 kΩ (repouso ~63), BLE+USB simultâneos, Read pedal com resposta real
