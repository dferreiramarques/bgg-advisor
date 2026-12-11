# BGG Advisor

Consulente de coleção BGG em ficheiro único (HTML + JS, sem build).

## Como usar

1. Exporta a tua coleção em boardgamegeek.com → **My Collection → Export** (CSV)
2. Arrasta o CSV para a app
3. Aplica filtros: nº de jogadores, tempo, complexidade, características
4. Clica num jogo e joga-o

## Perfis e grupos

- **Perfis de jogador** (barra lateral): cria um perfil por pessoa e classifica os jogos clicando nos cards (notas 1–10 por jogador).
- **Grupos**: marca perfis na lista e cria um grupo (ex: "Sextas"). Clica no grupo para o ativar.
- Com um grupo ativo, cada card mostra a **nota de cada membro** e o **score do grupo** (média das notas dos membros). Novos ordenamentos: *Nota do grupo* e *A descobrir* (jogos com menos avaliações do grupo primeiro).

## Guardar e levar contigo

- 💾 **Guardar tudo** → um único ficheiro `.json` com a coleção + perfis + grupos. Abre-o noutro computador via **📂 Abrir dados guardados**.
- O estado também é gravado automaticamente no browser (`localStorage`) entre sessões — mas o ficheiro `.json` é a forma portátil de garantir os dados em qualquer computador.

## Formato do bundle

```json
{
  "app": "bgg-advisor",
  "version": 1,
  "savedAt": "2026-10-25T12:00:00.000Z",
  "csvName": "colecao.csv",
  "games": [],
  "people": [{ "id": "...", "name": "David", "ratings": { "13": 9 } }],
  "groups": [{ "id": "...", "name": "Sextas", "memberIds": ["..."] }]
}
```

As notas são guardadas por jogo usando o `objectid` do BGG (ou o nome, se faltar), por isso mantêm-se válidas mesmo após recarregar uma versão nova do CSV da coleção.

## Privacidade

Nada do que crias é enviado para servidores: os dados ficam no teu browser. Política de privacidade: <https://dferreiramarques.github.io/bgg-advisor/privacy.html>
