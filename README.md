# Cronograma de Projetos

Minisite de acompanhamento de projetos do estúdio Murilo Ortega. Primeiro projeto: **Equip Transmissões** — evolução de marca, identidade visual, cartão de visita e catálogo institucional.

Página estática, sem build: um único `index.html`.

## Atualizar status das etapas

No `index.html`, edite o objeto `STATUS` no início do script:

```js
const STATUS = { e01:'planejada', e02:'planejada', ... };
```

Valores aceitos: `planejada` · `dev` · `aguardando` · `aprovada` · `concluida`.

Todo push na branch `main` gera um novo deploy na Vercel.
