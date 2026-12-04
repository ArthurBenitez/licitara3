# Licicred

Plataforma web para localizar oportunidades de compras públicas compatíveis com pequenas e médias empresas brasileiras. A aplicação usa Python 3.10+ e SQLite, sem dependências externas de Python ou Node.

## Acesso livre

Não há cadastro, login, aprovação nem painel administrativo: qualquer pessoa abre a central e já vê as licitações. Nenhum dado pessoal é coletado ou guardado no servidor — os filtros escolhidos e as licitações salvas ficam apenas no navegador do visitante (`localStorage`).

## Executar localmente

No PowerShell, na pasta do projeto:

```powershell
python server.py
```

Abra `http://127.0.0.1:8000`. O banco SQLite é criado automaticamente em `data/licicred.db` e guarda somente o cache das oportunidades consultadas.

## Fontes e comportamento dos dados

- A central consulta a operação oficial `GET /api/consulta/v1/contratacoes/proposta`, publicada pelo PNCP, que retorna contratações com recebimento de propostas aberto. O servidor envia `dataFinal` no formato `yyyyMMdd` com uma janela de 15 dias (quem ainda vai encerrar propostas — usar a data de hoje devolvia só 221 editais no Brasil inteiro e esvaziava os filtros), `pagina`, `tamanhoPagina=50` e, quando há exatamente um estado selecionado, o UF. A consulta e o JSON do Swagger foram verificados em `https://pncp.gov.br/pncp-consulta/v3/api-docs`.
- **Filtros de local:** cada estado selecionado é consultado individualmente (`uf`), em vez de filtrar uma única página nacional — por isso o filtro de estado realmente altera a lista. Regiões são expandidas para os estados correspondentes no servidor.
- **Momento da licitação:** "Propostas abertas" usa `/v1/contratacoes/proposta` (padrão). "Licitações futuras" usa `/v1/contratacoes/publicacao` dos últimos 15 dias para Pregão Eletrônico, Concorrência Eletrônica, Concorrência Presencial, Pregão Presencial e Leilão Eletrônico, mantendo apenas as contratações cuja `dataAberturaProposta` ainda está no futuro. Se não houver nenhuma, a lista aparece vazia: exemplos nunca são inventados.
- Os itens usam a API pública oficial de dados do PNCP, `GET /api/pncp/v1/orgaos/{cnpj}/compras/{ano}/{sequencial}/itens`, consultados sob demanda em `/v1/orgaos/{cnpj}/compras/{ano}/{sequencial}/itens`. A disponibilidade varia por contratação; campos ausentes aparecem como "Não informado".
- Cada URL do PNCP fica em cache por cinco minutos e a resposta já montada é guardada por 20 segundos: a página abre com a última consulta (dezenas de milissegundos) e o servidor renova em segundo plano. O botão "Atualizar" força uma nova consulta (a faixa mostra a hora real do dado) e a página se atualiza sozinha a cada 20 segundos enquanto estiver visível. As contratações aparecem na ordem natural de coleta (sem reordenação por "mais recentes primeiro"), para a lista não trocar de ordem entre as atualizações.
- Se o PNCP ficar lento, cair ou limitar as requisições (429), o servidor responde com os últimos editais reais já salvos no SQLite e marca "PNCP sem resposta agora" — exemplos fictícios só aparecem quando não há nenhum dado real ainda.
- A rota de propostas abertas é a fonte de verdade do universo: hoje ela devolve **22.255 contratações** no Brasil com propostas abertas nas próximas duas semanas (446 páginas). Como ela leva de 10 a 30 segundos por página e vem ordenada da publicação mais antiga para a mais nova, ela não serve para abrir a lista. Por isso o site abre pela rota de publicações recentes (`/v1/contratacoes/publicacao`) e sinaliza a origem na faixa superior: o PNCP entrega 50 registros por página e limita o IP, então um coletor em segundo plano consulta janelas de 2, 4, 8, 16, 30 e 60 dias e todas as modalidades publicadas, até 400 páginas por janela — cada uma de uma vez, percorrendo as páginas na ordem em que o PNCP devolve a lista (nunca do mais novo para o mais antigo) e guardando todo edital que ainda recebe propostas, seja de hoje ou de um mês atrás — respeitando ~1,5 s entre chamadas. Ele começa semeando 60 páginas antes do primeiro visitante, acrescenta centenas de editais por minuto e acumula até 20 mil contratações. Em paralelo, um segundo coletor percorre a rota de propostas abertas (`/v1/contratacoes/proposta`, que devolve só editais ainda recebendo propostas) com `dataFinal` de 30 dias: são cerca de 27 mil oportunidades em 542 páginas, somadas à reserva devagar, porque cada página leva de 10 a 60 segundos. Nada disso segura a visita: a tela responde sempre com a reserva já coletada. A primeira página aparece em poucos segundos e a lista cresce sozinha, com paginação. Uma falha nunca vira uma lista vazia sem aviso: o que não dá para consultar aparece como aviso, não como "nenhuma oportunidade".
- **Produtos e serviços:** o filtro usa o índice de busca do próprio PNCP (`/api/search`), que pesquisa objeto **e itens** de todo o acervo — por isso um edital com objeto genérico ("aquisição de mobiliário") mas com "cadeira giratória" nos itens aparece. A consulta leva todas as palavras do item em uma frase e, quando há estados selecionados, é restrita a eles (`ufs`, um estado por consulta). Editais já conhecidos pelo servidor entram com prazos e valores oficiais; os demais entram com os dados do índice e "Encerramento: consultar no PNCP". Se o índice não responder, o servidor volta a varrer as páginas do PNCP e comparar o objeto do edital.
- A busca livre (`q`) continua filtrando apenas os editais carregados na consulta atual, porque a rota de consulta do PNCP não expõe pesquisa textual.
- "Baixar edital" baixa o arquivo publicado pelo órgão: o servidor lê os documentos oficiais da contratação, prefere o edital/aviso e devolve o arquivo como anexo (`Content-Disposition: attachment`), com limite de 30 MB e apenas endereços públicos. Quando o órgão não publica arquivo, a tela avisa e indica o botão "Site oficial".

## API

| Método | Rota | Observações |
| --- | --- | --- |
| GET | `/api/catalog` | Categorias e produtos usados nos filtros. |
| GET | `/api/opportunities` | `q`, `state` (repetido), `region` (repetido), `city`, `period=open\|future`, `sort=date\|value`, `page`, `product` (repetido), `refresh=1`, `min_value`. |
| GET | `/api/opportunities/{id}/items` | Itens e documentos oficiais da contratação. |
| GET | `/api/opportunities/{id}/download` | Baixa o arquivo do edital publicado pelo órgão (anexo). |
| POST | `/api/chat` | `{"message": "...", "products": ["..."]}`. Sem conta e sem histórico persistido. |

## Implantação em produção

A aplicação é um processo Python único (servidor HTTP + SQLite + coletores em segundo plano) que serve tanto o front-end estático (`index.html`, `app.js`, `styles.css`) quanto a API. Ela precisa de um host com **processo sempre ligado** e **disco persistente** para o SQLite — plataformas serverless (Cloudflare Workers, Vercel, Lambda) não executam isso.

### Opção 1 — Render (Docker, plano gratuito)

O `render.yaml` descreve o serviço, as variáveis e o health check em `/health`.

1. Envie o repositório para o GitHub.
2. No painel do Render, **New → Blueprint** e escolha o repositório. O Render lê o `render.yaml` e cria o serviço `licitara` (o nome do serviço no Render pode ser trocado depois em **Settings → Name**; o domínio público é independente dele).
3. Para o chat com IA, defina `OPENAI_API_KEY` em **Environment** (nunca no código).
4. O endereço HTTPS público já entrega front-end e API no mesmo processo.

Limites do plano gratuito, que fazem parte do comportamento esperado:

- O serviço **hiberna após 15 minutos sem acesso**. O primeiro acesso depois disso leva alguns segundos para acordar.
- **Não há disco persistente**: o SQLite é recriado a cada deploy ou reinício e o cache do PNCP volta vazio. A aplicação se recupera sozinha (o coletor repovoa em segundos), mas nada é preservado entre reinícios.
- Para manter o banco entre reinícios e o serviço sempre quente, troque `plan: free` por `plan: starter` no `render.yaml`, descomente o bloco `disk` (montado em `/data`) e confirme que `DATABASE_PATH` é `/data/licicred.db`.

### Domínio próprio

O domínio `licicred.com.br` está registrado no Registro.br e configurado nos dois lados:

- No Render, em **Settings → Custom Domains**: `licicred.com.br` e `www.licicred.com.br` (o `www` redireciona para a raiz), aguardando verificação.
- No Registro.br, em **Meus domínios → licicred.com.br → Configurar zona DNS** (modo avançado, usando os servidores do Registro.br, `a.auto.dns.br` / `b.auto.dns.br`), a zona tem exatamente estas entradas:

| Tipo | Nome | Dados |
| --- | --- | --- |
| A | `licicred.com.br` (nome em branco) | `216.24.57.1` |
| CNAME | `www.licicred.com.br` | `licitara-ncav.onrender.com` |

O Registro.br não aceita CNAME na raiz (por isso o registro A) nem `@`/`*` no nome, e não há registros `AAAA`. Depois de ligar o **Modo avançado** a zona leva cerca de 2 horas para publicar nos servidores do Registro.br; quando o DNS responder (confira com `nslookup licicred.com.br`), clique em **Verify** nos dois nomes no Render e o certificado TLS é emitido sozinho.

O alvo `licitara-ncav.onrender.com` é o endereço atual do serviço no Render: ele não muda ao trocar de domínio (para trocá-lo, renomeie o serviço em **Settings → Name**). Nenhuma alteração no código é necessária: o servidor atende qualquer domínio.

### Opção 2 — VPS própria (Docker + proxy HTTPS)

```bash
docker build -t licicred .
docker run -d --name licicred --restart unless-stopped \
  -p 127.0.0.1:8000:8000 \
  -v /srv/licicred:/data \
  -e HOST=0.0.0.0 -e PORT=8000 -e DATABASE_PATH=/data/licicred.db \
  licicred
```

Na frente, um proxy com HTTPS (Caddy):

```
licicred.com.br {
    reverse_proxy 127.0.0.1:8000
}
```

O proxy precisa de prazos generosos (a consulta ao PNCP pode levar alguns segundos) e de limite de corpo baixo (o servidor aceita no máximo 100 KB por POST).

### O que mantém front-end e back-end estáveis

- `/health` responde `200` com processo e SQLite OK e `503` se o banco falhar — use como health check da plataforma ou do proxy.
- `SIGTERM`/`SIGINT` derrubam o servidor com `shutdown()` em vez de cortar conexões no meio.
- Servidor multithread com `daemon_threads`; uma exceção inesperada no coletor de fundo é registrada e repetida, sem matar o processo.
- **Um único processo/instância**: cache e coleta vivem na memória do processo. Não escale horizontalmente compartilhando o mesmo SQLite em rede.
- Inclua o arquivo do SQLite (ou `sqlite3 data/licicred.db ".backup ..."`) na rotina de backups. O banco guarda apenas cache de dados públicos.
- Use `HOST=0.0.0.0` somente dentro do container; o acesso externo deve passar pelo proxy com TLS.
- Opcionalmente configure `OPENAI_API_KEY` e `OPENAI_MODEL` (variáveis de ambiente do serviço, nunca no repositório).

Na primeira inicialização, tabelas da versão com contas (`users`, `companies`, `sessions`, `approval_history`, `notifications`, `chat_history`) são removidas do banco local, já que o acesso não usa mais contas.

## Testes

```powershell
python -m unittest discover -s tests -v
```

Os testes cobrem o acesso público às oportunidades, o repasse dos filtros para a API do PNCP, a consulta por estado, o filtro de licitações futuras, os itens sob demanda e o chat sem conta.
