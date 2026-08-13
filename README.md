# RPG Toolkit

Aplicação web para jogar RPG de mesa com um grupo privado: Campanhas persistentes, o essencial da Sessão ao vivo, e Sistemas configuráveis — leve o bastante para notebooks fracos no browser.

> **Status:** em planejamento. Ainda não há app rodando; o trabalho atual é fechar a especificação e as decisões iniciais de arquitetura (incluindo a stack).

## O que estamos construindo

Uma mesa digital hospedada em **VPS**, com **Contas** simples e interface em **PT-BR**, pensada primeiro para um grupo pessoal (não para lançamento público).

### Na Sessão (ao vivo)

- **Mapa de grid** com Tokens de posição
- **Exibição do DM** — imagens (upload ou URL), uma em destaque para a Mesa
- **Rolagens** visíveis para todos, com opção de o DM ocultar

### Na Campanha (entre encontros)

- **Fichas** montadas no app (Jogador edita a própria; DM vê e pode editar)
- Dados da Campanha que sobrevivem entre Sessões
- Várias Campanhas na mesma instalação

### Sistemas de regras

- **Builder de Sistema** orientado a dados (campos, recursos, fórmulas simples — sem scripts na v1)
- Primeiro Sistema pré-configurado: **D&D 5e**, limitado ao que o SRD / licenças permitirem (ver research de licenciamento)

## Fora do escopo (por enquanto)

- Produto multi-tenant / aberto ao público
- VTT completo (fog of war, desenho avançado, etc.)
- PDF, áudio ou vídeo na Exibição do DM
- Extensões de Sistema por código
- App nativo ou Electron
- UI em outros idiomas além de PT-BR

## Documentação neste repo

| Artefato | Para quê |
| --- | --- |
| [`CONTEXT.md`](./CONTEXT.md) | Glossário do domínio (Campanha, Mesa, Sistema, Ficha, …) |
| [`.scratch/rpg-toolkit-spec/map.md`](./.scratch/rpg-toolkit-spec/map.md) | Mapa wayfinder — destino, decisões e tickets |
| [`.scratch/rpg-toolkit-spec/research/`](./.scratch/rpg-toolkit-spec/research/) | Pesquisas (stack candidatas, licenciamento D&D 5e / SRD) |

## Como acompanhar o planejamento

Os tickets de decisão ficam em [`.scratch/rpg-toolkit-spec/issues/`](./.scratch/rpg-toolkit-spec/issues/). A fronteira atual (próximas decisões) está no mapa wayfinder.

Stack ainda **não** está escolhida; há um comparativo em [`stack-options.md`](./.scratch/rpg-toolkit-spec/research/stack-options.md).

## Nome do produto

O repositório usa **RPG Toolkit** como nome de trabalho. O nome de produto (ex.: *Mesa*) ainda pode ser definido antes da spec fechar.
