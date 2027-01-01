# Visão geral — Protocolo-IA

**Status:** área existente do SIAFIC-IA, rota `/gestor/processos` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura.

## Estado atual (01/01/2027)

- **Onde vive:** área existente do SIAFIC-IA — processos e demandas. Abre pelo painel único, na rota `/gestor/processos`.
- **Pilha de verdade:** FastAPI, PostgreSQL (banco `prefeitura`, um esquema por sistema, com usuário próprio que só grava no seu) e React com o visual do EscolaIA, BRASMASTER no rodapé.
- **O que já funciona:** a área existe no SIAFIC-IA e é ampliada a partir do que já está lá, sem refazer. A lista de módulos desta documentação é o escopo de referência — nem tudo está necessariamente implantado.
- **O que ainda é plano:** conferir regras e fluxos com a secretaria responsável e ligar as integrações oficiais.
- **Demonstração:** pelo painel único da plataforma, com dados fictícios (acesso interno; nenhum endereço público é publicado neste repositório).

## Objetivo

registrar, tramitar e acompanhar documentos e processos administrativos de ponta a ponta.

## Problema que resolve

processos físicos sem rastreabilidade, extravio, falta de padronização e dificuldade de saber quem deve agir em seguida.

## Público-alvo

todas as secretarias, gabinete, procuradoria, controle interno e cidadãos quando houver protocolo externo.

## Contexto

Parte do catálogo da Prefeitura Digital de Eirunepé: arquitetura modular, cada sistema com seu domínio funcional, integrável a serviços comuns de identidade, protocolo, notificações, relatórios, interoperabilidade e auditoria.

## Princípios comuns

- **Segurança:** autenticação forte, autorização por perfil e princípio do menor privilégio.
- **LGPD:** finalidade, minimização, controle de acesso, retenção e rastreabilidade de dados pessoais.
- **Auditoria:** registro de ações administrativas relevantes, autoria, data/hora e histórico de alterações.
- **Interoperabilidade:** APIs documentadas e integração por padrões abertos sempre que possível.
- **Operação municipal:** suporte a conectividade limitada, contingência e sincronização quando aplicável.
- **IA responsável:** IA como apoio à classificação, busca, extração e elaboração de minutas; decisões administrativas permanecem sob responsabilidade de agentes públicos.
- **Acessibilidade:** interfaces responsivas, linguagem clara e compatibilidade com tecnologias assistivas.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
