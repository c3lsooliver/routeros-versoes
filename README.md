# Versões do RouterOS (MikroTik): índice completo com links oficiais

### Um projeto aberto da NOC Brasil Consultoria para a comunidade de redes e provedores

![Versões indexadas](https://img.shields.io/badge/vers%C3%B5es%20indexadas-396-blue)
![Linhas](https://img.shields.io/badge/linhas-6%20e%207-blue)
![Downloads](https://img.shields.io/badge/downloads-100%25%20oficiais%20MikroTik-green)
![Idioma](https://img.shields.io/badge/idioma-portugu%C3%AAs-blue)

Procurando uma versão específica do RouterOS para upgrade, downgrade ou recuperação de um equipamento MikroTik? Este índice reúne **396 versões das linhas 6 e 7**, da 7.26rc4 até a 6.0, com canal, data de lançamento, alertas de segurança e o link de download direto dos servidores oficiais da MikroTik.

**Nenhum arquivo fica hospedado aqui.** O RouterOS é software proprietário da Mikrotīkls SIA e a licença dele não permite redistribuição. O que este projeto faz é organizar o caminho até a fonte oficial, em português e sem enrolação.

## Página de busca

A forma mais fácil de usar o índice é a página de busca: digite a versão, escolha a arquitetura do seu equipamento e baixe o pacote certo, já com o nome de arquivo correto para cada linha.

**Use agora em [nocbrasil.net.br/routeros](https://nocbrasil.net.br/routeros)** ou em [c3lsooliver.github.io/routeros-versoes](https://c3lsooliver.github.io/routeros-versoes/). A base se atualiza sozinha: um robô confere as fontes oficiais da MikroTik todo dia e publica as versões novas aqui, sem intervenção manual.

## Quem mantém este projeto

A **NOC Brasil Consultoria** é uma consultoria brasileira de engenharia de redes e operação (NOC) especializada em provedores de internet (ISPs). Mantemos este índice como uma contribuição aberta para a comunidade técnica que trabalha com MikroTik todos os dias, a mesma comunidade que atendemos profissionalmente.

- Site: [nocbrasil.net.br](https://nocbrasil.net.br)
- WhatsApp: [18 98131-8071](https://wa.me/5518981318071)

## Precisa de ajuda com MikroTik e redes?

Se a sua operação precisa de apoio profissional, a NOC Brasil Consultoria trabalha com:

- Consultoria e engenharia de redes para provedores de internet
- NOC e monitoramento 24/7
- BGP, peering e relacionamento com PTT/IX
- CGNAT e migração para IPv6
- Automação e boas práticas de operação com MikroTik e outras plataformas

Fale com a gente pelo site [nocbrasil.net.br](https://nocbrasil.net.br) ou pelo WhatsApp [18 98131-8071](https://wa.me/5518981318071).

## O que tem neste repositório

- `index.html`: a página de busca do índice, pronta para abrir no navegador.
- `dados/versoes.json`: a base de dados completa (versão, linha, canal, data, alertas), livre para reutilizar com atribuição.
- `dados/fontes-dojo-369.csv`: a lista bruta de versões usada na montagem da base.
- `guias/`: guias práticos em português de upgrade, downgrade e recuperação com Netinstall (em construção).

## Como montar o link de qualquer versão

O servidor oficial da MikroTik segue um padrão fixo de URL, mas **o nome do pacote principal muda conforme a linha** (conferido no servidor oficial em 28/12/2026):

- Pacote principal (NPK), linha 7: `https://download.mikrotik.com/routeros/{versao}/routeros-{versao}-{arquitetura}.npk`; no x86, sem arquitetura: `routeros-{versao}.npk`
- Pacote principal (NPK), linha 6: `https://download.mikrotik.com/routeros/{versao}/routeros-{arquitetura}-{versao}.npk` (vale também para o x86: `routeros-x86-{versao}.npk`)
- Todos os pacotes (ZIP), linhas 6 e 7: `https://download.mikrotik.com/routeros/{versao}/all_packages-{arquitetura}-{versao}.zip`
- Netinstall (Windows): `https://download.mikrotik.com/routeros/{versao}/netinstall-{versao}.zip`

Arquiteturas: `x86`, `mipsbe`, `mipsle`, `ppc`, `tile`, `arm`, `arm64`, `smips`, `mmips`. Nem toda versão saiu para todas as arquiteturas: se o link retornar 404, aquela combinação de versão e arquitetura não foi lançada.

Exemplo: RouterOS 6.49.10 para mipsbe:
`https://download.mikrotik.com/routeros/6.49.10/routeros-mipsbe-6.49.10.npk`

## Segurança

Versões antigas têm vulnerabilidades críticas conhecidas. A base de dados marca com alerta as versões afetadas pela falha crítica do Winbox (CVE-2018-14847). Antes de instalar uma versão antiga, mesmo que seja só para teste, leia os alertas e nunca deixe um roteador com versão vulnerável exposto à internet.

## Como contribuir

Achou uma versão faltando, um link quebrado ou um alerta errado? Abra uma issue ou um pull request alterando `dados/versoes.json`. Contribuições da comunidade mantêm o índice vivo.

## Licença deste índice

Os dados e textos deste repositório são livres para uso com atribuição à **NOC Brasil Consultoria**. Os arquivos do RouterOS pertencem à Mikrotīkls SIA e são baixados exclusivamente dos servidores oficiais dela.

---

**NOC Brasil Consultoria**: engenharia de redes e NOC para provedores de internet. [nocbrasil.net.br](https://nocbrasil.net.br) · WhatsApp [18 98131-8071](https://wa.me/5518981318071)
