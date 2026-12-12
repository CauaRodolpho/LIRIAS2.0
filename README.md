# LIRIAS 2.0

Nova base da plataforma LIRIAS com Laravel, Inertia, React e TypeScript.

**Estado:** base em migração; não representa a conclusão da interface anterior nem um serviço de VPS pronto para operação.

[Repositório](https://github.com/CauaRodolpho/LIRIAS2.0) · [Portfólio](https://portifolio-caua-rodolpho-hazel.vercel.app/)

## O projeto

Reestrutura a plataforma em uma aplicação Laravel com interface React integrada via Inertia. O servidor controla rotas e respostas; a interface anterior será transportada progressivamente.

A branch `migration/react-interface` é indicada na documentação existente como destino da migração. A versão anterior permanece em seu repositório original. Não é apresentada uma captura antiga como evidência da nova base.

## Demonstração

Nesta base não foi confirmado um endereço público correspondente à versão Laravel. Para avaliar a implementação, execute o ambiente local. Uma demonstração da interface anterior não comprova os recursos desta versão.

## Funcionalidades e escopo

- Rotas e respostas HTTP gerenciadas pelo Laravel.
- Interface React conectada às rotas por Inertia.
- Geração de funções TypeScript para rotas e controllers com Wayfinder.
- Compilação dos assets com a configuração Vite/Vite+ do repositório.

Provisionamento de VPS, faturamento e infraestrutura de produção não são afirmados como recursos concluídos neste README.

## Tecnologias e decisões

| Camada | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Servidor | Laravel e PHP 8.3+ | Rotas, controllers e ciclo HTTP. |
| Integração | Inertia | Comunicação entre páginas React e Laravel. |
| Interface | React e TypeScript | Componentes e interações. |
| Rotas tipadas | Wayfinder | Funções de rotas consumidas no frontend. |
| Estilos e build | Tailwind CSS e Vite+ | Estilos e compilação dos recursos. |
| Verificação | PHPUnit, PHPStan, Pint e TypeScript | Ferramentas configuradas nos manifests. |

### Arquitetura

```text
Navegador → rotas Laravel → controller → resposta Inertia → página React
```

Não há React Router nem uma API separada para a navegação entre páginas nesta base. A configuração de exemplo usa SQLite e armazenamento em banco para sessão, cache e filas.

## Executar localmente

Requisitos: PHP 8.3+, Composer, Node.js e npm compatíveis com o lockfile.

```bash
git clone https://github.com/CauaRodolpho/LIRIAS2.0.git
cd LIRIAS2.0
composer run setup
composer run dev
```

O script `setup` instala dependências, copia `.env.example` quando necessário, gera a chave, executa migrations e compila assets. Use um banco local de desenvolvimento: o comando executa migrations com `--force`.

Antes de executar, confira a configuração do banco em `.env` e prepare o SQLite local ou configure o banco escolhido. Use o endereço informado pelo ambiente de desenvolvimento.

### Configuração

| Configuração | Uso |
| --- | --- |
| `APP_KEY` | Chave gerada pelo setup; não compartilhar. |
| `APP_URL` | Origem do ambiente local. |
| `DB_CONNECTION` | SQLite no exemplo; adapte ao banco local. |
| `SESSION_DRIVER`, `CACHE_STORE`, `QUEUE_CONNECTION` | Armazenamento em banco no exemplo. |

Não publique `.env` nem reutilize configuração de desenvolvimento em produção sem revisão.

| Comando | Finalidade |
| --- | --- |
| `composer run dev` | Desenvolvimento integrado. |
| `npm run types:check` | Verificação TypeScript. |
| `npm run check` | Verificações do Vite+. |
| `composer run test` | Limpeza de config, Pint, PHPStan e testes PHP. |
| `composer run ci:check` | Verificações frontend e testes PHP. |
| `npm run build` | Build dos recursos. |

## Organização do código

A aplicação segue as responsabilidades Laravel: rotas HTTP, controllers, recursos frontend e arquivos públicos. Consulte `composer.json` para scripts PHP e `package.json` para a interface.

O servidor web deve apontar para `public/`, não para a raiz do repositório.

## Validação e limites

Os comandos acima foram conferidos nos manifests. Não foram executados novos testes PHP, migrations ou builds desta aplicação durante a padronização documental. A presença de ferramentas não significa cobertura completa de testes.

A migração da interface permanece incremental. Não há evidência nesta revisão para afirmar disponibilidade de produção, segurança auditada ou conclusão dos fluxos de negócio.

## Minha contribuição e aprendizados

A nova base concentra a integração de Laravel, Inertia e React e a migração da interface existente. O principal compromisso é preservar a separação de responsabilidades sem manter dois mecanismos de roteamento para as páginas.

Esta revisão documenta o estado observado e não atribui autoria exclusiva ao código do framework, às bibliotecas ou às bases anteriores.

## Próximos passos

- [ ] Transportar e validar os fluxos da interface anterior.
- [ ] Conferir ambiente local, banco e comandos em uma instalação limpa.
- [ ] Documentar os fluxos concluídos e respectivas evidências.
- [ ] Publicar instruções operacionais após validar o ambiente de produção.

## Publicação

A base anterior documenta os seguintes comandos, que exigem configuração de produção previamente revisada:

```bash
composer install --no-dev --optimize-autoloader
npm ci
php artisan route:clear
npm run build
php artisan optimize
```

`composer.json` declara MIT. Confira os arquivos de licença e os direitos dos materiais da interface antes da reutilização.

## Autor e uso

**Cauã Rodolpho** · Desenvolvedor Front-End

[GitHub](https://github.com/CauaRodolpho) · [LinkedIn](https://www.linkedin.com/in/cau%C3%A3-rodolpho/) · [Portfólio](https://portifolio-caua-rodolpho-hazel.vercel.app/) · [E-mail](mailto:cauarodolpho@gmail.com)

Consulte os arquivos de licença e os créditos deste repositório antes de reutilizar código, imagens ou dados. A publicação de uma demonstração não concede direitos sobre materiais de terceiros.
