# Agrifence — status

Página de status dos sistemas da Agrifence, um HTML só (`index.html`), sem backend e sem build,
publicada pelo GitHub Pages em https://status.agrifence.com.br/ (domínio verificado na organização; `agrifence.github.io/status` redireciona para ele)

O navegador de quem abre a página chama direto o endpoint de saúde de cada serviço (`/health`,
`/ready`), definido no contrato de serviço (`docs/SERVICE_CONTRACT.md` em
`Agrifence/infrastructure`). Esses endpoints mandam `Access-Control-Allow-Origin: *`, por isso a página
consegue ler o código de resposta.

Uma página só, com todos os sistemas em seções: **Plataforma** (o que os clientes usam) no topo,
depois Infraestrutura, Ferramentas da equipe e Outros sites. O visual segue o de agrifence.com.br
(paleta clara e escura, Inter, logo), com o mesmo botão de tema.

| Parâmetro | Efeito |
|---|---|
| `?embed=1` | modo compacto para `<iframe>` nos sistemas da equipe |
| `?interval=30` | segundos entre verificações (15 a 600, padrão 60) |

Estados: **Operando** (2xx), **Instável** (`/ready` com 503 e o nome da dependência que caiu, ou
resposta acima de 3 s), **Fora do ar** (outro código, sem resposta em 8 s ou inacessível).

## Histórico

`/historico/` (https://status.agrifence.com.br/historico/, link discreto no topo e no rodapé) leva à página
de status do Uptime Kuma, que testa 24 h por dia e guarda o histórico, inclusive dos jobs agendados
(backups). É só um redirecionamento: o Kuma está numa VPS provisória, sem domínio nem HTTPS, e o
navegador não deixa uma página HTTPS ler dados de um endereço `http://`. Quando o Kuma mudar de
lugar, troque a URL em `historico/index.html`.

## Encaixar em outro sistema

```html
<iframe src="https://status.agrifence.com.br/?embed=1"
        style="width:100%;height:640px;border:0" title="Status Agrifence"></iframe>
```

No modo `embed`, a página manda o resultado de cada rodada para a janela que a contém:

```js
window.addEventListener('message', (e) => {
  if (e.origin !== 'https://status.agrifence.com.br' || e.data?.type !== 'agrifence-status') return;
  console.log(e.data.overall, e.data.services); // overall: ok | warn | down
});
```

## O que esta página não faz

- **Não alerta ninguém:** só verifica enquanto alguém está com ela aberta. Os alertas, inclusive
  fora do horário, são do Uptime Kuma.
- **Não mostra backups e jobs agendados** (dump do banco, pgBackRest, espelho do MinIO,
  certificados): eles não têm URL. Quem acompanha esses jobs são os monitores Push do Kuma
  (`docs/PUSH_MONITORS.md` em `Agrifence/infrastructure`).
- As barras mostram só as verificações feitas naquele navegador (ficam no `localStorage`).

## Adicionar um serviço

Uma linha em `SERVICES`, no `index.html`, com o `group` da seção. O
serviço precisa responder o `/health` (ou `/ready`) com `Access-Control-Allow-Origin`. Nos vhosts do
nginx de prod isso é feito pelo Ansible (`Agrifence/infrastructure`).
