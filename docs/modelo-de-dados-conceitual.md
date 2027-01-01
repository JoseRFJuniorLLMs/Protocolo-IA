# Modelo de dados conceitual — Protocolo-IA

**Status:** área existente do SIAFIC-IA, rota `/gestor/processos` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura. Modelo conceitual inicial, sem esquema físico.

## Entidades candidatas (a validar)

Derivadas dos módulos do catálogo:

- protocolo interno e externo;
- numeração, classificação e assunto;
- juntada, despacho, encaminhamento e ciência;
- prazos, responsáveis e alertas;
- modelos de documentos e minutas;
- pesquisa por número, interessado, assunto e unidade;
- trilha de auditoria e exportação de autos;
- consulta externa com restrição de dados sigilosos;

## Diretrizes

- Identificadores estáveis e histórico de alterações (auditoria).
- Dados pessoais minimizados, com base legal, retenção e controle de acesso (LGPD).
- Referências a outros sistemas por identificador e API, sem duplicar cadastros mestres.
- Estados e transições explícitos para processos com prazo ou decisão administrativa.
- Exportação em formatos abertos quando a informação for pública.

O detalhamento (entidades, atributos, relacionamentos, dicionário de dados) é etapa da validação de escopo, antes da implementação.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
